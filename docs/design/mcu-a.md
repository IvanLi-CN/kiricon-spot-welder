# 方案 A：CH32M030K8U7 + ESP32-C3 MCU 设计

本文只适用于方案 A：`CH32M030K8U7` 位于功率/控制板，`ESP32-C3` 位于用户交互板。方案 B 使用 `ESP32-S3FH4R2`，见 [方案 B MCU 设计](mcu-b.md)；方案 B 的 USB PD 设计见 [方案 B USB PD 设计](pd.md)。

## 1. 方案边界

| 板卡 | 器件 | 职责 |
| --- | --- | --- |
| 功率/控制板 | `CH32M030K8U7` | 电压与电流采样、I²C 设备通信、保护状态、焊接状态机、焊接波形、充电请求和 USB-C/PD |
| 用户交互板 | `ESP32-C3` | 五向摇杆、SPI 屏幕、蜂鸣器、用户设置、状态显示和 UART 通信 |
| 功率级 | 共用功率级 | 2S 电容组、放电 MOSFET、焊笔、续流、Kelvin 采样和硬件保护 |

最终安全许可由功率/控制板本地逻辑决定。`ESP32-C3` 只能提出用户请求，不能通过 UART 直接绕过 CH32M030 的联锁或故障状态。

## 2. MCU 职责

### 2.1 CH32M030K8U7

CH32M030 是功率控制 MCU，职责包括：

- 通过 I²C 读取 BQ25792 的 VBAT 得到电容组总压，通过 `PA4` 读取中点电压并计算两节单体电压；
- 读取接触检测、温度和 VBUS；
- 读取本机两个用户按键（`PA10`、`PC5`）；
- 读取 INA240 电流测量信号并执行波形、峰值和能量计算；
- 管理 SAFE、CHECK、AUTO、DEBOUNCE、COUNTDOWN、FIRING、COOLDOWN 和 FAULT 状态；
- 产生预焊、间隔和主焊脉冲；
- 管理 BQ25792、TPS2553 及其他 I²C 设备；
- 直接完成 USB-C/PD 通信和充电许可；
- 读取 `CMP2` 过流事件和故障状态；硬件单体过压由 74LVC08 直接切断充电，当前引脚预算未分配 `CELL1_OV_N`/`CELL2_OV_N` 采集输入；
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

ESP32-C3 不直接连接功率 MOSFET 栅极，不直接产生最终焊接波形，不直接清除功率级故障状态，也不负责单体过压的最终切断。

## 3. 功率/控制板接口（CH32M030K8U7）

`CH32M030K8U7` 为 QFN32、24 GPIO、16 个外部 ADC 通道、1 组 UART、1 组 I²C、1 组 SPI、7 通道 DMA、2 组 USB-PD 控制器/PHY、2 个半桥预驱资源和 6 个 MV 预驱 IO，最高 72 MHz。QFN32 未键合独立 `NRST`，外部复位由 POR、电源监控或电源重启完成。`VB0`、`VB1/VB2/VB3` 一律 NC。未采用资源和被排除引脚见第 11 节。

```text
TIM1_CH1N/CH2N (PB8/PB10) ─────────→ GATE_A/GATE_B (Q1/Q2、Q3/Q4)
INA240 OUT ──┬─────────────────────→ PA8 / ADC_IN7
             └── 47k/10k ──────────→ ISP1 (pin 32) → OPA3 → CMP2_P → CMP2（内部 DAC）→ TIM1 内部刹车
PA13 / CHARGE_REQ ─────────────────→ 74LVC08 第二门 2B（高有效，10 kΩ 下拉）
USBPD0 CC1R/CC2R (PA0/PA1) ─────────→ USB-C CC1/CC2
PA10 / USER_BUTTON1_N ─────────────→ 本机按键 1
PC5 / USER_BUTTON2_N ──────────────→ 本机按键 2（VHV 供电）
PB0/PB1 (UDP/UDM) ──────────────────→ USB-C D+/D−
PA2/PA3 (SDI) ──────────────────────→ SWCLK/SWDIO 调试
PB5/PB6 (UART1) ────────────────────→ ESP32-C3 GPIO21/GPIO20
PA14 / ADC_IN9 ─────────────────────→ NTC_SENSE
PB2/PB3 (I2C1) ─────────────────────→ BQ25792（0x6B）；方案 C OLED（0x3C）
```

### 3.1 电源与地

| 引脚 | 网络 | 来源 | 约束 |
| --- | --- | --- | --- |
| `VDD33` pin 21 | `3V3` | 系统 `3V3` 控制轨 | 3.3 V 控制/模拟轨；必须直接连接系统 `3V3` 网络 |
| `VDD8` pin 19 | `VDD8` | CH32 内部高压 LDO，从 `VHV` 生成 | 4.0–10.5 V；`VDD8_SEL` 选择 5–10 V；外接 10 µF 去耦 |
| `VHV` pin 22 | `VBUS` | USB-C VBUS，经输入保护/OVP | 4.0–29 V；保持 `VDD33 ≤ VDD8 ≤ VHV` |
| `VSO` pin 10、`VS1/VS2/VS3` pin 14 | `GND` | 低边驱动参考 | 高侧不使用，`VS` 不悬空 |
| EP | `GND` | 裸露焊盘 | 过孔阵列接地，按功率/模拟回流规则布局 |

电源拓扑：

```text
系统 3V3 ──► VDD33 pin 21 ──► 内核 LDO、IO、ADC 参考
                     │
                     └── 100 nF + 1 µF 到 GND

USB-C VBUS ──► VHV pin 22 ──► 内部高压 LDO ──► VDD8 pin 19 ──► LO0/LO1 预驱（VGS = VDD8）
                     │                    │
                     │                    └── 10 µF 到 GND
                     └── 10 µF 到 GND

VSO / VS1..VS3 ──► GND（高侧不用）
```

数据手册内部为三级 LDO：`VHV → VDD8 → VDD33 → 内核`；外部给 `VDD33` 供 3.3 V 是该手册允许的可选方式，但必须满足 `VDD33 ≤ VDD8 ≤ VHV`。`VDD8_SEL=01`（8.0 V，7.8–8.2 V）要求 `VHV ≥ 8.8 V`；`VDD8_SEL=00`（5.0 V）要求 `VHV ≥ 5.8 V`。本方案焊 MOSFET 选 8 V 档，因为 `VGS = VDD8`，否则 `RDS(on)` 和均流风险变大。

设计要点：`VDD33` 接系统 `3V3`；`VDD8` 由内部 LDO 从 `VHV` 产生，不得与 `3V3` 短接；`VHV` 取自 USB-C VBUS。USB 拔出时 `VHV` 与系统 `3V3` 掉电，不能靠余电点火；VBUS 低于约 8.8 V 时 `VDD8` 达不到 8 V（与是否经过 PD 协商无关；非 PD 12 V 直接输入只要 VBUS 足够即可），**焊接必须在软件联锁中禁止**，只能充电或显示。

