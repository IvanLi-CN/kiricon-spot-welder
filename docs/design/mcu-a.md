# 方案 A：CH32M030K8U7 + ESP32-C3 MCU 设计

本文只适用于方案 A：`CH32M030K8U7` 位于功率/控制板，`ESP32-C3` 位于用户交互板。方案 B 使用 `ESP32-S3FH4R2`，见 [方案 B MCU 设计](mcu-b.md)；方案 B 的 USB PD 设计见 [方案 B USB PD 设计](pd.md)。

## 1. 方案边界

| 板卡 | 器件 | 职责 |
| --- | --- | --- |
| 功率/控制板 | `CH32M030K8U7` | 电压与电流采样、I²C 设备通信、保护状态、焊接状态机、焊接波形、充电请求和 USB-C/PD |
| 用户交互板 | `ESP32-C3` | 五向摇杆、SPI 屏幕、蜂鸣器、用户设置、状态显示和 UART 通信 |
| 功率级 | 共用功率级 | 2S 电容组、放电 MOSFET、焊笔、续流、Kelvin 采样和硬件保护 |

最终安全许可由功率/控制板本地逻辑决定。`ESP32-C3` 只能提出用户请求，不能通过 UART 直接绕过 CH32M030 的联锁、故障锁存或外部硬件许可。

## 2. MCU 职责

### 2.1 CH32M030K8U7

CH32M030 是功率控制 MCU，职责包括：

- 读取电容组总压、单体电压、接触检测、温度和 VBUS；
- 读取 INA240 电流测量信号并执行波形、峰值和能量计算；
- 管理 SAFE、CHECK、AUTO、DEBOUNCE、COUNTDOWN、FIRING、COOLDOWN 和 FAULT 状态；
- 产生预焊、间隔和主焊脉冲；
- 管理 BQ25792、TPS2553 及其他 I²C 设备；
- 直接完成 USB-C/PD 通信和充电许可；
- 读取硬件过压、过流和故障锁存状态；
- 在安全条件满足时提出焊接和充电请求；
- 通过 UART 向 ESP32-C3 提供状态、测量值、故障和焊接结果。

### 2.2 ESP32-C3

ESP32-C3 只承担用户交互域职责：

- 扫描五向摇杆；
- 驱动 SPI 屏幕；
- 驱动蜂鸣器和用户指示；
- 保存或转发用户参数；
- 显示 CH32M030 上报的电压、电流、能量、充电、PD 和故障状态；
- 通过 UART 发送模式、参数、取消和焊接请求。

ESP32-C3 不直接连接功率 MOSFET 栅极，不直接产生最终焊接波形，不直接清除外部过流锁存，也不负责单体过压的最终切断。

## 3. 功率/控制板接口（CH32M030K8U7）

`CH32M030K8U7` 为 QFN32、24 GPIO、16 个外部 ADC 通道、1 组 UART、1 组 I²C、1 组 SPI、7 通道 DMA、2 组 USB-PD 控制器/PHY、2 个半桥预驱资源和 6 个 MV 预驱 IO，最高 72 MHz。QFN32 未键合独立 `NRST`，外部复位由 POR、电源监控或电源重启完成。`VB0`、`VB1/VB2/VB3` 一律 NC。未采用资源和被排除引脚见第 11 节。

```text
TIM1_CH1N/CH2N (PB8/PB10) ─────────→ GATE_A/GATE_B (Q1/Q2、Q3/Q4)
TIM1_BKIN (PA13) ←─────────────────── OC_FAULT_BKIN
USBPD0 CC1R/CC2R (PA0/PA1) ─────────→ USB-C CC1/CC2
PC5 (PD_VBUS_CTRL) ─────────────────→ VBUS 路径/放电控制
ISENSE_AMP (PA8) ←─────────────────── INA240 OUT
PB0/PB1 (UDP/UDM) ──────────────────→ USB-C D+/D−
PA2/PA3 (UART1) ────────────────────→ ESP32-C3 GPIO20/GPIO21
```

### 3.1 电源与地

| 引脚 | 网络 | 来源 | 约束 |
| --- | --- | --- | --- |
| `VDD33` pin 21 | `3V3` | `TPS62162DSG` 1 A 输出 | 3.3 V 控制/模拟轨；必须直接连接系统 `3V3` 网络 |
| `VDD8` pin 19 | `VDD8` | CH32 内部高压 LDO，从 `VHV` 生成 | 4.0–10.5 V；`VDD8_SEL` 选择 5–10 V；外接 10 µF 去耦 |
| `VHV` pin 22 | `VBUS` | USB-C VBUS，经输入保护/OVP | 4.0–29 V；保持 `VDD33 ≤ VDD8 ≤ VHV` |
| `VSO` pin 10、`VS1/VS2/VS3` pin 14 | `GND_PWR` | 低边驱动参考 | 高侧不使用，`VS` 不悬空 |
| EP | `GND` | 裸露焊盘 | 过孔阵列接地，按功率/模拟回流规则布局 |

电源拓扑：

```text
USB-C VBUS ──► VHV pin 22 ──► 内部高压 LDO ──► VDD8 pin 19 ──► LO0/LO1 预驱（VGS = VDD8）
                     │                    │
                     │                    └── 10 µF 到 GND
                     └── 10 µF 到 GND

系统 3V3（TPS62162DSG，来自 SYS）──► VDD33 pin 21 ──► 内核 LDO、IO、ADC 参考
                                        │
                                        └── 100 nF + 1 µF 到 GND

VSO / VS1..VS3 ──► GND_PWR（高侧不用）
```

