# 栅极驱动

本文描述方案 B 使用单颗 `UCC27624DGN` 的外部栅极驱动实现。方案 A 由 `CH32M030K8U7` 的 `LO0/LO1` 在 `PB8/PB10` 上输出两路分组栅极控制，每组驱动两只并联 MOSFET，不装配 `UCC27624DGN`，详见 [方案 A MCU 设计](mcu-a.md)。方案 B 的外部 comparator、故障锁存和过流 permit 位于用户交互板；方案 A 不装配这些器件，过流关断由 CH32M030 片上 `CMP2` 经内部通路触发 `TIM1` 刹车。

放电开关为 4 只 [HYG006N04LS1TA](../selection/mosfet.md) 并联、低边配置，源极接电容组负极（功率地）。MCU 不连接 MOSFET 栅极；`UCC27624DGN` 提供双通道低边输出，按 A/B 两组控制，每组驱动两只并联 MOSFET；用户交互板上的 `LM393DGKR`、`SN74LVC1G00DBVR` ×2 与 `SN74LVC1G11DCKR` 生成 `DRIVER_EN_SAFE`，经板对板连接器送到功率板 `UCC27624 ENA/ENB`。

## 1. 决定驱动需求的参数

| 参数 | 单只 | 4 只并联 |
| --- | --- | --- |
| $Q_g$ @10 V | 230 nC | **920 nC** |
| $Q_{gd}$ | 38 nC | 152 nC |
| $C_{iss}$ | 15.4 nF | 61.6 nF |
| $R_g$（内部） | 3.2 Ω | — |
| $V_{GS(th)}$ | 1.3–2.4 V | — |
| $V_{GS}$ 绝对最大 | ±20 V | — |

方案 B 的 `UCC27624` VDD 直接使用 `VBUS`（12 V 标称 / 5 V 兼容，工作上限 12 V）；12 V 输入时 `Qg` 略高于 @10 V 表值，按规格曲线或实测复核；5 V 输入时 `Qg` 更低，但 `Rds(on)` 上升，按 @4.5 V 规格核算。

每只 MOSFET 保留独立 2.2 Ω 栅极电阻、10 kΩ 栅源下拉和 18 V 栅极钳位。单颗 UCC27624 的 OUTA 和 OUTB 各驱动一组两只并联 MOSFET；两只 MOSFET 共用同一 driver 输出，但各自保留独立栅极电阻和下拉，不得把两只栅极直接短接。18 V 栅极钳位锁定为 **MM5Z18V**（SOD-523，18 V；每只 MOSFET 一颗，阴极接栅极、阳极接 Kelvin 源极）。该钳位仅适用于 `VBUS` 最高 12 V；`VBUS` 达到 20 V 时栅极驱动输出会持续高于稳压管击穿电压，稳压管和 2.2 Ω 栅极电阻均无法承受，不能把 20 V 作为工作条件。

## 2. 驱动架构

```text
用户交互板：
ESP32 GPIO39 WELD_PWM_A ───────────→ 板对板 → UCC27624 INA（A 组 Q1/Q2）
ESP32 GPIO15 WELD_PWM_B ───────────→ 板对板 → UCC27624 INB（B 组 Q3/Q4）
ESP32 GPIO40 DRIVER_EN_REQ ────────→ SN74LVC1G11DCKR
LM393DGKR OC_GOOD ──┬───────────────→ SN74LVC1G11DCKR
                    └───────────────→ SR latch
SN74LVC1G00DBVR ×2 OC_LATCH_OK ────→ SN74LVC1G11DCKR
SN74LVC1G11DCKR DRIVER_EN_SAFE ────→ 板对板 → 功率板 UCC27624 ENA/ENB
GPIO41 FAULT_CLEAR_N ──────────────→ SR latch reset
GPIO42 OC_FAULT_MON ───────────────→ MCPWM FAULT0

功率板：
UCC27624 OUTA ── R_G1/R_G2 ───────→ Q1_GATE / Q2_GATE
UCC27624 OUTB ── R_G3/R_G4 ───────→ Q3_GATE / Q4_GATE
```

`WELD_PWM_A` 驱动 UCC27624 OUTA（Q1/Q2），`WELD_PWM_B` 驱动 OUTB（Q3/Q4）；两组共用同一颗 UCC27624，支持 A/B 两组独立控制和四只 MOSFET 联动控制。联动模式由同一 MCPWM 时间基准配置相同动作，独立模式分别配置两路；不得通过普通 GPIO 写电平或任务延时产生焊接脉冲。当前驱动架构只有 A/B 两组输出，四只 MOSFET 逐只独立需要额外驱动器与安全 GPIO，不能使用 GPIO0/3/45/46 绑带脚。