热预算：高压 LDO 的功耗为 $(VHV - VDD8) \times I_{VDD8}$，其中 $I_{VDD8}$ 主要是预驱开关电荷，单次脉冲 460 nC×2 路；在 12 V VBUS、8 V VDD8 下，即使按 1 kHz 连续满幅开关，平均电流也只 mA 级，温升可忽略。若长时间高压待机导致芯片发热，先降低 `VDD8_SEL` 而不是外部串阻。CH32M030 的 ADC 参考就是 `VDD33`，满量程随 3.3 V 轨波动，去耦必须就近放置。

### 3.2 USB-C 与 USB-PD

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA0` pin 23、`PA1` pin 24 | `USBPD0` 的 `CC1R/CC2R`，接 USB-C `CC1/CC2` | 内置可控 Rd；CC 用低电容 ESD，靠连接器放置；不得串入破坏 BMC 眼图的大阻值电阻 |
| `PB4` pin 6 | `VBUS_SENSE`，200 kΩ / 22 kΩ 分压，12 V → 1.189 V | 引脚输入上限 `VDD33 − 0.9 V` = 2.4 V；硬件 OVP 复位阈值 1.5 V，对应 VBUS 约 15.1 V |
| `VHV` pin 22 | 高压输入，同时作为 VBUS 供电 | 见 3.1 节 |

VBUS 采样与电源路径拓扑：

```text
USB-C VBUS ─┬─ TVS/瞬态钳位 ─┬─► VHV pin 22
            │                 └─► BQ25792 输入
            └─ Rtop 200 kΩ ─┬─► PB4 / ADC_IN17（OVP 比较，阈值 1.5 V）
                            └─ Rbot 22 kΩ ─ GND

CC1 ── 低电容 ESD ──► PA0（USBPD0 CC1R）
CC2 ── 低电容 ESD ──► PA1（USBPD0 CC2R）
```

取值计算：分压比 $22/(200+22)=0.0991$，12 V 时引脚为 1.189 V；数据手册的 OVP 上升阈值为 1.5 V，因此硬件 OVP 点为 $1.5/0.0991\approx15.1\text{ V}$，高于 PD 请求的 12 V、低于器件 29 V 上限。引脚绝对上限 `VDD33 − 0.9 V` = 2.4 V，对应 VBUS 24.2 V，高于 OVP 点，因此正常运行时先由 OVP 复位，引脚不会先到上限。源阻抗 $200\text{ k}\parallel22\text{ k}=19.8\text{ k}\Omega$，12 V 时分压电流 54 µA、功耗 0.65 mW；折算分辨率 $0.806/0.0991\approx8.1\text{ mV/LSB}$。`PB4` 同时承担 VHV 检测和硬件过压复位，不能分配其他功能。

CH32M030 直接完成 USB-C/PD 通信与充电许可；方案 B 使用独立的 `CH224Q` PD sink，方案 A/C 原理图不装配 `CH224Q`。功能覆盖：

- USB-C attach、detach 和 CC 状态识别；
- PD BMC 物理层和消息收发；
- Source Capabilities 读取；
- 5 V、9 V、12 V 档位选择；VBUS 工作上限锁定 12 V，不请求 15/20 V PDO；
- Request、Accept、Reject、Wait 和 PS_RDY；
- Message ID、GoodCRC、超时、Soft Reset、Hard Reset 和重试；
- VBUS 实测确认；
- 与 BQ25792、单体过压和充电请求的联锁。

CC1/CC2、D+/D− 和 VBUS 都必须做连接器侧 ESD/浪涌保护，不能只依赖 CH32 内部 ESD。CC 线选用低电容 USB-C ESD 阵列，额定工作电压高于 CC 最大电压，ESD 回流就近到连接器地。方案 B 的 PD 流程单独记录在 [方案 B USB PD 设计](pd.md)。

### 3.3 USB 数据、SDI 调试与固件升级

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

CH32M030 USBFS 作为 USB Device，提供数据通信与 USB IAP 固件升级。USB-C 座、ESD、`D+/D−` 匹配和 VBUS 保护都放在 CH32M030 所在的功率/控制板，`D+/D−`、`CC1/CC2` 和 VBUS 不跨板排线。ESP32-C3 不接 USB-C，`GPIO18/19` 不承担通用 USB。

WCH 两线 SDI 调试保留在 `PA2/PA3`：

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA2` pin 25 | SDI `SWCLK` | 输入；10 kΩ 下拉到 GND |
| `PA3` pin 26 | SDI `SWDIO`（`SWDIO/SWIO`） | 双向；10 kΩ 上拉到 3V3 |

```text
调试器 SWCLK ──► PA2 / SWCLK
调试器 SWDIO ◄─► PA3 / SWDIO/SWIO
```

SDI 用于开发调试和固件烧录，USBFS/IAP 作为现场升级路径，两者共存。`PA2/PA3` 同时是 `CC3/CC4` 和 `ADC_IN15/16` 的复用脚，本方案不复用；`AFIO_PCFR1` 不把 I²C 或 UART 映射到这两脚，UART 的 CTS/RTS 硬件流控必须关闭（见 3.4 节）。

### 3.4 板间 UART

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PB6` pin 8 | `UART1_TX`，`UART1_RM=010` | 3.3 V 电平；串联电阻 + ESD |
| `PB5` pin 7 | `UART1_RX`，`UART1_RM=010` | 同上 |

拓扑：

```text
CH32 PB6 / TX ── 100 Ω ──► 排线 ──► ESP32-C3 GPIO20 / RX
CH32 PB5 / RX ◄─ 100 Ω ── 排线 ◄── ESP32-C3 GPIO21 / TX
每根信号线：低电容 ESD 到 GND
```

100 Ω 串联电阻限制边沿和回灌电流，两端都是 3.3 V 电平，不需要电平转换。完整板对板连接器网络表见 [板对板连接器网络](board-to-board.md)；方案 A 只跨板 `CH32_UART_TX`、`CH32_UART_RX`、`3V3` 和 `GND`。

`PB0/PB1` 被 USBFS 占用，`PA2/PA3` 保留给 SDI，因此 UART 使用 `UART1_RM=010` 的 `PB6/PB5`，同时保留 USB 和两线 SDI。`PB5/PB6` 同时是外部高速晶振 `XI/XO`，本方案不接外部 HSE，系统时钟由内部 HSI/PLL 提供，USB/USB-PD 的时钟精度和稳定性列入验收。该重映射的硬件流控脚为 `CTS=PA2`、`RTS=PA4`，分别与 SDI 和 `MID_V_SENSE` 冲突，因此固件只启用 TX/RX 并关闭 UART 硬件流控。UART 是控制平面，不是安全关断链路；协议和超时见第 7 节。板间排线不得把 UART 线与高 `di/dt` 功率回路平行长距离布置。

### 3.5 电流采样

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PA8` pin 31 | `ISENSE_AMP`，`ADC_IN7`，接 INA240 输出 | 100 Ω 串联 + 1 nF；不设分压 |
| `ISP1` pin 32 | `ISENSE_CMP`，经分压进 OPA3 后接 `CMP2_P` | 47 kΩ / 10 kΩ 衰减 0.1754 + 100 pF；与 `PA8` 同源 |

拓扑：

