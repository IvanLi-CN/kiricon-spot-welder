# 过流保护设计

本文只定义方案 B 的过流保护拓扑与许可逻辑；保护电路位于 ESP32-S3 所在的用户交互板，功率板只保留 `UCC27624DGN` 及 EN 下拉。霍尔夹具与 `INA240A1` 主测量链的关系见 [电流采样与自校准](current-sense.md)，器件选型见 [过流比较器与故障锁存选型](../selection/overcurrent.md)。

## 1. 保护边界

方案 B 的过流保护位于用户交互板：`DRV5055A4` 霍尔夹具输入、`HALL_ISENSE` 平均/分压、`LM393DGKR`、`UMW SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR`。`DRIVER_EN_SAFE` 由用户交互板跨板送到功率板 `UCC27624` 的 `ENA/ENB`；功率板不再放置 `LM393DGKR`、锁存器或 permit 与门。主关断链路不经过 ESP32-S3 ADC、I²C 或 RTOS；ESP32-S3 只发出 `DRIVER_EN_REQ`、`FAULT_CLEAR_N`、两路 PWM，并读取 `OC_FAULT_MON`。`INA240A1` 保留在功率板作为主电流测量，不参与本保护比较器。

## 2. 拓扑

```text
焊笔线（25 mm² 铜编织线，夹具 PCB 顶面间距 18.0 mm）
  H1/H2: DRV5055A4 ×2（SOT-23，敏感区距 PCB 顶面 0.65 mm）
        │
        └─ 1.00 kΩ/1.00 kΩ 平均网络 → HALL_ISENSE（0 A ≈ 1.65 V，2000 A ≈ 2.01 V）
                 ├── 可选 0 Ω/DNI → ESP32 GPIO1/ADC1_CH0（备选测量；默认 INA240）
                 └── 10.0 kΩ/10.0 kΩ 1/2 衰减 → HALL_OC → LM393DGKR −IN
3V3 ── 1.00 kΩ/442 Ω 1% → OC_REF ≈ 1.0115 V（C_REF 100 nF 到 AGND）→ LM393DGKR +IN
LM393DGKR OC_GOOD（10 kΩ 上拉至 3V3）──┬── SN74LVC1G11DCKR
                                         └── SN74LVC1G00DBVR ×2 SR latch
ESP32 GPIO40 DRIVER_EN_REQ ─────────────→ SN74LVC1G11DCKR
OC_LATCH_OK ────────────────────────────→ SN74LVC1G11DCKR
SN74LVC1G11DCKR DRIVER_EN_SAFE ─────────→ 板对板 → 功率板 UCC27624 ENA/ENB
GPIO41 FAULT_CLEAR_N ───────────────────→ SR latch reset
OC_FAULT_MON（= OC_LATCH_OK）───────────→ GPIO42 / MCPWM FAULT0
```

`HALL_ISENSE` 由两颗 `DRV5055A4` 的输出经等值电阻平均得到。两颗传感器分别位于焊笔线相对两侧，装配朝向必须使母线电流产生的信号在平均节点相加、外部均匀磁场相消；具体朝向以夹具装配定义，首板必须实测极性和共模抑制。若夹具无法实现反向装配，应改用差分放大，不得直接把两颗同向输出平均。

## 2.1 HALL_ISENSE 与阈值

两颗 DRV5055A4 的输出经等值电阻平均：

```text
H1 OUT ── 1.00 kΩ 1% ──┐
                        ├── HALL_ISENSE
H2 OUT ── 1.00 kΩ 1% ──┘
```

夹具 PCB 顶面间距为 `18.0 mm`，`DRV5055A4` 敏感区距 PCB 顶面 `0.65 mm`，线居中时传感器到线中心距离约 `8.35 mm`。2000 A 时：

$$B=\frac{\mu_0 I}{2\pi r}=2\times10^{-7}\frac{2000}{0.00835}\approx47.9\ \text{mT}$$

`DRV5055A4` 在 3.3 V 下灵敏度约 `7.5 mV/mT`，因此 2000 A 时输出变化约 `0.359 V`：

- `HALL_ISENSE`：0 A 约 `1.65 V`，2000 A 约 `2.009 V`，2210 A 约 `2.047 V`；
- 经 `10.0 kΩ/10.0 kΩ` 1/2 衰减后的 `HALL_OC`：0 A 约 `0.825 V`，2000 A 约 `1.005 V`，2210 A 约 `1.023 V`。

`OC_REF` 由 `3V3` 经 `1.00 kΩ/442 Ω` 1% 分压产生：

$$V_{OC\_REF}=3.3\text{ V}\cdot\frac{442\ \Omega}{1.00\text{ k}\Omega+442\ \Omega}\approx1.0115\text{ V}$$

该阈值对应约 `2075 A`，位于 2000 A 工作上限与约 2210 A 短接电流之间。`LM393DGKR` 的输入共模电压为 `0.825–1.024 V`，低于 3.3 V 供电时约 1.8 V 的共模上限。

