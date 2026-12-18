# 方案 A/B/C 架构基线

本项目保留三套可静态装配的方案：方案 A 为 `CH32M030K8U7 + ESP32-C3`，方案 B 为 `ESP32-S3FH4R2`，方案 C 为仅 `CH32M030K8U7` 加 I²C OLED。三套方案共用点焊功率级、充电储能和单体过压硬件保护；放电路径过流保护按方案区分：方案 A/C 用 CH32 片上 `CMP2 → TIM1` 刹车，方案 B 用功率板外部 `TLV3501 → 锁存 → permit` 链路。方案 A/B 的 3V3 使用 `TPS62933DRLR`，方案 C 使用 `TPS79933DDCR`。实际装配时只能启用一套 MCU、总线和控制信号路径。

方案 A 的完整职责、UART、采样、USB-C/PD 和引脚分配见 [方案 A MCU 设计](../design/mcu-a.md)；方案 B 的完整 GPIO、ADC、MCPWM、板间接口、复位边界和引脚分配见 [方案 B MCU 设计](../design/mcu-b.md)；方案 C 复用 `mcu-a.md` 的 CH32M030 部分，3V3 选型见 [ldo.md](../selection/ldo.md)。

方案 B 的 ESP32-S3 架构决策见 [ADR 0001](../adr/0001-esp32-s3-mcu-migration.md)；三套方案的静态装配选择和安全边界见 [ADR 0002](../adr/0002-dual-mcu-assembly-options.md)。
