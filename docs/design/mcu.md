# MCU 设计

本文覆盖 `ESP32-S3FH4R2` 的时钟、外设职责、ADC、MCPWM 波形、FUSB302B 接口、冻结 GPIO 表和固件边界。器件选型见 [MCU 选型](../selection/mcu.md)，封装级分配见 [pinout.md](pinout.md)，架构决定见 [ADR 0001](../adr/0001-esp32-s3-mcu-migration.md)。

## 1. 芯片与供电

| 项 | 当前设计值 | 说明 |
| --- | --- | --- |
| 型号 | `ESP32-S3FH4R2` | QFN56，7×7 mm |
| CPU | 双核 Xtensa LX7，最高 240 MHz | 显示、PD policy、采样和状态机分工运行 |
| 片内存储 | 4 MB Flash + 2 MB PSRAM | GPIO26–GPIO32 永久禁用，由 FH4R2 memory interface 使用 |
| 数字电源 | 3.3 V `3V3_CTRL` | 由 `TPS62162DSG` 从 SYS 降压 |
| 栅极电源 | 10 V `GATE_VCC` | 由 `TPS61089RNR` 从 SYS/BAT 升压，仅供 UCC27624 |
| PD PHY | `FUSB302B10MPX` | I²C address `0x24`，WQFN14 |
| 工作温度 | −40～85 °C | 控制板远离功率热源 |

ESP32 只接 3V3 控制电源；它不再产生高压栅极电源，也不连接 MOSFET 的高压栅极。`GATE_VCC` 的启动、欠压和瞬态由独立 boost 与 UCC27624 的 UVLO 处理。

## 2. 时钟、启动与存储边界

ESP32-S3 的系统时钟、APB 时钟和 MCPWM 时钟由 ESP-IDF/芯片时钟树配置。焊接脉宽使用 MCPWM 硬件计数器，不使用普通任务延时或软件忙等，因此 CPU 频率变化不会改变已配置的波形计数关系。启动阶段先完成时钟、GPIO 安全态和外部许可读取，再初始化显示、PD 和慢速任务。

FH4R2 的片内 Flash/PSRAM 使用 GPIO26–GPIO32，任何固件或 PCB 复用都必须拒绝；GPIO0、GPIO3、GPIO45、GPIO46 也不接功能电路，避免启动绑带受到外部网络影响。USB Serial/JTAG 使用 GPIO19/20，UART0 使用 GPIO43/44，均保留作恢复与早期日志。

Flash 分区保存固件、参数和校准数据；PSRAM 只用于非安全的显示/日志缓冲。`ISENSE_AMP` DMA、MCPWM 配置和故障处理不得依赖可能被显示或网络任务抢占的临时缓冲。电源异常、看门狗复位和下载模式都必须回到外部许可默认关闭态。

## 3. GPIO 冻结

完整的 GPIO、QFN56 封装脚、外部网络、复位态和调试策略集中在 [pinout.md](pinout.md)，该表是唯一的引脚来源，本文件不复制第二套封装脚号。

当前接口摘要如下：

| GPIO | 网络 | 用途 |
| ---: | --- | --- |
| 1 | `ISENSE_AMP` | ADC1_CH0，高速电流采样 |
| 2、4–9 | `PACK_V_SENSE`、`MID_V_SENSE`、`CONTACT_SENSE`、`NTC_SENSE`、`BL_ISENSE`、`GATE_VCC_SENSE`、`VBUS_SENSE` | ADC1 慢速采样 |
| 11、12 | `CELL1_OV_N`、`CELL2_OV_N` | 单体报警数字输入，仅采集 |
| 13 | `FUSB302_INT_N` | FUSB302B 开漏中断输入 |
| 14、15 | `MAIN_REQ`、`AUX_REQ` | 充电请求输出，外部下拉 |
| 16 | `USER_BUTTON_N` | 低有效按键输入，外部上拉 |
| 17、18 | `I2C_SDA`、`I2C_SCL` | BQ25792 与 FUSB302B 共用 I²C |
| 19、20 | `USB_D_N`、`USB_D_P` | USB Serial/JTAG，保留 |
| 21 | `BUZZER` | LEDC/PWM 或开关驱动输出 |
| 33–38 | `LCD_MOSI`、`LCD_SCK`、`LCD_CS_N`、`LCD_DC`、`LCD_RST_N`、`LCD_BL_PWM` | 显示与背光 |
| 39、40 | `WELD_PWM`、`DRIVER_EN_REQ` | MCPWM 波形与外部 driver 请求 |
| 41、42 | `FAULT_CLEAR_N`、`OC_FAULT_MON` | 清除锁存故障与 MCPWM FAULT0 |
| 43、44 | `UART0_TX`、`UART0_RX` | ROM 下载与早期日志，保留 |
| 47、48 | `LED_GREEN`、`LED_RED` | 模式、充电和故障指示 |