`DRIVER_EN_SAFE` 只有在请求有效、comparator 正常且 fault latch 已清除时才为高，并在用户交互板生成后经板对板连接器送到功率板。UCC27624 的 ENA/ENB 内部约 200 kΩ 上拉，两个 EN 引脚各加 10 kΩ 外部下拉，避免用户交互板无电、未连接、复位、下载或高阻时默认导通。任何 MCU 未初始化状态都必须是关闭态。

## 3. UCC27624 选型与连接

| 项 | 值 |
| --- | --- |
| 器件 | `UCC27624DGN` |
| 封装 | VSSOP-8 PowerPAD |
| VDD | 直接使用 `VBUS`：12 V 标称，5 V 必须能工作；`Vgs = VBUS` |
| 输出 | 5 A typ source/sink peak，双通道输出（A/B 两组控制，每通道驱动两只并联 MOSFET） |
| 输入 | TTL-compatible，3.3 V GPIO 可驱动 |
| EN | 每路独立、active-high，内部约 200 kΩ 上拉 |
| UVLO | 低于 UVLO 时输出由内部下拉保持低 |
| 典型传播延迟 | 17 ns |

单颗 U1 的 OUTA 驱动 Q1/Q2（A 组），OUTB 驱动 Q3/Q4（B 组）；下表列出每个信号在 UCC27624 上的引脚。

| 信号 | UCC27624 引脚 | 说明 |
| --- | --- | --- |
| `VBUS` | pin 6 VDD | 方案 B 栅极驱动电源直接取 VBUS；12 V 标称 / 5 V 兼容，工作上限 12 V |
| `DRIVER_EN_SAFE` | pin 1 ENA、pin 8 ENB | 两个 EN 共用，active-high |
| `WELD_PWM_A` | pin 2 INA | ESP32 GPIO39，驱动 OUTA→Q1/Q2；UCC 输入内部 120 kΩ 下拉，无需外部下拉 |
| `WELD_PWM_B` | pin 4 INB | ESP32 GPIO15，驱动 OUTB→Q3/Q4；UCC 输入内部 120 kΩ 下拉，无需外部下拉 |
| `Qx_GATE` | pin 7 OUTA、pin 5 OUTB | OUTA 经 R_G1/R_G2 分别到 Q1/Q2；OUTB 经 R_G3/R_G4 分别到 Q3/Q4；每路独立 Rg 后到一只 HYG006 |
| GND | pin 3 | driver 功率地，Kelvin 回流 |
| PowerPAD | 底部 | 按 TI layout 连接大面积 GND |

UCC27624 的 VDD 就近放置 10 µF + 100 nF 去耦，PowerPAD 按 TI layout 连接大面积地；VBUS 入口按 5 V 栅极充电瞬态实测补充 bulk。`UCC27624 VDD` 不从 ESP32 3V3、GPIO 或焊接储能母排取电。

`WELD_PWM_A/B` 不要求外部下拉：UCC27624 的 INA/INB 内部已有 120 kΩ 下拉（数据手册 `RINx` 典型值），输入悬空或未偏置时输出保持低。ESP32-S3 的 GPIO15 复位为高阻；GPIO39/MTCK 复位默认带约 45 kΩ 弱上拉，与 UCC27624 120 kΩ 下拉分压约 2.4 V，可能高于 `VINx_H` 最大值 2.3 V。因此复位期间 PWM 输入不一定为低，栅极驱动是否关闭由 EN 的 10 kΩ 外部下拉保证；ENA/ENB 内部约 200 kΩ 上拉，悬空会默认使能。若应用要求 PWM 输入本身在复位期间明确为低，则 GPIO39 需要外部下拉。

## 4. 原理图连接拓扑

