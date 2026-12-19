# 方案 B：ESP32-S3FH4R2 MCU 设计

本文只适用于方案 B：`ESP32-S3FH4R2` 位于用户交互板，用户交互板同时承担显示、五向摇杆、蜂鸣器、I²C、ADC 和焊接控制；功率板放置 `UCC27624DGN`、`FUSB302B`、电流/电压采样和硬件保护。方案 A 使用 `CH32M030K8U7 + ESP32-C3`，见 [方案 A MCU 设计](mcu-a.md)。

## 1. 板卡与职责

| 板卡 | 器件 | 职责 |
| --- | --- | --- |
| 用户交互板 | `ESP32-S3FH4R2` | 五向摇杆、SPI 屏幕、蜂鸣器、I²C 主机、ADC、PD policy、状态机和焊接控制请求 |
| 功率板 | `UCC27624DGN` ×2、`FUSB302B10MPX`、INA240、LM393DGKR、SN74LVC1G00DBVR ×2、SN74LVC1G11DCKR | PD PHY、功率侧采样、过流主关断、栅极驱动和功率回路 |
| 板间连接 | 排线/板间连接器 | 传输控制逻辑、I²C、模拟测量、故障状态、3V3 和回流地 |

ESP32-S3 的 GPIO 只产生请求和测量信号。千安级过流主关断由功率板上的 `LM393DGKR → fault latch/permit → UCC27624 EN` 完成，不经过 ADC、CPU、I²C 或板间通信。

## 2. ESP32-S3 职责

ESP32-S3 负责：

- 扫描五向摇杆并驱动 SPI 屏幕、蜂鸣器和状态指示；
- 通过板间 I²C 管理 `BQ25792` 和功率板上的 `FUSB302B`；
- 运行 USB-PD policy engine；
- 读取板间传来的 `ISENSE_AMP`、电容电压、接触、温度、栅极电源和 VBUS 测量；
- 运行 SAFE、CHECK、AUTO、DEBOUNCE、COUNTDOWN、FIRING、COOLDOWN 和 FAULT 状态机；
- 通过 MCPWM 产生预焊、间隔和主焊波形请求；
- 产生 `CHARGE_REQ`、`DRIVER_EN_REQ` 和 `FAULT_CLEAR_N`；
- 读取 `OC_FAULT_MON` 与单体过压身份，记录和显示故障；
- 保存参数、ADC/INA240 校准系数、等效 `Rds(on)`、电容容量和故障计数。

ESP32-S3 不负责单体过压最终切断或千安级过流主关断；软件检测只用于联锁、测量、记录和显示。

## 3. 引脚分配

### 3.1 冻结决定

方案 B 保留 `USB Serial/JTAG` 作为主调试与恢复接口，因此 GPIO19/GPIO20 保留给 USB D−/D+；GPIO15、GPIO39–GPIO42 释放给功率控制。GPIO0、GPIO3、GPIO45、GPIO46 不分配给功能电路。GPIO26–GPIO32 不得复用，它们由 FH4R2 片内 Flash/PSRAM 使用。GPIO43/GPIO44 作为五向摇杆左右输入，方案 B 不引出 UART0。

这是 `ESP32-S3FH4R2` QFN56 的正式 pin table。封装脚号来自 Espressif ESP32-S3 Series Datasheet v2.2 Table 2-1；数字外设使用 GPIO Matrix。`GPIO15` 未连接 32.768 kHz 晶振，改作 `WELD_PWM_B`；`GPIO16` 作为五向摇杆下输入。

### 3.2 完整 pin table

