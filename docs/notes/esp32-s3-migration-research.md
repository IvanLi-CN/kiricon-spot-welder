# ESP32-S3FH4R2 迁移研究：ADC、定时器、保护与 CH224Q PD sink

## 1. 结论摘要

方案 B 采用 `ESP32-S3FH4R2`、外部 MOS driver、外部 comparator/latch/permit 和独立 `CH224Q` PD sink；方案 A 不使用本文的 ESP32-S3 接口。ESP32-S3 的 ADC1、MCPWM、通用定时器和 GPIO Matrix 足以承担测量、波形生成及二级 fault 处理；千安级过流主关断必须由外部 comparator 直接关闭 `UCC27624` 输出，不依赖 ADC、CPU、中断或 RTOS。CH224Q 独立完成 USB Type-C/PD sink 握手，ESP32 只通过 I²C 读取状态并确认 VBUS，不运行 PD policy engine。

**ADC 结论：** 关键高速电流采样固定使用 ADC1；总压、中点、接触、NTC 和背光使用已冻结的 ADC1 慢速通道；VBUS 由 BQ25792 内置 16-bit ADC 经 I²C 读取；方案 B 的 UCC27624 VDD 直接使用 VBUS，由 UVLO 硬件保护，不做软件回读。ADC 只负责测量、记录、能量积分和软件状态判断，不承担过流硬关断。

**定时器与 fault 结论：** MCPWM 负责正常焊接波形，GPIO42 接收外部锁存故障并触发 MCPWM FAULT0 的 OST/force-low。MCPWM 是二级封锁，不能替代外部 comparator 到 UCC27624 EN 的主关断链路。

## 2. 方案 B 当前接口

| 功能 | 当前实现 |
| --- | --- |
| 主控 | `ESP32-S3FH4R2` |
| PD sink | `CH224Q`，I²C `0x22/0x23`，`CFG1=24 kΩ` 默认请求 12 V |
| 高速电流 ADC | GPIO1 / ADC1_CH0，100 kSPS continuous DMA |
| 慢速 ADC | GPIO2/4/5/6/7 |
| 充电器状态 | 通过 I²C 轮询 BQ25792 状态/`FLAG`；BQ25792 `INT#` 不连接 |
| 共用 I²C | GPIO17 SDA、GPIO18 SCL |
| 焊接波形 | GPIO39 `WELD_PWM_A`、GPIO15 `WELD_PWM_B` |
| driver 请求 | GPIO40 `DRIVER_EN_REQ` |
| fault 清除 | GPIO41 `FAULT_CLEAR_N` |
| 锁存 fault | GPIO42 `OC_FAULT_MON` + MCPWM FAULT0 |
| 外部 driver | `UCC27624DGN`（双通道，A/B 两组，每通道驱动两只并联 MOSFET） |
| 过流链路 | `LM393DGKR` → `SN74LVC1G00DBVR` ×2 / `SN74LVC1G11DCKR` |
| 栅极电源 | 方案 B：`UCC27624` VDD 直接使用 `VBUS`（12 V 标称 / 5 V 兼容），不增加独立转换器 |

封装脚和复位安全态只以 [mcu-b.md](../design/mcu-b.md) 为准。

## 3. ADC 边界

ESP32-S3 的 ADC1 用于关键连续 DMA 和所有已冻结的模拟量通道；ADC2 不用于关键连续 DMA。100 kSPS 是转换吞吐上限，不意味着每个通道都获得 100 kSPS，因此电流通道必须独占高速采样窗口，其余通道按较低频率调度。

ADC 输入必须按衰减档、输入 RC、源阻抗和外部去耦完成板级校准。Wi-Fi/BLE 的 RF 和电源噪声必须通过关闭、接收、发射和焊接四种状态分别测量。ADC threshold monitor 或 DMA 中断只能用于诊断和软件联锁，不能取代外部快速 comparator。

## 4. MCPWM 与硬件 fault

MCPWM timer/operator 产生预焊、间隔和主焊波形；普通通用 timer alarm 只用于倒计时、冷却、超时和慢速调度。GPIO42 的锁存故障接入 MCPWM FAULT0，配置为 active-low、one-shot trip 和 A/B force-low。故障必须在 comparator 恢复、波形停止、driver 请求撤销并完成明确清除流程后才能复位。

