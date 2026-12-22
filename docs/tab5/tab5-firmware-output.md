# Tab5 固件产出与安装规则

记录日期：2026-12-21（北京时间）。

- 以后生成的 Tab5 固件放到 `/Users/yanx/m5stack/bins/tab5`。
- 设备已经装了 Launcher。不要对这块机直接烧录：不要用 M5Burner 的 Burn、`esptool write-flash`、Arduino/PlatformIO 的 Upload，也不要长按电源键进入官方下载模式后再整片写入。这些操作会覆盖 Launcher。
- 新固件通过 Launcher 安装。安装步骤、镜像格式和坑见同目录 `tab5-launcher-install.md`。
- Launcher 是社区项目，不是 M5Stack 官方工具。规格和 API 仍以官方文档为准。
