# M5Stack Tab5 设备资料

资料整理日期：2026-12-19。本文没有实机测量。来源链接见 `tab5-sources.md`。

## 取用规则

- **规格以官方文档为主。** 产品参数、包装、引脚、操作限制，优先采用 `docs.m5stack.com` 的 Tab5 文档页。文档页没有、但官方商店页写了的项，单独标明来自商店页。
- **API 以官网或官方 GitHub 为准。** 包括 M5Stack 文档站、M5Stack 官方 GitHub，以及 Espressif 官方数据手册、组件页和 `espressif` 仓库。这些来源与文档页冲突时，两边都记录，不互相覆盖。
- **评测、分销页、社区项目只作补充。** 它们放在文末，不能改写官方规格或 API。
- 工作区 `/agent/repos/BiuPet` 是 ESP32-S3 Codex 桌宠项目，不是 Tab5 资料。

## 1. 产品定位

官方文档把 Tab5 定义为面向开发者的便携智能物联网终端。用途包括智能家居控制、远程监控、工业自动化、物联网原型和教育。

| 项目 | 文档页 | 说明 |
| --- | --- | --- |
| 标准版 | SKU C145：Tab5 + 1 根 1.25-6P 单头端子线，不含电池 | 文档页 |
| 套件版 | SKU K145：另含 NP-F550 2000 mAh 可拆卸电池 | 文档页 |
| 首次发布 | 2025-05-09 | 文档页版本变更 |
| 开发平台 | UiFlow2、Arduino IDE、ESP-IDF、PlatformIO | 文档页 |
| 官方商店标价 | 页面显示 $55.00，电池写为 optional | 官方商店页，检索日 |
| 键盘配件 | Tab5 Keyboard，70 键，接 Ext.Port1，默认 I2C 地址 0x6D | 官方键盘文档；商店页标价 $11.00 |

文档页和商店页目前都只列出 C145 / K145。官方仓库 `m5stack/M5Tab5-UserDemo` 的 README 另外写了 Tab5X，SKU 为 C145-X / K145-X。文档站产品页在本次检索中没有单独的 Tab5X 规格页。Tab5X 的构建参数见第 4 节，不把它写成文档页规格。

## 2. 硬件规格

以下以文档页规格表为主。

### 2.1 计算与存储

| 项目 | 文档页 |
| --- | --- |
| 主控 | ESP32-P4NRW32，RISC-V 32 位双核 360 MHz，低功耗单核 40 MHz |
| 无线模组 | ESP32-C6-MINI-1U |
| Flash | 16 MB |
| PSRAM | 32 MB Octal |
| 无线 | 2.4 GHz Wi-Fi 6、Thread、Zigbee |

官方商店页把同一型号的主频写成 400 MHz。产品规格以文档页的 360 MHz 为准。官方 UserDemo 仓库把 Tab5 构建为 360 MHz、PSRAM 200 MHz，把 Tab5X 构建为 400 MHz、PSRAM 250 MHz。这是官方 GitHub 的构建说明，不改写文档页上的 C145 / K145 规格。

Espressif 资料说明：ESP32-P4 本身没有 Wi-Fi 射频，无线由协处理器承担。ESP32-C6 数据手册写明该芯片支持 2.4 GHz Wi-Fi 6、Bluetooth 5 LE、Zigbee 和 Thread。

Tab5 文档页规格表的无线项写的是 2.4 GHz Wi-Fi 6、Thread、Zigbee，没有把蓝牙列入规格表。官方 API 另有说法：M5Stack 的 UIFlow2 Tab5 页写明可通过板载 ESP32-C6 使用 2.4 GHz Wi-Fi 6 和 Bluetooth LE，并指向 `network.WLAN` 与 `bluetooth` 模块。键盘文档在 HID 模式里也写到可配合 Tab5 的 USB / BLE 转发。产品规格表仍按文档页记录。使用蓝牙时，按官方 UiFlow2 API 页，不把分销页或评测中的蓝牙字样当作依据。

