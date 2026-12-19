# 过流比较器与故障锁存选型

## 1. 选定器件

| 位号 | 料号 | 封装 | 职责 |
| --- | --- | --- | --- |
| UOC1 | `TLV3501AIDBVR` | SOT-23-6 | 4.5 ns high-speed push-pull comparator |
| UOC2 | `SN74LVC2G00DCUR` | VSSOP-8 | 两门 NAND 交叉 SR latch |
| UOC3 | `SN74LVC2G08DCUR` | VSSOP-8 | 两级 DRIVER_EN 安全许可 AND |

TLV3501 使用功率 PCB 上的 `3V3_CTRL` 供电；`SHDN` 为 active-high disable，直接接 AGND，使 comparator 始终工作。UOC1、UOC2、UOC3、`OC_REF` 和 `INA240_OUT` 本地短走线组成过流主关断闭环；UOC3 的两个 AND 门串联生成最终 driver permit。该闭环不得依赖板对板连接器、ESP32 ADC 或固件。

## 2. comparator 输入与极性

```text
INA240A1 OUT / OC_SENSE ──> TLV3501 +IN
OC_REF（阈值）────────────> TLV3501 −IN
TLV3501 OUT = OC_GOOD
```

- 正常：`OC_SENSE < OC_REF`，`OC_GOOD=1`；
- 过流：`OC_SENSE > OC_REF`，`OC_GOOD=0`；
- `OC_GOOD=0` 直接撤销 `DRIVER_EN_SAFE`，并置位 SR latch；
- comparator 输出为 push-pull，不需要开漏上拉。

`OC_REF` 由低噪声 3.3 V 参考/分压产生，阈值暂按 2000–2500 A 窗口计算。TLV3501 的 typ offset/delay 不直接作为最终保护误差预算。

## 3. SR latch 的可投板逻辑

UOC2 使用两个交叉 NAND，网络定义为：

```text
FAULT_Q   = NAND(OC_GOOD, FAULT_Q_N)
FAULT_Q_N = NAND(FAULT_CLEAR_N, FAULT_Q)
OC_LATCH_OK = NOT(FAULT_Q)
```

按该定义：

| 条件 | `FAULT_Q` | `OC_LATCH_OK` | driver |
| --- | ---: | ---: | --- |
| 正常、已清除：`OC_GOOD=1`、`FAULT_CLEAR_N=1` | 0 | 1 | 允许请求控制 |
| 过流：`OC_GOOD=0` | 1 | 0 | 关闭并锁存 |
| 清除：`FAULT_CLEAR_N=0` 且 `OC_GOOD=1` | 0 | 1 | 恢复允许请求控制 |
| 过流持续时清除 | 1 | 0 | 仍然关闭 |

原理图必须按 NAND 真值表标注 `/Q`、`Q`，并在 ERC/仿真中验证上电状态。清除条件要求 `WELD_PWM` 为低、`DRIVER_EN_REQ` 为低，并先确认 comparator 已恢复、`OC_GOOD=1` 后再发 `FAULT_CLEAR_N` 脉冲；`OC_GOOD=0` 时不得发清除脉冲，否则交叉 NAND 会在脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放而过流并未解除。脉冲后确认 `OC_FAULT_MON` 已释放；不能在 driver 仍请求导通时释放 latch。

## 4. 许可逻辑

UOC3 `SN74LVC2G08DCUR` 两门 AND 的连接：

```text
EN_REQ_OK       = DRIVER_EN_REQ AND OC_GOOD
DRIVER_EN_SAFE  = EN_REQ_OK AND OC_LATCH_OK
```

`DRIVER_EN_SAFE` 同时连接 UCC27624 U1/U2 的 ENA/ENB。四个 EN 引脚各放置 10 kΩ 外部下拉，保证 latch/MCU 无电时关闭。

## 5. 与 ESP32 连接

| ESP32 GPIO | 网络 | 作用 |
| ---: | --- | --- |
| GPIO40 | `DRIVER_EN_REQ` | 正常状态请求，外部下拉 |
| GPIO41 | `FAULT_CLEAR_N` | 低脉冲清除 latch，默认高 |
| GPIO42 | `OC_FAULT_MON` | 锁存故障状态，接 MCPWM `FAULT0`，低有效 |
| GPIO39 | `WELD_PWM` | MCPWM 波形，不作为保护关断 |

TLV3501 的原始输出不直接送 GPIO42；GPIO42 观察锁存后的故障电平，避免 comparator 脉冲短于 MCPWM fault synchronizer 捕获窗口。

## 6. 保护路径

```text
INA240A1 → TLV3501 → OC_GOOD ───────────────┐
                                               ├→ SN74LVC2G08 → DRIVER_EN_SAFE → UCC27624 EN
OC_GOOD + FAULT_CLEAR_N → SN74LVC2G00 latch ─┘
                                      └──────→ GPIO42 / MCPWM FAULT0
```

过流主路径不经过 ADC、I²C、CPU 或 RTOS。MCPWM `FAULT0` 配置为 active-low、OST、A/B force-low；清除策略由 latch 与固件确认流程共同控制。

## 7. 官方依据

- [TI TLV3501 Datasheet SBOS321E](https://www.ti.com/lit/ds/symlink/tlv3501.pdf)
- [TI SN74LVC2G00 Datasheet SCES193N](https://www.ti.com/lit/ds/symlink/sn74lvc2g00.pdf)
- [TI SN74LVC2G08 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc2g08.pdf)
- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
