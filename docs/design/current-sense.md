# 电流采样与自校准

本文的 INA240 功率侧采样为共用设计基线；方案 B 另外使用位于焊笔线上的 `DRV5055A4` 线性霍尔夹具作为备选电流采样和过流保护输入，保护电路位于 ESP32-S3 所在的用户交互板。方案 A/C 的采样控制器与片上 `CMP2 → TIM1` 过流刹车见本文 §2.1 和 [mcu-a.md](mcu-a.md)。

## 1. 为什么需要

当前设计是开环：固定脉宽，不测电流。由此产生三个问题。

| 问题 | 后果 |
| --- | --- |
| 电容从 5.9 V 放到 2.5 V（VSYSMIN），电流掉 58% | 固定脉宽下焊点能量掉 82% |
| 接触电阻在 1–4 mΩ 间变化 | 能量随接触状态波动 2 倍 |
| 无过流检测 | 短路时无保护 |

目标是 Joule 计量：积分 $V×I$ 到目标能量就关断，与电容电压、接触电阻无关。参考 [open-source-research.md](../notes/open-source-research.md)：kWeld 也采用 switch-current 估计，但其绝对精度仍需实测。

完整测流与保护链路：

```text
功率 PCB：
WELD_DRAIN ── Kelvin ── 对称输入分压 ── INA240A1 ── ISENSE_AMP ── 板对板 ── 用户交互板 ESP32 GPIO1/ADC1_CH0

焊笔线夹具（不在功率板）：
DRV5055A4 ×2 ── H1_OUT/H2_OUT ── 用户交互板 1.00 kΩ/1.00 kΩ 平均 ── HALL_ISENSE
                                                        ├── 0 Ω/DNI → ESP32 GPIO1/ADC1_CH0（备选测量）
                                                        └── 100 kΩ/100 kΩ → HALL_OC → LM393DGKR A −IN
用户交互板本地保护：
3V3 ── 1.00 kΩ/(392 Ω + RV_OC 100 Ω) → OC_REF → LM393DGKR A +IN
3V3 ── 10.0 kΩ/1.37 kΩ → HALL_LOW_REF → LM393DGKR B −IN；HALL_OC → LM393DGKR B +IN
LM393DGKR A/B 输出并接 + 10 kΩ 上拉 → OC_GOOD ──┬── SN74LVC1G11DCKR ── DRIVER_EN_SAFE ── 板对板 ── 功率板 UCC27624 EN
                                   └── SN74LVC1G00DBVR ×2 SR latch ── OC_FAULT_MON ── ESP32 GPIO42/MCPWM FAULT0
```

INA240 属于功率板主测量链；DRV5055A4 夹具不在功率板，其 `H1_OUT/H2_OUT` 接用户交互板并在本地平均为 `HALL_ISENSE`，作为备选测量和过流保护输入。`LM393DGKR`、`SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR` 位于用户交互板；功率板只保留 `UCC27624` 及其 EN 下拉。`DRIVER_EN_SAFE` 是唯一跨板的保护许可；`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON` 均在用户交互板本地。ESP32 通过 `ISENSE_AMP`（或切换后的 `HALL_ISENSE`）测量，并通过 `OC_FAULT_MON` 读取锁存故障。

## 2. 完整电气与双板拓扑

主功率路径和电流采样路径：

```text
电容 PACK_P ── 焊笔1 ── 工件 ── 焊笔2 ── WELD_DRAIN ── Q1..Q4 ── GND_PWR / PACK_N
                                              │                   │
                                              │ Kelvin IN+        │ Kelvin IN−
                                              └──────┬────────────┘
                                                     ↓
功率 PCB：                                  输入分压 → INA240A1
                                                     │
                                              ISENSE_AMP → 板对板 → 用户交互板 ESP32 GPIO1/ADC1_CH0

焊笔线夹具（不在功率板）：
DRV5055A4 H1/H2 → H1_OUT/H2_OUT → 用户交互板 1.00 kΩ/1.00 kΩ 平均 → HALL_ISENSE
       ├── 0 Ω/DNI → 用户交互板 ESP32 GPIO1/ADC1_CH0（备选测量，默认不装配）
       └── 100 kΩ/100 kΩ → HALL_OC → LM393DGKR A −IN（用户交互板）
3V3 ── 1.00 kΩ/(392 Ω + RV_OC 100 Ω) → OC_REF → LM393DGKR A +IN
3V3 ── 10.0 kΩ/1.37 kΩ → HALL_LOW_REF → LM393DGKR B −IN；HALL_OC → LM393DGKR B +IN
LM393DGKR A/B 输出并接 + 10 kΩ 上拉 → OC_GOOD ──┬── SN74LVC1G11DCKR ── DRIVER_EN_SAFE ── 板对板 ── 功率板 UCC27624 EN
                                   └── SN74LVC1G00DBVR ×2 SR latch ── OC_FAULT_MON → ESP32 GPIO42/MCPWM FAULT0
```

