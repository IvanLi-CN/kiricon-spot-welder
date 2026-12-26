# 均衡与过压保护设计

本文只覆盖**电容组**的**过压保护**与**均衡**。术语见 [GLOSSARY.md](../../GLOSSARY.md)；充电拓扑见 [charging.md](charging.md)，点焊主回路见 [overview.md](overview.md)。文中的 MCU 采集与充电请求接口是方案 B 定义，方案 A 的对应边界见 [mcu-a.md](mcu-a.md)；方案 B 的系统接口以 [mcu-b.md](mcu-b.md) 为唯一来源。

## 1. 职责划分

表中 MCU 状态采集按方案 B 定义；单一 `CHARGE_REQ` 在方案 B 使用 ESP32 GPIO14，在方案 A/C 使用 CH32 `PA13`（见 [mcu-a.md](mcu-a.md) §3.11），由静态装配选择。独立单体过压切断与均衡硬件对三套方案均适用。

| 功能 | 承担者 | 依赖 MCU |
| --- | --- | --- |
| 过压检测 | BW6103 ×2 | 否 |
| 单体报警转换 | 每节 UMW PC817C-S 光耦（SOP-4） | 否 |
| 过压切断 | 独立单体报警 → 74LVC08APW 许可逻辑 → BQ25792 `ILIM_HIZ`（HIZ）与 TPS2553 EN | **否** |
| 均衡 | IOUT → 外部 MOS → 电阻阵列 | 否 |
| 状态采集 | `CELL1_OV_N`、`CELL2_OV_N` 独立 ESP32 GPIO；`PACK_V_SENSE` 与 `MID_V_SENSE` 分别采 ADC1 | 仅采集，不参与保护 |

**过压保护链路里没有 MCU。** 固件跑飞、I²C 失效、ESP32 掉电，都不影响切断。

### 1.1 硬件保护逻辑锁定

逻辑 IC 锁定为 Nexperia `74LVC08APW`（TSSOP-14，74LVC08A，四路二输入 AND）。VCC 接 3V3，GND 接控制地，VCC-GND 就近放置 100 nF 去耦。不得改成 SO14 的 `74LVC08AD`；PCB 指定使用 APW/TSSOP-14。全部逻辑输入均须是系统地参考的 0–3.3 V 信号；BM 与 B+ 上的 BW6103 `LED` 引脚先经过各自电平转换，严禁直接接逻辑门。

| 门 | 输入 A | 输入 B | 输出 | 作用 |
| --- | --- | --- | --- | --- |
| 1A/1B → 1Y（1/2 → 3 脚） | `CELL1_OV_N` | `CELL2_OV_N` | `CELLS_OK` | 两节均无报警才为高 |
| 2A/2B → 2Y（4/5 → 6 脚） | `CELLS_OK` | `CHARGE_REQ` | `CHARGE_OK` | 单体正常且 MCU 请求充电才为高 |
| 3A/3B → 3Y（9/10 → 8 脚） | `CHARGE_OK` | `3V3` | `TPS2553_EN` | 缓冲级，高有效驱动 TPS2553 EN |
| 4A/4B → 4Y（12/13 → 11 脚） | `CHARGE_OK` | `3V3` | `BQ_CE_DRV` | 缓冲级，送 [charging.md](charging.md) §8.2 的 BQ25792 本地 HIZ 逻辑转换 |

`CHARGE_REQ` 在方案 B 使用 ESP32 GPIO14，在方案 A/C 使用 CH32 `PA13`；均为高有效请求，外接 10 kΩ 下拉，复位或高阻时默认不请求充电；方案 B 的 GPIO15 用作 `WELD_PWM_B`。`CHARGE_OK` 为高时，经第 3 门缓冲输出 `TPS2553_EN` 驱动 TPS2553 EN（高有效），经第 4 门缓冲输出 `BQ_CE_DRV`，送 [charging.md](charging.md) §8.2 的 BQ25792 本地 HIZ 逻辑转换；`CHARGE_OK=0` 时该本地转换把 `CHG_ILIM_HIZ` 拉低，BQ25792 进入 HIZ，主充与辅助充同时被硬件关闭，不经过 MCU。BQ25792 `CE`（pin 13）直接接 GND，常低；充电禁止由 `ILIM_HIZ` 完成，不再由 `CE` 控制。

