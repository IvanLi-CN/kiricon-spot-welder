# 外部栅极驱动器选型

本文只记录方案 B 的外部栅极驱动器器件选择与依据；拓扑、引脚、布局和验证见 [栅极驱动设计](../design/gate-drive.md)，许可逻辑和锁存见 [过流保护设计](../design/overcurrent-protection.md)。方案 A/C 不装配该器件。

## 1. 选定器件

**`UCC27624DGN`**，双通道低边 MOSFET driver，两路输出按 A/B 两组控制，每通道驱动两只并联 MOSFET，VSSOP-8 PowerPAD 封装。

| 位号 | 料号 | 封装 | 数量 |
| --- | --- | --- | ---: |
| U1 | `UCC27624DGN` | VSSOP-8 PowerPAD | 1 |

## 2. 选型依据

- 单颗双通道即可覆盖 Q1–Q4：OUTA 驱动 Q1/Q2，OUTB 驱动 Q3/Q4，控制按 A/B 两组，每通道驱动两只并联 MOSFET，不需要两颗驱动器。
- VDD 工作范围 4.5–26 V；方案 B 直接使用 `VBUS`（12 V 标称 / 5 V 兼容），12 V 时 `Vgs = 12 V`，5 V 时按 @4.5 V 规格复核。
- 每通道独立 `ENx`，适合做不依赖 MCU 的硬件许可。
- 5 A 典型峰值 source/sink，17 ns 典型传播延迟，覆盖本设计的栅极驱动需求。
- 输入和 enable 为 TTL 兼容；UVLO 时输出保持低。
- `ENx` 内部约 200 kΩ 上拉，悬空默认使能；具体外部下拉和许可连接见设计文档，选型阶段必须把该特性列为约束。

## 3. 官方依据

- [TI UCC27624 Datasheet](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
- [栅极驱动设计](../design/gate-drive.md)
