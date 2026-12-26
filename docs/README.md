# kiricon-spot-welder 文档

用 2S 超级电容储能驱动电阻点焊，焊接 18650 / 21700 电池组的镍带与铜镍复合带。术语见 [GLOSSARY.md](../GLOSSARY.md)。本文只做导航；MCU 与方案边界以 [方案 A MCU 设计](design/mcu-a.md)、[方案 B MCU 设计](design/mcu-b.md) 和 ADR 为准。

## 当前方案

| 方案 | MCU | 用户交互板 | 功率控制 / PD | 设计文档 |
| --- | --- | --- | --- | --- |
| 方案 A | CH32M030K8U7 + ESP32-C3 | ESP32-C3 | CH32M030 | [mcu-a.md](design/mcu-a.md) |
| 方案 B | ESP32-S3FH4R2 | ESP32-S3FH4R2 | ESP32-S3 + UCC27624DGN + CH224Q | [mcu-b.md](design/mcu-b.md)、[pd.md](design/pd.md) |
| 方案 C | CH32M030K8U7 | 无（I²C OLED 直连 CH32） | CH32M030 | 复用 [mcu-a.md](design/mcu-a.md) 的 CH32M030 功率/控制部分 |

每次装配只启用一套方案；三套方案共用功率级、充电储能和单体过压硬件保护，放电路径的过流保护按方案区分。

## 需求与入口

| 文档 | 内容 |
| --- | --- |
| [DEVELOPMENT.md](DEVELOPMENT.md) | 开发与文档规范：selection/design/layout 边界 |
| [requirements.md](requirements.md) | 用途、焊接对象、电流档和验收判据 |
| [design/overview.md](design/overview.md) | 系统组成、能量预算与总体架构 |
| [design/mcu-a.md](design/mcu-a.md) | 方案 A：CH32M030K8U7 + ESP32-C3 的职责、UART、采样和 USB-C/PD |
| [design/mcu-b.md](design/mcu-b.md) | 方案 B：ESP32-S3FH4R2、功率板接口、ADC、MCPWM 和固件边界 |
| [design/pd.md](design/pd.md) | 方案 B 的 CH224Q PD sink、VBUS 联锁与充电流程 |
| [design/board-to-board.md](design/board-to-board.md) | 方案 A/B 板对板连接器网络表与跨板边界 |

## 设计文档

| 文档 | 内容 |
| --- | --- |
| [power.md](design/power.md) | 电源树、VBUS 输入保护、上电时序与各轨预算 |
| [input-protection.md](design/input-protection.md) | VBUS eFuse 拓扑、外围、参数计算与首板验证 |
| [gate-drive.md](design/gate-drive.md) | 方案 B 的 UCC27624DGN 栅极驱动；方案 A 见 `mcu-a.md` |
| [overcurrent-protection.md](design/overcurrent-protection.md) | 方案 B 的过流保护拓扑、锁存和许可逻辑 |
| [current-sense.md](design/current-sense.md) | 电流采样、过流判断、诊断与采样安全 |
| [trigger-and-interlock.md](design/trigger-and-interlock.md) | 触发方式、倒计时、模式联锁与故障显示 |
| [control.md](design/control.md) | 方案 B 控制需求、状态和脉冲边界；方案 A 见 `mcu-a.md` |
| [balancing-and-ovp.md](design/balancing-and-ovp.md) | 均衡、单体过压保护和不依赖 MCU 的报警 |
| [ovp-pinout.md](design/ovp-pinout.md) | 方案 B 的过压报警与充电许可 GPIO 映射 |
| [charging.md](design/charging.md) | USB-C PD 充电、BQ25792 和 TPS2553 电流路径 |
| [display.md](design/display.md) | 1.47 英寸 172×320 IPS 屏、背光与刷新 |
| [energy-storage.md](design/energy-storage.md) | 2S 超级电容组、储能与均压 |
| [welding-head.md](design/welding-head.md) | 焊笔、焊针与回路路径 |
| [pcb-layout.md](design/pcb-layout.md) | 分区、功率回路、Kelvin 与板间布局 |

## 选型

| 文档 | 内容 |
| --- | --- |
| [capacitor.md](selection/capacitor.md) | 电容选型对比 |
| [mosfet.md](selection/mosfet.md) | 放电开关选型与并联计算 |
| [freewheel-diode.md](selection/freewheel-diode.md) | 续流二极管选型与数量推导 |
| [charger.md](selection/charger.md) | 充电芯片对比 |
| [ldo.md](selection/ldo.md) | TPS62933DRLR 3V3 选型 |
| [gate-supply.md](selection/gate-supply.md) | 方案 B 栅极驱动直接使用 VBUS（12 V 标称 / 5 V 兼容）选型 |
| [protection.md](selection/protection.md) | BW6103 过压保护器件对比 |
| [input-protection.md](selection/input-protection.md) | TPS259470ARPWR VBUS eFuse 候选对比与锁定 |
| [mcu-selection.md](selection/mcu-selection.md) | 方案 A/B/C MCU、外部器件和接口对比 |
| [gate-driver.md](selection/gate-driver.md) | 方案 B 的 UCC27624DGN 外部 MOS driver 选型 |
| [overcurrent.md](selection/overcurrent.md) | LM393、SR latch、driver permit 与 DRV5055A4 Hall 夹具选型与依据 |
| [welding-head.md](selection/welding-head.md) | 焊笔实测与评价 |

## 笔记

| 文档 | 内容 |
| --- | --- |
| [open-questions.md](notes/open-questions.md) | 验证清单与待实测项 |
| [migration-baseline.md](notes/migration-baseline.md) | 方案 A/B/C 架构基线与接口边界 |
| [esp32-s3-migration-research.md](notes/esp32-s3-migration-research.md) | ESP32-S3 替代 MCU、外设、GPIO 与封装脚核对 |
| [usb-pd-mcu-research.md](notes/usb-pd-mcu-research.md) | CH32M030 与其他 PD MCU 调研 |
| [optocoupler-research.md](notes/optocoupler-research.md) | 单体过压报警隔离方案调研 |
| [open-source-research.md](notes/open-source-research.md) | 开源点焊机电路与方案比较 |
| [current-and-energy.md](notes/current-and-energy.md) | 电流采样、熔断、电容 Rds(on) 与能量计算 |

## ADR

| 文档 | 内容 |
| --- | --- |
| [ADR 0001](adr/0001-esp32-s3-mcu-migration.md) | 方案 B 的 ESP32-S3、PD sink（CH224Q）、外部栅极驱动和保护边界 |
| [ADR 0002](adr/0002-dual-mcu-assembly-options.md) | 方案 A/B/C 的静态装配选择与共用安全边界 |

## 阅读顺序

新接手：`requirements.md` → `design/overview.md` → 按实际装配方案阅读 `design/mcu-a.md` 或 `design/mcu-b.md` → 对应模块。

架构与引脚：先按实际装配方案阅读对应 MCU 文档；方案 A 见 `mcu-a.md` 第 3、4 节，方案 B 见 `mcu-b.md` 第 3 节，方案 C 复用 `mcu-a.md` 的 CH32M030 部分。板对板连接器网络以 [board-to-board.md](design/board-to-board.md) 为准。
