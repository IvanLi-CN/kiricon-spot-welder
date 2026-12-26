# 方案 B：ESP32-S3FH4R2 MCU 设计

本文只适用于方案 B：`ESP32-S3FH4R2` 位于用户交互板，用户交互板同时承担显示、五向摇杆、蜂鸣器、I²C、ADC、焊接控制和过流保护；功率板放置 `UCC27624DGN`、`CH224Q`、INA240 主电流采样和电压采样。方案 A 使用 `CH32M030K8U7 + ESP32-C3`，见 [方案 A MCU 设计](mcu-a.md)。

## 1. 板卡与职责

| 板卡 | 器件 | 职责 |
| --- | --- | --- |
| 用户交互板 | `ESP32-S3FH4R2`、`H1_OUT/H2_OUT` 接口、`LM393DGKR`、`SN74LVC1G00DBVR` ×2、`SN74LVC1G11DCKR` | 五向摇杆、SPI 屏幕、蜂鸣器、I²C 主机、ADC、CH224Q 状态读取、状态机、焊接控制和过流保护 |
| 功率板 | `UCC27624DGN`、`CH224Q`、`INA240A1` | PD sink、功率侧主电流采样、栅极驱动和功率回路 |
| 板间连接 | 排线/板间连接器 | 传输控制逻辑、I²C、模拟测量、`DRIVER_EN_SAFE`、3V3 和回流地 |

ESP32-S3 的 GPIO 只产生请求和测量信号。千安级过流主关断由焊笔线夹具上的 `DRV5055A4` 经 `H1_OUT/H2_OUT` 送入用户交互板，再由用户交互板上的 `LM393DGKR → fault latch/permit` 完成；`DRIVER_EN_SAFE` 经板对板连接器送到功率板 `UCC27624 EN`。主关断不经过 ADC、CPU、I²C 或 RTOS，但经过板对板连接器。

## 2. ESP32-S3 职责

ESP32-S3 负责：

- 扫描五向摇杆并驱动 SPI 屏幕、蜂鸣器和状态指示；
- 通过板间 I²C 管理 `BQ25792` 和功率板上的 `CH224Q`，读取 CH224Q 的握手状态、档位和电流能力；
- 通过 I²C 每 50 ms 轮询 BQ25792 状态和 `FLAG` 寄存器（不使用 `INT#`）；CH224Q 独立完成 USB-PD sink 握手，ESP32 不运行 PD policy engine；
- 读取板间传来的 `ISENSE_AMP`、电容电压、接触、温度；通过 I²C 读取 BQ25792 的 VBUS ADC；`H1_OUT/H2_OUT` 从焊笔线夹具接入用户交互板并平均为 `HALL_ISENSE`，作为备选测量；
- 运行 SAFE、CHECK、AUTO、DEBOUNCE、COUNTDOWN、FIRING、COOLDOWN 和 FAULT 状态机；
- 通过 MCPWM 产生预焊、间隔和主焊波形请求；
- 产生 `CHARGE_REQ`、`DRIVER_EN_REQ` 和 `FAULT_CLEAR_N`（后两者为用户交互板本地保护链路信号）；
- 读取用户交互板本地的 `OC_FAULT_MON` 与单体过压身份，记录和显示故障；
- 保存参数、ADC/INA240 校准系数、Hall 备选通道校准系数、等效 `Rds(on)`、电容容量和故障计数。

ESP32-S3 不负责单体过压最终切断或千安级过流主关断；过流主关断由用户交互板上的硬件链路完成，软件检测只用于联锁、测量、记录和显示。

## 3. 引脚分配

### 3.1 冻结决定

方案 B 保留 `USB Serial/JTAG` 作为主调试与恢复接口，因此 GPIO19/GPIO20 保留给 USB D−/D+；GPIO15、GPIO39–GPIO42 释放给功率控制。GPIO0、GPIO3、GPIO45、GPIO46 不分配给功能电路。GPIO26–GPIO32 不得复用，它们由 FH4R2 片内 Flash/PSRAM 使用。GPIO43/GPIO44 作为五向摇杆左右输入，方案 B 不引出 UART0。

这是 `ESP32-S3FH4R2` QFN56 的正式 pin table。封装脚号来自 Espressif ESP32-S3 Series Datasheet v2.2 Table 2-1；数字外设使用 GPIO Matrix。`GPIO15` 未连接 32.768 kHz 晶振，改作 `WELD_PWM_B`；`GPIO16` 作为五向摇杆下输入。

### 3.2 完整 pin table

