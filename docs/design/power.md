# 供电架构

本文保留输入、储能、充电、控制电源、栅极驱动电源和焊接瞬态的详细预算。3V3 控制轨统一使用 `TPS62933DRLR` 从 VBUS 取电，所有装配方案共用；方案 B 的 `UCC27624DGN` VDD 直接使用 `VBUS`（12 V 标称、5 V 兼容），方案 A/C 使用 CH32M030 内部 `VDD8` LDO，具体接口见 [栅极驱动电源选择](../selection/gate-supply.md) 和对应 MCU 文档。

## 1. 输入规格

| 项 | 值 |
| --- | --- |
| 接口 | 12 V 电源输入，兼容非 PD 使用；5 V 输入必须能工作 |
| VBUS | 12 V 标称；PD 5/9/12 V；非 PD 12 V 直接输入 |
| 输入电压上限 | **12 V 工作上限**；PD 只允许 5/9/12 V，15/20 V PDO 必须拒绝；非 PD 输入也不得超过 12 V |
| 输入电流 | 由输入源能力、PDO、线缆和适配器限制；5 V 需支持至少 3 A |
| 必须支持 | **5 V 输入也要能工作**；方案 B 5 V 下栅极驱动按 5 V 能力工作，不依赖升压；方案 A/C 5 V 下只能充电/显示，焊接由软件联锁禁止 |
| 保护 | VBUS 入口 D16 TVS + TPS259470ARPWR eFuse（OVP/OCP/反向阻断）；后级 BQ25792 电源路径控制 |

### 1.1 VBUS 输入保护拓扑

输入保护锁定为 `TPS259470ARPWR` eFuse，位于连接器与所有板内负载之间。`VBUS_UNSAFE` 是连接器侧和 eFuse 输入侧，`VBUS` 是 eFuse 输出后的受保护母线；`D16` TVS 并接在 `VBUS_UNSAFE` 对地，eFuse 串到 `VBUS`。

```text
USB-C VBUS / 12V 输入（VBUS_UNSAFE）
  ├── D16 TVS ── GND
  ├── C_IN 10 µF + 100 nF ── GND
  └── TPS259470ARPWR pin 5 (IN)
              └── pin 6 (OUT) ── VBUS
                    ├── BQ25792 VBUS
                    ├── TPS62933DRLR VIN
                    ├── UCC27624DGN VDD（方案 B）
                    ├── CH32M030 VHV（方案 A/C）
                    └── PD sink 控制器 VHV/VBUS（方案 B）
```

UVLO/OVLO 使用 `R1=390 kΩ`、`R2=110 kΩ`、`R3=47 kΩ` 三电阻分压，得到约 4.18 V UVLO 和 13.97 V OVLO；`RILM=750 Ω` 设限流约 4.45 A；`C_DVDT=2.2 nF` 设软启动约 13 ms；`C_ITIMER=2.2 nF` 设过流消隐约 2 ms。完整外围、计算和首板验证见 [VBUS 输入保护设计](input-protection.md)，选型对比见 [VBUS 输入保护选型](../selection/input-protection.md)。

方案 B 中 `CH224Q` 作为独立 USB-C PD sink，默认通过 `CFG1=24 kΩ` 请求 12 V，ESP32-S3 只通过 I²C 读取状态并用 BQ25792 VBUS ADC 确认实际 VBUS；方案 A/C 的 PD 由 CH32M030 `USBPD0` 承担，见 [mcu-a.md](mcu-a.md)。PD 协商（如有）、VBUS 确认和充电许可完成前，BQ25792 的充电请求与 TPS2553 ×3 辅助通路均保持关闭。


3V3 控制轨为所有控制板负载共用；各装配方案的电源脚和去耦约束见对应 MCU 文档，统一 3V3 选型见 [ldo.md](../selection/ldo.md)。

## 2. 电源树

