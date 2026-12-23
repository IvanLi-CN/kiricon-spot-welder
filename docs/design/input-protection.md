# VBUS 输入保护设计

本文实现已锁定的 `TPS259470ARPWR` eFuse，包含拓扑、外围器件、参数计算和首板验证；器件选型对比见 [VBUS 输入保护选型](../selection/input-protection.md)，PCB 布局见 [PCB 布局](pcb-layout.md) §9.2。

## 1. 拓扑

`VBUS_UNSAFE` 和 `VBUS` 是两个独立网络。`VBUS_UNSAFE` 是连接器侧和 eFuse 输入侧，`VBUS` 是 eFuse 输出后的受保护母线。eFuse 必须位于连接器与所有板内负载之间；不得把 BQ25792、TPS62933、UCC27624、CH32 或 PD sink 控制器接在 eFuse 之前，否则 3V3 buck 体二极管或 BQ25792 OTG 的反灌会绕过 eFuse。

```text
USB-C VBUS / 12V 输入（VBUS_UNSAFE）
  │
  ├── D16 TVS ── GND
  │
  ├── C_IN 10 µF + 100 nF ── GND
  │
  └── U_VBUS pin 5 (IN)
              │
            TPS259470ARPWR
              │
            pin 6 (OUT)
              │
            VBUS
              ├── C_OUT 现有 VBUS 电容组
              ├── BQ25792 VBUS
              ├── TPS62933DRLR VIN
              ├── UCC27624DGN VDD（方案 B）
              ├── CH32M030 VHV（方案 A/C）
              └── PD sink 控制器 VHV/VBUS（方案 B）
```

UVLO/OVLO 使用同一组三电阻分压：

```text
VBUS_UNSAFE ── R1 390 kΩ ──┬── EN/UVLO (pin 1)
                       └── R2 110 kΩ ──┬── OVLO (pin 2)
                                       └── R3 47 kΩ ── GND
```

其余引脚：

```text
ILM (pin 9) ── RILM 750 Ω ── GND
DVDT (pin 7) ── C_DVDT 2.2 nF ── GND
ITIMER (pin 10) ── C_ITIMER 2.2 nF ── GND
FLT (pin 4) ── 可选 10 kΩ 上拉到 3V3，接 MCU GPIO 或测试点
AUXOFF (pin 3) ── 不用时悬空
GND (pin 8) ── GND
```

## 2. 外围器件清单

| 位号 | 器件 | 值/型号 | 连接 | 作用 |
| --- | --- | --- | --- | --- |
| U_VBUS | TPS259470ARPWR | QFN-10 2×2 | pin 5 IN=`VBUS_UNSAFE`，pin 6 OUT=`VBUS`，pin 8 GND | VBUS 主保护 |
| R1 | 电阻 1% | 390 kΩ | `VBUS_UNSAFE` → EN/UVLO | UVLO/OVLO 上臂；满足反接保护 ≥350 kΩ 建议 |
| R2 | 电阻 1% | 110 kΩ | EN/UVLO → OVLO | UVLO/OVLO 中间电阻 |
| R3 | 电阻 1% | 47 kΩ | OVLO → GND | OVLO 下臂 |
| RILM | 电阻 1% | 750 Ω | ILM → GND | 限流 4.45 A 典型 |
| C_DVDT | 电容 50 V | 2.2 nF | DVDT → GND | 输出软启动，12 V 约 13 ms |
| C_ITIMER | 电容 50 V | 2.2 nF | ITIMER → GND | 过流消隐约 2 ms |
| C_IN | 电容 50 V | 10 µF + 100 nF | `VBUS_UNSAFE` → GND | eFuse 输入本地去耦，100 nF 贴 pin 5 |
| C_OUT | 现有 VBUS 电容组 | 22 µF×3 + 10 µF + 100 nF（目标均 50 V） | `VBUS` → GND | eFuse 输出及后级去耦；`C5` 必须补 50 V 料号 |
| D16 | TVS | 22 V 工作、IEC 61000-4-2 器件；按实际 Ipp 的 Vc 确认 eFuse 输入 <28 V（如 TDS2211P，需核实） | `VBUS_UNSAFE` → GND | 连接器侧浪涌/ESD 钳位；12 V 工作 TVS 不适用于 eFuse 前。SMF20A（VRWM=20 V，Vc=32.4 V @ 额定 Ipp）不能保证 <28 V；SMF20A 标称 IEC 61000-4-2 ±30 kV，若保留需按实际 ESD/浪涌实测 eFuse 输入峰值 |
| R_FLT | 电阻 1% | 10 kΩ，可选 | FLT → 3V3 | 故障状态上拉；不用 FLT 时可省 |
| TP1–TP3 | 测试点 | — | `VBUS_UNSAFE`、`VBUS`、FLT | 首板验证 |