| GPIO | 封装脚 | 网络 | 方向/外设 | 复位安全策略 |
| ---: | ---: | --- | --- | --- |
| 0 | 5 | `NC_STRAP0` | 不分配 | 不接外部电路 |
| 1 | 6 | `ISENSE_AMP` | ADC1_CH0，100 kSPS continuous DMA；默认 INA240，`HALL_ISENSE` 经 0 Ω/DNI 备选 | 模拟输入，无外部上拉 |
| 2 | 7 | `PACK_V_SENSE` | ADC1_CH1，低速 | 模拟输入，无外部上拉 |
| 3 | 8 | `NC_STRAP3` | 不分配 | 不接分压器，避免影响 boot strap |
| 4 | 9 | `MID_V_SENSE` | ADC1_CH3，低速 | 模拟输入，无外部上拉 |
| 5 | 10 | `ESP32_CONTACT_SENSE` | ADC1_CH4，1 ms 轮询 | 模拟输入，无外部上拉 |
| 6 | 11 | `NTC_SENSE` | ADC1_CH5，低速 | 模拟输入，无外部上拉 |
| 7 | 12 | `BL_ISENSE` | ADC1_CH6，低速 | 模拟输入，无外部上拉 |
| 8 | 13 | `NC` | 不分配 | 原 `GATE_VCC_SENSE` 已移除；方案 B 的 UCC27624 VDD 直接使用 VBUS，由 UVLO 硬件保护，无软件回读 |
| 9 | 14 | `NC` | 不分配 | 原 `VBUS_SENSE` 已移除；VBUS 由 BQ25792 ADC 经 I²C 读取，CH224Q 状态也经 I²C 读取 |
| 10 | 15 | `JOY_UP_N` | GPIO 输入，低有效 | 10 kΩ 外部上拉 |
| 11 | 16 | `CELL1_OV_N` | ADC2_CH0 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 12 | 17 | `CELL2_OV_N` | ADC2_CH1 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 13 | 18 | `NC` | 不分配 | 原中断输入已移除；BQ25792 `INT#` 不连接，固件通过 I²C 轮询状态/`FLAG` |
| 14 | 19 | `CHARGE_REQ` | GPIO 输出，高有效请求 | 10 kΩ 外部下拉；复位不请求 |
| 15 | 21 | `WELD_PWM_B` | MCPWM 输出，UCC27624 INB（B 组 Q3/Q4） | UCC 输入内部 120 kΩ 下拉；GPIO15 复位为高阻，无外部下拉要求 |
| 16 | 22 | `JOY_DOWN_N` | GPIO 输入，低有效；RTC GPIO | 10 kΩ 外部上拉 |
| 17 | 23 | `I2C_SDA` | I²C SDA，共 BQ25792/CH224Q | 4.7 kΩ 上拉至 3V3 |
| 18 | 24 | `I2C_SCL` | I²C SCL，共 BQ25792/CH224Q | 4.7 kΩ 上拉至 3V3 |
| 19 | 25 | `USB_DM` | USB Serial/JTAG D− | 保留，不作普通 GPIO |
| 20 | 26 | `USB_DP` | USB Serial/JTAG D+ | 保留，不作普通 GPIO |
| 21 | 27 | `BUZZER` | LEDC/PWM 输出 | 外部晶体管下拉，复位关闭 |
| 26 | 28 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 27 | 30 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 28 | 31 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 29 | 32 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 30 | 33 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 31 | 34 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 32 | 35 | `IN_PACKAGE_MEMORY` | FH4R2 Flash/PSRAM | 禁止复用，不接外部电路 |
| 33 | 38 | `LCD_MOSI` | SPI2 MOSI，经 GPIO Matrix | 复位保持低电平 |
| 34 | 39 | `LCD_SCK` | SPI2 SCK，经 GPIO Matrix | 复位保持低电平 |
| 35 | 40 | `LCD_CS_N` | SPI2 CS，低有效 | 10 kΩ 外部上拉 |
| 36 | 41 | `LCD_DC` | GPIO 输出 | 10 kΩ 下拉，复位为命令态 |
| 37 | 42 | `LCD_RST_N` | GPIO 输出，低有效 | 10 kΩ 外部上拉 |
| 38 | 43 | `LCD_BL_PWM` | LEDC/PWM 输出 | 背光 MOS gate 外部下拉 |
| 39 | 44 | `WELD_PWM_A` | MCPWM 输出，UCC27624 INA（A 组 Q1/Q2） | UCC 输入内部 120 kΩ 下拉；GPIO39/MTCK 复位默认弱上拉，driver 由 EN 下拉关闭；无外部下拉要求 |
| 40 | 45 | `DRIVER_EN_REQ` | GPIO 输出，高有效请求，接用户交互板本地 permit | 10 kΩ 外部下拉 |
| 41 | 47 | `FAULT_CLEAR_N` | GPIO 输出，低脉冲清除用户交互板本地锁存 | 10 kΩ 外部上拉；默认不清除 |
| 42 | 48 | `OC_FAULT_MON` | GPIO 输入 + MCPWM `FAULT0`，读用户交互板本地锁存 | 外部锁存输出，10 kΩ 上拉；低表示故障 |
| 43 | 49 | `JOY_LEFT_N` | GPIO 输入，低有效 | 10 kΩ 上拉；1 kΩ 串联，避免复位 UART0 默认电平冲突 |
| 44 | 50 | `JOY_RIGHT_N` | GPIO 输入，低有效 | 10 kΩ 上拉；1 kΩ 串联，避免复位 UART0 默认电平冲突 |
| 45 | 51 | `NC_STRAP45` | 不分配 | 不接外部电路 |
| 46 | 52 | `NC_STRAP46` | 不分配 | 不接外部电路 |
| 47 | 37 | `JOY_CENTER_N` | GPIO 输入，低有效 | 10 kΩ 外部上拉 |
| 48 | 36 | `LED_STATUS` | GPIO 输出 | 1 kΩ 串联 LED，复位关闭 |