```text
INA240A1 OUT ──┬── 100 Ω ──┬──► PA8 / ADC_IN7
               │            └── 1 nF ── AGND
               └── 47 kΩ ──┬── 10 kΩ ── AGND
                            ├── 100 pF ── AGND
                            └──► ISP1 pin 32 → OPA3（×4，VF=0.55 V）→ CMP2_P
```

计算：4 只并联 MOSFET 的等效 $R_{DS(on)}=0.1125\text{ m\Omega}$，电流 $I$ 产生 $V_{DS}=I\times0.1125\text{ m\Omega}$；INA240 输入先经 1/2 分压、再乘以增益 20，总增益 10，因此 2500 A 时输出 $2500\times0.1125\text{ m}\times10=2.8125\text{ V}$。ADC 单码 0.806 mV 对应电流 $0.806\text{ mV}/(10\times0.1125\text{ m\Omega})\approx0.72\text{ A/LSB}$。输入的 1/2 分压、Kelvin 取样和 INA240 选型见 [current-sense.md](current-sense.md)。ADC 前 RC 截止频率为 $1/(2\pi\times100\times1\text{ n})\approx1.59\text{ MHz}$，不限制 6 ms 脉冲内的波形。

比较器支路 RC：$R_{th}=47\text{ k}\parallel10\text{ k}=8.25\text{ k}\Omega$，C=100 pF，时间常数 $\tau=0.825\ \mu\text{s}$，5τ≈4.1 µs，−3 dB 截止约 193 kHz；该 RC 与 OPA3 唤醒、INA240 建立/过载恢复时间共同决定布防前的 blanking（见 3.8 节）。

`PA8` 独占一路 ADC 通道，焊接窗口内做连续采样，用于电流波形、峰值和能量积分。

注意点：`PA8` 支路只做测量；过流保护由 `ISP1/OPA3/CMP2` 支路承担（见 3.8、第 5 节），不经过 `PA8` 的 ADC。OPA3 只用于阈值比较，不用于电流测量和能量积分，依据见 11.2 节。关断期间 `VDS` 约 5.9 V，INA240 输出饱和到高电平，`CMP2` 在空闲时处于触发态，必须在非焊接窗口屏蔽，布防时序见 3.8。零点必须在输入差分为零时校准，不能用关断续流状态代替。

### 3.6 电压采样

电容组总压不占用 CH32 ADC 通道，由 BQ25792 的 VBAT ADC 经 I²C 读取；直接 ADC 只保留中点电压，用于计算两节单体电压。

| 通道 | 引脚 | 上臂 / 下臂 | 设计输入上限 | ADC 引脚电压 | 满量程 | 源阻抗 | 分辨率 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `MID_V_SENSE` | `PA4` pin 29 / `ADC_IN5` | 10 kΩ / 82 kΩ | 3.15 V | 2.807 V | 3.70 V | 8.9 kΩ | 0.90 mV/LSB |

中点拓扑：

```text
Vin ── Rtop ──┬── Rbottom ── AGND
              │
              └──► PA4 / ADC_IN5
```

计算：$V_{ADC}=V_{in}\times R_{bottom}/(R_{top}+R_{bottom})$。中点比 $82/(10+82)=0.8913$，3.15 V → 2.807 V，满量程 3.70 V；源阻抗 $10\text{ k}\parallel82\text{ k}=8.9\text{ k}\Omega$，分压电流 34 µA，单码约 0.90 mV。源阻抗 8.9 kΩ，不使用 100 nF 采样电容或 1 kΩ 串联电阻；按长采样窗口采样，首板噪声不足时再按 6.1 节在 CH32 ADC 引脚评估加 RC，不改变分压比。分压电阻用 E24、0.1% 薄膜电阻。

`R38/R45` 是方案 A/B 复用焊盘：方案 A 装配 `10 kΩ / 82 kΩ`，方案 B 装配 `150 kΩ / 100 kΩ`。每次贴片只按一个方案装配对应阻值，不能同时装配两套，也不能要求同一组阻值同时满足两个方案；方案 B 的分压值只在该方案装配时生效。

总压与单体电压拓扑：

```text
2S 电容组正极 ──► BQ25792 BAT/VBAT 检测 ──I²C（0x6B）──► CH32M030 PB2/PB3
2S 电容组中点 ──► 10 kΩ / 82 kΩ ──► PA4 / ADC_IN5
```

单体电压计算：$V_{CELL2}=V_{MID}$，$V_{CELL1}=V_{PACK}-V_{MID}$；$V_{PACK}$ 来自 BQ25792 的 VBAT 读数，$V_{MID}$ 来自 `PA4`。静态总压只用于脉冲前联锁和能量估算的初值，6 ms 焊接脉冲内的 ESR 压降继续由 INA240 电流通道计算。

注意点：

- BQ25792 的 VBAT 读数必须做新鲜度检查：I²C 读取失败、超时或超过 50 ms 未成功刷新即判为无效，禁止焊接和充电请求；不能沿用旧值。
- BQ25792 的 VBAT 精度、更新周期和 USB 拔出后的可读性必须在首板验证；若精度不满足总压 3.75–6.3 V 的保护与显示要求，增加独立硬件比较器，不恢复已删除的 ADC 分压。
- `PA4` 与 `PA6` 内部短接，只有 `PA4` 一个网络可用，因此该脚上的 ISOURCE 功能不可用。
- 中点电压不参与保护，只用于显示和单体电压计算；6.3 V 以上由硬件过压保护独立动作。

### 3.7 温度与接触检测

| 功能 | 引脚 | 设计 | 注意点 |
| --- | --- | --- | --- |
| 温度采样 `NTC_SENSE` | `PA14` pin 3 / `ADC_IN9` | 10 kΩ 上拉到 `3V3`，10 kΩ B=3380 NTC 到 `AGND`；25 °C 1.65 V，80 °C 0.482 V，−40 °C 3.166 V | 芯片没有可读的内部温度传感器；NTC 开路按饱和故障处理；上拉电阻用 1%；固件保持 `ISP1_SEL_IO=0`、`QDET1_EN=0`，使 `ADC_IN9` 选 PA14 引脚 |
| 接触检测 `CH32_CONTACT_SENSE` | `PA7` pin 30 / `ADC_IN2` | 47 kΩ / 43 kΩ 分压，5.9 V → 2.819 V | 焊笔与工件接触确认，不是电流测量；阈值 1.0 V 对应漏极约 2.1 V，与 100 kΩ 下拉兼容 |

拓扑：

```text
NTC：3V3 ── 10 kΩ (1%) ──┬── 1 kΩ ──► PA14 / ADC_IN9
                          │             100 nF ── AGND
                          └── NTC B=3380, 25 °C 10 kΩ ── AGND

接触：WELD_DRAIN ── 100 kΩ ── AGND（R_DRAIN_DET，接在分压前）
      WELD_DRAIN ── 47 kΩ ──┬── 43 kΩ ── AGND
                             └── 1 kΩ ──► PA7 / ADC_IN2（100 nF 到 AGND）
```