数据手册内部为三级 LDO：`VHV → VDD8 → VDD33 → 内核`；外部给 `VDD33` 供 3.3 V 是该手册允许的可选方式，但必须满足 `VDD33 ≤ VDD8 ≤ VHV`。`VDD8_SEL=01`（8.0 V，7.8–8.2 V）要求 `VHV ≥ 8.8 V`；`VDD8_SEL=00`（5.0 V）要求 `VHV ≥ 5.8 V`。本方案焊 MOSFET 选 8 V 档，因为 `VGS = VDD8`，否则 `RDS(on)` 和均流风险变大。

设计要点：`VDD33` 接系统 `3V3`；`VDD8` 由内部 LDO 产生，不得与 `3V3` 或外部 10 V 轨短接；`VHV` 直接取 VBUS。这带来一条硬约束：`VDD8` 和栅极驱动只能由 VBUS 供电，USB 拔出或 VBUS 未协商到 9 V 以上时 `VDD8` 达不到 8 V，**焊接必须在软件联锁中禁止**，只能充电或显示，不能靠余电点火。若产品要求拔线后从电容组余电焊接，`VHV` 必须改接电容组且增加 ≥ 4 V 升压，这不属于当前设计。

热预算：高压 LDO 的功耗为 $(VHV - VDD8) \times I_{VDD8}$，其中 $I_{VDD8}$ 主要是预驱开关电荷，单次脉冲 460 nC×2 路；在 12 V VBUS、8 V VDD8 下，即使按 1 kHz 连续满幅开关，平均电流也只 mA 级，温升可忽略。若长时间高压待机导致芯片发热，先降低 `VDD8_SEL` 而不是外部串阻。CH32M030 的 ADC 参考就是 `VDD33`，满量程随 3.3 V 轨波动，去耦必须就近放置。

### 3.2 USB-C 与 USB-PD

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA0` pin 23、`PA1` pin 24 | `USBPD0` 的 `CC1R/CC2R`，接 USB-C `CC1/CC2` | 内置可控 Rd；CC 用低电容 ESD，靠连接器放置；不得串入破坏 BMC 眼图的大阻值电阻 |
| `PC5` pin 20 | HV IO，`PD_VBUS_CTRL`，控制外部 VBUS 开关与放电 | 经外部驱动或 MOSFET 实现，不直接承担 VBUS 电流 |
| `PB4` pin 6 | `VBUS_SENSE`，200 kΩ / 22 kΩ 分压，12 V → 1.189 V | 引脚输入上限 `VDD33 − 0.9 V` = 2.4 V；硬件 OVP 复位阈值 1.5 V，对应 VBUS 约 15.1 V |
| `VHV` pin 22 | 高压输入，同时作为 VBUS 供电 | 见 3.1 节 |

VBUS 采样与电源路径拓扑：

```text
USB-C VBUS ─┬─ TVS/瞬态钳位 ─┬─► VHV pin 22
            │                 └─► BQ25792 输入
            └─ Rtop 200 kΩ ─┬─► PB4 / ADC_IN17（OVP 比较，阈值 1.5 V）
                            └─ Rbot 22 kΩ ─ GND

PC5 (HV IO) ──► 外部开关管栅极 / load switch EN ──► VBUS 路径
CC1 ── 低电容 ESD ──► PA0（USBPD0 CC1R）
CC2 ── 低电容 ESD ──► PA1（USBPD0 CC2R）
```

取值计算：分压比 $22/(200+22)=0.0991$，12 V 时引脚为 1.189 V；数据手册的 OVP 上升阈值为 1.5 V，因此硬件 OVP 点为 $1.5/0.0991\approx15.1\text{ V}$，高于 PD 请求的 12 V、低于器件 29 V 上限。引脚绝对上限 `VDD33 − 0.9 V` = 2.4 V，对应 VBUS 24.2 V，高于 OVP 点，因此正常运行时先由 OVP 复位，引脚不会先到上限。源阻抗 $200\text{ k}\parallel22\text{ k}=19.8\text{ k}\Omega$，12 V 时分压电流 54 µA、功耗 0.65 mW；折算分辨率 $0.806/0.0991\approx8.1\text{ mV/LSB}$。`PB4` 同时承担 VHV 检测和硬件过压复位，不能分配其他功能。

CH32M030 直接完成 USB-C/PD 通信与充电许可，替代方案 B 中 `FUSB302B` 与 ESP32-S3 PD policy engine 的组合功能，原理图不装配 `FUSB302B`。功能覆盖：

- USB-C attach、detach 和 CC 状态识别；
- PD BMC 物理层和消息收发；
- Source Capabilities 读取；
- 5 V、9 V、12 V 档位选择；
- Request、Accept、Reject、Wait 和 PS_RDY；
- Message ID、GoodCRC、超时、Soft Reset、Hard Reset 和重试；
- VBUS 实测确认；
- 与 BQ25792、`POWER_OK`、单体过压和充电请求的联锁。

CC1/CC2、D+/D− 和 VBUS 都必须做连接器侧 ESD/浪涌保护，不能只依赖 CH32 内部 ESD。CC 线选用低电容 USB-C ESD 阵列，额定工作电压高于 CC 最大电压，ESD 回流就近到连接器地。方案 B 的 PD 流程单独记录在 [方案 B USB PD 设计](pd.md)。

### 3.3 USB 数据与固件升级

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PB0` pin 27 | USBFS `UDP`，接 USB-C `D+` | 串联匹配电阻、低电容 ESD，按 USB 差分规则布线 |
| `PB1` pin 28 | USBFS `UDM`，接 USB-C `D−` | 同上 |

拓扑：

```text
USB-C D+ ── 22 Ω ──┬──► PB0 / UDP
                   └── 低电容 ESD ── GND
USB-C D− ── 22 Ω ──┬──► PB1 / UDM
                   └── 低电容 ESD ── GND
```

22 Ω 是串联阻尼/阻抗匹配起始值，必须配合 90 Ω 差分布线和 ESD 器件电容验证眼图；ESD 用低电容型号并靠连接器放置。USB FS 为 12 Mbps，不需要外部上拉。

