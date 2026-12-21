# 过流保护设计

本文只定义方案 B 的过流保护拓扑与许可逻辑；保护电路位于 ESP32-S3 所在的用户交互板，功率板只保留 `UCC27624DGN` 及 EN 下拉。霍尔夹具与 `INA240A1` 主测量链的关系见 [电流采样与自校准](current-sense.md)，器件选型见 [过流比较器与故障锁存选型](../selection/overcurrent.md)。

## 1. 保护边界

方案 B 的过流保护位于用户交互板：`DRV5055A4` 霍尔夹具输入、`HALL_ISENSE` 平均/分压、`LM393DGKR`、`UMW SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR`。`DRIVER_EN_SAFE` 由用户交互板跨板送到功率板 `UCC27624` 的 `ENA/ENB`；功率板不再放置 `LM393DGKR`、锁存器或 permit 与门。主关断链路不经过 ESP32-S3 ADC、I²C 或 RTOS；ESP32-S3 只发出 `DRIVER_EN_REQ`、`FAULT_CLEAR_N`、两路 PWM，并读取 `OC_FAULT_MON`。`INA240A1` 保留在功率板作为主电流测量，不参与本保护比较器。

保护链的模拟参考和本地逻辑参考统一为用户交互板唯一地网 `GND`：`LM393DGKR`、Hall 分压/平均网络、`OC_REF`、`HALL_LOW_REF`、`UOC2A/UOC2B` 和 `UOC3` 的 GND 都接 `GND`。ESP32 与保护链共用同一 `GND`，不得在用户交互板另建 `AGND` 网络；布局上模拟回流与数字/射频回流分区，并在板对板连接器/ADC 附近单点汇合。板对板连接器只传 `GND`，在功率板端接 `GND_STAR`。ESP32 与保护链之间的 `DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON` 按 3.3 V 单端逻辑处理，入口各串 100 Ω，布局上远离 Hall 模拟输入。

## 2. 拓扑

```text
焊笔线（25 mm² 铜编织线，夹具 PCB 顶面间距 18.0 mm）
  H1/H2: DRV5055A4 ×2（SOT-23，侧装，敏感轴沿导线磁场切向）
        │
        │ 夹具线束：3V3、GND、H1_OUT、H2_OUT（每颗传感器本地 100 nF）
        ▼
用户交互板：
H1_OUT ── 1.00 kΩ 1% ──┐
                        ├── HALL_ISENSE（0 A ≈ 1.646 V，2000 A ≈ 2.004 V）
H2_OUT ── 1.00 kΩ 1% ──┘
        ├── 可选 0 Ω/DNI → ESP32 GPIO1/ADC1_CH0（备选测量；默认 INA240）
        └── 100 kΩ 1% / 100 kΩ 1% → HALL_OC → LM393DGKR A −IN
3V3 ── 上臂 1.00 kΩ 1%，下臂 392 Ω 1% + RV_OC 100 Ω trim（标称 442 Ω）→ OC_REF ≈ 1.0115 V
        （C_REF 100 nF 到 GND）→ LM393DGKR A +IN
3V3 ── 8.45 kΩ 1% / 1.50 kΩ 1% → HALL_LOW_REF ≈ 0.497 V
        （C_LOW 100 nF 到 GND）→ LM393DGKR B −IN
HALL_OC ──────────────────────────────────────────────→ LM393DGKR B +IN
LM393DGKR A/B 输出并接 + 10 kΩ 上拉到 3V3 → OC_GOOD
LM393DGKR OC_GOOD ─────────────────────┬── SN74LVC1G11DCKR
                                         └── SN74LVC1G00DBVR ×2 SR latch
ESP32 GPIO40 DRIVER_EN_REQ ─────────────→ SN74LVC1G11DCKR
OC_LATCH_OK ────────────────────────────→ SN74LVC1G11DCKR
SN74LVC1G11DCKR DRIVER_EN_SAFE ─────────→ 板对板 → 功率板 UCC27624 ENA/ENB
GPIO41 FAULT_CLEAR_N ───────────────────→ SR latch reset
OC_FAULT_MON（= OC_LATCH_OK）───────────→ GPIO42 / MCPWM FAULT0
```

`HALL_ISENSE` 由两颗 `DRV5055A4` 的输出经等值电阻平均得到。两颗传感器分别位于焊笔线相对两侧，空间敏感轴方向必须相反，使母线电流产生的信号在平均节点相加、外部均匀磁场相消。具体朝向以夹具装配定义，首板必须实测极性和共模抑制。若夹具无法实现反向装配，应改用差分放大，不得直接把两颗同向输出平均。

## 2.1 HALL_ISENSE 与阈值

两颗 DRV5055A4 的输出在用户交互板平均：