```mermaid
flowchart TB
  USB["USB-C / 12V 输入"] --> VBUS_UNSAFE["VBUS_UNSAFE"]
  VBUS_UNSAFE -.-> TVS["D16 TVS 到 GND"]
  VBUS_UNSAFE --> EFUSE["TPS259470ARPWR\nOVP/OCP/反向阻断"]
  EFUSE --> VBUS["VBUS 12V 标称 / 5V 兼容"]
  VBUS --> CHG["BQ25792\n升降压充电"]
  VBUS --> CTRL["TPS62933DRLR\n3V3 / 1A"]
  CHG --> SYS["SYS 2.5-6.04V"]
  SYS --> AUX["TPS2553 ×3\nSYS→BAT 辅助通路"]
  VBUS --> GATE_B["栅极驱动 VDD（方案 B）\nUCC27624 VDD = VBUS"]
  VBUS --> GATE_AC["栅极驱动电源（方案 A/C）\nVHV → CH32 VDD8 内部 LDO"]
  CTRL --> LOAD["控制板 MCU、显示、\nPD/模拟前端、逻辑"]
  AUX --> CAP["2S 825F\n5.9V 工作点"]
  GATE_B --> DRV["栅极驱动级\n按装配方案"]
  GATE_AC --> DRV
  CHG --> CAP
  CAP --> MOS["4× HYG006\n放电开关"]
  CAP --> BAL["BW6103\n均衡与过压保护"]
  DRV --> MOS
```

| 轨 | 电压 | 来源 | 负载 | 说明 |
| --- | --- | --- | --- | --- |
| `VBUS` | 12 V 标称；PD 5/9/12 V；非 PD 12 V | `VBUS_UNSAFE` 经 TPS259470ARPWR eFuse 输出 | BQ25792、PD/控制上游、方案 B 栅极驱动 VDD | 焊接电流不经此轨；5 V 输入必须能工作 |
| `SYS` | 2.5–6.04 V | BQ25792 | TPS2553 ×3 | `VSYSMIN=2500 mV`（不低于预充阈值的合法最小值）；SYS 最低 2.5 V，高于 2.5 V 后跟随 VBAT |
| `3V3` | 3.3 V / 1 A（网表标称 3.208 V） | `TPS62933DRLR`（VBUS 输入） | 控制板 MCU、显示、PD/模拟前端、逻辑 | 由 VBUS 降压；所有装配共用 `TPS62933DRLR` |
| `VBUS`（方案 B 栅极驱动）/ `VDD8` | 方案 B：VBUS 5/9/12 V（12 V 标称，5 V 兼容）；方案 A/C：CH32M030 内部 LDO 5/8 V | 方案 B：VBUS 直供 UCC27624DGN；方案 A/C：`VHV → VDD8` 内部 LDO | 方案 B：UCC27624DGN；方案 A/C：CH32M030 LO0/LO1 | 方案 B 不增加独立栅极电源转换器；与 3V3 分开供电和回流 |
| `BAT` | 5.9 V 工作点 | BQ25792 + TPS2553 ×3 | 4 只放电 MOSFET、均衡与过压保护 | 主储能回路 |
| `PACK_P/PACK_N` | 约 5.9 V | 2S 超级电容组 | 焊笔、MOSFET、续流二极管 | 不给控制电源供电 |

## 3. SYS 与储能电容组

BQ25792 是 VBUS 输入（USB-C 或非 PD 12 V）到 2S 超级电容的升降压充电器；`SYS` 供给 TPS2553 ×3 辅助通路，3V3 控制 buck 直接由 VBUS 供电，方案 A/C 的 `VDD8` 由 CH32M030 从 `VHV` 内部 LDO 生成。电容组经主充电路径与 TPS2553 ×3 辅助路径达到 5.9 V 工作点。`VREG`、`VBAT_LOWV`、`VSYSMIN` 和充电定时器必须由 MCU 在允许充电前写入并回读确认；`VSYSMIN=2500 mV`，规则是不低于预充阈值并取最小合法值。

电容组按 2S、约 825 F、5.9 V 工作点计算，焊接主回路预算仍为：

| 项 | 设计值 |
| --- | ---: |
| 稳态工作点 | 5.9 V |
| 目标总压下限 | 2.5 V（VSYSMIN），低于此值固件拒绝焊接；实际阈值由工艺试验确定 |
| 单只等效容量 | 约 1650 F |
| 2S 等效容量 | 约 825 F |
| 电容 ESR 预算 | 约 0.56 mΩ |
| 功率 MOSFET 四并等效 | 约 0.1125 mΩ @10 V gate |
| 铜排与电极杆 | 约 1.0 mΩ |
| 电极接触 | 约 1.0 mΩ |
| 全环路理论值 | 约 2.67 mΩ |

1200 A、6 ms 的 MOSFET 导通损耗按四并 0.1125 mΩ 约为 162 W，单脉冲能量约 0.97 J；短路校准工况 2210 A、6 ms 的 MOSFET 总损耗约 3.3 J。此处热和能量预算不依赖 MCU 型号，仍需按首板实测的 Rds、均流、ESR 和焊笔阻值复核。