CH32M030 USBFS 作为 USB Device，提供数据通信与 USB IAP 固件升级。USB-C 座、ESD、`D+/D−` 匹配和 VBUS 保护都放在 CH32M030 所在的功率/控制板，`D+/D−`、`CC1/CC2` 和 VBUS 不跨板排线。

`PA2/PA3` 与 WCH 两线 SDI 的 `SWCLK/SWDIO` 复用，本方案不引 SDI，下载和调试走 USB IAP/USBFS。ESP32-C3 不接 USB-C，`GPIO18/19` 不承担通用 USB。

### 3.4 板间 UART

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA2` pin 25 | `UART1_RX`，`UART1_RM=100` | 3.3 V 电平；串联电阻 + ESD |
| `PA3` pin 26 | `UART1_TX`，`UART1_RM=100` | 同上 |

拓扑：

```text
CH32 PA3 / TX ── 100 Ω ──► 排线 ──► ESP32-C3 GPIO20 / RX
CH32 PA2 / RX ◄─ 100 Ω ── 排线 ◄── ESP32-C3 GPIO21 / TX
每根信号线：低电容 ESD 到 GND
```

100 Ω 串联电阻限制边沿和回灌电流，两端都是 3.3 V 电平，不需要电平转换。

`PB0/PB1` 被 USBFS 占用，`PB6/PB5` 中 `PB6` 是 NTC，因此 UART 只能选 `PA2/PA3`。代价是放弃两线 SDI。UART 是控制平面，不是安全关断链路；协议和超时见第 7 节。板间排线不得把 UART 线与高 `di/dt` 功率回路平行长距离布置。

### 3.5 电流采样

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA8` pin 31 | `ISENSE_AMP`，`ADC_IN7`，接 INA240 输出 | 100 Ω 串联 + 1 nF；不设分压 |

拓扑：

```text
INA240A1 OUT ── 100 Ω ──┬──► PA8 / ADC_IN7
                        └── 1 nF ── AGND
```

计算：4 只并联 MOSFET 的等效 $R_{DS(on)}=0.1125\text{ m\Omega}$，电流 $I$ 产生 $V_{DS}=I\times0.1125\text{ m\Omega}$；INA240 输入先经 1/2 分压、再乘以增益 20，总增益 10，因此 2500 A 时输出 $2500\times0.1125\text{ m}\times10=2.8125\text{ V}$。ADC 单码 0.806 mV 对应电流 $0.806\text{ mV}/(10\times0.1125\text{ m\Omega})\approx0.72\text{ A/LSB}$。输入的 1/2 分压、Kelvin 取样和 INA240 选型见 [current-sense.md](current-sense.md)。ADC 前 RC 截止频率为 $1/(2\pi\times100\times1\text{ n})\approx1.59\text{ MHz}$，不限制 6 ms 脉冲内的波形。

`PA8` 独占一路 ADC 通道，焊接窗口内做连续采样，用于电流波形、峰值和能量积分。

注意点：该通道只做测量，不承担过流硬关断；过流硬关断由功率板 comparator、故障锁存和 permit 完成。关断期间 `VDS` 约 5.9 V，INA240 输出可能饱和，开通后必须设置 sampling blanking 再开始有效采样。零点必须在输入差分为零时校准，不能用关断续流状态代替。`ISP1/ISP2` 与内部 OPA3 不使用，依据见 11.2 节。

### 3.6 电压采样

| 通道 | 引脚 | 上臂 / 下臂 | 设计输入上限 | ADC 引脚电压 | 满量程 | 源阻抗 | 分辨率 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `PACK_V_SENSE` | `PA14` pin 3 / `ADC_IN9` | 47 kΩ / 43 kΩ | 6.3 V | 3.010 V | 6.91 V | 22.5 kΩ | 1.69 mV/LSB |
| `MID_V_SENSE` | `PA4` pin 29 / `ADC_IN5` | 10 kΩ / 82 kΩ | 3.15 V | 2.807 V | 3.70 V | 8.9 kΩ | 0.90 mV/LSB |

拓扑：

```text
Vin ── Rtop ──┬── Rbottom ── AGND
              │
              └── 1 kΩ ──┬──► ADC 引脚
                         100 nF
                          │
                         AGND
```

计算：$V_{ADC}=V_{in}\times R_{bottom}/(R_{top}+R_{bottom})$。总压比 $43/(47+43)=0.4778$，6.3 V → 3.010 V，满量程 $3.3/0.4778=6.91\text{ V}$；源阻抗 $47\text{ k}\parallel43\text{ k}=22.5\text{ k}\Omega$，分压电流 70 µA、功耗 0.44 mW，单码约 1.69 mV。中点比 $82/(10+82)=0.8913$，3.15 V → 2.807 V，满量程 3.70 V；源阻抗 $10\text{ k}\parallel82\text{ k}=8.9\text{ k}\Omega$，分压电流 34 µA，单码约 0.90 mV。RC 截止频率 $1/(2\pi\times1\text{ k}\times100\text{ n})\approx1.59\text{ kHz}$，用于抑制焊接开关噪声。分压电阻用 E24、0.1% 薄膜电阻。

注意点：`PA4` 与 `PA6` 内部短接，只有 `PA4` 一个网络可用，因此该脚上的 ISOURCE 功能不可用。中点电压不参与保护，只用于显示和单体电压计算；6.3 V 以上由硬件过压保护独立动作。

### 3.7 温度与接触检测

