# 栅极驱动电源选择

本文只适用于方案 B；方案 A/C 由 CH32M030 内部 LDO 从 `VHV` 生成 `VDD8`，见 [mcu-a.md](../design/mcu-a.md) 3.1 节。

## 1. 选择

方案 B 不增加独立栅极电源转换器。单颗 `UCC27624DGN` 的 VDD 直接使用 `VBUS`。原定输入为 12 V 标称，兼容非 PD 使用；5 V 输入必须能工作。

## 2. 选型依据

- `UCC27624` VDD 工作范围 4.5–26 V，12 V 和 5 V 输入均在范围内。
- 12 V 标称时 `Vgs = 12 V`，在 `HYG006N04LS1TA` 的 ±20 V 栅极耐压和 18 V 栅极钳位范围内；按数据手册 @10 V 规格保守计算 `Rds(on)`。
- 5 V 输入时 `Vgs = 5 V`，高于 UCC27624 的 4.5 V 工作下限；`Rds(on)` 按 @4.5 V 规格上升（单管 0.61 mΩ typ / 0.75 mΩ max），满足“5 V 下能工作”的要求，但需按 5 V 工况复核损耗和 UVLO 余量。
- 非 PD 12 V 输入不依赖 PD 协商；CH224Q 只做 Type-C/PD sink 检测，不参与栅极供电。

## 3. 约束

- UCC27624 VDD 就近 10 µF + 100 nF；5 V 输入时实测栅极充电脉冲下 VDD 不低于 4.5 V。
- VBUS 工作范围锁定为 5–12 V；不支持 15/20 V PDO，非 PD 输入也不得超过 12 V。
- 每只 MOSFET 保留 18 V 栅极钳位，锁定为 `MM5Z18V`（SOD-523，18 V）；12 V 输入时验证栅极振铃不超过 ±20 V。该钳位不适用于 20 V VBUS：20 V 时栅极驱动输出持续高于击穿电压，稳压管和栅极电阻无法承受。
- VBUS 保险、反灌/OVP 和 BQ25792 电源路径保护保持有效。

## 4. 官方依据

- [外部栅极驱动器选型](gate-driver.md)
- [MOSFET 选型](mosfet.md)
- [栅极驱动设计](../design/gate-drive.md)
- [供电架构](../design/power.md)
- [TI UCC27624 Datasheet](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
