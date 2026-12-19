# 栅极驱动

本文描述方案 B 使用 `UCC27624DGN` ×2 的外部栅极驱动实现。方案 A 由 `CH32M030K8U7` 的 `LO0/LO1` 在 `PB8/PB10` 上输出两路分组栅极控制，每组驱动两只并联 MOSFET，不装配 `UCC27624DGN`，详见 [方案 A MCU 设计](mcu-a.md)。外部 comparator、故障锁存和过流 permit 只用于方案 B；方案 A 不装配这些器件，过流关断由 CH32M030 片上 `CMP2` 经内部通路触发 `TIM1` 刹车。

放电开关为 4 只 [HYG006N04LS1TA](../selection/mosfet.md) 并联、低边配置，源极接电容组负极（功率地）。MCU 不连接 MOSFET 栅极；`UCC27624DGN` ×2 提供四路独立低边驱动，`LM393DGKR`、`SN74LVC1G00DBVR` ×2 与 `SN74LVC1G11DCKR` 提供不依赖 CPU 的主关断许可。

## 1. 决定驱动需求的参数

| 参数 | 单只 | 4 只并联 |
| --- | --- | --- |
| $Q_g$ @10 V | 230 nC | **920 nC** |
| $Q_{gd}$ | 38 nC | 152 nC |
| $C_{iss}$ | 15.4 nF | 61.6 nF |
| $R_g$（内部） | 3.2 Ω | — |
| $V_{GS(th)}$ | 1.3–2.4 V | — |
| $V_{GS}$ 绝对最大 | ±20 V | — |

每只 MOSFET 保留独立 2.2 Ω 栅极电阻、10 kΩ 栅源下拉和 18 V 栅极钳位。四只 MOSFET 不得并接到同一 driver 通道；每个 UCC27624 通道只驱动一只 MOSFET。

## 2. 驱动架构

```text
ESP32 GPIO39 WELD_PWM_A ───────────→ UCC27624 U1 INA/INB（Q1/Q2）
ESP32 GPIO15 WELD_PWM_B ───────────→ UCC27624 U2 INA/INB（Q3/Q4）
ESP32 GPIO40 DRIVER_EN_REQ ────────→ SN74LVC1G11DCKR
LM393DGKR OC_GOOD ──────────────────→ SN74LVC1G11DCKR + SR latch
SN74LVC1G00DBVR ×2 OC_LATCH_OK ────→ SN74LVC1G11DCKR
SN74LVC1G11DCKR DRIVER_EN_SAFE ────→ UCC27624 ENA/ENB
UCC27624 OUTA/OUTB ── R_G1..R_G4 ─→ Q1..Q4_GATE
GPIO41 FAULT_CLEAR_N ──────────────→ SR latch reset
GPIO42 OC_FAULT_MON ───────────────→ MCPWM FAULT0
```

`WELD_PWM_A` 驱动 U1（Q1/Q2），`WELD_PWM_B` 驱动 U2（Q3/Q4）；每组内 UCC27624 的 INA/INB 并联，因此支持 A/B 两组独立控制和四路联动控制。联动模式由同一 MCPWM 时间基准配置相同动作，独立模式分别配置两路；不得通过普通 GPIO 写电平或任务延时产生焊接脉冲。当前引脚预算仅支持 A/B 分组，四只 MOSFET 逐只独立需要再释放两个安全 GPIO，不能使用 GPIO0/3/45/46 绑带脚。

`DRIVER_EN_SAFE` 只有在请求有效、comparator 正常且 fault latch 已清除时才为高。UCC27624 的 ENA/ENB 内部约 200 kΩ 上拉，四路各加 10 kΩ 外部下拉，避免无电、复位、下载或 latch 高阻时默认导通。`DRIVER_EN_SAFE` 另加外部下拉；任何 MCU 未初始化状态都必须是关闭态。

## 3. UCC27624 选型与连接

| 项 | 值 |
| --- | --- |
| 器件 | `UCC27624DGN` ×2 |
| 封装 | VSSOP-8 PowerPAD |
| VDD | 独立 `GATE_VCC = 10 V` |
| 输出 | 5 A typ source/sink peak，四路独立 |
| 输入 | TTL-compatible，3.3 V GPIO 可驱动 |
| EN | 每路独立、active-high，内部约 200 kΩ 上拉 |
| UVLO | 低于 UVLO 时输出由内部下拉保持低 |
| 典型传播延迟 | 17 ns |

