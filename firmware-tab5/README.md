# Tab5 conversation UI

这是 Tab5SuperTool 里的会话终端固件。横屏分栏：左边会话列表，右边当前对话。板子加入 2.4 GHz Wi-Fi，从 Mac 局域网服务 `bridge/tab5_http.py` 拉取会话快照。

仓库说明见根目录 `README.md`。

## Host tests

```bash
make -C firmware-tab5/host_test test
```

## Build

```bash
cp secrets.h.example secrets.h
. ~/esp/esp-idf/export.sh
idf.py set-target esp32p4
idf.py build
```

ESP-IDF 5.4.2 is required. Wi-Fi 凭据写在本目录的 `secrets.h`。

## Live data

Keep the Mac on the same 2.4 GHz Wi-Fi and run:

```bash
python3 bridge/tab5_http.py
```

The Tab5 joins the Wi-Fi stored in `secrets.h`, finds the Mac by UDP discovery, and pulls `GET /tab5/snapshot`.

## Install

设备已装 Launcher。把 `build/tab5_conversation_ui.bin` 复制到 `/Users/yanx/m5stack/bins/tab5`，通过 Launcher 安装。
