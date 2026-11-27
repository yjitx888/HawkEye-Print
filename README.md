<div align="center">
  <img src="assets/app-icon.png" alt="鹰眼打印 HawkEye Print" width="110" />
  <h1>🦅 鹰眼打印 (HawkEye Print)</h1>
  <p><strong>让手机与电脑实现「100% 电脑级 600 / 1200 DPI 高清直出」的专业打印引擎与全平台免费远程打印网关</strong></p>

  <p>
    <a href="https://yingyandayin.com"><img src="https://img.shields.io/badge/中文官网-yingyandayin.com-2563EB?style=for-the-badge" alt="中文官网" /></a>
    <a href="https://hawkeyecopy.com"><img src="https://img.shields.io/badge/Global_Site-hawkeyecopy.com-0EA5E9?style=for-the-badge" alt="Global Site" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.hawkeye.print"><img src="https://img.shields.io/badge/Google_Play-com.hawkeye.print-10B981?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play" /></a>
    <a href="https://github.com/yjitx888/HawkEye-Print/releases/latest"><img src="https://img.shields.io/badge/最新下载-Releases-F59E0B?style=for-the-badge" alt="GitHub Releases" /></a>
  </p>

  <p>
    <strong>简体中文</strong> | <a href="README_EN.md">English</a>
  </p>
</div>

> **版权与非开源声明**：本仓库为 **鹰眼打印 (HawkEye Print)** 官方宣传资料、配套使用说明文档以及官方电脑端客户端 / 路由器插件 / NAS 远程打印网关分发站。**本软件为闭源商业软件（非开源项目）**，仓库内不包含任何应用程序源代码。详情请参阅 [LICENSE](LICENSE)。

---

<div align="center">
  <img src="assets/cn/hero-600dpi-compare.png" alt="150 DPI 模糊锯齿 vs 鹰眼打印 600/1200 DPI 刀刻级高清对比" width="100%" />
</div>

## 🌟 核心亮点一览

彻底解决手机无线打印、小程序打印在兄弟（Brother）、惠普（HP）、佳能（Canon）、爱普生（Epson）、奔图（Pantum）等打印机上的**「字迹模糊、文字边缘严重锯齿、笔画发虚断裂、Word 变字体串行、A3/三栏试卷缩印字太小、手机拍照试卷底灰发黑、老式打印机无法异地远程打印」**等痛点：

- **🖨️ 原生 600 / 1200 DPI 1-Bit 电脑级激光点阵直出**：绕过手机系统默认打印服务与小程序的 150–300 DPI 灰度重采样，直接经局域网 `TCP 9100 (RAW/PJL)` 或 `631 (IPP)` 端口直驱打印机，落纸锐利度等同电脑 USB 数据线直连，并可显著减少外围无意义碳粉散点。
- **✨ 端侧离线「AI优化」超分重建 & 8 大试卷去底灰滤镜**：100% 本地离线调用 Vulkan 端侧算力运行 2x 超分辨率与汉字/拼音笔锋重建，零云端上传护隐私；一键去除手机拍照阴影、黄灰底色、红章与浅色斜向水印；多页文档支持按页勾选优化范围（全部页 / 仅第 1 页 / 仅当前页 / 如 `1, 3-5`）与三级持久缓存秒翻。
- **📐 A3 / 8 开双栏试卷一键拆 A4 原大 + 手动框选拆页（2 页 / 3 页）**：智能沿中缝拆分为 2 张 100% 原大字号 A4 竖页，支持**骑马订页序自动还原（`4|1`, `2|3` → `1, 2, 3, 4`）**与左侧密封线保留；针对三栏英语/文综卷与异形扫描卷，提供可视化手动拉框拆 2/3 页与全页同步 ±90°/180° 旋转纠偏。
- **📝 Word (`.docx`) 开源兼容字库 1:1 矢量还原**：内置思源宋体/标宋、思源黑体、开源公文楷体、开源公文仿宋、西文 1:1 度量兼容字库与数学公式符号（支持导入本地 `.ttf/.otf` 字体），100% 本地排版零上传，公文合同表格不乱套。
- **🔄 硬件自动双面 & 防呆手动双面向导**：自动识别硬件双面器（长边/短边翻转）；普通单面机型提供「先打奇数页 → 图解翻纸 → 偶数页自动逆序打印」向导，打完直接成册。
- **☁️ 4G / 5G 免公网 IP 异地远程云打印（四大免费网关）**：无需公网 IP、无需路由器端口映射！支持 **家人/闲置手机、Windows 电脑客户端（含本机 USB 老打印机共享）、群晖/飞牛 fnOS 等 NAS、OpenWrt/iStoreOS 软路由** 四大 100% 永久免费网关，云端查重防串台 6 位配对码直连。