| GPIO | 封装脚 | 网络 | 方向/外设 | 复位安全策略 |
| ---: | ---: | --- | --- | --- |
| 0 | 5 | `NC_STRAP0` | 不分配 | 不接外部电路 |
| 1 | 6 | `ISENSE_AMP` | ADC1_CH0，100 kSPS continuous DMA | 模拟输入，无外部上拉 |
| 2 | 7 | `PACK_V_SENSE` | ADC1_CH1，低速 | 模拟输入，无外部上拉 |
| 3 | 8 | `NC_STRAP3` | 不分配 | 不接分压器，避免影响 boot strap |
| 4 | 9 | `MID_V_SENSE` | ADC1_CH3，低速 | 模拟输入，无外部上拉 |
| 5 | 10 | `CONTACT_SENSE` | ADC1_CH4，1 ms 轮询 | 模拟输入，无外部上拉 |
| 6 | 11 | `NTC_SENSE` | ADC1_CH5，低速 | 模拟输入，无外部上拉 |
| 7 | 12 | `BL_ISENSE` | ADC1_CH6，低速 | 模拟输入，无外部上拉 |
| 8 | 13 | `GATE_VCC_SENSE` | ADC1_CH7，低速 | 模拟输入，无外部上拉 |
| 9 | 14 | `VBUS_SENSE` | ADC1_CH8，低速 | 模拟输入，无外部上拉 |
| 10 | 15 | `JOY_UP_N` | GPIO 输入，低有效 | 10 kΩ 外部上拉 |
| 11 | 16 | `CELL1_OV_N` | ADC2_CH0 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 12 | 17 | `CELL2_OV_N` | ADC2_CH1 / 数字输入 | 外部保护级 4.7 kΩ 上拉；报警为低 |
| 13 | 18 | `FUSB302_INT_N` | GPIO 输入，中断 | FUSB302B 开漏输出，4.7 kΩ 上拉 |
| 14 | 19 | `CHARGE_REQ` | GPIO 输出，高有效请求 | 10 kΩ 外部下拉；复位不请求 |
| 15 | 21 | `WELD_PWM_B` | MCPWM 输出，UCC27624 U2 INA/INB（Q3/Q4） | 输入内部下拉；外部 10 kΩ 下拉，复位关闭 |
| 16 | 22 | `JOY_DOWN_N` | GPIO 输入，低有效；RTC GPIO | 10 kΩ 外部上拉 |
| 17 | 23 | `I2C_SDA` | I²C SDA，共 BQ25792/FUSB302B | 2.2 kΩ 上拉至 3V3 |
| 18 | 24 | `I2C_SCL` | I²C SCL，共 BQ25792/FUSB302B | 2.2 kΩ 上拉至 3V3 |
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
| 39 | 44 | `WELD_PWM_A` | MCPWM 输出，UCC27624 U1 INA/INB（Q1/Q2） | 输入内部下拉；外部 10 kΩ 下拉，复位关闭 |
| 40 | 45 | `DRIVER_EN_REQ` | GPIO 输出，高有效请求 | 10 kΩ 外部下拉 |
| 41 | 47 | `FAULT_CLEAR_N` | GPIO 输出，低脉冲清除故障 | 10 kΩ 外部上拉；默认不清除 |
| 42 | 48 | `OC_FAULT_MON` | GPIO 输入 + MCPWM `FAULT0` | 外部锁存输出，10 kΩ 上拉；低表示故障 |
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

### 3.4 功率控制与故障逻辑

```text
GPIO39 WELD_PWM_A ─────────────→ UCC27624 U1 INA/INB（Q1/Q2）
GPIO15 WELD_PWM_B ─────────────→ UCC27624 U2 INA/INB（Q3/Q4）
GPIO40 DRIVER_EN_REQ ───────────→ SN74LVC1G11DCKR 3 输入与门
OC_GOOD ────────────────────────→ SN74LVC1G11DCKR 3 输入与门
OC_LATCH_OK ────────────────────→ SN74LVC1G11DCKR 3 输入与门
SN74LVC1G11DCKR DRIVER_EN_SAFE ─→ UCC27624 ENA/ENB

LM393DGKR OUT = OC_GOOD（10 kΩ 上拉到 3V3；OC_SENSE/OC_REF 均经 1/2 衰减）
  normal = 1，overcurrent = 0
OC_GOOD ────────────────────────→ UOC2A（SN74LVC1G00DBVR）latch set
GPIO41 FAULT_CLEAR_N ───────────→ UOC2B（SN74LVC1G00DBVR）latch reset
UOC2B FAULT_Q_N = OC_LATCH_OK
OC_LATCH_OK ────────────────────→ GPIO42 / MCPWM FAULT0
```

