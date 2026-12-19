# 板对板连接器网络

本文用于确定方案 A 与方案 B 各自需要在板对板连接器上引出的网络，作为连接器选型和跨板接口评审的输入；具体连接器料号、针号和物理排列由硬件设计阶段确定。`—` 表示该方案没有此跨板网络。

| 网络 | 方案 A | 方案 B |
| --- | --- | --- |
| `3V3` | 需要 | 需要 |
| `GND` | 需要 | 需要 |
| `CH32_UART_TX` | 需要 | — |
| `CH32_UART_RX` | 需要 | — |
| `AGND_SENSE` | — | 需要 |
| `ISENSE_AMP` | — | 需要 |
| `PACK_V_SENSE` | — | 需要 |
| `MID_V_SENSE` | — | 需要 |
| `CONTACT_SENSE` | — | 需要 |
| `NTC_SENSE` | — | 需要 |
| `GATE_VCC_SENSE` | — | 需要 |
| `VBUS_SENSE` | — | 需要 |
| `I2C_SDA` | — | 需要 |
| `I2C_SCL` | — | 需要 |
| `FUSB302_INT_N` | — | 需要 |
| `CELL1_OV_N` | — | 需要 |
| `CELL2_OV_N` | — | 需要 |
| `CHARGE_REQ` | — | 需要 |
| `WELD_PWM_A` | — | 需要 |
| `WELD_PWM_B` | — | 需要 |
| `DRIVER_EN_REQ` | — | 需要 |
| `FAULT_CLEAR_N` | — | 需要 |
| `OC_FAULT_MON` | — | 需要 |

## 网络用途

- 电源与地：`3V3` 为两块板提供 3.3 V 控制电；`GND` 提供控制地回流；`AGND_SENSE` 为方案 B 的模拟采样提供独立参考地回流。
- 方案 A 通信：`CH32_UART_TX` 从 CH32M030 发往 ESP32-C3；`CH32_UART_RX` 从 ESP32-C3 发往 CH32M030。
- 方案 B 采样：`ISENSE_AMP` 为焊接电流，`PACK_V_SENSE` 为电容组总压，`MID_V_SENSE` 为电容组中点电压，`CONTACT_SENSE` 为焊针接触，`NTC_SENSE` 为温度，`GATE_VCC_SENSE` 为栅极驱动电源电压，`VBUS_SENSE` 为 USB VBUS 电压；均由功率板送往用户交互板。
- 方案 B 通信：`I2C_SDA`/`I2C_SCL` 为双向 I²C；`FUSB302_INT_N` 由功率板向用户交互板提供中断。
- 方案 B 充电与过压状态：`CELL1_OV_N`/`CELL2_OV_N` 由功率板向用户交互板提供低有效过压状态；`CHARGE_REQ` 由用户交互板送往功率板。
- 方案 B 焊接控制：`WELD_PWM_A`/`WELD_PWM_B`、`DRIVER_EN_REQ`、`FAULT_CLEAR_N` 由用户交互板送往功率板；`OC_FAULT_MON` 由功率板送往用户交互板。
