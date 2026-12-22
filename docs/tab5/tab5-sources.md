# M5Stack Tab5 资料来源

检索日期：2026-12-19。规格以官方文档为主。API 以官网或官方 GitHub 为准。评测、分销页和社区项目只作补充，不能覆盖官方规格或 API。

## 1. 官方文档与官网

这些是产品和 API 的主来源。

| 来源 | URL | 用途 |
| --- | --- | --- |
| Tab5 文档（英文） | https://docs.m5stack.com/en/core/Tab5 | 规格、包装、操作、PinMap、软件入口、屏幕改版 |
| Tab5 文档（中文） | https://docs.m5stack.com/zh_CN/core/Tab5 | 与英文文档页对照 |
| SKU 页 | https://docs.m5stack.com/en/products/sku/k145 | 与 Tab5 文档页同内容 |
| 产品索引 | https://docs.m5stack.com/en/products | 列出 Tab5 与 Tab5 Keyboard |
| I2C 地址索引 | https://docs.m5stack.com/en/product_i2c_addr | Tab5 C145/K145 的 I2C 地址，含 SC2356 0x36 |
| 认证页 | https://docs.m5stack.com/en/certification | C145/K145 目前只列出 RoHS |
| 规格 PDF | https://m5stack.oss-cn-shenzhen.aliyuncs.com/resource/docs/static/pdf/static/en/core/Tab5.pdf | 文档页的离线规格 |
| 原理图 PDF | https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1132/Tab5_Schematics_PDF.pdf | 官方原理图。细脚位以原 PDF 为准 |
| 商店页 | https://shop.m5stack.com/products/m5stack-tab5-iot-development-kit-esp32-p4 | 官方售价、工作温度；主频、USB 和重量与文档页不一致 |
| 发布说明 | https://shop.m5stack.com/blogs/news/m5stack-unveils-tab5-a-powerful-esp32-p4-based-industrial-touch-terminal-with-multimedia-multi-protocol-and-modular-capabilities | 2025-05-09 官方发布介绍 |
| Tab5 Keyboard 文档 | https://docs.m5stack.com/en/tab5/Tab5_Keyboard | 键盘规格、引脚、三种模式 |
| Tab5 Keyboard 商店页 | https://shop.m5stack.com/products/keyboard-for-tab5 | 官方配件价格 |

商店页属于官网，但产品规格仍以文档页为主。商店页与文档页冲突时，两处都保留，规格取文档页。

## 2. 官方 API 文档

| 来源 | URL | 用途 |
| --- | --- | --- |
| Arduino 上手 | https://docs.m5stack.com/en/arduino/m5tab5/program | 选板、库版本、下载模式 |
| Arduino 触摸 | https://docs.m5stack.com/en/arduino/m5tab5/touch | `M5.Touch`，最多 5 点 |
| Arduino 麦克风 | https://docs.m5stack.com/en/arduino/m5tab5/mic | `M5.Mic`；示例中不能与扬声器同时使用 |
| Arduino 扬声器 | https://docs.m5stack.com/en/arduino/m5tab5/speaker | `M5.Speaker` |
| Arduino Wi-Fi | https://docs.m5stack.com/en/arduino/m5tab5/wifi | SDIO 引脚、STA/AP、天线切换 API |
| Arduino microSD | https://docs.m5stack.com/en/arduino/m5tab5/microsd | SPI 引脚、FAT32、示例图为 1280×720 |
| Arduino IMU | https://docs.m5stack.com/en/arduino/m5tab5/imu | `M5.Imu` |
| Arduino RTC | https://docs.m5stack.com/en/arduino/m5tab5/rtc | `M5.Rtc` |
| Arduino 电源 | https://docs.m5stack.com/en/arduino/m5tab5/power | 电池 API 和 `setExtOutput()` |
| M5Unified 入门 | https://docs.m5stack.com/en/arduino/m5unified/helloworld | `M5.begin()`、`M5.Display` |
| UiFlow2 上手 | https://docs.m5stack.com/en/uiflow2/Tab5/program | 烧录、Access Code、USB 连接 |
| UiFlow2 Tab5 API | https://uiflow-micropython.readthedocs.io/en/latest/controllers/tab5.html | 摄像头预览/拍照/二维码、Wi-Fi、Bluetooth LE、USB-A HID、RS-485、中文字体；Tab5 与 Tab5X 固件不同 |
| UiFlow2 键盘 API | https://uiflow-micropython.readthedocs.io/en/latest/tab5/keyboard.html | `tab5.keyboard.Keyboard`，地址 0x6D |
| 出厂固件编译教程 | https://docs.m5stack.com/en/esp_idf/m5tab5/userdemo | 文档站仍写 ESP-IDF v5.4.2 |
| 恢复出厂固件 | https://docs.m5stack.com/en/guide/tab5/restore_factory | 主控固件恢复 |
| 恢复 C6 固件 | https://docs.m5stack.com/en/guide/tab5/c6_wifi_restore | 需 USB-TTL 接 C6 下载口 |
| Home Assistant HMI | https://docs.m5stack.com/en/homeassistant/applications/dashboard/tab5_ha_hmi | 官方 ESPHome + LVGL 面板、三种屏幕、已知限制 |

