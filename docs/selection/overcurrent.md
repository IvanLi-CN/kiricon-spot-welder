# 过流比较器与故障锁存选型

本文只记录方案 B 的器件选择与选型依据；方案 A/C 不装配这些器件，其过流保护由 CH32 片上 `CMP2 → TIM1` 完成，见 [方案 A MCU 设计](../design/mcu-a.md)。过流保护拓扑、阈值、逻辑方程和连接关系见 [过流保护设计](../design/overcurrent-protection.md)。

## 1. 选定器件

| 位号 | 料号 | 封装 | 职责 |
| --- | --- | --- | --- |
| H1/H2 | `DRV5055A4` ×2 | SOT-23-3 | 焊笔线夹具线性霍尔；H1_OUT/H2_OUT 在用户交互板平均为 HALL_ISENSE |
| UOC1 | `LM393DGKR` | VSSOP-8 | 双路比较器：A 路过流比较，B 路 HALL_LOW_REF 低电平/夹具失效检测 |
| UOC2A/UOC2B | `UMW SN74LVC1G00DBVR` ×2 | SOT-23-5 | 单路 2 输入 NAND，交叉 SR latch |
| UOC3 | `SN74LVC1G11DCKR` | SC-70-6 | 单路 3 输入正与门，driver permit |

## 2. 选型理由

- `DRV5055A4` ×2：3.3 V 供电、SOT-23-3 小封装、典型 7.5 mV/mT（3.3 V）和 ±176 mT 线性范围，覆盖约 47.9 mT @ 2000 A 的夹具磁场；20 kHz 带宽、传播延迟典型 10 µs（数据手册 VCC=5V 最大 130 µs；3.3 V 需实测确认）。A4 的磁体温度补偿典型 0.12%/°C（0.04–0.2%/°C）；本场景没有磁体，温度变化会直接改变灵敏度，若温度漂移成为问题，可评估 STC=0 的 Z4 变体，但当前锁定 A4。两颗反向侧装后平均，用于母线信号相加和外部均匀磁场相消。
- `LM393DGKR`：VSSOP-8、3.3 V 供电、双路开路集电极输出，约 1.3 µs 传播延迟；A 路作过流比较，B 路作低电平/夹具失效检测，两路输出并接成 `OC_GOOD`。相比 `TLV3501AIDBVR` 的 4.5 ns 和更高价格，LM393 的速度预计可覆盖本设计的点焊脉冲和保护余量，总延迟需首板实测确认，且封装小于 SOIC-8。其输入共模上限为 `VCC − 2 V`，3.3 V 时约 1.3 V，需按 3V3 最低电压复核。
- `UMW SN74LVC1G00DBVR` ×2：单路 NAND、SOT-23-5、单价低；两只器件即可构成交叉 SR latch。相比单颗双路 NAND，按当前采购价两颗更便宜。
- `SN74LVC1G11DCKR`：单路 3 输入正与门、SC-70-6，可直接实现三输入许可与逻辑，不需要额外器件扩展输入数。

## 3. 官方依据

- [TI DRV5055 Datasheet](https://www.ti.com/lit/ds/symlink/drv5055.pdf)
- [TI LM393 Datasheet](https://www.ti.com/lit/ds/symlink/lm393.pdf)
- [TI SN74LVC1G00 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g00.pdf)（与 UMW SN74LVC1G00DBVR 引脚/功能兼容的参考手册；采购料号为 UMW 版本）
- [TI SN74LVC1G11 Datasheet](https://www.ti.com/lit/ds/symlink/sn74lvc1g11.pdf)
