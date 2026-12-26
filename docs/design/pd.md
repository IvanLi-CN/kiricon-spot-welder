# 方案 B：USB Power Delivery 设计

本文只适用于方案 B：`ESP32-S3FH4R2` 位于用户交互板，`CH224Q` 位于功率板。方案 A/C 的 USB-C/PD 实现记录在 [方案 A MCU 设计](mcu-a.md) 中。

## 1. 架构

方案 B 使用 `CH224Q` 作为独立 USB Type-C PD sink 控制器，由它完成 Type-C attach、CC 检测和 PD 电压请求；ESP32-S3 不再运行 PD policy engine。CH224Q 通过 `CFG1` 对 GND 的 `24 kΩ` 电阻默认请求 12 V，`CFG2/SCL`、`CFG3/SDA` 接到与 BQ25792 共用的 I²C，`VHV` 和 `VBUS` 接 VBUS。USB-C 的 VBUS 仍经过 `TPS259470ARPWR` eFuse、`D16` TVS 和 BQ25792 电源路径。

```mermaid
sequenceDiagram
  participant C as USB-C / Adapter
  participant P as CH224Q
  participant M as ESP32-S3
  participant B as BQ25792
  C->>P: CC attach / PD BMC
  P->>C: Request 12 V（CFG1 24 kΩ 默认）
  C-->>P: Accept / PS_RDY
  M->>P: Read status / current / SRCCAP over I²C
  M->>B: Read BQ25792 VBUS ADC
  M->>B: Configure charge path
  M->>B: Assert CHARGE_REQ
```

CH224Q 的 `CC1/CC2` 与 USB-C 座的 `CC1/CC2` 交叉连接，仅为 PCB 布局方便；CH224Q 是 sink-only 控制器，`CC1/CC2` 对称，交换只改变方向检测结果，不影响 PD 协商和 5/9/12 V 请求。两路 CC 均保留 D10 ESD 和 220 pF；若以后换成 source/DRP 或使用 VCONN，必须重新核对 CC 极性。

## 2. CH224Q 的职责

CH224Q 负责 Type-C CC 检测、PD3.2/SPR/EPR 协议握手、自动请求档位和内置 VBUS 过压检测。它的 `PG` 为开漏低有效 Power Good 指示，当前网表未连接；它不是充电器中断，也不是 I²C 中断。

CH224Q 支持单电阻配置、I/O 电平配置和 I²C 配置。单电阻配置时 `CFG2/CFG3` 自动作为 I²C 使用，7 位地址为 `0x22` 或 `0x23`。当前硬件用 `CFG1=24 kΩ` 对 GND 设定默认 12 V；ESP32 通过 I²C 读取状态寄存器 `0x09`、当前档位最大电流 `0x50` 和适配器电源能力 `0x60–0x8F`。电压控制寄存器 `0x0A` 可写，但本项目的 VBUS 上限锁定为 12 V，固件不得通过 `0x0A` 请求 15 V、20 V 或 28 V。

CH224Q 内置 OVP 阈值约 32–34 V，不能替代 `TPS259470ARPWR` 的 13.97 V OVLO、限流和反向阻断，也不能替代 `D16` TVS。CH224Q 不是 load switch，也不控制 BQ25792 的充电许可。

## 3. ESP32 的职责

ESP32 负责：

- 通过 I²C 读取 CH224Q 的协议状态、当前档位、最大电流和 SRCCAP，确认 PD 握手结果；
- 通过 BQ25792 的 16-bit VBUS ADC（`REG35_VBUS_ADC`，1 mV/LSB）确认实际 VBUS 不超过 12 V；
- 配置 BQ25792 的 `VREG`、`VSYSMIN`、充电电流和定时器，并在检查通过后置位 `CHARGE_REQ`；
- 每 50 ms 通过 I²C 轮询 BQ25792 状态和 `FLAG` 寄存器；BQ25792 `INT#` 不连接，不使用中断；
- 在 detach、Hard Reset、VBUS 异常、I²C 故障或 brownout 时撤销 `CHARGE_REQ`。

BQ25792 的 `INT#`（pin 21）是开漏、低有效、约 256 µs 脉冲的充电器中断输出，不是 I²C 总线中断，也不是 CH224Q 的中断。本项目不连接 `INT#`，也不把 `INT#` 引到 ESP32 或板对板连接器；固件通过 I²C 每 50 ms 轮询 BQ25792 状态和 `FLAG` 寄存器。`FLAG` 会锁存事件并在主机读取后清零，因此不需要捕获 256 µs 脉冲；充电许可、过压和过流仍由硬件链路独立保证。

## 4. 充电联锁

```text
CH224Q（独立 PD sink，默认 12 V） + ESP32（I²C 状态读取 + VBUS ADC 确认）
  ├─ CH224Q 握手状态与档位检查
  ├─ BQ25792 VBUS ADC 实际电压检查（≤12 V）
  ├─ BQ25792 配置与回读
  └─ assert CHARGE_REQ only after checks pass

CELL1_OV_N ─┐
CELL2_OV_N ─┼─ AND(gate 1) → CELLS_OK ─┐
                                      ├─ AND(gate 2) → CHARGE_OK ─┬─ buffer(gate 3) → TPS2553_EN（高有效）
CHARGE_REQ ───────────────────────────┘                           └─ buffer(gate 4) → BQ_CE_DRV → BQ25792 本地 HIZ 逻辑转换 → CHG_ILIM_HIZ（低有效 HIZ）；BQ25792 CE 直接接地
```

