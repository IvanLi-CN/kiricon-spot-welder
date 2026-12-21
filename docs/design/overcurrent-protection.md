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
        │                                 1/2 衰减
        │                                      ▼
        │                              LM393DGKR −IN
3V3 ── 1.00 kΩ / 523 Ω ──→ OC_REF ──→ LM393DGKR +IN
                                                │
                                             OC_GOOD（10 kΩ 上拉至 3V3）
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

`OC_SENSE` 经 1/2 衰减后进入 `LM393DGKR` 的 `−IN`，因为该比较器在 3.3 V 供电时输入共模上限约为 1.8 V，而 INA240 在 2000–2500 A 窗口输出约 2.25–2.81 V。`OC_REF` 是 `3V3` 经 `1.00 kΩ / 523 Ω` 1% 分压得到的比较器阈值，直接进入 `+IN`，不是另一个需要再次衰减的信号；3.3 V 标称下约为 1.133 V，对应约 2015 A。

`OC_GOOD` 是 `LM393DGKR` 的开路集电极输出，必须经 10 kΩ 上拉到 `3V3`，否则无法给出高电平。`LM393DGKR` 的 GND、VS 去耦回流、`R_SENSE_BOT`、`R_REF_BOT` 和 `C_REF` 全部接 `AGND`；`UOC2A/UOC2B` 与 `UOC3` 由 `3V3` 供电，GND 接功率板地（`GND_PWR`）并就近放 100 nF 去耦。

LM393 在 `+IN > −IN` 时输出高阻（经 10 kΩ 上拉为高），在 `+IN < −IN` 时输出拉低。正常时比较器 `+IN > −IN`（衰减后），`OC_GOOD=1`；过流时 `−IN > +IN`，`OC_GOOD=0`，UOC3 立即撤销 `DRIVER_EN_SAFE`，UOC2A/UOC2B 同时锁存故障。

### 2.1 OC_SENSE 的 1/2 衰减

“1/2 衰减”是 `OC_SENSE` 上两个 `10.0 kΩ 1%` 电阻构成的等值分压器，不是放大器增益，也不是软件系数：

```text
OC_SENSE ── R_SENSE_TOP 10.0 kΩ 1% ──┬── LM393DGKR −IN
                                     └── R_SENSE_BOT 10.0 kΩ 1% ── AGND
```

该分压器满足：

$$V_{CMP}=V_{IN}\cdot\frac{R_{BOT}}{R_{TOP}+R_{BOT}}=V_{IN}\cdot\frac{10.0\text{ k}\Omega}{10.0\text{ k}\Omega+10.0\text{ k}\Omega}=\frac{V_{IN}}{2}$$

- `OC_SENSE` 为 2.25–2.81 V 时，`LM393 −IN` 为 1.125–1.405 V；
- 在 2.81 V 输入下，分压器电流约 $2.81\text{ V}/20.0\text{ k}\Omega=140.5\ \mu\text{A}$；
- 两个电阻必须使用同批次、同阻值的 1% 电阻，或匹配电阻网络；分压比误差、源阻抗 5 kΩ 与 LM393 输入偏置电流的合成影响在首板校准确认。

### 2.2 OC_REF 阈值

`OC_REF` 由控制轨 `3V3` 直接分压，不依赖未定义的“外部参考”：

```text
3V3 ── R_REF_TOP 1.00 kΩ 1% ──┬── OC_REF ──→ LM393DGKR +IN
                               └── R_REF_BOT 523 Ω 1% ── AGND
                               └── C_REF 100 nF ── AGND
```

$$V_{OC\_REF}=3.3\text{ V}\cdot\frac{523\ \Omega}{1.00\text{ k}\Omega+523\ \Omega}=1.133\text{ V}$$

该节点直接接 `LM393 +IN`，不再经过第二级 1/2 衰减。`INA240A1` 增益为 20 V/V，输入分压为 1/2，因此 `OC_SENSE` 相对电流为 $20\times0.1125\text{ m}\Omega/2=1.125\text{ mV/A}$；再经 §2.1 的 1/2 衰减后，比较器 `−IN` 相对电流为 **0.5625 mV/A**。因此 `OC_REF` 的 1.133 V 对应约 2015 A。

`OC_REF` 的精度由 `3V3` 和两个 1% 电阻决定，不是精密基准；首板必须实测实际 `3V3`、阈值和动作电流。若后续要求阈值独立于 `3V3`，再增加外部基准，不能把当前分压网络宣称为精密参考。

### 2.3 未使用的比较器通道

`LM393DGKR` 的 A 通道用于过流比较，B 通道不使用：`2IN+`、`2IN−` 均接 `AGND`（在 0 V 共模范围内），`2OUT` 悬空且不加上拉。不要把未用输入悬空，否则输出可能振荡并增加电源电流。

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

表中 `OC_LATCH_OK` 为清除脉冲结束后的稳态；若 `OC_GOOD=0` 时发清除脉冲，脉冲期间 `FAULT_Q_N` 会瞬态为 1，脉冲结束后回到 0。

清除条件要求 `WELD_PWM_A`、`WELD_PWM_B` 和 `DRIVER_EN_REQ` 均为低，并先确认 `ISENSE_AMP` 电流已回零后再发 `FAULT_CLEAR_N` 低脉冲。ESP32 不能直接读取 `OC_GOOD`；若电流未回零（过流仍存在），交叉 NAND 会在清除脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放而过流并未解除。脉冲后由 GPIO42 确认锁存已释放；若仍为低，不得重试或继续焊接。

## 4. 许可逻辑

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求。

`DRIVER_EN_SAFE` 同时连接 UCC27624 U1/U2 的 `ENA/ENB`；四个 EN 引脚各放置 10 kΩ 外部下拉，保证 latch/MCU 无电时关闭。GPIO40 只是请求；GPIO41 只有在 MCPWM 已停止、GPIO40 已撤销、状态机确认安全且 `ISENSE_AMP` 电流已回零后，才输出低脉冲清除锁存；固件不能读取 `OC_GOOD`，不得把 `OC_GOOD=1` 写成清除前置条件。GPIO42 只观察锁存后的持续低有效故障，不接 comparator 的窄原始脉冲。

## 5. 延迟与验证

首板必须实测 `INA240 OUT → LM393DGKR → OC_GOOD → latch/permit → UCC27624 EN → gate → VDS` 的总延迟，并确认 LM393DGKR 的约 1.3 µs 延迟及输入衰减后的误差满足 MOSFET SOA 和过流阈值要求。

## 6. 依据

- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
