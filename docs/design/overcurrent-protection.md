# 过流保护设计

本文只定义方案 B 的过流保护拓扑与许可逻辑；栅极驱动器的器件选型和驱动连接见 [栅极驱动设计](gate-drive.md)，器件采购与封装见 [过流比较器与故障锁存选型](../selection/overcurrent.md)。

## 1. 保护边界

过流保护完全位于功率板本地，由 `INA240A1`、`LM393DGKR`、`UMW SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR` 和 `UCC27624DGN` 的 `ENA/ENB` 构成。主关断不经过板对板连接器、ADC、I²C、CPU 或 RTOS；ESP32-S3 只发出请求、读取锁存后的故障状态。

## 2. 拓扑

```text
WELD_DRAIN / GND_PWR Kelvin
        │
        ├── 对称输入分压 ──→ INA240A1 ──┬── ISENSE_AMP ──→ ESP32 ADC 测量分支
        │                              └── OC_SENSE
        │                                      │
OC_REF ────────────────────────────────────────┤
                                                ▼
                                       1/2 衰减 → LM393DGKR
                                                │
                                             OC_GOOD
                                         ┌──────┴──────┐
                                         ▼             ▼
                              UOC2A/UOC2B 交叉 NAND   UOC3 三输入与门
                                   │                       ▲
                              OC_LATCH_OK ─────────────────┤
                                                           │
ESP32 GPIO40 DRIVER_EN_REQ ────────────────────────────────┘
                                                           │
                                                    DRIVER_EN_SAFE
                                                           │
                                                UCC27624 U1/U2 ENA/ENB
```

```text
GPIO41 FAULT_CLEAR_N ──→ UOC2B latch reset
OC_LATCH_OK ──→ GPIO42 / MCPWM FAULT0
```

`OC_SENSE` 和 `OC_REF` 均先经 1/2 衰减再进入 `LM393DGKR`，因为该比较器在 3.3 V 供电时输入共模上限约为 1.8 V，而 INA240 在 2000–2500 A 窗口输出约 2.25–2.81 V。衰减后的比较阈值约 1.125–1.405 V。

正常时 `OC_SENSE < OC_REF`，`OC_GOOD=1`；过流时 `OC_GOOD=0`，UOC3 立即撤销 `DRIVER_EN_SAFE`，UOC2A/UOC2B 同时锁存故障。

## 3. 锁存逻辑

```text
UOC2A: FAULT_Q   = NAND(OC_GOOD, FAULT_Q_N)
UOC2B: FAULT_Q_N = NAND(FAULT_CLEAR_N, FAULT_Q)
OC_LATCH_OK = FAULT_Q_N = NOT(FAULT_Q)
```

| 条件 | `FAULT_Q` | `OC_LATCH_OK` | driver |
| --- | ---: | ---: | --- |
| 正常、已清除：`OC_GOOD=1`、`FAULT_CLEAR_N=1` | 0 | 1 | 允许请求控制 |
| 过流：`OC_GOOD=0` | 1 | 0 | 关闭并锁存 |
| 清除：`FAULT_CLEAR_N=0` 且 `OC_GOOD=1` | 0 | 1 | 恢复允许请求控制 |
| 过流持续时清除 | 1 | 0 | 仍然关闭 |

清除条件要求 `WELD_PWM_A`、`WELD_PWM_B` 和 `DRIVER_EN_REQ` 均为低，并先确认 `OC_GOOD=1` 后再发 `FAULT_CLEAR_N` 低脉冲。`OC_GOOD=0` 时不得发清除脉冲，否则交叉 NAND 会在脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放而过流并未解除。脉冲后由 GPIO42 确认锁存已释放。

## 4. 许可逻辑

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求。

`DRIVER_EN_SAFE` 同时连接 UCC27624 U1/U2 的 `ENA/ENB`；四个 EN 引脚各放置 10 kΩ 外部下拉，保证 latch/MCU 无电时关闭。GPIO40 只是请求；GPIO41 只有在 MCPWM 已停止、GPIO40 已撤销、状态机确认安全且 `OC_GOOD=1` 后，才输出低脉冲清除锁存；GPIO42 只观察锁存后的持续低有效故障，不接 comparator 的窄原始脉冲。

## 5. 延迟与验证

首板必须实测 `INA240 OUT → LM393DGKR → OC_GOOD → latch/permit → UCC27624 EN → gate → VDS` 的总延迟，并确认 LM393DGKR 的约 1.3 µs 延迟及输入衰减后的误差满足 MOSFET SOA 和过流阈值要求。

## 6. 依据

- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
