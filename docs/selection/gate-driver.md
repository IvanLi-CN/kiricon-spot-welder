# 外部栅极驱动器选型

本文只适用于方案 B；方案 A/C 不装配 `UCC27624DGN`，栅极驱动见 [mcu-a.md](../design/mcu-a.md) 3.8 节。

## 1. 选定器件

**选定 `UCC27624DGN` ×2**，每颗双通道低边 MOSFET driver，共四路独立输出，对应 Q1–Q4。器件采用 VSSOP-8 PowerPAD 封装，VDD 由独立 `GATE_VCC = 10 V` 供电。

TI 数据手册（SLUSE44E）给出的关键参数：VDD 工作范围 4.5–26 V、5 A typ source/sink peak、输入和 enable 为 TTL-compatible、UVLO、典型 17 ns propagation delay。每个通道有独立 `ENx`；`ENx` 内部约 200 kΩ 上拉，悬空时默认使能，因此本设计必须使用外部下拉和 `DRIVER_EN_SAFE` 硬件许可，不得悬空。

原理图料号：

| 位号 | 料号 | 通道 | 负载 |
| --- | --- | --- | --- |
| U1 | `UCC27624DGN` | INA → OUTA，INB → OUTB | Q1、Q2 |
| U2 | `UCC27624DGN` | INA → OUTA，INB → OUTB | Q3、Q4 |

## 2. 连接与极性

| 信号 | U1/U2 引脚 | 说明 |
| --- | --- | --- |
| `GATE_VCC` | pin 6 VDD | 10 V 独立 driver supply |
| `DRIVER_EN_SAFE` | pin 1 ENA、pin 8 ENB | 两颗四路共用，active-high |
| `WELD_PWM_A` | U1 pin 2 INA、pin 4 INB | ESP32 GPIO39，驱动 Q1/Q2；UCC 输入外接 10 kΩ 下拉 |
| `WELD_PWM_B` | U2 pin 2 INA、pin 4 INB | ESP32 GPIO15，驱动 Q3/Q4；UCC 输入外接 10 kΩ 下拉 |
| `Qx_GATE` | pin 7 OUTA、pin 5 OUTB | 每路独立 Rg 后到一只 HYG006 |
| GND | pin 3 | driver 功率地，Kelvin 回流 |
| PowerPAD | 底部 | 按 TI layout 连接大面积 GND |

U1 的 INA/INB 并接 `WELD_PWM_A`（Q1/Q2），U2 的 INA/INB 并接 `WELD_PWM_B`（Q3/Q4）；支持 A/B 两组独立控制和四路联动控制。ESP32-S3 使用 MCPWM/GPIO Matrix 同步两路输出，联动模式由同一 MCPWM 时间基准生成，不依赖软件翻转；当前引脚预算仅支持两组，四只 MOSFET 逐只独立需再释放两个安全 GPIO。

每个 `ENx` 放置 10 kΩ 外部下拉；`DRIVER_EN_SAFE` 放置 1 kΩ 串联/可选 RC，避免 latch 输出在上电瞬间驱动异常。UCC27624 的 INA/INB 自带下拉，但 `WELD_PWM_A/B` 网络仍在 ESP32 端和 driver 端保持明确关闭态，driver 端各加 10 kΩ 外部下拉。

## 3. 外部安全许可

```text
GPIO40 DRIVER_EN_REQ ────────────────┐
LM393DGKR OC_GOOD ───────────────────┼─ SN74LVC1G11DCKR 3输入AND ─ DRIVER_EN_SAFE
OC_LATCH_OK (SN74LVC1G00DBVR ×2) ────┘
```

只有 `DRIVER_EN_REQ=1`、`OC_GOOD=1` 且 `OC_LATCH_OK=1` 时，`DRIVER_EN_SAFE=1`。`LM393DGKR` 直接使 `OC_GOOD=0`，同时 SR latch 锁定 `OC_LATCH_OK=0`；因此 CPU、MCPWM 和 FreeRTOS 都不在主关断闭环中。

`UCC27624` 的 EN 内部上拉不能满足安全默认态。外部下拉必须在 ESP32 无电、GPIO 未初始化、brownout、下载和 latch 输出高阻时保持 `DRIVER_EN_SAFE=0`。UCC27624 VDD 低于 UVLO 时输出由内部强下拉保持低。

## 4. 栅极负载与驱动能力

4 只 HYG006N04LS1TA 的总栅极电荷约 $4×230\text{ nC}=920\text{ nC}$，但每颗 UCC27624 通道只驱动一只 MOSFET，因此单通道负载为约 230 nC。每只 MOS 保留独立 2.2 Ω 栅极电阻、10 kΩ 栅源下拉和 18 V 钳位。

5 A 峰值驱动能力远高于单只 MOSFET 的短脉冲栅极电流需求，但实际上升/下降时间由 `Qg`、driver 输出阻抗、2.2 Ω 外部电阻、内部 3.2 Ω 栅阻、走线电感和 Miller 平台共同决定，必须在首板实测。不要将四管 gate 并到一个 driver 通道。

## 5. GATE_VCC

`GATE_VCC` 目标 10 V，必须具备：

- 10 V 稳压；
- 至少 1 µF + 100 nF 紧贴每颗 UCC27624 VDD/GND；
- 负载阶跃时不低于 UCC27624 UVLO；
- 与 ESP32 3V3 分开供电和回流；
- 上电默认不产生有效 `DRIVER_EN_SAFE`。

10 V gate supply 不从 ESP32 GPIO、3V3 regulator 或焊接储能母排直接取电。具体 supply 器件见 [GATE_VCC 选型](gate-supply.md) 与 [栅极驱动设计](../design/gate-drive.md)。

## 6. 过流主关断

```text
INA240A1 → OC_SENSE（1/2 分压）→ LM393DGKR → SN74LVC1G11DCKR permit → UCC27624 ENA/ENB
                                      └→ SN74LVC1G00DBVR ×2 SR latch → ESP32 GPIO42 / MCPWM FAULT0
```

UCC27624 的 EN 关断传播延迟、`LM393DGKR` comparator 延迟（约 1.3 µs）、latch 延迟、driver gate discharge 和 MOSFET VDS safe 时间必须同屏测量。MCPWM `FAULT0` 只负责二级 force-low 和状态锁存，不替代 `DRIVER_EN_SAFE` 主关断。

## 7. 验证

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 逻辑门限 | 3.3 V/温度范围测试 | IN/EN 满足 UCC27624 VIH/VIL |
| 默认关闭 | ESP32 无电、复位、下载、brownout | 四路 gate 低，`DRIVER_EN_SAFE=0` |
| 栅极波形 | 单发/连续发测 Q1–Q4 VGS | 无超过 ±20 V 振铃，四路一致 |
| A/B 两路 PWM | 示波器测 `WELD_PWM_A/B` 与门极，联动/独立模式 | 联动两路同相同步，独立互不影响，复位均低 |
| 过流关断 | 注入 comparator 阶跃 | ENA/ENB 低，gate 关闭，不依赖 CPU |
| 总关断时间 | 同屏测 comparator、OC_LATCH、EN、gate、VDS | 得到最坏时间并满足 SOA |
| GATE_VCC | 连续点焊测 10 V 轨 | 不触发 UVLO |
| 四管均流 | 每只源极 Kelvin 测量 | 最大/最小电流比 <1.5 |

## 8. 官方依据

- [TI UCC27624 Datasheet SLUSE44E](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
- [MOSFET 选型](mosfet.md)
- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
- [栅极驱动设计](../design/gate-drive.md)
