# 过流比较器与故障锁存选型

## 1. 选定器件

| 位号 | 料号 | 封装 | 职责 |
| --- | --- | --- | --- |
| UOC1 | `LM393DGKR` | VSSOP-8 | 双路比较器，使用其中一路产生 `OC_GOOD`；3.3 V 供电，开路集电极输出，10 kΩ 上拉到 3V3；未用通道输入接固定电平、输出 NC |
| UOC2A/UOC2B | `UMW SN74LVC1G00DBVR` ×2 | SOT-23-5 | 两只单路 2 输入 NAND，构成交叉 SR latch |
| UOC3 | `SN74LVC1G11DCKR` | SC-70-6 | 单路 3 输入正与门，生成最终 `DRIVER_EN_SAFE` |

## 1.1 完整拓扑与器件职责

UOC1、UOC2A/UOC2B、UOC3 和 UCC27624 构成同一条本地硬件保护闭环，全部位于功率板：

```text
INA240A1 OUT / OC_SENSE ── 1/2 分压 ──→ UOC1 LM393 +IN
OC_REF ────────────────── 1/2 分压 ──→ UOC1 LM393 −IN
UOC1 LM393 OUT ── 10 kΩ 上拉到 3V3 = OC_GOOD
  ├─→ UOC2A/UOC2B（SN74LVC1G00DBVR ×2）交叉 NAND latch
  │      └─→ OC_LATCH_OK ─────────────────────────────┐
  └──────────────────────────────────────────────────┤
ESP32 GPIO40 DRIVER_EN_REQ ───────────────────────────┼─→ UOC3 SN74LVC1G11 → DRIVER_EN_SAFE → U1/U2 ENA/ENB
                                                       │
ESP32 GPIO41 FAULT_CLEAR_N ──→ UOC2B latch reset      │
OC_LATCH_OK ──→ ESP32 GPIO42 / MCPWM FAULT0            │
```

```text
ESP32 GPIO39 WELD_PWM_A ──→ U1 INA/INB ──→ Q1/Q2
ESP32 GPIO15 WELD_PWM_B ──→ U2 INA/INB ──→ Q3/Q4
```

UOC1 负责当前瞬时过流比较；UOC2A/UOC2B 负责锁存过流故障；UOC3 负责把 `DRIVER_EN_REQ`、`OC_GOOD` 和 `OC_LATCH_OK` 合成最终许可；UCC27624 的 `ENA/ENB` 控制四路输出级。所有保护判断和关断都在功率板本地完成，只有 `DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON`、`WELD_PWM_A/B` 跨板。

`LM393DGKR` 使用功率 PCB 上的 `3V3` 供电，VDD 就近放置 100 nF 去耦；UOC1、UOC2A/UOC2B、UOC3、`OC_REF` 和 `INA240_OUT` 本地短走线组成过流主关断闭环。该闭环不得依赖板对板连接器、ESP32 ADC 或固件。

`LM393DGKR` 的未用通道：`+IN` 和 `−IN` 均接 AGND、`OUT` 悬空；输入保持在共模范围内，输出不接负载，避免浮空振荡；实际使用的是通道 1。

## 2. comparator 输入、衰减与极性

`LM393DGKR` 在 3.3 V 供电时输入共模上限约为 1.8 V，而 `INA240A1` 输出在 2000–2500 A 窗口约为 2.25–2.81 V。因此比较器的 `+IN` 和 `−IN` 都先做 1/2 衰减，再比较：

```text
INA240A1 OUT / OC_SENSE ── R_SENSE_TOP 10.0 kΩ 1% ──┬── LM393 +IN
                                                    └── R_SENSE_BOT 10.0 kΩ 1% ── AGND

OC_REF（等效阈值）──────── R_REF_TOP 10.0 kΩ 1% ──┬── LM393 −IN
                                                 └── R_REF_BOT 10.0 kΩ 1% ── AGND

LM393 OUT ── 10 kΩ 上拉到 3V3 = OC_GOOD
```

- `OC_SENSE_CMP = OC_SENSE / 2`，`OC_REF_CMP = OC_REF / 2`；比较关系等价于 `OC_SENSE` 与 `OC_REF` 直接比较。
- 正常：`OC_SENSE < OC_REF`，`OC_SENSE_CMP < OC_REF_CMP`，LM393 输出管截止，`OC_GOOD=1`。
- 过流：`OC_SENSE > OC_REF`，`OC_SENSE_CMP > OC_REF_CMP`，LM393 输出拉低，`OC_GOOD=0`。
- `OC_GOOD=0` 直接撤销 `DRIVER_EN_SAFE`，并置位 SR latch。
- 输出为开路集电极，必须保留 10 kΩ 上拉；不得省略上拉或改为推挽。
- 两路分压电阻使用 1% 电阻并靠近 LM393 引脚；比较器输入端保留 RC 滤波/迟滞验证项，避免开关噪声误触发。

