# 总体设计

## 1. 方案 B 系统架构

本设计保留方案 A、B、C 三套装配方案。下图展示方案 B 的 MCU、PD 和功率控制连接；方案 A 的 MCU、UART、USB-C/PD 和片上过流刹车见 [方案 A MCU 设计](mcu-a.md)，方案 C 使用 CH32M030 加 I²C OLED 并复用方案 A 的 CH32M030 功率/控制部分。三套方案共用点焊功率级、储能、均衡和单体过压硬件保护；放电路径的过流保护实现按方案区分。

```mermaid
flowchart LR
  IN_USB["USB-C PD 5-12V"] --> CHG["BQ25792<br/>升降压充电"]
  IN_12V["非 PD 12V/5V 直接输入"] --> CHG
  CHG --> CAP["2S 825 F<br/>5.9 V"]
  CAP --> OVP["BW6103 ×2<br/>过压保护"]
  CAP --> BAL["16 Ω 阵列<br/>均衡"]
  CAP --> SW["4× HYG006<br/>放电开关"]
  MCU["ESP32-S3<br/>MCPWM"] -->|WELD_PWM_A/B| DRV["外部 MOS driver"]
  MCU -->|DRIVER_EN_REQ| PROT["用户交互板保护<br/>LM393DGKR + 锁存 + SN74LVC1G11"]
  PROT -->|DRIVER_EN_SAFE| DRV
  PROT -->|OC_FAULT_MON| MCU
  HALL["焊笔线夹具<br/>DRV5055A4 ×2"] --> PROT
  DRV --> SW
  MCU -->|I²C| CHG
  MCU -->|I²C| PD["CH224Q<br/>PD sink"]
  PD --> IN_USB
  SW --> PEN["焊笔 60 cm / 25 mm²"]
  PEN --> WORK["镍带 / 复合带"]
  OVP -->|HIZ 停充| CHG
```

BQ25792 的 `INT#`（pin 21）不连接，充电状态和故障通过 I²C 每 50 ms 轮询；不使用中断跨板。

电源树与各轨电压见 [power.md](power.md)（3V3 共用，栅极电源按方案区分）；方案 B 的 PD 协议与联锁见 [pd.md](pd.md)，方案 A/C 的 PD 实现见 [mcu-a.md](mcu-a.md)。

## 2. 能量预算

| 项 | 值 |
| --- | --- |
| 电容组 | 825 F（2 × 1650 F 串联） |
| 额定 / 工作点 | 6.0 V / 5.9 V |
| 储能 | **14 360 J** |
| 单焊点入焊点能量 | 10–17 J |
| 单焊点取出电荷 | 5.8–8.4 C（含预焊段） |
| 单焊点压降 | 7–10 mV |
| 5.9 → 2.5 V（VSYSMIN）可焊 | 约 245–393 点（35 J/点约 337 点；实际阈值由工艺试验确定） |
| 焊一个 4S 电池组（18 点） | 压降 0.13–0.18 V |

## 3. 电流口径

**电流不是可设定量。** 电容放电时 $I = V/(R_{\text{环路}} + R_{\text{焊点}})$，能调的只有电压和脉宽。

| 口径 | 回路 | 电流 |
| --- | --- | --- |
| **短路电流** | 两针直接短接，2.67 mΩ | 约 2210 A |
| **焊接电流** | 焊点电阻串入，4–5 mΩ | 900–1400 A |

两者不能混用。讨论"能不能焊透"时用焊接电流；讨论"设备能力"时用短路电流。详见 [notes/current-and-energy.md](../notes/current-and-energy.md)。

## 4. 回路电阻预算

目标：两针短接时总回路 **≤3 mΩ**。社区三个项目的实测区间是 2.5–3.3 mΩ。

