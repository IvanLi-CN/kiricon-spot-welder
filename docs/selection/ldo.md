# 3V3 regulator 选型

## 1. 选定器件

**方案 B 选定 `TPS62162DSG`**，固定 3.3 V、1 A synchronous buck，输入来自 `SYS = 3.75–6.04 V`。它替代旧的 200 mA 级 LDO，并为方案 B 的 ESP32-S3FH4R2、显示、FUSB302B、INA240 和逻辑负载提供电流余量；方案 A 的双 MCU 与用户交互板负载需要单独核算。

TI 数据手册（SLVSAM2E）给出的关键参数：输入 3–17 V、固定 3.3 V 版本、最高 1 A 输出、100% duty-cycle mode、2.25 MHz typical switching、Power Good、短路保护和热保护。选用 `DSG` WSON-8 PowerPAD 封装；按数据手册参考设计使用 2.2 µH 电感、输入 10 µF、输出 22 µF（有效电容值需按 DC bias 降额复核）。

## 2. 连接

| 引脚 | 网络 | 说明 |
| --- | --- | --- |
| VIN | `SYS` | 3.75–6.04 V；输入 10 µF + 100 nF |
| SW | `LDO_SW` | 连接 2.2 µH 电感 |
| VOS | `3V3` | 远端输出检测，按固定输出版本接法 |
| EN | `POWER_ENABLE` | 由 VBUS/SYS 允许逻辑控制，高有效 |
| PG | `POWER_OK` | 开漏输出，4.7 kΩ 上拉至 3V3 |
| AGND/PGND | 控制地 | 按 TI 推荐布局，PowerPAD 接 AGND/PGND |

`POWER_OK` 送入 74LVC08APW 许可逻辑，作为 `PERMIT` 的第二条件；ESP32 的 `MAIN_REQ`/`AUX_REQ` 不能绕过 `POWER_OK`。

## 3. 负载预算

| 负载 | 设计电流 |
| --- | ---: |
| ESP32-S3FH4R2 active + Wi-Fi/BLE 峰值 | 500 mA budget |
| LCD logic + backlight control | 100 mA |
| FUSB302B | 10 mA class |
| INA240、TLV3501、74LVC、传感器 | 30 mA |
| 逻辑 LED、蜂鸣器控制、裕量 | 100 mA |
| **总设计预算** | **740 mA** |

1 A 是 regulator 的额定上限，不等于可以忽略热、布局和瞬态。ESP32 峰值电流必须由近端 bulk capacitor 和低阻 3V3 走线承担，TPS62162 负责平均功率和恢复。

## 4. 外围初值

| 元件 | 初值 | 约束 |
| --- | --- | --- |
| L1 | 2.2 µH | 饱和电流 ≥1.5 A，DCR 尽量低 |
| CIN | 10 µF + 100 nF | 贴 VIN/PGND |
| COUT | 22 µF + 100 nF | 贴 VOS/PGND，按有效电容校核 |
| EN | `POWER_ENABLE` | 10 kΩ 下拉，复位时关闭 |
| PG | 4.7 kΩ 上拉 | 接 3V3，送硬件许可逻辑 |

`TPS62162` 的 `DSG` 暴露焊盘必须按 TI layout 连接地平面；SW 节点远离 ADC、FUSB CC 和 RF 天线回流。

## 5. 供电边界

ESP32 3V3、FUSB302B、显示逻辑、INA240、TLV3501 和 74LVC 使用 `3V3_CTRL`；UCC27624 使用独立 `GATE_VCC = 10 V`。两个电源不能混用。`POWER_OK` 无效、VBUS 消失、TPS62162 EN 关闭或 3V3 brownout 时，外部 driver 和充电许可都必须保持关闭。

## 6. 验收

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 负载瞬态 | Wi-Fi 发射、刷屏、PD、ADC、背光并行 | ESP32 不 brownout |
| 输出纹波 | 3V3 负载阶跃和焊接功率干扰 | 在 ADC/RF 预算内 |
| 热 | SYS=6.04 V、740 mA budget 连续运行 | 不进入热保护 |
| PG/EN | 上电、VBUS 拔出、brownout | `POWER_OK=0`，driver/充电关闭 |
| ADC 噪声 | Wi-Fi 关闭、接收、发射 | 电流测量不误判 |

## 7. 官方依据

- [TI TPS62162 Datasheet SLVSAM2E](https://www.ti.com/lit/ds/symlink/tps62162.pdf)
- [ESP32-S3FH4R2 引脚分配](../design/mcu-b.md)
- [电源架构](../design/power.md)
