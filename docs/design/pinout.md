# ESP32-S3FH4R2 引脚分配

## 1. 冻结决定

本设计保留 `USB Serial/JTAG` 作为主调试与恢复接口，因此 GPIO19/GPIO20 保留给 USB D−/D+；GPIO39–GPIO42 释放给功率控制。GPIO43/GPIO44 保留 UART0 作为 ROM 下载和早期日志接口。GPIO0、GPIO3、GPIO45、GPIO46 不分配给功能电路。GPIO26–GPIO32 不得复用，它们由 FH4R2 片内 Flash/PSRAM 使用。

这是 `ESP32-S3FH4R2` QFN56 的正式 pin table。封装脚号来自 Espressif ESP32-S3 Series Datasheet v2.2 Table 2-1；数字外设使用 GPIO Matrix。`GPIO15`、`GPIO16` 未连接 32.768 kHz 晶振，因此分别作为 `AUX_REQ` 和按键输入。

## 2. 完整 pin table

| GPIO | 封装脚 | 网络 | 方向/外设 | 复位安全策略 |
| ---: | ---: | --- | --- | --- |
| 0 | 5 | `NC_STRAP0` | 不分配 | 不接外部电路 |
| 1 | 6 | `ISENSE_AMP` | ADC1_CH0，100 kSPS continuous DMA | 模拟输入，无外部上拉 |
| 2 | 7 | `PACK_V_SENSE` | ADC1_CH1，低速 | 模拟输入，无外部上拉 |
| 3 | 8 | `NC_STRAP3` | 不分配 | 不接分压器，避免影响 boot strap |
| 4 | 9 | `MID_V_SENSE` | ADC1_CH3，低速 | 模拟输入，无外部上拉 |
| 5 | 10 | `CONTACT_SENSE` | ADC1_CH4，1 ms 轮询 | 模拟输入，无外部上拉 |
| 6 | 11 | `NTC_SENSE` | ADC1_CH5，低速 | 模拟输入，无外部上拉 |
| 7 | 12 | `BL_ISENSE` | ADC1_CH6，低速 | 模拟输入，无外部上拉 |
| 8 | 13 | `GATE_VCC_SENSE` | ADC1_CH7，低速 | 模拟输入，无外部上拉 |
| 9 | 14 | `VBUS_SENSE` | ADC1_CH8，低速 | 模拟输入，无外部上拉 |
| 10 | 15 | `ADC_SPARE` | ADC1_CH9 / 测试点 | 仅预留测试焊盘 |
| 11 | 16 | `CELL1_OV_N` | ADC2_CH0 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 12 | 17 | `CELL2_OV_N` | ADC2_CH1 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 13 | 18 | `FUSB302_INT_N` | GPIO 输入，中断 | FUSB302B 开漏输出，4.7 kΩ 上拉 |
| 14 | 19 | `MAIN_REQ` | GPIO 输出，高有效请求 | 10 kΩ 外部下拉；复位不请求 |
| 15 | 21 | `AUX_REQ` | GPIO 输出，高有效请求；RTC GPIO | 不接 32 kHz 晶振；10 kΩ 外部下拉 |
| 16 | 22 | `USER_BUTTON_N` | GPIO 输入，低有效；RTC GPIO | 10 kΩ 外部上拉 |
| 17 | 23 | `I2C_SDA` | I²C SDA，共 BQ25792/FUSB302B | 2.2 kΩ 上拉至 3V3 |
| 18 | 24 | `I2C_SCL` | I²C SCL，共 BQ25792/FUSB302B | 2.2 kΩ 上拉至 3V3 |
| 19 | 25 | `USB_D_N` | USB Serial/JTAG D− | 保留，不作普通 GPIO |
| 20 | 26 | `USB_D_P` | USB Serial/JTAG D+ | 保留，不作普通 GPIO |
| 21 | 27 | `BUZZER` | LEDC/PWM 输出 | 外部晶体管下拉，复位关闭 |
| 26 | 28 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 27 | 30 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 28 | 31 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 29 | 32 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 30 | 33 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 31 | 34 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 32 | 35 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不放测试点 |
| 33 | 38 | `LCD_MOSI` | SPI2 MOSI，经 GPIO Matrix | 复位保持低电平 |
| 34 | 39 | `LCD_SCK` | SPI2 SCK，经 GPIO Matrix | 复位保持低电平 |
| 35 | 40 | `LCD_CS_N` | SPI2 CS，低有效 | 10 kΩ 外部上拉 |
| 36 | 41 | `LCD_DC` | GPIO 输出 | 10 kΩ 下拉，复位为命令态 |
| 37 | 42 | `LCD_RST_N` | GPIO 输出，低有效 | 10 kΩ 外部上拉 |
| 38 | 43 | `LCD_BL_PWM` | LEDC/PWM 输出 | 背光 MOS gate 外部下拉 |
| 39 | 44 | `WELD_PWM` | MCPWM 输出 | UCC27624 输入内部下拉；外部保持关闭 |
| 40 | 45 | `DRIVER_EN_REQ` | GPIO 输出，高有效请求 | 10 kΩ 外部下拉 |
| 41 | 47 | `FAULT_CLEAR_N` | GPIO 输出，低脉冲清除故障 | 10 kΩ 外部上拉；默认不清除 |
| 42 | 48 | `OC_FAULT_MON` | GPIO 输入 + MCPWM `FAULT0` | 外部锁存输出，10 kΩ 上拉；低表示故障 |
| 43 | 49 | `UART0_TX` | UART0 TX / ROM 日志 | 保留，不接用户功能 |
| 44 | 50 | `UART0_RX` | UART0 RX / ROM 下载 | 保留，不接用户功能 |
| 45 | 51 | `NC_STRAP45` | 不分配 | 不接外部电路 |
| 46 | 52 | `NC_STRAP46` | 不分配 | 不接外部电路 |
| 47 | 37 | `LED_GREEN` | GPIO 输出 | 1 kΩ 串联 LED，复位关闭 |
| 48 | 36 | `LED_RED` | GPIO 输出 | 1 kΩ 串联 LED，复位关闭 |

