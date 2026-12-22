# M5Stack Tab5 官方 GitHub 可刮取清单

检索日期：2026-12-21（Asia/Shanghai）。范围仅限 **m5stack**、**espressif** 官方组织仓库与 Espressif Component Registry。规格/API 仍以官网文档为准；本页回答「官方 git 里还有什么值得刮」。

相关文档：`tab5-sources.md`（总来源）、`tab5-capabilities-and-ideas.md`（能力与选题）。

---

## 1. 搜刮结论（先看这个）

| 优先级 | 目标 | 为什么 |
| --- | --- | --- |
| **P0** | [`m5stack/M5Tab5-UserDemo`](https://github.com/m5stack/M5Tab5-UserDemo) | 出厂全硬件演示源码。HAL 已覆盖屏、相机、麦/扬声器、Wi‑Fi AP、RS‑485 UART、电源/睡眠唤醒、IMU、RTC、SD、USB 检测。做「官方 demo 同级能力」应用时，这是第一份该整仓刮的代码。 |
| **P0** | [`espressif/esp-bsp` → `bsp/m5stack_tab5`](https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_tab5) + 组件 [`espressif/m5stack_tab5` **1.3.4**](https://components.espressif.com/components/espressif/m5stack_tab5) | 官方 ESP‑IDF BSP：显示/触摸/音频/相机/SD/IMU/LVGL/USB HID 示例入口。新建 IDF 工程应优先跟这条组件链，而不是从零抄引脚。 |
| **P0** | [`m5stack/esphome-yaml`](https://github.com/m5stack/esphome-yaml) 的 `common/tab5-hmi/` + `examples/hmi/tab5-hmi.factory.yaml` | 官方 HA HMI：屏（三种面板）、音频/语音、电源、IMU、RTC、RS‑485、背光、扩展器。做面板类应用时直接刮 YAML 包。 |
| **P1** | [`m5stack/M5Unified`](https://github.com/m5stack/M5Unified) **≥0.3.1** + [`m5stack/M5GFX`](https://github.com/m5stack/M5GFX) **≥0.3.1** | Arduino / 统一库路径。Tab5 板级检测与显示在库内；官方 Arduino API 文档对应该库。 |
| **P1** | [`m5stack/uiflow-micropython`](https://github.com/m5stack/uiflow-micropython) 的 `M5STACK_Tab5` / `M5STACK_Tab5X` | UiFlow2 板支持、相机预览/JPEG/二维码示例路径；Tab5 与 Tab5X **固件不可互换**。 |
| **P2** | [`m5stack/M5Tab5-Keyboard-UserDemo`](https://github.com/m5stack/M5Tab5-Keyboard-UserDemo) + [`M5Tab5-Keyboard-Internal-FW`](https://github.com/m5stack/M5Tab5-Keyboard-Internal-FW) | 仅在使用 Tab5 Keyboard（SKU A164）时需要；含 I2C 协议 PDF 与 STM32 固件。 |
| **P3** | ESP‑IDF / ESP‑Hosted / esp_video 等上游组件 | UserDemo 已 pin；单独刮只在跟 BSP/UserDemo 版本冲突或要修 Wi‑Fi C6 / 相机时再下钻。 |

m5stack 组织下 **仓库名含 Tab5 的只有 3 个**（UserDemo、Keyboard-UserDemo、Keyboard-Internal-FW）。其余能力散落在 esphome-yaml、M5Unified、M5GFX、uiflow-micropython，以及 Espressif 的 esp-bsp。

---

## 2. 专用仓库（m5stack）

### 2.1 M5Tab5-UserDemo（最高价值）

- URL：https://github.com/m5stack/M5Tab5-UserDemo  
- 描述：Tab5 / Tab5X（C145‑X / K145‑X）硬件评估出厂演示。  
- 活跃：`main` 近期仍在推（检索时约 2026-12-18）；Live Demo：https://m5stack.github.io/M5Tab5-UserDemo/  
- 构建：**ESP‑IDF v5.5.7**（README 写明 ESP‑IDF 6.x 因相机初始化问题暂不支持）。  
- 板型：menuconfig 里 Tab5X 默认（P4 rev≥3.0，400 MHz / PSRAM 250 MHz）；Tab5 需启用 “revisions < 3.0”（360 MHz / PSRAM 200 MHz）。需用干净 `sdkconfig`。  
- Wi‑Fi：若报 C6 协处理器版本不匹配，用仓内 `platforms/tab5/wifi_c6_fw/`（README 标 **ESP‑Hosted 2.12.12**）。

**应用结构（值得整段刮）：**

| 路径 | 用途 |
| --- | --- |
| `app/hal/devices.h` | HAL 契约：显示亮度/面板 IC、电源 QC/充电/USB5V/Ext5V/关机、触摸/晃动/RTC 睡眠唤醒、IMU、RTC、相机、麦/扬声器/音乐测试、外置天线、Wi‑Fi AP、SD、I2C 扫描、GPIO、RS‑485 UART 监视 |
| `app/views/panels/*` | 官方 UI 面板：`media/camera`、`audio/microphone`、`audio/music`、`ports/rs485`、`ports/gpio`、`ports/i2c`、`system/power`、`system/imu`、`system/rtc`、`system/chip`、`media/sd_card` |
| `platforms/tab5/` | 真机 IDF 工程：`main`、`audio`、`wifi_c6_fw`、`sdkconfig.defaults`、`partitions.csv` |
| `platforms/tab5/components/` | 板级驱动打包：`m5stack_tab5`、`esp_lcd_st7121`、`espressif__esp_video`、`sensor_bmi270`、`sensor_icm20602`、`power_monitor_ina226`、`keypad_scanner_tca8418`、音频播放器等 |
| `platforms/web` / `platforms/desktop` | 同源应用的浏览器/桌面模拟器，适合先摸 UI 再烧机 |
| `repos.json` + `fetch_repos.py` | 钉死的 MooncakeUI 等依赖版本 |

**能力对照（UserDemo HAL → 选题关注点）：**

| 能力 | HAL / 面板线索 |
| --- | --- |
| 屏幕 | 1280×720；面板 IC `ILI9881C` / `ST7123`（含 ST7121 组件） |
| 相机 | `startCameraCapture` / `takeCameraFrame`；面板 `media/camera` |
| 麦/扬声器 | ES 路径录音播放、双麦/耳机麦测试、音乐测试 |
| Wi‑Fi | `startWifiAp`、外置天线开关；C6 固件包 |
| RS‑485 | `uartMonitor*` + `views/panels/ports/rs485` |
| 电源/睡眠 | QC/充电/5V 口开关、`powerOff`、`sleepAndTouchWakeup` / `Shake` / `Rtc` |

文档站出厂固件教程仍可能写 IDF v5.4.2；**以本仓 README 的 v5.5.7 为准**。

### 2.2 M5Tab5-Keyboard-UserDemo

- URL：https://github.com/m5stack/M5Tab5-Keyboard-UserDemo  
- SKU：**A164**；I2C 默认 **0x6D**（SDA=0, SCL=1, INT=50）；STM32F030C8T6。  
- ESP‑IDF 工程：`main/ui_app.cpp`、`usb_init.*`、本地 `components/m5_tab5_component`，依赖 `esp_lvgl_port`、`esp_tinyusb`。  
- 用途：键盘硬件评估 UI（含 USB 相关初始化）。做带物理键盘的终端时刮；不做键盘可降级。

### 2.3 M5Tab5-Keyboard-Internal-FW

- URL：https://github.com/m5stack/M5Tab5-Keyboard-Internal-FW  
- 内容：STM32CubeIDE `Keyboard_APP` / `Keyboard_IAP`、预编译 hex、**中英 I2C 协议 PDF 与用户手册**。  
- 用途：改键盘固件或对接协议时刮 `protocol/`；应用层通常只读协议，不必编译 STM32。

---

## 3. 含 Tab5 内容的官方仓库（非专用名）

### 3.1 m5stack/esphome-yaml（HA HMI）

- URL：https://github.com/m5stack/esphome-yaml  
- 工厂入口：`examples/hmi/tab5-hmi.factory.yaml`（工程名 `m5stack.tab5-hmi`，检索时版本标注 **2026.12.1**；默认面板 ILI9881C，可用 `display_variant` 切 `st7123` 等）。  
- 包根：`common/tab5-hmi/tab5-hmi-base.yaml`  
- 板级分包（建议整目录刮）：

| 文件 | 覆盖 |
| --- | --- |
| `board/core.yaml` | 核心/平台 |
| `board/display/{ili9881c,st7121,st7123}.yaml` | 三代屏 |
| `board/audio.yaml` | ES7210 / ES8388、语音助手相关 |
| `board/power.yaml` | 电源 |
| `board/imu.yaml` / `board/rtc.yaml` | 传感器与时钟 |
| `board/rs485.yaml` | RS‑485 |
| `board/backlight.yaml` / `board/expander.yaml` | 背光与 IO 扩展 |
| `ui/`、`theme/`、`services/` | LVGL 界面、HA 绑定、media/voice |

官网 HMI 文档：https://docs.m5stack.com/en/homeassistant/applications/dashboard/tab5_ha_hmi  

说明：官方 HMI **不含摄像头监视**；相机请走 UserDemo / BSP / UiFlow2。

### 3.2 m5stack/M5Unified + M5GFX

| 库 | 最新标签（检索时） | Tab5 相关 |
| --- | --- | --- |
| M5Unified | **0.3.1** | 板支持与 `M5.Mic` / `Speaker` / `Touch` / `Imu` / `Rtc` / `Power` 等；示例多为跨板 Basic（如 HowToUse、Rtc） |
| M5GFX | **0.3.1** | `extras/board_spec/boards/m5stack_tab5.json`、`m5stack_tab5x.json`；`src/board_detect/m5/esp32p4*.inl` |

Arduino 上手仍以文档为准：https://docs.m5stack.com/en/arduino/m5tab5/program  

### 3.3 m5stack/uiflow-micropython

| 板目录 | 要点 |
| --- | --- |
| `m5stack/boards/M5STACK_Tab5` | board ID **22**；P4 revision **&lt; 3.0**；相机 RGB565 / 预览 / JPEG / QR |
| `m5stack/boards/M5STACK_Tab5X` | board ID **35**；P4 revision **≥ 3.0**；自带 `tab5x_camera` 与 `.m5f2` 示例链接 |

Tab5 / Tab5X 固件与图像 **不可互换**。API 文档：https://uiflow-micropython.readthedocs.io/en/latest/controllers/tab5.html  

### 3.4 明确排除

- [`m5stack/XiaoZhi-Card`](https://github.com/m5stack/XiaoZhi-Card)：小智墨伴墨水屏套件，**不是 Tab5**。  
- 社区 / 非官方组织仓库（LOADOUT、Lumi5、PocketJS 等）：见 `tab5-sources.md` 补充节，不作为本清单刮取对象。

---

## 4. Espressif 官方

### 4.1 BSP：`espressif/m5stack_tab5` 1.3.4

- 源码：https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_tab5  
- 组件：https://components.espressif.com/components/espressif/m5stack_tab5  
- 要求：**IDF ≥ 5.4**，目标 **esp32p4**  
- 能力表（组件 README）：DISPLAY（ili9881c / st7123）、TOUCH（gt911 / st7123）、AUDIO（es8388 + es7210）、SDCARD、CAMERA、IMU、LVGL_PORT；**BAT 能力标记为未提供**（电池逻辑请看 UserDemo / M5Unified / esphome power.yaml）  
- 注意：能力表 CAMERA 控制器写 **SC202CS**，概述与 M5Stack 文档写 **SC2356**——产品规格跟 M5Stack 文档；驱动实现以 BSP/`esp_video` 与 UserDemo 钉住的组件为准，刮代码时两边对照。

**兼容示例（esp-bsp/examples，均声明支持 Tab5 BSP）：**

| 示例 | 用途 |
| --- | --- |
| `display` | 亮屏 + LVGL 启动动画 |
| `display_lvgl_demos` | 全套 LVGL demo |
| `display_camera_video` | 相机流到屏 |
| `display_audio_photo` | 文件系统浏览 + JPEG/WAV |
| `display_sdcard` | SD 挂载与屏交互 |
| `display_sensors` | 传感器 hub |
| `display_usb_hid` | USB HID（键鼠/手柄可视化） |

### 4.2 相关上游（按需）

UserDemo / BSP 会拉：`esp_video`、`esp_codec_dev`、`esp_lvgl_port`、LCD/touch 组件、`bmi270`、ESP‑Hosted（C6）等。一般通过 Component Manager 解析即可；只有版本对不上或要修 bug 时再单独克隆。

Espressif 组织下 **没有** 名为 Tab5 的独立仓库；板支持在 **esp-bsp** 内。

---

## 5. 按「全官方 demo 能力」的刮取顺序

目标：应用尽量用上官方已验证的屏、相机、麦/扬声器、Wi‑Fi、RS‑485、电源/睡眠，而不是只点亮屏幕。

1. **整仓克隆** `M5Tab5-UserDemo`：先读 `app/hal/devices.h` 与 `platforms/tab5/components/m5stack_tab5`，再按面板挑 `views/panels/*`。这是多媒体 + 电源睡眠 + RS‑485 最完整的对照实现。  
2. **钉住 BSP 1.3.4**：`idf.py add-dependency "espressif/m5stack_tab5^1.3.4"`，跑通 `display` → `display_camera_video` → `display_audio_photo` → `display_usb_hid`。  
3. **刮** `esphome-yaml/common/tab5-hmi/`：电源、音频全双工/语音、RS‑485、三代屏变体；适合 HA/面板产品，不覆盖相机。  
4. **Arduino 路径**：锁定 M5Unified/M5GFX **0.3.1+**，对照官网 Arduino 各 API 页（Wi‑Fi / Mic / Speaker / Power / microSD）。  
5. **UiFlow2 / MicroPython**：需要相机预览/二维码或快速脚本时刮 `uiflow-micropython` 的 Tab5/Tab5X 板目录与 examples。  
6. **Keyboard**：仅配件项目再刮 Keyboard 两仓与协议 PDF。

### 能力 → 首选源码

| 能力 | 首选刮取 |
| --- | --- |
| 屏幕 + 触摸（三代屏） | UserDemo 显示 HAL；BSP DISPLAY/TOUCH；esphome `board/display/*`；M5GFX board_spec |
| 相机 | UserDemo `hal` + `media/camera`；BSP `display_camera_video`；uiflow Tab5/Tab5X camera 示例 |
| 麦 / 扬声器 | UserDemo `audio/*` 面板与 HAL；BSP AUDIO；esphome `board/audio.yaml`（全双工/语音）；Arduino Mic/Speaker（示例要求麦与喇叭不同时开） |
| Wi‑Fi | UserDemo Wi‑Fi AP + `wifi_c6_fw`；Arduino Wi‑Fi 文档 API；BSP 不单独列 Wi‑Fi 能力表但板含 C6 |
| RS‑485 | UserDemo `ports/rs485`；esphome `board/rs485.yaml`；UiFlow2 RS‑485 API |
| 电源 / 睡眠 | UserDemo power HAL（含三种睡眠唤醒）；esphome `board/power.yaml`；M5Unified Power；注意 BSP 未标 BAT |

---

## 6. 版本与坑（刮代码时记下）

| 项 | 笔记 |
| --- | --- |
| Tab5 vs Tab5X | P4 芯片修订不同；固件与 UserDemo/UiFlow 构建配置不可混用 |
| UserDemo IDF | **5.5.7**；避免 6.x（相机问题） |
| BSP IDF | **≥5.4**；组件 **1.3.4** |
| 屏幕 | ILI9881C / ST7123 / ST7121；先看机身贴纸再选驱动 |
| 相机型号写法 | 文档 SC2356 vs BSP 表 SC202CS；以文档规格 + 实际驱动组件为准 |
| HMI | 官方 ESPHome HMI 无摄像头页；有 RS‑485 YAML 但演示未必接真实从站 |
| 文档 vs README | 文档站 UserDemo 教程可能仍写旧 IDF；跟 GitHub README |

---

## 7. 快速链接表

| 资源 | URL |
| --- | --- |
| UserDemo | https://github.com/m5stack/M5Tab5-UserDemo |
| UserDemo Web | https://m5stack.github.io/M5Tab5-UserDemo/ |
| Keyboard UserDemo | https://github.com/m5stack/M5Tab5-Keyboard-UserDemo |
| Keyboard Internal FW | https://github.com/m5stack/M5Tab5-Keyboard-Internal-FW |
| esphome-yaml | https://github.com/m5stack/esphome-yaml |
| Tab5 HMI factory YAML | https://github.com/m5stack/esphome-yaml/blob/main/examples/hmi/tab5-hmi.factory.yaml |
| M5Unified | https://github.com/m5stack/M5Unified |
| M5GFX | https://github.com/m5stack/M5GFX |
| uiflow-micropython | https://github.com/m5stack/uiflow-micropython |
| esp-bsp Tab5 | https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_tab5 |
| Component Registry | https://components.espressif.com/components/espressif/m5stack_tab5 |