WELD_PWM_A/B 为两路独立 MCPWM 输出，分别驱动 U1（Q1/Q2）和 U2（Q3/Q4）；每颗 UCC27624 的 INA/INB 在本组内并联。联动模式下两路由同一 MCPWM timer/operator 事件配置为相同波形，独立模式下可分别设置脉冲；当前引脚预算只支持 A/B 两组独立，不是四只 MOSFET 逐只独立。

两只 `SN74LVC1G00DBVR` 的交叉 NAND 门状态定义为 `FAULT_Q = NAND(OC_GOOD, OC_LATCH_OK)`、`OC_LATCH_OK = NAND(FAULT_CLEAR_N, FAULT_Q)`。正常且已清除时 `FAULT_Q=0/OC_LATCH_OK=1`；过流时 `FAULT_Q=1/OC_LATCH_OK=0`；只有 comparator 恢复正常且 `FAULT_CLEAR_N` 产生低脉冲后才恢复许可；`OC_GOOD=0` 时不得发清除脉冲，否则交叉 NAND 在脉冲期间拉高 `FAULT_Q_N`，造成故障监视瞬态误释放。GPIO42 接收锁存后的低有效故障电平，不接 comparator 的窄原始脉冲。

### 3.5 ADC 预算

关键高速通道只使用 ADC1：`ISENSE_AMP` 独占 100 kSPS continuous DMA；其他 ADC1 通道按低速 pattern 采样。ADC2 只用于两路报警的可选数字/低速读取，不用于关键连续 DMA。GPIO3 不再作为 `MID_V_SENSE`，避免启动绑带与分压网络耦合。

### 3.6 启动与调试约束

- GPIO0、GPIO3、GPIO45、GPIO46 不接功能电路，启动绑带不受外部网络影响。
- GPIO19/20 作为 USB Serial/JTAG 主恢复路径；GPIO39–42 的 JTAG 复用由固件释放后用于功率控制。
- 方案 B 不引出 UART0；GPIO43/44 用于摇杆左右，不再作为下载或日志接口。
- UCC27624 的 ENA/ENB 内部上拉不能作为安全默认态；`DRIVER_EN_SAFE` 必须有外部下拉，且 UCC27624 VDD UVLO 时输出保持低。
- GPIO40 只是请求；`DRIVER_EN_SAFE` 还必须经过 `SN74LVC1G11DCKR` 对 `DRIVER_EN_REQ`、`OC_GOOD`、`OC_LATCH_OK` 的三输入与逻辑。

## 4. ADC 与波形边界

`ISENSE_AMP` 独占 ADC1 continuous DMA，焊接窗口内以 100 kSPS 采集。其他 ADC1 通道采用低速 pattern，不得改变高速电流通道的 DMA 配置。采样只用于电流/能量计算、状态联锁和诊断；外部 comparator 仍是过流主关断。

GPIO39/GPIO15 的 `WELD_PWM_A/B` 使用 MCPWM 硬件 timer/operator/event 产生单次波形；联动模式下两路使用同一 MCPWM 时间基准并配置相同动作，独立模式下可分别配置；预焊、间隔和主焊段不得依赖普通任务延时、软件忙等或 GPIO 翻转。GPIO40 只是 `DRIVER_EN_REQ`，真正的 `DRIVER_EN_SAFE` 在功率板由硬件许可逻辑生成。

GPIO42 接收功率板持续有效的 `OC_FAULT_MON`，配置 MCPWM `FAULT0` 作为二级 one-shot/force-low。GPIO41 只有在波形停止、GPIO40 已撤销、MCPWM 已停止且确认 `OC_GOOD=1` 后才允许输出故障清除脉冲；`OC_GOOD=0` 时不得清除，否则交叉 NAND 在脉冲期间拉高 `FAULT_Q_N`，造成故障监视瞬态误释放。脉冲结束后读取 GPIO42 确认故障已释放；若仍为低，不得重试或继续焊接。