```text
电容组正极 / PACK_P ── 焊笔 1 ── 工件 ── 焊笔 2 ── WELD_DRAIN
                                                          │
                                      ┌───────────────────┼──────────────┐
                                      │                   │              │
                                  Q1 Tab/D          Q2 Tab/D        Q3/Q4 Tab/D
                                      │                   │              │
                                      └───────────────────┴──────────────┘
                                                          │
电容组负极 / PACK_N ── GND ── Q1..Q4 Pin 4–8（功率源极）

UCC27624 OUTA ──┬─ R_G1 2.2 Ω ── Q1_GATE ── Q1 Pin 1/G
                └─ R_G2 2.2 Ω ── Q2_GATE ── Q2 Pin 1/G
UCC27624 OUTB ──┬─ R_G3 2.2 Ω ── Q3_GATE ── Q3 Pin 1/G
                └─ R_G4 2.2 Ω ── Q4_GATE ── Q4 Pin 1/G

Qx_GATE ── R_GPDx 10 kΩ ── Qx_KS ── Qx Pin 2–3（Kelvin 源极）
Qx_GATE ── ZD_Gx 18 V ──── Qx_KS    （ZD_Gx 阴极接 Qx_GATE，阳极接 Qx_KS）
Q1_KS..Q4_KS ── GND（Kelvin 回流；布局上单独走线，单点汇入功率回流端）

WELD_DRAIN ── D_FW1..D_FW10 阳极；D_FW1..D_FW10 阴极 ── PACK_P

WELD_DRAIN Kelvin ── RDP 1.00 kΩ ──┬── INA240 IN+
                                    └── RDN 1.00 kΩ ── AGND
MOSFET source Kelvin ── RSP 1.00 kΩ ──┬── INA240 IN−
                                       └── RSN 1.00 kΩ ── AGND
INA240 OUT ── ISENSE_AMP → 板对板 → ESP32 GPIO1/ADC1_CH0
DRV5055A4 夹具 H1_OUT/H2_OUT → 用户交互板 1.00 kΩ/1.00 kΩ 平均 → HALL_ISENSE
HALL_ISENSE → 100 kΩ/100 kΩ → HALL_OC → LM393DGKR A −IN；HALL_ISENSE 经 0 Ω/DNI 作为 ADC 备选输入（在分压前）
3V3 ── 1.00 kΩ 上臂 / (392 Ω + RV_OC 100 Ω trim；标称 50 Ω → 442 Ω) → OC_REF → LM393DGKR A +IN；C_REF 100 nF 到 GND
3V3 ── 8.45 kΩ/1.50 kΩ → HALL_LOW_REF → LM393DGKR B −IN；HALL_OC → LM393DGKR B +IN
```

其中 `x` 取 1–4。Q1–Q4 均为 [HYG006N04LS1TA](../selection/mosfet.md)，每只的 Pin 1 是栅极，Pin 2–3 只承担 Kelvin 栅极回流，Pin 4–8 是大电流源极，Tab 是漏极；不能把 Pin 2–3 与 Pin 4–8 的走线在器件外任意合并。四只 MOSFET 的漏极 Tab 必须全部接 `WELD_DRAIN`，四只功率源极 Pin 4–8 必须全部接 `GND`。

功率板网表按实际原理图以 `GND` 为地网络；`AGND` 是 Layout 上的本地模拟回流分区，不作为必须的独立网表网络。`GND_KELVIN`、`GND_PWR`、`GND_STAR` 不是网络名。Q1–Q4 的 Pin 2–3 Kelvin 源极和 Pin 4–8 功率源极在网表里都属于 `GND`；布局上 Pin 2–3 只作栅极回流，单独走线并在电容组负极/功率回流端单点汇入 GND；源极电流采样 Kelvin 取 Pin 4–8。driver 去耦和栅极回路回流不沿大电流铜排回流。原理图不需要为它们拆出独立网络；若 PCB 工具需要约束单点，可在局部使用 net-tie，但网表仍是 `GND`。

续流二极管为 10 只 `D_FW1`–`D_FW10`（SB2060L，TO-277，背面焊片为阴极）：阳极全部接 `WELD_DRAIN`，阴极焊片全部接 `PACK_P`。MOSFET 关断瞬间，焊接回路电感电流经 `WELD_DRAIN → D_FWx → PACK_P → 焊笔/工件 → WELD_DRAIN` 续流，不经过电容组或已关断的 MOSFET；二极管极性不能反接。

触点检测分压网络不是 MOSFET 的功率采样电阻；对应方案的 `CH32_CONTACT_SENSE` 或 `ESP32_CONTACT_SENSE` 只做接触确认，完整拓扑、取值和布局见 [触发与联锁](trigger-and-interlock.md) §3.2。电流测量的 INA240 则单独以 `WELD_DRAIN` 与功率源极 Kelvin 点作差分输入，不能把接触检测电阻当作电流分流器。INA240 及其两路输入分压放在功率 PCB；`LM393DGKR`、`OC_REF`、`HALL_LOW_REF`、故障锁存、driver permit 和 `H1_OUT/H2_OUT` 接口放在用户交互板；`DRV5055A4` 夹具本身不在功率板。跨板网络以 [板对板连接器网络](board-to-board.md) 为准。