## 3. 官方 GitHub 与 Espressif 组件

| 来源 | URL | 用途 |
| --- | --- | --- |
| M5Tab5-UserDemo | https://github.com/m5stack/M5Tab5-UserDemo | 出厂演示源码。当前 README 区分 Tab5 与 Tab5X，并要求 ESP-IDF v5.5.7 |
| esphome-yaml | https://github.com/m5stack/esphome-yaml | 官方 HMI 配置 |
| M5Unified | https://github.com/m5stack/M5Unified | Arduino / ESP-IDF 统一库源码 |
| M5GFX | https://github.com/m5stack/M5GFX | 显示与触摸库源码 |
| ESP32-P4 产品页 | https://www.espressif.com/en/products/socs/esp32-p4 | 芯片多媒体能力；无线需外接协处理器 |
| ESP32-P4 v1.3 数据手册 | https://documentation.espressif.com/esp32-p4-chip-revision-v1.3_datasheet_en.pdf | v1.x 双核最高 360 MHz |
| ESP32-P4 系列数据手册 | https://documentation.espressif.com/esp32-p4_datasheet_en.pdf | v3.x 双核最高 400 MHz |
| ESP32-P4 v3.x 用户指南 | https://documentation.espressif.com/esp32-p4-chip-revision-v3.x_user_guide_en.pdf | v1.x 与 v3.x 固件不能共用 |
| ESP32-C6 数据手册 | https://documentation.espressif.com/esp32-c6_datasheet_en.pdf | 2.4 GHz Wi-Fi 6、BLE、Zigbee、Thread |
| Tab5 BSP | https://components.espressif.com/components/espressif/m5stack_tab5 | ESP-IDF 板级支持，检索时为 1.3.4 |
| esp-bsp Tab5 | https://github.com/espressif/esp-bsp/tree/master/bsp/m5stack_tab5 | BSP 源码与能力表 |
| BSP 示例 | https://github.com/espressif/esp-bsp/tree/master/examples | 显示、摄像头、SD 卡、USB HID 等示例 |

BSP 能力表与 M5Stack 文档页不一致的地方，产品规格跟 M5Stack 文档页，使用 BSP 时再核对其当前驱动列表。

官方商店博文 https://shop.m5stack.com/blogs/news/m5stack-tab5-and-corep4x-now-support-pocketjs-for-native-typescript-ui 确认 Tab5 支持 PocketJS，并把示例仓库指向 `pocket-nexus/m5stack-firmware`。该仓库不是 M5Stack 或 Espressif 组织仓库，只作官方博文点名的参考，不作为规格来源。

## 4. 补充来源

