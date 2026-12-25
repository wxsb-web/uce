# UCE

单文件便携 Python 运行时（Windows），内置 `server_mqtt` 服务端，拷到任意目录即可运行。

- 外层 `UCE.exe` 内嵌压缩运行时，首次运行解压到 exe 同目录的 `site-packages\`，之后直接启动，不再写临时目录；
- 运行时目录、`rpc.json`、pip 缓存、临时文件全部收在 `site-packages\` 内；
- 支持两种运行时：`bundled` 用内置 Python；conda 模式（默认 `auto`）探测到本机 miniforge3 时只解压源码树 `_src\`，直接用 conda 的 python 跑，省磁盘也共享已装包；
- 支持继续 `pip install` / `conda install` 扩展包，自带 64 位产物，另可构建 32 位。

## 下载

最新版本：`UCE-20261226.exe`

ghfast 加速地址（推荐，国内直连）：

- 64 位最新版：<https://ghfast.top/https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261226.exe>
- SHA256 校验文件：<https://ghfast.top/https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261226.exe.sha256>

GitHub 原始地址（备用）：

- <https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261226.exe>

历史版本：

| 文件 | 构建时间 | 大小 | SHA256 |
|---|---|---|---|
| `UCE-20261226.exe` | 2026-12-26 03:23:25+0800 | 23,240,192 | `0dc84bb278548ecad86c92430ae5b8c568c896779afeb5a319d3e68092929b12` |
| `UCE-20261221.exe` | 2026-12-21 19:49:33+0800 | 23,192,064 | `70f3cace8ea2e22c75b007b19529f0e02fd529f404e5d2bad7b55fca7e4ecd73` |
| `UCE-20261217.exe` | 2026-12-17 00:05:50+0800 | 22,384,640 | `50842deadbf181504c6bf407487766d70996fbcf96f0bbe4d8cd80d8019cd7d3` |

## 校验

下载后核对 SHA256，确认文件完整：

```bat
certutil -hashfile UCE-20261226.exe SHA256
```

值应与 `.sha256` 文件内容一致：

```
0dc84bb278548ecad86c92430ae5b8c568c896779afeb5a319d3e68092929b12
```

## 用法

```bat
UCE.exe                        :: 启动服务端（不指定 --port 时仅 MQTT，不开启 HTTP RPC）
UCE.exe --port 1122            :: 参数透传给 server_mqtt，同时开启 HTTP RPC
UCE.exe server --port 1122     :: 显式启动服务端
UCE.exe pip install six        :: 装包到 exe 同目录 site-packages\
UCE.exe conda install numpy    :: conda 模式：转发给 <prefix>\Scripts\conda.exe
UCE.exe python                 :: 交互解释器
UCE.exe python -c "print(1)"   :: 执行代码
UCE.exe python script.py       :: 运行脚本
UCE.exe --version              :: 版本
UCE.exe --help                 :: 帮助（含安装目录与配置文件路径）
```

启动器参数：`--show` 强制显示窗口、`--hidden` 隐藏窗口（默认）、`--silent` 彻底静默。

## 运行时行为

1. 首次运行在 exe 旁创建 `site-packages\`，解压内嵌运行时并写入版本标记；
2. 版本标记与当前 exe 不一致时只重解压运行时条目，用户 pip 安装的包保留；
3. 运行时模式记在 `site-packages\.uce-runtime`，模式或 payload 版本一变就重新解压；
4. 首次启动自动生成 `site-packages\rpc.json`，连接参数与 topic 由本机持久化维护，不随包分发；
5. 单实例：固定名字的系统级互斥体，32/64 位与不同目录的拷贝共用同一把锁；
6. 一个实例由外层 `UCE.exe` 与内层运行时双进程互保：内层退出由外层按 `1s → 2s → 4s → 8s` 退避重启，外层退出由内层接管拉起；
7. 唯一退出方式是 RPC 调用 `autostart.rpc("stop")`。

## 客户端个性启动脚本

`rpc.json` 的 `runtime.ipython_exec_lines` 支持直接写 `.py` 文件路径，进命令行后按顺序执行，
适合放「本机专属初始化」这类不进仓库的代码：

```json
"runtime": {"ipython_exec_lines": ["C:\\path\\to\\host_start.py"]}
```

示例场景：共享目录 `pywin` 挂在另一台走 DHCP 的机器上，IP 会变。脚本在 `sys.path` 里
插入 UNC 路径之前，先用 MQTT 让对端执行取本机 IP 的代码，拿到当前地址再挂载；MQTT
不可用时退回上次缓存的 IP，保证启动不被网络问题挡住。

## 热更新

py 模块可直接覆盖 `site-packages\_internal\`（或 conda 模式的 `site-packages\_src\multi_mqtt\`）下的 `.py` 后 `restart`；换外层 exe 走 `update`：

```python
import autostart as ua

ua.rpc("stage_update", url="<exe 地址>", sha256="<sha256>")        # 只下载并校验，不碰运行中进程
ua.rpc("update", url="<exe 地址>", sha256="<sha256>", delay=3.0)   # 排程交接式热替换
```

交接全程由双进程自己完成：旧外层改名备份 → 新 exe 落位 → 拉起新实例并等旧进程退出 → 新实例解压新 payload 接棒。新实例未在限定时间内握手则自动回滚，日志写在 `site-packages\.update\handoff.log`。

## 构建

源码构建参见 UCE 工程内 `build.py` / `build.bat`：

```bat
build.bat 64       :: 64 位 -> dist\UCE.exe
build.bat 32       :: 32 位 -> dist\UCE-32.exe
```

构建时会把当前源码仓库根级 `*.py` 与 `client\*.py` 同步进包，并写入 `_src\build_info.json` 作为构建标识，可用 `E.build_info()` 在运行时读取。
