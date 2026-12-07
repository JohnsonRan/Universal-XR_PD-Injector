# V1 原理图与选型核对

本文记录仓库中[原生 EDA 工程](../hardware/easyeda/Quest3-PD-Injector/Quest3-PD-Injector.eprj3)的画法和评审发现，**不是已发布的生产 BOM**。当前两页原理图已绘制，PCB 尚未同步。更改电路时先改 EDA，再重导 BOM、网表和预览。

| 图页 | 内容 | 评审文件 |
|---|---|---|
| `Power_PD` | PD IN、输入保护、Buck/LDO、PD Source 和 EEPROM | [SVG](../hardware/schematic/Power_PD.svg) · [连线清单](../hardware/schematic/p1-connect.json) |
| `P1`（预览名 `HS_USB_Data`） | `J1` 到 `J3` 的 SuperSpeed、USB 2.0、ESD 及 `J3` 端口 | [SVG](../hardware/schematic/HS_USB_Data.svg) · [连线清单](../hardware/schematic/p2-connect.json) |

## 1. 核心器件（EDA 当前选型）

| 位号 | 型号 | 立创编号 | 作用 |
|---|---|---|---|
| `J1–J3` | `HC-TYPE-C-24P-DS10.0-CH2.75S-5A-04` | `C5342433` | PC IN / PD IN / XR OUT，全功能 USB-C 母座 |
| `J4` | `PZ254V-11-04P` | `C2691448` | EEPROM 烧录排针；板上烧录方式待确认 |
| `U1` | `CH224A` | `C42459160` | 固定请求 9 V，替代早期方案的 CH224K |
| `U2` | `TPS259474ARPWR` | `C3662807` | 自动重试版 eFuse，输入窗口、限流、防反灌 |
| `U3` | `TPS54302DDCR` | `C311983` | 9 V → 5 V Buck，`L1` 为 `MWSA0605S-100MT`（`C408467`，10 µH） |
| `U4` | `ME6211C33M5G-N` | `C82942` | 5 V → 3.3 V LDO |
| `U5` | `TPS25751DREFR` | `C30169739` | XR OUT PD Source，使用 D 版内置的 `PP5V` 与 `PPHV` |
| `U6` | `AT24C256C-SSHL-T` | `C6482` | 32 KiB EEPROM，7 位地址 `0x50` |
| `U7` | `HD3SS3220IRNHR` | `C701817` | PC 侧 UFP 方向检测及高速 MUX |
| `U8` | `TMUXHS4212RKST` | `C3009915` | XR 侧高速 MUX；不是早期候选的 HD3SS3212 |
| `D1–D4` / `D5–D6` | `TPD4E02B04DQAR` / `USBLC6-2SC6` | `C106794` / `C7519` | SuperSpeed / USB 2.0 ESD |
| `D7–D8` | `SMBJ12A` | `C10257` | PD IN / XR OUT 的 VBUS TVS；不替代 eFuse 的持续过压关断 |

## 2. 电源与控制网络

