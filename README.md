<div align="center">
  <img src="assets/app-icon.png" alt="鹰眼打印 HawkEye Print" width="110" />
  <h1>🦅 鹰眼打印 (HawkEye Print)</h1>
  <p><strong>让手机与电脑实现「100% 电脑级 600 / 1200 DPI 高清直出」的专业打印引擎、离线 AI 试卷扫描仪与全平台免费远程打印网关</strong></p>

  <p>
    <a href="https://yingyandayin.com"><img src="https://img.shields.io/badge/中文官网-yingyandayin.com-2563EB?style=for-the-badge" alt="中文官网" /></a>
    <a href="https://hawkeyecopy.com"><img src="https://img.shields.io/badge/Global_Site-hawkeyecopy.com-0EA5E9?style=for-the-badge" alt="Global Site" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.hawkeye.print"><img src="https://img.shields.io/badge/Google_Play-com.hawkeye.print-10B981?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play" /></a>
    <a href="https://github.com/yjitx888/HawkEye-Print/releases/latest"><img src="https://img.shields.io/badge/最新下载-v1.15.4_Releases-F59E0B?style=for-the-badge" alt="GitHub Releases" /></a>
    <a href="https://t.me/+XzgeGtfvDbZlNGE1"><img src="https://img.shields.io/badge/Telegram_群-加入交流-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram 交流群" /></a>
  </p>

  <p>
    <strong>简体中文</strong> | <a href="README_EN.md">English</a>
  </p>
</div>

> **版权与非开源声明**：本仓库为 **鹰眼打印 (HawkEye Print)** 官方宣传资料、配套使用说明文档以及官方电脑端客户端 / 手机官方包 / 路由器插件 / NAS 远程打印网关分发站。**本软件为闭源商业软件（非开源项目）**，仓库内不包含任何应用程序源代码。详情请参阅 [LICENSE](LICENSE)。

---

<div align="center">
  <img src="assets/cn/hero-600dpi-compare.png" alt="150 DPI 模糊锯齿 vs 鹰眼打印 600/1200 DPI 刀刻级高清对比" width="100%" />
</div>

## 🌟 核心亮点一览（Android v1.18.2 / 纯 Rust Windows PC v2.2.9 / 网关 v1.5.6）

彻底解决手机无线打印、小程序打印在兄弟（Brother）、惠普（HP）、佳能（Canon）、爱普生（Epson）、奔图（Pantum）、富士施乐（Fuji Xerox）、京瓷等打印机上的**「字迹模糊、文字边缘严重锯齿、0.25pt 极细线与浅彩细线断墨、彩喷打多页 PDF 降为 300DPI、喷墨双面反面倒置、拍照试卷阴暗有阴影、Word 变字体串行、A3/三栏试卷缩印字太小、老式打印机无法异地远程打印」**等痛点：