MCPWM fault 输入经过 GPIO Matrix 同步，不能把任意窄 comparator 脉冲视为必然可捕获；外部 SR latch 保持故障电平，并由 comparator 直接撤销 `DRIVER_EN_SAFE`。必须实测 comparator、latch、EN、gate 和 VDS 的最坏总延迟。

## 5. 外部保护链路

```text
DRV5055A4 夹具 → H1_OUT/H2_OUT → 用户交互板 1.00 kΩ/1.00 kΩ 平均 → HALL_ISENSE
HALL_ISENSE → 100 kΩ/100 kΩ → HALL_OC → LM393DGKR A −IN（用户交互板）
3V3 → 1.00 kΩ 上臂 / (392 Ω + RV_OC 100 Ω trim；标称 50 Ω → 442 Ω) → OC_REF → LM393DGKR A +IN
3V3 → 8.45 kΩ / 1.50 kΩ → HALL_LOW_REF → LM393DGKR B −IN；HALL_OC → LM393DGKR B +IN
LM393DGKR A/B 输出并接 + 10 kΩ 上拉 → OC_GOOD ─┬→ UOC2A/UOC2B 交叉 NAND → OC_LATCH_OK
                                                   │            ↑ GPIO41 FAULT_CLEAR_N
                                                   └→ UOC3 SN74LVC1G11DCKR → DRIVER_EN_SAFE → 板对板 → 功率板 UCC27624 EN
                         ↑ GPIO40 DRIVER_EN_REQ
                         ↑ OC_LATCH_OK
OC_LATCH_OK (= OC_FAULT_MON) → GPIO42 / MCPWM FAULT0
INA240A1 → ISENSE_AMP → 板对板 → 用户交互板 ESP32 GPIO1/ADC1_CH0（主测量）
```

`DRV5055A4` 由夹具线束的 `3V3` 供电，不能接 `5V`；5 V 下 `VQ=2.5 V`，会使 `HALL_OC` 在 0 A 时超过 `OC_REF`，造成常报过流。`LM393DGKR` 使用 3V3 供电、开路集电极输出和 10 kΩ 上拉；`HALL_ISENSE` 经 100 kΩ/100 kΩ 衰减后送入 A 通道 `−IN`，`OC_REF` 由 `3V3` 经 1.00 kΩ 上臂和 `392 Ω + RV_OC 100 Ω` trim 下臂分压（标称 `RV_OC≈50 Ω`，下臂 442 Ω）送入 A 通道 `+IN`；B 通道用 `HALL_LOW_REF` 检测夹具未连接/低电平失效，A/B 输出并接形成 `OC_GOOD`。保护器件位于用户交互板，`DRIVER_EN_SAFE` 经板对板到功率板 UCC27624 EN。UCC27624 的 EN、输入和栅极回路必须有外部安全默认态、UVLO、下拉、独立栅极电阻、栅源钳位和 Kelvin 回流。ESP32 GPIO 只输出 3.3 V 逻辑 PWM/请求，不直接连接 MOSFET 高压栅极。

## 6. CH224Q 分工

CH224Q 负责 Type-C attach/orientation 检测、PD3.2 协议握手、默认 12 V 请求和内置 VBUS OVP；ESP32 通过 I²C 读取 CH224Q 状态、当前档位、最大电流和 SRCCAP，并通过 BQ25792 VBUS ADC 确认实际 VBUS 和充电许可。CH224Q 不是 load switch，也不是充电功率控制器；VBUS 仍需 `TPS259470ARPWR` eFuse、`D16` TVS 和 BQ25792 电源路径。

## 7. 验收要求

- ADC1 GPIO1 continuous DMA 连续采集无丢点，完成零点/中点/满量程校准。
- MCPWM 预焊、间隔和主焊波形不重复，正常终止不依赖每段 ISR。
- 注入过流阶跃时，`DRIVER_EN_SAFE` 由外部链路直接关闭，CPU 不在主关断闭环中。
- 同屏测量 comparator、fault、EN、gate、VGS、VDS，给出最坏 fault-to-gate-low 和 VDS-safe 时间。
- 完成 CH224Q 5/9/12 V 握手、默认 12 V、detach、Hard Reset、brownout 和充电许可验证。
- 完成 GPIO、memory-reserved pins、strapping、USB Serial/JTAG（GPIO19/20）和封装脚无冲突核对。

## 8. 依据

- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)
- [CH224Q Datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20250227/6D68A1393FFD6E9F0B2393231A5DDBA5.pdf)
- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