## 4. 3V3：TPS62933DRLR

`TPS62933DRLR` 是 TI 3.8–30 V 输入同步降压转换器，SOT583（DRL）封装，输出可调；本设计 3V3 控制轨最大负载预算为 740 mA，设计额定电流取 **1 A**（含约 35% 余量），不按器件最大输出能力设计。1.2 MHz 档使用网表 `L2 = 3.3 µH`。3V3 控制轨由 VBUS（5/9/12 V）直接供电；选定 `TPS62933DRLR`（无 PG），第 7 脚按数据手册 SS 引脚要求连接。3V3 为所有装配方案共用，首板按实际装配实测总电流和纹波确认。

### 4.1 连接和初始外围

| 引脚/元件 | 当前连接或初值 | 约束 |
| --- | --- | --- |
| VIN | `VBUS` | 5/9/12 V；输入至少 10 µF + 100 nF |
| SW | `3V3_SW` | 连接 `L2 = 3.3 µH`（1.2 MHz 档），短而紧凑 |
| FB | `3V3_FB` | 外部分压 `Rtop=30.1 kΩ`、`Rbottom=10 kΩ`，标称 3.208 V；`C14=12 pF` 前馈 |
| RT | `GND` | 1.2 MHz 开关频率；悬空为 500 kHz |
| EN | 悬空 | TPS62933DRLR EN 内部上拉，悬空即使能；不使用 `POWER_ENABLE` |
| 型号 | `TPS62933DRLR`（无 PG） | 第 7 脚按 TPS62933DRLR 数据手册的 SS 要求处理 |
| BOOT | `3V3_BST` | 100 nF 到 SW |
| L2 | 3.3 µH（`FTC252012S3R3MBCA`） | `Irms` 1.8 A max、`Isat` 2.5 A max；1 A 负载下峰值约 1.3 A，满足满载峰值要求。已知风险：`Isat` 低于 TPS62933 `IHS_LIMIT` 最小 4.2 A，输出短路或严重过载时电感可能饱和；依靠谷值限流和 hiccup，不满足 TI 的“短路不饱和”理想建议，作为已接受风险记录 |
| CIN | 10 µF + 100 nF | 贴 VIN/GND |
| COUT | 22 µF + 100 nF | 贴 OUT/GND，按 DC bias 核对有效电容 |
| 封装 | SOT583 (DRL) | 无 PowerPAD；按 TI layout 保持 SW 短、远离 ADC/CH224Q/RF 回流 |

充电许可逻辑只由单体过压报警和充电请求决定；单一 `CHARGE_REQ` 不能绕过 `CELLS_OK` 和 PD 许可。3V3 掉电时 74LVC08 无供电，后级 HIZ/EN 必须保持默认关闭，并在首板上电/掉电测试中验收。

### 4.2 3V3 负载预算

| 负载 | 设计电流 |
| --- | ---: |
| 最高负载 MCU active + Wi-Fi/BLE 峰值 | 500 mA budget |
| 显示逻辑与背光支路 | 100 mA |
| CH224Q 接口/上拉 | 10 mA class |
| 电流采样、比较器、逻辑门、传感器 | 30 mA |
| 逻辑 LED、蜂鸣器（含驱动）和裕量 | 100 mA |
| **最大负载预算** | **740 mA** |
| **3V3 设计额定电流** | **1 A** |

740 mA 是含 Wi-Fi MCU 的最高负载配置的热、瞬态和布局预算；**1 A 是 3V3 电源的设计与验收额定电流**，包含约 35% 余量。TPS62933DRLR 的器件输出能力不作为本设计负载要求，不得按器件满额电流设计。MCU 峰值由近端 bulk 电容和低阻 3V3 走线承担，TPS62933DRLR 负责平均功率与恢复。显示、CH224Q 接口/上拉、模拟前端和逻辑门必须分别就地放置 100 nF；MCU 另放低 ESR bulk 电容。所有装配共用该 3V3 轨，首板按实际装配实测总电流和纹波。

### 4.3 控制地与模拟地

