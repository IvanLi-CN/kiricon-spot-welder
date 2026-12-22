# 3V3 电源选型

本设计的所有装配方案共用同一 3V3 控制轨：统一使用 `TPS62933DRLR` 从 VBUS 同步降压产生，不随 MCU 方案切换，也不存在其他 3V3 器件选型。

## 1. TPS62933DRLR

`TPS62933DRLR` 是 TI 3.8–30 V 输入同步降压转换器，SOT583（DRL）封装，输出 0.8–22 V 可调，内部补偿，500 kHz 或 1.2 MHz 可选。本设计 3V3 控制轨设计额定电流为 **1 A**（最大负载预算 740 mA），不按器件最大输出能力设计；它给控制板的 MCU、显示、PD/模拟前端和逻辑负载提供 3V3 电源。

`TPS62933DRLR` 第 7 脚为 `SS`，没有 PG；第 7 脚按 TPS62933DRLR 数据手册的 SS 引脚要求连接。

### 1.1 3V3 负载预算

| 负载 | 设计电流 |
| --- | ---: |
| 最高负载 MCU active + Wi-Fi/BLE 峰值 | 500 mA budget |
| 显示逻辑与背光支路 | 100 mA |
| PD PHY | 10 mA class |
| 电流采样、比较器、逻辑门、传感器 | 30 mA |
| 逻辑 LED、蜂鸣器控制和裕量 | 100 mA |
| **最大负载预算** | **740 mA** |
| **3V3 设计额定电流** | **1 A** |

740 mA 是含 Wi-Fi MCU 的最高负载配置的热、瞬态和布局预算；**1 A 是 3V3 电源的设计与验收额定电流**，包含约 35% 余量。`TPS62933DRLR` 的器件输出能力不作为本设计负载要求，不得按器件满额电流设计。MCU 峰值由近端 bulk 电容和低阻 3V3 走线承担，`TPS62933DRLR` 负责平均功率与恢复。显示、PD PHY、模拟前端和逻辑门必须分别就地放置 100 nF；MCU 另放低 ESR bulk 电容。所有装配共用该 3V3 轨，首板按实际装配实测总电流和纹波。

## 2. 连接和外围初值

| 引脚/元件 | 当前连接或初值 | 约束 |
| --- | --- | --- |
| VIN | `VBUS` | 5/9/12 V；输入至少 10 µF + 100 nF |
| SW | `3V3_SW` | 连接 `L2 = 3.3 µH`（1.2 MHz 档），短而紧凑 |
| FB | `3V3_FB` | 外部分压 `Rtop=30.1 kΩ`、`Rbottom=10 kΩ`，标称 3.208 V；`C14=12 pF` 前馈 |
| RT | `GND` | 1.2 MHz 开关频率；悬空为 500 kHz |
| EN | 悬空 | TPS62933DRLR EN 内部上拉，悬空即使能；不使用 `POWER_ENABLE` |
| 型号 | `TPS62933DRLR`（无 PG） | 第 7 脚按 TPS62933DRLR 数据手册的 SS 要求处理 |
| BOOT | `3V3_BST` | 100 nF 到 SW |
| L2 | 3.3 µH（`FTC252012S3R3MBCA`） | `Irms` 1.8 A max、`Isat` 2.5 A max；1 A 负载下峰值约 1.3 A |
| CIN | 10 µF + 100 nF | 贴 VIN/GND |
| COUT | 22 µF + 100 nF | 贴 OUT/GND，按 DC bias 核对有效电容 |
| 封装 | SOT583 (DRL) | 无 PowerPAD；按 TI layout 保持 SW 短、远离 ADC/PD/RF 回流 |

3V3 掉电、VBUS 消失或 brownout 时，外部栅极驱动器、充电许可和焊接请求都必须保持关闭；不得依赖软件在掉电前撤销请求。

## 3. 验收

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 3V3 负载与纹波 | 最高负载配置下同时运行 MCU、显示、PD、ADC 和背光 | 实测总电流不超过 1 A 设计额定（预算 740 mA），纹波满足 ADC/逻辑预算 |
| 电感温升与饱和 | 1 A 连续负载、最高 VBUS 12 V | L2 不饱和、温升在规格内 |
| 3V3 负载瞬态 | MCU 峰值、刷屏、PD 和背光阶跃 | 不 brownout，输出电压恢复 |
| 3V3 热 | VBUS 最高 12 V、最大工作负载连续运行 | TPS62933DRLR 不进入热保护，输出稳定 |
| 上电与掉电 | 上电、VBUS 拔出、brownout | 3V3 失电时驱动器/充电保持关闭，无意外开启 |
| reset 与启动 | 各路负载依次启动 | MCU 和显示不误复位 |

## 4. 依据

- [TI TPS62933DRLR Datasheet SLUSEA4D](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [供电架构](../design/power.md)
- [方案 A MCU 设计](../design/mcu-a.md)
- [方案 B MCU 设计](../design/mcu-b.md)
