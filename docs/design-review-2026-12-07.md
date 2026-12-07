# Quest 3 V1：设计评审与验证计划

原始评审日期：2026-12-07。本文解释设计取舍和验证门槛；当前引脚、器件与未关闭问题请看[原理图与选型核对](schematic-bom-v1.md)。

## 1. V1 做什么

在 PC 和 Meta Quest 3 之间放一个三口注入盒：一口接 PC 数据，一口接独立 PD 适配器，一口同时向头显供电并传数据。PC 不给盒子或头显供电，盒子不做 USB Hub。长线可单独更换，不必将供电电路与 5 m 线材绑在一起。

| 项目 | V1 目标 | 取舍 |
|---|---|---|
| 数据 | USB 3.2 Gen 1，5 Gbps 单通道；另有 USB 2.0 直通；两端独立正反插 | 不做 Gen 2×2 或 DP Alt Mode；更高速率的器件额定值不算整条链路的验收结果 |
| XR OUT 供电 | 固定 PDO：5 V/3 A、9 V/3 A；名义 PDP 27 W | 9 V 透传、5 V 降压；不做 PPS、12 V、15 V、20 V 或 EPR |
| 控制 | CH224A 请求 9 V；TPS25751D 作为输出 Source，外置 EEPROM 启动 | 无 MCU；不会根据适配器的实际电流能力动态调整输出 PDO |
| PCB | 4 层，电源和高速区物理分开，L2 保持连续参考地 | 单通道优先在 L1 走完，不再沿用早期多通道/高功率方案的 6+ 层设计 |

## 2. Quest 3 的证据与边界

- **数据：** Meta 官方 Link 线标称 5 Gbps，这足以支持把 **5 Gbps 设为本项目验收目标**。线缆标称、SoC 接口能力、Link 应用测速和视频编码码率是四个不同指标；它们不能证明 Quest 3 USB 端口的物理速率上限，也不能证明注入盒已经支持 10 Gbps。
- **供电：** 第三方 PD 抓包记录过 Quest 3 声明的 5 V/3 A、9 V/3 A、12 V/2.5 A 等档位；第三方充电测量曾报告约 17 W（原装适配器）和约 22.5 W（低电量、12 V 档）。这些是特定设备和工况的报告，不是重载 Link 的实测功耗或通用不断电门槛。
- **重载串流：** 需记录有线 Link 的刷新率、码率、起始电量、温度、实际 PDO、VBUS、电流及电量趋势。USB 表读数是**头显输入功率**，包含电池充电，不能直接当作整机运行功耗。旧稿的社区功耗范围缺少可追溯的逐工况数据，不用来判定“27 W 一定够”。
- **现成供电线的断连：** 先做已知良好的短线直连、待测长线直连、加注入盒三组对照。充电与不充电都断连，不足以单独归因于 PD、线损或头显。

## 3. 系统架构

```text
数据：PC ─ J1 ─ U7 HD3SS3220I ─ R1–R4 0Ω ─ U8 TMUXHS4212 ─ J3 ─ Quest 3
            └──────────────── USB 2.0 D+/D− ────────────────┘

供电：适配器 ─ J2 ─ U2 eFuse ─ VBUS_9V_BUS ───────────► U5.PPHV ─┐
                  └─ U1 CH224A 请求 9 V      └─ U3 Buck ─► U5.PP5V ├─► J3.VBUS
                                                     └─ U4 LDO ─► U5.VIN_3V3
控制：U6 EEPROM ─ I2Cc ─► U5 TPS25751D ─ GPIO0/CABLE_DIR ─► U8.SEL
```

- `J1` 对 PC 呈 UFP，`J3` 对头显呈 Source/DFP，`J2` 只负责电源输入。三个端口不互接 CC/VBUS，**共用参考地，不做电气隔离**。
- 当前原理图由 **eFuse 的输入电压窗口**决定后级是否上电；`U1.PG` 未使用。窗口通过后，受保护 9 V 给 `PPHV`、Buck 与后续 3.3 V 电源供电。出厂前仍需实测两条路径的切换、放电和异常掉电。
- 无源高速路径只装 `R1–R4`，不额外串联 AC 耦合电容。Redriver 是备选方案，**未画进当前原理图**。需要时先评审器件、供电、AC 耦合与旁路拓扑，不是打样后直接补焊。