ESP32-P4 数据手册还列出 MIPI-CSI、MIPI-DSI、ISP、PPA、JPEG、H.264 和 USB OTG。这些是芯片能力。Tab5 是否把每一项都做成可用接口，以 Tab5 文档和官方 API 为准。

### 2.2 显示、触控、摄像头、音频

| 项目 | 文档页 |
| --- | --- |
| 屏幕 | 5 英寸 IPS TFT，1280×720，MIPI-DSI |
| 当前规格表中的驱动 | 显示触控一体 IC：ST7123 / ST7121 |
| 历史屏幕版本 | 2025-10-14 前为 ILI9881C + GT911；之后为 ST7123；2026-04-28 起为 ST7121 |
| 摄像头 | SC2356，2 MP，1600×1200，MIPI-CSI |
| 音频 | ES8388 编解码，ES7210 AEC 前端，双麦克风，1 W @ 8 Ω 扬声器 NS4150B，3.5 mm 耳机孔 |

官方要求用机身背部贴纸确认屏幕驱动。最新 M5Unified 和 M5GFX 兼容三代屏幕。版本要求：M5Unified >= 0.2.23，M5GFX >= 0.2.30。ST7123 / ST7121 复位时，扩展芯片上的 LCD_RST 拉低要用推挽或开漏，拉高要改成输入上拉，否则会干扰 I2C。

官方 Arduino 触摸示例写明：Tab5 最多支持 5 点触摸。官方麦克风示例写明：该示例路径下麦克风和扬声器不能同时使用，录音前要结束扬声器，播放前要结束麦克风。这是该 Arduino 示例的用法限制。M5Stack 的 Home Assistant HMI 文档另行写了 ES7210 与 ES8388 的全双工音频路径，用于语音助手。两条官方材料描述的是不同软件路径。

官方 I2C 地址索引为 Tab5 C145/K145 列出：ES8388 0x10、GT911 0x14、RX8130CE 0x32、SC2356 0x36、ES7210 0x40、INA226 0x41、PI4IOE5V6408-1 0x43、PI4IOE5V6408-2 0x44、ST7123 0x55、BMI270 0x68。该索引没有单独列出 ST7121。文档页 PinMap 把 ST7121 的触摸地址也写成 0x55。

### 2.3 传感、时钟、电源

| 项目 | 文档页 |
| --- | --- |
| 运动传感器 | BMI270 六轴，可中断唤醒 |
| RTC | RX8130CE，可定时中断唤醒；超级电容 70000 μF / 3.3 V |
| 电源监测 | INA226 |
| 充电 | IP2326 |
| 升降压 | MP4560 |
| 电池 | NP-F550，7.4 V，2000 mAh，14.8 Wh |
| 续航 | 亮度 50%、Wi-Fi 常连、后台任务运行时，满电 8.23 V 放到 6.0 V，约 6 小时 |
| 按键 | 电源键：单击开机，双击关机，长按进入下载模式 |
| 安装 | 侧面 1/4″-20 三脚架螺母 |

官方充电与供电说明：

1. 开机并完成初始化后才能充电，关机不能充电。
2. 电池低于 6 V 会进入保护。再充电前要拆电池、复位、装回，再从 USB Type-C 充电。保护期内先涓流，电压超过 6 V 后进入正常充电。
3. 断电或换电池前先关机。直接断电后至少等 5 秒再上电，否则 IMU 可能无法初始化。

官方认证页在本次检索中，为 Tab5 C145/K145 只列出 RoHS 证书（2025-05-23）。该页没有列出 CE、FCC 等其他证书。

### 2.4 接口

