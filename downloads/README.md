# 📦 官方配套软件与插件下载目录 (Downloads)

> 全部文件均为 **鹰眼打印 (HawkEye Print)** 官方原版发布文件（闭源商业软件 / 免费配套组件）。  
> 如遇浏览网页点击下载较慢，建议直接前往 **[GitHub Releases (v1.10.3)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** 或官方主页 **[yingyandayin.com](https://yingyandayin.com)** / **[hawkeyecopy.com](https://hawkeyecopy.com)** 获取高速下载。

---

## 目录清单

| 子目录 | 文件名 | 版本 | 大小 | 用途说明 |
| :--- | :--- | :---: | :---: | :--- |
| [`windows/`](windows/) | `hawkeye-print-pc-setup-v1.6.8.exe` | `v1.6.8` | 15.42 MB | **Windows 电脑全功能客户端 · 官方安装版**（永久免费 · 含安装向导、桌面快捷方式、开机自启当网关与标准卸载） |
| [`windows/`](windows/) | `hawkeye-print-pc-v1.6.8.exe` | `v1.6.8` | 15.05 MB | **Windows 电脑全功能客户端 · 免安装绿色版**（永久免费 · 独立单文件双击即用，不写注册表，适合办公电脑/U盘随身携带） |
| [`android/`](android/) | `hawkeye-print-cn-v1.10.3.apk` | `v1.10.3` | 10.35 MB | **Android 手机端 · 中国官网版 APK**（支持 Android 7.0 ~ Android 16；国际用户建议直接前往 [Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) 安装） |
| [`openwrt/`](openwrt/) | `luci-app-hawkeye-gateway_1.2.7-1_all.ipk` | `v1.2.7` | 27 KB | **OpenWrt / iStoreOS 软路由远程打印网关插件**（永久免费 · 全架构通用 `all.ipk`，自带 LuCI 可视化管理页） |
| [`nas-docker/`](nas-docker/) | `hawkeye-gateway-nas.zip` | `v1.2.7` | 30 KB | **群晖 Synology / 飞牛 fnOS / 威联通 / 绿联 / Docker NAS 网关包**（永久免费 · 支持免 Docker 任务计划与 Docker Compose） |
| [`pc-mac-gateway/`](pc-mac-gateway/) | `hawkeye-gateway-pc.zip` | `v1.2.7` | 30 KB | **Mac / Windows / Linux 轻量远程打印网关脚本包**（永久免费 · 网页控制台 `:19180`，支持无黑框后台常驻） |

---

## 🔍 完整性校验 (SHA-256)

请核对仓库根目录的 [`SHA256SUMS.txt`](../SHA256SUMS.txt)：

```powershell
# Windows PowerShell 校验示例
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v1.6.8.exe
```

```bash
# macOS / Linux 校验示例
sha256sum luci-app-hawkeye-gateway_1.2.7-1_all.ipk
```
