# 方案 A/B 的静态 MCU 装配选择

本项目保留方案 A 与方案 B 两套 MCU 架构，但每次装配只启用其中一套。方案 A 使用 `CH32M030K8U7 + ESP32-C3`，由 CH32M030 的两路 LO 分组输出驱动四只低边 MOSFET，并承担 USB-C/PD；方案 B 使用位于用户交互板的 `ESP32-S3FH4R2`，并在功率板使用 `UCC27624DGN` 四路独立输出与 `FUSB302B10MPX`。两套方案共用功率级、充电储能和独立硬件保护；方案选择通过 BOM/DNI 或 `0 Ω` 静态配置完成，不允许运行时让两套 MCU 同时成为 I²C 主机或同时驱动焊接控制信号。

无论采用哪套方案，千安级过流主关断和单体过压最终切断都必须保留在功率板硬件链路中，不依赖 MCU、I²C、UART、ADC 或 RTOS。

## Consequences

- 方案 A 与方案 B 分别维护自己的 MCU、接口、复位和验收边界，避免把一套方案的 GPIO 或外设假定传播到另一套方案。
- 共用 PCB 必须为未选 MCU、I²C 上拉、INT、采样、PWM、故障清除和充电请求提供明确的断开或默认安全状态。
- `docs/design/pd.md` 只记录方案 B 的 `ESP32-S3 + FUSB302B` 实现；方案 A 的 USB-C/PD 记录在 `docs/design/mcu-a.md`。
