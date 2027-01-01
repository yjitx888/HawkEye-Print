# 📦 官方配套软件与插件下载目录 | Official Companion Downloads

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

> 全部文件均为 **鹰眼打印 (HawkEye Print)** 官方原版发布文件（闭源商业软件 / 永久免费网关配套组件，不含任何源代码）。  
> 推荐优先通过 **[GitHub Releases (v1.18.1)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** 或官方主页 **[yingyandayin.com](https://yingyandayin.com)** / **[hawkeyecopy.com](https://hawkeyecopy.com)** 获取高速下载。

| 子目录 | 文件名 | 版本 | 大小 | 用途说明 |
| :--- | :--- | :---: | :---: | :--- |
| [`android/`](android/) | `hawkeye-print-cn-v1.18.1.apk` | `v1.18.1` | 13.24 MB | **Android 手机端 · 中国官网版 APK**（支持 Android 7.0 ≈ Android 16，含无线彩喷多页 PDF 600DPI 高精解锁、14 种纸张/相纸/证件照与离线 AI 试卷扫描仪；海外用户请前往 [Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) 安装 21 国语言版） |
| [`windows/`](windows/) | `hawkeye-print-pc-setup-v2.2.8.exe` | `v2.2.8` | 26.77 MB | **纯 Rust Windows 电脑客户端 · 官方安装版**（启动仅 ≈63MB、托盘网关仅 ≈5MB、3.4× 极速 AI 优化 + 10 国语言，含安装向导、开机自启与标准卸载） |
| [`windows/`](windows/) | `hawkeye-print-pc-v2.2.8.exe` | `v2.2.8` | 20.53 MB | **纯 Rust Windows 电脑客户端 · 免安装绿色版**（独立单文件双击即用，不写注册表，适合办公电脑/U盘随身携带） |
| [`openwrt/`](openwrt/) | `luci-app-hawkeye-gateway_1.5.6-1_all.ipk` | `v1.5.6-1` | 120 KB | **OpenWrt / iStoreOS 软路由远程打印网关插件**（永久免费 · 兼容 OpenWrt 18.06 ≈ 24.10 原生 LuCI2，全架构通用 `all.ipk` 与一键在线升级） |
| [`nas-docker/`](nas-docker/) | `hawkeye-gateway-nas.zip` | `v1.5.6` | 102 KB | **群晖 Synology / 飞牛 fnOS / 威联通 / 绿联 / Docker NAS 网关包**（永久免费 · 支持免 Docker 任务计划、Docker Compose 与 `:19180` 一键升级） |
| [`pc-mac-gateway/`](pc-mac-gateway/) | `hawkeye-gateway-pc.zip` | `v1.5.6` | 107 KB | **Mac / Windows / Linux 轻量远程打印网关脚本包**（永久免费 · 网页控制台 `:19180`，支持无黑框后台常驻与在线升级） |

---

<a id="english"></a>
## 🌍 English

> All files below are official unmodified releases of **HawkEye Print** (proprietary software + 100% freeware Home Relay Gateway packages; no source code is hosted here).  
> For fastest speeds, download via **[GitHub Releases (v1.18.1)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** or official websites **[hawkeyecopy.com](https://hawkeyecopy.com)** / **[yingyandayin.com](https://yingyandayin.com)**.

| Folder | Filename | Version | Size | Description |
| :--- | :--- | :---: | :---: | :--- |
| [`android/`](android/) | `hawkeye-print-cn-v1.18.1.apk` | `v1.18.1` | 13.24 MB | **Android Official Standalone APK (CN Edition)** — Android 7–16 with Multi-Page 600 DPI HQ Color Inkjet PDFs, 14 Paper/Photo Sizes & Offline AI Document Scanner. Global users: install the 21-language edition on [Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print). |
| [`windows/`](windows/) | `hawkeye-print-pc-setup-v2.2.8.exe` | `v2.2.8` | 26.77 MB | **Pure-Rust Windows PC Client (Installer)** — ≈63 MB idle / ≈5 MB tray gateway RAM, 3.4x faster AI Optimize, 10 languages, auto-start gateway & standard uninstaller. |
| [`windows/`](windows/) | `hawkeye-print-pc-v2.2.8.exe` | `v2.2.8` | 20.53 MB | **Pure-Rust Windows PC Client (Portable Single-File)** — Zero installation, zero registry footprint, ideal for office PCs & USB drives. |
| [`openwrt/`](openwrt/) | `luci-app-hawkeye-gateway_1.5.6-1_all.ipk` | `v1.5.6-1` | 120 KB | **OpenWrt / iStoreOS / GL.iNet Router LuCI Plugin** — 100% Freeware, OpenWrt 18.06–24.10 LuCI2 universal `all.ipk` with web UI & 1-click online auto-update. |
| [`nas-docker/`](nas-docker/) | `hawkeye-gateway-nas.zip` | `v1.5.6` | 102 KB | **Synology / FnOS / QNAP / Docker NAS Gateway** — 100% Freeware, supports 10-sec no-Docker Synology setup, Docker Compose & `:19180` web auto-update. |
| [`pc-mac-gateway/`](pc-mac-gateway/) | `hawkeye-gateway-pc.zip` | `v1.5.6` | 107 KB | **macOS / Windows / Linux Lightweight Script Gateway** — 100% Freeware, `:19180` web dashboard, silent background start & auto-update. |

### 🔍 Integrity Check (SHA-256)
Compare your downloaded file hash against [`SHA256SUMS.txt`](../SHA256SUMS.txt):
```powershell
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v2.2.8.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-cn-v1.18.1.apk
```
```bash
sha256sum luci-app-hawkeye-gateway_1.5.6-1_all.ipk
```