Wi-Fi 射频回流、ADC 模拟回流、CH224Q CC/I²C 和 gate driver 回流不能共用高 $di/dt$ 的功率路径。功率板网表按实际原理图以 `GND` 为地网络；`AGND` 是 Layout 上的本地模拟回流分区，不作为必须的独立网表网络。GND/AGND 的分配、Kelvin 走线和单点汇接由 Layout 把控：INA240 的 `GND/REF1/REF2/NC`、分压下臂、VS 去耦和触点检测回流在布局上集中到该模拟回流区，并在电容组负极/功率回流端单点汇入 `GND`。方案 B 的用户交互板只有一张 `GND` 地网：ESP32、显示、摇杆、蜂鸣器、LM393/Hall 分压/平均网络、过流保护逻辑（UOC2/UOC3）和 ADC 滤波回流都接该 `GND`。布局上把模拟回流与数字/射频回流分区，并在板对板连接器/ADC 附近单点汇合；不得在用户交互板另建 `AGND` 网络。板对板连接器只传 `GND`，在功率板端接 `GND`，与功率板 `AGND` 同点。Kelvin 源极回流属于 `GND`，按布局要求在单点汇入功率回流端，见 [gate-drive.md](gate-drive.md)。

## 5. 栅极驱动电源：方案 B 直接使用 VBUS

方案 B 不增加独立栅极电源转换器。单颗 `UCC27624DGN` 的 VDD（pin 6）直接连接 VBUS，栅极驱动电压 `Vgs = VBUS`；VBUS 工作上限锁定为 12 V，不允许 15/20 V 输入：

- 12 V 标称输入：`Vgs = 12 V`，在 HYG006 的 ±20 V 栅极耐压和 18 V 栅极钳位范围内；UCC27624 VDD 12 V 在 4.5–26 V 工作范围内。
- 5 V 输入：`Vgs = 5 V`，UCC27624 VDD 仍高于 4.5 V 工作下限；MOSFET 使用数据手册 @4.5 V 的 `Rds(on)` 规格（0.61 mΩ typ / 0.75 mΩ max），比 12 V 时高，但满足“5 V 下能工作”的要求。
- 非 PD 12 V 输入不经过 PD 协商，VBUS 直接为 UCC27624 和 BQ25792 供电；CH224Q 只做 Type-C/PD sink 检测，不参与栅极供电。

| 项 | 当前值/要求 |
| --- | --- |
| VDD | VBUS，12 V 标称；5 V 必须能工作 |
| 负载 | 1× UCC27624DGN（双通道，各驱动两只 HYG006 栅极动态充放电） |
| 去耦 | UCC27624 VDD 就近 10 µF + 100 nF；VBUS 入口 bulk 按 5 V 瞬态实测补充 |
| 栅极钳位 | 每只 MOSFET 保留 18 V 栅极钳位，锁定为 `MM5Z18V`（SOD-523，18 V）；12 V 输入时验证栅极振铃不超过 ±20 V；不适用于 20 V VBUS |
| 5 V 余量 | 5 V 输入时 UCC27624 VDD 在栅极充电脉冲下不得低于 4.5 V；不足时增加本地 bulk 或限制重复率，不增加升压 |
| 保护 | VBUS 入口 TPS259470ARPWR eFuse（OVLO 13.97 V、ILIM 4.45 A、反向阻断）+ D16 TVS；后级 BQ25792 电源路径控制；UCC27624 内部 UVLO 在 VDD 不足时保持输出低 |

`UCC27624 VDD` 不连接 3V3 控制轨，不从焊接 MOSFET drain/source 直接取电。栅极供电短路、过流和热关断不得让 `DRIVER_EN_SAFE` 变为有效；UCC27624 UVLO 时输出保持低。

## 6. PD、VBUS 与充电流程（方案 B）

本节按方案 B 的 `ESP32-S3FH4R2 + CH224Q` 编写。方案 A/C 的 USB-C/PD 由 CH32M030 `USBPD0` 承担，充电请求为 `PA13`；`VHV` 取自 USB-C VBUS，USB 拔出时 `VHV` 和 `3V3` 掉电，且 VBUS 低于约 8.8 V 时 `VDD8` 达不到 8 V（与是否经过 PD 协商无关；非 PD 12 V 直接输入只要 VBUS 足够即可），焊接必须由软件联锁禁止，详见 [mcu-a.md](mcu-a.md) 3.1、3.11 节。方案 C 复用方案 A 的 CH32M030 部分。