---

## 📦 官方配套文件一键下载

> **提示**：**Windows 电脑全功能客户端（`.exe`）** 与 **全部远程打印网关插件/工具包** 均 **100% 永久免费、不限页数、免登录注册**。  
> 强烈推荐优先通过 **[GitHub Releases (v1.10.3)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** 获取高速直链，也可直接在仓库 [`downloads/`](downloads/) 目录中下载。

| 平台 / 组件 | 版本 | 文件名 | 大小 | 授权方式 | 直链下载 | 配套教程 |
| :--- | :---: | :--- | :---: | :---: | :--- | :--- |
| **🖥️ Windows 电脑端 · 官方安装版** | `v1.6.8` | `hawkeye-print-pc-setup-v1.6.8.exe` | 15.42 MB | **永久免费** | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-pc-setup-v1.6.8.exe) · [仓库内文件](downloads/windows/hawkeye-print-pc-setup-v1.6.8.exe) | [Windows 指南](docs/windows-client.md) |
| **💼 Windows 电脑端 · 免安装绿色版** | `v1.6.8` | `hawkeye-print-pc-v1.6.8.exe` | 15.05 MB | **永久免费** | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-pc-v1.6.8.exe) · [仓库内文件](downloads/windows/hawkeye-print-pc-v1.6.8.exe) | [Windows 指南](docs/windows-client.md) |
| **📱 Android 手机端 · 中国官网版** | `v1.10.3` | `hawkeye-print-cn-v1.10.3.apk` | 10.35 MB | 每日免费额度 + 可选 Pro | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-cn-v1.10.3.apk) · [仓库内文件](downloads/android/hawkeye-print-cn-v1.10.3.apk) | [官方网站](https://yingyandayin.com) |
| **📱 Android 手机端 · Google Play 国际版** | `v1.10.3` | `com.hawkeye.print` | Play 分发 | 每日免费额度 + 一次性买断 | [前往 Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) | [Global Site](https://hawkeyecopy.com) |
| **🛜 OpenWrt / iStoreOS 软路由插件** | `v1.2.7` | `luci-app-hawkeye-gateway_1.2.7-1_all.ipk` | 27 KB | **永久免费** | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/luci-app-hawkeye-gateway_1.2.7-1_all.ipk) · [仓库内文件](downloads/openwrt/luci-app-hawkeye-gateway_1.2.7-1_all.ipk) | [OpenWrt 指南](docs/gateway-openwrt.md) |
| **🗄️ 群晖 / 飞牛 fnOS / Docker NAS 网关包** | `v1.2.7` | `hawkeye-gateway-nas.zip` | 30 KB | **永久免费** | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-gateway-nas.zip) · [仓库内文件](downloads/nas-docker/hawkeye-gateway-nas.zip) | [NAS/Docker 指南](docs/gateway-nas-docker.md) |
| **💻 Mac / Windows 轻量远程网关脚本包** | `v1.2.7` | `hawkeye-gateway-pc.zip` | 30 KB | **永久免费** | [Releases 下载](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-gateway-pc.zip) · [仓库内文件](downloads/pc-mac-gateway/hawkeye-gateway-pc.zip) | [PC/Mac 网关指南](docs/gateway-pc-mac.md) |

> 🔒 所有官方安装包均提供完整 SHA-256 校验值，详见 [`SHA256SUMS.txt`](SHA256SUMS.txt) 与 [`SECURITY_AND_PRIVACY.md`](SECURITY_AND_PRIVACY.md)。

---

## 🔬 原理与功能实效图解

### 1. 为什么同一台打印机，手机打印不如电脑清晰？
<img src="assets/cn/01-pipeline-anatomy.png" alt="移动端默认打印管线 vs 鹰眼原生 600/1200 DPI 点阵直驱管线" width="100%" />

