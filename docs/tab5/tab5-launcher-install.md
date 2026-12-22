# 用 Launcher 安装 Tab5 固件

检索日期：2026-12-21（北京时间）。本文只整理安装办法，没有实机操作，也没有烧录。

设备已装 Launcher。生成的固件放到 `/Users/yanx/m5stack/bins/tab5`，规则见同目录 `tab5-firmware-output.md`。

**资料层级：** Launcher 是社区项目（作者 bmorcelli），不是 M5Stack 官方工具。Tab5 的下载模式、USB 口和 microSD 规格以官方文档为准。Launcher 的菜单、镜像格式和串口协议以该项目仓库、Wiki 和 M5Burner 上的社区条目为准。M5Burner 上同一发布者还有「Tab5 Launcher」（UNICAT）和「M5Tab5 Launcher 汉化版」，和本文说的 Launcher 不是同一个项目。

M5Burner 上的社区条目名是 **M5Launcher for Tab5**，发布者 bmorcelli。检索时页面版本是 **v3.1.0**，上传时间写 2026-12-08。条目说明：从 SD 卡加载 `.bin`，或从 M5Burner 目录、电脑/手机经 WebUI 下载。页面：https://burner.m5stack.com/firmware/1897200000000001838 。源码：https://github.com/bmorcelli/Launcher 。Wiki 首页写明它反映的是 2.8.0 发布线和 2.9.0 开发线，菜单细节以实机 3.1.0 为准。

## 1. 先分清两种「烧」

官方文档把 USB Type-C 写成烧录和充电口。开机时长按电源键约 2 秒，绿灯快闪后进入下载模式。Arduino 上传、M5Burner 的 Burn、官方恢复出厂，都走这条路，写入的是整机闪存。见：

- https://docs.m5stack.com/en/core/Tab5
- https://docs.m5stack.com/en/arduino/m5tab5/program
- https://docs.m5stack.com/en/guide/tab5/restore_factory

Launcher 装在自己的应用分区里。它从 SD、网络或串口取出应用镜像，写进另外的应用槽，自己留在闪存上。用官方下载模式再烧一个应用，会盖掉 Launcher。

Launcher 的串口推送不是 esptool。设备要先正常开机、停在 Launcher 里，再通过 USB 串口命令接收应用镜像。

## 2. 自己做的固件该交哪一种文件

Wiki 接受三类：

| 文件 | 含义 | 自研固件怎么拿 |
| --- | --- | --- |
| 应用镜像 | 文件开头是 ESP 镜像头，Launcher 写入一个 OTA 应用分区 | 优先用这个 |
| 合并镜像 | 一个文件里含 bootloader、分区表、应用，有时还有数据分区 | Launcher 能识别并抽出应用和它支持的数据分区 |
| LauncherHub 包 | 带元数据，说明需要哪些应用分区和数据分区 | 只在走在线目录时出现 |

来源：https://github.com/bmorcelli/Launcher/wiki/Obtaining-binaries-to-launch

自研时按构建系统取应用镜像，复制到 `/Users/yanx/m5stack/bins/tab5`，文件名用简单字符，扩展名必须是 `.bin`。Launcher 的 SD 列表默认只显示 `.bin`（`CFG` 里的只看 bin）。

- Arduino IDE：`Sketch > Export Compiled Binary`，取 `build` 目录里的 `项目名.ino.bin`，不要取 bootloader 或 partitions。项目作者在早期 issue 里也说过，Arduino 导出的应用 bin 可以直接给 Launcher，不必先合并。https://github.com/bmorcelli/Launcher/issues/2
- PlatformIO：`pio run` 之后取 `.pio/build/<环境>/firmware.bin`
- ESP-IDF：`idf.py build` 之后取 `build/<项目名>.bin`。这是应用镜像。`idf.py merge-bin` 得到的是给普通烧录器用的合并镜像，Launcher 也能装，但日常迭代用应用镜像更直接。官方构建说明：https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/start-project.html