GPIO26–32 不得复用；GPIO0/3/45/46 不分配；GPIO19/20 和 GPIO43/44 不让给用户功能。GPIO39–42 是本次迁移释放并冻结的功率控制接口。

## 4. 模拟采样

ESP32-S3 集成两个 12-bit SAR ADC，关键连续采样只用 ADC1。`ISENSE_AMP` 固定为 GPIO1/ADC1_CH0，100 kSPS continuous DMA；GPIO2、4、5、6、7、8、9 分别用于总压、中点、接触、NTC、背光电流、GATE_VCC 和 VBUS 的低速 ADC1 采样。GPIO11/12 只读取单体报警数字状态，不使用 ADC2 continuous DMA。

| 信号 | GPIO | ADC/接口 | 采样策略 |
| --- | ---: | --- | --- |
| `ISENSE_AMP` | 1 | ADC1_CH0 | 100 kSPS，DMA，焊接窗口有效 |
| `PACK_V_SENSE` | 2 | ADC1_CH1 | 低速；总压和低压联锁 |
| `MID_V_SENSE` | 4 | ADC1_CH3 | 低速；单体状态记录 |
| `CONTACT_SENSE` | 5 | ADC1_CH4 | 1 ms 轮询，接触状态机 |
| `NTC_SENSE` | 6 | ADC1_CH5 | 低速，过温联锁 |
| `BL_ISENSE` | 7 | ADC1_CH6 | 低速，背光平均电流 |
| `GATE_VCC_SENSE` | 8 | ADC1_CH7 | 低速故障监测 |
| `VBUS_SENSE` | 9 | ADC1_CH8 | PD 后低速电压确认 |

高速通道独占 ADC1 continuous DMA；慢速通道按周期 pattern 采样，不得在焊接窗口改变高速通道的 DMA 配置。ADC attenuation、输入 RC、源阻抗、零点和增益必须通过首板标定，校准系数存入 ESP-IDF 分区。ADC 输入电压、衰减档和校准边界的完整推导见 [current-sense.md](current-sense.md) §3.5。当前原则是：GPIO1/ADC1_CH0 的 INA240 输出使用 `ATTEN3`，2500 A 对应 2.8125 V；总压、中点、接触和其他外部信号必须经明确的分压/缓冲后再进入 ADC；背光电流使用 `ATTEN0`。`GATE_VCC_SENSE` 和 `VBUS_SENSE` 的分压仍未由现有器件文档确认，不能视为已冻结硬件。

ADC 只负责测量、记录、能量积分和固件级联锁。千安级过流切断由 TLV3501 外部 comparator 直接撤销 `DRIVER_EN_SAFE`，不能使用 ADC threshold monitor、DMA 回调或 CPU 中断作为唯一保护。

## 5. MCPWM 与定时器

GPIO39 输出 `WELD_PWM`。MCPWM 配置为硬件波形发生器，使用 timer/operator event 产生预焊、间隔和主焊段；正常脉宽不得依赖普通 timer ISR、FreeRTOS 延时或软件循环。预焊和主焊参数由状态机装载，硬件事件负责边沿和结束。