## 5. 栅极负载与驱动能力

4 只 MOSFET 的总栅极电荷约 $4×230\text{ nC}=920\text{ nC}$；单颗 UCC27624 的每个通道驱动两只并联 MOSFET，因此单通道负载约 $2×230\text{ nC}=460\text{ nC}$。理论平均栅极电流取决于重复率；峰值上升/下降时间由 `Qg`、driver 输出阻抗、2.2 Ω 外部电阻、内部 3.2 Ω 栅阻、走线电感和 Miller 平台共同决定。

$$\tau=(R_g+R_{ext})\cdot C_{iss}=(3.2+2.2)\ \Omega\times15.4\ \text{nF}=83\ \text{ns}$$

这个 RC 是单只栅极支路的数值；同一输出驱动两只时，driver 需同时给两只栅极充电，峰值电流和实际上升时间按 460 nC 与 driver 输出能力实测。实际栅极波形、Miller 平台和四管均流必须首板实测。5 A 峰值能力远高于每组两只 MOSFET 的短脉冲需求，但不能用典型传播延迟替代布局和尖峰验证。

## 6. 外部安全许可与主过流关断

`DRIVER_EN_SAFE` 由用户交互板上的独立过流保护链路产生，经板对板连接器接 UCC27624 的 `ENA/ENB`。完整拓扑、`OC_GOOD` / `OC_LATCH_OK` 定义、锁存真值表、清除条件和许可逻辑见 [过流保护设计](overcurrent-protection.md)；本节不再重复。

UCC27624 的 `ENA/ENB` 各放置 10 kΩ 外部下拉，保证用户交互板无电、未连接或高阻时关闭。保护链路位于用户交互板，主关断经过板对板连接器，但不经过 ADC、I²C、CPU 或 FreeRTOS；功率板不再放置 comparator、fault latch 或 permit。器件选型依据见 [过流比较器与故障锁存选型](../selection/overcurrent.md)；PCB 放置见 [PCB 布局](pcb-layout.md)。

## 7. 关断瞬态与续流

驱动器更快的关断会增加 $L\cdot di/dt$ 和 VDS 尖峰风险。焊接回路电感按 **1 µH** 设计（两根 60 cm 线间距约 30 mm；并拢可降到约 0.5 µH），关断 1200 A 时：

$$V_{kick}=L\cdot\frac{di}{dt}$$

| 关断时间 | di/dt | $L\cdot di/dt$ |
| --- | --- | --- |
| 0.2 µs | 6000 A/µs | **6000 V** |
| 1 µs | 1200 A/µs | 1200 V |
| 5 µs | 240 A/µs | 240 V |
| 20 µs | 60 A/µs | 60 V |

不能靠 MOSFET 雪崩吸收。能量为：

$$E=\tfrac12LI^2=\tfrac12\times1\ \mu\text{H}\times1200^2=0.72\ \text{J}$$

虽然小于器件标称 EAS 2300 mJ，但 EAS 测试条件是 $L=1\text{ mH}$：

$$I_{test}=\sqrt{\frac{2E_{AS}}{L}}=\sqrt{\frac{2\times2.3}{1\ \text{mH}}}=68\ \text{A}$$

我们需要在 1200 A 下雪崩，远高于测试电流；高电流密度下可能发生丝化，不能把 SOA 外的雪崩当作保护方案。必须使用外部续流二极管。

在开关管两端并联续流二极管（阳极接漏极，阴极接电容组正极）后，关断电流路径被钳位：

| 状态 | 二极管 | 开关管承受电压 |
| --- | --- | --- |
| 正常导通 | 反偏（漏极约 0.1 V，正极约 5.9 V） | 约 0.1 V |
| 关断瞬间 | 正偏导通 | **约 7.5 V**，随二极管和母排变化 |

### 7.1 续流二极管参数

| 项 | 值 | 依据 |
| --- | --- | --- |
| 峰值电流 | **2210 A** | 短路校准工况 |
| 衰减时间常数 | 约 556 µs | $L/(R_w+R_d)$ |
| $I^2t$ | **约 1358 A²s** | $I_0^2\tau/2$ |
| 反向耐压 | ≥40 V | 正常工作反偏 5.9 V |
| 正向压降 | 越低越好 | 决定钳位电压 |

选型为 **10 × SB2060L**（TO-277，60 V / 20 A，$I^2t=259.4\ \text{A}^2\text{s}$/只）。

| 校验 | 值 | 余量 |
| --- | --- | --- |
| 总 $I^2t$ | 2594 A²s | 1.91× |
| 单只峰值 | 221 A | — |
| 单只 500 µs 允许 | 720 A | 3.3× |