`HALL_ISENSE` 同时是备选电流测量信号：`0 A ≈ 1.65 V`、`900 A ≈ 1.812 V`、`1400 A ≈ 1.901 V`、`2000 A ≈ 2.009 V`，落在 ESP32-S3 `ATTEN3` 的 0–2.9 V 校准范围内。当前默认 `ISENSE_AMP`（INA240）接 GPIO1/ADC1_CH0；`HALL_ISENSE` 经 `0 Ω/DNI` 作为备选支路，不得与 `ISENSE_AMP` 同时装配到同一 ADC 引脚。若后续 MCU-B 需要把霍尔作为主采样，切换该 0 Ω 选择并按霍尔链路重新标定。

`OC_REF` 的精度由 `3V3`、两颗 1% 电阻和霍尔灵敏度/零点共同决定，不是精密基准；首板必须实测 `HALL_ISENSE`、`OC_REF` 和实际动作电流。若夹具极性使 `HALL_ISENSE` 随正向焊接电流下降，必须交换 `LM393DGKR` 的两个输入或调整夹具朝向，不能沿用本节的极性假设。

## 2.2 比较器与锁存

`LM393DGKR` 的 A 通道用于过流比较：`+IN = OC_REF`，`−IN = HALL_OC`。正常时 `+IN > −IN`，开路集电极输出高阻，经 `10 kΩ` 上拉到 `3V3` 得到 `OC_GOOD=1`；过流时 `−IN > +IN`，输出拉低，`OC_GOOD=0`。`LM393DGKR` 的 GND、VS 去耦回流、分压下臂和 `C_REF` 全部接用户交互板的 `AGND`；`UOC2A/UOC2B` 与 `UOC3` 由 `3V3` 供电，GND 接 `AGND` 并就近放 100 nF 去耦。

`LM393DGKR` 的 B 通道不使用：`2IN+`、`2IN−` 均接 `AGND`，`2OUT` 悬空且不加上拉。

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

清除条件要求 `WELD_PWM_A`、`WELD_PWM_B` 和 `DRIVER_EN_REQ` 均为低，并先确认当前选用的电流测量通道已回零后再发 `FAULT_CLEAR_N` 低脉冲。ESP32 不能直接读取 `OC_GOOD`；若电流未回零（过流仍存在），交叉 NAND 会在清除脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放而过流并未解除。脉冲后由 GPIO42 确认锁存已释放；若仍为低，不得重试或继续焊接。

## 3. 许可逻辑

```text
DRIVER_EN_SAFE = DRIVER_EN_REQ AND OC_GOOD AND OC_LATCH_OK
```

`OC_GOOD` 只表示当前瞬时没有过流，`OC_LATCH_OK` 只表示历史上没有未清除的过流故障；两者都不表示固件当前请求焊接。不能把 `OC_LATCH_OK` 单独接到 `ENA/ENB`：上电时交叉 NAND 可能停在任一稳定态；清除脉冲会自动恢复驱动许可；固件未初始化、处于 SAFE 或 PWM 尚未配置时，锁存器仍可能输出高电平。`DRIVER_EN_REQ` 因此必须是独立的、默认低的显式请求。

`DRIVER_EN_SAFE` 在用户交互板生成后，经板对板连接器送到功率板，同时连接 `UCC27624` U1/U2 的 `ENA/ENB`；四个 EN 引脚各放置 `10 kΩ` 外部下拉到 UCC27624 的本地地 `GND_KELVIN`，保证用户交互板无电、未连接或高阻时关闭。GPIO40 只是本地请求；GPIO41 只有在 MCPWM 已停止、GPIO40 已撤销、状态机确认安全且当前电流测量通道已回零后，才输出低脉冲清除锁存；GPIO42 只观察锁存后的持续低有效故障，不接 comparator 的窄原始脉冲。

板对板连接器只保留 `DRIVER_EN_SAFE` 这一条保护许可跨板；`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON`、`OC_GOOD`、`OC_LATCH_OK` 均在用户交互板本地。功率板不再放置 `LM393DGKR`、`SN74LVC1G00DBVR`、`SN74LVC1G11DCKR` 或 `OC_REF`。

## 4. 延迟与验证

首板必须实测完整路径：

```text
HALL_ISENSE → 1/2 衰减 → LM393DGKR → OC_GOOD → latch/permit → DRIVER_EN_SAFE
→ 板对板连接器 → UCC27624 EN → gate → VDS
```

同时验证：

- 用户交互板未上电、未连接或复位时，功率板 `UCC27624` 四路 EN 由 10 kΩ 下拉保持关闭；
- `HALL_ISENSE` 在 0 A、900 A、1400 A、2000 A、2210 A 下的输出和 `OC_REF` 动作点；
- 夹具极性与外部杂散磁场共模抑制，确认平均网络没有把外部磁场叠加进保护阈值；
- 板对板连接器引入的延迟和噪声不破坏 UCC27624 的过流关断时序。

## 5. 依据

- [TI DRV5055 Datasheet](https://www.ti.com/lit/ds/symlink/drv5055.pdf)
- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
