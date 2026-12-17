# 3V3 电源选型

方案 A 与方案 B 都带 ESP32，3V3 由 `TPS62933` 同步降压产生；方案 C 不带 ESP32，只由 `CH32M030K8U7` 通过 I²C 驱动 OLED 显示，3V3 由 `TPS79933DDCR` 线性稳压器产生。三套方案都从 `SYS` 取电，`SYS` 正常范围按 BQ25792 输出设定。

## 1. 方案 A / 方案 B：TPS62933

`TPS62933` 是 TI 3.8–30 V 输入、3 A 连续输出的同步降压转换器，SOT583（DRL）封装，输出 0.8–22 V 可调，内部补偿，500 kHz 或 1.2 MHz 可选。它替代原先的 1 A 降压器件，为方案 A 的 `CH32M030K8U7 + ESP32-C3` 与方案 B 的 `ESP32-S3FH4R2`、显示、FUSB302B、INA240、TLV3501 和逻辑负载提供余量。

`TPS62933` 基础型号第 7 脚为 `SS`，没有 PG；需要把 `POWER_OK` 送入硬件许可逻辑时，选用引脚兼容的 `TPS62933P`（第 7 脚为 `PG`）。两种型号的其余引脚和外围相同。

| 参数 | 值 |
| --- | --- |
| 输入 | `SYS` 3.8–6.04 V（3.75 V 低于器件 UVLO，按掉电处理） |
| 输出 | 3.3 V / 3 A |
| 开关频率 | 1.2 MHz（`RT` 接 GND；或 500 kHz 时 `RT` 悬空） |
| 反馈 | `VFB = 0.8 V`；`Rtop = 31.6 kΩ`（E96）、`Rbottom = 10 kΩ`（E24），名义输出 `0.8 × (1 + 31.6/10) = 3.328 V` |
| 电感 | 2.2 µH（1.2 MHz 档），饱和电流 ≥ 4 A |
| 输入电容 | 10 µF + 100 nF，紧贴 VIN/GND |
| 输出电容 | 22 µF + 100 nF，按 DC bias 校核有效电容 |
| `BOOT` | 100 nF，接 SW 与 BOOT |
| `EN` | `POWER_ENABLE`，10 kΩ 下拉，默认关闭 |
| `PG` | `TPS62933P` 开漏输出，4.7 kΩ 上拉至 3V3，送 `POWER_OK` |

`POWER_OK` 只表示控制电源有效，不能取代单体报警或充电器状态；`MAIN_REQ`/`AUX_REQ` 不能绕过 `POWER_OK`、`CELLS_OK` 和 PD 许可。

### 1.1 3V3 负载预算

方案 B 的 3V3 预算如下；方案 A 使用同一 `TPS62933`，其 CH32M030、ESP32-C3、屏幕和蜂鸣器负载需要在首板实测，不能直接套用 ESP32-S3 的峰值假设。

| 负载 | 方案 B 设计电流 |
| --- | ---: |
| ESP32-S3FH4R2 active + Wi-Fi/BLE 峰值 | 500 mA budget |
| LCD 逻辑与背光支路 | 100 mA |
| FUSB302B | 10 mA class |
| INA240、TLV3501、74LVC、传感器 | 30 mA |
| 逻辑 LED、蜂鸣器控制和裕量 | 100 mA |
| **总设计预算** | **740 mA** |

3 A 是 regulator 的额定上限；ESP32 峰值电流仍由近端 bulk 电容和低阻 3V3 走线承担，`TPS62933` 负责平均功率与恢复。屏逻辑、FUSB302B、INA240、TLV3501 和逻辑门必须分别就地放置 100 nF。

## 2. 方案 C：TPS79933DDCR

方案 C 不使用 ESP32，只保留 `CH32M030K8U7` 功率/控制 MCU 和 I²C OLED 显示，因此 3V3 负载显著低于方案 A/B。3V3 使用 `TPS79933DDCR`：200 mA、固定 3.3 V、低噪声 LDO，SOT-23-THIN 5 脚（DDC）封装，输入 2.7–6.5 V。