功率板放置 `INA240A1`、输入分压/滤波和 `UCC27624`；功率板不再放置 `LM393DGKR`、SR latch 或 permit 逻辑。用户交互板放置 `H1_OUT/H2_OUT` 接口、`HALL_ISENSE` 平均/分压、`OC_REF`、`HALL_LOW_REF`、`LM393DGKR`、SR latch 和 permit 逻辑，并向功率板输出 `DRIVER_EN_SAFE`。板对板连接器传输的网络以 [板对板连接器网络](board-to-board.md) 为准；`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON` 不再跨板。

固定 MCU 信号映射以 [mcu-b.md](mcu-b.md) 为准：`ISENSE_AMP` → ESP32 GPIO1/ADC1_CH0（100 kSPS DMA），`HALL_ISENSE` 经 0 Ω/DNI 作为 GPIO1 的备选输入，`OC_FAULT_MON` → GPIO42/MCPWM FAULT0，`ESP32_CONTACT_SENSE` → GPIO5/ADC1_CH4，`WELD_PWM_A` → GPIO39，`WELD_PWM_B` → GPIO15，`DRIVER_EN_REQ` → GPIO40，`FAULT_CLEAR_N` → GPIO41。`DRIVER_EN_SAFE` 从用户交互板跨板到功率板 UCC27624 EN。

### 2.1 方案 A/C 的采样与比较分支

方案 A/C 的 INA240 与 CH32 同处功率/控制板，`ISENSE_AMP` 和 `ISENSE_CMP` 都留在本板，不经过板对板连接器：

```text
INA240A1 OUT ──┬── 100 Ω ──┬──► CH32 PA8 / ADC_IN7（ISENSE_AMP）
               │           └── 1 nF ── AGND
               │
               └── 47 kΩ ──┬── 10 kΩ ── AGND
                            ├── 100 pF ── AGND
                            └──► CH32 ISP1 pin 32（ISENSE_CMP）
                                      │
                                      ▼
                         OPA3（×4，VF=0.55 V）──► CMP2_P ─┐
                         内部 4-bit DAC ────────► CMP2_N ─┴─► CMP2 比较器
                                                                  │
                                                           CMP2_BK_EN=1（片内）
                                                                  │
                                                                  ▼
                                                     TIM1 刹车输入（内部 TIM1_BKIN）
                                                                  │
                                                                  ▼
                                          TIM1_CH1N / TIM1_CH2N（PB8 / PB10）
                                                                  │
                                                                  ▼
                                          GATE_A / GATE_B 强制为低，MOE=0
```

`ISENSE_CMP` 是 `47 kΩ` 串联电阻与 `10 kΩ` 下臂、`100 pF` 滤波电容分压后的节点，进入 `ISP1 pin 32`；它不进入 ADC。`ISP1` 内部经 `OPA3`（`NSEL=VSS`、×4、`VF=0.55 V`）送到 `CMP2_P`，`CMP2_N` 接内部 4-bit DAC。`CMP2` 输出通过 `CMP2_BK_EN=1` 接到 `TIM1` 的片内刹车输入，`TIM1` 的 `CH1N/CH2N` 在 `PB8/PB10` 输出 `GATE_A/GATE_B`；刹车时 `MOE` 异步清零，两路输出强制为低，`AOE=0` 不自动重开。

方案 B 没有 `ISENSE_CMP`；方案 B 主测量使用 `INA240A1` 的 `ISENSE_AMP`，过流保护使用用户交互板上的 `HALL_ISENSE → 100 kΩ/100 kΩ → HALL_OC → LM393DGKR A`，B 通道用 `HALL_LOW_REF` 检测夹具失效，见 [过流保护设计](overcurrent-protection.md)。方案 A/C 的寄存器与阈值见 [mcu-a.md](mcu-a.md) 3.5、3.8。

### 2.2 模拟参考地的单点连接

采样链涉及三个地/参考名，必须按下面的关系收敛到一点，否则电流采样增益和过流阈值都会随回流偏移：

| 名称 | 范围 | 连接 |
| --- | --- | --- |
| `AGND` | 功率板本地模拟参考；方案 B 经板对板延伸到用户交互板 | 功率板连接 RDN/RSN 分压下臂、INA240 `GND/REF1/REF2/NC`、`VS` 去耦回流、触点检测分压器下臂和 `R_DRAIN_DET`；用户交互板连接 LM393/Hall 分压与平均网络、`OC_REF`/`HALL_LOW_REF` 去耦、UOC2/UOC3 的 GND 和 `ISENSE_AMP`/`HALL_ISENSE` ADC 滤波回流；方案 A/C 的 `ISENSE_AMP`/`ISENSE_CMP` 滤波电容在本板 |
| `GND_KELVIN` | 功率板 Kelvin 源极回流 | 连接 Q1–Q4 的 Pin 2–3、栅极下拉和 18 V 稳压管回流 |
| `GND_PWR` | 功率大电流回流 | 连接 PACK_N 与 Q1–Q4 功率源极 Pin 4–8 |