NTC 计算：$V=R_{NTC}/(10\text{ k}+R_{NTC})\times3.3$，25 °C（10 kΩ）得 1.65 V，80 °C（约 1.71 kΩ）得 0.482 V，−40 °C（约 236 kΩ）得 3.166 V；NTC 开路时电压抬到 3.3 V，按饱和故障处理。接触计算：`R_DRAIN_DET` 100 kΩ 接在 `WELD_DRAIN` 对 AGND，位于 47 kΩ 之前，不与 43 kΩ 并联；分压比 $43/(47+43)=0.4778$，5.9 V → 2.819 V，阈值 1.0 V 对应漏极 2.09 V；100 kΩ 在 5.9 V 时约 59 µA、0.35 mW。

注意点：`PA14` 同时是 OPA3 内部输出到 `ADC_IN9` 的通道；只要 `ISP1_SEL_IO=0`，`ADC_IN9` 就仍由 PA14 引脚驱动，NTC 读数不受 OPA3 影响。`PA14` 的 Q_DET1 功能保持关闭（`QDET1_EN=0`）。CH32M030 只有 OTP 过温复位：结温过高时强制复位 MCU，不提供温度数值。数据手册中的 `TS` 是存储温度符号，不是温度传感器。

### 3.8 栅极驱动与硬件刹车

| 引脚 | 用途 | 约束 |
| --- | --- | --- |
| `PB8` pin 9 | `TIM1_CH1N` / `LO0`，`GATE_A`，驱动 Q1/Q2 | 每管独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；组内回路必须对称 |
| `PB10` pin 13 | `TIM1_CH2N` / `LO1`，`GATE_B`，驱动 Q3/Q4 | 同上 |
| `ISP1` pin 32 | `ISENSE_CMP`，经 47 kΩ/10 kΩ 从 INA240 输出，进 OPA3 后接 `CMP2_P` | 分压比 0.1754；OPA3 ×4、VF=0.55 V；与 `PA8` 同源 |
| `PA13` pin 2 | `CHARGE_REQ` | GPIO 推挽输出，高有效充电请求；不映射为 `TIM1_BKIN` |

拓扑：

```text
TIM1_CH1N (PB8/LO0) ── 2.2 Ω ──► Q1 gate
                    └─ 2.2 Ω ──► Q2 gate
Q1/Q2 每只：10 kΩ 栅源下拉，源极接 GND
TIM1_CH2N (PB10/LO1) ── 2.2 Ω ──► Q3 gate
                     └─ 2.2 Ω ──► Q4 gate
Q3/Q4 每只：10 kΩ 栅源下拉，源极接 GND
VDD8 pin 19 ──► 预驱供电（VGS = VDD8 = 8 V）

INA240 OUT ── 47 kΩ ──┬── 10 kΩ ── AGND
                      ├── 100 pF ── AGND
                      └──► ISP1 pin 32 → OPA3（NSEL=VSS，×4，VF=0.55 V）→ CMP2_P
CMP2（N 端：内部 4-bit DAC）──► TIM1 刹车输入（由 CMP2_BK_EN=1 使能）
```

驱动计算：单管 $Q_g\approx230\text{ nC}$，每组两只并联约 460 nC；按 MV 输出典型源电流 50 mA、灌电流 110 mA，开通 $460\text{ n}/50\text{ m}\approx9.2\ \mu\text{s}$，关断 $\approx4.2\ \mu\text{s}$。2.2 Ω 栅极电阻在 50 mA 下只降 0.11 V，不决定开关速度，作用是阻尼振铃和抑制组内不均流；真正的速度由 CH32 预驱电流能力决定。

设计：`TIM1` 用 `CH1N/CH2N` 在 `PB8/PB10` 产生两路低边栅极控制波形，`CC1NE/CC2NE=1`，单次预焊、间隔和主焊事件由硬件定时器产生，不使用任务延时。`TIM1_BDTR` 配置 `BKE=1`、`BKP=1`（高有效）、`AOE=0`、`OIS1N=OIS2N=0`；刹车时 `MOE` 异步清零，`GATE_A/GATE_B` 强制为低，且不会在下一个更新事件自动重开。`BKE=1` 用于使能 `TIM1` 刹车功能，供 `CMP2_BK_EN=1` 的片内通路使用；外部 `TIM1_BKIN` 不引出，`AFIO_PCFR1.TIM1_RM=000` 只把外部 BKIN 的 mux 落在未键合 `PA15` 并配置内部下拉，防止浮空误触发，这不是引脚分配，也不形成 `TIM1_BKIN_EXT` 网络。`PA13` 用作 `CHARGE_REQ`，不得映射到 `TIM1` BKIN。刹车只由 `CMP2` 经 `CMP2_BK_EN=1` 使能的片内通路触发。

过流刹车只使用 CH32M030 片上资源：`ISP_CTLR` 配置 `ISP1_EN=1`、`ISP1_NSEL=1`（负端 VSS）、`ISP1_GAIN=00`（×4）、`ISP1_VFBIAS=0`（0.55 V）、`ISP1_SEL_IO=0`（不占用 `ADC_IN9`，`PA14` 仍作 NTC 输入）；`QII_CFGR` 配置 `QII2_AE=1`、`QII2_CHPSEL=10`（P 端 ISP1 输出）、`QII2_CHNSEL=10`（N 端内部 4-bit DAC）、`QII2_DACEN=1`；`CMP_CTLR.CMP2_BK_EN=1` 把 `CMP2` 输出在片内接到 TIM1 刹车输入。不装配外部 comparator、故障锁存器或 driver permit 器件，也不经过 `PA13`；`PA13` 已分配为 `CHARGE_REQ`。`CMP3` 不使用。

阈值：ISP1 把 INA240 输出经 47 kΩ/10 kΩ 衰减后再放大 4 倍：$V_{ISP}=0.55+4\times\frac{10}{57}\times1.125\text{ mV/A}\times I=0.55+0.7895\text{ mV/A}\times I$。2500 A 时 $V_{ISP}=2.524\text{ V}$；内部 DAC 以 `VDD33` 为参考，16 档，0.1 V 起、0.2 V/档（约 253 A/档），`QII2_DAC=1011`（2.3 V）约 2217 A、`1100`（2.5 V）约 2470 A、`1101`（2.7 V）约 2723 A。数据手册给出 DAC 积分非线性 30 mV、`CMP2` 输入失调典型 2 mV / 最大 6 mV、传播延迟典型 30 ns，`QII2_HYPSEL` 可选 0–200 mV 迟滞；OPA3 输入失调 −8/+12 mV 按 ×4 折算到输出为 −32/+48 mV，折合电流约 −41/+61 A。OPA3 高饱和输出最低为 `VDD33−0.3 V`（3.1 V 供电时 2.8 V），2.7 V 档已接近饱和边界，优先选用 2.5 V 档；选档和首板阈值必须按实测校准。

布防时序：栅极关断时 `VDS` 约 5.9 V，INA240 输出饱和到高电平，`CMP2` 必然处于触发态，不能在空闲时保持置位，否则 TIM1 无法进入有效输出。每个脉冲的顺序为：

