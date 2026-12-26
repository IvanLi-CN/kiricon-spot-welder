# 栅极驱动电源选择

本文只记录方案 B 栅极驱动电源的选型边界与锁定结论；拓扑、外围器件、参数计算、布局和首板验收见 [栅极驱动设计](../design/gate-drive.md) 与 [供电架构](../design/power.md)。方案 A/C 由 CH32M030 内部 LDO 从 `VHV` 生成 `VDD8`，见 [mcu-a.md](../design/mcu-a.md) 3.1 节。

## 1. 锁定结论

方案 B 不增加独立栅极电源转换器。单颗 `UCC27624DGN` 的 VDD 直接使用 `VBUS`。原定输入为 12 V 标称，兼容非 PD 使用；5 V 输入必须能工作；VBUS 工作上限锁定为 12 V，不支持 15/20 V PDO，非 PD 输入也不得超过 12 V。

## 2. 选型依据

- `UCC27624` VDD 工作范围 4.5–26 V，12 V 和 5 V 输入均在范围内。
- 12 V 标称时 `Vgs = 12 V`，在 `HYG006N04LS1TA` 的 ±20 V 栅极耐压和 18 V 栅极钳位范围内；5 V 输入时 `Vgs = 5 V`，高于 UCC27624 的 4.5 V 工作下限。
- 非 PD 12 V 输入不依赖 PD 协商；CH224Q 只做 Type-C/PD sink 检测，不参与栅极供电。
- 栅极钳位器件锁定为 `MM5Z18V`（SOD-523，18 V）；该钳位仅适用于 VBUS ≤ 12 V，20 V 时栅极驱动输出持续高于击穿电压，不能使用。
- VBUS 输入保护由已锁定的 `TPS259470ARPWR` eFuse 承担；`D16` TVS 按当前网表保留 `SMF20A`，钳位/ESD 作为已知风险按首板实测确认，见 [VBUS 输入保护选型](input-protection.md) 与 [保护芯片选型](protection.md)。

## 3. 官方依据

- [外部栅极驱动器选型](gate-driver.md)
- [MOSFET 选型](mosfet.md)
- [栅极驱动设计](../design/gate-drive.md)
- [供电架构](../design/power.md)
- [TI UCC27624 Datasheet](https://www.ti.com/lit/ds/symlink/ucc27624.pdf)
