# MCU 选型

本项目保留三套可静态装配的方案。方案 A 使用 `CH32M030K8U7 + ESP32-C3`，方案 B 使用 `ESP32-S3FH4R2`，方案 C 只使用 `CH32M030K8U7` 并通过 I²C 驱动 OLED 显示。三套方案共用点焊功率级、充电储能和单体过压硬件保护；放电路径的过流保护按方案区分；MCU、用户交互板、PD 实现、采样归属和板间接口按方案分别定义。

## 1. 方案 A：CH32M030K8U7 + ESP32-C3

| 器件 | 位置 | 职责 |
| --- | --- | --- |
| `CH32M030K8U7` | 功率/控制板 | 电压与电流采样、I²C、焊接状态机、波形、保护联锁、充电控制和 USB-C/PD |
| `ESP32-C3` | 用户交互板 | 五向摇杆、SPI 屏幕、蜂鸣器、用户设置、状态显示和 UART |

方案 A 由 CH32M030 直接承担方案 B 中 `UCC27624DGN` 的功率驱动功能，并使用片内 USBPD0 完成 USB-PD，不装配外部栅极驱动器或外部 PD PHY；方案 B 使用独立的 `CH224Q` PD sink。放电路径不增加外部保护器件：过流检测用 CH32 片上 `ISP1/OPA3 → CMP2`（P=`ISP1` 经 OPA3，N=内部 4-bit DAC），由 `CMP2_BK_EN=1` 使能 `CMP2` 输出至 `TIM1` 刹车输入；`PA13` 用作 `CHARGE_REQ` 输出（10 kΩ 下拉）。方案 A 保留 USB（`PB0/PB1`）、UART（`PB5/PB6`）和两线 SDI（`PA2/PA3`），总压经 I²C 读 BQ25792 VBAT。

方案 A 的完整 MCU 职责、UART 和验收标准见 [方案 A MCU 设计](../design/mcu-a.md)，引脚分配见该文档第 3 节和第 4.6 节。

## 2. 方案 B：ESP32-S3FH4R2

| 器件 | 位置 | 职责 |
| --- | --- | --- |
| `ESP32-S3FH4R2` | 用户交互板 | 五向摇杆、屏幕、蜂鸣器、I²C、ADC、CH224Q 状态读取和焊接控制 |
| `DRV5055A4` ×2 | 焊笔线夹具 → 用户交互板 | 线性霍尔备选电流采样与过流保护输入 |
| `CH224Q` | 功率板 | USB Type-C/PD sink，`CFG1=24 kΩ` 默认 12 V |
| `UCC27624DGN` | 功率板 | 双通道低边输出，A/B 两组栅极驱动，每通道驱动两只并联 MOSFET |
| `LM393DGKR` | 用户交互板 | 外部过流 comparator（A 路过流，B 路 HALL_LOW_REF 低电平/夹具失效检测） |
| `UMW SN74LVC1G00DBVR` ×2 | 用户交互板 | 过流 fault latch（两只单路 NAND，SOT-23-5） |
| `SN74LVC1G11DCKR` | 用户交互板 | driver permit（单路 3 输入 AND） |


方案 B 的完整 GPIO、ADC、MCPWM、板间接口和复位边界见 [方案 B MCU 设计](../design/mcu-b.md)，引脚分配见该文档第 3 节，USB-PD 流程见 [方案 B USB PD 设计](../design/pd.md)。方案 B 的 ESP32-S3 USB Serial/JTAG 走用户交互板独立 USB-C 调试口，不复用功率板 PD USB-C 的 `D+/D−`。

## 3. 方案 C：CH32M030K8U7 单 MCU + I²C OLED

方案 C 不使用 ESP32，也不使用 UART 用户交互板；`CH32M030K8U7` 在功率/控制板上完成采样、保护、充电、USB-C/PD 和焊接控制，并通过 I²C 直接驱动 OLED 显示。功率级、栅极驱动、片上 `CMP2 → TIM1` 过流刹车和 CH32M030 引脚功能复用方案 A 的 CH32M030 部分，见 [方案 A MCU 设计](../design/mcu-a.md)。

