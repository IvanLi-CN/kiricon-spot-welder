# 文档导航

用 2S 超级电容储能驱动电阻点焊，焊接 18650 / 21700 电池组的镍带与铜镍复合带。术语见 [GLOSSARY.md](../GLOSSARY.md)。本文只做导航；当前 ESP32-S3 接口以 `design/pinout.md`、`design/mcu.md`、ADR 0001 和对应选型文档为准。

## 文档分类

| 目录 | 用途 | 什么时候看 |
| --- | --- | --- |
| [requirements.md](requirements.md) | 目标、焊接对象、验收判据 | 判断要不要做 |
| `design/` | 总体设计与各模块设计 | 实现时 |
| `selection/` | 器件选型对比与结论 | 采购前 |
| `notes/` | 阶段性结论、分析、待验证项 | 追溯判断依据 |
| `adr/` | 难逆转的架构决策 | 变更边界与审查 |

## 设计文档

| 文档 | 内容 |
| --- | --- |
| [overview.md](design/overview.md) | 系统架构、能量预算、回路预算、脉冲策略、续航 |
| [power.md](design/power.md) | USB-C/PD 输入、电源树、SYS、TPS62162 3V3_CTRL、TPS61089 GATE_VCC、启动顺序 |
| [pinout.md](design/pinout.md) | ESP32-S3FH4R2 QFN56 完整 GPIO/封装脚分配 |
| [energy-storage.md](design/energy-storage.md) | 电容组、放电开关、铜排、安全泄放 |
| [gate-drive.md](design/gate-drive.md) | UCC27624 外部 MOS driver、Kelvin 源极、关断钳位 |
| [charging.md](design/charging.md) | BQ25792 + TPS2553DRVR 充电方案、寄存器、外围、充电时间 |
| [balancing-and-ovp.md](design/balancing-and-ovp.md) | BW6103、单体报警、均衡与硬件过压保护 |
| [control.md](design/control.md) | 控制需求、状态和脉冲边界；具体 MCU 接口见 `mcu.md` |
| [mcu.md](design/mcu.md) | ESP32-S3 外设、ADC1、MCPWM、FUSB302B、固件边界 |
| [pd.md](design/pd.md) | FUSB302B、PD policy engine、VBUS 联锁 |
| [display.md](design/display.md) | 172×320 屏接口、SPI 引脚、背光供电、刷新与显存 |
| [current-sense.md](design/current-sense.md) | INA240 电流采样、Joule 计量、自校准与外部过流比较器 |
| [welding-head.md](design/welding-head.md) | 焊笔、焊针、压紧 |
| [trigger-and-interlock.md](design/trigger-and-interlock.md) | 接触检测、AUTO 模式、时序、状态机、提示音、保护动作 |
| [pcb-layout.md](design/pcb-layout.md) | 叠层与铜厚、功率路径、四线检测与 Kelvin、栅极与续流回路、地平面、EMC、检查清单 |

## 选型文档

| 文档 | 内容 |
| --- | --- |
| [capacitor.md](selection/capacitor.md) | 电容选型对比 |
| [mosfet.md](selection/mosfet.md) | 放电开关选型与并联计算 |
| [freewheel-diode.md](selection/freewheel-diode.md) | 续流二极管选型与数量推导 |
| [charger.md](selection/charger.md) | 充电芯片对比 |
| [ldo.md](selection/ldo.md) | TPS62162DSG 3V3_CTRL 选型与验收 |
| [gate-supply.md](selection/gate-supply.md) | TPS61089RNR 10 V GATE_VCC 选型与验收 |
| [protection.md](selection/protection.md) | BW6103 过压保护器件对比 |
| [mcu.md](selection/mcu.md) | ESP32-S3 与外部器件锁定、历史 MCU 比较和资源分配 |
| [gate-driver.md](selection/gate-driver.md) | UCC27624DGN 外部 MOS driver 选型 |
| [overcurrent.md](selection/overcurrent.md) | TLV3501、SR latch、driver permit 选型 |
| [welding-head.md](selection/welding-head.md) | 焊笔实测与评价 |

## 笔记

| 文档 | 内容 |
| --- | --- |
| [open-source-research.md](notes/open-source-research.md) | 开源项目调研 |
| [current-and-energy.md](notes/current-and-energy.md) | 电流口径与能量计算 |
| [open-questions.md](notes/open-questions.md) | 待验证项；ESP32-S3、外部 driver、PD 与硬件保护的当前验证清单 |
| [esp32-s3-migration-research.md](notes/esp32-s3-migration-research.md) | ESP32-S3、MCPWM、ADC 与 FUSB302B 迁移依据 |
| [migration-baseline.md](notes/migration-baseline.md) | 当前 ESP32-S3 架构基线与接口边界 |

## 架构决策

| 文档 | 内容 |
| --- | --- |
| [ADR 0001](adr/0001-esp32-s3-mcu-migration.md) | MCU、PD PHY、外部栅极驱动、过流关断与 GPIO 分配边界 |

## 阅读顺序

新接手：`requirements.md` → `design/overview.md` → `design/pinout.md` → 对应模块。

采购：`selection/` 各篇。

怀疑某个数字：`notes/`，并回到对应设计文档和选型依据核对。

架构与引脚：先读 [ADR 0001](adr/0001-esp32-s3-mcu-migration.md)，再以 [pinout.md](design/pinout.md) 为当前 GPIO 唯一来源。
