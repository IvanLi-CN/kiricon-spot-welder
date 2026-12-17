# 方案 B：过压保护接口

本文中的 ESP32-S3 GPIO/QFN56 映射只适用于方案 B；方案 A 的 MCU 接口和采集职责见 [mcu-a.md](mcu-a.md)。过压切断硬件链路适用于两种方案。

BW6103、UMW PC817C-S 和 74LVC08APW 的硬件保护职责保持不变。ESP32-S3FH4R2 的系统地报警采集和充电请求现在固定为：

| 网络 | ESP32 GPIO | QFN56 脚 | 方向 |
| --- | ---: | ---: | --- |
| `CELL1_OV_N` | GPIO11 | pin 16 | 输入，低有效 |
| `CELL2_OV_N` | GPIO12 | pin 17 | 输入，低有效 |
| `MAIN_REQ` | GPIO14 | pin 19 | 输出，高有效请求 |
| `AUX_REQ` | GPIO15 | pin 21 | 输出，高有效请求 |

完整 pin table 见 [mcu-b.md](mcu-b.md)。`MAIN_REQ` 和 `AUX_REQ` 各使用 10 kΩ 外部下拉，复位/高阻时默认不请求充电。`CELL1_OV_N` 和 `CELL2_OV_N` 由各自 UMW PC817C-S 的光电晶体管输出产生，分别使用 4.7 kΩ 上拉到 3V3。

74LVC08APW 门级接口为：

```text
GPIO11 CELL1_OV_N ─┐
                    ├─ gate 1 → CELLS_OK
GPIO12 CELL2_OV_N ─┘
CELLS_OK ─ POWER_OK ─ gate 2 → PERMIT
PERMIT ─ GPIO14 MAIN_REQ ─ gate 3 → MAIN_ON
PERMIT ─ GPIO15 AUX_REQ  ─ gate 4 → AUX_ON
```

单体过压切断不依赖 MCU；GPIO11/12 只用于状态采集和故障身份显示。`MAIN_ON` 控制 BQ25792 CE 许可级，`AUX_ON` 控制 TPS2553 EN。