以下来源可以用来了解外界观察和生态，不能改写第 1 至第 3 节的规格或 API。

### 4.1 分销与目录

| 来源 | URL | 为何只作补充 |
| --- | --- | --- |
| DigiKey C145 | https://www.digikey.com/en/products/detail/m5stack-technology-co-ltd/C145/26740595 | 分销价格和商品描述 |
| DigiKey K145 | https://www.digikey.com/en/products/detail/m5stack-technology-co-ltd/K145/26740594 | 分销价格 |
| Switch Science | https://www.switch-science.com/products/10378 | 分销页，主频写法跟商店页，不跟文档页 |
| Mouser 规格 PDF | https://www.mouser.com/pdfDocs/Tab5.pdf | 转载规格，不替代文档页 |

### 4.2 评测

| 来源 | URL | 可保留的补充信息 |
| --- | --- | --- |
| CNX Software 第一部分 | https://www.cnx-software.com/2025/05/14/m5stack-tab5-review-part-1-unboxing-teardown-and-first-try-of-the-esp32-p4-and-esp32-c6-5-inch-iot-devkit/ | 2025-05 样机试用记录，含早期摄像头预览和供电观察 |
| CNX Software 第二部分 | https://www.cnx-software.com/2025/05/18/m5stack-tab5-review-getting-started-esp32-p4-esp-idf-framework-arduino-ide/ | 早期工具链体验。当前 API 以官方文档和仓库为准 |
| Tao of Mac | https://taoofmac.com/space/reviews/2026/07/18/1920 | 作者自测的体积、发热和 USB 试验 |
| Cloudspress | https://www.cloudspress.com/m5stack-tab5-a-tablet-like-esp32-p4-hmi-not-an-android-tablet/ | 二手综述 |
| Circuit Digest | https://circuitdigest.com/review/getting-started-with-m5stack-tab5 | 上手文章 |

### 4.3 社区与其他项目

| 来源 | URL | 可保留的补充信息 |
| --- | --- | --- |
| ESPHome 设备页 | https://devices.esphome.io/devices/m5stack-tab5/ | ESPHome 站点上的配置示例。不覆盖 M5Stack 官方 HMI 文档 |
| LOADOUT | https://github.com/0day1day/loadout-tab5 | 社区启动器 |
| Lumi5 | https://github.com/fbiego/lumi5 | 社区触屏固件 |
| 社区 Arduino LVGL 演示 | https://github.com/nikthefix/M5Stack_Tab5_Arduino_Basic_LVGL_Demo | 早期社区示例 |
| 社区 Home Assistant 面板 | https://github.com/Axellum/M5-Tab5-ESPHome-LVGL | 社区面板实现 |
| PocketJS 参考仓库 | https://github.com/pocket-nexus/m5stack-firmware | 官方博文点名，但不是 M5Stack 或 Espressif 仓库 |
| GeaStack targets | https://github.com/geastack/targets | 文档页有 GeaStack 入口；该仓库不是 M5Stack 官方组织仓库 |

官方商店评论里的续航小时数、第三方引脚图，以及论坛讨论，同样只作补充。

## 5. 不作为 Tab5 依据的材料

工作区 `/agent/repos/BiuPet` 是 ESP32-S3 Codex 桌宠项目，不是 Tab5 的规格或 API 来源。

## 6. 建议优先保存的官方原件

1. https://docs.m5stack.com/zh_CN/core/Tab5
2. https://docs.m5stack.com/en/core/Tab5
3. https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1132/Tab5_Schematics_PDF.pdf
4. https://docs.m5stack.com/en/arduino/m5tab5/program
5. https://docs.m5stack.com/en/homeassistant/applications/dashboard/tab5_ha_hmi
6. https://github.com/m5stack/M5Tab5-UserDemo
7. https://components.espressif.com/components/espressif/m5stack_tab5
8. https://documentation.espressif.com/esp32-c6_datasheet_en.pdf
