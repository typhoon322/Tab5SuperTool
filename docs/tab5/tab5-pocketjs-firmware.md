# PocketJS / m5stack-firmware：Tab5 可玩点

检索时间：2026-12-21（北京时间）。对象是社区仓库 [pocket-nexus/m5stack-firmware](https://github.com/pocket-nexus/m5stack-firmware)（当前版本 **v0.1.4**，2026-11-25）。本次只读 GitHub 上的 README、CHANGELOG、`apps/tab5-factory` 与 `docs/`，没有克隆、没有改本地仓库、没有烧录。

**资料层级：** 本仓库不属于 M5Stack 或 Espressif 组织，按社区材料处理。M5Stack 商店博文曾点名 Tab5 支持 PocketJS，并把示例指向该仓库，因此可作官方博文点名的参考实现，但产品规格与 API 仍以 M5Stack 文档站和官方 GitHub 为准（见 `tab5-sources.md`、`tab5-device.md`）。

相关上游：

| 项目 | 链接 | 说明 |
| --- | --- | --- |
| 本固件仓库 | https://github.com/pocket-nexus/m5stack-firmware | Tab5 等板的 PocketJS 应用与发布镜像 |
| PocketJS | https://github.com/pocket-nexus/pocketjs | UI 运行时 / 编译器（本仓以子模块固定） |
| 板级 targets | https://github.com/pocket-nexus/pocket-targets | `@pocketjs/targets`，含 Tab5 BSP 与 host |
| 官方出厂演示源 | https://github.com/m5stack/M5Tab5-UserDemo | Tab5 应用复刻对象（官方） |
| 官方博文 | https://shop.m5stack.com/blogs/news/m5stack-tab5-and-corep4x-now-support-pocketjs-for-native-typescript-ui | 点名 Tab5 + PocketJS + 本仓 |

---

## 1. PocketJS 和这个固件是什么

**PocketJS** 是一套在嵌入式设备上跑 TypeScript / Solid TSX UI 的框架：布局与绘制在 Rust 核心里完成，应用侧写 Solid 视图和 TypeScript 模型。

**m5stack-firmware** 用 PocketJS 给多块 M5Stack 板做固件应用。对 Tab5 来说，核心是 `apps/tab5-factory`：用 Solid TSX 复刻官方出厂演示（`M5Tab5-UserDemo`）的启动动画、启动器和 **15 个面板窗口**，而不是另做一套玩具应用。

同一套应用源码支持两种构建模式：

| 模式 | 含义 | Tab5 |
| --- | --- | --- |
| **JS**（默认） | 应用打成 `.pkb`，在设备上的 QuickJS 里跑 | 有发布镜像；0.1.1 起真机能跑，但启动器帧率曾测到约 3–9 fps |
| **AOT**（MicroTS） | 同一源码编译成 Rust 链进固件，无 JS 引擎 | 有发布镜像；0.1.1 真机约 30 fps，更适合实机体验 |

无开发板时可用 PocketJS 模拟器跑 JS bundle 并截图（`bun tools/screenshots.ts`）；传感器数值会被模拟。

仓库里还有 StopWatch、StickS3、CoreP4X、AtomS3 的应用；下面只展开 **Tab5**。

---

## 2. Tab5 上能试什么（15 个面板）

启动后先是 TAB / 5 启动动画与开机音，再进入横屏启动器。点开各面板即可试用。下列能力来自本仓 `apps/tab5-factory/README.md` 与根 README「已知限制」；复刻依据是官方 UserDemo，但实现细节与出厂固件不完全相同。

### 2.1 建议优先试（用上官方 demo 已验证的硬件）

| 面板 / 入口 | 做什么 | 用到的能力 | 为什么值得试 |
| --- | --- | --- | --- |
| **双麦 / 耳机录音** | 波形图、REC 3S / REC / PLAY | 麦、扬声器、耳机检测 | 直接验证录音与回放链路 |
| **Music** | PLAY MUSIC / STOP，回环波形 | 扬声器 | 快速听音频通路是否正常 |
| **电源与休眠** | 关机倒计时；触摸唤醒睡眠；晃动唤醒关机；RTC 10 秒后关机 | 电源、触摸、IMU、RTC | 对应官方 demo 的电源/休眠路径，不是纯 UI |
| **RS-485 监视** | 收文本；发送 `"Hello M5Stack!"` | RS-485 | 工业接口入口，适合接环回或现场设备试通 |
| **电源监视** | 母线电压、电流、CPU 温度 | 电源监控 | 看板子供电与负载状态 |
| **开关组** | 充电 / 快充 / EXT 5V / USB-A 5V / 外置天线；插拔提示音 | 电源轨、天线、USB 检测 | 摸清外设供电与开关行为 |
| **IMU** | 加速度点跟着动 | IMU | 晃一下就有反馈 |
| **I2C 扫描** | Port A / 内部总线地址 | I2C、可开 EXT 5V | 接 Grove / 传感器前的扫描工具 |
| **GPIO：Ext.Port1 / MBUS** | 引脚拉高拉低，可拖动滚动 | Ext.Port、M5-Bus GPIO | 做接线与电平测试 |
| **microSD** | 列目录与文件 | microSD | 确认卡是否挂上（本复刻只显示前 8 条） |
| **RTC 设置** | 看时间；点开改年月日时分秒与日历 | RTC | 基础系统时间 |
| **背光 / 音量** | 亮度与音量步进调节，带按键音 | 屏幕、扬声器 | 最轻量的交互与面板信息（含 LCD IC 名） |

### 2.2 界面在、硬件未接上或未实现的

| 面板 | 仓库自述现状 |
| --- | --- |
| **摄像头** | 窗口会打开，画布保持黑屏；预览尚未实现 |
| **Wi-Fi 热点说明窗** | 只显示出厂文案，不做热点 |
| **USB-A Host** | 未驱动；无鼠标光标资源 |

这些入口适合对照官方 UserDemo「本来有什么」，不要当成 PocketJS 镜像已经跑通的能力。

---

## 3. 对 Tab5 项目特别有用的点

1. **出厂演示的 TypeScript 复刻**：界面结构、面板划分和设备桥字段（`device.ts` 的读数与 `request`）把官方 UserDemo 的能力拆成可读的 TS/TSX，便于对照「屏幕 / 麦 / 电源 / RS-485 / GPIO …」各自怎么接到 UI。
2. **设备桥模式**：原生侧发布 `busVoltage`、`accelX`、`rs485Text` 等字段，应用发 `backlight`、`rs485Send`、`power`、`camera` 等字符串请求。做自有 Tab5 应用时，这是清晰的 host ↔ UI 边界样例（社区实现，非官方 API 规范）。
3. **AOT 与 JS 双模式**：同一应用可先在模拟器里用 JS 预览，再考虑 AOT 固件；MicroTS 子集约束也说明「能写什么 UI」。
4. **可直接下发布镜像**：Release 提供合并 flash 镜像，例如 `m5stack-firmware-tab5-js-v0.1.4.bin` / `...-aot-...`，用 esptool 写到偏移 `0x0`（`esp32p4`）。本次未烧录；若真机试用，优先考虑 **AOT** 镜像以获得更高帧率。
5. **板级外设组合**：host 配置组合 `@pocketjs/targets/m5stack-tab5` 的外设模块与本地 `native/tab5_sound` 插件，覆盖 RTC、电源、IMU、SD、I2C、GPIO、RS-485、音频等——与官方 demo 能力面大致对齐（摄像头与 Wi-Fi AP、USB Host 除外）。

---

## 4. 限制与注意事项

- **社区固件，不是官方出厂或 UIFlow 替代品。** 规格与引脚以官方文档为准；本仓 README 写明与出厂固件的字体、图表、滚动、相机等差异。
- **摄像头预览、Wi-Fi 热点、USB-A Host 未实现**（仓库「已知限制」）。
- **帧率：** JS 模式启动器曾测到约 3–9 fps；AOT 约 30 fps（0.1.1 真机记录）。0.1.4 的 Tab5 应用相对 0.1.3 无功能变更说明；该版本发布说明写 Tab5 仅构建、未再跑真机验证。
- **逻辑分辨率 640×360、栅格密度 2**，物理仍按 1280×720 资源绘制；与文档页「1280×720」产品规格不冲突，但写 UI 时要按逻辑坐标思考。
- **滚动与列表简化：** 仅 Ext.Port / MBUS 可拖动滚动（无惯性）；SD 只显示前 8 项；RS-485 只保留最近 15 行。
- **无板模拟：** 模拟器里时钟、电源、I2C、麦等是假数据，不能代替真机外设验证。
- **构建门槛较高：** 需要 ESP-IDF `>=6.0,<6.3`、Bun、Rust（含 ESP32-P4 目标）等；只想试用可先下 Release 镜像，不必从源码编。
- **烧录会覆盖现有固件**；需要出厂演示时按官方恢复流程处理。本次按任务要求未烧录。

---

## 5. 和本项目其他文档的关系

| 文档 | 关系 |
| --- | --- |
| `tab5-device.md` / `tab5-sources.md` | 硬件与权威来源；已注明本仓为博文点名参考 |
| `tab5-capabilities-and-ideas.md` | 官方能力与选题；本仓适合当「出厂面板级」交互与桥接样例，不替代官方 API |
| `tab5-m5burner-projects.md` | M5Burner 目录；本次未核对该站是否上架本镜像 |

---

## 6. 一句话结论

想在 Tab5 上「玩玩」PocketJS：最有意思的是用 **AOT 出厂复刻镜像** 走一遍 **双麦录音、Music、电源/休眠、RS-485、I2C/GPIO、电源监视**；摄像头和 Wi-Fi 热点窗口目前只是占位。想学怎么写板端 UI，重点看 `apps/tab5-factory` 的面板与 `device.ts` 桥，而不是把它当成官方规格来源。
