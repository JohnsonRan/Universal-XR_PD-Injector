# Universal XR PD Injector (Quest 3 V1)

面向 **Meta Quest 3** 有线 PCVR 的 USB-C PD 注入器设计：独立供电、USB 3.2 Gen 1 透传，无需 MCU。当前开放原理图评审，**尚未投板**。从 [工程文档](docs/README.md) 开始。

---

## 核心规格（V1 设计目标）

| 项目 | 指标 | 关键器件 |
|---|---|---|
| **高速数据** | USB 3.2 Gen 1（5 Gbps 验收，器件按 10–16 Gbps 选型），无 Hub 透明直通，双口独立正反插切换 | `TI HD3SS3220IRNHR` + `TI TMUXHS4212RKST` + `TPD4E02B04DQAR` |
| **PD IN（供电输入）** | 独立 USB-C PD 适配器，固定请求 **9 V**；须核对实际 9 V PDO，满载余量待验证 | `WCH CH224A`（`CFG1=6.8kΩ`）+ `TI TPS259474ARPWR` eFuse |
| **板载电源** | 9V 直通 `PPHV`（无升降压），9V→5.066V/3A 同步降压 + 3.3V LDO | `TI TPS54302DDCR` + `MWSA0605S-100MT` + `ME6211C33M5G-N` |
| **XR OUT（头显输出）** | **PD 27W PDP**（`5V/3A` via `PP5V` + `9V/3A` via `PPHV`），零 MCU、EEPROM 免代码启动 | `TI TPS25751DREFR` + `AT24C256C-SSHL-T`（`0x50`） |
| **目标 PCB** | 嘉立创 4 层板，顶层差分阻抗目标 90 Ω；线宽和线距以板厂复算为准 | 电源区与高速数据区物理分区，L2 保持连续 GND |

---

## 当前工程进度

- [x] **架构与供电需求评审**（含 Quest 3 实测功耗模型与 TI 方案选型）
- [x] **TI TPS25751D 工具校验与导出**（可从仓库内的配置生成 31 KiB EEPROM 镜像，未上板验证启动）
- [x] **嘉立创 EDA Pro 双页 A3 原理图绘制与检查**（此前在本机工程完成连线检查与官方原理图 DRC；结果不代表 PCB 或实物已通过验证）
- [ ] **关闭投板前评审项**（含 [`R25` 阻值与料号冲突](docs/schematic-bom-v1.md#bom-差异与投板前待办)、PDO 电流预算和烧录供电）
- [ ] **4 层 PCB 同步、分区布局与高速差分走线**（`PCB1` 目前为空）
- [ ] **原生 Gerber / CPL / SMT BOM 导出与首版打样实测**

---

## 目录结构

```text
Universal-XR_PD-Injector/
├── docs/
│   ├── README.md                     # 工程文档入口与投板前评审重点
│   ├── design-review-2026-12-07.md     # 系统架构、Quest 3 功耗评审与设计决策
│   ├── schematic-bom-v1.md             # 逐芯片引脚连接、阻容公式与高速 TX/RX 交叉核对表
│   ├── pcb-4layer-stackup-guide.md     # 嘉立创 JLC04161H-3313 4 层阻抗板与布局布线规范
│   └── tps25751d-gui-config-guide.md   # TI Web GUI 逐项配置指南
├── firmware/
│   └── quest3-injector-v1_TPS25751_F8091166_raw.json  # TI GUI 配置；烧录镜像从工具本地导出
└── hardware/
    ├── easyeda/
    │   └── Quest3-PD-Injector/         # EDA 原生工程源文件，整个目录一起版本控制
    │       ├── Quest3-PD-Injector.eprj3 # 工程入口
    │       ├── eprj3-intro.md          # EDA 生成的格式说明
    │       ├── sch/Schematic1/
    │       │   ├── Power_PD.esch2      # 第 1 页：供电与 PD
    │       │   ├── P1.esch2            # 第 2 页：高速 USB 数据（预览名 HS_USB_Data）
    │       │   └── Schematic1.ecfg
    │       ├── pcb/PCB1.epcb2          # 空 PCB 文档，尚未同步原理图
    │       └── panel/Panel1.epan2
    ├── schematic/
    │   ├── Power_PD.svg                # Page 1 矢量预览（GitHub 可直接看图）
    │   ├── HS_USB_Data.svg             # Page 2 矢量预览（GitHub 可直接看图）
    │   ├── p1-connect.json             # Page 1 声明式引脚-网络映射清单
    │   └── p2-connect.json             # Page 2 声明式引脚-网络映射清单
    └── bom/
        └── bom-lcsc-v1.csv             # 选型与审阅参考；打样时从 EDA 原生导出 BOM
```

---

## 协作者上手指南

### 1. 打开嘉立创 EDA Pro 工程与 Git 协作方式

**整个 `.eprj3` 工程目录是唯一设计源**，不是独立的 `.eprj3` 索引文件，也不需要把 `.epro2` 归档提交到仓库。

1. Clone 本仓库，使用 **嘉立创 EDA 专业版桌面端**（建议与保存版本 `4.1.126` 一致）。在桌面端打开本地工程 [`Quest3-PD-Injector.eprj3`](hardware/easyeda/Quest3-PD-Injector/Quest3-PD-Injector.eprj3)，确认打开的是 **clone 里的文件**，而不是「最近工程」里旧工作目录的同名副本。原理图树里的 `P1` 是高速 USB 数据页。
2. 开工前，先保存并关闭 EDA 中的工程，再 `git pull --ff-only` 更新本地分支。建议 **同一时间只由一人编辑 EDA 工程**：即使改不同图页，也可能同时修改工程索引或共享配置。其他人可以并行写文档、提评审意见。
3. 在 EDA 中保存后，检查工程文件的 `git status` / `git diff`，再提交并推送。出现 `.esch2`、`.epcb2` 或工程索引合并冲突时，不要直接拼接记录；协调保留一方的版本，再在 EDA 中重做另一方的修改。
4. 改完原理图后，从 EDA 重新导出预览；涉及连线或选型时同步更新对应的连线清单或 BOM。只评审无需安装 EDA，可直接查看 [Power_PD.svg](hardware/schematic/Power_PD.svg) 和 [HS_USB_Data.svg](hardware/schematic/HS_USB_Data.svg)。当前 CSV 仅供核对，不保证可导入 JLCFA。

### 2. 硬件评审入口

- 看[原理图与选型核对](docs/schematic-bom-v1.md)，先关闭 `R25` 和其他 BOM 差异；不要用手工 CSV 下单。
- 看[四层 PCB 草案](docs/pcb-4layer-stackup-guide.md)。电源与数据区分开放置，但 L2 不割地；`TPS_DRAIN` 不是 GND。
- 看 [TPS25751D 配置与烧录准备](docs/tps25751d-gui-config-guide.md)。镜像已导出；`J4` 的供电端连着板载 LDO 输出，板上烧录方式未验证，不能直接接编程器电源。
