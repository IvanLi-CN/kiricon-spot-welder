# 板对板连接器网络

本文是方案 A、方案 B 板对板连接器网络的唯一来源。方案 A 连接**功率/控制板**（CH32M030K8U7、BQ25792、TPS62933DRLR、USB-C 与功率级）和**用户交互板**（ESP32-C3、屏幕、五向摇杆、蜂鸣器）；方案 B 连接**功率板**（BQ25792、FUSB302B10MPX、TPS62933DRLR、INA240、LM393DGKR、UCC27624DGN、1G00/1G11 锁存与许可逻辑）和**用户交互板/MCU 板**（ESP32-S3FH4R2、屏幕、五向摇杆、蜂鸣器）。方案 C 不使用用户交互板，也没有本连接器。

表中“→”表示信号或电源方向，“↔”表示双向总线或回流地；`—` 表示该方案没有此跨板网络。单元格同时说明网络在该方案中的本板处理，避免把同一网络在另案中的跨板状态误套过来。

| 网络 | 方案 A（CH32M030 + ESP32-C3） | 方案 B（ESP32-S3 + 功率板） |
| --- | --- | --- |
| `3V3` | 功率/控制板 TPS62933DRLR → 用户交互板 ESP32-C3、屏幕、摇杆上拉和蜂鸣器 | 功率板 TPS62933DRLR → 用户交互板 ESP32-S3、屏幕、摇杆上拉和蜂鸣器 |
| `GND` | 功率/控制板 ↔ 用户交互板；控制地与回流地，多针并联并靠近信号针 | 功率板 ↔ 用户交互板；控制地与回流地，多针并联并靠近信号针；与 `AGND_SENSE` 分开回流 |
| `CH32_UART_TX` | CH32M030 PB6（UART1_TX）→ ESP32-C3 GPIO20（UART RX）；串 100 Ω、ESD 到 GND | — |
| `CH32_UART_RX` | ESP32-C3 GPIO21（UART TX）→ CH32M030 PB5（UART1_RX）；串 100 Ω、ESD 到 GND | — |
| `ISENSE_AMP` | 不跨板：CH32M030 PA8/ADC_IN7 本板采集 INA240 输出 | 功率板 INA240 OUT → ESP32-S3 GPIO1/ADC1_CH0（100 kSPS continuous DMA） |
| `PACK_V_SENSE` | 不跨板：总压经 I²C 读取 BQ25792 VBAT，无此 ADC 网络 | 功率板电容总压分压输出 → ESP32-S3 GPIO2/ADC1_CH1 |
| `MID_V_SENSE` | 不跨板：CH32M030 PA4/ADC_IN5 本板采集电容中点 | 功率板电容中点分压输出 → ESP32-S3 GPIO4/ADC1_CH3 |
| `CONTACT_SENSE` | 不跨板：CH32M030 PA7/ADC_IN2 本板采集 `WELD_DRAIN` 分压 | 功率板 `WELD_DRAIN` 分压输出 → ESP32-S3 GPIO5/ADC1_CH4 |
| `NTC_SENSE` | 不跨板：CH32M030 PA14/ADC_IN9 本板采集 NTC 分压 | 功率板 NTC 分压输出 → ESP32-S3 GPIO6/ADC1_CH5 |
| `GATE_VCC_SENSE` | 不适用：CH32M030 内部 LDO 产生 `VDD8`，没有外部栅极电源采样网络 | 功率板 `GATE_VCC` 分压输出 → ESP32-S3 GPIO8/ADC1_CH7 |
| `VBUS_SENSE` | 不跨板：CH32M030 PB4/ADC_IN17 本板采集并参与 VBUS OVP | 功率板 VBUS 分压输出 → ESP32-S3 GPIO9/ADC1_CH8 |
| `AGND_SENSE` | 不适用：模拟采样与 CH32M030 同板，连接器只带 `GND` | 功率板 INA240/模拟参考地 → 用户交互板模拟地，在 MCU 板单点接控制地 |
| `I2C_SDA` | 不跨板：CH32M030 PB2 本板 I²C1，管理 BQ25792；方案 C 同时接 OLED | 功率板 BQ25792/FUSB302B ↔ ESP32-S3 GPIO17，2.2 kΩ 上拉到 3V3 |
| `I2C_SCL` | 不跨板：CH32M030 PB3 本板 I²C1，管理 BQ25792；方案 C 同时接 OLED | 功率板 BQ25792/FUSB302B ↔ ESP32-S3 GPIO18，2.2 kΩ 上拉到 3V3 |
| `FUSB302_INT_N` | — | 功率板 FUSB302B INT_N → ESP32-S3 GPIO13；开漏，4.7 kΩ 上拉 |
| `CELL1_OV_N` | 不跨板：功率/控制板本地过压网络，送 74LVC08APW 第一门；CH32M030 未分配状态采集输入 | 功率板单体 1 过压输出 → ESP32-S3 GPIO11；4.7 kΩ 上拉，低有效，仅作状态采集 |
| `CELL2_OV_N` | 不跨板：功率/控制板本地过压网络，送 74LVC08APW 第一门；CH32M030 未分配状态采集输入 | 功率板单体 2 过压输出 → ESP32-S3 GPIO12；4.7 kΩ 上拉，低有效，仅作状态采集 |
| `CHARGE_REQ` | 不跨板：CH32M030 PA13 → 功率/控制板 74LVC08APW pin 5（2B） | ESP32-S3 GPIO14 → 功率板 74LVC08APW pin 5（2B）；10 kΩ 下拉，高有效 |
| `WELD_PWM_A` | 不跨板：CH32M030 TIM1_CH1N（PB8）直接驱动本板 `GATE_A`（Q1/Q2） | ESP32-S3 GPIO39 → 功率板 UCC27624DGN U1 INA/INB（Q1/Q2）；复位默认低 |
| `WELD_PWM_B` | 不跨板：CH32M030 TIM1_CH2N（PB10）直接驱动本板 `GATE_B`（Q3/Q4） | ESP32-S3 GPIO15 → 功率板 UCC27624DGN U2 INA/INB（Q3/Q4）；复位默认低 |
| `DRIVER_EN_REQ` | — | ESP32-S3 GPIO40 → 功率板 SN74LVC1G11DCKR 3 输入与门；10 kΩ 下拉，高有效请求 |
| `FAULT_CLEAR_N` | — | ESP32-S3 GPIO41 → 功率板 UOC2B（SN74LVC1G00DBVR ×2 中的第二只）latch reset；10 kΩ 上拉，低脉冲清除 |
| `OC_FAULT_MON` | — | 功率板 UOC2B（SN74LVC1G00DBVR ×2 中的第二只）latch `FAULT_Q_N` → ESP32-S3 GPIO42/MCPWM `FAULT0`；10 kΩ 上拉，低有效 |

