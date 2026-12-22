# M5Burner 上的 Tab5 相关项目

检索时间：2026-12-19 下午（北京时间）。对象是 M5Stack 的固件目录网站，不是桌面烧录软件。本次只浏览目录，没有登录，没有烧录，也没有下载固件文件。

取用规则：官方条目优先作为开发参考。社区上传只作补充，文中已标明。产品规格和 API 仍以 M5Stack 文档站和官方 GitHub 为准。

## 1. 网站和本次能看到的范围

| 项目 | 结果 |
| --- | --- |
| 网站 | [https://burner.m5stack.com/](https://burner.m5stack.com/) |
| Tab5 设备页 | [https://burner.m5stack.com/device/tab5](https://burner.m5stack.com/device/tab5) |
| 全部固件 | [https://burner.m5stack.com/firmware](https://burner.m5stack.com/firmware) |
| 官方烧录工具说明 | [https://docs.m5stack.com/en/uiflow/m5burner/intro](https://docs.m5stack.com/en/uiflow/m5burner/intro) |
| 官方恢复出厂说明 | [https://docs.m5stack.com/en/guide/tab5/restore_factory](https://docs.m5stack.com/en/guide/tab5/restore_factory) |

网站可以不登录浏览设备和固件列表。页面上有 Log in / 登录入口，发布、个人固件和部分管理功能需要登录。本次没有登录。

页面是前端应用。直接打开 HTML 只能看到外壳。固件卡片要等页面自己的接口返回后才会出现。未带网站签名的接口请求返回 403「请求签名无效」。本次用浏览器打开公开页面，等列表加载完成后再记录。没有改网站数据，也没有调用烧录。

详情页公开可见：名称、说明、支持设备、发布者、下载量、当前版本、版本历史。部分条目给出源码或项目链接。详情页还写明网页烧录需要 Chrome 或 Edge 的 WebSerial。本次没有使用该功能。

桌面版 M5Burner 没有安装，也没有打开。官方文档把它列为 UIFlow 固件烧录工具。

另有旧地址 `https://m5burner-api.m5stack.com/api/firmware` 仍能返回 JSON，但其中 Tab5 分类只有 85 条，官方 UIFlow2 停在 v2.5.5。当前网站 Tab5 设备页是 116 条，UIFlow2.0 Tab5 是 v2.5.6。下面的清单以当前网站为准。

## 2. Tab5 和 Tab5X

设备列表共 58 个设备。其中有 **Tab5**，固件数 116，产品链接指向 [Tab5 文档页](https://docs.m5stack.com/en/core/Tab5)。

设备列表里没有 Tab5X。打开 `/device/tab5x` 和 `/device/tab5-x` 时，设备查询返回 404，页面没有给出该设备的固件列表。

在全部固件中搜索 `Tab5X` 和 `Tab5 X`，结果都是 0。搜索 `Tab5` 得到 122 条：其中 116 条就是 Tab5 设备页上的全部条目，另外 6 条属于其他设备，只是文字里提到了 Tab5。这 6 条列在第 7 节。

因此，当前 M5Burner 网站没有单独的 Tab5X 目录。名称或说明里也没有出现 Tab5X。

和芯片版本有关、但写在 Tab5 条目里的社区说明：

- Tab5 PC：页面写明当前镜像面向 ESP32-P4 v1.x，v3.x 镜像在其源码仓库。
- M5TabOS：页面写明面向 ESP32-P4 v1.x。
- Bruce 1.17 中文版：页面写明按早期 P4 修订重编，否则在该芯片上无法启动。

这些是社区页面自己的说法，不能代替官方规格。官方 UserDemo 仓库对 Tab5 与 Tab5X 的构建区分，不在本次 Burner 目录里。

相近但不是 Tab5 的设备：CoreP4X 有 17 条固件，页面为 [https://burner.m5stack.com/device/core-p4x](https://burner.m5stack.com/device/core-p4x)。它不是 Tab5X。

## 3. Tab5 目录概况

Tab5 设备页显示 116 条。其中官方 7 条，社区 109 条。分类可以重叠，所以分类数量之和大于 116。

| 分类 | 条数 |
| --- | --- |
| Tools | 29 |
| Games | 32 |
| Security Research | 6 |
| Network & Communication | 18 |
| IoT & Automation | 1 |
| Sensors & Monitoring | 10 |
| Navigation & Tracking | 7 |
| Audio & Media | 25 |
| Camera & Vision | 3 |
| Display & Art | 13 |
| Productivity | 9 |
| Robotics & Control | 1 |
| AI & Assistants | 3 |
| Development & Learning | 14 |
| UI & Launcher | 11 |
| E-books & Reading | 1 |
| Utilities | 18 |

列表按网站默认的 Latest 排序。版本和发布时间取当前公开版本。下载量取列表统计。

## 4. 官方固件

这 7 条在网站上标记为官方，发布者是 m5stack。它们是做 Tab5 应用时最先该看的目录项。

### UIFlow2.0 Tab5

- 作者：m5stack
- 类型：官方
- 作用：Tab5 的官方 UIFlow2 运行固件。
- 当前版本：v2.5.6
- 发布时间：2026-12-18 18:28（北京时间）
- 分类：Development & Learning
- 下载量：6742
- 页面：https://burner.m5stack.com/firmware/1897200000000002379
- 详情页给出的源码或项目链接：https://github.com/m5stack/uiflow-micropython
- 公开版本数：34。最近版本：v2.5.6（2026-12-18 18:28（北京时间））；v2.5.5（2026-11-18 15:08（北京时间））；v2.5.4（2026-10-30 12:57（北京时间））；v2.5.3（2026-09-11 13:22（北京时间））；v2.5.2（2026-09-10 16:23（北京时间））；v2.5.1（2026-08-21 15:31（北京时间））；另有 28 个更早版本
- 参考价值：官方图形化开发运行时。要用 UIFlow2 做应用，先看这一条，并对照官方 UIFlow2 文档。

### Nova Strike

- 作者：m5stack
- 类型：官方
- 作用：官方 IMU 演示：读取内置或 Port A 外接 BMI270，含姿态显示、倾斜测试和倾斜控制游戏。页面写明用 ESP-IDF 5.5.5 和 LVGL 9.5。
- 当前版本：v0.1
- 发布时间：2026-10-26 11:05（北京时间）
- 分类：Games、Development & Learning
- 下载量：62
- 页面：https://burner.m5stack.com/firmware/2114554019936804866
- 详情页没有给出源码链接。
- 参考价值：官方 IMU 和 LVGL 演示，能看到姿态界面、倾斜输入和外接 BMI270 的处理方式。

### Tab5 小智语音助手

- 作者：m5stack
- 类型：官方
- 作用：官方小智语音助手固件：配网、绑定控制台、用唤醒词对话。
- 当前版本：v2.2.6
- 发布时间：2026-06-17（北京时间，页面时间为当日 00:00）
- 分类：AI & Assistants
- 下载量：1219
- 页面：https://burner.m5stack.com/firmware/1897200000000000491
- 详情页没有给出源码链接。
- 公开版本数：5。最近版本：v2.2.6（2026-06-17（北京时间，页面时间为当日 00:00））；v2.2.2（2026-02-06（北京时间，页面时间为当日 00:00））；v2.0.4（2025-11-04（北京时间，页面时间为当日 00:00））；v2.0.3（2025-09-29（北京时间，页面时间为当日 00:00））；v1.8.4（2025-08-08（北京时间，页面时间为当日 00:00））
- 参考价值：官方语音助手成品固件，可对照麦克风、扬声器和配网流程。它不是通用应用框架。

### Tab5 UserDemo

- 作者：m5stack
- 类型：官方
- 作用：官方出厂演示固件。列表说明只有一句名称。
- 当前版本：v0.4
- 发布时间：2026-06-04（北京时间，页面时间为当日 00:00）
- 分类：Development & Learning
- 下载量：4749
- 页面：https://burner.m5stack.com/firmware/1897200000000001583
- 详情页没有给出源码链接。
- 公开版本数：4。最近版本：v0.4（2026-06-04（北京时间，页面时间为当日 00:00））；v0.3（2026-05-28（北京时间，页面时间为当日 00:00））；v0.2（2025-09-11（北京时间，页面时间为当日 00:00））；v0.1（2025-05-09（北京时间，页面时间为当日 00:00））
- 参考价值：官方出厂演示。恢复出厂和核对整机功能时用。源码不在 Burner 页上，官方文档指向 M5Tab5-UserDemo。

### Tab5 Keyboard UserDemo

- 作者：m5stack
- 类型：官方
- 作用：官方 Tab5 键盘演示：出厂测试、USB HID 输出和寄存器显示。
- 当前版本：v1.0.2
- 发布时间：2026-06-02（北京时间，页面时间为当日 00:00）
- 分类：Utilities
- 下载量：422
- 页面：https://burner.m5stack.com/firmware/1897200000000001896
- 详情页没有给出源码链接。
- 公开版本数：3。最近版本：v1.0.2（2026-06-02（北京时间，页面时间为当日 00:00））；v1.0.1（2026-06-01（北京时间，页面时间为当日 00:00））；v0.1（2026-05-29（北京时间，页面时间为当日 00:00））
- 参考价值：官方键盘配件演示，做键盘输入时对照。

### Tab5 ESP-Hosted Firmware Upgrade

- 作者：m5stack
- 类型：官方
- 作用：给机内 ESP32-C6 做无线升级的官方工具。页面写明若 C6 为 2.12.0，需先用线刷到其他版本。
- 当前版本：v1.0.0
- 发布时间：2026-04-27（北京时间，页面时间为当日 00:00）
- 分类：Development & Learning
- 下载量：721
- 页面：https://burner.m5stack.com/firmware/1897200000000002796
- 详情页没有给出源码链接。
- 参考价值：C6 升级工具，不是应用本身。页面写了 2.12.0 需要先线刷的限制。

### Tab5 ESP32-C6 Wi-Fi SDIO

- 作者：m5stack
- 类型：官方
- 作用：Tab5 机内 ESP32-C6 的官方默认 Wi-Fi 固件。
- 当前版本：v2.12.6
- 发布时间：2026-04-24（北京时间，页面时间为当日 00:00）
- 分类：Network & Communication
- 下载量：1632
- 页面：https://burner.m5stack.com/firmware/1897200000000002917
- 详情页给出的源码或项目链接：https://github.com/espressif/esp-hosted-mcu
- 公开版本数：2。最近版本：v2.12.6（2026-04-24（北京时间，页面时间为当日 00:00））；v1.4.1（2025-06-06（北京时间，页面时间为当日 00:00））
- 参考价值：机内 C6 无线固件，不是主控应用。应用要用 Wi-Fi 时，先确认机内 C6 版本。

官方文档里的出厂恢复步骤指向 M5Burner，但文档页本身没有写出 Burner 上的固件名称。网站上与出厂演示对应的官方条目是 **Tab5 UserDemo** v0.4。

## 5. 做 Tab5 应用时较有用的条目

下面分官方和社区。社区条目只说明别人已经在这块屏和这些接口上做过什么，不能覆盖官方 API。

### 5.1 优先看的官方条目

1. **Tab5 UserDemo**：整机演示和出厂固件。适合先确认屏幕、触摸、相机、音频和电源在官方固件里如何表现。
2. **UIFlow2.0 Tab5**：如果应用走 UIFlow2，这是当前官方运行固件，页面版本 v2.5.6，发布时间 2026-12-18 18:28（北京时间）。
3. **Nova Strike**：官方给出的 IMU + LVGL 示例，并写明 ESP-IDF 与 LVGL 版本。做姿态或倾斜交互时比游戏本身更有参考价值。
4. **Tab5 Keyboard UserDemo**：键盘配件的官方演示。
5. **Tab5 小智语音助手**：官方语音成品。做语音交互时用来对照配网和唤醒流程，识别效果仍要以官方材料和实机为准。
6. **Tab5 ESP32-C6 Wi-Fi SDIO** 和 **Tab5 ESP-Hosted Firmware Upgrade**：无线通路相关，不是界面应用。社区条目也提到 C6 版本会影响 Wi-Fi。

### 5.2 社区条目里值得看界面和整机结构的

这些是社区项目。

- **Lumi5**（社区，fbiego，1.3.0，2026-12-13 18:13（北京时间））：触控主屏、应用列表、锁屏和快捷设置，接近一个小型启动器。源码页写在详情里。 源码或项目链接：https://github.com/fbiego/lumi5。 页面：https://burner.m5stack.com/firmware/2129826667206324226
- **M5TabOS**（社区，cparadaa，0.9.2，2026-12-05 18:11（北京时间））：把相机、文件、电量、IMU 做成独立应用。页面说明了如何写自己的应用，并写明当前镜像面向 P4 v1.x。 源码或项目链接：https://github.com/cparadaa/M5TabOS-sistema。 页面：https://burner.m5stack.com/firmware/2108694717575491586
- **Tab5OS**（社区，Belekos，0.8.53，2026-11-02 09:31（北京时间））：一个较完整的触控工作台，覆盖文件、编辑、阅读和外接键鼠。适合看大屏信息架构，不适合当官方框架。 源码或项目链接：https://github.com/Belekos/Tab5OS。 页面：https://burner.m5stack.com/firmware/2117003702205779970
- **M5Launcher for Tab5**（社区，bmorcelli，3.1.0，2026-12-09 02:27（北京时间））：下载量在 Tab5 目录里很高。它解决的是多固件切换，不是业务应用本身。 源码或项目链接：https://github.com/bmorcelli/Launcher。 页面：https://burner.m5stack.com/firmware/1897200000000001838
- **Tab5 Launcher**（社区，UNICAT，0.3.0，2026-11-02 09:43（北京时间））：在闪存里保留多个应用并选择启动项。可和上一条对照启动器做法。 源码或项目链接：https://github.com/UNIZERSION/tab5-launcher.git。 页面：https://burner.m5stack.com/firmware/2112450909591392258
- **Tab5_AIO_Box**（社区，zhaoker，2026.0623，2026-06-10（北京时间，页面时间为当日 00:00））：中文输入、文件管理和 SSH 放在同一个触屏工具里，并给出源码链接。 源码或项目链接：https://github.com/zhaoker/M5stack_Tab5_AIO_box。 页面：https://burner.m5stack.com/firmware/1897200000000000843
- **Tab5 Media Player**（社区，Hiroki Kawakami，v2.2.0，2026-10-26 09:52（北京时间））：SD 卡和 U 盘上的视频、音乐、图片播放。做媒体应用时可看存储和播放分工。 源码或项目链接：https://github.com/Hiroki-Kawakami/Tab5-Media-Player。 页面：https://burner.m5stack.com/firmware/1897200000000002274
- **CardCam Tab5**（社区，Pressxtogo，v3.0，2026-12-10 07:02（北京时间））：机身摄像头和外接相机的切换。相机参数仍以官方文档为准。 详情页没有给出源码链接。 页面：https://burner.m5stack.com/firmware/2130799480080859138
- **ORBIT DRUM**（社区，UNICAT，0.4.9，2026-10-27 10:36（北京时间））：页面写明用 ESP-IDF 和 LVGL 做多点触控音频界面。 源码或项目链接：https://github.com/UNIZERSION/ORBIT-DRUM.git。 页面：https://burner.m5stack.com/firmware/2114795460067926017
- **OXFord 6000 For M5 Stack Tab5**（社区，xbenben，v0.0.1，2026-11-18 14:54（北京时间））：LVGL、本地数据库和 Tab5 键盘一起用的完整小应用。 源码或项目链接：https://github.com/BigBenLabs/OXFord-6000-For-M5-Stack-Tab5。 页面：https://burner.m5stack.com/firmware/2122905467292172290
- **Tab5 SSH Client**（社区，airpocket_，1.0.0，2026-06-26（北京时间，页面时间为当日 00:00））：Tab5 键盘加终端输入。做键盘应用时可以对照。 源码或项目链接：https://github.com/airpocket-soundman/Tab5_SSH_Client。 页面：https://burner.m5stack.com/firmware/1897200000000000666
- **M5Term**（社区，RiviaRammer，v1.0.0，2026-06-07（北京时间，页面时间为当日 00:00））：键盘加 VT100 终端，范围比上一条更小。 源码或项目链接：https://github.com/RiviaRammer/M5Term。 页面：https://burner.m5stack.com/firmware/1897200000000001932
- **TAB5 Serial Monitor**（社区，piaoxuebingfeng，V0.2，2026-03-21（北京时间，页面时间为当日 00:00））：串口监视和发送，适合对照 Tab5 的串口调试界面。 源码或项目链接：https://github.com/piaoxuebingfeng/M5TAB5-Demos/tree/main/m5tab5_lvgl_serial_monitor。 页面：https://burner.m5stack.com/firmware/1897200000000003347
- **LcdTap-Tab5**（社区，shapoco，20260712c，2026-07-12（北京时间，页面时间为当日 00:00））：把 Tab5 当作外接显示屏，用到 Grove I2C 和 M-Bus SPI。 源码或项目链接：https://github.com/shapoco/lcdtap/tree/main/example/m5tab5。 页面：https://burner.m5stack.com/firmware/1897200000000003036
- **Tab5 Fancy Clock**（社区，datou，1.2.0，2026-11-09 09:11（北京时间））：大屏时钟和主题，适合看 1280×720 上的静态界面。 源码或项目链接：https://github.com/yejun/tab5-fancy-clock。 页面：https://burner.m5stack.com/firmware/2106602350887444482
- **Tab5 Weather Clock**（社区，linclip，0.43.1，2026-12-10 21:30（北京时间））：联网时钟和天气，含触屏切换。 源码或项目链接：https://github.com/linclip/tab5-weather-clock。 页面：https://burner.m5stack.com/firmware/2131009734311837698
- **Tab5 VNC + Tailscale 触控远程桌面**（社区，gywan94，1.2.0，2026-12-09 09:27（北京时间））：触屏、软键盘和 Tab5 键盘一起用于远程桌面。 详情页没有给出源码链接。 页面：https://burner.m5stack.com/firmware/2128689443504959490
- **Tab5 PC**（社区，datou，1.10.0，2026-12-18 10:57（北京时间））：除了模拟器本身，它明确区分了 P4 v1.x 与 v3.x 镜像，并同时用到键盘、鼠标和触摸板。 源码或项目链接：https://github.com/yejun/tab5-pc。 页面：https://burner.m5stack.com/firmware/2113421816641167361
- **Tab5 HID Device**（社区，Hiroki Kawakami，v0.2，2026-01-24（北京时间，页面时间为当日 00:00））：把 Tab5 当作蓝牙键鼠。产品规格表没有把蓝牙写成规格，蓝牙能力要按官方 UIFlow2 API 核对。 源码或项目链接：https://github.com/Hiroki-Kawakami/Tab5-HID-Device。 页面：https://burner.m5stack.com/firmware/1897200000000000933
- **m5tab5-animal-quiz**（社区，samucarre，v.0.1，2025-07-08（北京时间，页面时间为当日 00:00））：社区用 UIFlow2 做的触控小应用，可和官方 UIFlow2 固件对照。 源码或项目链接：https://github.com/samucarre/m5tab5-animal-quiz。 页面：https://burner.m5stack.com/firmware/1897200000000003323

### 5.3 可以浏览、但不宜当作应用模板的

- 游戏和模拟器数量最多。它们能说明这块屏可以跑动画、触摸和声音，但通常不提供可复用的应用结构。
- 业余无线电、SDR、CarPlay、刷写另一台设备，都依赖额外硬件或特定用途。
- 标为 Security Research 的条目，以及 Evil-M5Tab5、Bruce、Wi-Fi RECON，只记录名称和页面。它们不作为本项目的开发参考。
- Aurora 的页面提到额外蓝牙音频模块。这不是 Tab5 文档页上的板载规格。

## 6. Tab5 设备页完整清单

按网站 Latest 顺序。类型只分官方和社区。源码链接只在详情页给出时记录。

| # | 名称 | 作者 | 类型 | 作用 | 版本 | 发布时间 | 源码或项目链接 | 页面 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Galactic Defenders | zipper_x | 社区 | 竖屏触控街机射击游戏，使用触摸、扬声器和板载存储保存最高分。 | 1 | 2026-12-19 05:52（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2134043609513234434 |
| 2 | Chess | drunk_man_101 | 社区 | 触控国际象棋，可悔棋和赛后回放。 | V0.0.2 | 2026-12-19 05:50（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000002658 |
| 3 | UIFlow2.0 Tab5 | m5stack | 官方 | Tab5 的官方 UIFlow2 运行固件。 | v2.5.6 | 2026-12-18 18:28（北京时间） | https://github.com/m5stack/uiflow-micropython | https://burner.m5stack.com/firmware/1897200000000002379 |
| 4 | CORE5 | Pierre747 | 社区 | 在 Tab5 触屏上做 MeshCore 离网 LoRa 消息，需要相应无线硬件。 | 0.9.43 | 2026-12-18 18:09（北京时间） | https://github.com/Pierre747/Core5 | https://burner.m5stack.com/firmware/2132216158928367618 |
| 5 | Tab5 Spectrum Analyzer | nullbeing | 社区 | 手持频谱仪和 SDR 接收，配合 USB RTL-SDR 棒。 | 1.0.1 | 2026-12-18 18:08（北京时间） | https://github.com/nullbeing/tab5sa | https://burner.m5stack.com/firmware/2112423994558074881 |
| 6 | Tab5 PC | datou | 社区 | 在 Tab5 上运行 DOS/386/486 环境，支持键盘、鼠标和把触摸屏当触控板。页面写明面向 ESP32-P4 v1.x，v3.x 镜像在源码仓库。 | 1.10.0 | 2026-12-18 10:57（北京时间） | https://github.com/yejun/tab5-pc | https://burner.m5stack.com/firmware/2113421816641167361 |
| 7 | GRUVPAKT T8 | AFGgust | 社区 | 八轨 groovebox。页面写明需要 Tab5、8Encoder、Tab5 键盘和 FAT32 microSD。 | 0.7.240 | 2026-12-17 09:56（北京时间） | https://afgust.com/products/gruvpakt/ | https://burner.m5stack.com/firmware/2115790204373901313 |
| 8 | Monster for Cyberspace | mcojocari | 社区 | 把设备做成 cyberspace.online 文字社交网络的客户端。 | v4.1.2 | 2026-12-17 08:24（北京时间） | https://monster.sumat.org | https://burner.m5stack.com/firmware/2124667079543963649 |
| 9 | Lothesome Audio Analyzer | Sudrien | 社区 | 实时音频频谱，输入可来自内置麦克风、耳机口或 USB 音频。 | v0.4.0 | 2026-12-15 18:31（北京时间） | https://github.com/Sudrien/lothesome-audio-analyzer-for-m5tab5/ | https://burner.m5stack.com/firmware/2109842006201364482 |
| 10 | Errant Moving Map | Sudrien | 社区 | 配合 GNSS 模块显示周围地图。 | v0.3.3 | 2026-12-15 18:31（北京时间） | https://github.com/Sudrien/errant-moving-map | https://burner.m5stack.com/firmware/2129038611662548993 |
| 11 | Unprofitable Mahjong | Sudrien | 社区 | 单人麻将式图案游戏。 | v0.4.0 | 2026-12-15 13:23（北京时间） | https://github.com/Sudrien/unprofitable-mahjong/ | https://burner.m5stack.com/firmware/2111668363832152065 |
| 12 | TAB-LIN | bas_ic | 社区 | 通过 USB-A 连接并控制 Marlin 3D 打印机的终端。 | 001 | 2026-12-14 10:15（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2131920267780681729 |
| 13 | TulipCC for Tab5 | halasun | 社区 | 把 TulipCC（MicroPython、编辑器、合成器）移植到 Tab5 屏幕。 | 20241213 | 2026-12-14 10:13（北京时间） | https://github.com/MinoruInachi/tulipcc | https://burner.m5stack.com/firmware/2104900222973767682 |
| 14 | Lumi5 | fbiego | 社区 | 触控优先的启动器：主屏磁贴、应用列表、锁屏和快捷设置。 | 1.3.0 | 2026-12-13 18:13（北京时间） | https://github.com/fbiego/lumi5 | https://burner.m5stack.com/firmware/2129826667206324226 |
| 15 | Yaesu Tab5 Remote Control | paolosv | 社区 | Yaesu 电台 CAT 遥控的测试版。 | v1.0 | 2026-12-12 00:06（北京时间） | https://paoloiu1olr.github.io/iu1olr-firmware/ | https://burner.m5stack.com/firmware/2131419712200036353 |
| 16 | CW Sense decoder for Tab5 | paolosv | 社区 | 用内置麦克风解码附近电台扬声器里的摩斯码。 | v0.4 | 2026-12-11 23:00（北京时间） | https://github.com/PaoloIU1OLR/CW-Sense-Tab5 | https://burner.m5stack.com/firmware/2131403261795815425 |
| 17 | Tab5 Spotify Lyrics Visualizer | New-Kringster | 社区 | 全屏显示 Spotify 歌词。 | v1 | 2026-12-11 12:06（北京时间） | https://github.com/New-Kringster/Tab5Spotify | https://burner.m5stack.com/firmware/2131238789106028545 |
| 18 | Tab5 Weather Clock | linclip | 社区 | 双地点天气时钟，显示 NTP 时间和预报。 | 0.43.1 | 2026-12-10 21:30（北京时间） | https://github.com/linclip/tab5-weather-clock | https://burner.m5stack.com/firmware/2131009734311837698 |
| 19 | NanoTab | paolosv | 社区 | 远程查看和操作天线测量仪。 | v0.5 | 2026-12-10 17:02（北京时间） | https://github.com/PaoloIU1OLR/NanoTab | https://burner.m5stack.com/firmware/2130626412767248385 |
| 20 | CardCam Tab5 | Pressxtogo | 社区 | 把 Tab5 做成相机，可用机身摄像头或外接 Unit CamS3。 | v3.0 | 2026-12-10 07:02（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2130799480080859138 |
| 21 | TABSdr | paolosv | 社区 | 通过公共网络接收机收听短波，不需要本地射频棒。 | v0.7 | 2026-12-09 23:02（北京时间） | https://github.com/PaoloIU1OLR/TABSdr | https://burner.m5stack.com/firmware/2129182651947200514 |
| 22 | Tab5 VNC + Tailscale 触控远程桌面 | gywan94 | 社区 | 把 Tab5 做成 VNC 触控远程桌面，可走局域网或 Tailscale，并支持 Tab5 键盘。 | 1.2.0 | 2026-12-09 09:27（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2128689443504959490 |
| 23 | Maker Fighter | higedaruma | 社区 | 触控 3D 格斗游戏。 | V1.5 | 2026-12-09 07:52（北京时间） | https://maker-fighter.com/ | https://burner.m5stack.com/firmware/2106926270773600257 |
| 24 | M5Launcher for Tab5 | bmorcelli | 社区 | 从 SD 卡、M5Burner 目录或网页界面加载其他固件的启动器。 | 3.1.0 | 2026-12-09 02:27（北京时间） | https://github.com/bmorcelli/Launcher | https://burner.m5stack.com/firmware/1897200000000001838 |
| 25 | OrcSDR | hardcoreerik | 社区 | 配合 USB RTL-SDR 的软件无线电。页面还写了 C6 固件版本与启动器无线功能的关系。 | 0.7,0 | 2026-12-08 14:09（北京时间） | https://github.com/hardcoreerik/OrcSDR | https://burner.m5stack.com/firmware/2106208906285293569 |
| 26 | Defeatist Music Player | Sudrien | 社区 | 本地音乐、网络电台和录音播放器，并支持部分 USB 音频和存储设备。 | v0.8.1 | 2026-12-08 05:27（北京时间） | https://github.com/Sudrien/defeatist-music-player-for-m5tab5 | https://burner.m5stack.com/firmware/2105794206972125185 |
| 27 | MeshCore-P4 Tab5 (native MeshCore) | Skillie-ZA | 社区 | Tab5 上的 MeshCore 节点界面，含消息和节点地图。 | 1.0.1 | 2026-12-07 11:17（北京时间） | https://github.com/Skillie-ZA/MeshCore-P4 | https://burner.m5stack.com/firmware/2128477927291793409 |
| 28 | Jinxed Writer | Sudrien | 社区 | 接 USB 键盘的写作固件，可把文稿发到邮箱。 | v0.1.0 | 2026-12-07 11:13（北京时间） | https://github.com/Sudrien/jinxed-writer-for-m5tab5/ | https://burner.m5stack.com/firmware/2129041942267080705 |
| 29 | Spurious Dictionary Reader | Sudrien | 社区 | 离线词典阅读器。 | v0.1.0 | 2026-12-07 11:11（北京时间） | https://github.com/Sudrien/spurious-dictionary-reader | https://burner.m5stack.com/firmware/2129043764968992770 |
| 30 | M5TabOS | cparadaa | 社区 | 带主屏和应用的社区系统，含相机、文件、电量、IMU 等应用。页面写明面向 ESP32-P4 v1.x，并给出写应用的源码地址。 | 0.9.2 | 2026-12-05 18:11（北京时间） | https://github.com/cparadaa/M5TabOS-sistema | https://burner.m5stack.com/firmware/2108694717575491586 |
| 31 | HamRadio Suite Tab5 | paolosv | 社区 | 面向大触屏重做的业余无线电工具套件。 | v2.34 | 2026-12-05 17:35（北京时间） | https://github.com/PaoloIU1OLR/OLR-hamsuite-TAB5 | https://burner.m5stack.com/firmware/2127820628239888385 |
| 32 | M5Tab5 Launcher 汉化版 | liukain73 | 社区 | 中文界面的 Tab5 应用中心，应用放在 SD 卡。页面称基于官方开源 Launcher 汉化。 | 1.00 | 2026-12-04 15:59（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2128736262393999361 |
| 33 | Overpass Satellite Tracker | gadget_heaven | 社区 | 计算未来过境的亮卫星，并提示观测时间和方位。 | 1.0.0 | 2026-12-02 10:20（北京时间） | https://github.com/craigdianesmith-glitch/tab5-overpass/releases/tag/v1.0.0 | https://burner.m5stack.com/firmware/2127651188474949634 |
| 34 | Bruce 1.17 中文版 · M5Stack Tab5（ESP32-P4） | liukain73 | 社区 | Bruce 的社区中文移植。页面写明按早期 ESP32-P4 修订重编，并声明仅用于已授权测试。 | 1.171 | 2026-12-01 14:18（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2127647306474631170 |
| 35 | Miryoku style keyboard | hozioner | 社区 | 两台 Tab5 组成分体键盘，再以蓝牙键盘鼠标连到电脑。 | 1 | 2026-11-30 10:32（北京时间） | https://github.com/hhoozzii/tab5-split-keyboard | https://burner.m5stack.com/firmware/2126823746898276354 |
| 36 | Overhead Flight Tracker | gadget_heaven | 社区 | 显示附近航班的 ADS-B 跟踪器。 | 1.6.0 | 2026-11-24 09:06（北京时间） | https://github.com/craigdianesmith-glitch/tab5-adsb-flight-tracker-cpp | https://burner.m5stack.com/firmware/2105405056561324034 |
| 37 | Quansheng K1 Viewer | F4HWN | 社区 | 把 Tab5 做成泉盛对讲机的外接屏幕和触控键盘。 | 1.2.6 | 2026-11-23 10:24（北京时间） | https://github.com/armel/uv-k1-k5v3-firmware-custom | https://burner.m5stack.com/firmware/2119081865472811010 |
| 38 | RONTO8 : Pico8 emulator for M5 TAB5 | Layer8 | 社区 | 面向 Tab5 的 PICO-8 兼容模拟器。 | 0.65 | 2026-11-23 09:53（北京时间） | https://github.com/layer812/R8T5 | https://burner.m5stack.com/firmware/2124319284177879041 |
| 39 | OXFord 6000 For M5 Stack Tab5 | xbenben | 社区 | 离线单词训练，使用 LVGL、SQLite 和 Tab5 键盘。 | v0.0.1 | 2026-11-18 14:54（北京时间） | https://github.com/BigBenLabs/OXFord-6000-For-M5-Stack-Tab5 | https://burner.m5stack.com/firmware/2122905467292172290 |
| 40 | 口哨化箫 - Tab5 实时箫声演奏 | gywan94 | 社区 | 用口哨控制音高，实时转成箫声。 | 1.0.0 | 2026-11-17 17:49（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2122601783576444930 |
| 41 | Arduventure - Tab5 黑白触控冒险 | gywan94 | 社区 | 黑白竖屏触控冒险游戏移植。 | 1.0.0 | 2026-11-17 15:01（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2122558170192625665 |
| 42 | carPlay-Tab5 | TinkerZhang | 社区 | 实验性有线 CarPlay 固件。页面写明未获 Apple 认证。 | 1.0.0 | 2026-11-16 10:43（北京时间） | https://github.com/sky18Dragon/CarPlay-Tab5 | https://burner.m5stack.com/firmware/2121545205725216770 |
| 43 | Tab5 ADB | Hiroki Kawakami | 社区 | 从 Tab5 通过 USB 或网络连接 Android 设备并做调试操作。 | v1.0.0 | 2026-11-16 10:39（北京时间） | https://github.com/Hiroki-Kawakami/Tab5-ADB | https://burner.m5stack.com/firmware/1897200000000000989 |
| 44 | 98TAB5 | mochimochi-man | 社区 | PC-9801 模拟器。 | 1.3.0 | 2026-11-16 10:37（北京时间） | https://github.com/mochimochi-man/98TAB5 | https://burner.m5stack.com/firmware/2116739475079532546 |
| 45 | Evil-M5Tab5 | 7h30th3r0n3 | 社区 | 社区安全研究类上传。页面称覆盖无线和网络测试功能。不作为应用开发参考。 | v1.5.8 | 2026-11-16 10:12（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2121871437058752513 |
| 46 | Tab5 Web Display | datou | 社区 | 配合电脑端程序，把网页画面投到 Tab5 并用触摸操作。 | 1.6.0 | 2026-11-13 09:30（北京时间） | https://github.com/yejun/tab5-web-display | https://burner.m5stack.com/firmware/2110230556684087298 |
| 47 | Goop | crackulator | 社区 | 用倾斜和触摸互动的小模拟。 | 1.0 | 2026-11-10 09:46（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2119809185456234497 |
| 48 | Bridges Game | crackulator | 社区 | 触控桥梁逻辑游戏。 | 1.0 | 2026-11-10 09:46（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2119809553573519361 |
| 49 | Planet Simulator | crackulator | 社区 | 触控行星引力模拟。 | 2.0 | 2026-11-09 13:49（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2119660509756825601 |
| 50 | Tab5 Fancy Clock | datou | 社区 | 模拟加数字的桌面时钟，多种主题。 | 1.2.0 | 2026-11-09 09:11（北京时间） | https://github.com/yejun/tab5-fancy-clock | https://burner.m5stack.com/firmware/2106602350887444482 |
| 51 | Tab5 Spotify | UNICAT | 社区 | Spotify 遥控界面，音乐在其他 Spotify 设备上播放。 | 1.9.4 | 2026-11-04 09:59（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2117671811206971393 |
| 52 | vgmM5 Tab5 | Layer8 | 社区 | 从 microSD 播放 VGM 等游戏音乐。 | R67 | 2026-11-04 09:47（北京时间） | https://github.com/Layer812/vgmM5 | https://burner.m5stack.com/firmware/2117649721087066113 |
| 53 | Tab5 Launcher | UNICAT | 社区 | 可在闪存中保留多个应用、从 SD 卡或网络安装并选择启动项的启动器。 | 0.3.0 | 2026-11-02 09:43（北京时间） | https://github.com/UNIZERSION/tab5-launcher.git | https://burner.m5stack.com/firmware/2112450909591392258 |
| 54 | Tab5OS | Belekos | 社区 | 触控工作台：写作、绘图、阅读、媒体、地图和通信，并支持外接键盘鼠标。 | 0.8.53 | 2026-11-02 09:31（北京时间） | https://github.com/Belekos/Tab5OS | https://burner.m5stack.com/firmware/2117003702205779970 |
| 55 | Oddlings - Tab5 - v2.7 | ericliberda | 社区 | 程序生成生物的实时模拟，页面写明同时面向 CoreS3 和 Tab5。 | V2.8 | 2026-10-29 10:15（北京时间） | https://github.com/ericliberda7/oddlings | https://burner.m5stack.com/firmware/2115136810697170946 |
| 56 | ORBIT DRUM | UNICAT | 社区 | 多点触控鼓机、步进音序和混音效果。页面写明用 ESP-IDF 和 LVGL 编写。 | 0.4.9 | 2026-10-27 10:36（北京时间） | https://github.com/UNIZERSION/ORBIT-DRUM.git | https://burner.m5stack.com/firmware/2114795460067926017 |
| 57 | Nova Strike | m5stack | 官方 | 官方 IMU 演示：读取内置或 Port A 外接 BMI270，含姿态显示、倾斜测试和倾斜控制游戏。页面写明用 ESP-IDF 5.5.5 和 LVGL 9.5。 | v0.1 | 2026-10-26 11:05（北京时间） | 页面未给出 | https://burner.m5stack.com/firmware/2114554019936804866 |
| 58 | Tab5 Media Player | Hiroki Kawakami | 社区 | 从 SD 卡或 U 盘播放视频、音乐和图片。 | v2.2.0 | 2026-10-26 09:52（北京时间） | https://github.com/Hiroki-Kawakami/Tab5-Media-Player | https://burner.m5stack.com/firmware/1897200000000002274 |
| 59 | X68K Tab : SHARP X68000 Emulator | Layer8 | 社区 | SHARP X68000 模拟器。 | 1.05 | 2026-10-26 09:46（北京时间） | https://github.com/Layer812/X68KTab5 | https://burner.m5stack.com/firmware/2112515478166786049 |
| 60 | DECK//OS | p4ws1tr0n | 社区 | 配合 Tab5 键盘的终端式掌上环境，触摸作为备用操作。 | 1.3.0 | 2026-10-23 17:00（北京时间） | https://github.com/hey-its-brian/tab5-cyberdeck | https://burner.m5stack.com/firmware/2110806719916756993 |
| 61 | TAB5 Cockpit | yama2010 | 社区 | 夜间着陆飞行模拟。 | 0.0.2 | 2026-10-23 16:58（北京时间） | https://github.com/K-Yama2010/TAB5_Cockpit | https://burner.m5stack.com/firmware/2113543682596872194 |
| 62 | simhP4 PDP-7 UNIX V0 | Layer8 | 社区 | 在 Tab5 上运行早期 PDP-7 UNIX 的模拟。 | 1.0 | 2026-10-21 09:16（北京时间） | https://github.com/Layer812/simhP4 | https://burner.m5stack.com/firmware/2112514781358673922 |
| 63 | Aurora | UNICAT | 社区 | 离线音乐播放器。页面提到可选的内部蓝牙音频模块，这不是 Tab5 文档页规格。 | 1.3.17 | 2026-10-19 11:27（北京时间） | https://github.com/UNIZERSION/aurora-player.git | https://burner.m5stack.com/firmware/2109267870592823298 |
| 64 | PIXEL TOWER DEFENSE | andjiang | 社区 | 触控像素塔防。 | 0.5.4 | 2026-10-19 11:19（北京时间） | https://github.com/andjiang0083/pixel-tower-defense | https://burner.m5stack.com/firmware/2109325922859773953 |
| 65 | Tab5 Screen Streamer | Hiroki Kawakami | 社区 | 通过专用 USB 线和电脑软件，把电脑画面传到 Tab5。 | v2.0.0 | 2026-10-19 11:16（北京时间） | https://github.com/Hiroki-Kawakami/Tab5-Screen-Streamer | https://burner.m5stack.com/firmware/1897200000000000494 |
| 66 | retro-go Tab5 | andjiang | 社区 | 多机种掌机模拟器，页面称 GBA 可满帧运行。 | 0.4.10 | 2026-10-14 10:02（北京时间） | https://github.com/andjiang0083/retro-go-tab5 | https://burner.m5stack.com/firmware/2105333864932450305 |
| 67 | TAB5-Burner | BillyBag3 | 社区 | 用一台 Tab5 给另一台写入镜像。 | 0.0.1 | 2026-10-14 09:59（北京时间） | https://github.com/BillyBag2/Tab5-Burner | https://burner.m5stack.com/firmware/2110140397120679937 |
| 68 | Matrix Rain Clock — M5Stack Tab5 | andjiang | 社区 | 联网对时的矩阵雨时钟。 | 1.3.5 | 2026-10-12 10:07（北京时间） | https://github.com/andjiang0083/matrix-rain-tab5 | https://burner.m5stack.com/firmware/1897200000000000841 |
| 69 | Tab5-Launchpad | akpalanaza | 社区 | 把触摸屏做成 USB MIDI 打击垫控制器。 | v1.0.1 | 2026-10-08 17:40（北京时间） | https://github.com/Retr0Kr0dy/Tab5-Launchpad | https://burner.m5stack.com/firmware/2107983481092317186 |
| 70 | Letter From The Deep TAB5 | mochimochi-man | 社区 | 触控或 USB 操作的海洋探索作品。 | 1.0.0 | 2026-10-04 08:19（北京时间） | https://github.com/mochimochi-man/LetterFromTheDeep_TAB5 | https://burner.m5stack.com/firmware/2106361550547066881 |
| 71 | Devour Sphere for Tab5 | shapoco | 社区 | 3D 射击游戏，页面称作为图形库示例。 | 3.7 | 2026-10-02 21:32（北京时间） | https://github.com/shapoco/devour-sphere | https://burner.m5stack.com/firmware/2105447430725443586 |
| 72 | M5 Music Tab5 | JerryKeeper | 社区 | 离线音乐终端：步进音序、采样合成和多个内置应用。 | v3.1.0 | 2026-09-14 13:53（北京时间） | https://github.com/Fangbrbr/M5MusicTab5 | https://burner.m5stack.com/firmware/2092861362661629954 |
| 73 | Tab5 PAL | flex177 | 社区 | 运行《仙剑奇侠传》Windows 95 版。页面写明固件不含游戏资源。 | 0.1.2 | 2026-08-19 11:38（北京时间） | https://github.com/frostynova/m5stack-tab5-pal | https://burner.m5stack.com/firmware/2087843091706568706 |
| 74 | LcdTap-Tab5 | shapoco | 社区 | 把 Tab5 当作大尺寸显示屏，侧面 Grove 作 I2C 从设备，背面 M-Bus 作 SPI 从设备。 | 20260712c | 2026-07-12（北京时间，页面时间为当日 00:00） | https://github.com/shapoco/lcdtap/tree/main/example/m5tab5 | https://burner.m5stack.com/firmware/1897200000000003036 |
| 75 | M5Stack Tab5 NotePad | shmusica | 社区 | 带屏幕键盘的 SD 卡记事本。 | v0.01 | 2026-07-06（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000078 |
| 76 | Tab5 SSH Client | airpocket_ | 社区 | 配合 Tab5 键盘的 SSH 终端，并带本地 shell 和脚本运行。 | 1.0.0 | 2026-06-26（北京时间，页面时间为当日 00:00） | https://github.com/airpocket-soundman/Tab5_SSH_Client | https://burner.m5stack.com/firmware/1897200000000000666 |
| 77 | MacOS | VmThings | 社区 | 运行经典 Macintosh 系统的模拟器，需要相应 ROM。 | v2.8 | 2026-06-20（北京时间，页面时间为当日 00:00） | https://github.com/yuleshow/M5Tab-Macintosh | https://burner.m5stack.com/firmware/1897200000000002242 |
| 78 | Tab5 小智语音助手 | m5stack | 官方 | 官方小智语音助手固件：配网、绑定控制台、用唤醒词对话。 | v2.2.6 | 2026-06-17（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000491 |
| 79 | tab5 nc1020,nc2000,nc2600模拟器 | gywan94 | 社区 | 文曲星系列模拟器，需要自行准备存储卡中的 ROM。 | 1.0 | 2026-06-12（北京时间，页面时间为当日 00:00） | https://github.com/gywan94/m5stack-tab5-nc1020 | https://burner.m5stack.com/firmware/1897200000000003001 |
| 80 | tab5 nc1020 模拟器 | gywan94 | 社区 | 文曲星 NC1020 模拟器，可用全屏或 Tab5 键盘操作。页面称没有提供源码。 | 1.0 | 2026-06-11（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001874 |
| 81 | Tab5_AIO_Box | zhaoker | 社区 | 多功能工具箱：SSH、拼音输入、文件管理、网页访问存储卡和在线升级。 | 2026.0623 | 2026-06-10（北京时间，页面时间为当日 00:00） | https://github.com/zhaoker/M5stack_Tab5_AIO_box | https://burner.m5stack.com/firmware/1897200000000000843 |
| 82 | tab5 gb，gbc,gba，snes模拟器rento | gywan94 | 社区 | GB、GBA、NES 等掌机模拟器入口。 | 1.3 | 2026-06-08（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001867 |
| 83 | M5WSJTx | RiviaRammer | 社区 | 配合键盘做 FT8 编码解码和通联流程，可用 NTP 和 RTC 保持时间。 | v1.0.0 | 2026-06-08（北京时间，页面时间为当日 00:00） | https://github.com/RiviaRammer/M5WSJTx | https://burner.m5stack.com/firmware/1897200000000000793 |
| 84 | M5Term | RiviaRammer | 社区 | 把 Tab5 和键盘做成 VT100 终端。 | v1.0.0 | 2026-06-07（北京时间，页面时间为当日 00:00） | https://github.com/RiviaRammer/M5Term | https://burner.m5stack.com/firmware/1897200000000001932 |
| 85 | Tab5 UserDemo | m5stack | 官方 | 官方出厂演示固件。列表说明只有一句名称。 | v0.4 | 2026-06-04（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001583 |
| 86 | GPSDO Dashboard | Majkiello | 社区 | GPS 驯服振荡器和 GNSS 监测面板。 | V4 | 2026-06-04（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001577 |
| 87 | Tab5 Keyboard UserDemo | m5stack | 官方 | 官方 Tab5 键盘演示：出厂测试、USB HID 输出和寄存器显示。 | v1.0.2 | 2026-06-02（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001896 |
| 88 | Tab5 ESP-Hosted Firmware Upgrade | m5stack | 官方 | 给机内 ESP32-C6 做无线升级的官方工具。页面写明若 C6 为 2.12.0，需先用线刷到其他版本。 | v1.0.0 | 2026-04-27（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000002796 |
| 89 | Tab5 ESP32-C6 Wi-Fi SDIO | m5stack | 官方 | Tab5 机内 ESP32-C6 的官方默认 Wi-Fi 固件。 | v2.12.6 | 2026-04-24（北京时间，页面时间为当日 00:00） | https://github.com/espressif/esp-hosted-mcu | https://burner.m5stack.com/firmware/1897200000000002917 |
| 90 | Token Validator for M5Tab5 | theuncancelable | 社区 | 用 NFC 制作卡片的社区工具。 | v7 | 2026-04-10（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000002095 |
| 91 | Palm Cards for M5Tab5 | theuncancelable | 社区 | 从 SD 卡读取讲稿，把 Tab5 当演讲提示卡。 | v4 | 2026-04-10（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000586 |
| 92 | TAB5 Serial Monitor | piaoxuebingfeng | 社区 | 监视并发送两路串口的终端。 | V0.2 | 2026-03-21（北京时间，页面时间为当日 00:00） | https://github.com/piaoxuebingfeng/M5TAB5-Demos/tree/main/m5tab5_lvgl_serial_monitor | https://burner.m5stack.com/firmware/1897200000000003347 |
| 93 | CHESS For M5Stack Tab5 | shmusica | 社区 | 可对本地或远程引擎下棋的国际象棋。 | v0.0.2 | 2026-03-05（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000076 |
| 94 | Tab5 极简时钟 | swacksun | 社区 | 极简时钟，通过热点网页配置 Wi-Fi 对时。 | 0.0.1 | 2026-02-24（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000003139 |
| 95 | RunMan I | YO3HJV | 社区 | 从 SD 卡播放常见音频格式的简易播放器。 | 1.0 | 2026-02-23（北京时间，页面时间为当日 00:00） | https://github.com/yo3hjv/RunMan1 | https://burner.m5stack.com/firmware/1897200000000001458 |
| 96 | Wi-Fi RECON | geekonthebeach | 社区 | 社区无线扫描类工具。不作为应用开发参考。 | 1.2 | 2026-02-14（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000443 |
| 97 | M5MonsterC5-Tab5 | OyczE | 社区 | 面向附加测试板的社区固件，页面称也可配合 Tab5。 | 1.5.0 | 2026-02-04（北京时间，页面时间为当日 00:00） | https://github.com/C5Lab/M5MonsterC5-Tab5 | https://burner.m5stack.com/firmware/1897200000000001000 |
| 98 | Tab5 HID Device | Hiroki Kawakami | 社区 | 把 Tab5 做成蓝牙键盘和鼠标。蓝牙用法以官方 API 为准，产品规格表未列蓝牙。 | v0.2 | 2026-01-24（北京时间，页面时间为当日 00:00） | https://github.com/Hiroki-Kawakami/Tab5-HID-Device | https://burner.m5stack.com/firmware/1897200000000000933 |
| 99 | M5StackTab5MusicBoxEN | ayama | 社区 | 英文界面的音乐盒创作应用。 | 1.1 | 2026-01-22（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001728 |
| 100 | M5StackTab5MusicBoxJP | ayama | 社区 | 日文界面的音乐盒创作应用。 | 1.1 | 2026-01-22（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001647 |
| 101 | xiaozhi-esp32 | iliasarh | 社区 | 社区移植的语音聊天固件。 | v2.2.2 | 2025-12-27（北京时间，页面时间为当日 00:00） | https://github.com/78/xiaozhi-esp32/tree/main/main/boards/m5stack-tab5 | https://burner.m5stack.com/firmware/1897200000000000385 |
| 102 | Dual RF Head - M5 - Tab5 | cgroen | 社区 | 配合 Dual Head RF 模块的 Tab5 应用。 | 1.05/0.17 | 2025-12-26（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001026 |
| 103 | m5tab5-animal-quizV2_SDCARD | samucarre | 社区 | 儿童触控问答，题目在 SD 卡，含语音朗读。 | 2.0 | 2025-12-24（北京时间，页面时间为当日 00:00） | https://github.com/samucarre/m5tab5-animal-quiz | https://burner.m5stack.com/firmware/1897200000000001389 |
| 104 | 小智AI PRO | edison_wang | 社区 | 社区语音助手，含提醒、音乐和知识库等页面说明。 | v2.0.5 | 2025-12-23（北京时间，页面时间为当日 00:00） | https://github.com/hougeai/xiaozhiPro | https://burner.m5stack.com/firmware/1897200000000002271 |
| 105 | Reversi | drunk_man_101 | 社区 | 触控黑白棋，可悔棋和回放。 | 0.0.1 | 2025-12-19（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000002396 |
| 106 | Fruits Game | drunk_man_101 | 社区 | 记忆和反应类触控水果游戏。 | 0.0.1 | 2025-12-18（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000002543 |
| 107 | Tetris for M5Stack Tab5 | shmusica | 社区 | 触控俄罗斯方块，也可接 Port A 模块。 | v0.0.3 | 2025-12-02（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000973 |
| 108 | WaveFlow Player For TAB5 | shmusica | 社区 | 从存储卡显示 JPEG 并播放 MP3。 | v0.0.3 | 2025-11-27（北京时间，页面时间为当日 00:00） | https://github.com/musicaJack/M5Stack_Tab5_Converter/blob/main/mp3_convert.py | https://burner.m5stack.com/firmware/1897200000000000453 |
| 109 | Tab5MicTalk | nate86 | 社区 | 用内置麦克风采集音频，并在设备网页上查看。 | 1.00 | 2025-11-26（北京时间，页面时间为当日 00:00） | https://github.com/ns96/CardputerMicTalk/tree/main/Tab5MicTalk | https://burner.m5stack.com/firmware/1897200000000000634 |
| 110 | JPEG Viewer for M5Stack Tab5 | shmusica | 社区 | 从存储卡浏览 JPEG 图片。 | V0.0.3 | 2025-11-14（北京时间，页面时间为当日 00:00） | https://github.com/musicaJack/M5Stack_Tab5_Converter/blob/main/convert.py | https://burner.m5stack.com/firmware/1897200000000000519 |
| 111 | M5 PONG | mearsuit | 社区 | 触控 Pong。页面称上传的镜像可能尚不能正常工作。 | 1 | 2025-11-13（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000001174 |
| 112 | TAB5-WEATHER-CLOCK-TMP711V4 | fermintm | 社区 | LVGL 天气时钟，含温度、月相和预报。 | 0.4 | 2025-11-05（北京时间，页面时间为当日 00:00） | https://github.com/fermintm/TAB5-WEATHER-CLOCK-TMP711V4 | https://burner.m5stack.com/firmware/1897200000000002452 |
| 113 | TAB5_必应每日画报时钟 | piaoxuebingfeng | 社区 | 开机获取必应每日壁纸的时钟，需先配置 Wi-Fi。 | V1.0 | 2025-09-16（北京时间，页面时间为当日 00:00） | https://github.com/piaoxuebingfeng/M5TAB5-Demos/tree/main/m5tab5_getbingwallpaper_clock | https://burner.m5stack.com/firmware/1897200000000002707 |
| 114 | Tab5 for Alfa-SLR-camera | sohtamei | 社区 | 通过 USB 把 Tab5 用作索尼微单的外接监视和控制屏。 | 0.3 | 2025-08-23（北京时间，页面时间为当日 00:00） | https://github.com/sohtamei/CrCmd.tab5 | https://burner.m5stack.com/firmware/1897200000000003107 |
| 115 | Tab5 Roll-a-Ball | shi78ge | 社区 | 用 IMU 倾斜控制的滚球游戏。 | 0.0.1 | 2025-08-13（北京时间，页面时间为当日 00:00） | 页面未给出 | https://burner.m5stack.com/firmware/1897200000000000049 |
| 116 | m5tab5-animal-quiz | samucarre | 社区 | 用 UIFlow2 / MicroPython 做的儿童动物问答。 | v.0.1 | 2025-07-08（北京时间，页面时间为当日 00:00） | https://github.com/samucarre/m5tab5-animal-quiz | https://burner.m5stack.com/firmware/1897200000000003323 |

## 7. 搜索 Tab5 时出现、但不在 Tab5 设备页上的条目

这些条目的支持设备不是 Tab5。列出来是为了说明搜索 `Tab5` 的 122 条和设备页 116 条为什么不一致。

| 名称 | 作者 | 支持设备 | 类型 | 版本 | 发布时间 | 页面 | 和 Tab5 的关系 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MeshCore Companion — Unit C6L | Pierre747 | Unit C6L | 社区 | v1.19.3 | 2026-12-18 10:40（北京时间） | https://burner.m5stack.com/firmware/2130583052618727426 | 说明里提到可经 Grove 接到 Tab5，固件本身属于 Unit C6L。 |
| NanoADV | paolosv | Cardputer-Adv | 社区 | v0.5 | 2026-12-10 16:27（北京时间） | https://burner.m5stack.com/firmware/2130657764946378753 | Cardputer-Adv 条目。同作者另有 Tab5 上的 NanoTab。 |
| CarPlay + StackChan Body · CoreP4X | zhuzhe | CoreP4X | 社区 | 1.1.0 | 2026-12-09 23:10（北京时间） | https://burner.m5stack.com/firmware/2130132694686543874 | CoreP4X 条目，不是 Tab5。 |
| Oddlings - CoreS3 V2.7 | ericliberda | CoreS3 | 社区 | V2.8 | 2026-10-29 10:15（北京时间） | https://burner.m5stack.com/firmware/2115135464006819841 | CoreS3 版本。说明文字提到 Tab5，Tab5 版本另列在设备页。 |
| OrcDial | hardcoreerik | Dial | 社区 | 0.1.0-beta.1 | 2026-10-10 16:14（北京时间） | https://burner.m5stack.com/firmware/2108661869611085825 | Dial 固件，用来遥控 Tab5 上的 OrcSDR。 |
| M5MonsterC5-CardputerADV | OyczE | Cardputer-Adv | 社区 | 1.8.4 | 2026-02-11（北京时间） | https://burner.m5stack.com/firmware/1897200000000002371 | 支持设备写的是 Cardputer-Adv。说明里提到也可配合 Tab5。 |

## 8. 使用这些条目时的界限

- 官方文档和官方 GitHub 仍是规格与 API 的依据。Burner 上的社区说明可能过时，也可能写了文档页没有的能力。
- 同一名称在旧接口和当前网站上的版本可能不同。以当前网站详情页为准。
- 社区条目对屏幕驱动、P4 芯片修订和 C6 固件版本的说法，要用实机贴纸和官方文档核对。
- 本次没有验证任何固件能否在 Tab5 上运行。