单点规则：

```text
GND_KELVIN ──┐
GND_PWR ─────┼── GND_STAR（唯一汇接点，位于电容组负极/功率回流端）
AGND ────────┘

方案 B：AGND ── 板对板连接器 ── 用户交互板模拟地
```

- `GND_STAR` 是唯一汇接点，`GND_KELVIN`、`GND_PWR`、`AGND` 只在此处相连；原理图用明确的 net-tie 表达，不放置第二个连接点。
- `AGND` 是功率板模拟参考网；方案 B 从 `GND_STAR` 处经板对板连接器延伸到用户交互板，作为 ESP32 ADC、LM393 和过流保护逻辑的模拟/本地参考地；方案 A/C 不需要跨板，`ISENSE_AMP`/`ISENSE_CMP` 直接以本板 `AGND` 为参考。
- 用户交互板不把 `AGND` 与控制地 `GND` 再次相连；`AGND` 与 `GND` 分别经板对板连接器回到功率板，在 `GND_STAR` 单点汇接。用户交互板上的 ADC 输入滤波、Hall 平均/分压网络、LM393 去耦回流以及 UOC2/UOC3 的 GND 接 `AGND`；数字、显示和射频回流接 `GND`。ESP32 与保护逻辑之间的 GPIO 入口各串 100 Ω，AGND 与 GND 只在功率板 `GND_STAR` 单点汇接。
- `AGND` 不是独立浮地网络，也不是临时网络；它必须经 `GND_STAR` 回到功率地。

测量对象是 **4 只 MOSFET 并联后的 $V_{DS}$**，用已知的 $R_{DS(on)}$ 反推电流：

$I=\frac{V_{DS}}{R_{DS(on)}}$

### 为什么不用专用分流器

| 方案 | 插入损耗 | 对 2.67 mΩ 回路的影响 |
| --- | ---: | --- |
| **MOSFET $R_{DS(on)}$** | **0** | **无** |
| 分流器 0.1 mΩ | +0.1 mΩ | +3.7% |

回路预算已经很紧，任何插入电阻都是净损失；$R_{DS(on)}$ 本来就在回路里。

## 3. 硬件

### 3.1 放大器

| 项 | 选型 |
| --- | --- |
| 芯片 | **INA240A1**（增益 20，带宽 400 kHz） |
| 失调 | ±25 µV max |
| 共模范围 | −4 V 至 80 V |
| CMRR | 132 dB |

### 3.1.1 INA240A1PWR 引脚连接

按 `INA240A1PWR`（PW/TSSOP-8）锁定封装和引脚：

| 引脚 | 名称 | 连接 |
| ---: | --- | --- |
| 1 | NC | 可接 `AGND` 或悬空（本设计接 `AGND`） |
| 2 | IN+ | 接 `RDP/RDN` 分压中点，来自 `WELD_DRAIN` Kelvin |
| 3 | IN− | 接 `RSP/RSN` 分压中点，来自 MOSFET 源极 Kelvin / `GND_PWR` |
| 4 | GND | 接 `AGND` |
| 5 | VS | 接 `3V3`，就近放 100 nF 到 pin 4 |
| 6 | REF2 | 接 `AGND` |
| 7 | REF1 | 接 `AGND` |
| 8 | OUT | 方案 B 接 `ISENSE_AMP` 跨板到用户交互板；方案 A/C 在功率/控制板本地接 `ISENSE_AMP` 并分叉到 `ISENSE_CMP`。方案 B 过流保护不再使用 INA240 输出分支，而由用户交互板的 `HALL_ISENSE` 支路完成 |

`REF1` 和 `REF2` 都接地，输出为单向、地参考信号。`AGND` 不是临时网络，而是功率板本地的模拟参考网：它连接 `RDN/RSN` 分压下臂、INA240 的 `GND`、`REF1`、`REF2`、`NC`、`VS` 去耦回流、触点检测分压器下臂和 `R_DRAIN_DET`。它必须在 `GND_STAR`（功率源极 Kelvin 与 `GND_PWR` 的单点汇接处，见 [gate-drive.md](gate-drive.md) §4）单点汇入功率地，不能在用户交互板或板对板连接器上再与控制地相连；方案 B 另经板对板连接器把 `AGND` 延伸到用户交互板作为 ADC 和 LM393 模拟参考地，方案 A/C 不需要跨板。`VS` 去耦和 INA240 的 GND 都必须回到这个参考点。

注意：`INA240A1` 的 D（SOIC-8）封装引脚排列与 PW（TSSOP-8）不同；如果 PCB 使用 SOIC-8，必须按数据手册重新映射，不能沿用本表。

