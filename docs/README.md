# 工程文档

**当前阶段：原理图协作评审。可以看图和提修改意见，暂不可投板或按 CSV 下单。** 原生工程已有 `Power_PD` 和 `P1` 两页；`PCB1` 尚未同步原理图。TI 工具已导出 EEPROM 镜像，但尚未在硬件上验证启动、PD 协商或 USB 链路。

| 你要做什么 | 从哪里开始 |
|---|---|
| 打开工程、参与 Git 协作 | [仓库首页](../README.md) · [EDA 原生工程入口](../hardware/easyeda/Quest3-PD-Injector/Quest3-PD-Injector.eprj3) |
| 快速看图 | [供电与 PD](../hardware/schematic/Power_PD.svg) · [高速 USB](../hardware/schematic/HS_USB_Data.svg) |
| 了解为什么选 5 Gbps、27 W、4 层板 | [V1 设计评审与验证计划](design-review-2026-12-07.md) |
| 核对引脚、物料及投板前待办 | [原理图与选型核对](schematic-bom-v1.md) |
| 准备 PCB 评审 | [4 层叠层与布局布线草案](pcb-4layer-stackup-guide.md) |
| 复现 TI 配置或核对烧录镜像 | [TPS25751D 配置与烧录准备](tps25751d-gui-config-guide.md) |

## 评审先看这三件事

1. **`R25` 阻值冲突。** 文档目标是约 900 kΩ，但 EDA 中实际放了 **9.1 MΩ**，手工 CSV 也把 `910kΩ` 和 9.1 MΩ 的料号写在了同一行。修正元件后应重新导出并核对 BOM。其他料号差异见[原理图评审清单](schematic-bom-v1.md#bom-差异与投板前待办)。
2. **27 W 是输出配置目标，不是持续交付功率的证明。** 若输入只协商到 9 V/3 A，板内与 VCONN 消耗也从这 27 W 取电；需要验证满载余量，再决定是否保留 3 A PDO。
3. **`U5` 散热焊盘不能按普通 GND 焊盘处理。** 15 / 30 / 40 属于独立的 `TPS_DRAIN`；放置过孔和铺铜时须保留该网络隔离。

以 EDA 原生文件为**当前画法**的依据，以 TI GUI 的 JSON/BIN 为**当前控制器配置**的依据。SVG、连线清单和手工 BOM 是评审快照；发现冲突时先记录并核对源文件，不要用一份参考文件覆盖另一份。EDA 通过规则检查不等于硬件验证或 USB-IF 认证。