> GPIO26–GPIO32 的封装脚号不是连续的逻辑 GPIO 编号：GPIO26 对应 pin 28，GPIO27/28/29/30/31/32 分别对应 pin 30/31/32/33/34/35；pin 29 是 `VDD_SPI` 电源脚。上表故意将电源脚 pin 29 排除在 GPIO 脚号列表之外。

### 3.3 五向摇杆

五个方向使用五个独立数字 GPIO，不使用 ADC 电阻梯形网络，也不使用矩阵扫描：

| 方向 | GPIO | 封装脚 | 偏置 |
| --- | ---: | ---: | --- |
| 上 | GPIO10 | 15 | 10 kΩ 上拉，按下为低 |
| 下 | GPIO16 | 22 | 10 kΩ 上拉，按下为低 |
| 左 | GPIO43 | 49 | 10 kΩ 上拉，1 kΩ 串联 |
| 右 | GPIO44 | 50 | 10 kΩ 上拉，1 kΩ 串联 |
| 中键 | GPIO47 | 37 | 10 kΩ 上拉，按下为低 |

GPIO10、16、43、44、47 均不是启动绑带脚；GPIO0/3/45/46 保持不接功能电路。GPIO43/44 在复位期间为 UART0 默认电平，1 kΩ 串联电阻限制按键灌流；方案 B 不引出 UART0，调试与下载使用 GPIO19/20 的 USB Serial/JTAG。

状态指示使用单只 `LED_STATUS`（GPIO48）和屏幕；不保留旧的双色 LED 定义。

### 3.4 功率控制接口

| GPIO | 网络 | 连接 |
| ---: | --- | --- |
| 39 | `WELD_PWM_A` | UCC27624 INA，驱动 OUTA→Q1/Q2 |
| 15 | `WELD_PWM_B` | UCC27624 INB，驱动 OUTB→Q3/Q4 |
| 40 | `DRIVER_EN_REQ` | 用户交互板本地过流保护许可链 |
| 41 | `FAULT_CLEAR_N` | 用户交互板本地过流保护锁存清除 |
| 42 | `OC_FAULT_MON` | 用户交互板本地过流保护锁存状态，接 MCPWM `FAULT0` |

`WELD_PWM_A/B` 为两路独立 MCPWM 输出；联动模式下两路由同一 MCPWM timer/operator 事件配置为相同波形，独立模式下可分别设置脉冲。当前引脚预算只支持 A/B 两组独立，不是四只 MOSFET 逐只独立。

过流保护拓扑、锁存和许可逻辑见 [过流保护设计](overcurrent-protection.md)。ESP32 只发出 `DRIVER_EN_REQ`、`FAULT_CLEAR_N` 和两路 PWM，并读取 `OC_FAULT_MON`；`LM393DGKR`、锁存器与 permit 均在用户交互板本地，生成的 `DRIVER_EN_SAFE` 经板对板连接器送到功率板 `UCC27624 EN`。

### 3.5 ADC 预算