### 3.2 INA240 输入分压

分压放在 INA240 的 `IN+`、`IN−` 之前，两路使用相同的 0.1% 电阻网络。不能把 INA240 输出先放大到饱和后再分压；输出端分压无法恢复已经饱和的波形。

```text
WELD_DRAIN Kelvin ── RDP 1.00 kΩ ──┬── INA240 IN+
                                    RDN 1.00 kΩ
                                     │
AGND ───────────────────────────────┴───┐
                                        │
MOSFET source Kelvin ── RSP 1.00 kΩ ──┬── INA240 IN−
                                      RSN 1.00 kΩ
                                       │
AGND ─────────────────────────────────┘

INA240 OUT ── ISENSE_AMP → 板对板 → ESP32 GPIO1/ADC1_CH0
```

两路满足 `RDP = RSP`、`RDN = RSN`，且每路 `Rtop = Rbottom`，因此：

$$V_{IN+}=\frac{V_D}{2},\qquad V_{IN-}=\frac{V_S}{2},\qquad V_{IN+}-V_{IN-}=\frac{V_{DS}}{2}$$

RDP/RDN 与 RSP/RSN 构成两路相同的 1/2 衰减器；每一路下臂接功率板本地 `AGND`，该参考点以 Kelvin 方式回到 MOSFET 功率源极/`GND_PWR` 星点，不接用户交互板远端地。两路上下臂分别匹配（0.1%），并与 INA240 输入串联电阻和滤波元件成对布局。电阻值固定为 RDP = RDN = RSP = RSN = 1.00 kΩ。INA240 `REF1`、`REF2` 接地，输出为单向地参考信号。

### 3.2.1 双 PCB 的器件位置

INA240A1、四个输入分压电阻和 INA240 输入滤波元件全部放在功率 MOSFET PCB 上，靠近四只 MOSFET 的 Kelvin 取样点。漏极取样点应紧贴 MOSFET Tab，源极取样点应紧贴功率源极 Pin 4–8；从取样点到输入电阻的走线最短，四个分压电阻和 INA240 输入端不得跨越板对板连接器。

功率板上的布局顺序为：MOSFET Kelvin 取样点 → RDP/RSP 串联输入电阻 → 两路匹配的 Rtop/Rbottom 分压节点 → INA240 IN+/IN−。两路输入走线等长、紧耦合、远离栅极和续流回路；输入滤波电容紧贴 INA240 引脚，INA240 的 VS 去耦也放在功率板上紧贴电源引脚。

不要把 `WELD_DRAIN`、功率源极、原始 IN+/IN− 或未缓冲的高压/高阻节点引到用户交互板；这些节点在高 $di/dt$ 环境下会把功率瞬态带入用户交互板。经过分压/缓冲的测量网络按 [板对板连接器网络](board-to-board.md) 跨板。`OC_REF` 和 `HALL_LOW_REF` 在用户交互板本地由 `3V3` 分压产生，不从功率板跨板。

用户交互板放置 `ISENSE_AMP`/`HALL_ISENSE` 到 ESP32 GPIO1/ADC1_CH0 的可选小 RC/串联电阻、`LM393DGKR`、`OC_REF`、`HALL_LOW_REF`、SN74LVC1G00DBVR ×2、SN74LVC1G11DCKR 以及 `HALL_ISENSE` 平均/分压网络；功率板不再放置这些保护器件。`INA240` 输出只作为 `ISENSE_AMP` 跨板到用户交互板；焊笔线夹具通过 `3V3`、`AGND`、`H1_OUT`、`H2_OUT` 线束接用户交互板，在用户交互板完成平均，不经过功率板。ADC 参考地从连接器的 `AGND` 进入用户交互板模拟地，用户交互板不再把它与控制地 `GND` 相连；`GND` 与 `AGND` 分别经板对板连接器回到功率板 `GND_STAR` 单点汇接，不能使用功率大电流回流路径作为 ADC 回流。全部跨板信号以 [板对板连接器网络](board-to-board.md) 为准。

### 3.3 信号链与 ADC 量程

| 电流 | $V_{DS}$ | INA240 输入差分（÷2） | `OUT`（×20） |
| --- | ---: | ---: | ---: |
| 1200 A | 135.0 mV | 67.5 mV | **1.35 V** |
| 1400 A | 157.5 mV | 78.8 mV | 1.58 V |
| 2000 A | 225.0 mV | 112.5 mV | 2.25 V |
| 2210 A（短接） | 248.6 mV | 124.3 mV | 2.49 V |
| 2500 A（设计上限） | 281.3 mV | 140.6 mV | 2.81 V |