| 功能 | 引脚 | 设计 | 注意点 |
| --- | --- | --- | --- |
| 温度采样 `NTC_SENSE` | `PB6` pin 8 / `ADC_IN4` | 10 kΩ 上拉到 `3V3`，10 kΩ B=3950 NTC 到 `AGND`；25 °C 1.65 V，80 °C 0.372 V，−40 °C 3.22 V | 芯片没有可读的内部温度传感器；NTC 开路按饱和故障处理；上拉电阻用 1% |
| 接触检测 `CONTACT_SENSE` | `PA7` pin 30 / `ADC_IN2` | 47 kΩ / 43 kΩ 分压，5.9 V → 2.819 V | 焊笔与工件接触确认，不是电流测量；阈值 1.0 V 对应漏极约 2.1 V，与 100 kΩ 下拉兼容 |

拓扑：

```text
NTC：3V3 ── 10 kΩ (1%) ──┬── 1 kΩ ──► PB6 / ADC_IN4
                          │             100 nF ── AGND
                          └── NTC B=3950, 25 °C 10 kΩ ── AGND

接触：WELD_DRAIN ── 47 kΩ ──┬── 43 kΩ ── AGND
                             │（另有 100 kΩ 下拉到 AGND）
                             └── 1 kΩ ──► PA7 / ADC_IN2
```

NTC 计算：$V=R_{NTC}/(10\text{ k}+R_{NTC})\times3.3$，25 °C（10 kΩ）得 1.65 V，80 °C（约 1.27 kΩ）得 0.372 V，−40 °C（约 402 kΩ）得 3.22 V；NTC 开路时电压抬到 3.3 V，按饱和故障处理。接触计算：$V_{DRAIN}=V_{ADC}\times(47+43)/43=2.093\times V_{ADC}$，阈值 1.0 V 对应漏极 2.09 V；100 kΩ 下拉在 5.9 V 时约 59 µA、0.35 mW。

CH32M030 只有 OTP 过温复位：结温过高时强制复位 MCU，不提供温度数值。数据手册中的 `TS` 是存储温度符号，不是温度传感器。

### 3.8 栅极驱动与硬件刹车

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PB8` pin 9 | `TIM1_CH1N` / `LO0`，`GATE_A`，驱动 Q1/Q2 | 每管独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；组内回路必须对称 |
| `PB10` pin 13 | `TIM1_CH2N` / `LO1`，`GATE_B`，驱动 Q3/Q4 | 同上 |
| `PA13` pin 2 | `TIM1_BKIN`，AFIO 重映射，接 `OC_FAULT_BKIN` | 低有效；10 kΩ 下拉；故障或开路时刹车 |

拓扑：

```text
TIM1_CH1N (PB8/LO0) ── 2.2 Ω ──► Q1 gate
                    └─ 2.2 Ω ──► Q2 gate
Q1/Q2 每只：10 kΩ 栅源下拉，源极接 GND_PWR
TIM1_CH2N (PB10/LO1) ── 2.2 Ω ──► Q3 gate
                     └─ 2.2 Ω ──► Q4 gate