| 信号 | U1/U2 引脚 | 说明 |
| --- | --- | --- |
| `GATE_VCC` | pin 6 VDD | 10 V 独立 driver supply |
| `DRIVER_EN_SAFE` | pin 1 ENA、pin 8 ENB | 两颗四路共用，active-high |
| `WELD_PWM_A` | U1 pin 2 INA、pin 4 INB | ESP32 GPIO39，驱动 Q1/Q2；UCC 输入外接 10 kΩ 下拉 |
| `WELD_PWM_B` | U2 pin 2 INA、pin 4 INB | ESP32 GPIO15，驱动 Q3/Q4；UCC 输入外接 10 kΩ 下拉 |
| `Qx_GATE` | pin 7 OUTA、pin 5 OUTB | 每路独立 Rg 后到一只 HYG006 |
| GND | pin 3 | driver 功率地，Kelvin 回流 |
| PowerPAD | 底部 | 按 TI layout 连接大面积 GND |

每颗 UCC27624 的 VDD 放置至少 1 µF + 100 nF 去耦，PowerPAD 按 TI layout 连接大面积地。`GATE_VCC` 不从 ESP32 3V3、GPIO 或焊接储能母排取电。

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
电容组负极 / PACK_N ── GND_PWR ── Q1..Q4 Pin 4–8（功率源极）

UCC27624 U1/U2 OUTA/OUTB ──┬─ R_G1 2.2 Ω ── Q1_GATE ── Q1 Pin 1/G
                             ├─ R_G2 2.2 Ω ── Q2_GATE ── Q2 Pin 1/G
                             ├─ R_G3 2.2 Ω ── Q3_GATE ── Q3 Pin 1/G
                             └─ R_G4 2.2 Ω ── Q4_GATE ── Q4 Pin 1/G

Qx_GATE ── R_GPDx 10 kΩ ── Qx_KS ── Qx Pin 2–3（Kelvin 源极）
Qx_GATE ── ZD_Gx 18 V ──── Qx_KS    （ZD_Gx 阴极接 Qx_GATE，阳极接 Qx_KS）
Q1_KS..Q4_KS ── GND_KELVIN ── GND_STAR ── GND_PWR/PACK_N

WELD_DRAIN ── D_FW1..D_FW10 阳极；D_FW1..D_FW10 阴极 ── PACK_P

WELD_DRAIN ── 200 kΩ ──┬── 100 kΩ ── AGND
                       └── CONTACT_SENSE → ESP32 GPIO5/ADC1_CH4

WELD_DRAIN Kelvin ── RDP 1.00 kΩ ──┬── INA240 IN+
                                    └── RDN 1.00 kΩ ── GND_PWR_SENSE_REF
MOSFET source Kelvin ── RSP 1.00 kΩ ──┬── INA240 IN−
                                       └── RSN 1.00 kΩ ── GND_PWR_SENSE_REF