```text
H1_OUT ── 1.00 kΩ 1% ──┐
                        ├── HALL_ISENSE
H2_OUT ── 1.00 kΩ 1% ──┘
```

### 2.1.1 夹具几何与敏感轴

夹具主 PCB 顶面间距保持 `18.0 mm`，导线中心位于两顶面中间，距每侧顶面 `9.0 mm`。`DRV5055A4` 的敏感轴**垂直于封装顶面**；若 SOT-23 平贴顶面且导线居中，导线磁场在传感器处与封装顶面平行，敏感轴上的法向分量近似为零，不能产生有效信号。因此正式夹具必须在每片主 PCB 顶面安装垂直转接板或侧装支架，把两颗 SOT-23 **侧装**，使封装法线指向导线、两颗传感器的空间敏感轴方向相反。转接板/支架的机械定位使敏感区位于距线中心 `8.35 mm`（即距主 PCB 顶面约 `0.65 mm`）；该 `8.35 mm` 是转接板的独立机械尺寸，不再由 `18.0 mm − 0.65 mm` 直接推导。首板必须实测实际敏感区高度、极性和共模抑制；若转接板无法达到该高度，必须按实测高度重算磁场，不得沿用 `8.35 mm / 47.9 mT`。

若坚持 SOT-23 平贴顶面，只能把传感器相对导线横向错开；此时敏感轴只取磁场的法向分量，最大只有全场的约 1/2（在 18.0 mm 顶面间距下约 23.95 mT @ 2000 A），2000 A 与 2210 A 的差分不足以在 LM393 公差内设定可靠阈值。因此平贴顶面方案不采用。

### 2.1.2 磁场与输出

按敏感区到线中心 `8.35 mm` 计算，2000 A 时：

$$B=\frac{\mu_0 I}{2\pi r}=2\times10^{-7}\frac{2000}{0.00835}\approx47.9\ \text{mT}$$

`DRV5055A4` 在 3.3 V 下灵敏度典型 `7.5 mV/mT`（最小 7.1、最大 7.9），2000 A 时单颗输出变化约 `0.359 V`。计入 `1.00 kΩ/1.00 kΩ` 平均网络的 500 Ω 源阻抗和 `100 kΩ/100 kΩ` 分压负载后：

- `HALL_ISENSE`：0 A 约 `1.646 V`，2000 A 约 `2.004 V`，2210 A 约 `2.042 V`；
- `HALL_OC`（100 kΩ/100 kΩ 分压）：0 A 约 `0.823 V`，2000 A 约 `1.002 V`，2210 A 约 `1.021 V`。

`DRV5055A4` 必须由夹具线束的 `3V3` 供电，不能接 `5V`；5 V 供电时 `VQ=2.5 V`，`HALL_OC` 在 0 A 时约 `1.25 V`，已高于 `OC_REF≈1.01 V`，会常报过流。

`OC_REF` 由 `3V3` 经 `1.00 kΩ` 上臂和 `392 Ω 1% + RV_OC 100 Ω` 下臂产生；`RV_OC` 标称调到约 50 Ω，使下臂总阻值为 442 Ω：

$$V_{OC\_REF}=3.3\text{ V}\cdot\frac{442\ \Omega}{1.00\text{ k}\Omega+442\ \Omega}\approx1.0115\text{ V}$$

该标称阈值对应约 `2105 A`，位于 2000 A 工作上限与约 2210 A 短接电流之间。`RV_OC` 的 392–492 Ω 范围对应约 `0.929–1.088 V`，用于生产校准。

`LM393DGKR` 的 A 通道输入共模电压为 `0.793–1.061 V`（按 `VQ=1.59–1.71 V`、灵敏度 `7.1–7.9 mV/mT`、2210 A 计算；B 通道还包含 `HALL_LOW_REF≈0.497 V` 和低电平失效时的 0 V）。数据手册全温度范围保证的共模上限是 `VCC − 2 V`；3.3 V 供电时约 `1.3 V`，当前有约 0.24 V 余量，但必须按 3V3 最低电压复核：若 3V3 最低值低于约 `3.06 V`，`VCC − 2 V` 会低于 1.06 V，必须降低 `HALL_OC` 或改用满足该共模范围的比较器。

`HALL_LOW_REF` 由 `3V3` 经 `8.45 kΩ/1.50 kΩ` 分压产生：

$$V_{HALL\_LOW\_REF}=3.3\text{ V}\cdot\frac{1.50\text{ k}\Omega}{8.45\text{ k}\Omega+1.50\text{ k}\Omega}\approx0.497\text{ V}$$