方案 C 的 I²C OLED 与 BQ25792 共用 CH32M030 `I2C1`（`PB2/PB3`），OLED 地址 0x3C、BQ25792 地址 0x6B，见 [方案 A MCU 设计](../design/mcu-a.md) 3.12 节。

## 4. 共用安全约束

三套方案都必须满足：

- 方案 B 的千安级过流主关断由用户交互板硬件 comparator/latch/permit 生成 `DRIVER_EN_SAFE`，经板对板送到功率板 `UCC27624` 的 `ENA/ENB`，直接关闭栅极驱动，不经过 ADC、CPU、I²C、UART 或 RTOS；方案 A/C 不增加外部保护器件，过流关断由 CH32 片上 `CMP2` 经内部通路触发 `TIM1` 硬件刹车，同样不经过 CPU；
- 单体过压最终切断由 BW6103 与充电许可硬件链路完成，不依赖 MCU；
- 方案 B 的 MCU 只发出焊接或充电请求，不能绕过硬件许可；方案 A/C 的过流刹车在芯片硬件内完成，布防/撤防窗口和恢复顺序必须按 `mcu-a.md` 3.8 执行；
- 复位、掉电、brownout、下载、通信中断和未初始化状态默认关闭焊接与充电请求；
- 三套方案通过静态 BOM/DNI 或 `0 Ω` 配置选择，未选 MCU 不得作为活动总线主机；
- `0 Ω` 只用于装配选择，不用于运行时总线仲裁。

## 5. 选型对比

| 项 | 方案 A | 方案 B | 方案 C |
| --- | --- | --- | --- |
| 用户交互 MCU | ESP32-C3 | ESP32-S3FH4R2 | 无；CH32M030 直接驱动 I²C OLED |
| 功率控制 MCU | CH32M030K8U7 | ESP32-S3FH4R2 | CH32M030K8U7 |
| USB-PD | CH32M030 直接实现，见 `mcu-a.md` | [方案 B USB PD 设计](../design/pd.md) | CH32M030 直接实现 |
| USB 数据 | CH32M030 USBFS，`PB0/PB1` 接 USB-C `D+/D−` | ESP32-S3 USB Serial/JTAG（用户交互板独立调试 USB-C） | CH32M030 USBFS |
| 栅极驱动 | CH32M030 两路 LO 分组输出，每组驱动两只 MOSFET | `UCC27624DGN`，双通道输出、A/B 两组控制，每通道驱动两只并联 MOSFET | CH32M030 两路 LO 分组输出 |
| 放电路径过流保护 | CH32 片上 `ISP1/OPA3 → CMP2` → `TIM1` 内部刹车，无外部器件 | 用户交互板 LM393 → 锁存 → permit → `DRIVER_EN_SAFE` → 板对板 → 功率板 UCC27624 EN | 与方案 A 相同 |
| 高速采样 | CH32M030 ADC/定时触发 | ESP32-S3 ADC1 GPIO1 continuous DMA | CH32M030 ADC/定时触发 |
| MCU 间通信 | ESP32-C3 ↔ CH32M030 UART | 单颗 ESP32-S3，无 MCU 间控制 UART | 无 |
| 方案选择 | CH32M030、ESP32-C3 路径 | ESP32-S3、UCC27624、CH224Q 路径 | CH32M030 + I²C OLED 路径 |

## 6. 依据

- [方案 A MCU 设计与引脚分配](../design/mcu-a.md)
- [方案 B MCU 设计与引脚分配](../design/mcu-b.md)
- [方案 B USB PD 设计](../design/pd.md)
- [3V3 电源选型](ldo.md)
- [CH32M030 与 PD/栅极驱动调研](../notes/usb-pd-mcu-research.md)
- [ESP32-S3 迁移研究](../notes/esp32-s3-migration-research.md)
- [UCC27624DGN 外部栅极驱动器选型](gate-driver.md)
- [过流比较器与故障锁存选型](overcurrent.md)
