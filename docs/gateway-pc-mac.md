# 💻 Mac / Windows / Linux 轻量远程打印网关脚本包使用指南

> **100% 永久免费 · 仅 56 KB · 支持 macOS / Windows / Linux · 内置 `http://127.0.0.1:19180` 网页控制台与一键在线升级**  
> **提示**：如果您使用的是 **Windows 电脑**，更推荐直接使用纯 Rust 图形化全功能 [**Windows 电脑客户端 (`v2.0.9 .exe`)**](windows-client.md)（免安装 Python、托盘常驻仅 ~5 MB 内存，且额外支持共享本机 USB 打印机与直接拖拽打印）。本轻量脚本包主要面向 **macOS 苹果电脑**、**Linux 桌面/树莓派** 以及偏好超轻后台脚本的 Windows 极客用户。

---

## 1. 下载轻量网关包

- **下载文件**：[`hawkeye-gateway-pc.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.13.9/hawkeye-gateway-pc.zip)（[仓库内文件](../downloads/pc-mac-gateway/hawkeye-gateway-pc.zip) · `56 KB` · `v1.4.0`）
- **前置环境**：需安装 Python 3（macOS / Linux 通常已自带；Windows 用户可从 [python.org](https://www.python.org/downloads/) 安装，安装首页务必勾选 **`Add Python to PATH`**）。

---

## 2. macOS 苹果电脑一键开启步骤

1. 将 `hawkeye-gateway-pc.zip` 完整解压到桌面或任意文件夹。
2. 双击运行 **`Start_Gateway_Mac.command`**（或 `启动家中打印网关_Mac.command`）。
   - 如果系统提示无执行权限，可在「终端 (Terminal)」进入解压目录后运行：
     ```bash
     chmod +x Start_Gateway_Mac.command && ./Start_Gateway_Mac.command
     ```
3. 浏览器打开 **`http://127.0.0.1:19180`** 即可查看 **6 位配对码**、配对二维码，或手动保存打印机局域网 IP。

---

## 3. Windows 电脑轻量脚本开启步骤

1. 将 `hawkeye-gateway-pc.zip` 完整解压到电脑任意文件夹（**请勿在压缩包内直接双击**）。
2. 启动方式（二选一）：
   - **带命令行窗口运行**：双击 `启动家中打印网关_Windows.bat`（或 `Start_Gateway_Windows.bat`）；
   - **后台静默无黑框运行**：双击 `Windows后台静默运行(无黑框).vbs`（或 `Run_Silently_Windows_Background.vbs`）。
3. 浏览器会自动打开 **`http://127.0.0.1:19180`** 管理页。

### 💡 Windows 开机自动静默启动技巧
按键盘 `Win + R`，输入 `shell:startup` 回车，将 `Windows后台静默运行(无黑框).vbs` 创建快捷方式放进该「启动」文件夹内，即可实现电脑开机后在后台自动静默运行远程打印网关。

---

## 4. Linux / 树莓派 / 迷你主机运行步骤

解压后在终端运行：

```bash
python3 lasersharp_gateway.py --web-port 19180
```

如需后台常驻：

```bash
nohup python3 lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
```

然后在浏览器访问 `http://本机局域网IP:19180` 即可获取 6 位配对码并绑定打印机 IP。
