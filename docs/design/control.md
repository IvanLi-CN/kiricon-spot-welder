# 控制与状态机

本文记录方案 B 的控制职责、冻结 GPIO 和充电控制边界。方案 A 的控制器边界见 [方案 A MCU 设计](mcu-a.md)；接触检测与自动触发见 [trigger-and-interlock.md](trigger-and-interlock.md)，过压保护见 [balancing-and-ovp.md](balancing-and-ovp.md)，方案 B 的完整引脚见 [mcu-b.md](mcu-b.md)。

## 1. MCU 职责

方案 B 的 ESP32-S3 负责：

- 读取五向摇杆 GPIO10/16/43/44/47、GPIO5 接触检测、GPIO2/4 电容总压/中点、GPIO6 NTC、GPIO7 背光和 GPIO1 电流波形（默认 INA240，备选 `HALL_ISENSE`）；
- 管理 SAFE/AUTO 状态、充电请求、CH224Q 状态读取、显示和日志；
- 通过 I²C 每 50 ms 轮询 BQ25792 状态和 `FLAG` 寄存器，不使用 `INT#` 中断；
- 通过 I²C 读取 CH224Q 的 PD 握手/档位状态，并通过 BQ25792 VBUS ADC 确认实际 VBUS 后交给硬件许可链路；CH224Q 独立完成 USB PD sink 握手，ESP32 不运行 PD policy engine；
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

GPIO17/18 通过共用 I²C 管理 BQ25792 和 CH224Q；BQ25792 `INT#`（pin 21）不连接，GPIO13 不分配。固件每 50 ms 经 I²C 轮询 BQ25792 状态和 `FLAG` 寄存器（`FLAG` 读取后清零），不依赖约 256 µs 的中断脉冲。CH224Q 由 `CFG1=24 kΩ` 默认请求 12 V，并独立完成 Type-C attach、PD 握手、detach 和 Hard Reset；ESP32 通过 I²C 读取 CH224Q 状态/电流能力，通过 BQ25792 VBUS ADC 确认实际 VBUS ≤12 V，正常后才允许配置充电。CH224Q 的 `PG` 当前未连接，不作为中断源。

GPIO14 产生单一 `CHARGE_REQ` 请求，经 74LVC08 与 `CELLS_OK` 相与形成 `CHARGE_OK`，再由两个缓冲输出分别驱动 TPS2553 EN 和 `BQ_CE_DRV`；`BQ_CE_DRV` 送 BQ25792 本地 HIZ 逻辑转换（见 [charging.md](charging.md) §8.2）控制 `CHG_ILIM_HIZ`，BQ25792 CE 直接接地；GPIO15 用作 `WELD_PWM_B`。任意单体报警、复位或逻辑电源失电状态都必须关闭充电。

## 4. 过流与驱动边界

过流保护的完整拓扑、许可逻辑和清除条件见 [过流保护设计](overcurrent-protection.md)。本节只定义方案 B 的控制边界：焊笔线夹具 `DRV5055A4` 经 `H1_OUT/H2_OUT` 接用户交互板，用户交互板本地硬件（`LM393DGKR` → 锁存/permit）负责主过流关断，`DRIVER_EN_SAFE` 经板对板连接器送到功率板 `UCC27624 EN`；ESP32 只发出 `DRIVER_EN_REQ`、`FAULT_CLEAR_N` 和两路 PWM，并读取 `OC_FAULT_MON`；MCPWM `FAULT0` 只做二级封锁、故障记录和诊断，不能替代 `DRIVER_EN_SAFE` 主关断。

## 5. 控制电源

ESP32、显示和模拟采样使用 `3V3`；CH224Q 的 `VHV/VBUS` 使用 `VBUS`，其 I²C 上拉到 `3V3`；方案 B 的 `UCC27624` VDD 直接使用 `VBUS`（12 V 标称 / 5 V 兼容）。控制电源与点焊功率回路分区，并由外部默认偏置保证 ESP32 上电、复位、brownout、下载期间 driver 关闭。

## 6. 保护状态显示

屏幕继续显示电容组总压、两节计算电压、充电状态、硬件许可状态、CH224Q 握手/档位、driver/fault 锁存状态和最近一次单体故障来源。方案 B 的 `PACK_V_SENSE`、`MID_V_SENSE`、电流波形、NTC 固定通道和全部 GPIO 见 [mcu-b.md](mcu-b.md)。