正常 `HALL_OC` 最低（按 `VQ` 最小值 1.59 V 计算）约 0.793 V，高于该阈值；单颗传感器输出低电平、另一颗处于 `VQ` 最大值 1.71 V 时，`HALL_OC` 约 0.426 V，低于 0.497 V；夹具未连接时 `HALL_OC≈0 V`。因此这些情况 B 通道输出拉低，强制 `OC_GOOD=0`。该阈值与单颗低电平最坏值之间约 70 mV 标称余量、与正常 0 A 最小值之间约 0.296 V 余量；计入 1% 电阻和 LM393 ±5 mV 失调后仍可区分，首板实测确认。单颗传感器开路可能使 `HALL_OC` 仍高于阈值，需按 §4 专项验证并决定是否增加每颗输出监测。

### 2.1.3 公差、校准与最坏情况

`OC_REF` 与 `HALL_ISENSE` 都由 `3V3` 比例供电，3V3 的静态变化在比较器两端按比例抵消。剩余误差来自 `DRV5055A4` 的 `VQ`（1.59–1.71 V）、灵敏度（7.1–7.9 mV/mT）、`LM393DGKR` 输入失调（±5 mV）和温度漂移。生产校准步骤：

1. 0 A、夹具固定时测 `HALL_OC`，调整 `RV_OC` 使 `OC_REF` 对应目标动作点；
2. 如具备已知电流源或可用 INA240 作参考，再在第二个电流点校准灵敏度；
3. 校准后锁定 `RV_OC` 并记录实测动作点。

仅做零点/阈值 trim 时，25 °C 下可估算：灵敏度 ±5%（约 ±105 A）、LM393 失调 ±5 mV（约 ±56 A）。温度项不能按 ±5% 估计：A4 的灵敏度温度系数为 0.04–0.2%/°C（典型 0.12%/°C；该补偿用于磁体，本场景无磁体，温度变化直接改变灵敏度），且 `VQ` 还有 ±1%×VCC 温漂。按 0–80 °C、典型 0.12%/°C 估算，灵敏度漂移约 -3%～+6.6%（约 -63～+139 A），最坏 0.2%/°C 可达 +11%（约 +232 A）；`VQ` 温漂经 1/2 分压后约 ±16.5 mV，折合约 ±184 A。温度项可能达到数百安，不能与 25 °C 的 RSS 简单相加；若要求在 2000–2210 A 窗口内可靠动作，必须在工作温度范围内校准，或改用 STC=0 的 Z4 并重新核算，首板应在高低温下实测动作点。

`HALL_ISENSE` 同时是备选电流测量信号：带 100 kΩ/100 kΩ 分压负载时，0 A 约 `1.646 V`、900 A 约 `1.807 V`、1400 A 约 `1.897 V`、2000 A 约 `2.004 V`，落在 ESP32-S3 `ATTEN3` 的 0–2.9 V 校准范围内。当前默认 `ISENSE_AMP`（INA240）接 GPIO1/ADC1_CH0；`HALL_ISENSE` 经 `0 Ω/DNI` 作为备选支路，不得与 `ISENSE_AMP` 同时装配到同一 ADC 引脚。若后续 MCU-B 需要把霍尔作为主采样，切换该 0 Ω 选择并按霍尔链路重新标定。

若夹具极性使 `HALL_ISENSE` 随正向焊接电流下降，必须翻转夹具/传感器朝向或交换传感器接线，使 `HALL_ISENSE` 随正向电流上升；不能仅交换 `LM393DGKR` 两个输入，否则 0 A 时 `+IN < −IN`，`OC_GOOD` 常态为 0。

## 2.2 比较器与锁存

`LM393DGKR` 的 A 通道用于过流比较：`+IN = OC_REF`，`−IN = HALL_OC`。正常时 `+IN > −IN`，开路集电极输出高阻，经 `10 kΩ` 上拉到 `3V3` 得到高电平；过流时 `−IN > +IN`，输出拉低。B 通道用于低电平/夹具失效检测：`+IN = HALL_OC`，`−IN = HALL_LOW_REF`；正常时 `HALL_OC > HALL_LOW_REF`，输出高阻；夹具未连接、单颗传感器输出低电平或 `HALL_OC < 0.497 V` 时，B 输出拉低。A、B 两个开路集电极输出并接后共用一只 `10 kΩ` 上拉到 `3V3`，只有两者都释放时才得到 `OC_GOOD=1`，任一拉低即 `OC_GOOD=0`。

`LM393DGKR` 的 GND、VS 去耦回流、分压下臂和 `C_REF`、`C_LOW` 全部接用户交互板的 `GND`；`UOC2A/UOC2B` 与 `UOC3` 由 `3V3` 供电，GND 接 `GND` 并就近放 100 nF 去耦。`OC_GOOD`、`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON` 与 ESP32 共用同一 `GND` 域；入口各串 100 Ω 仅用于限流/阻尼，不用于隔离地。