| 参数 | 值 |
| --- | --- |
| 输入 | `SYS` 3.75–6.04 V；输出 3.3 V 时需满足 `VIN ≥ 3.3 V + 压差`，本设计 SYS 余量充足 |
| 输出 | 3.3 V / 200 mA |
| 压差 | 100 mV（典型，200 mA 条件下） |
| 静态电流 | 40 µA（典型） |
| 输出电容 | 2.2 µF 低 ESR，就近放置；输入 1 µF + 100 nF |
| 噪声抑制 | `NR` 脚接 10 nF 到 GND |
| 使能 | `EN` 接 `POWER_ENABLE`，10 kΩ 下拉，默认关闭 |
| PG | 无 PG 引脚；方案 C 不依赖外部 `POWER_OK`，由 CH32M030 的 POR/电源监控判断 3V3 是否有效 |

方案 C 的负载预算按下列项目核算，首板必须实测总电流低于 200 mA 并有 ≥50% 余量：

| 负载 | 设计预算 |
| --- | ---: |
| CH32M030K8U7（含内部 LDO、核心、预驱静态） | 50 mA |
| I²C OLED 模块（含电荷泵和背光限流） | 60 mA |
| I²C 上拉、按键、状态指示 | 15 mA |
| 余量 | 75 mA |
| **总设计预算** | **200 mA** |

LDO 功耗为 `(SYS - 3.3 V) × I_LDO`；在 SYS=6.04 V、200 mA 时约 0.55 W，SOT-23-THIN 封装的温升必须按实际负载和敷铜核算，不能长期满载。方案 C 的 3V3 轨只供 CH32M030、I²C OLED 和本地逻辑，不连接方案 A/B 的 ESP32 或 UCC27624。

## 3. 供电边界

| 方案 | 3V3 来源 | 3V3 负载 | 额外栅极电源 |
| --- | --- | --- | --- |
| 方案 A | `TPS62933` | CH32M030、ESP32-C3、显示、蜂鸣器、传感器 | CH32M030 `VDD8` 由内部 LDO 从 `VHV` 生成 |
| 方案 B | `TPS62933`（`TPS62933P` 提供 PG） | ESP32-S3、FUSB302B、显示、INA240、TLV3501、逻辑 | `TPS61089RNR` 10 V `GATE_VCC` |
| 方案 C | `TPS79933DDCR` | CH32M030、I²C OLED、本地逻辑 | CH32M030 `VDD8` 由内部 LDO 从 `VHV` 生成 |

`TPS79933DDCR` 是 LDO，不能与 `TPS62933` 混用：方案 C 不能装配 ESP32，也不能把 `TPS62933` 的 3 A 输出预算套到 200 mA LDO 上。`POWER_OK` 无效、VBUS 消失、`POWER_ENABLE` 关闭或 3V3 brownout 时，外部 driver、充电许可和焊接请求都必须保持关闭。

## 4. 验收

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 方案 A/B 3V3 负载瞬态 | Wi-Fi 发射、刷屏、PD、ADC、背光并行 | ESP32 不 brownout，输出纹波满足 ADC/RF 预算 |
| 方案 A/B 3V3 热 | SYS=6.04 V、740 mA 连续运行 | TPS62933 不进入热保护，输出稳定 |
| 方案 B PG/EN | 上电、VBUS 拔出、brownout | `POWER_OK=0`，driver/充电关闭 |
| 方案 C 3V3 电流 | CH32 + OLED + 按键 + 通信并行 | 总电流 <200 mA，留 ≥50% 余量 |
| 方案 C LDO 热 | SYS 最高、最大实测负载 | 结温在 TPS79933 限值内，不热关断 |
| 方案 C 纹波/启动 | OLED 刷新、I²C 通信、上电 | CH32M030 和 OLED 不误复位 |

## 5. 官方依据

- [TI TPS62933 Datasheet SLUSEA4D](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [TI TPS799 Datasheet SBVS056L](https://www.ti.com/lit/ds/symlink/tps799.pdf)
- [方案 A MCU 设计](../design/mcu-a.md)
- [方案 B MCU 设计](../design/mcu-b.md)
- [电源架构](../design/power.md)
