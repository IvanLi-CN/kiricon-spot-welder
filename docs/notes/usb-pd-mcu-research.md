# 国产低价 USB PD + ADC + 比较器 + NMOS 控制 MCU 调研

检索日期：2026-12-16。目标是寻找国内可采购、同时具备 USB Type-C/PD、ADC、模拟比较器以及 NMOS 控制能力的 MCU，并优先考虑 Rust。此前已讨论过的 WCH `CH32M030`、`CH32M103`、`CH32L103`、`CH32X035`、`CH32V203` 和 GD32F303 不再作为本轮候选。这里把“NMOS 驱动”限定为栅极输出可高于 MCU 逻辑供电的高压/电荷泵 NFET gate driver，不接受普通 3.3 V PWM；片上比较器也不等于完整的功率级过流关断链路。

## 结论

本轮没有找到一个同时满足“可编程 MCU、USB PD、通用 ADC、通用比较器、超过逻辑供电的外部 NMOS 栅极驱动、已有中国现货低价证据、Rust 可用”的新型号。`Infineon EZ-PD PMG1-S2/S3` 是最值得继续索取完整数据手册并核实的 MCU 架构候选；当前一手资料已确认其可编程 MCU/USB-PD 软件生态，但 ADC、通用 comparator、NFET gate-driver 电气参数和中国报价仍为 `unknown`，不能把搜索摘要当作硬条件通过。

已验证的最强近似项是 TI `TPS25751S`：它具备 USB PD、ADCIN 电压/配置采样、电源路径 OVP/RCP 和超过 3.3 V 的外部 NFET gate driver，但它是由外部 MCU 通过 I²C 控制的 standalone PD controller，不是可编程 MCU；ADC 不是通用 ADC，OVP/RCP 也不是用户通用 comparator。它只能作为“PD 控制器 + 外部 MCU”的 companion IC。

## 二次筛选：排除已看过的 WCH/GD32 后

下面把新器件按证据强度列出；`unknown` 表示没有拿到足够的一手资料，不表示功能不存在。

| 候选 | USB PD | ADC | 比较器/保护 | 高压外部 NMOS gate | MCU/Rust | 中国价格与结论 |
| --- | --- | --- | --- | --- | --- | --- |
| Infineon EZ-PD PMG1-S3 `CYPM1311-48LQXI` | **Pass**：官方 BSP/SDK 明确对应 USB-PD 可编程 MCU | unknown | unknown | unknown | MCU **Pass**；无官方 Rust 支持 | 未核实中国现货或可靠低价；最值得索取完整数据手册后验证 |
| Infineon EZ-PD PMG1-S2 `CYPM1211-40LQXIT` | **Pass**：官方 BSP/SDK 明确对应 USB-PD 可编程 MCU | unknown | unknown | unknown | MCU **Pass**；无官方 Rust 支持 | 未核实中国现货或可靠低价；次于 S3 |
| Infineon EZ-PD PMG1-S3 DRP `CYPM1321-97BZXI/T` | **Pass**：官方双角色评估板资料明确 PD DRP | **unknown** | **unknown** | **unknown** | MCU **Pass**；无官方 Rust 支持 | 未核实价格；封装和资源更偏双端口方案 |
| TI `TPS25751SRSMR`（S 变体） | **Pass**：PD 3.1 控制器/PHY | **Limited**：ADCIN1/2 是启动配置/电压采样，不是通用 MCU ADC | **Limited**：OVP/RCP 是电源路径保护，不是用户通用 comparator | **Pass**：两个外部 NFET gate、charge pump、6–12 V VGS | **Fail**：standalone I²C 控制器，不是 MCU | TI 标为 ACTIVE 但 OUT OF STOCK、无价格；只能作外部 MCU 的 companion IC |
| TI `TPS25751DREFR`（D 变体） | **Pass** | **Limited** | **Limited** | **Fail**：PPHV 是内部 power path，不是任意外部 NMOS gate 输出 | **Fail** | TI 标为 ACTIVE 但 OUT OF STOCK、无价格；不满足本题 NMOS 条件 |
| TI `TPS25750S` | **Pass** | **Limited** | **Limited** | **Pass**：外部 NFET gate/charge pump | **Fail** | 技术上近似 S 变体，但 TI 已标记不建议新设计 |
| Hynetek `HUSB363/HUSB363A` | unknown | unknown | unknown | unknown | unknown | 官方页面跳转登录/CAPTCHA；没有公开完整数据手册、料号价格或 Rust 证据，排除 |

### 最强的已验证近似项：TPS25751S

TI 数据手册对 `TPS25751S` 明确给出 `GATE_VBUS/GATE_VSYS` 外部 N 沟道栅极驱动、charge pump、6–12 V gate-to-source 导通驱动和 40 V gate 引脚绝对最大额定值；同时有 ADCIN1/2 以及电源路径 OVP/RCP 保护。它解决了“栅极不能只靠 MCU 逻辑电平”的硬约束，但 ADC 不是通用 MCU ADC、比较器不是用户可路由 comparator，而且它由外部 MCU 通过 I²C 配置。因此它不是 `CH32M030` 的 MCU 替代，只是目前证据最完整的“PD + 高压外部 NFET gate + 外部 MCU”组合件。

