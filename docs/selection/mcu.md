# MCU 选型

## 1. 当前结论

**选定 `ESP32-S3FH4R2`（QFN56，7×7 mm）作为主控，外接 `FUSB302B10MPX` 作为 USB Type-C PD PHY。** 放电 MOSFET 由 `UCC27624DGN` ×2 外部四通道功率 driver 驱动；过流主保护由 `TLV3501AIDBVR` comparator、`SN74LVC2G00DCUR` fault latch 和 `SN74LVC2G08DCUR` enable permit logic 组成；`TPS62162DSG` 负责 3V3 控制电源，`TPS61089RNR` 负责独立 10 V gate supply。

完整 GPIO 与 QFN56 封装脚分配见 [ESP32-S3FH4R2 引脚分配](../design/pinout.md)，且只以该表为准。

## 2. 迁移后的选型理由

| 能力 | 对本项目的意义 |
| --- | --- |
| 双核 LX7，最高 240 MHz | 显示、PD policy、采样处理、日志和联网有余量 |
| 512 KB SRAM、片内 4 MB Flash + 2 MB PSRAM | 满足条带缓冲、校准、协议状态和日志；安全 DMA 缓冲单独管理 |
| 2 个 MCPWM、4 个 54-bit 通用定时器 | 生成 1–6 ms 多段焊接波形并承担状态超时 |
| ADC1 多通道 | GPIO1 高速电流采样，GPIO2/4–9 慢速模拟量固定使用 ADC1 |
| GPIO Matrix、USB、Wi-Fi/BLE | 支持显示、PD、调试、恢复和联网 |
| 外接 FUSB302B | Type-C/PD PHY 与 ESP32 policy engine 分层 |
| 外接 UCC27624 | 不让 MCU GPIO 承担 MOSFET 栅极峰值电流，四路独立且有 UVLO |
| 外部 comparator/latch/permit | 千安级过流主关断不依赖 ADC、CPU 或 RTOS |

接受增加外部器件和 3V3/gate 电源转换器，以换取 GPIO、算力、通信、存储、可维护性和硬件安全边界。ESP32 ADC 需要板级校准，Wi-Fi/BLE 可能增加模拟噪声；这不改变外部过流链路的独立性。

## 3. 已锁定外部器件

| 功能 | 器件 | 数量 | 结论 |
| --- | --- | ---: | --- |
| 主控 | `ESP32-S3FH4R2` | 1 | QFN56，GPIO26–32 为片内 memory 专用 |
| PD PHY | `FUSB302B10MPX` | 1 | WQFN14，I²C address `0x24`，GPIO13 `INT_N` |
| MOS driver | `UCC27624DGN` | 2 | 双通道、5 A typ source/sink、独立 EN、UVLO；四路独立栅极 |
| 过流 comparator | `TLV3501AIDBVR` | 1 | 3.3 V、4.5 ns typ、push-pull 输出；`SHDN` 接 GND |
| 过流 latch | `SN74LVC2G00DCUR` | 1 | 两门 NAND 交叉 SR latch，生成 `OC_LATCH_OK` |
| driver permit | `SN74LVC2G08DCUR` | 1 | `DRIVER_EN_REQ`、`OC_GOOD`、`OC_LATCH_OK` 两级许可 |
| 3V3 buck | `TPS62162DSG` | 1 | 固定 3.3 V / 1 A，SYS 输入，2.2 µH + 22 µF class |
| gate boost | `TPS61089RNR` | 1 | SYS/BAT 输入，目标 10 V `GATE_VCC` |

FUSB302B 料号明确选择 `FUSB302B10MPX`，避免 WLCSP 和地址不确定性；BQ25792 使用 `0x6B`，两者共用 GPIO17/18 SDA/SCL。

## 4. 资源与冻结接口

| 资源 | 分配 |
| --- | --- |
| ADC1 高速 | GPIO1 `ISENSE_AMP` / ADC1_CH0，100 kSPS continuous DMA |
| ADC1 慢速 | GPIO2/4/5/6/7/8/9：总压、中点、接触、NTC、背光、GATE_VCC、VBUS |
| ADC2 | 不用于关键连续 DMA；GPIO11/12 报警使用数字输入 |
| I²C | GPIO17 SDA、GPIO18 SCL；BQ25792 + FUSB302B 共用 |
| FUSB302B 中断 | GPIO13 `FUSB302_INT_N`，开漏上拉 |
| 充电请求 | GPIO14 `MAIN_REQ`、GPIO15 `AUX_REQ`，外部下拉 |
| 按键 | GPIO16 `USER_BUTTON_N`，低有效、外部上拉 |
| 显示 | GPIO33–37：MOSI/SCK/CS/DC/RST；GPIO38 背光 PWM |
| 功率波形 | GPIO39 `WELD_PWM`；GPIO40 `DRIVER_EN_REQ` |
| 故障 | GPIO41 清除 latch；GPIO42 锁存故障 + MCPWM FAULT0 |
| 调试 | GPIO19/20 USB Serial/JTAG；GPIO43/44 UART0 |
| 指示 | GPIO47/48 红绿灯；GPIO21 蜂鸣器 |
| 启动安全 | GPIO0/3/45/46 不分配；GPIO26–32 memory 专用 |