```text
UOC2A: FAULT_Q   = NAND(OC_GOOD, FAULT_Q_N)
UOC2B: FAULT_Q_N = NAND(FAULT_CLEAR_N, FAULT_Q)
OC_LATCH_OK = FAULT_Q_N = NOT(FAULT_Q)
```

| 条件 | `FAULT_Q` | `OC_LATCH_OK` | driver |
| --- | ---: | ---: | --- |
| 正常、已清除：`OC_GOOD=1`、`FAULT_CLEAR_N=1` | 0 | 1 | 允许请求控制 |
| 过流：`OC_GOOD=0` | 1 | 0 | 关闭并锁存 |
| 清除：`FAULT_CLEAR_N=0` 且 `OC_GOOD=1` | 0 | 1 | 恢复允许请求控制 |
| 过流持续时清除 | 1 | 0 | 仍然关闭 |

表中 `OC_LATCH_OK` 为清除脉冲结束后的稳态；若 `OC_GOOD=0` 时发清除脉冲，脉冲期间 `FAULT_Q_N` 会瞬态为 1，脉冲结束后回到 0。

清除条件要求 `WELD_PWM_A`、`WELD_PWM_B` 和 `DRIVER_EN_REQ` 均为低，并等待波形结束和 comparator/latch 稳定后再发 `FAULT_CLEAR_N` 低脉冲。ESP32 不能直接读取 `OC_GOOD` 或 `HALL_OC`；默认 INA240 通道回零不能证明 Hall 保护通道已回零。因此清除脉冲后必须以 GPIO42 的 `OC_FAULT_MON` 是否释放为唯一判据：若仍为低，说明 Hall 通道仍过流或夹具失效，不得重试或继续焊接。若电流仍超过阈值，交叉 NAND 会在清除脉冲期间拉高 `FAULT_Q_N`，造成 `OC_FAULT_MON` 瞬态误释放，脉冲结束后重新锁存。

## 3. 许可逻辑

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流且 Hall 通道有效，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求。

`DRIVER_EN_SAFE` 在用户交互板生成后，经板对板连接器送到功率板，同时连接 `UCC27624` 的 `ENA/ENB`；两个 EN 引脚各放置 `10 kΩ` 外部下拉到 UCC27624 的本地地 `GND_KELVIN`，保证用户交互板无电、未连接或高阻时关闭。GPIO40 只是本地请求；GPIO41 只有在 MCPWM 已停止、GPIO40 已撤销、状态机确认安全后才输出低脉冲清除锁存；清除后读取 GPIO42，若仍为低不得重试。GPIO42 只观察锁存后的持续低有效故障，不接 comparator 的窄原始脉冲。

板对板连接器只保留 `DRIVER_EN_SAFE` 这一条保护许可跨板；`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON`、`OC_GOOD`、`OC_LATCH_OK` 均在用户交互板本地。功率板不再放置 `LM393DGKR`、`SN74LVC1G00DBVR`、`SN74LVC1G11DCKR` 或 `OC_REF`。

## 4. 延迟与验证

首板必须实测完整路径：

```text
H1_OUT/H2_OUT → 1.00 kΩ/1.00 kΩ 平均 → HALL_ISENSE → 100 kΩ/100 kΩ → HALL_OC
→ LM393DGKR A（B 通道低电平检测）→ OC_GOOD → latch/permit → DRIVER_EN_SAFE
→ 板对板连接器 → UCC27624 EN → gate → VDS
```

同时验证：

- 用户交互板未上电、未连接或复位时，功率板 `UCC27624` 的 ENA/ENB 由 10 kΩ 下拉保持关闭；
- 夹具未连接、HALL 线束整体开路、单颗传感器输出低电平、`HALL_OC < HALL_LOW_REF` 时，`OC_GOOD=0` 且 `DRIVER_EN_SAFE=0`；单颗传感器开路若不能拉低 `HALL_OC`，需专项评估并决定是否增加每颗输出监测；
- `HALL_ISENSE` 在 0 A、900 A、1400 A、2000 A、2210 A 下的输出、`HALL_OC`、`HALL_LOW_REF` 和 `OC_REF` 动作点；
- `RV_OC` 校准后的最坏情况动作窗口，以及 `DRV5055A4` 传播延迟（典型 10 µs，数据手册 VCC=5V 最大 130 µs；3.3 V 需实测确认）和 `LM393DGKR`（典型 1.3 µs，3.3 V 需实测）叠加后的总关断时间；SOA 核算必须使用最大值，不能只用典型值；
- 夹具侧装后的敏感轴方向、极性与外部杂散磁场共模抑制，确认平均网络没有把外部磁场叠加进保护阈值；
- 板对板连接器引入的延迟和噪声不破坏 UCC27624 的过流关断时序。

## 5. 依据

- [TI DRV5055 Datasheet](https://www.ti.com/lit/ds/symlink/drv5055.pdf)
- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