## 5. I²C、PD 与板间边界

GPIO17/18 通过板间连接器连接 `BQ25792` 与功率板 `FUSB302B`。GPIO13 接收 `FUSB302B INT_N`。ESP32-S3 运行完整 PD policy engine；FUSB302B 只承担 Type-C/PD PHY、FIFO、GoodCRC 和协议辅助。详细流程见 [方案 B USB PD 设计](pd.md)。

GPIO19/20 作为 USB Serial/JTAG，走用户交互板的独立 USB-C 调试口；不复用功率板 PD USB-C 的 `D+/D−`，也不经过板间连接器。

I²C 总线只由当前装配方案的 MCU 驱动。方案 A 与方案 B 使用静态 BOM/DNI 或 `0 Ω` 配置选择 I²C 主机，CH32M030、ESP32-C3 和 ESP32-S3 不会同时成为活动主机。未选方案的上拉、复位、INT、采样和功率控制路径断开或保持安全状态。

板间连接器的完整网络、方向和端点以 [板对板连接器网络与引脚](board-to-board.md) 为唯一来源；方案 B 使用 26 pin 的 `J_B`，包含电源/地、I²C/PD 中断、模拟采样、充电/过压状态以及焊接控制网络。

原始 `WELD_DRAIN`、功率源极 Kelvin、高阻分压节点、INA240 输入和 `OC_REF` 不跨越板间连接器。

## 6. 复位与安全默认态

| 事件 | ESP32-S3 行为 | 功率板结果 |
| --- | --- | --- |
| ESP32-S3 上电、复位、brownout 或下载 | GPIO 请求保持低/高阻，未初始化期间不输出焊接波形 | 外部下拉关闭 permit，UCC27624 输出关闭 |
| `OC_FAULT_MON` 变低 | 停止 MCPWM、撤销请求、记录故障 | comparator/latch 已直接关闭主许可 |
| I²C 锁死或 FUSB302 异常 | 撤销充电请求，保持功率级关闭 | 充电许可关闭，焊接请求不继续 |
| VBUS、GATE_VCC 或 3V3 异常 | 回到 SAFE，停止焊接和充电请求 | 硬件 permit/UVLO 保持关闭 |
| 清除 fault | 仅在安全条件满足后输出 `FAULT_CLEAR_N` 脉冲 | comparator 恢复后才解除锁存 |

ESP32-S3 的 watchdog、MCPWM fault 和软件状态机不能替代功率板的 comparator、fault latch、permit、UCC27624 UVLO 与外部下拉。

## 7. 方案 B 验收边界

- ESP32-S3 上电、复位、brownout、下载和未初始化期间四路栅极保持关闭；
- ADC1 GPIO1 continuous DMA 连续采样无丢点，INA240 blanking 和校准有效；
- MCPWM 单次预焊/间隔/主焊波形不重复、不延长；
- `WELD_PWM_A/B` 在联动模式下同步、独立模式下互不影响，两路在复位/掉电时均为低；
- `LM393DGKR → 锁存/SN74LVC1G11 permit → UCC27624 EN` 主关断不依赖 ESP32-S3；
- `OC_FAULT_MON` 能触发 MCPWM 二级封锁并保持故障显示；
- I²C、FUSB302 attach、PDO、Request、Accept/PS_RDY、detach 和 Hard Reset 正常；
- USB 调试、I²C、模拟测量和故障信号在焊接干扰下满足完整性要求；
- 屏幕、五向摇杆、蜂鸣器和功率控制同时工作时 3V3 不 brownout；
- `GATE_VCC` 单发及连续焊接不跌出 UCC27624 UVLO。

## 8. 依据

- [方案 B USB PD 设计](pd.md)
- [电流采样与自校准](current-sense.md)
- [栅极驱动](gate-drive.md)
- [控制与状态机](control.md)
- [ESP32-S3 迁移研究](../notes/esp32-s3-migration-research.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)，Table 2-1、Table 2-9、Table 2-14
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)，GPIO Matrix、MCPWM Fault Handler