## 4. 主要风险与待决策

| 风险 | 验证或处理方式 |
|---|---|
| 5 V-only 适配器无法建立 9 V | 验证 eFuse 保持关断、`XR_VBUS` 不上电。不要把原始 VBUS 有电的 LED 当作 9 V 已就绪 |
| 9 V/2 A 适配器通过电压窗口但功率不足 | 它不是 V1 的满载供电条件；现有原理图不能识别其电流不足。要观察是否出现保护重启并记录兼容边界 |
| 9 V/3 A 输入无法无损交付 9 V/3 A | 适配器铭牌写 30 W、45 W 或 65 W 不代表本项目能从 9 V PDO 多取电。若实际合约是 9 V/3 A，板耗、压降及 VCONN 都要算在输入预算内；对 5 V/3 A 档也要核对 Buck 同时带板载负载的能力。若无法满足已广播电流，评审降低 PDO 或改供电架构，不要只换更大铭牌的充电器 |
| 异常输入、热拔出与反灌 | 检查 eFuse/TVS 额定值和保护门限容差。头显拔出、PD IN 掉电是两个测试场景；不能仅从 `VIN_3V3` 接法推断都能在规定时序内到达 `vSafe0V` |
| 双母座直通、长线下信号余量不足 | 无 Hub 不重建链路，短线加 5 m 长线、连接器和双 MUX 共同消耗 USB 2.0/3.x 预算。优先用 PC 侧短线、再试支持数据和额定电流的有源/光纤线；测链路是否降为 USB 2.0，不以能充电代替建链验证。不要把此架构描述为已获 USB-IF 认证 |

## 5. 验证顺序

目前只完成了原理图阶段检查和 TI 工具导出；下表是计划，不是结果。

| 阶段 | 要验证什么 | 记录或放行条件 |
|---|---|---|
| PCB 前：外部基线 | 已知良好的直连与现有供电线，常规/重载 Link | 记录线材、协商档位、输入功率、掉链和电量趋势；区分供电不足与数据不稳 |
| PCB 前：方案评审 | `R25` 与 BOM 差异、两档 PDO 的连续负载预算、eFuse/TVS、J4 烧录供电、`TPS_DRAIN` | 评审结论落到 EDA 源文件；复查网表和封装后再进入布局 |
| 样板：电源与 PD | 先空载和受控负载，检查 EEPROM 启动、5 V/9 V 切换、窗口、短路保护与 `vSafe0V`；检查 PC 侧反灌 | 在接头显前记录实际合同、不同负载下电压/电流、保护行为与温升 |
| 样板：USB 与热插拔 | J1 × J3 的四种正反插、USB 3/2 枚举、PD IN 和数据线热拔插、休眠恢复 | 记录协商速率和复连结果；5 Gbps 才算通过 USB 3 目标 |
| 样板：长线和续航 | 用指定线材与适配器连续跑重载 Link，建议至少 2 小时 | 记录断连、USB 2.0 降级、温升和电量趋势；结论只覆盖测试组合 |

## 6. 参考资料

- Meta：[Quest 充电说明](https://www.meta.com/help/quest/3482884435359892/)、[官方 Link 线](https://www.meta.com/quest/accessories/link-cable/)
- 第三方抓包和充电记录：zenn.dev《Quest3の対応充電規格》、大丙的笔记《Quest 3充電量測》；不作为本项目台架数据
- USB-IF：[规范库](https://www.usb.org/documents)（Type-C、USB PD、USB 3.2）
- 器件资料：[CH224A](https://datasheet.lcsc.com/datasheet/pdf/f56dde934d16c45798d3e354825a31c3.pdf?productCode=C42459160)、[TPS25947](https://www.ti.com/product/TPS25947)、[TPS54302](https://www.ti.com/product/TPS54302)、[TPS25751](https://www.ti.com/product/TPS25751)、[HD3SS3220](https://www.ti.com/product/HD3SS3220)、[TMUXHS4212](https://www.ti.com/product/TMUXHS4212)、[TPD4E02B04](https://www.ti.com/product/TPD4E02B04)
- 对照工程：[benchport（独立 PD Source + 数据直通）](https://github.com/loic-daigle/benchport)、[CH634W6G PDHUB（Hub 路线）](https://oshwhub.com/fikasgroup/usb3-0-pdhub-ch634w6g)