`C_OUT` 复用现有 `VBUS` 电容组，不在 eFuse 输出再重复增加大容量电容；eFuse 输出端另放 100 nF 高频去耦。`C_IN` 的 10 µF 是 eFuse 输入侧本地电容，不能与后级 `VBUS` 电容合并。

## 3. 参数计算

### 3.1 UVLO / OVLO

三电阻分压使用 TPS25947 的 `VUVLO(R)=1.2 V`、`VOV(R)=1.2 V`：

$$V_{IN,UV}=1.2\times\frac{R1+R2+R3}{R2+R3},\qquad V_{IN,OV}=1.2\times\frac{R1+R2+R3}{R3}$$

取 `R1=390 kΩ`、`R2=110 kΩ`、`R3=47 kΩ`，总阻值 547 kΩ：

- 欠压锁定：$1.2\times547/157\approx\mathbf{4.18\ V}$，5 V 输入可正常导通。
- 过压锁定：$1.2\times547/47\approx\mathbf{13.97\ V}$，高于 12 V + 5% = 12.6 V，15/20 V 输入时切断。
- 12 V 时分压电流约 21.9 µA，高于 20 倍引脚漏电（0.1 µA）要求；5 V 时约 9.1 µA，仍大于 2 µA。
- `R1=390 kΩ` 满足手册对反接场景“接输入侧的引脚上拉电阻 ≥350 kΩ”的建议。

20 V 误插时，EN/UVLO 和 OVLO 引脚电压约为 5.74 V 和 1.72 V，低于绝对最大 6.5 V，但高于推荐工作上限 5 V / 1.5 V；eFuse 会在 13.97 V 先切断。若要求 20 V 故障期间引脚也严格落在推荐值内，可在 EN/UVLO 加 4.7 V 钳位并重新核算 UVLO；本设计 12 V 正常工作不需要该钳位。

### 3.2 限流

$$R_{ILM}=\frac{3334}{I_{ILIM}}$$

`RILM=750 Ω` 时 $I_{ILIM}\approx 4.45\ A$（手册表 3.96–4.84 A）。该值高于 12 V/3 A 和 5 V/3 A 的正常输入电流，并留出限流余量。

### 3.3 软启动与过流消隐

$$C_{DVDT}\approx\frac{2000}{SR_{V/ms}}$$

`C_DVDT=2.2 nF` 对应约 0.91 V/ms；12 V 上升约 13.2 ms，5 V 约 5.5 ms。按现有 VBUS 约 80–100 µF 估算，浪涌电流约 73–91 mA，远低于限流值。

`C_ITIMER=2.2 nF` 对应约 2 ms 过流消隐（按手册示例），允许 BQ25792/TPS62933 启动瞬间的短时电流而不误跳闸；持续过流超过消隐后进入限流/故障。

### 3.4 反向与 ESD