- **🎨 全系无线彩喷多页 PDF 满血 600DPI 高精原彩 + 自动双面翻转校准（v1.18.2 / PC v2.2.9 / 网关 v1.5.6 最新升级）**：全面解锁 Brother `DCP-T436W / T420W / T720DW`、爱普生 `WF-7845 / L系列`、佳能、惠普等无线墨仓/彩喷开启「高精·600DPI」打印多页 PDF 时的满血 600DPI 原彩逐张输出，并支持喷墨直连防误入清洁保护与自动双面长边/短边方向精准翻转。
- **🖨️ 原生 600 / 1200 DPI 电脑级激光点阵直出 + 0.25pt 极细线防断墨 & 富士施乐 IPP 1.1 兼容**：绕过手机系统默认打印服务与小程序的 150–300 DPI 灰度重采样，直接经局域网 `TCP 9100` 或 `IPP 631` 直驱打印机，落纸锐利度等同电脑 USB 直连；新增 0.25pt 极细黑线与浅彩几何细线防断墨引擎，并彻底解决富士施乐 `DocuPrint P355 d` 等 IPP 1.1 激光机打印多页 PDF 的连接中断问题。
- **📷 14 种纸张与 4R/5R/L 相纸无白边冲印 + 1:1 证件照自动排版 + 离线 AI 试卷扫描仪**：完整支持 14 种办公/公文 16 开/相纸规格（6寸 4R / 7寸 5R / 5寸 L判 / 明信片 / 正度与大度 16开 / A4 / A5 / A6 / B5 / A3 / Letter / Legal / Executive）及 1:1 毫米级一寸/二寸证件照排版；内置 100% 本地离线 AI 试卷扫描仪（自动寻边、2D 曲面网格展平、混合光无痕去阴影净白，2≈3 秒极速出片）。
- **✨ 端侧「AI智能优化」超分重建 & 物理逆透射去水印 V4 旗舰引擎**：Android 与纯 Rust Windows 电脑端 1:1 对齐！手机端离线 Vulkan / 电脑端 AVX2+FMA+Winograd 3.4× 加速（整页高清 AI 优化仅 ≈3.5 秒），精准攻克暗光/暖光拍照大面积平铺水印与穿字灰块，100% 保护红章、彩色批注与细笔画；支持多页自由选页范围与三级持久缓存秒翻。
- **📐 A3 / 8 开双栏试卷拆 A4 + 省纸 1/2/4 合一拼版 + 多纸盒/出纸口**：4 层智能防切字寻缝拆分与**骑马订页序还原（`4|1`, `2|3` → `1, 2, 3, 4`）**、手动框选 2/3 页、单页原位擦除批注、每页 1/2/4 版省纸排版及多纸盒与出纸口选择。
- **📧 邮件与网页账单直打 + 全格式兼容 & Word 1:1 矢量还原**：原生支持 `.eml`、Outlook `.msg`、`.mhtml`、`.html` 电子发票/登机牌直打（保留退货二维码并自动合并附件）、多页传真 TIFF (CCITT G4)、矢量 SVG/SVGZ、透明底 WebP/PNG 白底合成及 Word 开源兼容字库本地 1:1 排版。
- **⚡ 纯 Rust 原生 Windows 电脑端 v2.2.9**：零运行库依赖秒启，空窗内存仅 **≈63 MB**、最小化托盘网关常驻仅 **≈5 MB**，60+ FPS 满帧丝滑缩放，内置 10 国语言与 SHA-256 校验一键自升级。
- **☁️ 4G / 5G 异地远程云打印 E2EE v3 端到端加密架构（四大永久免费网关）**：无需公网 IP 与端口映射！采用端到端加密分片直传（云端零存储文档），支持 **家人/闲置手机、Windows 电脑客户端（含纯 USB 老打印机共享）、群晖/飞牛 fnOS 等 NAS、OpenWrt 23.05/24.10 软路由（v1.4.8 支持在线一键升级）**四大 100% 永久免费网关。

---

## 📦 官方成品文件一键下载