总信号增益为 10 V/V。GPIO1/ADC1_CH0 采用 ESP32-S3 `ATTEN3`（12 dB）；官方校准有效测量范围按 0–2.90 V 预算，2500 A 时输入为 2.8125 V，理论余量只有 87.5 mV，不是“3.3 V 满量程下的 0.49 V 余量”。因此 ADC 通道必须使用板级增益/零点校准，并验证 INA240 输出过载、RC 以及瞬态钳位；用户交互板上的 comparator 仍是主过流保护。关键约束是 `ISENSE_AMP` 独占 ADC1 continuous DMA，100 kSPS。

`HALL_ISENSE` 是 `DRV5055A4` 的备选电流测量信号：带 100 kΩ/100 kΩ 分压负载时，0 A 约 1.646 V，900 A 约 1.807 V，1400 A 约 1.897 V，2000 A 约 2.004 V，落在 `ATTEN3` 的 0–2.9 V 范围内；它通过 `0 Ω/DNI` 与 `ISENSE_AMP` 二选一进入 GPIO1/ADC1_CH0，默认装配 INA240 支路，不得同时装配。当前引脚预算没有第二个连续采样 ADC 通道；若后续 MCU-B 需要同时测量，必须另分配 ADC 通道或增加模拟开关，不能把两路直接短接。

以 12 dB 校准范围的 2.90 V 和 12 bit 码宽估算，ADC 引脚分辨率约为 $2.90/4095=0.708\ \text{mV/LSB}$，折算电流约为：

$$1\ \text{LSB}=\frac{2.90/4095}{10\times0.1125\ \text{mΩ}}\approx0.63\ \text{A}$$

这是理想量化步进，不包含 ADC 的 ±50 mV 校准总误差、INA240 增益/失调、噪声、$R_{DS(on)}$ 温漂和并联 MOSFET 不均流；绝对精度必须按校准和首板波形实测给出。

### 3.4 电容电压

| 项 | 值 |
| --- | --- |
| 分压 | 150 kΩ 上臂 / 100 kΩ 下臂（÷0.4；替代原等值分压） |
| 静态电流 | 25.2 µA @ 6.3 V |
| 缓冲 | 外部 rail-to-rail 运放或经验证的 ADC 输入缓冲 |
| 满量程 | 6.3 V → 2.52 V |
| MCU 输入 | GPIO2 `PACK_V_SENSE`、GPIO4 `MID_V_SENSE` |
| 分辨率 | 由 ESP32 ADC attenuation 与校准决定 |

`PACK_V_SENSE` 和 `MID_V_SENSE` 各自使用独立的 150 kΩ 上臂 / 100 kΩ 下臂分压；`PACK_V_SENSE` 在 6.3 V 时为 2.52 V，`MID_V_SENSE` 在 3.15 V 时为 1.26 V。两路采用 `ATTEN3`，均落在 0–2.90 V 校准范围内。该分压值是本次修订的设计选择；原 100 kΩ/100 kΩ 会把 6.3 V 映射到 3.15 V，超出 ADC3 校准范围，故不能保留。高阻分压的源阻抗、RC 和 ADC acquisition time 必须按 ESP32-S3 ADC 规格确认；推荐在 ADC 前放置缓冲，不能把 3.15 V 直接作为 12 dB ADC 的可用满量程，也不能去掉必要的过压钳位。

### 3.5 MCU ADC 引脚电压预算

ESP32-S3 ADC 原始结果为 12 bit，内部参考电压典型值 1.1 V、芯片间约 1.0–1.2 V；必须使用 ESP-IDF ADC calibration，而不是把 `3.3/4096` 当作 ADC 引脚 LSB。数据手册给出的校准有效测量范围和总误差预算为：`ATTEN0` 0–0.85 V / ±5 mV、`ATTEN1` 0–1.10 V / ±6 mV、`ATTEN2` 0–1.60 V / ±10 mV、`ATTEN3` 0–2.90 V / ±50 mV。所有模拟输入的正常工作电压必须落在所选 attenuation 的校准范围内；GPIO 的绝对最大额定值不是可用测量范围。

