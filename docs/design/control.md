# 控制与状态机

本文记录方案 B 的控制职责、冻结 GPIO 和充电控制边界。方案 A 的控制器边界见 [方案 A MCU 设计](mcu-a.md)；接触检测与自动触发见 [trigger-and-interlock.md](trigger-and-interlock.md)，过压保护见 [balancing-and-ovp.md](balancing-and-ovp.md)，方案 B 的完整引脚见 [mcu-b.md](mcu-b.md)。

## 1. MCU 职责

方案 B 的 ESP32-S3 负责：

- 读取五向摇杆 GPIO10/16/43/44/47、GPIO5 接触检测、GPIO2/4 电容总压/中点、GPIO6 NTC、GPIO7 背光和 GPIO1 电流波形；
- 管理 SAFE/AUTO 状态、充电请求、PD policy、显示和日志；
- 通过 FUSB302B 完成 USB PD 协商，并把结果交给 BQ25792/硬件许可链路；
- 通过 GPIO39/GPIO15 的两路 MCPWM（`WELD_PWM_A/B`）产生预焊、间隔和主焊命令；
- 记录 GPIO42 锁存 fault、driver fault 和单体过压报警。

方案 B 的 ESP32-S3 不负责：

- 单体过压的最终切断；
- 千安级过流主关断；
- 在硬件许可或 driver shutdown 为低时强行允许充电/焊接；
- 用 ADC、CPU 中断或 FreeRTOS 任务替代外部 comparator 的安全动作。

## 2. 触发与脉冲

点焊触发继续使用 GPIO5 接触检测、稳定去抖和倒计时，不设脚踏与笔上按钮。GPIO39/GPIO15 的 `WELD_PWM_A/B` 负责正常焊接波形，联动模式使用同一 MCPWM 时间基准、独立模式可分别配置；GPIO40 只提供 `DRIVER_EN_REQ`。完整单次波形必须由硬件事件完成，不能把普通 timer ISR 作为最终脉宽限制。

## 3. 充电与 PD

GPIO17/18 通过共用 I²C 管理 BQ25792 和 FUSB302B，GPIO13 接 FUSB302B `INT_N`。PD policy engine 负责读取能力、选择 PDO、处理 Accept/Reject/Wait/PS_RDY、detach、超时和 Hard Reset；GPIO9 VBUS 采样正常后才允许配置充电。

GPIO14 产生单一 `CHARGE_REQ` 请求，经 74LVC08 与 `CELLS_OK` 相与形成 `CHARGE_OK`，再由两个缓冲输出分别驱动 TPS2553 EN 和 BQ25792 CE 接口级（CE 低有效，需反相）；GPIO15 用作 `WELD_PWM_B`。任意单体报警、复位或逻辑电源失电状态都必须关闭充电。

## 4. 过流与驱动边界

```text
功率 PCB（本地快速保护闭环）
WELD_DRAIN/GND_PWR Kelvin → 对称 1/2 输入分压 → INA240A1
INA240A1 OUT（功率板） ──┬→ OC_SENSE → 1/2 → LM393 → OC_GOOD → SN74LVC1G11 → DRIVER_EN_SAFE → UCC27624 EN

                         ├→ SN74LVC1G00DBVR ×2 交叉 NAND latch → OC_FAULT_MON ──板对板──→ ESP32 GPIO42 / MCPWM FAULT0
                         └→ ISENSE_AMP ──板对板──→ ESP32 GPIO1 / ADC1_CH0

MCU PCB ──板对板──→ 功率 PCB：GPIO39 WELD_PWM_A、GPIO15 WELD_PWM_B、GPIO40 DRIVER_EN_REQ、GPIO41 FAULT_CLEAR_N
```

MCPWM fault 用于二级封锁、故障锁存和诊断；`DRIVER_EN_SAFE` 是不依赖 CPU 的主许可。故障发生后只有波形关闭、driver request 撤销、明确人工确认流程且 comparator 已恢复（`OC_GOOD=1`）时才允许发出清除脉冲；`OC_GOOD=0` 时不得发清除脉冲，交叉 NAND 会在脉冲期间拉高 `FAULT_Q_N`，使 `OC_FAULT_MON` 出现瞬态误释放。清除后读取 `OC_FAULT_MON` 确认锁存已释放，固件不得自动继续焊接。

## 5. 控制电源

ESP32、FUSB302B、显示和模拟采样使用 `3V3`；UCC27624 使用独立 10 V `GATE_VCC`。控制电源与点焊功率回路分区，并由外部默认偏置保证 ESP32 上电、复位、brownout、下载期间 driver 关闭。

## 6. 保护状态显示

屏幕继续显示电容组总压、两节计算电压、充电状态、硬件许可状态、PD 档位、driver/fault 锁存状态和最近一次单体故障来源。方案 B 的 `PACK_V`、`MID_V`、电流波形、NTC 固定通道和全部 GPIO 见 [mcu-b.md](mcu-b.md)。