> **提示**：**全部家中远程打印网关插件/工具包** 与 **客户端本机网关/预览功能** 均 **100% 永久免费、免登录注册**；Android 与纯 Rust Windows 电脑端均提供每日免费打印额度与 10 页远程打印免费试用。  
> 强烈推荐优先通过 **[GitHub Releases (v1.18.2)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** 获取高速直链，也可直接在仓库 [`downloads/`](downloads/) 目录中下载。

| 平台 / 组件 | 版本 | 文件名 | 大小 | 授权方式 | 直链下载 | 配套教程 |
| :--- | :---: | :--- | :---: | :---: | :--- | :--- |
| **📱 Android 手机端 · 中国官网版** | `v1.18.2` | `hawkeye-print-cn-v1.18.2.apk` | 13.24 MB | 网关永久免费 + 每日免费额度 / 可选 Pro | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-print-cn-v1.18.2.apk) · [仓库内文件](downloads/android/hawkeye-print-cn-v1.18.2.apk) | [官方网站](https://yingyandayin.com) |
| **📱 Android 手机端 · Google Play 国际版** | `v1.18.2` | `com.hawkeye.print` | Play 分发 | 21 国语言 · 免费额度 + 一次性买断 | [前往 Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) | [Global Site](https://hawkeyecopy.com) |
| **🖥️ Windows 电脑端 · 官方安装版 (纯 Rust)** | `v2.2.9` | `hawkeye-print-pc-setup-v2.2.9.exe` | 26.77 MB | 网关/预览永久免费 + 免费试用 / 可选 Pro | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-print-pc-setup-v2.2.9.exe) · [仓库内文件](downloads/windows/hawkeye-print-pc-setup-v2.2.9.exe) | [Windows 指南](docs/windows-client.md) |
| **💼 Windows 电脑端 · 免安装绿色版 (纯 Rust)** | `v2.2.9` | `hawkeye-print-pc-v2.2.9.exe` | 20.53 MB | 网关/预览永久免费 + 免费试用 / 可选 Pro | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-print-pc-v2.2.9.exe) · [仓库内文件](downloads/windows/hawkeye-print-pc-v2.2.9.exe) | [Windows 指南](docs/windows-client.md) |
| **🛜 OpenWrt / iStoreOS 软路由插件** | `v1.5.6-1` | `luci-app-hawkeye-gateway_1.5.6-1_all.ipk` | 120 KB | **永久免费**（支持一键在线升级） | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) · [仓库内文件](downloads/openwrt/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) | [OpenWrt 指南](docs/gateway-openwrt.md) |
| **🗄️ 群晖 / 飞牛 fnOS / Docker NAS 网关包** | `v1.5.6` | `hawkeye-gateway-nas.zip` | 102 KB | **永久免费**（支持一键在线升级） | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-gateway-nas.zip) · [仓库内文件](downloads/nas-docker/hawkeye-gateway-nas.zip) | [NAS/Docker 指南](docs/gateway-nas-docker.md) |
| **💻 Mac / Windows 轻量远程网关脚本包** | `v1.5.6` | `hawkeye-gateway-pc.zip` | 107 KB | **永久免费**（支持一键在线升级） | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.2/hawkeye-gateway-pc.zip) · [仓库内文件](downloads/pc-mac-gateway/hawkeye-gateway-pc.zip) | [PC/Mac 网关指南](docs/gateway-pc-mac.md) |