| 环节 | 预算 | 要求 |
| --- | --- | --- |
| 电容 ESR（两只串联） | **0.56 mΩ** | 单体 0.28 mΩ（DC，官方 max） |
| MOSFET 阵列 | **0.1125 mΩ** | 4 只 HYG006N04LS1TA 并联，Vgs=10 V 规格点 |
| 铜排 + 电极杆 | 0.5–1.0 mΩ | 铜排 ≥15 mm² |
| 电极接触（2 处） | 0.5–1.0 mΩ | 手持或弹簧压紧，接触面干净 |
| 焊点体电阻 | 由材料与电极形状决定 | — |

上表按 `Vgs = 10 V` 规格点计。方案 B 的 `UCC27624` VDD 直接使用 `VBUS`（12 V 标称 / 5 V 兼容）：12 V 输入按 @10 V 规格保守计算，5 V 输入时按 @4.5 V 规格重新核算 `Rds(on)`、回路电阻和短路电流；方案 A/C 的 CH32M030 内部 `VDD8` 约 8 V，需按 8 V 或 @4.5 V 规格重新核算。详见 [power.md](power.md) 与 [gate-drive.md](gate-drive.md)。

追求低回路电阻的理由是**能量效率**，不是凑电流：焊点分到的能量比例为 $R_{\text{焊点}}/(R_{\text{环路}} + R_{\text{焊点}})$。环路 2.67 mΩ 时约 45%，环路 5 mΩ 时降到 29%，环路 10 mΩ 时只剩 17%。

电极接触、铜排与焊线是唯一能靠结构改善的部分。堆电容或加大容量都无法降低这三项。

## 5. 脉冲策略

两段式脉冲：预焊段 + 主焊段，间隔 0.3–0.5 ms。步进 0.1 ms，范围 0.2–20 ms。

| 段 | 作用 | 典型值 |
| --- | --- | --- |
| 预焊 | 去除氧化层、建立稳定接触 | 1 ms |
| 间隔 | 让接触电阻稳定 | 0.3–0.5 ms |
| 主焊 | 形成熔核 | 1.5–6 ms（从 2 ms 起试） |

社区实测：0.2 mm 镀镍钢带用 1 ms + 3 ms 效果好，焊点不发黑，可撕裂破洞；0.12 mm 镍钢片用 1 ms + 4 ms + 4 ms 牢固。0.1 mm 镀镍 + 0.1 mm 紫铜用 5 ms + 10 ms 也只单边焊上，5 ms + 8 ms 完全焊不上——**铜系材料靠加大电流，不靠延长脉宽**。

0.3 mm 铜镍复合带无开源实测，属空白。焊核熔化需 5.2 J，计入散热损失后需输入 10–17 J；在 2.6–5.2 kW 的焊点功率下对应 **2–6.5 ms**。初始试焊区间取 1.5–6 ms，**从 2 ms 起步**：低内阻下 2–3 ms 即可能足够，6 ms 只在最差环路 + 最高能量时才用得上。以撕开测试定参。

## 6. 模块索引

| 模块 | 文档 |
| --- | --- |
| 电容组、放电开关、铜排、泄放 | [energy-storage.md](energy-storage.md) |
| 充电 | [charging.md](charging.md) |
| 均衡与过压保护 | [balancing-and-ovp.md](balancing-and-ovp.md) |
| 控制与脉冲 | [control.md](control.md) |
| USB PD | 方案 B：[pd.md](pd.md)；方案 A/C：[mcu-a.md](mcu-a.md) |
| 显示：SPI 引脚、背光、刷新 | [display.md](display.md) |
| 栅极驱动、续流 | [gate-drive.md](gate-drive.md) |
| 电流采样与自校准 | [current-sense.md](current-sense.md) |
| 焊笔、焊针、压紧 | [welding-head.md](welding-head.md) |
| 输入电源 | [power.md](power.md) |
| 触发与联锁 | [trigger-and-interlock.md](trigger-and-interlock.md) |
| PCB 布局与 EMC | [pcb-layout.md](pcb-layout.md) |