不要交给 Launcher 的：另一块板的镜像、整片闪存转储、还要按特殊地址分别烧多个文件才能工作的包、依赖 Launcher 不支持的外部文件系统布局的镜像。Wiki 原文如此。

应用必须是 **ESP32-P4、面向这台 Tab5** 的构建。官方 UserDemo 和 UiFlow 文档都写明 Tab5 与 Tab5X 的固件不能互换。屏幕驱动有三代，固件自己要兼容机身贴纸上的那一代。这是官方限制，不是 Launcher 的检查项。

应用如果还依赖 SPIFFS、LittleFS，或 UIFlow2 一类的 `vfs` / `sys` 数据分区，只装应用镜像可能开机后缺文件。合并镜像里若带了这些分区，Launcher 可以一起装；也可以在安装时按提示复制 SPIFFS。`CFG > Ask to copy SPIFFS` 控制安装时是否询问。数据备份要 SD 卡，目录是 `/bkp`。

应用镜像交给 Launcher 之后，这份文件不能再单独用 esptool 从地址 0 烧进去。Launcher 写入的是它自己的应用槽，bootloader 和分区表仍是 Launcher 那一套。

## 3. 进入 Launcher

开机后先出现启动画面。当前源码里，触摸屏设备要点屏幕中央三分之一区域才会进入 Launcher。点启动画面上的应用卡片，会直接启动那个已装固件。什么都不点，并且没有勾选 `Boot to Launcher` 时，会启动上次选中的应用。启动画面停留时间可在 1 到 5 秒之间改（3.0.0 起）。

主菜单在有 SD 卡时通常是 `SD`、`OTA`、`WUI`、`USB`、`PMan`、`CFG`，以及已装应用。没有卡时 `SD` 和 `USB` 不可用。

Tab5 官方机身按键只有电源键。接了 Tab5 键盘时，方向键和回车可以导航；键盘接在机器的 Ext.Port（SDA GPIO0、SCL GPIO1、INT GPIO50）。CardKB2 一类走 Grove Port A（GPIO53 / GPIO54），那是另一路。

源码：https://github.com/bmorcelli/Launcher/blob/main/src/main.cpp 、https://github.com/bmorcelli/Launcher/blob/main/boards/m5stack-tab5/interface.cpp 。键盘脚位以官方文档为准：https://docs.m5stack.com/en/core/Tab5

## 4. 四种方便的装法

按「卡已经在机器里、电脑就在旁边」来排。下面步骤来自 Wiki，没有在实机上点过。

### 4.1 WebUI：开发时最省事

适合：电脑和 Tab5 在同一网络，或不想拔卡。

1. 在 Launcher 里打开 `WUI`。屏幕会显示地址。
2. 用浏览器打开该地址。Wiki 写的默认账号是 `admin`，密码是 `launcher`。用在不可信网络前，到 WebUI 的 `Config > User/Pass` 改掉。
3. 在 `OTA` 页上传本机的 `.bin` 并开始安装。也可以先把文件传到 SD，再从文件列表安装。
4. 一次只传一个文件。Wiki 写明上传是排队的，并行传容易让设备上的小 HTTP 服务断掉。

WebUI 需要 Wi-Fi。Tab5 的 Wi-Fi 走机内 ESP32-C6。Launcher 2.6.8 修过 Tab5 的 Wi-Fi 扫描和 AP 模式下的 WebUI。3.0.0 修过 Tab5 的 OTA 偶发崩溃。若从别的固件回到 Launcher 后出现没有 Wi-Fi，先看 `CFG` 里是否出现 `Retry WiFi Module`，并对照第 6 节。

### 4.2 USB 大容量存储：卡留在机器里，用电脑拷文件

适合：不想拔卡，也不想依赖 Wi-Fi。Tab5 从 Launcher 2.6.7 起有这个接口。