| MCU GPIO / ADC | 外部网络与满量程 | ADC attenuation | ADC 引脚工作范围 | 12 bit 理想步进 | 设计结论 |
| --- | --- | --- | --- | ---: | --- |
| GPIO1 / ADC1_CH0 `ISENSE_AMP` | INA240 OUT，2500 A → 2.8125 V | `ATTEN3` | 0–2.8125 V；范围余量 87.5 mV | 0.708 mV | 可测，但必须校准并验证过载/瞬态；不承担硬关断 |
| GPIO2 / ADC1_CH1 `PACK_V_SENSE` | 150 kΩ / 100 kΩ，6.3 V → 2.52 V | `ATTEN3` | 0–2.52 V；范围余量 380 mV | 0.708 mV | 通过缓冲、RC 和输入钳位后可用 |
| GPIO4 / ADC1_CH3 `MID_V_SENSE` | 150 kΩ / 100 kΩ，3.15 V → 1.26 V | `ATTEN3` | 0–1.26 V | 0.708 mV | 与总压使用同一校准模型；可改 `ATTEN2` 以收窄范围 |
| GPIO5 / ADC1_CH4 `ESP32_CONTACT_SENSE` | 200 kΩ / 100 kΩ，5.9 V → 1.967 V | `ATTEN3` | 0–1.967 V | 0.708 mV | 阈值 1.0 V 对应漏极约 3.0 V；需验证源阻抗/缓冲 |
| GPIO6 / ADC1_CH5 `NTC_SENSE` | 10 kΩ NTC（B=3950）接地、10 kΩ 上拉至 3V3 | `ATTEN3` | 25 °C: 1.65 V；80 °C: 0.372 V；−40 °C: 3.22 V | 0.708 mV | 80 °C 阈值在范围内；冷端超过 ATTEN3 校准范围但低于 3.3 V，须明确限定运行温度并检测饱和/开路 |
| GPIO7 / ADC1_CH6 `BL_ISENSE` | 5.6 Ω；目标 60 mA → 0.336 V，物理上限 88.7 mA → 0.497 V | `ATTEN0` | 0–0.497 V | 0.208 mV | 0–0.85 V 范围足够，保留低端分辨率 |
| GPIO8 / ADC1_CH7 `GATE_VCC_SENSE` | 当前文档未定义分压器；建议 390 kΩ / 100 kΩ，10 V → 2.041 V | `ATTEN3` | 推荐网络 0–2.041 V | 0.708 mV | 电阻值是本次建议，未确认原理图前不能作为已选定器件 |
| GPIO9 / ADC1_CH8 `VBUS_SENSE` | 当前文档未定义分压器；建议 390 kΩ / 100 kΩ，12.6 V → 2.571 V | `ATTEN3` | 推荐网络 0–2.571 V | 0.708 mV | 按 12 V PDO +5% 预算时余量约 329 mV；电阻容差和瞬态仍须计入 |

分压表中的“满量程”是系统设计最大输入，不是 ADC 可以承受的任意电压；每一路都必须在 ADC 引脚附近配置 RC、限流和到 3V3/地的钳位策略。当前资料没有给出 `GATE_VCC_SENSE`、`VBUS_SENSE` 的实际分压网络，表内电阻仅为建议值；`NTC_SENSE` 的开路状态可能高于 2.90 V 校准范围，固件须将饱和/开路判为故障，电路还须限制 GPIO 电压。未完成原理图 ERC、缓冲器稳定性、ADC acquisition time 和正负瞬态验证前，不能把该表视为已投板的最终 BOM。

ADC `ATTEN3` 标称校准总误差 ±50 mV 映射到电流通道约为 ±44 A（$50\text{ mV}/(10×0.1125\text{ mΩ})$），明显大于 0.63 A 的理想量化步进；INA240、分压失配、噪声和 MOSFET $R_{DS(on)}$ 温度/并联误差还会继续增加实际误差。该 ADC 适合波形和能量估算的前提是板级零点/增益校准与外部基准验证通过，不能用量化 LSB 宣称系统精度。

依据：[ESP32-S3 ADC API](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/adc/index.html) 的 attenuation/calibration 说明，以及 [ESP32-S3 Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf) Table 5-5/5-6。

### 3.6 外部过流保护

过流保护拓扑、阈值、锁存和许可逻辑见 [过流保护设计](overcurrent-protection.md)。本节只保留与采样链路相关的边界：`ISENSE_AMP` 来自功率板 `INA240`，`H1_OUT/H2_OUT` 来自焊笔线夹具并在用户交互板平均为 `HALL_ISENSE`；`ISENSE_AMP` 默认作为主测量，`HALL_ISENSE` 经 0 Ω/DNI 作为备选测量，并经 100 kΩ/100 kΩ 送 `LM393DGKR A` 过流比较；`LM393DGKR B` 监测 `HALL_LOW_REF` 以覆盖夹具未连接/低电平失效；`DRIVER_EN_SAFE` 从用户交互板跨板到功率板 `UCC27624 EN`。

## 4. 采样与积分

| 项 | 值 |
| --- | --- |
| 采样率 | 100 kHz（10 µs/点） |
| 6 ms 脉冲 | 600 点 |
| 方式 | GPIO1 / ADC1_CH0 continuous + DMA |
| 能量 | $E=\sum V_i I_i \Delta t$ |

关断期间允许 ADC 连续采样，但样本无效：MOSFET 关断时 $I\approx0$，而 $V_{DS}$ 约为 5.9 V，$V_{DS}/R_{DS(on)}$ 只在 MOSFET 导通时成立。关断电压经 1/2 输入分压后仍会使 INA240 输出饱和，因此开通后必须设置 sampling blanking，等待输出恢复后再把样本送入电流计算和能量积分。INA240 正常线性建立时间不能直接当作大差分过载恢复时间；首板需用示波器确定 blanking。