| 接口 | 文档页 |
| --- | --- |
| USB Type-A | Host |
| USB Type-C | USB 2.0 Device，充电输入；用于烧录和充电 |
| RS-485 | SIT3088，120 Ω 终端电阻可切换，供电 6–24 V |
| HY2.0-4P | PORT.A：GND、5 V、G53、G54 |
| M5-Bus | 背部 30 针 |
| Ext.Port | 2.54-10P |
| 其他座 | RS-485 为 HC1.25-6P，内部 USB 为 MX1.25-4P |
| microSD | 支持 SPI 或 SDIO 引脚模式 |
| Stamp 焊盘 | 文档写支持 Cat.M / NB-IoT / LoRaWAN 等模块 |
| 天线 | 内置 3D 天线，规格表写 2 个 MMCX 外置天线口 |

官方商店页把 USB Type-C 写成 USB 2.0 OTG。Espressif BSP 组件页的概述也写 USB 2.0 OTG。产品接口规格以文档页的 USB 2.0 Device 为准。做 USB 设备或 OTG 功能时，再对照所用官方 API 实测，不能用商店页覆盖文档页。

文档页 PinMap 和 Arduino Wi-Fi 页把外置天线写成 SMA；规格表写 MMCX。接线前以规格表和实物为准，并记录这处官方用词不一致。

Arduino 电源文档给出官方 API：`M5.Power.setExtOutput()`。`ext_PA` 同时控制 M5-Bus、HY2.0-4P 和 2.54-10P，这三路不能单独开关。`ext_USB` 只控制 USB-A。`M5.begin()` 后这些 5 V 输出默认打开。

### 2.5 尺寸、重量、温度

| 项目 | 文档页 | 商店页 |
| --- | --- | --- |
| Tab5 尺寸 | 128.0 × 80.0 × 12.0 mm | 同 |
| 套件尺寸 | 128.0 × 80.0 × 26.7 mm | 同 |
| Tab5 重量 | 120.9 g | 118.4 g |
| 套件重量 | 217.6 g | 217.3 g |
| 电池重量 | 96.7 g | 98.9 g |
| 工作温度 | 规格表未列 | 0–40 °C |

尺寸和重量以文档页为准。工作温度只出现在官方商店页，文档页规格表没有这一项。

## 3. 引脚

内部 I2C：SDA = G31，SCL = G32。地址见第 2.2 节。

文档页 PinMap：

- 摄像头：SCL G32，SDA G31，MCLK G36，数据走专用 CSI 线；复位在扩展芯片 0x43。
- ES8388：MCLK G30，SCLK G27，DSDIN G26，LRCK G29。
- ES7210：MCLK G30，SCLK G27，ASDOUT G28，LRCK G29。
- 背光：G22。触摸中断：G23。
- ESP32-C6：SDIO D0–D3 = G11、G10、G9、G8；CMD G13；CLK G12；RESET G15；IO2 = G14。Arduino Wi-Fi 示例使用同一组 SDIO 引脚。
- microSD SPI：MISO G39，CS G42，SCK G43，MOSI G44。Arduino microSD 示例使用这组 SPI 引脚，卡格式为 FAT32。
- microSD SDIO：DAT0–DAT3 = G39–G42，CLK G43，CMD G44。
- RS-485：RX G21，TX G20，DIR G34。
- Tab5 Keyboard：SDA G0，SCL G1，INT G50。

扩展芯片 0x43：P0 天线切换，P1 扬声器使能，P2 外部 5 V，P4 LCD 复位，P5 触摸复位，P6 摄像头复位，P7 耳机检测。扩展芯片 0x44：P0 C6 供电，P3 USB-A 供电，P4 关机脉冲，P5 快充使能，P6 充电状态，P7 充电使能。Arduino Wi-Fi 文档用 `M5.getIOExpander(0).digitalWrite(0, false/true)` 切换内置或外置天线，初始化默认内置天线。

文档页已渲染的 PinMap 没有给出 Ext.Port 的完整十针表。键盘文档确认该口使用 G0、G1、G50。其余 Ext.Port 引脚应对照官方原理图 PDF，不采用第三方引脚图作为依据。

