# Tab5SuperTool

M5Stack Tab5 工具集。当前可用的是会话终端：横屏左边会话列表，右边当前对话。板子通过 2.4 GHz Wi-Fi 连接 Mac 上的局域网服务。

远端仓库：`git@github.com:typhoon322/Tab5SuperTool.git`

## 会话终端

固件工程在 `firmware-tab5/`，Mac 侧服务在 `bridge/`。

### 主机测试

```bash
make -C firmware-tab5/host_test test
python3 -m pytest -q tests
```

### 编译

先复制并填写 Wi-Fi：

```bash
cp firmware-tab5/secrets.h.example firmware-tab5/secrets.h
```

然后：

```bash
. ~/esp/esp-idf/export.sh
cd firmware-tab5
idf.py set-target esp32p4
idf.py build
```

需要 ESP-IDF 5.4.2。生成的应用镜像放到 `/Users/yanx/m5stack/bins/tab5`，通过设备上的 Launcher 安装。

### 实时数据

Mac 和 Tab5 连同一 2.4 GHz Wi-Fi 后运行：

```bash
python3 bridge/tab5_http.py
```

Tab5 会按 `firmware-tab5/secrets.h` 里的 Wi-Fi 入网，用 UDP 发现 Mac，再拉取会话快照。