CH224Q 的 `CFG1=24 kΩ` 默认请求 12 V，`CFG2/SCL`、`CFG3/SDA` 与 BQ25792 共用 GPIO17/18 I²C；BQ25792 的 16-bit VBUS ADC（`REG35_VBUS_ADC`，1 mV/LSB）也通过同一 I²C 读取。BQ25792 `INT#`（pin 21）不连接，GPIO13 不分配；固件每 50 ms 通过 I²C 轮询 BQ25792 状态和 `FLAG` 寄存器。CH224Q 的 `PG` 当前不连接。CH224Q 内置 OVP 不能替代 `TPS259470ARPWR` 的 13.97 V OVLO、限流和反向阻断，VBUS 仍需外部 OVP/反灌保护并配合 BQ25792 电源路径控制。

PD 适配器流程必须满足：

1. CH224Q 检测 attach 并自动完成 Type-C/PD 握手，默认请求 12 V；
2. ESP32 通过 I²C 读取 CH224Q 状态、当前档位和最大电流；
3. ESP32 通过 I²C 读取 BQ25792 VBUS ADC 确认实际 VBUS ≤12 V；
4. VBUS、CH224Q 状态、BQ25792、`CELLS_OK` 和硬件许可均正常后才允许充电；
5. detach、Hard Reset、VBUS 异常、I²C 故障或 brownout 时撤销 GPIO14 `CHARGE_REQ`。

非 PD 12 V 直接输入跳过 PDO 请求步骤，也不要求 CH224Q 的 Type-C CC attach；ESP32 通过 BQ25792 VBUS ADC 实测 VBUS 为 12 V 或 5 V 后，从第 4 步继续。USB-C 非 PD 路径仍可由 CH224Q 检测 CC attach，但不要求 PD 消息。

BQ25792 上电后的 2S 默认值可能高于本项目 6.0 V 工作点，因此启动顺序固定为：

| 步骤 | 动作 |
| ---: | --- |
| 1 | 插入 USB-C 或 12 V 输入，VBUS 建立；USB-C 路径由 CH224Q 检测 attach 并自动完成 PD 握手（默认 12 V）；非 PD 12 V 直接输入不依赖 CC attach，用 BQ25792 VBUS ADC 确认输入 |
| 2 | TPS62933DRLR 建立 3V3，ESP32 启动；`CHARGE_REQ` 外部下拉保持低 |
| 3 | ESP32 通过 I²C 先清 `EN_CHG=0`，再写 `VREG=6.0 V`、`VBAT_LOWV=15%`、`VSYSMIN=2500 mV` 和定时器策略 |
| 4 | 回读关键寄存器，与写入值不一致则停在安全态，绝不执行下一步 |
| 5 | 确认 VBUS、`CELLS_OK`、充电器状态和单体报警均正常 |
| 6 | 配置确认后将 `EN_CHG` 置 1，再置位 GPIO14 `CHARGE_REQ`，经 74LVC08 形成 `CHARGE_OK`，同时驱动 `BQ_CE_DRV → BQ25792 本地 HIZ 逻辑转换 → CHG_ILIM_HIZ`（释放 HIZ，见 [charging.md](charging.md) §8.2）和 TPS2553 EN |
| 7 | 电容组达到 5.9 V 且总压/温度/故障检查通过，才允许焊接 |

拔掉 USB 时 VBUS、CH224Q 和控制电源失效，GPIO14 由外部下拉撤销请求；充电许可逻辑、TPS2553 和 BQ25792 HIZ 默认关闭。焊接储能电容仍可能带电，但它不应反向给控制板或 driver 供电。

## 7. 充电与均衡接口

BQ25792、TPS2553、2S 电容组、BW6103 均衡和单体过压硬件许可保持各自职责，细节见 [charging.md](charging.md) 和 [balancing-and-ovp.md](balancing-and-ovp.md)。`CELL1_OV_N`、`CELL2_OV_N` 由 74LVC08 第一门形成 `CELLS_OK`，与 `CHARGE_REQ`（方案 B GPIO14；方案 A/C PA13）在第二门相与形成 `CHARGE_OK`；第 3 门直接缓冲驱动 TPS2553 EN，第 4 门输出 `BQ_CE_DRV` 送 BQ25792 本地 HIZ 逻辑转换（见 [charging.md](charging.md) §8.2）控制 `CHG_ILIM_HIZ`，BQ25792 CE 直接接地。MCU 只发一个 `CHARGE_REQ` 请求，不能绕过硬件停充。