INA240 OUT ── OC_SENSE → 1/2 分压 → LM393DGKR +IN（功率 PCB 本地）；同一节点另出 `ISENSE_AMP` 到 ESP32 GPIO1/ADC1_CH0
```

其中 `x` 取 1–4。Q1–Q4 均为 [HYG006N04LS1TA](../selection/mosfet.md)，每只的 Pin 1 是栅极，Pin 2–3 只承担 Kelvin 栅极回流，Pin 4–8 是大电流源极，Tab 是漏极；不能把 Pin 2–3 与 Pin 4–8 的走线在器件外任意合并。四只 MOSFET 的漏极 Tab 必须全部接 `WELD_DRAIN`，四只功率源极 Pin 4–8 必须全部接 `GND_PWR`。

`GND_KELVIN` 与 `GND_PWR` 在 `GND_STAR` 处单点连接，`GND_STAR` 放在电容组负极/功率回路回流端；driver 去耦和栅极回路回流走 `GND_KELVIN`，不沿 `GND_PWR` 的大电流铜排回流。若原理图工具要求分离两条地网，使用一个明确的 `GND_STAR` net-tie，不要在其他位置放置第二个连接点。

续流二极管为 10 只 `D_FW1`–`D_FW10`（SB2060L，TO-277，背面焊片为阴极）：阳极全部接 `WELD_DRAIN`，阴极焊片全部接 `PACK_P`。MOSFET 关断瞬间，焊接回路电感电流经 `WELD_DRAIN → D_FWx → PACK_P → 焊笔/工件 → WELD_DRAIN` 续流，不经过电容组或已关断的 MOSFET；二极管极性不能反接。

触点检测分压网络不是 MOSFET 的功率采样电阻；`CONTACT_SENSE` 只做接触确认，详细取值和布局见 [current-sense.md](current-sense.md)。电流测量的 INA240 则单独以 `WELD_DRAIN` 与功率源极 Kelvin 点作差分输入，不能把接触检测电阻当作电流分流器。INA240 及其两路输入分压、LM393DGKR、OC_REF、故障锁存和 driver permit 均放在功率 PCB；跨板网络以 [板对板连接器网络](board-to-board.md) 为准，只有已放大/已分压的采样信号、状态和控制/电源网络通过板对板连接器到 ESP32 控制 PCB。

## 5. 栅极负载与驱动能力

4 只 MOSFET 的总栅极电荷约 $4×230\text{ nC}=920\text{ nC}$，但每颗 UCC27624 通道只驱动一只 MOSFET，因此单通道负载约 230 nC。理论平均栅极电流取决于重复率；峰值上升/下降时间由 `Qg`、driver 输出阻抗、2.2 Ω 外部电阻、内部 3.2 Ω 栅阻、走线电感和 Miller 平台共同决定。

$$\tau=(R_g+R_{ext})\cdot C_{iss}=(3.2+2.2)\ \Omega\times15.4\ \text{nF}=83\ \text{ns}$$

这个 RC 数值只说明 MOSFET 输入电容不会成为主要瓶颈；实际栅极波形、Miller 平台和四管均流必须首板实测。5 A 峰值能力远高于单只 MOSFET 的短脉冲需求，但不能用典型传播延迟替代布局和尖峰验证。

## 6. 外部安全许可与主过流关断

主过流保护由功率板上的 UOC1 `LM393DGKR`、UOC2A/UOC2B `UMW SN74LVC1G00DBVR` ×2、UOC3 `SN74LVC1G11DCKR` 和 UCC27624 构成。

```text
INA240 OUT / OC_SENSE ── 1/2 分压 ──→ UOC1 +IN
OC_REF ───────────────── 1/2 分压 ──→ UOC1 −IN
UOC1 OUT ── 10 kΩ 上拉到 3V3 ──→ OC_GOOD
OC_GOOD ──→ UOC2A/UOC2B 交叉 NAND latch ──→ OC_LATCH_OK
OC_GOOD ───────────────────────────────────┐
OC_LATCH_OK ───────────────────────────────┼─→ UOC3 3 输入 AND ──→ DRIVER_EN_SAFE ──→ UCC27624 ENA/ENB
DRIVER_EN_REQ ─────────────────────────────┘

