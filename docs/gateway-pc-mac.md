# 💻 Mac / Windows / Linux 轻量网关脚本指南 | Lightweight Desktop Script Gateway Guide (`v1.5.6`)

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

> **100% 永久免费 · 仅 107 KB · 支持 macOS / Windows / Linux · 内置 `http://127.0.0.1:19180` 网页控制台与一键在线升级**  
> **提示**：Windows 用户更推荐使用纯 Rust 图形化全功能 [**Windows 电脑客户端 (`v2.2.9 .exe`)**](windows-client.md)（免 Python、托盘仅 ≈5 MB 内存、支持共享纯 USB 打印机）；本脚本包面向 **macOS**、**Linux/树莓派** 及偏好轻量脚本的 Windows 用户。

### 1. 下载与前置环境
- **下载文件**：[`hawkeye-gateway-pc.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-gateway-pc.zip)（[仓库内文件](../downloads/pc-mac-gateway/hawkeye-gateway-pc.zip) · `107 KB` · `v1.4.8`）
- **环境**：需安装 Python 3（macOS / Linux 通常自带；Windows 安装时勾选 `Add Python to PATH`）。

### 2. 各平台一键启动
- **macOS**：完整解压后双击 `Start_Gateway_Mac.command`（如提示无执行权限，在终端执行 `chmod +x Start_Gateway_Mac.command && ./Start_Gateway_Mac.command`）。
- **Windows**：完整解压后双击 `Start_Gateway_Windows.bat`（窗口运行）或 `Run_Silently_Windows_Background.vbs`（无黑框后台常驻；快捷方式放入 `Win+R` → `shell:startup` 可开机自启）。
- **Linux / 树莓派**：
  ```bash
  nohup python3 lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
  ```
- 浏览器访问 **`http://127.0.0.1:19180`** 获取 **6 位配对码** 与二维码即可随时远程打印。

---

<a id="english"></a>
## 🌍 English

> **100% Freeware · 107 KB · macOS / Windows / Linux · Built-in `http://127.0.0.1:19180` Web Console & 1-Click Auto-Update**  
> **Tip**: For Windows, we recommend our full GUI Pure-Rust [**Windows PC Client (`v2.2.9 .exe`)**](windows-client.md#english) (no Python needed, ≈5 MB tray RAM, also shares local USB-only printers). This lightweight package is ideal for **macOS**, **Linux / Raspberry Pi**, and headless Windows users.

### 1. Download & Requirements
- **Package**: [`hawkeye-gateway-pc.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-gateway-pc.zip) ([In-Repo Copy](../downloads/pc-mac-gateway/hawkeye-gateway-pc.zip) · `107 KB` · `v1.4.8`)
- **Requirement**: Python 3 (pre-installed on most macOS/Linux systems; on Windows check `Add Python to PATH`).

### 2. Quick Start by OS
- **macOS**: Extract the archive and double-click `Start_Gateway_Mac.command` (or run `chmod +x Start_Gateway_Mac.command && ./Start_Gateway_Mac.command` in Terminal).
- **Windows**: Extract completely, then double-click `Start_Gateway_Windows.bat` (console) or `Run_Silently_Windows_Background.vbs` (silent background mode; place a shortcut in `Win+R` → `shell:startup` for boot auto-start).
- **Linux / Raspberry Pi**:
  ```bash
  nohup python3 lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
  ```
- Open **`http://127.0.0.1:19180`** in your browser to view your **6-digit pairing code** & QR card and connect from HawkEye Print!