`CELL1_OV_N`、`CELL2_OV_N` 同时独立送 ESP32 GPIO11/pin 16、GPIO12/pin 17，保留故障身份；这些 GPIO 只用于识别、记录和状态显示，不承担硬件停充。

**本节确定逻辑 IC、封装、供电、门级映射与信号语义；单体报警晶体管转换级按 §3.2；BQ25792 本地 HIZ 逻辑转换见 [charging.md](charging.md) §8.2。** 旧版单节点 CE 电路不适用于当前四门许可架构；以本节定义为当前逻辑接口。

## 2. 阈值体系

| 层级 | 电压 | 来源 |
| --- | --- | --- |
| 单体额定 | 3.0 V | 江海 SGE 1650 F |
| 单体浪涌 | 3.15 V | 同上 |
| 报警 VWAR | 约 3.05 V | BW6103，触发切断 |
| 均衡 VDET | 2.95 V | BW6103，SEL 接 GND |
| 稳态工作点 | 2.95 V/只（整组 5.9 V） | BW6103 均衡钳位结果 |
| VREG | 6.00 V | BQ25792 VREG 寄存器（10 mV 步进） |

## 3. 过压保护链路

### 3.1 BW6103 配置

| 参数 | 值 |
| --- | --- |
| 型号 | BW6103，SOT23-5 |
| 数量 | 每节一颗，共 2 颗 |
| 阈值选择 | SEL 接 GND（SEL=L → 2.95 V） |
| 过压检测 VDET | 2.95 V |
| 报警 VWAR | 约 3.05 V |
| 精度 | ±1% |
| 静态电流 | 20 µA 典型 / 30 µA 最大 |
| 供电 | VDD 直接取单体电压，无需辅助电源 |
| Vin 绝对最大 | 6.0 V |

| 引脚 | 接法 |
| --- | --- |
| 1 VDD | 单体正极 |
| 2 GND | 单体负极 |
| 3 SEL | 接 GND |
| 4 LED | 过充报警输出，负载和转换级按 BW6103 资料核算 |
| 5 IOUT | 驱动外部均衡 MOS 栅极 |

### 3.2 每节报警电平转换

当前锁定 **UMW PC817C-S ×2**，C1、C2 各一颗，采用相同拓扑。两颗保持对称：C1 的本地地虽然已经是系统地 B−，仍保留光耦以统一器件、布线、装配和测试；C2 的本地地为 BM，光耦同时完成参考地转换。