建议时序：MOSFET 关断时丢弃 ADC 样本；MOSFET 开通后先等待约 20–30 µs 作为首板起始值，再启动有效采样；最终值以 `INA240_OUT` 与 $V_{DS}$ 实测波形为准。6 ms 脉冲中 30 µs 约占 0.5%。

## 5. 自校准

### 5.1 总体思路

**电容是系统里唯一可用的基准。** 它的容量 C 与电压 V 都可测，由此可以反推电流通道的增益，不需要外部标准源。

核心关系为：

$$Q=C\cdot\Delta V$$

而实测电荷为：

$$Q=\int I\,dt=\frac{1}{R_{DS}}\int V_{DS}\,dt$$

两式相等，解出：

$$\boxed{R_{DS}=\frac{\int V_{DS}\,dt}{C\cdot\Delta V}}$$

$\Delta V$ 是脉冲前后、电流为零时测得的电容电压差，因此不受 ESR 压降影响；这是该方法的关键。

### 5.2 L0：零点校准（每次上电）

| 项 | 内容 |
| --- | --- |
| 条件 | INA240 两输入差分为零，且未处于关断过载 |
| 操作 | 在输入差分为零的测试条件下连续采样 INA240 输出 256 次取平均 |
| 消除 | 放大器失调、ADC 零点和板级静态偏差 |
| 代价 | 约 3 ms |

不能把焊笔接触工件、MOSFET 全关时的输出当作零点：此时虽然电流为零，但 $V_{DS}$ 约为 5.9 V，INA240 可能已经饱和。电流零点必须在 MOSFET VDS 输入差分被硬件置为零的条件下测得；电容已充电、焊笔悬空或焊笔接触工件时，WELD_DRAIN 的漏极电平分别受触点下拉或电容电压决定，并不保证 INA240 输入差分为零。若产品没有可执行的输入短接条件，L0 应改为出厂记录的零点或独立 ADC 零点校准，不能用关断样本替代。

### 5.3 L1：容量校准（首次或按需）

| 项 | 内容 |
| --- | --- |
| 原理 | 用充电器已知电流充一段，测电压变化 |
| 公式 | $C=\dfrac{I_{chg}\cdot t}{V_2-V_1}$ |
| 电流来源 | BQ25792 的充电电流（±5% 级，需实测） |
| 示例 | 3 A 充 0.9 V，耗时约 247.5 s |
| 精度 | 约 ±5% 起始预算 |

容量校准同时给出健康度：C 相对标称值掉超过 20% 时提示电容老化。

### 5.4 L2：电流增益校准（核心）

| 项 | 内容 |
| --- | --- |
| 条件 | 两针短接，打一发 6 ms 脉冲 |
| 短接电流 | $5.9/2.67\ \text{mΩ}\approx2210\ \text{A}$ |
| 单发 ΔV | $2210×6\ \text{ms}/825\ \text{F}\approx16.1\ \text{mV}$ |
| 计算 | $R_{DS}=\int V_{DS}\,dt/(C\cdot\Delta V)$ |
| 结果 | 存入 ESP-IDF 校准分区，后续按 $I=V_{DS}/R_{DS}$ |

短接校准脉冲的旧能量预算仍保留：MOSFET 总损耗约 3.3 J，电容压降约 16 mV；首板必须先验证器件 SOA、续流钳位、用户交互板 comparator 门槛和四管均流，再开放自动校准。

注意事项：

- 脉冲后电压会回弹，$\Delta V$ 必须在脉冲结束后固定延时（如 10 ms）内读取；
- 连打 5 发时每发之间等待约 2 s，并取平均；
- 冷机校准会导致热机偏大，建议先打 3 发预热再校准；
- 校准过程不得绕过 `DRIVER_EN_SAFE`、用户交互板过流 latch 或低压/过温联锁。

### 5.5 L3：温度补偿

$R_{DS(on)}$ 随结温上升。手册未给完整温度曲线，典型沟槽 MOSFET 可先按 **+0.3–0.5%/°C** 作为待实测范围。

| 项 | 做法 |
| --- | --- |
| 温度来源 | MOSFET/功率板 NTC（ESP32 GPIO6/ADC1_CH5） |
| 补偿 | $R_{DS}(T)=R_{DS}(T_0)[1+\alpha(T-T_0)]$ |
| 系数 α | 实测确定，初值取 0.4%/°C |

### 5.6 L4：漂移监测

每次焊接顺便计算回路电阻：

$$R_{loop}=\frac{V_{terminal}}{I}=V_{terminal}\cdot\frac{R_{DS}}{V_{DS}}$$

| 现象 | 判断 |
| --- | --- |
| $R_{loop}$ 相对基线上升 >10% | 焊针氧化或接头松动，提示重新校准 |
| $R_{loop}$ 突然翻倍 | 接触不良，拒焊 |