1. 空闲：`CMP2_BK_EN=0`，清 `TIM1` 的 `BIF`，确认电流为零；
2. 置 `MOE` 启动 TIM1 单次波形，两路栅极开通；
3. 等 blanking 结束（初始值 50 µs：覆盖栅极开通约 9.2 µs、INA240 建立/过载恢复至少 9.6 µs、比较器支路 RC 5τ≈4.1 µs、OPA3 唤醒最大 1 µs 和 `CMP2` 传播 30 ns，并留余量；首板实测后校准）后置 `CMP2_BK_EN=1` 布防；
4. 布防窗口内过流：`CMP2` → TIM1 刹车 → `MOE` 异步清零 → 栅极关断，`BIF=1`；
5. 用 TIM1 比较事件在脉冲结束前提前撤防（`CMP2_BK_EN=0`），脉冲结束后清除因关断饱和产生的 `BIF`。

注意点：每路同时驱动两只并联 MOSFET，单管栅极电荷约 230 nC，每组约 460 nC。CH32M030 的 MV 输出在 `VDD8 = 8 V` 时典型源电流约 50 mA、灌电流约 110 mA，理论开通约 9.2 µs、关断约 4.2 µs；这是分组驱动相对单管驱动的主要代价，必须用实际栅极波形、VDS 关断波形和 SOA 验收确认。若分组后开通/关断时间不满足 SOA 或均流要求，不得投板。`ISP1 → OPA3 → CMP2 → TIM1` 刹车是芯片硬件路径，不经过 CPU，但仍依赖 CH32 的 TIM1 时钟、`CMP2`、`OPA3` 和内部预驱；按设计决定不增加独立于 CH32 的第二道关断，MCU 在 `MOE=1` 期间卡死或内部预驱失效时没有外部器件可强制关断。OPA3 唤醒时间最大 1 µs，布防前必须已稳定；起始 blanking 窗口和脉冲末段撤防窗口内没有比较器保护，窗口长度必须按最坏电流上升速率与 SOA 核算。

### 3.9 用户按键

功率/控制板上的两个用户按键直接接 CH32M030；用户交互板不经过 UART 转发按键。

| 按键 | 引脚 | 电气约束 |
| --- | --- | --- |
| `USER_BUTTON1_N` | `PA10` pin 1 | 普通 GPIO 输入；10 kΩ 上拉到 `3V3`，按下接 GND |
| `USER_BUTTON2_N` | `PC5` pin 20 | HV IO 作 GPIO 输入；10 kΩ 上拉到 `3V3`，按下接 GND；无内部上拉；`VIH ≥ 2.0 V`、`VIL ≤ 0.7 V` |

拓扑：

```text
PA10：3V3 ── 10 kΩ ──┬── 1 kΩ ──► PA10 / USER_BUTTON1_N
                     │             100 nF ── AGND
                     └── 按键 ── GND

PC5： 3V3 ── 10 kΩ ──┬── 1 kΩ ──► PC5 / USER_BUTTON2_N
                     │             100 nF ── AGND
                     └── 按键 ── GND
```

设计：两键都是低有效数字输入，软件 10 ms 轮询并去抖；按下读取 0，释放读取 1。两者都没有 ADC 通道，不能做电阻分压扫描，只能独立按键。

注意点：`PC5` 由 `VHV`（VBUS）供电，`VHV` 未上电时 HV IO 不工作，固件必须把 `USER_BUTTON2_N` 按“释放/不可用”处理；`PA10` 由 `VDD33` 供电，任何 3V3 状态下都可读。PC5 无内部上拉，外部 10 kΩ 不能省；PC5 未上电时引脚耐压为 `VHV+6 V`，3V3 上拉与去耦不超限。两个按键不承担刹车或保护功能，不允许用长按绕过保护。

### 3.10 CH32M030K8U7 物理引脚表

| QFN32 脚 | 引脚 | 网络 | 外设/用途 | 复位与安全策略 |
| ---: | --- | --- | --- | --- |
| 1 | PA10 | `USER_BUTTON1_N` | GPIO 输入 | 10 kΩ 上拉到 3V3、1 kΩ 串联、100 nF；按下为低；不使用 ISP2 |
| 2 | PA13 | `CHARGE_REQ` | GPIO 推挽输出，高有效充电请求；直接接 74LVC08 第二门 2B | 10 kΩ 下拉到 GND，复位/高阻默认不请求；不映射为 TIM1_BKIN；外部过流刹车走片内 CMP2 通路 |
| 3 | PA14 | `NTC_SENSE` | `ADC_IN9` | 10 kΩ / 10 kΩ NTC 分压；保持 `ISP1_SEL_IO=0`、`QDET1_EN=0` |
| 4 | PB2 | `I2C_SDA` | I²C1 SDA，共 BQ25792/方案 C OLED | 开漏，4.7 kΩ 上拉到 3V3 |
| 5 | PB3 | `I2C_SCL` | I²C1 SCL，共 BQ25792/方案 C OLED | 开漏，4.7 kΩ 上拉到 3V3 |
| 6 | PB4 | `VBUS_SENSE` | `ADC_IN17`、VHV/OVP 检测 | 满足 `PB4 ≤ VDD33−0.9 V` |
| 7 | PB5 | `CH32_UART_RX` | `UART1_RX`，`UART1_RM=010`；原 XI 不使用 | 与 ESP32-C3 GPIO21 交叉；不使用外部 HSE；关闭 UART 硬件流控；串联电阻/ESD |
| 8 | PB6 | `CH32_UART_TX` | `UART1_TX`，`UART1_RM=010`；原 XO 不使用 | 与 ESP32-C3 GPIO20 交叉；不使用外部 HSE；关闭 UART 硬件流控；串联电阻/ESD |
| 9 | PB8 | `GATE_A` | `LO0` / `TIM1_CH1N`，驱动 Q1/Q2 | 每只 MOSFET 独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；复位默认低 |
| 10 | VSO | `GND` | 半桥 0 浮地；高侧未使用 | 接功率地，不悬空 |
| 11 | PB9 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 12 | VB0 | `NC` | 不连接 | NC，不接 Bootstrap 电容或电源 |
| 13 | PB10 | `GATE_B` | `LO1` / `TIM1_CH2N`，驱动 Q3/Q4 | 每只 MOSFET 独立 2.2 Ω 栅极电阻与 10 kΩ 下拉；复位默认低 |
| 14 | VS1/VS2/VS3 | `GND` | 半桥浮地，内部短接；高侧未使用 | 接功率地，不悬空 |
| 15 | PB11 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 16 | VB1/VB2/VB3 | `NC` | 不连接 | 一律 NC，不接 Bootstrap 电容或电源 |
| 17 | PB13 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 18 | PB15 | `NC` | 高侧 MVO 输出未使用 | NC，不接 |
| 19 | VDD8 | `VDD8` | MV 预驱供电，4.0–10.5 V | 内部高压 LDO 从 VHV 生成；外接 10 µF 去耦 |
| 20 | PC5 | `USER_BUTTON2_N` | HV IO 作 GPIO 输入 | 10 kΩ 上拉到 3V3（无内部上拉）；`VHV` 未上电时不可用；按下为低 |
| 21 | VDD33 | `3V3` | 3.3 V 控制/模拟供电 | 必须连接系统 `3V3` 网络，就近去耦 |
| 22 | VHV | `VBUS` | CH32 高压供电，4.0–29 V | 来自 VBUS，经输入保护/OVP |
| 23 | PA0 | `USB_C_CC1` | `USBPD0 CC1R` | 内置可控 Rd；CC1 低电容 ESD 到 GND，靠连接器放置 |
| 24 | PA1 | `USB_C_CC2` | `USBPD0 CC2R` | 内置可控 Rd；CC2 低电容 ESD 到 GND，靠连接器放置 |
| 25 | PA2 | `SDI_SWCLK` | SDI `SWCLK` | 10 kΩ 下拉到 GND；UART 硬件流控 CTS 不使用 |
| 26 | PA3 | `SDI_SWDIO` | SDI `SWDIO/SWIO` | 10 kΩ 上拉到 3V3；CC4/ADC_IN16 不复用 |
| 27 | PB0 | `USB_DP` | USBFS `UDP`，接 USB-C D+ | 串联匹配电阻/ESD，按 USB 差分规则布线 |
| 28 | PB1 | `USB_DM` | USBFS `UDM`，接 USB-C D− | 串联匹配电阻/ESD，按 USB 差分规则布线 |
| 29 | PA4 | `MID_V_SENSE` | `ADC_IN5` | 10 kΩ/82 kΩ 分压后输入，无 100 nF/1 kΩ RC；与 PA6 内部短接，PA6 不单独使用 |
| 30 | PA7 | `CH32_CONTACT_SENSE` | `ADC_IN2` | 分压/RC 后输入 |
| 31 | PA8 | `ISENSE_AMP` | `ADC_IN7` / `ISN1`，外部 INA240 输出 | 单端 ADC 采样；`ISP1_NSEL=VSS`，PA8 不接 OPA3 负端 |
| 32 | ISP1 | `ISENSE_CMP` | ISP1 正输入，接 INA240 经 47 kΩ/10 kΩ 衰减 | 与 `PA8` 同源；OPA3 ×4、VF=0.55 V → `CMP2_P` |
| EP | GND | `GND` | 裸露焊盘 | 接地并按功率/模拟回流规则布局 |