均衡电流、单体报警输出和 HIZ 本地逻辑实际电平仍须按首板实测验证；HIZ 本地逻辑的完整拓扑和默认状态见 [charging.md](charging.md) §8.2。控制电源与单体本地参考之间的转换不能通过 MCU 软件代替。

## 8. 焊接瞬间

控制电源应与焊接储能回路隔离。焊接时 `VBUS`（方案 B 栅极驱动电源）、`3V3`、CH224Q 和 ADC 参考不应因电容组 ESR 或母排压降掉电；功率板网表以 `GND` 为地网络，`AGND` 是 Layout 上的本地模拟回流分区，GND/AGND 分配和 Kelvin 源极回流按布局要求单点汇入 `GND`，用户交互板使用单一 `GND`，经板对板在功率板电容组负极/功率回流端汇接。

| 项 | 设计判断 |
| --- | --- |
| 电容组压降 | 每次焊接按电荷预算为毫伏级，需实测 |
| gate driver 供电 | 方案 B 来自 VBUS（12 V 标称、5 V 兼容），方案 A/C 来自 USB-C VBUS/VHV 内部 LDO；均不与焊接 MOSFET drain 直接共阻抗 |
| MCU、显示与 CH224Q 接口供电 | 来自 TPS62933DRLR；不经功率母排回流 |
| 充电器状态 | 点焊时是否暂停充电由实测决定，主充请求可由状态机撤销 |
| VBUS | 不承担焊接脉冲电流；VBUS 入口走线远离功率回路 |
| 过流主关断 | 方案 B：comparator→permit→UCC27624 EN；方案 A/C：CH32 `CMP2 → TIM1` 刹车，由 `CMP2_BK_EN=1` 使能；均不依赖控制电源软件任务 |

## 9. 待验证

| 项 | 方法 | 判据 |
| --- | --- | --- |
| PD 输入档位 | 5/9/12 V PDO attach、CH224Q 默认 12 V 请求 | VBUS 实测与 CH224Q 状态一致，不超过 12 V |
| 3V3 峰值电流 | Wi-Fi 发射、刷屏、PD、ADC、背光同时运行 | 不触发 brownout，纹波在 ADC/RF 预算内 |
| TPS62933DRLR 热 | VBUS 最高 12 V、1 A 设计额定（740 mA 预算） | 不进入热保护，输出稳定 |
| 3V3 负载瞬态 | 0→ESP32/Wi-Fi 峰值、焊接干扰 | 电压恢复和纹波满足 ESP32/ADC 预算 |
| 3V3 短路/严重过载 | 输出短路或严重过载，记录电感电流与 SW 波形 | 进入限流/hiccup 且无永久损坏；电感可能饱和，按已知风险记录，不要求短路时保持不饱和 |
| 栅极驱动电源 | 12 V 和 5 V 输入下测 UCC27624 VDD、Vgs 和 UVLO | 12 V 时 Vgs 不超过 ±20 V/18 V 钳位；5 V 时 VDD ≥4.5 V；无危险过冲 |
| 上电顺序 | 同屏测 SYS、3V3、UCC27624 VDD/VBUS、焊接请求/栅极输出初态 | driver 和充电请求默认关闭 |
| VBUS 异常 | 低压、过压、detach、Hard Reset | 充电请求关闭，电容不被过充 |
| VBUS 输入保护 | 5 V/12 V 上电、15/20 V 误插、输出短路、电池反灌 | UVLO 4.18 V 导通；OVLO 13.97 V 切断；ILIM 4.45 A；反向阻断有效；无器件损坏 |
| 电容组容量与 ESR | 四线法、恒流充放电 | 落入回路与焊接能量预算 |
| 焊接干扰 | 单发/连续发同时测 3V3、VBUS | 控制轨不掉电，ADC 不误判 |

## 10. 依据

- [方案 B MCU 设计与引脚分配](mcu-b.md)
- [方案 A MCU 与引脚分配](mcu-a.md)
- [BQ25792 充电设计](charging.md)
- [均衡与过压保护](balancing-and-ovp.md)
- [VBUS 输入保护设计](input-protection.md)
- [VBUS 输入保护选型](../selection/input-protection.md)
- [3V3 电源选型](../selection/ldo.md)
- [栅极驱动电源选择](../selection/gate-supply.md)
- [外部栅极驱动器选型](../selection/gate-driver.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [TI TPS62933DRLR Datasheet](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