这就是焊笔校准提示功能的基础；显示和日志只报告已通过硬件保护的测量结果。

### 5.7 Hall 备选通道校准

当 `0 Ω/DNI` 选择切换到 `HALL_ISENSE` 时，不得沿用 INA240 的 `RDS(on)` 校准系数：

| 项 | 内容 |
| --- | --- |
| 零点 | 0 A、夹具固定、焊笔线无电流时记录 `HALL_ISENSE` 电压（带 100 kΩ/100 kΩ 分压负载时约 1.646 V） |
| 增益 | 用短接脉冲的电容电荷 $Q=C\cdot\Delta V$ 与脉冲宽度求平均电流，再与 `HALL_ISENSE` 积分比较；或使用外部标准电流源 |
| 机械与极性 | 记录夹具朝向、线缆位置和极性；更换夹具或线缆走向后重新标定 |
| 温度 | 记录霍尔灵敏度/零点温漂；温度变化超过标定范围时重新校准 |
| 保护边界 | Hall ADC 校准只影响测量，不改变用户交互板 `OC_REF` 的硬件过流阈值 |

## 6. 精度预算

$$R_{DS}=\frac{\int V_{DS}\,dt}{C\cdot\Delta V}$$

| 误差源 | 量级 | 说明 |
| --- | --- | --- |
| $\int V_{DS}\,dt$ | ±1% 起始预算 | INA240 增益、ADC、输入匹配和积分窗口 |
| $C$ | **±5% 起始预算** | L1 测得 |
| $\Delta V$ | ±2–3% | 16 mV 量级，需过采样与时序校核 |
| **合计（RSS）** | **约 ±6%** | 尚待首板验证 |
| 合计（最坏相加） | 约 ±9% | 尚待首板验证 |

绝对精度不是外部过流保护预算；LM393DGKR 的 Hall 阈值/输入衰减、响应延迟、板对板连接器延迟和 UCC27624 关断时间必须单独核定。

## 7. 为什么不用外部标准源

用 0.1 mΩ 分流器和示波器可以做到更高的一次性精度，但需要拆装，且不便于现场跟踪老化。自校准可以在用户现场执行并随温度、容量和回路阻值变化更新，但它不能替代一次外部基准验证。

| 项 | 外部分流器 | 自校准 |
| --- | --- | --- |
| 需要额外器件 | 是 | **否** |
| 可在用户现场执行 | 否 | **是** |
| 可跟踪老化 | 否 | **是** |
| 当前精度预算 | 约 ±1% 一次性 | 约 ±6–9%，待验证 |

## 8. 首板验证

| 步 | 内容 | 判据 |
| ---: | --- | --- |
| 1 | L0 零点，读 INA240 静态输出 | 漂移 <2 LSB |
| 2 | GPIO1 ADC1 DMA 连续采样 10 ms | 无丢点，时间戳连续 |
| 3 | 短接打 6 ms，同屏测 $V_{DS}$ 与 $I$ | 波形一致且不超过保护预算 |
| 4 | 执行 L1，测容量 | 与标称 825 F 差 <20% |
| 5 | 执行 L2，得 $R_{DS}$ | 落在 0.09–0.15 mΩ 起始窗口 |
| 6 | 用外部 200 A/75 mV 基准比对 | 偏差 <10% 起始目标 |
| 7 | 打 10 发后重测 $R_{DS}$ | 变化 <10% 或完成温度补偿 |
| 8 | Wi-Fi 关闭/接收/发射分别采样 | 无误判和不可接受噪声 |

## 9. 待验证

| 项 | 说明 |
| --- | --- |
| 超容电压回弹幅度 | 决定 $\Delta V$ 的读取延时 |
| $R_{DS}$ 温度系数 | 实测 α，替换 0.4%/°C 初值 |
| INA240 近 0 V 共模的表现 | $V_{DS}$ 下限接近 0，需实测线性度 |
| INA240 关断过载恢复时间 | 决定开通后的 sampling blanking；目标先按 20–30 µs 验证 |
| 4 只并联的不均流 | 影响 $R_{DS}$ 的有效值，自校准会自动吸收 |
| 输入分压 | 1 kΩ / 1 kΩ，每支路约 2.95 mA；作为固定设计负载纳入触点检测网络 |
| Hall 保护阈值与噪声 | 2000–2210 A 保护窗口（ADC 量程到 2500 A）；`HALL_ISENSE` 0 A≈1.646 V、2000 A≈2.004 V；100 kΩ/100 kΩ 后 `HALL_OC` 0 A≈0.823 V、2000 A≈1.002 V；`OC_REF` 约 1.0115 V（392 Ω + RV_OC 100 Ω，标称 442 Ω），标称动作点约 2105 A；需验证 trim、夹具立装朝向、极性、`HALL_LOW_REF` 失效检测和残余公差 |