## 连接器边界

- 原始功率与控制节点不得跨板：`VBUS` 功率路径、`PACK_P/PACK_N`、`WELD_DRAIN`、功率源极 Kelvin、`GATE_VCC`、`INA240 IN+/IN−`、`OC_REF` 及高阻分压节点只留在功率板或功率/控制板。
- 过流主关断、单体过压硬件切断和充电许可逻辑都在功率板本地闭环；板对板连接器只传输采样结果、状态和控制请求，不是保护关断路径。
- `3V3` 与 `GND` 的针数和接触电阻按 3V3 负载预算与背光脉冲电流选取；每条信号/模拟网络安排相邻地回流针脚，`AGND_SENSE` 不得用功率大电流回流代替。
- 方案 A 的 ESP32-C3 不直接采样功率侧信号，所有功率侧采样由 CH32M030 本板完成并经 UART 上报；方案 B 的模拟采样网络按上表跨板进入 ESP32-S3 ADC。
- 方案 B 的两路 PWM 分别驱动 U1/U2，每组内 INA/INB 在本组输入并联；联动由 MCPWM 同一时间基准同步，不在板上用 0 Ω 硬短接两路。
- 两套方案的连接器机械固定、料号和具体针序在原理图阶段按本表及相邻地回流原则确定；未列网络不得默认跨板。