1. SD 卡插在机器里，USB Type-C 连电脑。官方文档把 Type-C 写成 Device 口，USB-A 是 Host 口。Launcher 源码里 Tab5 的大容量存储走的就是 Type-C。
2. 打开 `USB`。屏幕显示 USB 盘界面。此时串口会暂时让出 USB，拷完之前不要同时开串口监视。
3. 电脑上会出现 SD 卡。把 `.bin` 拷进去，再在电脑上弹出该盘。
4. 弹出或点屏幕上的退出后，回到 Launcher，打开 `SD`，选中文件，选 `Install`。

源码里退出条件是主机弹出，或设备上的退出操作。https://github.com/bmorcelli/Launcher/blob/main/src/massStorage.cpp

macOS 上曾经出现「看得到盘、挂载失败」。仓库 issue 记的是别的板，修复进了 3.0.0，原因之一是 USB 模式下 SD 时钟太慢。Tab5 是否每次都能自动挂载，本文没有验证。挂不上时改用读卡器或 WebUI。

### 4.3 SD 卡：最稳的离线办法

1. 卡格式见第 5 节。把 `.bin` 放到卡根目录或任意文件夹。OTA 下载默认进 `/downloads/`，自己编译的文件不必放进这个目录。
2. 卡插回 Tab5。官方 microSD 示例写明：卡的触点朝向与屏幕同一侧。https://docs.m5stack.com/en/arduino/m5tab5/microsd
3. 进入 Launcher，打开 `SD`，选中文件，选 `Install`。
4. 3.1.0 起，若文件名和已装应用相近，列表里还可能出现更新该项的选项。先看清再确认。

### 4.4 串口推送：适合反复改代码

这是 Launcher 自己的安装通道，会保留 Launcher。不要把它和官方下载模式混用。

仓库提供 `tools/serial_flasher.py`。脚本会：复位设备，等到启动画面的串口提示后发送进入 Launcher 的命令，识别合并镜像时只取出应用部分，再发送 `flash firmware` 或 `flash overwrite`。依赖 `pyserial` 和 `esptool`。这里的 esptool 只用来复位，不是 `write-flash`。

```bash
python3 serial_flasher.py -f /Users/yanx/m5stack/bins/tab5/你的固件.bin -p /dev/cu.usbmodemXXXX --overwrite
```

端口名以当时电脑上实际出现的串口为准。`--overwrite` 会复用同名应用已经占用的槽；不加这个参数时，脚本走 `flash firmware`。

手工协议在串口 Wiki 和源码里：设备先回到 `READY <大小>`，主机再按块发送应用镜像字节，设备回 `ACK`，最后回 `OK` 或 `ERR`。默认波特率脚本写的是 115200，大文件会比较慢。

- 脚本：https://github.com/bmorcelli/Launcher/blob/main/tools/serial_flasher.py
- 命令说明：https://github.com/bmorcelli/Launcher/wiki/Serial-interface

串口推送只送应用镜像，不附带数据分区。固件若必须带文件系统，改用 SD 或 WebUI 装合并镜像。

### 4.5 在线安装：只适合已经发布的固件

`OTA` 列出 Launcher 目录里的条目，可直接安装或先下载到 SD。自己刚编译、只存在本机的 bin，不会自动出现在这个列表里。若以后把 bin 放到设备能直接下载的地址，可以加到 Favorites。目录页：https://bmorcelli.github.io/Launcher/catalog.html

## 5. SD 卡格式

Launcher README 和 Wiki 的建议：

- 优先 SDHC，不要 SDXC
- 容量不超过 32 GB，作者写自己常用 8 GB 或 16 GB
- 格式化为 FAT32
- 分区表用 MBR，不用 GPT
- 2.8.0 起支持 exFAT 和更大的卡，但仍建议用小卡

官方 Arduino microSD 示例也使用 FAT32。官方文档同时列出 SPI 和 SDIO 两组脚。Launcher 的 Tab5 构建当前用 SPI 读卡（CS 42、SCK 43、MISO 39、MOSI 44），发布说明写这是为了和 Wi-Fi 共存。应用固件自己可以用 SDIO；Launcher 读卡失败时，先按上面的格式要求查卡。