M5-Bus 按文档页底视图：MOSI G18，MISO G19，SCK G5，RXD0 G38，TXD0 G37，PC_RX G7，PC_TX G6，SDA G31，SCL G32，以及 G16、G17、G45、G52、G3、G4、G2、G48、G47、G35、G51，电源脚为 3V3、5V、BAT、HVIN。

## 4. 官方 API 与软件

### 4.1 Arduino

官方入口：开发板选 `M5Tab5`，安装 M5Unified 和 M5GFX。

已核对的官方 Tab5 Arduino 文档：

| 页面 | API 或限制 |
| --- | --- |
| 编译上传 | https://docs.m5stack.com/en/arduino/m5tab5/program |
| 触摸 | `M5.Touch`，最多 5 点。https://docs.m5stack.com/en/arduino/m5tab5/touch |
| 麦克风 | `M5.Mic`。示例中麦克风与扬声器不能同时开。https://docs.m5stack.com/en/arduino/m5tab5/mic |
| 扬声器 | `M5.Speaker`。https://docs.m5stack.com/en/arduino/m5tab5/speaker |
| Wi-Fi | `WiFi.setPins(...)`，STA 与 AP。https://docs.m5stack.com/en/arduino/m5tab5/wifi |
| microSD | Arduino `SD` 库，SPI 引脚见上。https://docs.m5stack.com/en/arduino/m5tab5/microsd |
| IMU | `M5.Imu`。https://docs.m5stack.com/en/arduino/m5tab5/imu |
| RTC | `M5.Rtc`。https://docs.m5stack.com/en/arduino/m5tab5/rtc |
| 电源 | `M5.Power.isCharging()`、`getBatteryVoltage()`、`getBatteryLevel()`、`setExtOutput()`。https://docs.m5stack.com/en/arduino/m5tab5/power |

部分示例要求 M5Stack 开发板管理版本 >= 3.2.2。库源码仓库是 `github.com/m5stack/M5Unified` 和 `github.com/m5stack/M5GFX`。

### 4.2 UiFlow2

官方上手页：https://docs.m5stack.com/en/uiflow2/Tab5/program 。用 M5Burner 烧录 Tab5 固件，再用 Access Code 或 USB 连接 `uiflow2.m5stack.com`。

文档页链接的 UiFlow2 文档指向 M5Stack 的 UIFlow2 编程指南。该指南的 Tab5 页列出：

- 显示 1280×720、电容触摸、BMI270、扬声器、麦克风、RX8130CE
- 电池与充电，以及 PORT.A / M-BUS 共用 5 V 和 USB Type-A 供电
- microSD、RS-485、Grove、M-Bus
- 摄像头：实时预览、JPEG 拍照、二维码扫描。示例包括全屏 HD 预览、点击保存 1280×720 JPEG，以及默认 QVGA 的二维码扫描；示例写明改成 VGA 会变慢
- Wi-Fi 6（2.4 GHz）和 Bluetooth LE，分别使用 `network.WLAN` 与 `bluetooth`
- USB Type-A 主机支持 HID 键盘和鼠标；另有 `usb.device` 包
- 固件包含中文字体 `AlibabaPuHuiTiCN24`
- Tab5 与 Tab5X 需要不同固件

键盘 API 在 `tab5.keyboard.Keyboard`，默认地址 0x6D，示例引脚为 SDA G0、SCL G1，模式包括 `MODE_CHAR`。

### 4.3 ESP-IDF

文档页给出的出厂固件编译教程仍写推荐 ESP-IDF v5.4.2：https://docs.m5stack.com/en/esp_idf/m5tab5/userdemo 。

官方仓库 `github.com/m5stack/M5Tab5-UserDemo` 当前 README 要求加载 ESP-IDF v5.5.7，并写明 ESP-IDF 6.x 因摄像头初始化问题不受支持。构建时要按板型选择芯片修订：