### 2. 五号汉字、拼音声调与数学公式 8 倍微距落纸对比
<img src="assets/cn/02-macro-600dpi-vs-150dpi.png" alt="8x 微距落纸对比" width="100%" />

### 3. 端侧离线 Vulkan 超分去阴影底灰 & Word 公文字库 1:1 还原
<img src="assets/cn/03-ai-cleanup-word-layout.png" alt="端侧离线 AI 去底灰与 Word 公文字库还原" width="100%" />

### 4. A3 / 8 开双栏与英语三栏试卷 100% 原大拆 A4 + 骑马订重排
<img src="assets/cn/04-a3-split-saddle-stitch.png" alt="A3 试卷拆 A4 与骑马订页序还原" width="100%" />

### 5. 免公网 IP · 四大免费远程云打印网关架构
<img src="assets/cn/05-remote-gateway-matrix.png" alt="四大免费远程打印网关架构" width="100%" />

### 6. 主流家庭与移动打印方案核心能力横向对比
<img src="assets/cn/06-feature-comparison.png" alt="主流打印方案核心能力对比" width="100%" />

---

## 📚 详细配套文档目录

- 🖥️ [**Windows 电脑全功能客户端使用说明（安装版 / 免安装绿色版 / 本机 USB 打印机远程共享）**](docs/windows-client.md)
- 🛜 [**OpenWrt / iStoreOS 软路由插件安装与 LuCI 配置指南**](docs/gateway-openwrt.md)
- 🗄️ [**群晖 Synology / 飞牛 fnOS / 威联通 / 绿联 / Docker NAS 部署教程**](docs/gateway-nas-docker.md)
- 💻 [**Mac / Windows / Linux 轻量远程打印网关脚本包使用说明**](docs/gateway-pc-mac.md)
- 🖨️ [**支持打印机品牌机型清单 & 局域网 9100 / 631 连接排障**](docs/supported-printers.md)
- ❓ [**常见问题与技术百科 (FAQ)**](docs/faq.md)
- 🔒 [**隐私安全承诺与安装包 SHA-256 校验指南**](SECURITY_AND_PRIVACY.md)

---

## 💎 免费策略与说明

| 项目 | 说明 |
| :--- | :--- |
| **Windows 电脑全功能客户端 (`.exe`)** | **100% 永久免费**：包含局域网/USB 直打、远程打印客户端、A3 拆 A4/手动框选拆页、AI 超分与去底灰滤镜、双面打印、将本机（含纯 USB 打印机）作为家中远程网关与系统托盘常驻，不限页数。 |
| **全部家中远程打印网关** | **100% 永久免费**：家里闲置手机/家人手机当网关、Windows/Mac 电脑网关、群晖/飞牛 NAS 网关、OpenWrt 软路由插件均永久免费，不限挂机时长与接收页数。 |
| **Android 手机客户端免费额度** | 免费下载免注册，内置**局域网每日免费 3 页** + **新机赠送 10 页远程异地打印体验额度**（并支持虚拟演示打印机测试滤镜），满意后再按需选择解锁 Pro 会员（无任何连续包周/包月自动扣费陷阱）。 |

---

## 🌐 官方入口与技术支持

- **🇨🇳 中文官方网站**：[https://yingyandayin.com](https://yingyandayin.com)
- **🌍 国际官方网站**：[https://hawkeyecopy.com](https://hawkeyecopy.com)
- **📲 Google Play 商店**：[https://play.google.com/store/apps/details?id=com.hawkeye.print](https://play.google.com/store/apps/details?id=com.hawkeye.print)
- **🐧 官方技术支持与交流 QQ 群**：`740202108`（鹰眼打印交流群）
- **📧 官方支持邮箱**：`support@hawkeyecopy.com`
- **🐞 问题反馈与打印机型号适配建议**：欢迎在本仓库 [Issues](https://github.com/yjitx888/HawkEye-Print/issues) 提交您的打印机型号、固件信息与使用建议！

---

<div align="center">
  <sub>© 2026 鹰眼打印 (HawkEye Print) · All Rights Reserved · 非开源闭源商业软件官方宣传与配套文件发布库</sub>
</div>
