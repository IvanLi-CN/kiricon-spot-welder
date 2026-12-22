# 方案 B：USB Power Delivery 设计

本文只适用于方案 B：`ESP32-S3FH4R2` 位于用户交互板，`FUSB302B10MPX` 位于功率板。方案 A/C 的 USB-C/PD 实现记录在 [方案 A MCU 设计](mcu-a.md) 中。

## 1. 架构

方案 B 使用 `FUSB302B` 作为 USB Type-C PD PHY，使用用户交互板上的 `ESP32-S3FH4R2` 运行 PD policy engine。FUSB302B 通过板间 I²C 与 BQ25792 共用 SDA/SCL，并以独立 `INT_N` 通知 ESP32；USB-C 的 VBUS 仍需经过外部输入保护和充电器电源路径。

```mermaid
sequenceDiagram
  participant C as USB-C / Adapter
  participant F as FUSB302B
  participant M as ESP32-S3
  participant B as BQ25792
  C->>F: CC attach / PD BMC
  F->>M: INT_N + RX FIFO
  M->>F: Source_Capabilities / Request
  F->>C: PD messages
  C-->>F: Accept / PS_RDY
  M->>B: Read BQ25792 VBUS ADC
  M->>F: Read FUSB302B VBUS comparator
  M->>B: Configure charge path
  M->>B: Assert CHARGE_REQ
```

## 2. FUSB302B 的职责

FUSB302B 负责 Type-C CC 检测、方向与角色相关检测、BMC PD PHY、CRC、TX/RX FIFO、GoodCRC 自动响应以及部分重试和复位辅助。其 VBUS comparator/DAC 只用于检测和测量，不是 VBUS OVP、load switch 或充电限流器。

FUSB302B 不负责完整的 PD policy。PD message 的选择、状态转换和功率策略由 ESP32 固件完成。

## 3. ESP32 PD policy engine

固件覆盖：

- unattached、attach、detach 和方向识别；
- Sink/Source 能力读取与 PDO 选择；
- Request、Accept、Reject、Wait、PS_RDY；
- Message ID、GoodCRC、超时、Soft Reset、Hard Reset 和重试；
- VBUS 达标确认与异常回退；
- detach、brownout、VBUS 异常时关闭充电请求；
- 协商结果与单体过压许可和焊接状态的联锁。

FUSB302B 的 TX/RX FIFO 由 I²C 访问，`INT_N` 为开漏输出，配置外部上拉并处理 FIFO 溢出、总线恢复和异常中断。

## 4. 充电联锁

```text
FUSB302B + ESP32 PD policy
  ├─ VBUS actual check
  ├─ charger configuration
  └─ assert CHARGE_REQ only after checks pass

CELL1_OV_N ─┐
CELL2_OV_N ─┼─ AND(gate 1) → CELLS_OK ─┐
                                      ├─ AND(gate 2) → CHARGE_OK ─┬─ buffer(gate 3) → TPS2553_EN（高有效）
CHARGE_REQ ───────────────────────────┘                           └─ buffer(gate 4) → BQ_CE_DRV → Q_CE 反相级 → BQ25792 CE（低有效）
```

PD 协商成功不等于允许充电。VBUS 实测（BQ25792 VBUS ADC + FUSB302B comparator）、BQ25792 配置以及单体/温度检查通过后，固件才置位 `CHARGE_REQ`；硬件再用 `CELLS_OK AND CHARGE_REQ` 生成 `CHARGE_OK`，分别经门 3/4 缓冲成 `TPS2553_EN` 和 `BQ_CE_DRV`，其中 `TPS2553_EN` 高有效，`BQ_CE_DRV` 经 Q_CE（NX7002BKWX）反相级驱动低有效 `BQ25792 CE`（完整拓扑见 [balancing-and-ovp.md](balancing-and-ovp.md) §1.2）。`CELL1_OV_N`/`CELL2_OV_N` 不经过固件，直接参与 `CELLS_OK` 的硬件切断。FUSB302B 不得绕过现有单体过压硬件切断链路。

## 5. 电压档位

方案 B 请求 5 V、9 V、12 V 档位；实际 PDO 由适配器能力决定。固件记录选择的 PDO、实际 VBUS、BQ25792 状态和降级原因。5 V 输入时充电电流和升压能力按 [charging.md](charging.md) 的功率预算执行，不把 PD 请求电压当作已确认的 VBUS。

非 PD 12 V 直接输入不进行 PDO 请求，也不要求 FUSB302B 的 Type-C CC attach；固件以 BQ25792 VBUS ADC（共享 VBUS 时再用 FUSB302B VBUS comparator 交叉确认）实测 VBUS 为 12 V 或 5 V 后，再按相同的 BQ25792 配置和硬件许可流程置位 `CHARGE_REQ`。USB-C 非 PD 路径仍可由 FUSB302B 检测 CC attach，但不要求 PD 消息。

## 6. 保护行为

| 事件 | 动作 |
| --- | --- |
| attach 失败 | 保持充电关闭 |
| Source Capabilities 不含请求档位 | 选择安全降级档或保持关闭 |
| Request 被 Reject/Wait | 按策略重试或保持关闭 |
| VBUS 未达到请求档位 | 关闭充电请求，记录故障 |
| detach / Hard Reset | 立即关闭充电请求，等待重新协商 |
| 单体过压 | 由硬件许可逻辑切断，不等待 PD 固件 |
| ESP32 reset/brownout | 外部默认偏置关闭充电与 driver |

## 7. 硬件要求

- FUSB302B 供电使用 3.3 V，VBUS 输入按数据手册要求做过压保护；
- CC 走线远离焊接功率回路和栅极回路；
- SDA/SCL 使用明确上拉，`INT_N` 单独上拉到 3.3 V；
- VBUS 保留保险、反灌保护和必要的 load switch/OVP；
- FUSB302B、BQ25792 和 ESP32 的 I²C 地址、复位和掉电状态完成总线级核对。

## 8. 验收标准

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 5/9/12 V PDO | 使用 5/9/12 V PD 适配器协商 | 请求档位与实际 VBUS 一致 |
| 非 PD 12 V 输入 | 使用非 PD 12 V 电源，不进行 PDO 协商 | VBUS 实测确认后允许充电；5 V 输入同样能工作 |
| detach during charge | 运行中拔出 USB-C | 充电请求及时关闭 |
| Hard Reset | 注入协议异常或使用测试器 | 关闭充电并可重新协商 |
| VBUS 异常 | 限压/限流电源与异常适配器 | 不允许过充、不触发 brownout |
| FIFO/总线恢复 | 模拟中断延迟和 I²C 锁总线 | policy engine 可恢复 |
