# 🖥️ 纯 Rust 原生 Windows 电脑客户端使用指南 | Pure-Rust Windows PC Client Guide (v2.1.8)

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

> **100% 纯 Rust 原生构建 · 空窗仅 ≈63 MB 内存 / 托盘网关常驻仅 ≈5 MB · 60+ FPS 满帧丝滑 · 10 国语言自动识别**  
> 本机作为家中远程打印网关（含纯 USB 老式打印机共享）及全格式排版/滤镜预览 **100% 永久免费**；打印内置每日免费体验额度与 10 页远程试打，支持按需一卡一机激活 Pro 解锁无限打印与导出高清优化 PDF。

### 1. 两个版本怎么选？
两版本核心功能 **100% 完全一致**，均内置端内进度条一键自动升级（要求 Windows 10 / 11 64 位）：

| 版本 | 文件名 | 大小 | 推荐场景 | 下载地址 |
| :--- | :--- | :---: | :--- | :--- |
| **官方安装版（推荐家用）** | `hawkeye-print-pc-setup-v2.1.8.exe` | 26.32 MB | 含标准多语言安装向导、桌面快捷方式、可选「开机自启托盘当网关」及 Windows 标准卸载 | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.15.4/hawkeye-print-pc-setup-v2.1.8.exe) · [仓库内文件](../downloads/windows/hawkeye-print-pc-setup-v2.1.8.exe) |
| **免安装绿色版（推荐办公/U盘）** | `hawkeye-print-pc-v2.1.8.exe` | 20.06 MB | 独立单文件 `.exe`，免安装、不写注册表，适合公司电脑或 U 盘随身携带 | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.15.4/hawkeye-print-pc-v2.1.8.exe) · [仓库内文件](../downloads/windows/hawkeye-print-pc-v2.1.8.exe) |

### 2. 核心功能亮点（v2.1.8）
- **3.4× 极速「AI智能优化」引擎（AVX2+FMA+Winograd）**：与手机端 1:1 对齐 5 阶段流水线，整页高清试卷耗时直降至 **≈3.5 秒**；1:1 移植物理逆透射**去水印 V4** 旗舰引擎。
- **极致轻量化与高帧交互**：Win32 系统字体零拷贝共享内存映射，启动仅 **≈63 MB**，最小化托盘网关常驻仅 **≈5 MB**；全界面 60+ FPS 丝滑缩放拖拽。
- **全格式拖拽即打**：支持 `PDF`、`Word/Excel/PPT`、邮件/网页账单（`.eml/.msg/.mhtml/.html`）、多页传真 TIFF、SVG 及 WebP/HEIC/AVIF；完整覆盖 9 种标准纸张、多纸盒与出纸口。
- **A3 拆 A4 + 省纸 1/2/4 合一拼版 + 自动/手动双面**：支持 4 层防切字自动寻缝与骑马订重排、手动框选 2/3 页、每页 1/2/4 版拼版与防呆手动双面向导。

### 3. 高频使用场景
- **场景 A（外地电脑远程打回家）**：拖入文档 → 在右侧顶部输入家中网关的 **6 位配对码** → 点击连接并打印即可在家中出纸。
- **场景 B（家中电脑/纯 USB 老打印机当 24h 免费网关）**：打开客户端扫描本机 USB 或局域网打印机（如 `HP LaserJet 1020`、`Canon LBP2900`、`Brother HL-2240D`）→ 点击「本机作为家中网关」获取 **6 位配对码** → 最小化到托盘常驻（仅 ≈5 MB 内存）。

### 4. Windows SmartScreen 首次运行提示说明
独立软件未购买高额 EV 证书，首次运行若弹出蓝色 SmartScreen 提示：先核对 [`SHA256SUMS.txt`](../SHA256SUMS.txt) 确认原版，然后点击 **「更多信息 (More info)」→「仍要运行 (Run anyway)」** 即可。

---

<a id="english"></a>
## 🌍 English

> **100% Pure Native Rust · ≈63 MB Idle RAM / ≈5 MB Tray Gateway Standby · Silky 60+ FPS UI · 10 Auto-Detected Languages**  
> **Home Remote Print Gateway** (including sharing legacy USB-only printers!) & full document/filter previews are **100% Free Forever**. Includes free daily LAN/USB pages + 10 free remote trial pages, with optional 1-device Pro activation for unlimited printing & HD PDF export.

### 1. Choosing Between Installer & Portable Editions (Windows 10 / 11 64-bit)
Both editions have **100% identical features** and include a 1-click in-app self-updater:

| Edition | Filename | Size | Best For | Download |
| :--- | :--- | :---: | :--- | :--- |
| **Official Installer (Recommended for Home)** | `hawkeye-print-pc-setup-v2.1.8.exe` | 26.32 MB | Multi-language setup wizard, Desktop/Start Menu shortcuts, optional boot auto-start as Home Gateway & standard Windows uninstaller | [Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.15.4/hawkeye-print-pc-setup-v2.1.8.exe) · [Repo](../downloads/windows/hawkeye-print-pc-setup-v2.1.8.exe) |
| **Portable Single-File (Recommended for Office/USB)** | `hawkeye-print-pc-v2.1.8.exe` | 20.06 MB | Single standalone `.exe`, zero installation, zero registry writes, ideal for work PCs or USB sticks | [Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.15.4/hawkeye-print-pc-v2.1.8.exe) · [Repo](../downloads/windows/hawkeye-print-pc-v2.1.8.exe) |

### 2. Key Highlights (v2.1.8)
- **3.4x Faster "AI Optimize" (AVX2+FMA+Winograd)**: 1:1 mobile-parity 5-stage super-resolution & vector stroke reconstruction (≈3.5s per full page) + Physical De-Watermark V4 engine.
- **Ultra-Low Memory & 60+ FPS UI**: Zero-copy Win32 memory-mapped system fonts (≈63 MB idle RAM, ≈5 MB minimized tray gateway standby) and silky smooth panning/zooming.
- **Universal Drag-and-Drop**: Prints `PDF`, `Word/Excel/PPT`, email/web invoices (`.eml/.msg/.mhtml/.html`), multi-page CCITT G4 Fax TIFF, vector SVG, and WebP/HEIC/AVIF across all 9 standard paper sizes, Input Trays & Output Bins.
- **A3/Tabloid Split + 1/2/4-Up N-Up Layout + Auto/Manual Duplex**: 4-layer anti-clipping split with Saddle-Stitch reordering, 2/3-box crop, paper-saving N-up & foolproof manual duplex wizard.

### 3. Two Popular Workflows
- **Remote Print from Office/Travel to Home**: Drag in your file → enter your home gateway's **6-digit pairing code** → click Connect & Print at full 600/1200 DPI.
- **Turn Any Legacy USB Printer into a 24/7 Cloud Printer (100% Free)**: Connect your USB printer (e.g., `HP LaserJet 1020`, `Canon LBP2900`, `Brother HL-2240D`) to your home Windows PC → click **Use This PC as Home Gateway** → note the **6-digit pairing code** → minimize to system tray (≈5 MB RAM).

### 4. Windows SmartScreen Notice
Because independent releases do not use paid EV certificates, Windows SmartScreen may show a blue prompt on first launch: verify the hash in [`SHA256SUMS.txt`](../SHA256SUMS.txt), then click **More info → Run anyway**.