PC817C-S 为 SOP-4 表贴型普通光电晶体管输出光耦，`C` 为 CTR 分档，原厂条件为 `CTR=200%–400%`（`IF=5 mA、VCE=5 V、Ta=25 °C`）。引脚为 `1=A、2=K、3=E、4=C`。原厂资料：[UMW PC817](https://www.umw-ic.com/pdf/PC817D-S)。

```text
C1 本地侧（CELL1− = B−）          系统侧（参考 B−）
BW6103 C1 LED pin 4 ─ RLED1 ─ PC817C-S pin 1 (A)
BW6103 C1 GND = B− ──────────── PC817C-S pin 2 (K)

3V3 ── RPU1 4.7 kΩ ──┬── CELL1_OV_N ── PC817C-S pin 4 (C)
                       ├── ESP32 GPIO11
                       └── 74LVC08APW pin 1 (1A)
B− ─────────────────────── PC817C-S pin 3 (E)

C2 本地侧（CELL2− = BM）          系统侧（参考 B−）
BW6103 C2 LED pin 4 ─ RLED2 ─ PC817C-S pin 1 (A)
BW6103 C2 GND = BM ──────────── PC817C-S pin 2 (K)

3V3 ── RPU2 4.7 kΩ ──┬── CELL2_OV_N ── PC817C-S pin 4 (C)
                       ├── ESP32 GPIO12
                       └── 74LVC08APW pin 2 (1B)
B− ─────────────────────── PC817C-S pin 3 (E)
```

报警时，BW6103 `LED` 脚经 `RLEDx` 驱动本节 PC817 输入 LED，光电晶体管导通并将对应 `CELLx_OV_N` 拉低；无报警时光电晶体管截止，`RPUx` 将信号拉高。`IOUT` 不进入报警链路，只连接该节外部均衡 MOS 和电阻阵列。

**RLED1/RLED2 锁定为 330 Ω，1%，0.125 W，C1/C2 各一只。** 用 BW6103 最低报警电压 `VDD=3.15 V` 和 PC817C-S `VF=1.4 V` 作保守估算：目标 `IF≥5 mA` 时 `R≤(3.15−1.4)/5 mA=350 Ω`，取标准值 330 Ω 得 `IF≈5.3 mA`；若 `VF≈1.2 V`，则约 `5.9 mA`。该值接近 UMW PC817 的 `IF=5 mA` CTR 测试条件，且远低于 BW6103 `ILED=30 mA` 绝对最大值。RLED1/RLED2 必须分别串联，不能省略或共用。系统侧 `RPU1/RPU2=4.7 kΩ` 是当前起始值；低电平仍须在 PC817C-S 的最小 CTR、全温度、老化和上拉容差下验证，同时满足 ESP32 输入和 74LVC08APW `VIL`。BW6103 对 LED 输出的完整压降/顺从电压未给出，首板须测实际 `IF`；若实测偏离，按测得的 LED 脚电压复核 330 Ω，但原理图先按每路 330 Ω 落位。

光耦输入或 `RLEDx` 开路时，输出侧呈现“无报警”高电平；当前方案没有断线诊断。硬件停充仍由 `CELL1_OV_N`、`CELL2_OV_N` 经过 74LVC08APW 完成，MCU 只识别故障来源。

### 3.3 报警输出与充电许可连接

```text
C1 CELL1_OV_N ──┬── ESP32 GPIO11 / QFN56 pin 16
                 └── 74LVC08APW pin 1 (1A)
C2 CELL2_OV_N ──┬── ESP32 GPIO12 / QFN56 pin 17
                 └── 74LVC08APW pin 2 (1B)

74LVC08APW pin 3  (1Y)  = CELLS_OK
74LVC08APW pin 4  (2A)  = CELLS_OK
74LVC08APW pin 5  (2B)  = CHARGE_REQ（方案 B：ESP32 GPIO14；方案 A/C：CH32 PA13）
74LVC08APW pin 6  (2Y)  = CHARGE_OK
74LVC08APW pin 9  (3A)  = CHARGE_OK
74LVC08APW pin 10 (3B)  = 3V3
74LVC08APW pin 8  (3Y)  = TPS2553_EN → TPS2553 EN（高有效）
74LVC08APW pin 12 (4A)  = CHARGE_OK
74LVC08APW pin 13 (4B)  = 3V3
74LVC08APW pin 11 (4Y)  = BQ_CE_DRV → BQ25792 本地 HIZ 逻辑转换（charging.md §8.2）→ CHG_ILIM_HIZ（低有效 HIZ）
74LVC08APW pin 14 = 3V3；pin 7 = GND；两脚之间就近放置 100 nF。
```

74LVC08APW 四门全部使用，输入不得悬空。第 3、4 门 3B/4B 固定接 3V3，作为 `CHARGE_OK` 的两路缓冲输出，分别驱动 TPS2553 EN 和 BQ25792 本地 HIZ 逻辑转换；后者的完整连接、取值和默认状态见 [charging.md](charging.md) §8.2，不能把 `BQ_CE_DRV` 直接当作 BQ25792 CE。

| 通道 | 本地报警转换 | 系统地输出 | 后级 |
| --- | --- | --- | --- |
| 下单体 C1 | UMW PC817C-S ×1 | 光电晶体管 E 接 B− | `CELL1_OV_N` → GPIO11 与 74LVC08APW |
| 上单体 C2 | UMW PC817C-S ×1 | 光电晶体管 E 接 B− | `CELL2_OV_N` → GPIO12 与 74LVC08APW |

C1、C2 使用同一光耦型号和同一连接拓扑；C1 的光耦用于结构对称，C2 的光耦用于 BM 到 B− 的参考地转换。两路报警在光耦输出侧仍保持独立，直到 74LVC08APW 的 Gate 1 才合并。

### 3.4 设计审查结论

- 当前报警转换器件为 UMW PC817C-S ×2；文档不再使用旧的分立报警转换级。
- PC817C-S 输出极性为：无报警高、报警低；`CELL1_OV_N` 与 `CELL2_OV_N` 分别连接 GPIO11/GPIO12 和 74LVC08APW pin 1/pin 2。
- `RLED1/RLED2=330 Ω` 已锁定；光耦低电平余量、上电/掉电默认状态和开路故障诊断仍是投板前验证项。

### 3.5 VBUS 输入保护与串联断开

VBUS 入口由 `TPS259470ARPWR` eFuse 和 `D16` TVS 组成：eFuse 位于连接器与所有板内负载之间，承担可调 OVLO、主动限流、短路、反向电流阻断和过温保护；TVS 放在连接器侧承担浪涌/ESD 钳位。拓扑和外围见 [power.md](power.md) §1.1 与 [VBUS 输入保护设计](input-protection.md)。BQ25792 内部 FET 短路时，由 eFuse 限制输入故障电流。

## 4. 均衡链路

BW6103 的第 5 脚 IOUT 驱动外部均衡 MOS，泄流电流由外部电阻阵列决定。每节预留 4 个 16 Ω / 2 W（2512 封装）电阻位，按实测需要装配 1–4 只并联。2512 常规厚膜多为 1 W，2 W 需选高功率型并核对脉冲/温升降额。

| 元件 | 值 | 作用 |
| --- | --- | --- |
| 均衡 MOS | AO3400A，SOT-23 | 低边泄流开关 |
| 泄流电阻 | 16 Ω / 2 W（2512）×1–4 并联 | 限制均衡电流；不能与 TPS2553 的 RILIM 共料号 |
| 栅极串联 | 100 Ω | 抑制振荡 |
| 栅极下拉 | 10 kΩ | IOUT 高阻时关断 |

## 5. 元件清单

| 器件 | 数量 | 作用 |
| --- | ---: | --- |
| BW6103 | 2 | 过压检测、报警、驱动外部均衡 MOS |
| AO3400A | 2 | 外部均衡开关 |
| 16 Ω / 2 W（2512） | 4–8 | 均衡泄流阵列 |
| UMW PC817C-S（普通光电晶体管，SOP-4） | 2 | C1/C2 报警参考转换与系统地输出 |
| RLED1/RLED2 | **330 Ω，1%，0.125 W** | 每节 BW6103 LED → PC817C-S 输入限流；每路独立一只 |
| RPU1/RPU2 | 4.7 kΩ 起始值 | 系统侧 `CELLx_OV_N` 上拉 |
| 74LVC08APW（TSSOP-14） | 1 | 四路硬件充电许可逻辑 |

## 6. 首板验证

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 报警输出极性 | 在单体达到 VWAR 时测 `CELLx_OV_N` | 无报警高，报警低 |
| 单体身份 | 分别触发 C1、C2 | GPIO11/GPIO12 只报告对应单体 |
| 硬件停充 | 任一报警后测 `CHG_ILIM_HIZ`、BQ25792 HIZ 状态与 TPS2553 EN | 主充进入 HIZ、辅助充关闭 |
| 中点隔离 | 触发一节时测 BM 电流 | 不形成大电流跨节通路 |
| 逻辑电源 | 3V3 上电/掉电、brownout | 3V3 失电或 brownout 过程中，门输出不得出现高电平毛刺，充电许可保持关闭，不出现误开通 |
| 均衡电流 | 以分流器测量 | 与电阻阵列计算值一致 |
| MCU 掉电 | 关闭 3V3，保持电容带电 | 报警仍能关闭充电请求 |

## 7. 已知不确定点

| 项 | 状态 | 处理 |
| --- | --- | --- |
| BW6103 LED 与 PC817 输入匹配 | RLED1/RLED2 已按最坏 `VF_max` 取 330 Ω，仍需确认 BW6103 实际输出波形 | 实测每路 LED 电流、光耦低电平和默认状态 |
| 单体容量公差 | 卖家称配对，无实测数据 | 四线法测容量，或首次充电用 1–2 A |
| GPIO 报警输入抗干扰 | 需要验证 4.7 kΩ 上拉和板级滤波 | 触发单体报警及焊接噪声时同时测 GPIO11/12 |
