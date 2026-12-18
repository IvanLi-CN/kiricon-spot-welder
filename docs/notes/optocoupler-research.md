# 保护链路小型晶体管输出光耦研究

本文记录小型光耦的器件比较；当前单体报警转换器件已锁定为 UMW PC817C-S，电路值与样机验证仍待完成。比较时以单体侧 `BW6103` 的 `LED` 报警源约 5 mA 驱动光耦 LED 作为估算工况；PC817C-S 的实际 LED 电流由本地串联电阻设定并需核实。系统侧为 3.3 V 逻辑，光电晶体管输出通过 4.7 kΩ 上拉，生成 `CELLx_OV_N` 状态/联锁信号。4.7 kΩ 在 3.3 V 下的静态低电平灌电流约为 `3.3 V / 4.7 kΩ = 0.70 mA`。

## 结论摘要

- **已锁定：UMW PC817C-S ×2（每节一颗，SOP-4 表贴）。** `C` 档 CTR 200%–400%，条件 `IF=5 mA、VCE=5 V、Ta=25 °C`；引脚为 1=A、2=K、3=E、4=C。原厂手册：[UMW PC817](https://www.umw-ic.com/pdf/PC817D-S)。LED 限流电阻已锁定为每节 330 Ω、1%、0.125 W；系统侧低电平仍须验证。

- **可作为候选：** PC817/PC817X 系列、Everlight EL357N-G、Lite-On LTV-357T，以及 Toshiba TLP291/TLP293 这一类 4 引脚光电晶体管输出器件。它们的输出是光电晶体管集电极—发射极，不是带逻辑电源的高速逻辑光耦；在输入约 5 mA、3.3 V/4.7 kΩ 上拉的低速报警接口上，原则上都有足够的电流余量，但最终仍须按所采购等级的**最小 CTR、温度、老化和 VCE(sat)** 核算。
- **采购状态：** 本记录只反映器件选型锁定，不推断实时价格、库存或长期供货。
- **优先方向：** 若需要 SMD，优先比较 EL357N-G、LTV-357T、TLP293 的具体 SMD 订货后缀；若需要通孔验证板，比较 PC817、TLP291 等 DIP/通孔版本。封装后缀和 CTR 等级必须以实际制造商订货号 datasheet 为准，不能只写“PC817 等效”。
- **接口边界：** 高速逻辑光耦（例如 6N137、TLP2361 等）包含逻辑侧供电和逻辑输出，不能当作本表中的普通两端集电极开路光耦替代品；当前保护链路没有选择它们的理由。

## 候选总表

“5 mA/4.7 kΩ”一栏是针对本项目接口的工程判断，不是制造商对本项目的保证。制造商给出的 CTR 测试条件通常为 `IF = 5 mA、VCE = 5 V、Ta = 25 °C`；实际低电平设计要采用订货等级的最小 CTR，并检查其测试电流和 VCE 条件。

| 型号/系列 | 制造商原厂资料 | 封装（分开记录） | 输出类型 | 原厂 CTR 条件/范围要点 | 约 5 mA LED + 3.3 V/4.7 kΩ 适配性 | 当前状态 |
| --- | --- | --- | --- | --- | --- | --- |
| **UMW PC817C-S** | [UMW 原厂 PC817 数据手册](https://www.umw-ic.com/pdf/PC817D-S) | **SOP-4 表贴，-S 后缀；C 是 CTR 分档**，与 DIP-4 PC817C 不同。 | 普通 NPN 光电晶体管输出；pin 1=A、2=K、3=E、4=C。 | CTR 200%–400%，`IF=5 mA、VCE=5 V、Ta=25 °C`；3.3 V/4.7 kΩ 上拉可作为设计目标，需再验证饱和低电平与全温度余量。 | **锁定器件；电阻与样机验证未锁定** |
| PC817 / PC817X 系列 | [Sharp PC817X 系列资料入口](https://global.sharp/products/device/lineup/selection/opto/)；[onsemi 光耦产品资料入口](https://www.onsemi.com/products/standard-products/optoelectronics/phototransistor-opto-couplers) | **DIP-4 通孔**是常见基本形态；另有带鸥翼引脚的 **SMD/表面贴装 DIP-4** 订货变体，不能把两者视作同一封装。 | 普通 NPN 光电晶体管，通常为集电极/发射极两端输出；无逻辑侧 VCC。 | PC817 家族按 CTR 等级分档；典型 datasheet 条件是 `IF=5 mA、VCE=5 V、Ta=25 °C`，具体最小值随 A/B/C/D 或相应订货等级变化。 | **可作为候选。** 对最低 50% CTR 等级，5 mA 光电流估算下限约 2.5 mA，理论上高于 0.70 mA 上拉电流；仍须按实际等级的 VCE(sat)、温度和老化复核。 | 候选；未锁定 |
| EL357N-G | [Everlight 官方 4Pin SOP-DC 页面](https://www.everlight.com/photo_coupler_igbt_ssr/category-photo_transistor/4pin_sop_dc/) | **SOP-4 SMD**；Everlight 原厂页面明确写明 EL357N-G 为 4-pin small-outline SMD。不要将其写成 DIP-4。 | 红外 LED + 普通光电晶体管输出；集电极开路使用时不需要逻辑侧供电。 | 原厂系列 datasheet 按 CTR 档位给出，常见测试基准为 `IF=5 mA、VCE=5 V、Ta=25 °C`；具体 `-G` 后缀和 CTR 档位要以实际 PDF/订货号为准。 | **可作为候选。** 若所选档位最小 CTR 为 50%，在 5 mA 输入时相对 0.70 mA 上拉有约 3.6 倍静态电流余量；需按低 VCE、温度和寿命降额核算。 | 候选；未锁定 |
| LTV-357 / LTV-357T | [Lite-On 官方光耦产品入口](https://optoelectronics.liteon.com/en-us/product/Optocoupler/)；[Lite-On 官方 LTV-357T PDF 链接（若站点可访问）](https://optoelectronics.liteon.com/upload/download/DS-50-99-0002/LTV-357T.pdf) | **LTV-357：DIP-4 通孔系列**；**LTV-357T：SMD 版本/表面贴装订货后缀**。采购时必须核对脚型、包装和后缀，不能用裸型号替代。 | 普通 NPN 光电晶体管输出。 | LTV-357 系列 datasheet 以 `IF=5 mA、VCE=5 V、Ta=25 °C` 给出 CTR 分档/范围；实际订货的最小 CTR 由等级后缀决定。 | **可作为候选。** 采用 50% 最小 CTR 等级时，5 mA 输入的估算电流约 2.5 mA，超过 4.7 kΩ 上拉所需约 0.70 mA；仍应检查实际等级在 `VCE≈0.2–0.4 V` 的饱和条件。 | 候选；未锁定 |
| TLP291 | [Toshiba 官方晶体管输出光耦应用资料](https://toshiba.semicon-storage.com/info/docget.jsp?did=13437&prodName=TLP293)；[Toshiba 光电耦合器产品分类](https://toshiba.semicon-storage.com/ap-en/product/opto/photocoupler.html) | **DIP-4 通孔**版本；与 TLP293 的 SMD 版本分开，不因电气相近而混写。 | 普通 NPN 光电晶体管输出，无逻辑侧 VCC。 | Toshiba 原厂晶体管输出资料定义 `CTR=100×IC/IF`，并以 `IF=5 mA、VCE=5 V` 为通用基准；TLP291 的具体 CTR 等级/最小值必须查其订货号 datasheet。 | **可作为候选。** 其普通晶体管输出适合开集电极报警接口；仅在实际 CTR 最小值、VCE(sat) 和温度范围核算通过后使用。 | 候选；未锁定 |
| TLP293 | [Toshiba 官方晶体管输出光耦应用资料](https://toshiba.semicon-storage.com/info/docget.jsp?did=13437&prodName=TLP293)；[Toshiba 光电耦合器产品分类](https://toshiba.semicon-storage.com/ap-en/product/opto/photocoupler.html) | **SO-4/小型 SMD** 版本（以实际 TLP293 订货号封装图为准）；不要按 TLP291 的 DIP-4 采购。 | 普通 NPN 光电晶体管输出。 | Toshiba 原厂资料说明普通晶体管光耦的 CTR 与 `IF`、`VCE`、温度有关，通用示例条件为 `IF=5 mA、VCE=5 V`；具体 TLP293 CTR 档位以订货号 datasheet 为准。 | **可作为候选。** SMD 体积和普通开集电极输出符合接口方向；必须用所选档位的最小 CTR、饱和压降和全温度数据核算 0.70 mA 灌电流。 | 候选；未锁定 |

## 逐项工程判断

### PC817/PC817X

PC817 是经典四引脚普通光电晶体管系列；不要把“PC817”当成一个唯一电气等级。不同制造商、CTR 分档、温度等级和封装后缀的保证值可能不同。设计输入约 5 mA 时，应使用制造商给出的最低 CTR，而不是典型值；例如最低 CTR 为 50% 时，粗略电流能力为 `0.05 × 5 mA = 2.5 mA`，大于 4.7 kΩ 上拉的约 0.70 mA，但这只是基于 CTR 测试条件的初筛，不等于在所有温度和老化条件下的保证低电平。

### EL357N-G 与 LTV-357T

这两类器件是当前 SMD 方向较直接的比较对象：都应按普通光电晶体管接口使用，而不是按逻辑门使用。Everlight 原厂页面明确将 EL357N-G 归为 4-pin SOP-DC，并说明内部为红外发光二极管和 phototransistor detector。Lite-On 的 `T` 后缀应视为表面贴装订货变体来核对，不能把 LTV-357T 的封装机械尺寸与 DIP-4 版本混用。两者的最终取舍要看实际订货号的最小 CTR 档位、绝缘耐压、爬电距离、温度等级和 PCB 可制造性，而不是只看系列名称。

### TLP291 与 TLP293

Toshiba 原厂应用资料明确把晶体管输出光耦的 CTR 定义为 `IC/IF`，并指出其随 LED 电流、集电极—发射极电压和温度变化；资料给出的通用基准是 `IF=5 mA、VCE=5 V`。这正好与当前 BW6103 LED 报警源的电流量级对应，但不能把应用资料中的通用分布或代表曲线当成某个订货号的保证下限。TLP291（DIP/通孔方向）与 TLP293（SMD/小型方向）应按封装分别建料号和 footprint。

## 3.3 V/4.7 kΩ 接口核算边界

- 逻辑侧低电平所需集电极电流约为 `0.70 mA`；这是上拉电阻在晶体管充分导通时的最大静态电流。
- 用 `IF=5 mA` 和 `CTR_min=50%` 作初筛时，光电晶体管可提供的估算电流约为 `2.5 mA`，看起来有约 3.6 倍电流余量。
- 该余量不能直接替代最坏情况设计：CTR 测试条件常为 `VCE=5 V`，而实际低电平是接近饱和的低 VCE；温度、LED 电流容差、光输出老化、CTR 分档、漏电流和上拉电阻容差都要纳入复核。
- 若输出只接 ESP32-S3 GPIO 输入，4.7 kΩ 通常比高速接口更保守；但 `CELLx_OV_N` 同时参与硬件许可逻辑时，仍要验证复位/掉电期间的默认状态、光耦输出漏电和门级 VIH/VIL，而不能只看 MCU 读数。
- BW6103 LED 脚的实际电流应按 BW6103 数据手册和现有串联电阻/钳位网络实测或核算。本文使用“约 5 mA”作为比较条件，不把它写成 BW6103 的未经核实保证输出能力。

## 普通晶体管光耦与高速逻辑光耦的区别

| 类别 | 输出/供电特征 | 与当前链路关系 |
| --- | --- | --- |
| 普通光电晶体管输出：PC817、EL357N、LTV-357T、TLP291/TLP293 | 输出为光电晶体管 C-E；通常可做集电极开路；副边不需要逻辑电源；速度较低但足够做单体过压报警/状态联锁 | **可作为候选**，按 CTR、VCE(sat)、漏电、温度和故障默认态核算 |
| 高速逻辑光耦：6N137、HCPL-2631、TLP2361 等 | 副边通常需要 VCC，内部有比较器/逻辑级，输出是逻辑门或开集电极逻辑输出；具有明确传播延迟和高速规格 | **不作为当前候选**；它们不是普通无供电光电晶体管，增加供电和接口复杂度，当前报警链路没有高速需求 |
| 光伏/光继电器、模拟线性光耦 | 输出不是普通 C-E 光电晶体管，导通/线性和驱动方式不同 | **不混入本次候选**，除非后续需求改为模拟隔离或固态开关 |

## 采购与锁定口径

本记录只依据制造商原厂页面或 datasheet 入口整理电气类别、封装方向和核算方法；原厂页面没有明确实时库存时，不作“现货”“容易买到”或价格判断。型号名称相近也不表示 pinout、CTR 等级、封装和安规参数相同。

**已锁定：UMW PC817C-S。** 其他型号仍为备选比较项；在锁定前至少需要拿到拟采购完整订货号的原厂 datasheet，确认：封装/脚位、CTR 最小值及测试条件、`VCE(sat)` 测试电流、最大集电极电流、暗电流、绝缘耐压/爬电距离、工作温度、输入 LED 反向耐压，以及在 BW6103 实际 LED 电流下的低电平波形。

## 原厂资料清单

1. [Sharp optoelectronics product lineup（PC817 家族入口）](https://global.sharp/products/device/lineup/selection/opto/)
2. [onsemi phototransistor optocouplers product category](https://www.onsemi.com/products/standard-products/optoelectronics/phototransistor-opto-couplers)
3. [Everlight EL357N-G 原厂数据手册](https://everlightamericas.com/datasheets/EL357N-G.pdf)；[4Pin SOP-DC 官方分类页](https://www.everlight.com/photo_coupler_igbt_ssr/category-photo_transistor/4pin_sop_dc/)
4. [Lite-On optocoupler product entry](https://optoelectronics.liteon.com/en-us/product/Optocoupler/)
5. [Lite-On LTV-357T datasheet URL](https://optoelectronics.liteon.com/upload/download/DS-50-99-0002/LTV-357T.pdf)
6. [Toshiba transistor-output photocoupler application note / TLP293 document entry](https://toshiba.semicon-storage.com/info/docget.jsp?did=13437&prodName=TLP293)
7. [Toshiba photocoupler product category](https://toshiba.semicon-storage.com/ap-en/product/opto/photocoupler.html)
