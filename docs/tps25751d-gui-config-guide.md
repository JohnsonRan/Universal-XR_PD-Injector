# TPS25751D：配置复现与 EEPROM 烧录准备

当前文件由 TI **USBCPD Application Customization Tool v2.0.2** 导出，基础固件 `F809.11.66`。已经通过工具内的 PDO 校验并导出文件；**尚未验证样板冷启动、实际协议报文或输出带载**。

公开仓库提供 [TI GUI 工程 JSON](../firmware/quest3-injector-v1_TPS25751_F8091166_raw.json)。请导入后在本地生成 **Full Flash Binary**；参考导出大小为 **31,744 字节（31 KiB）**，小于 U6 的 32 KiB 容量。生成的 `.bin` 和 C 数组可放在本地 `firmware/fullFlash/`，不提交到公开仓库。

## 1. 打开和复现

1. 在 [TI 工具目录](https://dev.ti.com/gallery/)打开 **USBCPD Application Customization Tool**，优先导入仓库里的 JSON 并记录工具版本。它的器件字段显示 `TPS25751`，不一定有独立的 `TPS25751D` 下拉项。
2. 若需要从零新建，选择 `TPS25751` 后按拓扑图选 **D 版内置 `PPHV` 的 EVM / 无外部 BQ** 方案。v2.0.2 的旧界面中它在第一题第一行第二张图；新版应按拓扑辨认，不按固定位置点击。
3. 打开 **Advanced Configuration / Register View**，按下表审阅实际配置，再在 `TX Source Capabilities` 执行 **Verify PDO**。
4. 重新导出时同时保存 JSON 和 **Full Flash Binary**，不要将 MCU 加载用的 **Low Region Binary** 当作 EEPROM 镜像。核对镜像不超过 32,768 字节；若超过，不要截断，先核对启动配置和 EEPROM 兼容性。若只需烧录，无需导出 C 数组。

## 2. 关键配置

| 寄存器 | 当前配置或应核对的内容 |
|---|---|
| `0x27` — Global System Configuration | `PP1`（`PP5V`）为 Source、`PP3`（`PPHV`）为 Source Only，`PP_CABLE` 为输出；不配置外部 BQ 充电芯片 |
| `0x28` — Port Configuration | Type-C 状态机为 Source-only。归档配置的 `USB3 Rate` 为 Gen 2；这只是控制器设置，整板验收目标仍是 5 Gbps |
| `0x29` — Port Control | Rp 广播 3 A；核对不发起或接受电源角色交换、不切到 UFP；核对 Automatic ID Request（读取线缆标记） |
| `0x32` — TX Source Capabilities | 两个有效固定 PDO：**5 V/3 A → `PP1` / `PP5V`**、**9 V/3 A → `PP3` / `PPHV`**。其余位置即使有残留模板字节，也不算有效 PDO |
| `0x33` — TX Sink Capabilities | 原始 JSON 保留 1 个 Sink PDO；不要误判为 DRP。端口角色仍以 `0x28`/`0x29` 为准，样板要验证实际报文 |
| `0x5C` — IO Configuration | `GPIO0`（Pin 5）绑定 `cable_orientation_event_port1`（事件 3），输出使能、初始低、不反转；快照中 GPIO1–3 也置了输出使能，不能按全部禁用处理 |

`GPIO0` 经 `CABLE_DIR` 驱动原理图 `U8 TMUXHS4212.SEL`，预期 CC1 选 B、CC2 选 C。`GPIO0–5` 在原理图上经 10 kΩ 下拉，不要把有人使用或可能配置为输出的 GPIO 硬短到地。

**不要只改 PDO 表而忽略电源预算。** 若改输出电流，要一起复核 Rp 广播、板载 Buck 与输入合约，更新 JSON/BIN，并在样板上读回实际播发能力。没有重新验证前，不覆盖现有归档。

## 3. 烧录前检查

- `U6` 为 `AT24C256C-SSHL-T`，7 位地址 `0x50`；`J4` 从 Pin 1 起是 `LDO_3V3`、`GND`、`I2CC_SCL`、`I2CC_SDA`。核对编程器的 I²C 逻辑电平与适配方向。
- **不要直接将编程器的电源输出接到 `J4.1`。** 它连着 `U5.LDO_3V3` 输出；在板上烧录前要确认不会反向驱动该电源，也不会与 `U5` 的 I²C 主机争用。未验证隔离与供电方案时，优先在板外预烧 `U6`。
- 写入后逐字节回读比对镜像。样板先使用受控电源和负载确认 EEPROM 冷启动、5 V/9 V 合约、切换与放电，再接 PC 和头显。详细放行条件见[验证计划](design-review-2026-12-07.md#5-验证顺序)。
- 公开发布或分发镜像前，核对 TI 工具和底层固件的授权条款。