> GPIO26–GPIO32 的封装脚号不是连续的逻辑 GPIO 编号：GPIO26 对应 pin 28，GPIO27/28/29/30/31/32 分别对应 pin 30/31/32/33/34/35；pin 29 是 `VDD_SPI` 电源脚。上表故意将电源脚 pin 29 排除在 GPIO 脚号列表之外。

## 3. 功率控制与故障逻辑

```text
GPIO39 WELD_PWM ───────────────→ UCC27624 U1/U2 INA/INB
GPIO40 DRIVER_EN_REQ ───────────→ SN74LVC2G08 gate 1
OC_GOOD ────────────────────────→ SN74LVC2G08 gate 1
OC_LATCH_OK ────────────────────→ SN74LVC2G08 gate 2
SN74LVC2G08 gate 2 ─ DRIVER_EN_SAFE ─→ UCC27624 ENA/ENB

TLV3501 OUT = OC_GOOD
  normal = 1，overcurrent = 0
OC_GOOD ────────────────────────→ SN74LVC2G00 latch set
GPIO41 FAULT_CLEAR_N ───────────→ SN74LVC2G00 latch reset
SN74LVC2G00 FAULT_Q_N = OC_LATCH_OK
OC_LATCH_OK ────────────────────→ GPIO42 / MCPWM FAULT0
```

两门 NAND 的状态定义为 `FAULT_Q = NAND(OC_GOOD, OC_LATCH_OK)`、`OC_LATCH_OK = NAND(FAULT_CLEAR_N, FAULT_Q)`。正常且已清除时 `FAULT_Q=0/OC_LATCH_OK=1`；过流时 `FAULT_Q=1/OC_LATCH_OK=0`；只有在 comparator 已恢复且 `FAULT_CLEAR_N` 产生低脉冲后才恢复许可。GPIO42 接收锁存后的低有效故障电平，不接 comparator 的窄原始脉冲。

## 4. ADC 预算

关键高速通道只使用 ADC1：`ISENSE_AMP` 独占 100 kSPS continuous DMA；其他 ADC1 通道按低速 pattern 采样。ADC2 只用于两路报警的可选数字/低速读取，不用于关键连续 DMA。GPIO3 不再作为 `MID_V_SENSE`，避免启动绑带与分压网络耦合。

## 5. 启动与调试约束

- GPIO0、GPIO3、GPIO45、GPIO46 不接功能电路，启动绑带不受外部网络影响。
- GPIO19/20 作为 USB Serial/JTAG 主恢复路径；GPIO39–42 的 JTAG 复用由固件释放后用于功率控制。
- GPIO43/44 保留 UART0，便于 ROM 下载和早期日志。
- UCC27624 的 ENA/ENB 内部上拉不能作为安全默认态；`DRIVER_EN_SAFE` 必须有外部下拉，且 UCC27624 VDD UVLO 时输出保持低。
- GPIO40 只是请求；`DRIVER_EN_SAFE` 还必须经过 `OC_GOOD` 和 `OC_LATCH_OK` 两级外部逻辑。

## 6. 依据

- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)，Table 2-1、Table 2-9、Table 2-14。
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)，GPIO Matrix、MCPWM Fault Handler。