GPIO42 接收外部 fault latch 的低有效 `OC_FAULT_MON`，同时接入 MCPWM `FAULT0`。固件配置 `FAULT0 = active-low + one-shot trip + PWM A/B force-low`。故障 latch 保持到 comparator 恢复、波形关闭、driver 请求撤销且 GPIO41 发出明确清除脉冲后才允许复位。GPIO41 默认高，只有在安全条件全部满足时输出短暂低脉冲。

MCPWM FAULT 是二级封锁；`TLV3501 → SN74LVC2G08 → UCC27624 EN` 才是主关断。GPIO Matrix 同步和 fault pulse width 要求由外部 latch 保证，不依赖窄 comparator 脉冲被 MCPWM 捕获。外部锁存输出是持续电平，满足 FAULT0 的采样窗口。

| 功能 | 硬件边界 | 固件职责 |
| --- | --- | --- |
| 正常焊接波形 | MCPWM timer/operator/event | 装载参数、启动和记录 |
| 主过流关断 | TLV3501、NAND permit、UCC27624 EN | 不参与主关断 |
| 二级故障封锁 | GPIO42 → MCPWM FAULT0，OST/force-low | 记录、显示并执行清除流程 |
| 状态超时 | ESP32 通用定时器/RTOS 定时任务 | AUTO、冷却、显示和通信调度 |

## 6. FUSB302B、BQ25792 与 GPIO

GPIO17/18 为共用 I²C SDA/SCL，连接 `BQ25792` 与 `FUSB302B10MPX`。GPIO13 接 FUSB302B `INT_N`；该脚为 open-drain，使用 4.7 kΩ 上拉至 3V3。FUSB302B 负责 Type-C/PD PHY、FIFO、GoodCRC 和重试辅助；ESP32 固件负责 PD policy engine、PDO、Request、Accept/PS_RDY、detach、Hard Reset、VBUS 确认和充电许可。

GPIO14/15 为 `MAIN_REQ`/`AUX_REQ`，分别经充电许可逻辑控制主充 CE 和 TPS2553 EN。GPIO11/12 分别读取 `CELL1_OV_N`/`CELL2_OV_N`，但单体过压切断不依赖 MCU。I²C 总线异常时停止充电请求并保持功率级关闭，不能把总线恢复当作已经获得充电许可。

PD 流程必须满足：

1. FUSB302B 检测 attach 并报告方向；
2. ESP32 policy engine 读取 Source Capabilities；
3. ESP32 发送目标 PDO Request；
4. 收到 Accept/PS_RDY 后回读 VBUS；
5. VBUS、充电器和硬件许可均正常后才允许充电；
6. detach、Hard Reset、VBUS 异常或 brownout 时关闭充电请求。

## 7. 功率控制接口

```text
GPIO39 WELD_PWM ───────────────→ UCC27624 U1/U2 INA/INB
GPIO40 DRIVER_EN_REQ ──────────→ SN74LVC2G08
TLV3501 OC_GOOD ───────────────→ SN74LVC2G08 + SR latch
SR latch OC_LATCH_OK ──────────→ SN74LVC2G08
SN74LVC2G08 DRIVER_EN_SAFE ────→ UCC27624 ENA/ENB
GPIO41 FAULT_CLEAR_N ──────────→ SN74LVC2G00 latch reset
GPIO42 OC_FAULT_MON ───────────→ MCPWM FAULT0
```

ESP32 只输出 3.3 V 逻辑，不连接 MOSFET 高压栅极。UCC27624 使用独立 10 V `GATE_VCC`；所有 EN 引脚和 permit 逻辑有外部下拉，确保复位、brownout、下载和 GPIO 未初始化时 driver 关闭。`DRIVER_EN_REQ` 只是请求，不能绕过 `OC_GOOD` 或 `OC_LATCH_OK`。

## 8. 固件结构