关键高速通道只使用 ADC1：`ISENSE_AMP` 默认独占 100 kSPS continuous DMA；`HALL_ISENSE` 作为备选通过 0 Ω/DNI 接到同一 GPIO1/ADC1_CH0，不能与 `ISENSE_AMP` 同时装配。0 Ω/DNI 只切换 ADC 支路，不改变 Hall 传感器和保护支路始终装配。其他 ADC1 通道按低速 pattern 采样。ADC2 只用于两路报警的可选数字/低速读取，不用于关键连续 DMA。GPIO3 不再作为 `MID_V_SENSE`，避免启动绑带与分压网络耦合。

### 3.6 启动与调试约束

- GPIO0、GPIO3、GPIO45、GPIO46 不接功能电路，启动绑带不受外部网络影响。
- GPIO19/20 作为 USB Serial/JTAG 主恢复路径；GPIO39–42 的 JTAG 复用由固件释放后用于功率控制。
- 方案 B 不引出 UART0；GPIO43/44 用于摇杆左右，不再作为下载或日志接口。
- UCC27624 的 ENA/ENB 内部上拉不能作为安全默认态；`DRIVER_EN_SAFE` 必须有外部下拉，且 UCC27624 VDD UVLO 时输出保持低。
- GPIO40 只是请求；用户交互板上的 `SN74LVC1G11DCKR` 对 `DRIVER_EN_REQ`、`OC_GOOD`、`OC_LATCH_OK` 做三输入与逻辑，生成的 `DRIVER_EN_SAFE` 经板对板送到功率板 `UCC27624 EN`。

## 4. ADC 与波形边界

`ISENSE_AMP` 默认独占 ADC1 continuous DMA，焊接窗口内以 100 kSPS 采集；`HALL_ISENSE` 经 0 Ω/DNI 作为同一 ADC 通道的备选输入，0 Ω/DNI ADC 支路默认不装配；Hall 传感器及其保护支路始终装配。其他 ADC1 通道采用低速 pattern，不得改变高速电流通道的 DMA 配置。采样只用于电流/能量计算、状态联锁和诊断；用户交互板上的 Hall comparator/latch 仍是过流主关断。

GPIO39/GPIO15 的 `WELD_PWM_A/B` 使用 MCPWM 硬件 timer/operator/event 产生单次波形；联动模式下两路使用同一 MCPWM 时间基准并配置相同动作，独立模式下可分别配置；预焊、间隔和主焊段不得依赖普通任务延时、软件忙等或 GPIO 翻转。GPIO40 只是 `DRIVER_EN_REQ`，真正的 `DRIVER_EN_SAFE` 在用户交互板由硬件许可逻辑生成，再跨板到功率板 `UCC27624 EN`。

GPIO42 接收用户交互板本地持续有效的 `OC_FAULT_MON`，配置 MCPWM `FAULT0` 作为二级 one-shot/force-low。GPIO41 只有在波形停止、GPIO40 已撤销、MCPWM 已停止并等待 comparator/latch 稳定后才允许输出故障清除脉冲；ESP32 不能直接读取 `OC_GOOD` 或 `HALL_OC`，默认 INA240 通道回零不能证明 Hall 保护通道已回零。清除脉冲后以 GPIO42 的 `OC_FAULT_MON` 是否释放为唯一判据；若仍为低，不得重试或继续焊接。

## 5. I²C、PD 与板间边界

GPIO17/18 通过板间连接器连接 `BQ25792` 与功率板 `CH224Q`。GPIO13 不分配；BQ25792 `INT#` 不连接，ESP32 通过 I²C 每 50 ms 轮询 BQ25792 状态和 `FLAG` 寄存器。CH224Q 的 `PG` 当前不连接，不作为中断源。CH224Q 独立完成 Type-C attach、PD 握手和默认 12 V 请求；ESP32 通过 I²C 读取 CH224Q 状态/电流能力，并通过 BQ25792 VBUS ADC 确认实际 VBUS，不运行 PD policy engine。详细流程见 [方案 B USB PD 设计](pd.md)。

GPIO19/20 作为 USB Serial/JTAG，走用户交互板的独立 USB-C 调试口；不复用功率板 PD USB-C 的 `D+/D−`，也不经过板间连接器。

I²C 总线只由当前装配方案的 MCU 驱动。方案 A 与方案 B 使用静态 BOM/DNI 或 `0 Ω` 配置选择 I²C 主机，CH32M030、ESP32-C3 和 ESP32-S3 不会同时成为活动主机。未选方案的上拉、复位、采样和功率控制路径断开或保持安全状态。

