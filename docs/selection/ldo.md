# 3V3 电源选型

本文只记录 3V3 控制轨的选型边界、锁定结论和依据；拓扑、外围器件值、参数计算、布局和首板验收见 [供电架构](../design/power.md) §4、§9 与 [PCB 布局](../design/pcb-layout.md)。

本设计所有装配方案共用同一 3V3 控制轨：统一使用 `TPS62933DRLR` 从 VBUS 同步降压产生，不随 MCU 方案切换，也不存在其他 3V3 器件选型。

## 1. 选型边界

| 项 | 约束 |
| --- | --- |
| 输入 | VBUS 5/9/12 V；5 V 输入必须能工作 |
| 输出 | 3.3 V 控制轨；设计额定电流 **1 A**（最大负载预算 740 mA） |
| 器件能力 | 不按 TPS62933DRLR 器件最大 3 A 输出能力选型 |
| 供货 | 国内可购 |

3V3 负载预算与设计额定见 [供电架构](../design/power.md) §4.2。

## 2. 锁定结论

**锁定 `TPS62933DRLR`。**

`TPS62933DRLR` 是 TI 3.8–30 V 输入同步降压转换器，SOT583（DRL）封装，输出 0.8–22 V 可调，内部补偿，500 kHz 或 1.2 MHz 可选；第 7 脚为 `SS`，没有 PG。它给控制板的 MCU、显示、PD sink/模拟前端和逻辑负载提供 3V3 电源。

## 3. 依据

- [TI TPS62933DRLR Datasheet SLUSEA4D](https://www.ti.com/lit/ds/symlink/tps62933.pdf)
- [供电架构](../design/power.md)
- [方案 A MCU 设计](../design/mcu-a.md)
- [方案 B MCU 设计](../design/mcu-b.md)
