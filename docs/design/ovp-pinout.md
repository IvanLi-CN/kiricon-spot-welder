# 方案 B：过压保护接口

本文中的 ESP32-S3 GPIO/QFN56 映射只适用于方案 B；方案 A/C 的 `CHARGE_REQ` 使用 CH32 `PA13`，但当前未给 `CELL1_OV_N`/`CELL2_OV_N` 分配 CH32 状态采集引脚，A/C 只保留硬件许可切断，不能由 MCU 区分单体故障身份；详见 [mcu-a.md](mcu-a.md) §3.11。过压切断硬件链路适用于三套方案。

BW6103、UMW PC817C-S 和 74LVC08APW 的硬件保护职责保持不变。ESP32-S3FH4R2 的系统地报警采集和充电请求现在固定为：

| 网络 | ESP32 GPIO | QFN56 脚 | 方向 |
| --- | ---: | ---: | --- |
| `CELL1_OV_N` | GPIO11 | pin 16 | 输入，低有效 |
| `CELL2_OV_N` | GPIO12 | pin 17 | 输入，低有效 |
| `CHARGE_REQ` | GPIO14 | pin 19 | 输出，高有效请求 |

完整 pin table 见 [mcu-b.md](mcu-b.md)。`CHARGE_REQ` 使用 10 kΩ 外部下拉，复位/高阻时默认不请求充电；GPIO15 用作 `WELD_PWM_B`。`CELL1_OV_N` 和 `CELL2_OV_N` 由各自 UMW PC817C-S 的光电晶体管输出产生，分别使用 4.7 kΩ 上拉到 3V3。

74LVC08APW 门级接口为：

```text
GPIO11 CELL1_OV_N ─┐
                    ├─ gate 1 → CELLS_OK
GPIO12 CELL2_OV_N ─┘
CELLS_OK ─ GPIO14 CHARGE_REQ ─ gate 2 → CHARGE_OK
CHARGE_OK ─ 3V3 ─ gate 3 → TPS2553_EN（高有效）
CHARGE_OK ─ 3V3 ─ gate 4 → BQ_CE_DRV → BQ25792 本地 HIZ 逻辑转换（charging.md §8.2）→ CHG_ILIM_HIZ（低有效 HIZ）；BQ25792 CE 直接接地
```

单体过压切断不依赖 MCU；GPIO11/12 只用于状态采集和故障身份显示。`CHARGE_REQ` 经 74LVC08 与 `CELLS_OK` 相与后，分别缓冲驱动 TPS2553 EN（高有效）和 `BQ_CE_DRV`；`BQ_CE_DRV` 送 BQ25792 本地 HIZ 逻辑转换（见 [charging.md](charging.md) §8.2）控制 `CHG_ILIM_HIZ`，BQ25792 CE 直接接地。