Q3/Q4 每只：10 kΩ 栅源下拉，源极接 GND_PWR
VDD8 pin 19 ──► 预驱供电（VGS = VDD8 = 8 V）
OC comparator / fault latch ──► PA13 / TIM1_BKIN（10 kΩ 下拉）
```

驱动计算：单管 $Q_g\approx230\text{ nC}$，每组两只并联约 460 nC；按 MV 输出典型源电流 50 mA、灌电流 110 mA，开通 $460\text{ n}/50\text{ m}\approx9.2\ \mu\text{s}$，关断 $\approx4.2\ \mu\text{s}$。2.2 Ω 栅极电阻在 50 mA 下只降 0.11 V，不决定开关速度，作用是阻尼振铃和抑制组内不均流；真正的速度由 CH32 预驱电流能力决定。

设计：`TIM1` 用 `CH1N/CH2N` 在 `PB8/PB10` 产生两路低边栅极控制波形，`CC1NE/CC2NE=1`，单次预焊、间隔和主焊事件由硬件定时器产生，不使用任务延时。`TIM1_BKIN` 配置为低有效、`BKE=1`、`BKP=0`、`AOE=0`、`OIS1N=OIS2N=0`；刹车时 `MOE` 异步清零，`GATE_A/GATE_B` 强制为低，且不会在下一个更新事件自动重开。`PA13` 正常时由外部 comparator/latch 主动驱动高，故障或输入开路都进入刹车。

注意点：每路同时驱动两只并联 MOSFET，单管栅极电荷约 230 nC，每组约 460 nC。CH32M030 的 MV 输出在 `VDD8 = 8 V` 时典型源电流约 50 mA、灌电流约 110 mA，理论开通约 9.2 µs、关断约 4.2 µs；这是分组驱动相对单管驱动的主要代价，必须用实际栅极波形、VDS 关断波形和 SOA 验收确认。若分组后开通/关断时间不满足 SOA 或均流要求，方案 A 不得投板。`TIM1_BKIN` 是定时器硬件刹车，不经过 CPU，但仍依赖 CH32 的 TIM1 时钟和内部预驱。

### 3.9 CH32M030K8U7 物理引脚表

| QFN32 脚 | 引脚 | 网络 | 外设/用途 | 复位与安全策略 |
| ---: | --- | --- | --- | --- |
| 1 | PA10 | `ISP2` | ISP2 正输入；K8U7 未键合 ISN2/PA11 | 未使用，按未分配网络处理 |
| 2 | PA13 | `OC_FAULT_BKIN` | `TIM1_BKIN`，AFIO 重映射 | 低有效；10 kΩ 下拉；故障或开路时 Brake |
| 3 | PA14 | `PACK_V_SENSE` | `ADC_IN9` | 分压后输入，按 3.3 V ADC 量程设计 |
| 4 | PB2 | `I2C_SDA` | I²C1 SDA | 开漏，外部上拉至 3V3 |
| 5 | PB3 | `I2C_SCL` | I²C1 SCL | 开漏，外部上拉至 3V3 |
| 6 | PB4 | `VBUS_SENSE` | `ADC_IN17`、VHV/OVP 检测 | 满足 `PB4 ≤ VDD33−0.9 V` |
| 7 | PB5 | `NC` | 不分配 | 不使用外部 HSE；空闲，可作备用 ADC 输入 |
| 8 | PB6 | `NTC_SENSE` | `ADC_IN4` | 不使用外部 HSE；模拟输入无上拉 |
| 9 | PB8 | `GATE_A` | `LO0` / `TIM1_CH1N`，驱动 Q1/Q2 | 每只 MOSFET 独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；复位默认低 |
| 10 | VSO | `GND_PWR` | 半桥 0 浮地；高侧未使用 | 接功率地，不悬空 |
| 11 | PB9 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 12 | VB0 | `NC` | 不连接 | NC，不接 Bootstrap 电容或电源 |
| 13 | PB10 | `GATE_B` | `LO1` / `TIM1_CH2N`，驱动 Q3/Q4 | 每只 MOSFET 独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；复位默认低 |
| 14 | VS1/VS2/VS3 | `GND_PWR` | 半桥浮地，内部短接；高侧未使用 | 接功率地，不悬空 |
| 15 | PB11 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 16 | VB1/VB2/VB3 | `NC` | 不连接 | 一律 NC，不接 Bootstrap 电容或电源 |
| 17 | PB13 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 18 | PB15 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 19 | VDD8 | `VDD8` | MV 预驱供电，4.0–10.5 V | 内部高压 LDO 从 VHV 生成；外接 10 µF 去耦 |
| 20 | PC5 | `PD_VBUS_CTRL` | HV IO | 经电阻/晶体管或专用开关控制 VBUS 路径 |
| 21 | VDD33 | `3V3` | 3.3 V 控制/模拟供电 | 必须连接系统 `3V3` 网络，就近去耦 |
| 22 | VHV | `VBUS` | CH32 高压供电，4.0–29 V | 来自 VBUS，经输入保护/OVP |
| 23 | PA0 | `USB_C_CC1` | `USBPD0 CC1R` | 内置可控 Rd；CC1 低电容 ESD 到 GND，靠连接器放置 |
| 24 | PA1 | `USB_C_CC2` | `USBPD0 CC2R` | 内置可控 Rd；CC2 低电容 ESD 到 GND，靠连接器放置 |
| 25 | PA2 | `CH32_UART_RX` | `UART1_RX`，`UART1_RM=100`；原 SDI `SWCLK` 不使用 | 串联电阻/ESD |
| 26 | PA3 | `CH32_UART_TX` | `UART1_TX`，`UART1_RM=100`；原 SDI `SWDIO/SWIO` 不使用 | 串联电阻/ESD |
| 27 | PB0 | `USB_D_P` | USBFS `UDP`，接 USB-C D+ | 串联匹配电阻/ESD，按 USB 差分规则布线 |
| 28 | PB1 | `USB_D_N` | USBFS `UDM`，接 USB-C D− | 串联匹配电阻/ESD，按 USB 差分规则布线 |
| 29 | PA4 | `MID_V_SENSE` | `ADC_IN5` | 分压/RC 后输入；与 PA6 内部短接，PA6 不单独使用 |
| 30 | PA7 | `CONTACT_SENSE` | `ADC_IN2` | 分压/RC 后输入 |
| 31 | PA8 | `ISENSE_AMP` | `ADC_IN7` / `ISN1`，外部 INA240 输出 | 单端 ADC 采样；ISP1 未启用 |
| 32 | ISP1 | `ISP1` | ISP1 正输入 | 未使用，按未分配网络处理 |
| EP | GND | `GND` | 裸露焊盘 | 接地并按功率/模拟回流规则布局 |

## 4. 用户交互板接口（ESP32-C3）

ESP32-C3 使用 QFN32 原始芯片 pad 编号。改用模组时，GPIO 分配不变，pad 编号按模组厂商 pinout 替换。

### 4.1 五向摇杆

| 引脚 | 网络 | 方向 |
| --- | --- | --- |
| `GPIO0` pin 4 | `JOY_UP_N` | 上 |
| `GPIO1` pin 5 | `JOY_DOWN_N` | 下 |
| `GPIO3` pin 8 | `JOY_LEFT_N` | 左 |
| `GPIO4` pin 9 | `JOY_RIGHT_N` | 右 |
| `GPIO5` pin 10 | `JOY_CENTER_N` | 确认 |

设计：五路独立数字输入，每路 10 kΩ 上拉，按下为低，软件去抖。五个引脚都不属于 GPIO2/8/9 启动绑带脚。

注意点：`GPIO4/5` 的 JTAG 复用被放弃，不保留外部 JTAG；`GPIO0/1` 不使用 32 kHz 晶振。

### 4.2 SPI 屏幕与背光

| 引脚 | 网络 | 用途 |
| --- | --- | --- |
| `GPIO6` pin 12 | `LCD_SCK` | SPI2 SCLK |
| `GPIO7` pin 13 | `LCD_MOSI` | SPI2 MOSI |
| `GPIO10` pin 16 | `LCD_CS_N` | SPI2 CS0 |
| `GPIO2` pin 6 | `LCD_DC` | ST7789 D/C |
| `GPIO9` pin 15 | `LCD_RST_N` | 屏幕复位，兼 BOOT |

设计：SPI2 直映射，ST7789 只写，不需要 MISO；CS 和 RST 10 kΩ 上拉，复位时不选屏。背光不占 GPIO，采用固定限流或独立硬件使能，不能靠 GPIO 直驱背光电流。

注意点：`GPIO2` 是启动绑带脚，由 `LCD_DC` 上拉保持高；`GPIO9` 同时是 BOOT，由 `LCD_RST_N` 上拉保持高，下载时在复位或重新上电期间拉低。SCK/MOSI 串 22–47 Ω 电阻。

### 4.3 蜂鸣器

| 引脚 | 网络 | 用途 |
| --- | --- | --- |
| `GPIO8` pin 14 | `BUZZER_EN_N` | LEDC/PWM 或静态使能，低有效 |

设计：10 kΩ 上拉保持高，复位和下载期间关闭。

注意点：`GPIO8` 是启动绑带脚，下载时必须为高，上拉不可省略。

### 4.4 板间 UART

| 引脚 | 网络 | 用途 |
| --- | --- | --- |
| `GPIO20` pin 27 | `UART_CH32_RX` | UART1 RX（GPIO matrix） |
| `GPIO21` pin 28 | `UART_CH32_TX` | UART1 TX（GPIO matrix） |

设计：经 GPIO matrix 映射到 UART1，与 CH32M030 的 `PA3/PA2` 交叉连接，兼作 ESP32-C3 下载串口。

注意点：复位和 ROM 阶段这两脚仍是 UART0 默认脚，会输出启动日志；CH32M030 按帧头、长度和 CRC-16 丢弃无效帧。串联电阻 + ESD。

### 4.5 启动与下载

| 模式 | GPIO2 | GPIO8 | GPIO9 |
| --- | ---: | ---: | ---: |
| SPI Boot | 1 | 任意 | 1 |
| Joint Download Boot | 1 | 1 | 0 |

GPIO2 由 `LCD_DC` 上拉保持高；GPIO8 由蜂鸣器低有效电路上拉保持高；GPIO9 由 `LCD_RST_N` 上拉保持高。下载时在 `CHIP_EN` 复位/重新上电期间按住 BOOT 按键拉低 GPIO9，释放后回到 SPI Boot；ESP32-C3 固件下载走 UART0/GPIO20-21 或板内测试点，CH32M030 固件通过 USB IAP/USBFS 下载。

### 4.6 ESP32-C3 物理引脚表

| GPIO | QFN32 脚 | 网络 | 外设/用途 | 复位与启动策略 |
| ---: | ---: | --- | --- | --- |
| GPIO0 | 4 | `JOY_UP_N` | 五向摇杆上 | 10 kΩ 上拉，按下为低；不使用 32 kHz 晶振 |
| GPIO1 | 5 | `JOY_DOWN_N` | 五向摇杆下 | 10 kΩ 上拉，按下为低；不使用 32 kHz 晶振 |
| GPIO2 | 6 | `LCD_DC` | ST7789 D/C | 10 kΩ 上拉，启动保持高 |
| GPIO3 | 8 | `JOY_LEFT_N` | 五向摇杆左 | 10 kΩ 上拉，按下为低 |
| GPIO4 | 9 | `JOY_RIGHT_N` | 五向摇杆右 | 10 kΩ 上拉；不保留外部 JTAG |
| GPIO5 | 10 | `JOY_CENTER_N` | 五向摇杆中键 | 10 kΩ 上拉 |
| GPIO6 | 12 | `LCD_SCK` | SPI2 SCLK | 22–47 Ω 串联电阻；不保留外部 JTAG |
| GPIO7 | 13 | `LCD_MOSI` | SPI2 MOSI | 22–47 Ω 串联电阻；不保留外部 JTAG |
| GPIO8 | 14 | `BUZZER_EN_N` | LEDC/PWM 或静态使能 | 10 kΩ 上拉，低有效；复位和下载时关闭 |
| GPIO9 | 15 | `LCD_RST_N` | 屏幕复位，兼 BOOT | 10 kΩ 上拉；BOOT 按键拉低 |
| GPIO10 | 16 | `LCD_CS_N` | SPI2 CS0 | 10 kΩ 上拉，复位不选屏 |
| GPIO18 | 25 | `NC` | 不连接 USB-C | ESP32-C3 不承担通用 USB；保留测试点 |
| GPIO19 | 26 | `NC` | 不连接 USB-C | ESP32-C3 不承担通用 USB；保留测试点 |
| GPIO20 | 27 | `UART_CH32_RX` | UART1 RX（GPIO matrix） | 替代 UART0 下载串口；串联电阻/ESD |
| GPIO21 | 28 | `UART_CH32_TX` | UART1 TX（GPIO matrix） | 替代 UART0 下载串口；串联电阻/ESD |

## 5. 保护与联锁

安全链路保持“硬件先于 MCU 软件”的原则：

```text
电流采样 → 硬件 comparator → fault latch / permit → CH32M030 栅极输出失能
                 └────────────→ CH32M030 故障输入
