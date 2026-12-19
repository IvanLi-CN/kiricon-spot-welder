# 板对板连接器网络

本文只定义方案 A 与方案 B 的板对板连接器需要互联的网络；不定义连接器料号、针号或物理排列。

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

方案 A 只跨板 `3V3`、`GND`、`CH32_UART_TX` 和 `CH32_UART_RX`；其他采样、保护、充电和焊接控制网络均留在功率/控制板本地。
