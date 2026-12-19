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

方案 A 只涉及供电、地和 UART；方案 B 涉及供电、地、模拟采样、I²C/PD、过压/充电状态和焊接控制。