```

千安级过流主关断不得改为 `ADC → CPU → GPIO → 栅极关闭`。外部 comparator、故障锁存和硬件 permit 必须能够在 MCU 失效、复位、掉电或 UART 断线时关闭功率级。`TIM1_BKIN` 是定时器硬件刹车，不经过 CPU，但仍依赖 CH32 的 TIM1 时钟和内部预驱；若安全目标要求第二道独立于 CH32 的关断，外部 comparator/latch 还必须直接拉低 `GATE_A/GATE_B` 或切断 `VDD8`。当前 pin table 只定义了 `TIM1_BKIN` 路径，第二道拉低器件需在原理图中补充。

共用功率板必须为两套栅极分配提供互斥装配：方案 A 将 Q1/Q2 的独立栅极电阻接到 `GATE_A`、Q3/Q4 接到 `GATE_B`；方案 B 保持 `UCC27624DGN` 四路输出分别接到 Q1–Q4。两套栅极网络通过 DNI/`0 Ω` 选择，不得同时连接，也不得让未装配方案的驱动器输出与另一方案并联。方案 A 原理图不装配 `UCC27624DGN` 和 `FUSB302B`。

## 6. 采样与定时器要求

本节只列跨模块的采样与时序约束，各通道引脚和分压值见 3.2、3.5 至 3.7 节。

| 项 | 要求 |
| --- | --- |
| ADC 触发 | `TIM2_CC1` 作为外部触发源；`ISENSE_AMP` 在焊接窗口内连续采样，慢速通道使用长采样窗口 |
| 焊接波形 | 单次预焊、间隔和主焊由 `TIM1` 硬件定时器产生，不用任务延时作最终脉宽 |
| 外部故障 | `PA13/TIM1_BKIN` 收到故障电平即刹车，不依赖软件轮询 |
| 校准 | 保存每路 ADC 零点、增益、电流换算、电容容量和 MOSFET 等效参数 |

### 6.1 ADC 公共电气约束

所有低速通道在 ADC 引脚前使用 1 kΩ 串联电阻和 100 nF 到 `AGND` 的 RC；分压电阻优先选用 E24 值，E24 无法满足比值时只使用 E96 值；分压电阻用 0.1% 薄膜电阻，NTC 上拉用 1%。各通道源阻抗均低于数据手册在 `fADC=18 MHz、TS=59.5 cycles` 下给出的 55 kΩ 上限（值见 3.2、3.6 节）；低速通道必须配置长采样窗口。各通道分压比在 3.2、3.6、3.7 节给出，固件保存每路独立比值，若首板仍有采样建立问题，在分压与 ADC 之间增加 OPA 缓冲，不改变分压比。

ADC 量程为 `0–VDD33`，3.3 V 名义值对应码值 0–4095，理想分辨率 `3.3/4095 = 0.806 mV/LSB`。各通道按设计输入上限保留约 10% 余量，不顶到 100% 是因为 ADC 参考就是 `VDD33`，满量程会随其波动。`PB4` 的 2.4 V 上限是硬约束。以上分辨率不含电阻容差、ADC 误差和源阻抗影响，精度必须按板级校准结果确定。

### 6.2 采样与波形时序

`ISENSE_AMP` 在焊接窗口内连续采样，关断期间样本无效；`VDS` 从关断恢复时需先等待 blanking 再送入电流计算。验收覆盖高速采样、单次波形、故障刹车和通道数量；不满足任一指标时不得投板。

## 7. 板间 UART 协议

UART 是控制平面，不是安全关断链路。协议固定为 `115200 8N1`、二进制帧、固定帧头、长度、版本、序号、类型、payload 和 CRC-16；心跳周期为 100 ms，连续 300 ms 无有效帧即进入安全态；不做自动重传，控制请求由上层重新发送。

ESP32-C3 的 `GPIO20/21` 在复位和 ROM 阶段仍是 UART0 默认脚，可能输出启动日志；CH32M030 按固定帧头、长度和 CRC-16 丢弃无效帧，不把 ROM 日志当作控制命令。

| 方向 | 内容 |
| --- | --- |
| ESP32-C3 → CH32M030 | 模式切换、焊接参数、充电请求、焊接请求、取消请求、用户确认 |
| CH32M030 → ESP32-C3 | SAFE/AUTO/FAULT 状态、电压、电流、能量、温度、充电、PD、故障和焊接结果 |
| 双向 | 心跳、复位通知、协议版本和能力信息 |

UART 出现断线、CRC 错误、帧超时、版本不兼容或 ESP32-C3 复位时，CH32M030 必须撤销焊接请求并回到安全状态。ESP32-C3 不得通过 UART 发送“强制导通”或“跳过保护”的命令。物理层采用 3.3 V 电平、TX/RX 交叉、公共地、串联电阻、ESD/EMC 和掉电反灌保护。

## 8. 复位、掉电与故障行为

| 事件 | CH32M030 行为 | ESP32-C3 行为 | 功率级结果 |
| --- | --- | --- | --- |
| CH32M030 复位或掉电 | 撤销请求，等待重新自检 | 显示控制板离线 | 外部下拉和 permit 关闭 |
| ESP32-C3 复位或掉电 | UART 超时后撤销焊接请求 | 重新初始化 UI | 不允许继续焊接 |
| UART 断线或协议错误 | 进入安全状态并记录通信故障 | 显示通信故障 | 不允许焊接 |
| 过流 comparator 触发 | 停止波形、读取锁存状态 | 显示故障 | 硬件直接关闭并锁存 |
| 单体过压 | 读取故障身份，禁止请求充电 | 显示单体故障 | 硬件切断充电 |
| VDD8 或 3V3 欠压 | 撤销请求 | 显示电源故障 | 内部预驱/外部 permit 关闭 |

故障清除必须先停止波形、撤销焊接请求、确认 comparator 已恢复，再由 CH32M030 执行明确的硬件清除流程。不得由 ESP32-C3 单独清除功率板故障。CH32M030K8U7 没有键合外部 `NRST`，复位通过 POR、电源监控或电源重启完成。

## 9. 验收标准

- 两路栅极输出 `PB8/PB10` 分别驱动 Q1/Q2、Q3/Q4，满足栅极电压、源/灌电流、振铃、Miller 平台、四管均流和关断时间指标；
- ADC 通道数、采样速率、定时触发和输入范围满足电流波形与慢速测量指标；
- `TIM1` 完成单次波形，`PA13/TIM1_BKIN` 触发后 `GATE_A/GATE_B` 均为低，故障锁存有效；
- 第 3 节、第 4 节 pin table 与下载、复位、启动脚约束一致；
- UART 在焊接干扰下满足 115200 8N1、CRC-16、100 ms 心跳和 300 ms 安全超时；
- CH32M030 USBFS 枚举、USB Device 收发和 USB IAP 固件升级正常；
- CH32M030 与 ESP32-C3 分别掉电时无反向供电且功率级保持关闭；
- `USBPD0` 的 attach、PDO、Request、Accept/PS_RDY、detach 和 Hard Reset 正常；
- comparator、permit、栅极输出和 MOSFET VDS 关断波形满足保护时序指标。

## 10. 依据

- [MCU 选型](../selection/mcu-selection.md)
- [控制与状态机](control.md)
- [电流采样与自校准](current-sense.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [充电](charging.md)
- [均衡与过压保护](balancing-and-ovp.md)
- [CH32M030 数据手册 V1.2](https://www.wch.cn/downloads/CH32M030DS0_PDF.html)
- [CH32M030 参考手册 V1.2](https://www.wch.cn/downloads/CH32M030RM_PDF.html)
- [WCH CH32M030 USB-PD 示例](https://github.com/ch32-riscv-ug/CH32M030/tree/main/EVT/EXAM/USBPD)
- [WCH CH32M030 UART/USB IAP 示例](https://github.com/ch32-riscv-ug/CH32M030/tree/main/EVT/EXAM/IAP/UART_USB_IAP)
- [ESP32-C3 Series Datasheet v2.5](https://documentation.espressif.com/esp32-c3_datasheet_en.pdf)
- [ESP32-C3 硬件设计指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32c3/)

## 11. 未采用资源与排除依据

本节记录未进入设计的资源和被排除的方案，供后续复核，不参与日常阅读。

### 11.1 UART1 重映射全集

UART1 的默认 `PC0/PC1` 和 `UART1_RM=001` 的 `PC1/PC2` 在 K8U7 QFN32 均未键合。实际可选的重映射如下：

| `UART1_RM` | TX | RX | K8U7 约束 | 结论 |
| ---: | --- | --- | --- | --- |
| 000 | PC1 | PC0 | QFN32 未键合 | 不可用 |
| 001 | PC1 | PC2 | QFN32 未键合 | 不可用 |
| 010 | PB6 | PB5 | `PB6` 为 `NTC_SENSE` | 不可用 |
| 011 | PB1 | PB0 | USBFS `UDM/UDP` 占用 | 与 USB 冲突 |
| 100 | PA3 | PA2 | 与 SDI `SWCLK/SWDIO`、PD1 `CC3/CC4` 复用 | 本方案选用 |
| 101 | PA2 | PA3 | 与 100 方向相反 | 未选用 |

选择 `100` 的代价是不再保留 WCH 两线 SDI，调试与升级改走 USB IAP。`PB5` 目前空闲，但 `UART1_RM=010` 需要 `PB5/PB6` 同时空闲。

### 11.2 ISP1/ISP2 与内部 OPA/CMP

CH32M030 的 ISP 是电流采样，不是 In-System Programming。ISP1 的差分对是 `ISP1`（pin 32）与 `ISN1/PA8`（pin 31），前端为 OPA3，后端可接 CMP2/CMP3。`ISP1` 引脚本身没有 ADC 通道，AD 采样只发生在 `PA8/ADC_IN7`；OPA3 的输出固定在内部 `ADC_IN9`。

| 指标 | OPA3（ISP1） | INA240A1（本方案） |
| --- | --- | --- |
| 输入共模上限 | `VDD33 − 1.5 V` ≈ 1.8 V | −4 至 80 V |
| 输入失调 | 3 mV typ / 8 mV max | 25 µV max |
| 增益 | PGA 4/8/16/55 | 20 |
| 距轨输出摆幅 | 300 mV | 轨到轨 |

本方案测量 4 只并联 MOSFET 的 `VDS`，`RDS(on)` 约 0.1125 mΩ，2500 A 时 `VDS` 仅 281 mV；关断时该节点约 5.9 V，超过 OPA3 的 1.8 V 共模上限，必须至少 4 倍衰减。衰减 4 倍后，8 mV 输入失调折算回 `VDS` 为 32 mV，约 284 A 误差；INA240 的 25 µV 失调经 1/2 分压折算为 50 µV，约 0.44 A。因此 ISP1 不能承担本方案的电流测量与能量积分。

ISP2 的正输入是 `PA10/ISP2`（pin 1），负输入 `ISN2/PA11` 在 K8U7 QFN32 未键合，只能按单端使用或保持未用。ISP1/ISP2 未使用时不得当作编程或调试接口。

### 11.3 高侧/MVO 输出与 VB/VS

K8U7 的官方资源是 2 个半桥预驱和 6 个 MV 预驱 IO，不是四路独立低边栅极驱动器。`PB9/HO0`、`PB11/HO1`、`PB13/HO2`、`PB15/HO3` 是高侧或 MVO 输出，输出专用，不能作为 UART RX 或 ADC 输入；`VB0`、`VB1/VB2/VB3` 是高侧自举电源，`VSO`、`VS1/VS2/VS3` 是高侧浮地。

本方案功率级是四只低边并联 MOSFET，因此改用 `PB8/LO0`、`PB10/LO1` 两路低边输出分组驱动，高侧全部不用：`VB0/VB1..VB3` 一律 NC，`VSO/VS1..VS3` 接 `GND_PWR` 而不悬空。四路独立分配会占用四个引脚，分组后释放两个引脚位，但释放出的高侧输出脚不能换成输入功能。

### 11.4 未键合与不可用引脚

| 引脚 | 原因 |
| --- | --- |
| `PA15`、`PC0`、`PC1` | QFN32 未键合，导致没有独立 `NRST` 和默认 UART 脚 |
| `PA11/ISN2` | QFN32 未键合，ISP2 只能单端使用 |
| `PB12/LO2`、`PB14/LO3` | QFN32 未键合，低边预驱只有 `LO0/LO1` 两路 |
| `PA6` | 与 `PA4` 内部短接，只能按一个网络使用，因此 `PA4` 上的 ISOURCE 不可用 |

### 11.5 当前空闲引脚

| 引脚 | 脚 | 能力 |
| --- | ---: | --- |
| `PB5` | 7 | GPIO + `ADC_IN3`，可作备用模拟输入 |
| `PA10` | 1 | GPIO，模拟功能只有 `ISP2`，没有 ADC 通道 |
| `ISP1` | 32 | 仅 ISP 输入，没有 GPIO/ADC 功能 |
