# 栅极驱动电源选型

本文只适用于方案 B 的 10 V `GATE_VCC`；方案 A/C 由 CH32M030 内部 LDO 从 `VHV` 生成 `VDD8`，见 [mcu-a.md](../design/mcu-a.md) 3.1 节。

## 1. 选定器件

**选定 `TPS61089RNR`** 产生 `GATE_VCC = 10 V`，输入来自 `SYS/BAT = 2.5–6.04 V`。TPS61089 是 2.7–12 V 输入、4.5–12.6 V 输出的同步 boost；SYS 低于 2.7 V 时 boost 不启动，禁止焊接。峰值开关电流可通过 `RILIM` 设定，适合从低压储能轨产生独立栅极电源。

## 2. 设计目标

| 项 | 当前值 |
| --- | --- |
| VIN | SYS/BAT 2.5–6.04 V；低于 2.7 V 时 TPS61089 不启动 |
| VOUT | 10.0 V `GATE_VCC` |
| 负载 | 2× UCC27624DGN、四只 HYG006 gate 动态充放电 |
| 频率 | 按 TPS61089 `FSW` 网络和电感重新计算 |
| 峰值电流 | 按 gate charge、焊接重复率和启动浪涌计算，初始不超过 5 A limit |
| 输出保护 | TPS61089 内部 OVP/周期过流/热关断；外部 10 V TVS 或 zener 作为栅极电源钳位 |

## 3. 外围初值

| 元件 | 初值/要求 |
| --- | --- |
| 电感 | 2.2 µH 起始值，饱和电流和 DCR 按 TPS61089 工具/公式核算 |
| 输入电容 | ≥10 µF + 100 nF，紧贴 VIN/PGND |
| 输出电容 | 47–100 µF 低 ESR + 100 nF，紧贴 UCC27624 负载 |
| `RILIM` | 按目标峰值开关电流计算，初始设定不超过 5 A |
| `RFSW` | 按目标开关频率计算，不悬空 |
| EN | 接 `VIN`（始终使能，不使用 `POWER_ENABLE`） |
| 输出钳位 | 10–12 V 低电感钳位，按器件耐压和负载瞬态确认 |

这些是首板起始值，不是已完成的电源补偿设计。TPS61089 的 `COMP` 网络、输入/输出有效电容、热阻和 VDS/栅极负载阶跃必须按最终布局复核。

## 4. 连接边界

```text
SYS/BAT ── TPS61089RNR boost ── 10 V GATE_VCC
                                      ├─ UCC27624 U1 VDD
                                      └─ UCC27624 U2 VDD
ESP32 GPIO40 / hardware permit ───────→ UCC27624 ENA/ENB logic
```

`GATE_VCC` 不连接 ESP32 3V3，不从焊接 MOSFET drain/source 直接取电。UCC27624 的 VDD 去耦和 PowerPAD 地回流按 [gate-drive.md](../design/gate-drive.md) 执行。

## 5. 验收

| 项 | 方法 | 判据 |
| --- | --- | --- |
| 输出电压 | 空载、单发、连续 50 发 | 10 V 轨不超过 UCC27624/MOSFET 安全范围 |
| 负载瞬态 | 同屏测 U1/U2 VDD 与 gate | 不触发 UVLO |
| 启动默认态 | SYS 上电、ESP32 reset/brownout/download | driver EN 和 gate 保持低 |
| 热 | 最高 SYS、连续焊接 | TPS61089 不进入热保护 |
| 输出钳位 | 注入 comparator 关断 | GATE_VCC 无危险过冲 |

## 6. 官方依据

- [TI TPS61089 Datasheet SLVSD38C](https://www.ti.com/lit/ds/symlink/tps61089.pdf)
- [UCC27624 栅极驱动器选型](../selection/gate-driver.md)
- [栅极驱动设计](../design/gate-drive.md)