> 🔒 所有官方安装包均提供完整 SHA-256 校验值，详见 [`SHA256SUMS.txt`](SHA256SUMS.txt) 与 [`SECURITY_AND_PRIVACY.md`](SECURITY_AND_PRIVACY.md)。完整版本更新日志见 [yingyandayin.com/changelog.html](https://yingyandayin.com/changelog.html)。

---

## 🔬 原理与功能实效图解

### 1. 为什么同一台打印机，手机打印不如电脑清晰？
<img src="assets/cn/01-pipeline-anatomy.png" alt="移动端默认打印管线 vs 鹰眼原生 600/1200 DPI 点阵直驱管线" width="100%" />

### 2. 五号汉字、拼音声调与数学公式 8 倍微距落纸对比
<img src="assets/cn/02-macro-600dpi-vs-150dpi.png" alt="8x 微距落纸对比" width="100%" />

### 3. 端侧离线 AI 去阴影底灰、物理去水印 V4 & Word 公文字库 1:1 还原
<img src="assets/cn/03-ai-cleanup-word-layout.png" alt="端侧离线 AI 去底灰与 Word 公文字库还原" width="100%" />

### 4. A3 / 8 开双栏与英语三栏试卷 100% 原大拆 A4 + 骑马订重排
<img src="assets/cn/04-a3-split-saddle-stitch.png" alt="A3 试卷拆 A4 与骑马订页序还原" width="100%" />

### 5. 免公网 IP · 四大免费远程云打印网关架构
<img src="assets/cn/05-remote-gateway-matrix.png" alt="四大免费远程打印网关架构" width="100%" />

### 6. 主流家庭与移动打印方案核心能力横向对比
<img src="assets/cn/06-feature-comparison.png" alt="主流打印方案核心能力对比" width="100%" />

---

## 📚 详细配套文档目录

- 🖥️ [**Windows 电脑全功能客户端使用说明（纯 Rust v2.2.9 安装版 / 绿色版 / USB 打印机共享）**](docs/windows-client.md)
- 🛜 [**OpenWrt / iStoreOS 软路由插件安装与 LuCI 配置指南 (v1.5.6-1)**](docs/gateway-openwrt.md)
- 🗄️ [**群晖 Synology / 飞牛 fnOS / 威联通 / 绿联 / Docker NAS 部署教程 (v1.5.6)**](docs/gateway-nas-docker.md)
- 💻 [**Mac / Windows / Linux 轻量远程打印网关脚本包使用说明 (v1.5.6)**](docs/gateway-pc-mac.md)
- 🖨️ [**支持打印机品牌机型清单 & 局域网 9100 / 631 连接排障**](docs/supported-printers.md)
- ❓ [**常见问题与技术百科 (FAQ)**](docs/faq.md)
- 🔒 [**隐私安全承诺与安装包 SHA-256 校验指南**](SECURITY_AND_PRIVACY.md)

---

## 💎 免费政策与说明

| 项目 | 说明 |
| :--- | :--- |
| **全部家中远程打印网关** | **100% 永久免费**：家里闲置手机/家人手机当网关、Windows 电脑客户端当网关（含纯 USB 老打印机共享）、Mac/Linux 脚本网关、群晖/飞牛 NAS 网关、OpenWrt 软路由插件均永久免费，不限挂机时长与接收页数。 |
| **离线 AI 扫描、排版与滤镜预览** | **100% 免费体验**：离线 AI 试卷扫描（自动寻边、2D 曲面展平、去阴影净白）、全格式导入排版与全部 8 大滤镜实时预览均免费开放。 |
| **Android & Windows 免费打印额度** | 免登录下载即用，均内置 **局域网/USB 每日免费 3 页（单次限 2 页）** + **赠送 10 页远程异地打印体验额度**；满意后再按需一次解锁 Pro（无连续包周/包月自动扣费陷阱）。 |

---

## 🌐 官方入口与技术支持

- **🇨🇳 中文官方网站**：[https://yingyandayin.com](https://yingyandayin.com)（[更新日志](https://yingyandayin.com/changelog.html)）
- **🌍 国际官方网站**：[https://hawkeyecopy.com](https://hawkeyecopy.com)（[Privacy Policy](https://hawkeyecopy.com/privacy-policy.html) · [Changelog](https://hawkeyecopy.com/changelog.html)）
- **📲 Google Play 商店**：[https://play.google.com/store/apps/details?id=com.hawkeye.print](https://play.google.com/store/apps/details?id=com.hawkeye.print)
- **🐧 官方技术支持与交流 QQ 群**：`740202108`（鹰眼打印交流群）
- **✈️ 官方 Telegram 交流群**：[https://t.me/+XzgeGtfvDbZlNGE1](https://t.me/+XzgeGtfvDbZlNGE1)
- **📧 官方支持邮箱**：`support@hawkeyecopy.com`
- **🐞 问题反馈与打印机型号适配建议**：欢迎在本仓库 [Issues](https://github.com/yjitx888/HawkEye-Print/issues) 提交您的打印机型号、固件信息与使用建议！

---

<div align="center">
  <sub>© 2026 鹰眼打印 (HawkEye Print) · All Rights Reserved · 非开源闭源商业软件官方宣传与配套文件发布库</sub>
</div>