| 功能 | 当前原理图连接 | 评审要点 |
|---|---|---|
| PD 输入 | `U1.VHV`（1）和 `VBUS`（8）直连 `VBUS_IN_RAW`；`R11` 6.8 kΩ 从 `CFG1` 到 GND；CC 和 D+/D− 接 `J2` | 不沿用 CH224K 的串联供电电阻；`CFG2/3` 和 `PG` 未接。`LED2` 只表示输入 VBUS 有电 |
| eFuse 门限与浪涌 | `R24` 150 kΩ、`R12` 6.8 kΩ、`R22` 20 kΩ 分压到 `EN/UVLO` 与 `OVLO`；`R7` 1 kΩ ∥ `R14` 10 kΩ 到 `ILM`；`C3` 10 nF 接 `dVdT` | 名义设计值约 7.92 V / 10.61 V，限流约 3.67 A；不是实测值，也不是适配器能力识别。打样前复核器件容差与保护配合 |
| Buck / LDO | `U3.VIN` 和 `U3.EN` 接 `VBUS_9V_BUS`；`R23` 75 kΩ 与 `R13` 10 kΩ 设定 `5V_SYS`，名义约 5.07 V；`U4` 产生 `3V3_SYS` | Buck 没有由 `U1.PG` 使能。`LED1` 仅表示 `3V3_SYS` 建立 |
| PD 输出 | `U5.PPHV` 接 `VBUS_9V_BUS`，`PP5V` 接 `5V_SYS`，`VIN_3V3` 接 `3V3_SYS`；`VBUS`（32）和 `VBUS_IN`（24）接 `XR_VBUS` | `U5.DRAIN` **15 / 30 / 40** 仅互连到 **`TPS_DRAIN`**，不得并到 GND、VBUS 或其他电源铜皮；39 为 GND，不能与 40 混用 |
| 启动与 EEPROM | `ADCIN1` 经 `R5` 0 Ω 接 `LDO_3V3`，`ADCIN2` 接 GND。`LDO_3V3` 给 `U6` 和 I²C 上拉 `R9/R10`（4.7 kΩ）供电；`A0/A1/A2/WP` 接 GND | `J4` 顺序 `LDO_3V3 / GND / I2CC_SCL / I2CC_SDA`；当前未引出 `I2Ct`。烧录前看[供电与回读要求](tps25751d-gui-config-guide.md#3-烧录前检查) |
| 线缆方向 | `U5.GPIO0`（5）经 `CABLE_DIR` 连 `U8.SEL`（9）；`GPIO0–5` 各经 10 kΩ 下拉 | `U8.RSVD1/2`（1、10）接 `3V3_SYS`，`OEn` 接 GND；板上复测 CC1/CC2 与 SEL 的实际对应关系 |
| PC 侧 CC / VBUS | `U7.VDD5` 接 `5V_SYS`，`VCC33` 接 `3V3_SYS`；`PORT`、`ENn_CC`、`ENn_MUX` 接地，`ADDR` 未接；`PC_VBUS` 经 `R25` 到 `VBUS_DET` | `PC_VBUS` 不给整板供电；**`R25` 阻值冲突见下文** |

## 3. 高速方向核对

板内交叉 **`J1.RX → J3.TX`**、**`J3.RX → J1.TX`**。`R1/R2` 是下行 P/N，`R3/R4` 是上行 P/N；四颗都是 0402 0 Ω。实际网名可从[第二页连线清单](../hardware/schematic/p2-connect.json)查找。

| 数据方向 | `J1` / `U7` | 板内网络 | `U8` / `J3` |
|---|---|---|---|
| PC → Quest 3 | `J1.RX1/RX2` → `U7.RXp/n` | `R1/R2` → `INT_DN_P/N` | `U8.A0` → `B0`（TX1）或 `C0`（TX2）→ `J3.TX` |
| Quest 3 → PC | `U7.TXp/n` → `J1.TX1/TX2` | `INT_UP_P/N` → `R3/R4` | `J3.RX` → `U8.B1`（RX1）或 `C1`（RX2）→ `A1` |
| USB 2.0 | `J1.A6/B6`、`J1.A7/B7` | `USB2_DP` / `USB2_DN`，不经过 MUX | `J3.A6/B6`、`J3.A7/B7`；D+/D− 不互换 |

预期 `CC1 → SEL=0 → B0/B1`，`CC2 → SEL=1 → C0/C1`；这是连线与配置目标，四种插向均须上板验证。无源直通不额外串联 AC 耦合电容。当前工程无 `U9` 或 Redriver 焊盘，若确需预留，先改原理图并评审残桩影响。

## BOM 差异与投板前待办

已对照原生原理图的元件属性与[手工 CSV](../hardware/bom/bom-lcsc-v1.csv)。二者位号一致，但部分参数、料号冲突；下表不替代立创库复核。

| 位号 | EDA 当前属性 | 手工 CSV / 原意 | 处理 |
|---|---|---|---|
| **`R25`** | **9.1 MΩ**，`0402WGF9104TCE` / `C2766878` | 文字写 **910 kΩ**，但仍填同一 9.1 MΩ 料号 | **投板前优先修正**：按 `HD3SS3220I.VBUS_DET` 推荐阻值与容差重新选料、替换 EDA 器件，再重导 BOM |
| `R23` / `R24` | `C25798` / `C25755` | `C25796` / `C25814` | 按 75 kΩ / 150 kΩ 及封装、公差核对正确 C 号 |
| `C3` | `CL05B103KB5NNNC` | `CL05B103KO5NNNC` | 同写 `C15195`，核对实际 MPN 与耐压 |
| `C31–C34` | `CL21A226MAQNNNE` | `CL21A226MAYNNNE` | 同写 `C45783`，核对实际 MPN、耐压与直流偏压下的有效容量 |

- [ ] 关闭上述差异，逐项核对连接器脚位、封装、库存和装配选项；用 EDA 原生导出件核对制造 BOM，不把手工 CSV 当作 JLCFA 模板。
- [ ] 复查 `TPS_DRAIN`、电源预算和 EEPROM 烧录方式；确认是否引出调试点或预留 Redriver（当前均不能作为已实现功能）。
- [ ] 复跑原理图检查并重导原理图快照。确认通过后，再按 [PCB 草案](pcb-4layer-stackup-guide.md)同步 PCB。