GPIO41 FAULT_CLEAR_N ──→ UOC2B latch reset
OC_LATCH_OK ──→ GPIO42 / MCPWM FAULT0
```

UOC2A/UOC2B 的两只单路 NAND 交叉耦合，网络定义为：

```text
UOC2A: FAULT_Q   = NAND(OC_GOOD, FAULT_Q_N)
UOC2B: FAULT_Q_N = NAND(FAULT_CLEAR_N, FAULT_Q)
OC_LATCH_OK = FAULT_Q_N = NOT(FAULT_Q)
```

正常时 `OC_SENSE < OC_REF`，`OC_GOOD=1`；过流时 `OC_GOOD=0`，UOC3 立即撤销 `DRIVER_EN_SAFE`，UOC2A/UOC2B 同时锁存故障。

| 条件 | `FAULT_Q` | `OC_LATCH_OK` | driver |
| --- | ---: | ---: | --- |
| 正常、已清除：`OC_GOOD=1`、`FAULT_CLEAR_N=1` | 0 | 1 | 允许请求控制 |
| 过流：`OC_GOOD=0` | 1 | 0 | 关闭并锁存 |
| 清除：`FAULT_CLEAR_N=0` 且 `OC_GOOD=1` | 0 | 1 | 恢复允许请求控制 |
| 过流持续时清除 | 1 | 0 | 仍然关闭 |

UOC3 的连接为：

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求，并与 `OC_GOOD`、`OC_LATCH_OK` 一起经 UOC3 生成 `DRIVER_EN_SAFE`。

`DRIVER_EN_SAFE` 同时连接 UCC27624 U1/U2 的 `ENA/ENB`；四个 EN 引脚各放置 10 kΩ 外部下拉，保证 latch/MCU 无电时关闭。GPIO40 只是请求；GPIO41 只有在 MCPWM 已停止、GPIO40 已撤销、状态机确认安全且 `OC_GOOD=1` 后，才输出低脉冲清除锁存；`OC_GOOD=0` 时不得发清除脉冲，否则交叉 NAND 在脉冲期间拉高 `FAULT_Q_N`，造成故障监视瞬态误释放。脉冲后由 GPIO42 确认锁存已释放；GPIO42 只观察锁存后的持续低有效故障，不接 comparator 的窄原始脉冲。

比较器输入、锁存器、许可门和 UCC27624 均放在功率板本地，短走线闭环，不经过板对板连接器、ADC、I²C、CPU 或 FreeRTOS。器件选型依据见 [过流比较器与故障锁存选型](../selection/overcurrent.md)；PCB 放置见 [PCB 布局](pcb-layout.md)；跨板网络见 [板对板连接器网络](board-to-board.md)。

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

正常焊接只能由 GPIO39/GPIO15 的 MCPWM 硬件 timer/operator/event 产生 `WELD_PWM_A/B`，禁止直接写 GPIO 拉高形成焊接脉冲。联动模式两路使用同一 MCPWM 时间基准并配置相同动作，独立模式可分别配置；MCPWM one-shot/事件结束负责正常脉宽，外部 `DRIVER_EN_SAFE`、UCC27624 UVLO、四路 EN 下拉和 fault latch 负责硬件许可。

覆盖的故障状态包括：

1. ESP32 上电、boot strap 采样和 GPIO 尚未初始化；
2. brownout、硬件 reset、看门狗 reset；
3. USB Serial/JTAG 下载器接管 GPIO；
4. 3V3 控制轨掉电；
5. TPS61089 或 UCC27624 VDD 低于 UVLO；
6. comparator 触发和 latch 锁存；
7. MCPWM 任务或普通 RTOS 任务卡死。

ESP32 看门狗只作为监督和恢复机制，不能代替 MCPWM one-shot 或外部 permit。若软件失去控制，GPIO40 的外部下拉和 UCC27624 EN 下拉必须先关闭 driver；GPIO42 的锁存故障保持到人工确认清除。

## 9. 布局要求

| 要求 | 原因 |
| --- | --- |
| driver 距对应 MOSFET 栅极尽量短，四路回路对称 | 降低栅极环路电感并改善均流 |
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
| 默认关闭 | ESP32 无电、复位、下载、brownout | 四路 gate 低，`DRIVER_EN_SAFE=0` |
| 栅极波形 | 差分探头测 Q1–Q4 VGS | 无超过 ±20 V 振铃，四路一致 |
| 关断电压尖峰 | 示波器测 VDS | 峰值 <15 V，有续流管时目标约 7.5 V |
| 过流关断 | 注入 comparator 阶跃 | ENA/ENB 低，gate 关闭，不依赖 CPU |
| 总关断时间 | 同屏测 comparator、OC_LATCH、EN、gate、VDS | 得到最坏时间并满足 MOSFET SOA |
| 四管均流 | 每只 Kelvin 测量 | 最大/最小电流比 <1.5 |
| GATE_VCC | 单发与连续 50 发测 10 V 轨 | 不触发 UVLO，输出无危险过冲 |
| 续流网络 | 单发测二极管电流与 VDS | 钳位符合预算，器件不超温 |

## 11. 依据

- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [ESP32-S3FH4R2 引脚分配](mcu-b.md)
- [栅极驱动电源选型](../selection/gate-supply.md)
- [MOSFET 选型](../selection/mosfet.md)
- [续流二极管选型](../selection/freewheel-diode.md)
