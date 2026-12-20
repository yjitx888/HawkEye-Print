# 📦 官方配套软件与插件下载目录 (Downloads)

> 全部文件均为 **鹰眼打印 (HawkEye Print)** 官方原版发布文件（闭源商业软件 / 永久免费网关配套组件，不含任何源代码）。  
> 如遇浏览网页点击下载较慢，建议直接前往 **[GitHub Releases (v1.13.9)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** 或官方主页 **[yingyandayin.com](https://yingyandayin.com)** / **[hawkeyecopy.com](https://hawkeyecopy.com)** 获取高速下载。

---

## 目录清单

| 子目录 | 文件名 | 版本 | 大小 | 用途说明 |
| :--- | :--- | :---: | :---: | :--- |
| [`android/`](android/) | `hawkeye-print-cn-v1.13.9.apk` | `v1.13.9` | 11.56 MB | **Android 手机端 · 中国官网版 APK**（支持 Android 7.0 ~ Android 16，新增离线 AI 试卷扫描仪；国际用户推荐前往 [Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) 安装 21 国语言版） |
| [`windows/`](windows/) | `hawkeye-print-pc-setup-v2.0.9.exe` | `v2.0.9` | 25.81 MB | **纯 Rust Windows 电脑客户端 · 官方安装版**（启动仅 ~63MB、托盘网关仅 ~5MB、3.4× 极速 AI 优化 + 10 国语言，含安装向导、开机自启与标准卸载） |
| [`windows/`](windows/) | `hawkeye-print-pc-v2.0.9.exe` | `v2.0.9` | 19.59 MB | **纯 Rust Windows 电脑客户端 · 免安装绿色版**（独立单文件双击即用，不写注册表，适合办公电脑/U盘随身携带） |
| [`openwrt/`](openwrt/) | `luci-app-hawkeye-gateway_1.4.0-1_all.ipk` | `v1.4.0-1` | 57 KB | **OpenWrt / iStoreOS 软路由远程打印网关插件**（永久免费 · 全架构通用 `all.ipk`，自带 LuCI 可视化页与一键在线升级） |
| [`nas-docker/`](nas-docker/) | `hawkeye-gateway-nas.zip` | `v1.4.0` | 57 KB | **群晖 Synology / 飞牛 fnOS / 威联通 / 绿联 / Docker NAS 网关包**（永久免费 · 支持免 Docker 任务计划、Docker Compose 与 `:19180` 一键升级） |
| [`pc-mac-gateway/`](pc-mac-gateway/) | `hawkeye-gateway-pc.zip` | `v1.4.0` | 56 KB | **Mac / Windows / Linux 轻量远程打印网关脚本包**（永久免费 · 网页控制台 `:19180`，支持无黑框后台常驻与在线升级） |

---

## 🔍 完整性校验 (SHA-256)

请核对仓库根目录的 [`SHA256SUMS.txt`](../SHA256SUMS.txt)：

```powershell
# Windows PowerShell 校验示例
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v2.0.9.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-cn-v1.13.9.apk
```

```bash
# macOS / Linux 校验示例
sha256sum luci-app-hawkeye-gateway_1.4.0-1_all.ipk
```