### 3.11 充电请求与许可接口

| 项 | 设计 |
| --- | --- |
| MCU 输出 | `PA13`（QFN32 pin 2）推挽输出 `CHARGE_REQ`，高有效；10 kΩ 下拉，复位/高阻默认不请求 |
| 去向 | 经静态装配选择接到共用 `CHARGE_REQ` 网络，送 74LVC08APW pin 5（2B） |
| 静态选择 | 方案 A/C 由 CH32 `PA13` 驱动；方案 B 由 ESP32-S3 `GPIO14` 驱动；未选方案通过 DNI/0 Ω 隔离，禁止同时驱动 |
| 逻辑 | `CELLS_OK = CELL1_OV_N AND CELL2_OV_N`；`CHARGE_OK = CELLS_OK AND CHARGE_REQ`；`CHARGE_OK` 分别缓冲驱动 TPS2553 EN（高有效）和 `BQ_CE_DRV`；`BQ_CE_DRV` 送 BQ25792 本地 HIZ 逻辑转换（见 [charging.md](charging.md) §8.2）控制 `CHG_ILIM_HIZ`，BQ25792 CE 直接接地 |
| 复位/掉电 | PA13 外部 10 kΩ 下拉，CH32 复位或掉电时 `CHARGE_REQ=0`。74LVC08 无供电时自身输出高阻，BQ25792 本地 HIZ 逻辑转换默认拉低 `CHG_ILIM_HIZ`，BQ25792 默认处于 HIZ；TPS2553 EN 默认关闭。完整拓扑见 [charging.md](charging.md) §8.2；首板验收必须测 3V3 掉电与 brownout 时 HIZ/EN 均保持关闭 |
| 固件 | 禁止用 I²C 单独绕过硬件许可开启充电；`CHARGE_REQ` 只能在 VBUS、BQ25792 配置、单体与温度检查通过后置高 |
| 状态读取 | BQ25792 `INT#`（pin 21）不连接；通过 I²C 每 50 ms 轮询状态和 `FLAG` 寄存器，不使用中断 |
| 过压状态采集 | 当前 CH32 引脚预算未分配 `CELL1_OV_N`/`CELL2_OV_N` 输入；方案 A/C 仅依赖 74LVC08APW 硬件许可切断充电，不能由 MCU 区分单体故障身份。若需显示或记录故障身份，必须在后续修订中增加输入或独立采集器件 |

### 3.12 I²C 总线与方案 C OLED

CH32M030 的 I2C1 使用 `PB2`（SDA，pin 4）和 `PB3`（SCL，pin 5），开漏，4.7 kΩ 上拉到 `3V3`，总线速率 400 kHz。总线上挂载 BQ25792（7-bit 地址 0x6B）；方案 C 在同一总线上增加 I²C OLED（SSD1306 兼容，7-bit 地址 0x3C，SA0 固定低）。

| 器件 | 地址 | 说明 |
| --- | --- | --- |
| BQ25792 | 0x6B | 充电配置、状态和 VBAT 读取；优先级高于显示 |
| 方案 C OLED | 0x3C | 4 针 I²C OLED，VCC 接系统 `3V3`，模块电源脚就近 100 nF + 1 µF 去耦 |

注意点：OLED 与 BQ25792 地址不冲突；方案 C 上电后先完成 BQ25792 初始化，再初始化 OLED。OLED 单帧刷新不得长时间占用总线，BQ25792 的 VBAT 读取按 3.6 节的 50 ms 新鲜度要求执行，超时必须重试或报故障。总线锁死时用 9 个 SCL 脉冲加 STOP 恢复并重新初始化两个器件。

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
| `GPIO20` pin 27 | `CH32_UART_TX` | UART1 RX（GPIO matrix），接 CH32 PB6 |
| `GPIO21` pin 28 | `CH32_UART_RX` | UART1 TX（GPIO matrix），接 CH32 PB5 |

设计：经 GPIO matrix 映射到 UART1，与 CH32M030 的 `PB6/PB5` 交叉连接，兼作 ESP32-C3 下载串口。

注意点：复位和 ROM 阶段这两脚仍是 UART0 默认脚，会输出启动日志；CH32M030 按帧头、长度和 CRC-16 丢弃无效帧。串联电阻 + ESD。

### 4.5 启动与下载

| 模式 | GPIO2 | GPIO8 | GPIO9 |
| --- | ---: | ---: | ---: |
| SPI Boot | 1 | 任意 | 1 |
| Joint Download Boot | 1 | 1 | 0 |

