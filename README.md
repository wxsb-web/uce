# UCE

单文件便携 Python 运行时（Windows），内置 `server_mqtt` 服务端，拷到任意目录即可运行，不依赖本机已装 Python。

- 外层 `UCE.exe` 内嵌压缩运行时，首次运行解压到 exe 同目录的 `site-packages\`，之后直接启动，不再写临时目录；
- 运行时目录、`rpc.json`、pip 缓存、临时文件全部收在 `site-packages\` 内；
- 支持继续 `pip install` 扩展包，自带 64 位产物，另可构建 32 位。

## 下载

ghfast 加速地址（推荐，国内直连）：

- 64 位最新版：<https://ghfast.top/https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261217.exe>
- SHA256 校验文件：<https://ghfast.top/https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261217.exe.sha256>

GitHub 原始地址（备用）：

- <https://github.com/wxsb-web/uce/raw/refs/heads/main/UCE-20261217.exe>

## 校验

下载后核对 SHA256，确认文件完整：

```bat
certutil -hashfile UCE-20261217.exe SHA256
```

值应与 `.sha256` 文件内容一致。

## 用法

```bat
UCE.exe                        :: 启动服务端（不指定 --port 时仅 MQTT，不开启 HTTP RPC）
UCE.exe --port 1188            :: 参数透传给 server_mqtt，同时开启 HTTP RPC
UCE.exe pip install six        :: 装包到 exe 同目录 site-packages\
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
3. 首次启动自动生成 `site-packages\rpc.json`，连接参数与 topic 由本机持久化维护，不随包分发；
4. 单实例：固定名字的系统级互斥体，32/64 位与不同目录的拷贝共用同一把锁；
5. 一个实例由外层 `UCE.exe` 与内层 `UCE-core.exe` 双进程互保：内层退出由外层按退避重启，外层退出由内层接管拉起；
6. 唯一退出方式是 RPC 调用 `autostart.rpc("stop")`。

## 热更新

py 模块可直接覆盖 `site-packages\_internal\` 下的 `.py` 后 `restart`；换外层 exe 走 `update`：

```python
import autostart as ua

ua.rpc("stage_update", url="<exe 地址>", sha256="<sha256>")   # 只下载并校验，不碰运行中进程
ua.rpc("update", url="<exe 地址>", sha256="<sha256>", delay=3.0)  # 排程交接式热替换
```

交接全程由双进程自己完成：旧外层改名备份 → 新 exe 落位 → 拉起新实例并等旧进程退出 → 新实例解压新 payload 接棒。新实例未在限定时间内握手则自动回滚，日志写在 `site-packages\.update\handoff.log`。

## 文件说明

| 文件 | 说明 |
|---|---|
| `UCE-20261217.exe` | 64 位命令行版本 |
| `UCE-20261217.exe.sha256` | 对应 SHA256 校验值 |

## 构建

源码构建参见 UCE 工程内 `build.py` / `build.bat`：

```bat
build.bat 64       :: 64 位 -> dist\UCE.exe
build.bat 32       :: 32 位 -> dist\UCE-32.exe
```
