# ADR 0001：方案 B 采用 ESP32-S3FH4R2

- 状态：已接受，方案 B 器件与 pin table 已冻结
- 日期：2026-12-15
- 范围：方案 B 的主控、USB PD PHY、3V3/GATE_VCC、电流保护、栅极驱动与 GPIO 分配

## 决策

方案 B 的主控为 `ESP32-S3FH4R2`，USB Type-C PD PHY 采用 `FUSB302B10MPX`，3V3 控制电源采用 `TPS62933`（需要 `POWER_OK` 时使用引脚兼容的 `TPS62933P`），栅极电源采用 `TPS61089RNR`，放电 MOSFET 栅极采用 `UCC27624DGN` ×2。快速过流主关断由 `TLV3501AIDBVR`、`SN74LVC2G00DCUR` 和 `SN74LVC2G08DCUR` 组成的外部硬件链路直接撤销 driver permit，不经过 ADC、CPU 或 RTOS；ESP32-S3 的 `MCPWM` 只负责正常焊接波形和二级 fault lock。方案 A 的架构边界另见 ADR 0002。

## GPIO 与调试策略

`ESP32-S3FH4R2` 使用 QFN56 封装。GPIO26–GPIO32 由片内 Flash/PSRAM 占用；GPIO0、3、45、46 不分配给功能电路；GPIO19/20 保留 USB Serial/JTAG；GPIO43/44 作为五向摇杆左右输入，不引出 UART0；GPIO39–42 释放给焊接波形和故障控制。完整 GPIO/封装脚/复位态表见 [mcu-b.md](../design/mcu-b.md)。

## 外部器件

| 功能 | 器件 |
| --- | --- |
| PD PHY | `FUSB302B10MPX`，I²C `0x24` |
| 3V3 控制电源 | `TPS62933`，3.3 V / 3 A synchronous buck；`POWER_OK` 链路使用 `TPS62933P` PG |
| Gate boost | `TPS61089RNR`，目标 10 V |
| MOS driver | `UCC27624DGN` ×2，四通道独立输出 |
| 过流 comparator | `TLV3501AIDBVR` |
| Fault latch | `SN74LVC2G00DCUR` |
| Driver permit | `SN74LVC2G08DCUR` |

## 约束

- 关键连续采样固定在 ADC1 GPIO1；GPIO2、4–9 负责慢速模拟量；ADC2 不承担关键连续 DMA。
- 外部 comparator 必须直接关闭 UCC27624 的硬件 permit；MCPWM fault 只能作为二级封锁和故障锁存。
- UCC27624 EN 输入内部上拉，四路 EN 和 `DRIVER_EN_SAFE` 必须有外部下拉。
- PD policy engine 由 ESP32 固件实现；FUSB302B 只承担 Type-C/PD PHY 与自动协议辅助。
- driver 在 ESP32 复位、brownout、下载和未初始化阶段必须默认关闭。

## 取舍

接受增加外部 comparator、fault latch、permit logic、MOS driver、10 V gate boost 和 3V3 buck，以换取 GPIO、算力、通信、存储和 PD 扩展余量。接受 ESP32-S3 ADC 需要板级校准，且 Wi-Fi/BLE 会增加模拟噪声；ADC 只用于测量和诊断，不用于千安级过流主保护。

## 后续验证

具体器件和 GPIO 已冻结，但首板仍必须完成：过流主链路总延迟、MCPWM fault、单次波形不重复、UCC27624 默认关闭、TPS62933/TPS61089 热与瞬态、ADC1 DMA、FUSB302B PDO 协商、detach/Hard Reset 以及所有启动/复位状态测试。清单见 [open-questions.md](../notes/open-questions.md)。

## 依据

- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [3V3 regulator 选型](../selection/ldo.md)
- [GATE_VCC 选型](../selection/gate-supply.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)
- [FUSB302B Datasheet Rev.5](https://www.onsemi.com/pdf/datasheet/fusb302b-d.pdf)
- [TI UCC27624 Datasheet](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
- [TI TLV3501 Datasheet](https://www.ti.com/lit/ds/symlink/tlv3501.pdf)
- [TI TPS62933 Datasheet](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [TI TPS61089 Datasheet](https://www.ti.com/lit/ds/symlink/tps61089.pdf)