## 6. 已知的坑

- **直接烧录会丢掉 Launcher。** 官方恢复出厂就是用 M5Burner 整片写入。需要回到出厂演示时，才走官方恢复文档。
- **启动画面太短。** 没点进 Launcher，机器会启动上次的应用。开发期间可打开 `CFG > Boot to Launcher`。Tab5 上有人报告这项在部分重启后仍会直接进入已装固件；作者在 issue 里解释，Tab5 为了让后续固件还能用 SD 卡，重启路径和别的板不同。遇到这种情况，在启动画面出现时点屏幕中央。https://github.com/bmorcelli/Launcher/issues/456
- **从别的固件回到 Launcher 后没有 Wi-Fi。** 社区 issue 记录过 `esp-hosted unavailable`，并提到 C6 协处理器版本和 Launcher 主机版本不一致时会失败。3.0.0 关闭了其中一张单，后来仍有人报告 3.x 上还能见到。OTA 和 WebUI 都依赖 Wi-Fi；Wi-Fi 不可用时改用 SD、USB 拷贝或串口推送。https://github.com/bmorcelli/Launcher/issues/440
- **文件名。** 用简单字符。Wiki 排错写：源文件名含特殊字符时先改名。
- **装错芯片或装错板。** 镜像必须是这台 Tab5 的 ESP32-P4 构建。Launcher 支持列表里 Tab5 从 2.6.0 起、芯片标 ESP32-P4。https://github.com/bmorcelli/Launcher/wiki/Supported-devices
- **只装应用、固件却要数据分区。** 开机后功能缺失时，按 Wiki 的办法：打开复制数据分区再装一次，或从 `/bkp` 恢复。
- **分区管理会改闪存布局。** `PMan` 和 WebUI 的 Partitions 能建、删、改分区。日常装应用不需要动这里。
- **UIFlow 1 不能和 Launcher 一起用。** 这是 Launcher README 的已知问题。当前官方 Tab5 图形化运行时是 UIFlow2。

## 7. 建议的日常顺序

1. 编译出应用 `.bin`，放到 `/Users/yanx/m5stack/bins/tab5`。
2. 卡已在机器里、电脑也在旁边：优先 WebUI 上传安装；没有 Wi-Fi 就开 `USB`，把文件拷到卡上再 `SD > Install`。
3. 反复改同一固件：用 `tools/serial_flasher.py --overwrite`，确认设备停在 Launcher，而不是官方下载模式。
4. 装完后若要换回 Launcher，重启并在启动画面点屏幕中央。

## 8. 来源

官方：

- Tab5 文档：https://docs.m5stack.com/en/core/Tab5
- Arduino 编译上传与下载模式：https://docs.m5stack.com/en/arduino/m5tab5/program
- microSD 示例与 FAT32：https://docs.m5stack.com/en/arduino/m5tab5/microsd
- 恢复出厂：https://docs.m5stack.com/en/guide/tab5/restore_factory
- M5Burner 软件说明：https://docs.m5stack.com/en/uiflow/m5burner/intro
- ESP-IDF 构建产物：https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/start-project.html
- ESP-IDF 合并镜像：https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/tools/idf-py.html

社区 Launcher：

- 仓库与 README：https://github.com/bmorcelli/Launcher
- 取镜像与安装：https://github.com/bmorcelli/Launcher/wiki/Obtaining-binaries-to-launch
- 菜单、WebUI、USB、SD：https://github.com/bmorcelli/Launcher/wiki/Functionalities-explained
- 工作方式与镜像格式：https://github.com/bmorcelli/Launcher/wiki/Explaining-the-project
- 串口：https://github.com/bmorcelli/Launcher/wiki/Serial-interface
- 支持设备：https://github.com/bmorcelli/Launcher/wiki/Supported-devices
- 3.1.0 发布：https://github.com/bmorcelli/Launcher/releases/tag/3.1.0
- M5Burner 条目：https://burner.m5stack.com/firmware/1897200000000001838