`OC_REF` 由低噪声 3.3 V 参考/分压产生，阈值暂按 2000–2500 A 窗口计算。`LM393DGKR` 的输入失调、输入偏置电流、传播延迟（约 1.3 µs）和比较器端 RC 常数必须首板校准，不直接作为最终保护误差预算。

## 3. SR latch 的可投板逻辑

UOC2A/UOC2B 使用两只 `UMW SN74LVC1G00DBVR` 交叉耦合构成 SR latch：

```text
UOC2A: FAULT_Q   = NAND(OC_GOOD, FAULT_Q_N)
UOC2B: FAULT_Q_N = NAND(FAULT_CLEAR_N, FAULT_Q)
OC_LATCH_OK = FAULT_Q_N = NOT(FAULT_Q)
```

按该定义：

| 条件 | `FAULT_Q` | `OC_LATCH_OK` | driver |
| --- | ---: | ---: | --- |
| 正常、已清除：`OC_GOOD=1`、`FAULT_CLEAR_N=1` | 0 | 1 | 允许请求控制 |
| 过流：`OC_GOOD=0` | 1 | 0 | 关闭并锁存 |
| 清除：`FAULT_CLEAR_N=0` 且 `OC_GOOD=1` | 0 | 1 | 恢复允许请求控制 |
| 过流持续时清除 | 1 | 0 | 仍然关闭 |

原理图必须按 NAND 真值表标注 `/Q`、`Q`，并在 ERC/仿真中验证上电状态。清除条件要求 `WELD_PWM_A` 和 `WELD_PWM_B` 均为低、`DRIVER_EN_REQ` 为低，并先确认 comparator 已恢复、`OC_GOOD=1` 后再发 `FAULT_CLEAR_N` 脉冲；`OC_GOOD=0` 时不得发清除脉冲，否则交叉 NAND 会在脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放而过流并未解除。脉冲后确认 `OC_FAULT_MON` 已释放；不能在 driver 仍请求导通时释放 latch。

## 4. 许可逻辑

UOC3 选用 `SN74LVC1G11DCKR` 单路 3 输入正与门，直接实现：

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求。

`OC_LATCH_OK` 直接来自 UOC2B（`SN74LVC1G00DBVR` ×2 中的第二只）的 `FAULT_Q_N`，不需要额外反相器。`DRIVER_EN_SAFE` 同时连接 UCC27624 U1/U2 的 ENA/ENB，四个 EN 引脚各放置 10 kΩ 外部下拉，保证 latch/MCU 无电时关闭。

## 5. 与 ESP32 连接

| ESP32 GPIO | 网络 | 作用 |
| ---: | --- | --- |
| GPIO40 | `DRIVER_EN_REQ` | 正常状态请求，外部 10 kΩ 下拉 |
| GPIO41 | `FAULT_CLEAR_N` | 低脉冲清除 latch，外部 10 kΩ 上拉，默认高 |
| GPIO42 | `OC_FAULT_MON` | 锁存故障状态，接 MCPWM `FAULT0`，低有效 |
| GPIO39 | `WELD_PWM_A` | MCPWM 波形，驱动 U1（Q1/Q2），不作为保护关断 |
| GPIO15 | `WELD_PWM_B` | MCPWM 波形，驱动 U2（Q3/Q4），不作为保护关断 |

LM393 的原始 `OC_GOOD` 不直接送 GPIO42；GPIO42 观察锁存后的故障电平，避免 comparator 脉冲短于 MCPWM fault synchronizer 捕获窗口。

## 6. 保护路径

```text
INA240A1 → OC_SENSE → 1/2 分压 → LM393 → OC_GOOD（10 kΩ 上拉到 3V3）
                                           ├→ UOC3 SN74LVC1G11 → DRIVER_EN_SAFE → UCC27624 EN
                                           └→ UOC2A/UOC2B SN74LVC1G00DBVR ×2 latch
                                              ├→ OC_LATCH_OK → UOC3
                                              └→ OC_FAULT_MON → GPIO42 / MCPWM FAULT0
```

过流主路径不经过 ADC、I²C、CPU 或 RTOS。MCPWM `FAULT0` 配置为 active-low、OST、A/B force-low；清除策略由 latch 与固件确认流程共同控制。首板必须实测 `INA240 OUT → LM393 → OC_GOOD → latch/permit → UCC27624 EN → gate → VDS` 的总延迟，并确认 LM393 的 1.3 µs 级延迟及输入衰减后的误差满足 MOSFET SOA 和过流阈值要求。

## 7. 官方依据

- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