二极管自身功耗约 0.9 J/次，每秒焊一次时平均约 0.09 W/只，不需要额外散热器；完整对比见 [freewheel-diode.md](../selection/freewheel-diode.md)。

续流期间电流经二极管在回路内续流，工件电流以约 333 µs 时间常数衰减，额外向焊点注入约 0.72 J（占 10–17 J 的 4–7%），发生在脉冲尾部。把两根焊笔线并拢能把电感降到 0.5 µH，这部分额外能量也约减半。

## 8. 卡死脉冲与默认安全态

正常焊接只能由 GPIO39/GPIO15 的 MCPWM 硬件 timer/operator/event 产生 `WELD_PWM_A/B`，禁止直接写 GPIO 拉高形成焊接脉冲。联动模式两路使用同一 MCPWM 时间基准并配置相同动作，独立模式可分别配置；MCPWM one-shot/事件结束负责正常脉宽，外部 `DRIVER_EN_SAFE`、UCC27624 UVLO、ENA/ENB 下拉和 fault latch 负责硬件许可。

覆盖的故障状态包括：

1. ESP32 上电、boot strap 采样和 GPIO 尚未初始化；
2. brownout、硬件 reset、看门狗 reset；
3. USB Serial/JTAG 下载器接管 GPIO；
4. 3V3 控制轨掉电；
5. UCC27624 VDD/VBUS 低于 UVLO；
6. comparator 触发和 latch 锁存；
7. MCPWM 任务或普通 RTOS 任务卡死。

ESP32 看门狗只作为监督和恢复机制，不能代替 MCPWM one-shot 或外部 permit。若软件失去控制，GPIO40 的外部下拉和 UCC27624 EN 下拉必须先关闭 driver；GPIO42 的锁存故障保持到人工确认清除。

## 9. 布局要求

| 要求 | 原因 |
| --- | --- |
| driver 距对应 MOSFET 栅极尽量短，A/B 两组回路对称，组内两只栅极支路对称 | 降低栅极环路电感并改善均流 |
| 每只 MOSFET 独立 2.2 Ω、10 kΩ 和 18 V 钳位 | 抑制并联管间高频振荡并保护 VGS |
| Kelvin 源极 | 栅极回流与功率回路分离，避免大电流压差叠加 |
| driver VDD 去耦紧贴引脚，PowerPAD 接大面积 GND | 降低峰值供电阻抗 |
| comparator 输入和 fault 线远离栅极、续流和大电流母排 | 减少误触发和共阻抗耦合 |
| `DRIVER_EN_SAFE` 短、直接、可测 | 保证主关断路径可核验 |
| 续流二极管紧靠开关管 | 缩短钳位回路并降低尖峰 |
| 示波器测量 comparator、OC_LATCH_OK、EN、各栅极和 VDS | 测量最坏关断延迟和波形 |

## 10. 验证

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 逻辑门限 | 3.3 V/温度范围测试 | IN/EN 满足 UCC27624 VIH/VIL |
| 默认关闭 | 用户交互板无电/未连接、ESP32 复位/下载/brownout | 四只 MOSFET 栅极低，`DRIVER_EN_SAFE=0` |
| 栅极波形 | 差分探头测 Q1–Q4 VGS | 无超过 ±20 V 振铃，四只 MOSFET 栅极一致 |
| 关断电压尖峰 | 示波器测 VDS | 峰值 <15 V，有续流管时目标约 7.5 V |
| 过流关断 | 注入 comparator 阶跃 | ENA/ENB 低，gate 关闭，不依赖 CPU |
| 总关断时间 | 同屏测 comparator、OC_LATCH、EN、gate、VDS | 得到最坏时间并满足 MOSFET SOA |
| 四管均流 | 每只 Kelvin 测量 | 最大/最小电流比 <1.5 |
| 栅极驱动电源 | 12 V 和 5 V 输入下单发与连续 50 发测 UCC27624 VDD、Vgs 和 UVLO | 12 V 时 Vgs 不超过 ±20 V/18 V 钳位；5 V 时 VDD ≥4.5 V；输出无危险过冲 |
| 续流网络 | 单发测二极管电流与 VDS | 钳位符合预算，器件不超温 |

## 11. 依据

- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [ESP32-S3FH4R2 引脚分配](mcu-b.md)
- [栅极驱动电源选型](../selection/gate-supply.md)
- [MOSFET 选型](../selection/mosfet.md)
- [续流二极管选型](../selection/freewheel-diode.md)