板间连接器的完整网络、方向和端点以 [板对板连接器网络](board-to-board.md) 为唯一来源；本方案包含电源/地、I²C、模拟采样、充电/过压状态、`DRIVER_EN_SAFE` 以及焊接控制网络。`DRIVER_EN_REQ`、`FAULT_CLEAR_N`、`OC_FAULT_MON` 均为用户交互板本地信号，不跨板。

原始 `WELD_DRAIN`、功率源极 Kelvin、未缓冲的高压/高阻节点和 INA240 输入不跨越板间连接器；经过分压/缓冲的测量网络按 [板对板连接器网络](board-to-board.md) 跨板。`OC_REF` 和 `HALL_LOW_REF` 在用户交互板本地产生，不跨越板间连接器。

## 6. 复位与安全默认态

| 事件 | ESP32-S3 行为 | 功率板结果 |
| --- | --- | --- |
| ESP32-S3 上电、复位、brownout 或下载 | GPIO 请求保持低/高阻，未初始化期间不输出焊接波形 | 用户交互板 permit 与功率板 EN 下拉保持关闭，UCC27624 输出关闭 |
| `OC_FAULT_MON` 变低 | 停止 MCPWM、撤销请求、记录故障 | 用户交互板 comparator/latch 已撤销 `DRIVER_EN_SAFE`，功率板 EN 下拉关闭 |
| I²C 锁死或 CH224Q 异常 | 撤销充电请求，保持功率级关闭 | 充电许可关闭，焊接请求不继续 |
| VBUS 或 3V3 异常 | 回到 SAFE，停止焊接和充电请求 | 硬件 permit/UVLO 保持关闭；UCC27624 VDD/VBUS 异常由 UVLO 独立关闭输出 |
| 清除 fault | 仅在安全条件满足后输出 `FAULT_CLEAR_N` 脉冲 | 用户交互板 comparator 恢复后才解除锁存，`DRIVER_EN_SAFE` 才能恢复 |

ESP32-S3 的 watchdog、MCPWM fault 和软件状态机不能替代用户交互板上的 comparator、fault latch、permit，以及功率板 `UCC27624` UVLO 与 EN 外部下拉。

## 7. 方案 B 验收边界

- ESP32-S3 上电、复位、brownout、下载和未初始化期间四只 MOSFET 栅极保持关闭；
- ADC1 GPIO1 continuous DMA 连续采样无丢点，INA240 blanking 和校准有效；
- MCPWM 单次预焊/间隔/主焊波形不重复、不延长；
- `WELD_PWM_A/B` 在联动模式下同步、独立模式下互不影响，两路在复位/掉电时均为低；
- 用户交互板上的 `LM393DGKR → 锁存/SN74LVC1G11 permit → DRIVER_EN_SAFE` 经板对板到 `UCC27624 EN` 的主关断不依赖 ESP32-S3 软件；
- `DRV5055A4` 夹具在 0 A、900 A、1400 A、2000 A 下 `HALL_ISENSE` 输出与 `0 Ω/DNI` 备选 ADC 通道可用，过流比较器按 `OC_REF` 动作；夹具未连接或 `HALL_OC < HALL_LOW_REF` 时 `OC_GOOD=0`；
- `OC_FAULT_MON` 能触发 MCPWM 二级封锁并保持故障显示；
- I²C、CH224Q attach、12 V 默认请求、5/9/12 V 档位、detach 和 Hard Reset 正常；CH224Q 状态与 BQ25792 VBUS ADC 一致；
- BQ25792 状态/`FLAG` 轮询：每 50 ms 经 I²C 读取状态和 `FLAG`；`FLAG` 读取后清零，不依赖 `INT#` 脉冲，不误触发充电许可；
- USB 调试、I²C、模拟测量和故障信号在焊接干扰下满足完整性要求；
- 屏幕、五向摇杆、蜂鸣器和功率控制同时工作时 3V3 不 brownout；
- VBUS/UCC27624 VDD 在 12 V 和 5 V 输入下单发及连续焊接不跌出 UCC27624 UVLO。

## 8. 依据

- [方案 B USB PD 设计](pd.md)
- [电流采样与自校准](current-sense.md)
- [栅极驱动](gate-drive.md)
- [控制与状态机](control.md)
- [ESP32-S3 迁移研究](../notes/esp32-s3-migration-research.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)，Table 2-1、Table 2-9、Table 2-14
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)，GPIO Matrix、MCPWM Fault Handler