PD 握手成功不等于允许充电。CH224Q 状态、VBUS 实测、BQ25792 配置以及单体/温度检查通过后，固件才置位 `CHARGE_REQ`；硬件再用 `CELLS_OK AND CHARGE_REQ` 生成 `CHARGE_OK`，分别经门 3/4 缓冲成 `TPS2553_EN` 和 `BQ_CE_DRV`，其中 `TPS2553_EN` 高有效，`BQ_CE_DRV` 送 BQ25792 本地 HIZ 逻辑转换（完整拓扑见 [charging.md](charging.md) §8.2）控制 `CHG_ILIM_HIZ`，BQ25792 CE 直接接地。`CELL1_OV_N`/`CELL2_OV_N` 不经过固件，直接参与 `CELLS_OK` 的硬件切断。CH224Q 和 ESP32 都不得绕过现有单体过压硬件切断链路。

## 5. 电压档位

方案 B 只允许 5 V、9 V、12 V 档位；CH224Q 当前硬件默认请求 12 V，实际档位由适配器能力决定。**VBUS 工作上限锁定为 12 V：固件不得通过 CH224Q I²C 请求 15 V/20 V/28 V，也不得把 15/20 V 当作可用档位；若适配器只提供高于 12 V 的档位，保持充电关闭。**固件记录 CH224Q 状态、实际 VBUS、BQ25792 状态和降级原因。5 V 输入时充电电流和升压能力按 [charging.md](charging.md) 的功率预算执行，不把 PD 请求电压当作已确认的 VBUS。

非 PD 12 V 直接输入不进行 PDO 请求，也不要求 CH224Q 的 Type-C CC attach；非 PD 输入电压同样不得超过 12 V。固件以 BQ25792 VBUS ADC 实测 VBUS 为 12 V 或 5 V 后，再按相同的 BQ25792 配置和硬件许可流程置位 `CHARGE_REQ`。USB-C 非 PD 路径仍可由 CH224Q 检测 CC attach，但不要求 PD 消息。

## 6. 保护行为

| 事件 | 动作 |
| --- | --- |
| attach 失败 | 保持充电关闭 |
| 适配器不提供 5/9/12 V 档位 | 保持充电关闭 |
| CH224Q 请求被 Reject/Wait | 由 CH224Q 重试或保持关闭；固件记录状态 |
| VBUS 未达到请求档位或超过 12 V | 关闭充电请求，记录故障 |
| detach / Hard Reset | 立即关闭充电请求，等待重新握手 |
| 单体过压 | 由硬件许可逻辑切断，不等待 PD 固件 |
| ESP32 reset/brownout | 外部默认偏置关闭充电与 driver |
| CH224Q I²C 无响应 | 撤销充电请求，保持功率级关闭 |

## 7. 硬件要求

- CH224Q `VHV` 和 `VBUS` 接 `VBUS`，`VHV` 就近放 `1 µF` 去耦电容；`CFG1` 用 `24 kΩ` 1% 电阻接 GND，默认请求 12 V；
- CH224Q `CFG2/SCL`、`CFG3/SDA` 与 BQ25792 共用 I²C，上拉到 3V3；I²C 电平、地址 `0x22/0x23` 和 BQ25792 `0x6B` 不冲突；
- `PG` 当前不连接；若需要 PD 完成/电源就绪中断，可单独引到 MCU GPIO，不得当作 BQ25792 `INT#` 使用；
- CC 走线远离焊接功率回路和栅极回路，两路 CC 均保留 ESD 和 220 pF；
- BQ25792 `INT#` 不连接；不需要 `10 kΩ` 上拉，也不经板对板连接器；固件按第 3 节轮询状态/`FLAG`；
- VBUS 保留 `TPS259470ARPWR` eFuse、`D16` TVS 和 BQ25792 电源路径；CH224Q 内置 OVP 不作为主保护；
- CH224Q、BQ25792 和 ESP32 的 I²C 地址、复位和掉电状态完成总线级核对。

## 8. 验收标准

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 12 V 默认请求 | 使用支持 12 V 的 PD 适配器 | CH224Q 自动请求 12 V，VBUS 实测约 12 V |
| 5/9/12 V PDO | 使用 5/9/12 V PD 适配器；15/20 V PDO 必须拒绝 | 请求档位与实际 VBUS 一致，VBUS 不超过 12 V |
| 非 PD 12 V 输入 | 使用非 PD 12 V 电源，不进行 PDO 协商 | VBUS 实测确认后允许充电；5 V 输入同样能工作 |
| detach during charge | 运行中拔出 USB-C | 充电请求及时关闭 |
| Hard Reset | 注入协议异常或使用测试器 | 充电关闭并可重新握手 |
| VBUS 异常 | 限压/限流电源与异常适配器 | 不允许过充、不触发 brownout |
| CH224Q I²C | 读取 `0x09`、`0x50`、`0x60–0x8F` | 状态与实际握手/档位一致；总线恢复后可读 |
| BQ25792 状态/`FLAG` 轮询 | 触发 BQ25792 状态/故障事件（不接 `INT#`） | 每 50 ms 经 I²C 读取状态和 `FLAG`；`FLAG` 读取后清零；不误触发充电许可 |
