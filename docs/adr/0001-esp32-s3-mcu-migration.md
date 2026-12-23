# ADR 0001：方案 B 采用 ESP32-S3FH4R2

- 状态：已接受，方案 B 器件与 pin table 已冻结
- 日期：2026-12-15
- 范围：方案 B 的主控、USB PD sink（CH224Q）、栅极驱动电源、电流保护、栅极驱动与 GPIO 分配

## 决策

方案 B 的主控为 `ESP32-S3FH4R2`，USB Type-C PD sink 采用 `CH224Q`，放电 MOSFET 栅极采用单颗 `UCC27624DGN` 的双通道输出（OUTA 驱动 Q1/Q2，OUTB 驱动 Q3/Q4）；`UCC27624` VDD 直接使用 `VBUS`（12 V 标称、5 V 兼容），不增加独立栅极电源转换器。快速过流主关断由位于用户交互板的 `LM393DGKR`、`UMW SN74LVC1G00DBVR` ×2 和 `SN74LVC1G11DCKR` 组成的外部硬件链路产生 `DRIVER_EN_SAFE`，经板对板送到功率板 `UCC27624` 的 `ENA/ENB`，直接关闭栅极驱动，不经过 ADC、CPU 或 RTOS；ESP32-S3 的 `MCPWM` 只负责正常焊接波形和二级 fault lock。方案 A 的架构边界另见 ADR 0002。

## GPIO 与调试策略

`ESP32-S3FH4R2` 使用 QFN56 封装。GPIO26–GPIO32 由片内 Flash/PSRAM 占用；GPIO0、3、45、46 不分配给功能电路；GPIO19/20 保留 USB Serial/JTAG；GPIO43/44 作为五向摇杆左右输入，不引出 UART0；GPIO15、GPIO39–42 释放给焊接波形和故障控制。完整 GPIO/封装脚/复位态表见 [mcu-b.md](../design/mcu-b.md)。

## 外部器件

| 功能 | 器件 |
| --- | --- |
| PD sink | `CH224Q`，I²C `0x22/0x23`，`CFG1=24 kΩ` 默认请求 12 V |
| Gate supply | 无独立转换器；`UCC27624DGN` VDD 直接使用 `VBUS`（12 V 标称 / 5 V 兼容） |
| MOS driver | `UCC27624DGN`，双通道输出、A/B 两组控制，每通道驱动两只并联 MOSFET |
| 过流 comparator | `LM393DGKR` |
| Fault latch | `UMW SN74LVC1G00DBVR` ×2 |
| Driver permit | `SN74LVC1G11DCKR` |

## 约束

- 关键连续采样固定在 ADC1 GPIO1；GPIO2、4–7 负责慢速模拟量（GPIO8/9 为 NC）；ADC2 不承担关键连续 DMA。
- 外部 comparator 必须直接关闭 UCC27624 的硬件 permit；MCPWM fault 只能作为二级封锁和故障锁存。
- UCC27624 EN 输入内部上拉，`ENA/ENB` 两个 EN 和 `DRIVER_EN_SAFE` 必须有外部下拉。
- CH224Q 独立完成 Type-C/PD sink 握手；ESP32 通过 I²C 读取状态，不运行 PD policy engine。
- driver 在 ESP32 复位、brownout、下载和未初始化阶段必须默认关闭。

## 取舍

接受增加外部 comparator、fault latch、permit logic 和 MOS driver，以换取 GPIO、算力、通信、存储和 PD 扩展余量；方案 B 的 UCC27624 VDD 直接使用 VBUS，不增加独立栅极电源转换器。接受 ESP32-S3 ADC 需要板级校准，且 Wi-Fi/BLE 会增加模拟噪声；ADC 只用于测量和诊断，不用于千安级过流主保护。

## 后续验证

具体器件和 GPIO 已冻结，但首板仍必须完成：过流主链路总延迟、MCPWM fault、单次波形不重复、UCC27624 默认关闭、UCC27624 VDD/VBUS 在 12 V/5 V 输入下的 UVLO 和栅极波形、ADC1 DMA、CH224Q PD 12 V/5 V 握手、detach/Hard Reset 以及所有启动/复位状态测试。清单见 [open-questions.md](../notes/open-questions.md)。

## 依据

- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [栅极驱动电源选择](../selection/gate-supply.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)
- [CH224Q Datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20250227/6D68A1393FFD6E9F0B2393231A5DDBA5.pdf)
- [TI UCC27624 Datasheet](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