| 板型 | README 中的选择 | CPU | PSRAM |
| --- | --- | --- | --- |
| Tab5X，仓库默认 | 关闭 “revisions < 3.0” | 400 MHz | 250 MHz |
| Tab5 | 打开，最低修订 v1.0 | 360 MHz | 200 MHz |

两套固件要分开构建。若 Wi-Fi 报告协处理器版本不匹配，README 要求用仓库内的 ESP-Hosted 2.12.12 固件更新 ESP32-C6。

文档教程和仓库 README 的 ESP-IDF 版本不同。编译当前仓库时以该仓库 README 为准；文档站教程仍保留 v5.4.2 的写法。

Espressif 组件 `espressif/m5stack_tab5` 是官方 BSP。检索时组件页版本为 1.3.4。能力表列出显示、LVGL、触摸、音频、扬声器、麦克风、microSD、摄像头和 IMU。能力表把摄像头控制器写成 SC202CS，屏幕驱动只列 ili9881c 和 st7123。产品摄像头型号和当前屏幕型号以 M5Stack 文档页为准。BSP 能力表不覆盖文档页上的 SC2356 和 ST7121 表述。

BSP 列出的示例包括显示、音频与图片、摄像头预览、LVGL 演示、SD 卡、传感器和 USB HID。

### 4.4 PlatformIO

文档页给出的示例使用 pioarduino 平台和开发板名 `esp32-p4-evboard`，并依赖 M5Unified 与 M5GFX。这是文档页上的官方示例配置。

### 4.5 Home Assistant

M5Stack 官方文档提供 Tab5 Home Assistant HMI：https://docs.m5stack.com/en/homeassistant/applications/dashboard/tab5_ha_hmi 。要求 ESPHome 2026.11.0 或更新。文档写明支持三种屏幕，可用 BMI270 自动旋转，并提供语音助手和媒体播放示例。配置仓库是 `github.com/m5stack/esphome-yaml`。

该文档同时列出限制：没有运行时实体发现；媒体进度条不能拖动定位；全屏重绘和整页滚动仍是性能瓶颈；ES7210 没有硬件 TDM，当前实现是软件 TDM；摄像头、SD 卡媒体、USB Host 界面和通用 RS-485 设备页不在这个演示范围内。

### 4.6 恢复与其他官方入口

- 主固件恢复：https://docs.m5stack.com/en/guide/tab5/restore_factory
- C6 Wi-Fi 固件恢复：https://docs.m5stack.com/en/guide/tab5/c6_wifi_restore 。C6 出厂预装 Wi-Fi SDIO 固件。恢复需要 USB-TTL 接 PCB 上预留的下载口。
- 文档页还列出 PocketJS 参考固件和 GeaStack 烧录入口。官方商店博文把 PocketJS 的 M5Stack 示例指向 `pocket-nexus/m5stack-firmware`。该仓库不属于 M5Stack 或 Espressif 组织，只作为官方博文点名的参考实现，其中的屏幕方向描述不改写文档页的 1280×720。

下载模式：USB 或电池供电时，长按电源键，绿色 LED 快闪后松开。Arduino 上手页写约 2 秒。

## 5. 建议起步路径

1. 确认包装是 C145 还是 K145，并看背部贴纸上的屏幕驱动。
2. 若官方仓库或启动信息表明是 Tab5X，按 UserDemo README 选择对应芯片修订，不要套用 Tab5 的 360 MHz 构建。
3. 先用官方 User Demo、UiFlow2 或 Arduino 示例确认屏幕、触摸、音频、Wi-Fi 和电池读数。
4. Arduino 应用按第 4.1 节的官方页面调用 API。ESP-IDF 应用优先对照当前 UserDemo README 和 Espressif BSP。
5. Home Assistant 面板使用 M5Stack 官方 HMI 文档，不改用其他站点的配置去覆盖它。