关键高速 ADC 与显示、PD、MCPWM 的职责在 [design/mcu.md](../design/mcu.md) 展开；封装脚号、复位态和未使用脚只以 [design/pinout.md](../design/pinout.md) 为准。

## 5. ADC 与波形边界

关键高速通道只使用 ADC1。`ISENSE_AMP` 固定为 GPIO1/ADC1_CH0；总压、中点、接触、NTC、背光、GATE_VCC 和 VBUS 分别使用 GPIO2、4、5、6、7、8、9 的 ADC1 通道。GPIO3 不分配，以避免启动绑带与分压网络耦合。

ADC2 不用于关键连续 DMA。GPIO11/12 的报警信号以数字输入使用，ADC2 通道名只是芯片复用能力，不代表固件执行连续 ADC2 采样。

GPIO39 只提供 MCPWM `WELD_PWM`，GPIO40 只提供 `DRIVER_EN_REQ`。四路 UCC27624 的 EN 由外部 `DRIVER_EN_SAFE` 控制；该信号要求 `DRIVER_EN_REQ=1`、`OC_GOOD=1`、`OC_LATCH_OK=1`，并由外部下拉保证复位默认关闭。TLV3501 comparator 直接撤销许可，MCPWM FAULT0 只提供二级 OST/force-low 和故障记录。

## 6. PD 与电源边界

ESP32 policy engine 通过 GPIO17/18 驱动 FUSB302B，负责 PDO、Request、Accept/PS_RDY、detach、Hard Reset、VBUS 确认和充电许可；FUSB302B 只承担 Type-C/PD PHY 与协议辅助。`TPS62162DSG` 从 SYS 产生 3V3_CTRL，`TPS61089RNR` 从 SYS/BAT 产生 10 V GATE_VCC；UCC27624 不从 GPIO 或 3V3 取栅极电源。

过流主链路为：

```text
INA240 → TLV3501 OC_GOOD → SN74LVC2G08 DRIVER_EN_SAFE → UCC27624 EN
                         └→ SN74LVC2G00 OC_LATCH_OK → GPIO42/MCPWM FAULT0
```

GPIO41 只在 comparator 已恢复、波形已停止且 GPIO40 请求已撤销后输出清除脉冲。ADC、CPU、I²C 和 FreeRTOS 只负责测量、记录和状态机，不在主关断闭环内。

## 7. 迁移验收边界

| 项 | 当前要求 |
| --- | --- |
| ADC1 100 kSPS | GPIO1 continuous DMA 连续 10 ms 无丢点 |
| 外部过流关断 | 注入 TLV3501 阶跃时 `DRIVER_EN_SAFE` 直接关闭，不依赖 CPU |
| MCPWM fault | GPIO42 低有效，配置 OST + A/B force-low |
| PD 协商 | FUSB302B attach、PDO、Request、Accept/PS_RDY、detach/Hard Reset |
| 3V3 | Wi-Fi、刷屏、PD、ADC、背光并行不 brownout |
| GATE_VCC | 单发和连续 50 发不跌出 UCC27624 UVLO |
| 默认安全态 | reset、brownout、下载、GPIO 未初始化时 driver EN 与 gate 均关闭 |
| 复位清除 | GPIO41 清除 latch 前先停止波形并撤销 GPIO40 请求 |

## 8. 当前依据

- [ESP32-S3FH4R2 引脚分配](../design/pinout.md)
- [ESP32-S3 MCU 设计](../design/mcu.md)
- [ESP32-S3 迁移研究](../notes/esp32-s3-migration-research.md)
- [ADR 0001：MCU 迁移至 ESP32-S3FH4R2](../adr/0001-esp32-s3-mcu-migration.md)
- [外部栅极驱动器选型](gate-driver.md)
- [过流比较器与故障锁存选型](overcurrent.md)
- [3V3 regulator 选型](ldo.md)
- [栅极驱动电源选型](gate-supply.md)
- [ESP32-S3 Series Datasheet v2.2](https://documentation.espressif.com/esp32-s3_datasheet_en.pdf)
- [FUSB302B Datasheet Rev.5](https://www.onsemi.com/pdf/datasheet/fusb302b-d.pdf)