TPS25947 内部 ESD 额定为 HBM ±2 kV、CDM ±500 V，属于器件级 ESD，不是 IEC 61000-4-2 接口级 ESD。连接器侧 ESD/浪涌仍由 `D16` 承担。TVS 的钳位电压 $V_C$ 是在额定 $I_{PP}$ 下测得，天然高于 $V_{RWM}/V_{BR}$，不能把 $V_C$ 与标称输入直接比较；评估条件是项目实际 ESD/浪涌电流下 `D16` 两端电压不超过 TPS25947 的 28 V 绝对最大。`SMF20A` 的 $V_{RWM}=20\ V$、$V_{BR}=22.2\sim24.5\ V$、$V_C=32.4\ V$（额定 $I_{PP}$ 约 6.2 A），在额定浪涌下不能保证 eFuse 输入低于 28 V；SMF 系列数据手册标称 IEC 61000-4-2 ±30 kV（air/contact），但接口级钳位仍取决于实际电流波形和 V-I 曲线，不能仅凭 30 kV 等级保证 eFuse 输入 <28 V。若项目要求 IEC 61000-4-2 且要保证 <28 V，`D16` 应选 22 V 工作、按实际 $I_{PP}$ 的 $V_C$ 低于 28 V 的低钳位 TVS（如 TDS2211P，需核实其 V-I 曲线）；若只要求 12 V 正常和 20 V 误插、不要求接口级 ESD 余量，`SMF20A` 的 20 V 待机可以保留，但必须按实际 ESD/浪涌实测 eFuse 输入峰值并记录。不能把 12 V 工作 TVS 放在 eFuse 前：20 V 误插时 eFuse 在 13.97 V 切断后，TVS 仍跨在 20 V 输入上持续导通。

eFuse 的真反向电流阻断用于防止 BQ25792 OTG 误使能、3V3 buck 体二极管反灌或输入跌落时电池/超级电容向 USB-C 端口放电；它不是正常充电所必需，但作为 USB-C sink 和 825 F 储能组的端口保护保留。

## 4. 布局要求

布局要求统一放在 [PCB 布局](pcb-layout.md) §9.2，本文不重复展开。

## 5. 首板验证

| 项 | 方法 | 判据 |
| --- | --- | --- |
| UVLO | 5 V 输入缓慢上升/下降 | 约 4.18 V 导通；5 V 下稳定工作 |
| OVLO | 12 V 正常输入，升至 15 V/20 V | 约 13.97 V 切断输出；故障移除后自动重试 |
| 限流 | 12 V 输入，输出逐步加载至 5 A 以上 | 约 4.45 A 限流；输出电流被限制，不损坏后级 |
| 短路 | 输出短接 | 快速跳闸；无 eFuse/后级损坏 |
| 反向阻断 | eFuse 关断或输入跌落时，从 VBUS 侧加电压/带电超级电容 | `VBUS_UNSAFE` 无反向电压；反向电流被阻断 |
| 软启动 | 12 V 上电，测 `VBUS` 上升和输入浪涌 | 约 13 ms 上升；输入跌落/浪涌在预算内 |
| FLT | 触发过流/过压 | FLT 拉低；恢复后释放 |
| ESD/浪涌 | 连接器 VBUS 注入 ESD/浪涌 | 实测 D16 钳位后 eFuse 输入峰值 <28 V；eFuse 和后级不损坏；SMF20A 需实测确认 |
| 热 | 12 V/3 A 连续运行 | eFuse 温升在规格内，不触发热关断 |
| 20 V 误插 | 非 PD 20 V 输入 | OVLO 切断；EN/UVLO、OVLO 引脚电压低于绝对最大 6.5 V |

## 6. 依据

- [TI TPS25947 Datasheet SLVSFC9C](https://www.ti.com/lit/ds/symlink/tps25947.pdf)
- [VBUS 输入保护选型](../selection/input-protection.md)
- [供电架构](power.md)
- [PCB 布局](pcb-layout.md)