- [TI TPS25751 产品页](https://www.ti.com/product/TPS25751)
- [TI TPS25751 数据手册](https://www.ti.com/lit/gpn/tps25751)
- [TI `TPS25751SRSMR` 订购页](https://www.ti.com/product/TPS25751/part-details/TPS25751SRSMR)

### 变体边界：TPS25751D 与 TPS25750S

`TPS25751D` 的 `PPHV` 是内部 20 V/5 A power-path switch，不是任意外部 NMOS gate 输出；因此即使 PD、ADCIN 和 OVP/RCP 通过，也不满足本题的高压外部 NMOS 条件。`TPS25750S` 技术上接近 `TPS25751S`，但 TI 已标为不建议新设计，只能作为 legacy 参考，不能作为优先采购项。

- [TI TPS25751D 订购页](https://www.ti.com/product/TPS25751/part-details/TPS25751DREFR)
- [TI TPS25750 产品页](https://www.ti.com/product/TPS25750)
- [TI TPS25750 数据手册](https://www.ti.com/lit/ds/symlink/tps25750.pdf)

### 最值得继续核实的 MCU：PMG1-S2/S3

Infineon 官方 BSP 仓库确认以下精确料号属于 PMG1 可编程 MCU/USB-PD 软件生态：`CYPM1211-40LQXIT`、`CYPM1311-48LQXI` 和双角色方案 `CYPM1321-97BZXI/T`。但本轮无法稳定取得对应完整数据手册的 ADC、通用 comparator、NFET gate-driver 电气参数和中国分销报价，所以不能把宣传页或搜索摘要当成硬条件通过。它们的 Rust 路线只能是自建 Cortex-M PAC/寄存器绑定，并通过 C ABI 复用官方 PD 栈；没有官方 Rust HAL，工程风险显著高于现成的 Rust MCU HAL。

- [PMG1-S2 官方 BSP](https://github.com/Infineon/TARGET_PMG1-CY7112)
- [PMG1-S3 官方 BSP](https://github.com/Infineon/TARGET_PMG1-CY7113)
- [PMG1-S3 双角色官方 BSP](https://github.com/Infineon/TARGET_EVAL_PMG1_S3_DUALDRP)

### 对本项目的决策

如果“必须是 MCU”且“必须片内高压驱动 NMOS”，本轮没有足够一手证据证明新的非 WCH/GD32 候选可直接替换 `CH32M030`；应先向 Infineon 索取 PMG1-S2/S3 的完整 datasheet、gate-driver 直流/峰值电流和中国报价，再决定是否打样。如果可以接受“PD 控制器 + 外部 MCU”，`TPS25751S` 是硬件能力最明确的近似路线，但仍需外部 ADC、通用 comparator/故障锁存和 Rust MCU。

无论选择 PMG1 还是 TPS25751S，都不能因资料写有 “NFET gate driver” 就假设其能驱动点焊机千安级并联功率 MOSFET。必须实测或核对栅极峰值源/灌电流、总栅极电荷、驱动电压、UVLO/OVP/OTP、故障关断时间、并联数量和热设计；这些验证通过前，现有 `UCC27624` 外部 driver 和独立 comparator/latch 不能删除。

## 已看过的基线（不作为本轮新增候选）

此前已研究过的 WCH/GD32 器件仍保留在旧记录中，避免重复搜索。它们的主要结论是：`CH32M030` 功能最接近目标但 Rust 生态弱；`CH32X035`、`CH32L103` 价格和 Rust 生态较好但没有高压外部 NFET 预驱，必须搭配外部 gate driver；`CH32M103` 的预驱面向三相电机，不能直接等价为点焊机 gate driver。

## 采购前确认

- 向 Infineon 索取并核对具体后缀的完整数据手册：ADC 通道/分辨率、CMP 是否通用可路由、NFET gate-driver 输出电压、直流/峰值源灌电流、死区、故障输入和 UVLO。
- 向供应商确认当前批次、原厂包装、可追溯性、库存、MOQ 和真实阶梯价；网页价格与库存会变动。
- 将 `TPS25751S` 视为外部 MCU 的 companion IC，不要把 ADCIN 或 OVP/RCP 当作通用 MCU ADC/CMP。
- 对点焊机验证总栅极电荷、并联 MOSFET 数量、驱动回路、故障关断时间、外部 comparator/latch、UVLO/OVP/OTP 和热设计；“高压 NFET gate driver”本身不代表能驱动千安级点焊功率级。
- Rust 方案先实测 USB-PD attach、Source/Sink/DRP、Hard Reset、ADC DMA、CMP 到定时器触发、PWM 死区和复位默认关闭状态，再决定是否用于量产。