GPIO2 由 `LCD_DC` 上拉保持高；GPIO8 由蜂鸣器低有效电路上拉保持高；GPIO9 由 `LCD_RST_N` 上拉保持高。下载时在 `CHIP_EN` 复位/重新上电期间按住 BOOT 按键拉低 GPIO9，释放后回到 SPI Boot；ESP32-C3 固件下载走 UART0/GPIO20-21；CH32M030 固件通过 USB IAP/USBFS 下载。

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
| GPIO18 | 25 | `NC` | 不连接 USB-C | ESP32-C3 不承担通用 USB；NC，不接外部电路 |
| GPIO19 | 26 | `NC` | 不连接 USB-C | ESP32-C3 不承担通用 USB；NC，不接外部电路 |
| GPIO20 | 27 | `CH32_UART_TX` | UART1 RX（GPIO matrix），接 CH32 PB6 | 替代 UART0 下载串口；串联电阻/ESD |
| GPIO21 | 28 | `CH32_UART_RX` | UART1 TX（GPIO matrix），接 CH32 PB5 | 替代 UART0 下载串口；串联电阻/ESD |

## 5. 保护与联锁

放电路径不增加外部保护器件，过流保护使用 CH32M030 片上资源：

```text
INA240 OUT ── 47 kΩ/10 kΩ ──► ISP1/OPA3（×4）──► CMP2_P
                                                    │
                                      CMP2（N 端内部 4-bit DAC）
                                                    │ CMP2_BK_EN
                                                    ▼
                                       TIM1 刹车输入 → MOE 异步清零
                                                    ▼
                                    LO0/LO1 低 → GATE_A/GATE_B 关断
```

方案 A 不装配外部 comparator、故障锁存器和 driver permit 逻辑。过流关断不走 `ADC → CPU → GPIO → 栅极关闭`：比较器比较和 TIM1 刹车都由芯片硬件完成，不经过 CPU；软件只负责布防/撤防时序、读取 `BIF` 记录故障和重新使能。单体过压切断、充电许可等其余保护不受本决定影响。

该设计的边界（已接受的风险，不是待补项）：

- MCU 复位、掉电或 brownout：TIM1 输出和内部预驱回到默认关闭，栅极 10 kΩ 下拉保证关断；
- MCU 在 `MOE=1` 期间卡死、时钟丢失或内部预驱失效：没有独立于 CH32 的第二道关断，功率级无法被强制关闭；
- 故障锁存由软件完成：`AOE=0` 保证刹车后不自动重开，但故障记录依赖软件读取 `BIF` 并保存；
- 每个脉冲的起始 blanking 窗口和末段撤防窗口内没有比较器保护，窗口长度必须在 SOA 与最坏电流上升速率下核算。

共用功率板必须为两套栅极分配提供互斥装配：方案 A/C 将 Q1/Q2 的独立栅极电阻接到 `GATE_A`、Q3/Q4 接到 `GATE_B`，并使用 CH32 片上 `CMP2 → TIM1` 刹车；方案 B 保持单颗 `UCC27624DGN` 的双通道输出，OUTA 经独立 Rg 接 Q1/Q2，OUTB 经独立 Rg 接 Q3/Q4，并使用用户交互板上的 `LM393DGKR → 锁存 → permit → DRIVER_EN_SAFE → UCC27624 EN` 硬件链路。两套栅极网络通过 DNI/`0 Ω` 选择，不得同时连接，也不得让未装配方案的驱动器输出与另一方案并联。方案 A/C 原理图不装配 `UCC27624DGN`、`CH224Q`、`LM393DGKR`、`SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR`；方案 B 的功率板不再放置 `LM393DGKR`、`SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR`。

## 6. 采样与定时器要求

本节只列跨模块的采样与时序约束，各通道引脚和分压值见 3.2、3.5 至 3.7 节。

| 项 | 要求 |
| --- | --- |
| ADC 触发 | `TIM2_CC1` 作为外部触发源；`ISENSE_AMP` 在焊接窗口内连续采样，慢速通道使用长采样窗口 |
| 焊接波形 | 单次预焊、间隔和主焊由 `TIM1` 硬件定时器产生，不用任务延时作最终脉宽 |
| 过流刹车 | `CMP2`（P=`ISP1/OPA3` 输出，N=内部 DAC）经 `CMP2_BK_EN` 进 TIM1 刹车，硬件清 `MOE`；布防/撤防见 3.8 |
| 校准 | 保存每路 ADC 零点、增益、电流换算、电容容量和 MOSFET 等效参数 |

### 6.1 ADC 公共电气约束

低速通道的 ADC 前端按通道区分，不要求所有通道都使用 1 kΩ + 100 nF：跨板或长线通道（如 `NTC_SENSE`、接触检测）优先在 ADC 引脚放 100 nF 到 `AGND` 作为采样电荷桶和噪声滤波；1 kΩ 串联电阻不是必需，只有需要限制 ESD/瞬态电流或隔离采样电荷时才加，可只在跨板/长线通道保留。本地低阻或源阻抗已低于 55 kΩ 的通道可按噪声实测减小或省略 100 nF。方案 A/C 的 ADC 在功率板 CH32 上，需要时放在 CH32 ADC 引脚，不在用户板重复；`MID_V_SENSE` 按本方案 10 kΩ/82 kΩ（源阻抗 8.9 kΩ）不需要 100 nF，方案 B 的 150 kΩ/100 kΩ 才在交互板 ADC 引脚加 100 nF。分压电阻优先选用 E24 值，E24 无法满足比值时只使用 E96 值；分压电阻用 0.1% 薄膜电阻，NTC 上拉用 1%。各通道源阻抗按 3.2、3.6、3.7 节实际分压值核算；低速通道配置长采样窗口，首板实测采样建立和噪声，不足时再加 RC 或 OPA 缓冲，不改变分压比。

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
| CH32M030 复位或掉电 | 撤销请求，等待重新自检 | 显示控制板离线 | TIM1 输出与内部预驱默认关闭，栅极 10 kΩ 下拉 |
| ESP32-C3 复位或掉电 | UART 超时后撤销焊接请求 | 重新初始化 UI | 不允许继续焊接 |
| UART 断线或协议错误 | 进入安全状态并记录通信故障 | 显示通信故障 | 不允许焊接 |
| CMP2 过流触发 | TIM1 刹车自动清 `MOE`；固件读取 `BIF` 记录故障 | 显示故障 | `CMP2 → TIM1` 硬件直接关断，`AOE=0` 不自动重开 |
| 单体过压 | 硬件切断充电；当前未分配 `CELL1_OV_N`/`CELL2_OV_N` 状态输入，无法识别故障身份 | 不显示单体故障身份（未采集） | 硬件切断充电 |
| VDD8 或 3V3 欠压 | 撤销请求/复位 | 显示电源故障 | 内部预驱欠压关闭或 POR 复位关断栅极 |

故障清除必须先停止波形、撤销焊接请求、确认电流回零且 `CMP2` 已释放，再由 CH32M030 在 `CMP2_BK_EN=0` 状态下清 `BIF` 并重新置 `MOE`。不得由 ESP32-C3 清除故障。CH32M030K8U7 没有键合外部 `NRST`，复位通过 POR、电源监控或电源重启完成。

## 9. 验收标准