## 6. 由官方材料直接得出的限制

- 产品是开发终端，官方开发平台是 UiFlow2、Arduino、ESP-IDF 和 PlatformIO。
- 无线规格是 2.4 GHz。文档页没有写 5 GHz。
- 屏幕有三代驱动，旧库或其他驱动库可能不兼容。
- 标准版不含电池。关机不能充电。
- Arduino 麦克风示例不能同时开麦克风和扬声器。
- 官方 HMI 文档写明全屏重绘和整页滚动偏慢。
- 文档页没有给出摄像头帧率、识别准确率或模型。描述中的人脸识别和目标追踪只是能力说明。官方 UiFlow2 示例提供预览、拍照和二维码扫描，示例只写到 VGA 扫描会变慢，没有给出帧率或识别率。
- 产品规格表没有列出蓝牙。官方 UiFlow2 API 页把 Bluetooth LE 列为 Tab5 可用能力。
- 官方认证页目前只为 C145/K145 列出 RoHS。
- 工作温度只在商店页写成 0–40 °C。

## 7. 官方来源之间的不一致

| 项目 | 文档页 | 其他官方来源 | 取用 |
| --- | --- | --- | --- |
| 主频 | 360 MHz，ESP32-P4NRW32 | 商店页写 400 MHz；UserDemo README 区分 Tab5 360 MHz 与 Tab5X 400 MHz | C145/K145 产品规格跟文档页。构建当前官方演示时跟 README 的板型选择 |
| USB Type-C | USB 2.0 Device | 商店页和 BSP 概述写 USB 2.0 OTG | 产品接口跟文档页 |
| ESP-IDF 版本 | 教程写 v5.4.2 | UserDemo README 写 v5.5.7，且不支持 6.x | 编译该仓库时跟 README |
| 摄像头型号 | SC2356 | BSP 能力表写 SC202CS | 产品规格跟文档页 |
| 屏幕驱动 | 文档写三代，当前规格表写 ST7123 / ST7121 | BSP 能力表只列 ili9881c 和 st7123 | 产品规格跟文档页 |
| 外置天线 | 规格表 MMCX | PinMap 与 Arduino Wi-Fi 页写 SMA | 记录不一致，接线前看实物 |
| 重量 | 见第 2.5 节 | 商店页数字不同 | 跟文档页 |
| 蓝牙 | Tab5 规格表未列 | C6 数据手册有 BLE；官方 UiFlow2 Tab5 页列出 Bluetooth LE 和 `bluetooth` 模块；键盘文档提到 BLE 转发 | 规格表仍按文档页。做蓝牙功能时按官方 UiFlow2 API 页 |

## 8. 补充材料，不改写上文

以下内容来自评测、分销页或社区项目。它们只说明外界如何使用或评价这台机器，不能修改第 2 至第 7 节。

- CNX Software 在 2025-05 的评测记录了当时出厂演示的接口试用，并写到早期全屏摄像头预览帧率较低，以及无电池时某些 USB 供电口会导致反复重启。这是当时样机观察，不是官方帧率或供电规格。
- Tao of Mac 在 2026-07 的评测记录了电池体积、发热和 USB 主机试验。这些测量和判断不进入官方规格。
- DigiKey、Switch Science 等分销页的价格和商品描述，包括其中出现的蓝牙字样，不作为官方规格。
- `devices.esphome.io` 的 Tab5 页和社区 ESPHome 项目，只说明 ESPHome 生态里的配置方式。屏幕支持范围以 M5Stack 官方 HMI 文档为准。
- 社区固件，例如 LOADOUT、Lumi5，只说明有人做过启动器或触屏应用，不证明官方 API 的性能指标。

## 9. 和现有仓库的关系

`/agent/repos/BiuPet` 的目标板是 `esp32-s3-devkitc-1`，屏幕和引脚都不是 Tab5。不能把该仓库当作 Tab5 的硬件或 API 依据。