| 模块 | 职责 |
| --- | --- |
| `state` | SAFE / CHECK / AUTO / DEBOUNCE / COUNTDOWN / FIRING / COOLDOWN |
| `weld` | MCPWM 波形参数、预焊/间隔/主焊事件、能量估算、焊点计数 |
| `charge` | BQ25792、TPS2553、MAIN_REQ/AUX_REQ 和充电许可 |
| `pd` | FUSB302B 驱动与 PD policy engine |
| `protect` | 单体报警、低压、过温、GATE_VCC、VBUS 和充电故障状态 |
| `fault` | 读取锁存 fault、停止请求、人工确认清除，不负责主关断 |
| `sense` | ADC1 DMA、慢速 ADC、峰值与能量积分 |
| `calib` | INA240/ADC/电容与 MOSFET 等效参数校准 |
| `ui` / `display` | 按键、灯、蜂鸣器、屏幕与背光 |
| `storage` | ESP-IDF 分区中的参数与校准数据 |
| `recovery` | USB Serial/JTAG、UART0 日志和故障恢复 |

状态机在 `SAFE` 上电，只有充电、总压、温度、接触和 fault 状态都满足条件才允许 `DRIVER_EN_REQ`。清除 fault 前必须先停止 MCPWM、拉低 driver 请求并确认 comparator 已恢复。

## 9. 采样、能量与调度预算

焊接电流通道按 100 kSPS 采样；6 ms 脉冲约 600 点。有效样本从 MOSFET 开通后的 INA240 过载恢复窗口开始，关断期间的高 VDS 样本丢弃。能量计算使用校准后的电压和电流：

$$E=\sum_i V_i I_i\Delta t$$

CPU 负责批量换算、峰值和积分，MCPWM 与 ADC DMA 不因显示刷新、Wi-Fi 或 PD 任务而改用 ISR 软件生成。显示使用条带缓冲，网络和日志不能占用电流 DMA 缓冲。

建议的中断/任务优先级关系如下：

| 优先级 | 来源 | 目的 |
| --- | --- | --- |
| 最高 | 外部 fault 输入、MCPWM fault | 立即记录二级故障并禁止后续请求 |
| 高 | ADC1 DMA 完成、MCPWM 事件 | 保证采样不丢点和波形状态同步 |
| 中 | GPIO13 FUSB 中断、I²C | 推进 PD/充电状态机 |
| 低 | 显示刷新、日志、Wi-Fi/BLE | 只能等待，不影响安全路径 |

## 10. 非易失存储

ESP32-S3 参数、用户设置、ADC/INA240 校准系数、等效 `Rds(on)` 和故障计数写入 ESP-IDF 分区；写入采用带版本与校验的记录，掉电时保留上一份有效记录。焊接期间禁止在关键 DMA 缓冲所在任务中执行阻塞式 Flash 擦写。

校准数据至少包括 ADC 零点、各路 attenuation/增益、INA240 输出比例、电容容量、MOSFET 等效 `Rds(on)`、温度系数和软件版本。恢复默认值时只恢复参数，不清除外部 fault latch；硬件 fault 必须按明确的安全清除流程处理。

## 11. 复位、掉电与验证

必须覆盖：

1. ESP32 上电和 boot strap 采样；
2. GPIO 尚未初始化；
3. brownout 与硬件 reset；
4. watchdog reset；
5. USB Serial/JTAG 或 UART0 下载器接管 GPIO；
6. TPS62162 3V3 轨掉电；
7. TPS61089/UCC27624 VDD 低于 UVLO；
8. comparator 触发后 fault latch 锁存；
9. fault latch 清除期间 GPIO41 与 GPIO40 的先后顺序。

验证时同时观察 `WELD_PWM`、`DRIVER_EN_REQ`、`DRIVER_EN_SAFE`、`OC_FAULT_MON`、UCC27624 EN、各 MOSFET 栅极和 VDS。任何单次故障都必须证明主关断不依赖 ADC、CPU、I²C 或 FreeRTOS。

## 12. 依据

- [ESP32-S3FH4R2 引脚分配](pinout.md)
- [外部栅极驱动器选型](../selection/gate-driver.md)
- [过流比较器与故障锁存选型](../selection/overcurrent.md)
- [3V3 regulator 选型](../selection/ldo.md)
- [GATE_VCC 选型](../selection/gate-supply.md)
- [ESP32-S3 迁移研究](../notes/esp32-s3-migration-research.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [ESP32-S3 Technical Reference Manual v1.8](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf)