- 两路栅极输出 `PB8/PB10` 分别驱动 Q1/Q2、Q3/Q4，满足栅极电压、源/灌电流、振铃、Miller 平台、四管均流和关断时间指标；
- ADC 通道数、采样速率、定时触发和输入范围满足电流波形与慢速测量指标；
- `TIM1` 完成单次波形；布防窗口内 `CMP2` 触发后 `MOE` 异步清零、`GATE_A/GATE_B` 均为低且不自动重开；`CMP2_BK_EN=0` 时关断饱和输入不误触发；
- USB（`PB0/PB1`）、UART（`PB5/PB6`）和两线 SDI（`PA2/PA3`）同时保留，互不复用；SDI 烧录/调试与 USB IAP 均可独立使用；
- 第 3 节、第 4 节 pin table 与下载、复位、启动脚约束一致；
- 总压只来自 BQ25792 VBAT 读数，读取失败或超过 50 ms 未刷新时禁止焊接；`PA4` 中点电压计算的两节单体电压与外部万用表一致；
- 两个用户按键（`PA10`、`PC5`）低有效和去抖正常；`VHV` 未上电时 PC5 按键按释放处理且不产生误动作；
- UART 在焊接干扰下满足 115200 8N1、CRC-16、100 ms 心跳和 300 ms 安全超时；
- CH32M030 USBFS 枚举、USB Device 收发和 USB IAP 固件升级正常；
- CH32M030 与 ESP32-C3 分别掉电时无反向供电且功率级保持关闭；
- `USBPD0` 的 attach、PDO、Request、Accept/PS_RDY、detach 和 Hard Reset 正常；
- `ISP1 → OPA3 → CMP2` 阈值档位、迟滞、失调、30 ns 传播延迟及 blanking/撤防窗口满足过流保护时序；初始 blanking 不得小于 50 µs，并按首板实测的 INA240 过载恢复、RC 5τ、OPA3 唤醒和栅极开通时间校准；栅极输出和 MOSFET VDS 关断波形满足指标。

## 10. 依据

- [MCU 选型](../selection/mcu-selection.md)
- [控制与状态机](control.md)
- [电流采样与自校准](current-sense.md)
- [过流比较器与故障锁存选型（方案 B 参考）](../selection/overcurrent.md)
- [充电](charging.md)
- [均衡与过压保护](balancing-and-ovp.md)
- [CH32M030 数据手册 V1.3](https://www.wch.cn/downloads/CH32M030DS0_PDF.html)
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
| 010 | PB6 | PB5 | CTS=PA2、RTS=PA4；关闭硬件流控后仅用 TX/RX | 本方案选用 |
| 011 | PB1 | PB0 | USBFS `UDM/UDP` 占用 | 与 USB 冲突 |
| 100 | PA3 | PA2 | 与 SDI `SWCLK/SWDIO`、PD1 `CC3/CC4` 复用 | 保留 SDI，不选 |
| 101 | PA2 | PA3 | 与 100 方向相反，仍占 SDI | 不选 |

`UART1_RM=010` 让 UART 与 USB（PB0/PB1）、SDI（PA2/PA3）共存；它的 CTS/RTS 落在 PA2/PA4，分别与 SDI 和 `MID_V_SENSE` 冲突，因此固件必须关闭 UART 硬件流控，只使用 TX/RX。

### 11.2 ISP1/ISP2 与内部 OPA/CMP

CH32M030 的 ISP 是电流采样，不是 In-System Programming。ISP1 的差分对是 `ISP1`（pin 32）与 `ISN1/PA8`（pin 31），前端为 OPA3，后端可接 CMP2/CMP3。`ISP1` 引脚本身没有 ADC 通道，AD 采样只发生在 `PA8/ADC_IN7`；OPA3 的输出固定在内部 `ADC_IN9`。

| 指标 | OPA3（ISP1） | INA240A1（本方案） |
| --- | --- | --- |
| 输入共模上限 | `VDD33 − 1.5 V` ≈ 1.8 V | −4 至 80 V |
| 输入失调 | 3 mV typ，−8/+12 mV max | 25 µV max |
| 增益 | PGA 4/8/16/55 | 20 |
| 距轨输出摆幅 | 300 mV | 轨到轨 |

本方案测量 4 只并联 MOSFET 的 `VDS`，`RDS(on)` 约 0.1125 mΩ，2500 A 时 `VDS` 仅 281 mV；关断时该节点约 5.9 V。若用 ISP1 直接做电流测量，输入失调折算误差很大，因此 ISP1 不能承担本方案的电流测量与能量积分。本方案只把 ISP1 用于过流比较：INA240 输出经 47 kΩ/10 kΩ 衰减后送入 `ISP1`，OPA3 配为 ×4、VF=0.55 V 单端输入，输出只送 `CMP2_P`；`ISP1_SEL_IO=0` 不占用 `ADC_IN9`，`PA8/ADC_IN7` 仍由 INA240 直接驱动做测量。OPA3 失调折合过流阈值误差约 −41/+61 A，已在 3.8 节计入。

ISP2 不使用：`PA10` 已用作 `USER_BUTTON1_N`，其 `ISP2` 功能关闭；负输入 `ISN2/PA11` 在 K8U7 QFN32 未键合。ISP1/ISP2 是电流采样模拟前端，不是编程或调试接口。

### 11.3 高侧/MVO 输出与 VB/VS

K8U7 的官方资源是 2 个半桥预驱和 6 个 MV 预驱 IO，不是四路独立低边栅极驱动器。`PB9/HO0`、`PB11/HO1`、`PB13/HO2`、`PB15/HO3` 是高侧或 MVO 输出，输出专用，不能作为 UART RX 或 ADC 输入；`VB0`、`VB1/VB2/VB3` 是高侧自举电源，`VSO`、`VS1/VS2/VS3` 是高侧浮地。

本方案功率级是四只低边并联 MOSFET，因此改用 `PB8/LO0`、`PB10/LO1` 两路低边输出分组驱动，高侧全部不用：`VB0/VB1..VB3` 一律 NC，`VSO/VS1..VS3` 接 `GND` 而不悬空。四路独立分配会占用四个引脚，分组后释放两个引脚位，但释放出的高侧输出脚不能换成输入功能。

### 11.4 未键合与不可用引脚

| 引脚 | 原因 |
| --- | --- |
| `PA15`、`PC0`、`PC1` | QFN32 未键合，导致没有独立 `NRST` 和默认 UART 脚 |
| `PA11/ISN2` | QFN32 未键合，ISP2 只能单端使用 |
| `PB12/LO2`、`PB14/LO3` | QFN32 未键合，低边预驱只有 `LO0/LO1` 两路 |
| `PA6` | 与 `PA4` 内部短接，只能按一个网络使用，因此 `PA4` 上的 ISOURCE 不可用 |

### 11.5 当前空闲引脚

当前没有剩余可作 GPIO/ADC 输入的引脚：`PA10` 已给 `USER_BUTTON1_N`，`PC5` 已给 `USER_BUTTON2_N`，`PA13` 已给 `CHARGE_REQ`，`ISP1` 固定为过流比较输入，`PA14/PA4/PA7/PA8` 为采样输入。`PB9/PB11/PB13/PB15` 为 MVO 推挽输出，不支持输入。
