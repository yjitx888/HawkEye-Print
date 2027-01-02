# ❓ 常见问题与技术百科 | Frequently Asked Questions (FAQ)

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

### Q1：为什么普通手机打印或小程序打印不如电脑清晰，字迹发虚、边缘有严重锯齿？
安卓默认打印服务与小程序通常先将文档降级缩放为 150–300 DPI 的 8-Bit 灰度位图，黑白激光硒鼓收到灰色抗锯齿边缘后会触发**半色调网点抖动**，把笔画打散成锯齿麻点。**鹰眼打印**直接在本地以原生 **600 / 1200 DPI** 渲染并二值化为纯净 **1-Bit 点阵流**直推打印机，落纸锐度等同电脑 USB 线直连，并可大幅减少无意义耗粉。

### Q2：什么是全新「离线 AI 试卷扫描仪」与「AI智能优化 / 去水印 V4」？
- **离线 AI 试卷扫描仪（Android v1.18.6）**：100% 本地离线运行（零云端上传），支持实时寻边自动抓拍、**2D 曲面网格展平**（自动拉平弯曲练习册波浪文字与下划线）与**混合光无痕去阴影净白**（白天/台灯重影下将纸底还原为纯白 `#FFFFFF`，同时 100% 保留彩色插图与黄/粉浅色提示框），2≈3 秒极速出片，支持一键 600 DPI 直打或 Pro 导出高清图/长图/多页 PDF。
- **「AI智能优化」与「物理逆透射去水印 V4」**：Android 端基于 Vulkan、纯 Rust Windows 电脑端 v2.3.0 基于 AVX2+FMA+Winograd（整页仅 ≈3.5 秒），精准剥离暗光拍照平铺水印与穿字灰块并 100% 保护红章、彩批与细笔画；支持多页按页选范围与三级持久缓存秒翻。

### Q3：家里只有 A4 打印机，怎么原大打印 A3 / 8 开双栏试卷或英语三栏大卷？
1. **双栏 A3 / 8 开**：开启「📐 A3 拆 A4」，4 层防切字寻缝自动拆为 2 张 100% 原大竖版 A4，支持**骑马订页序还原（`4|1`, `2|3` → `1, 2, 3, 4`）**并保留密封线。
2. **三栏大卷或单页抹除批注**：使用「🖐️ 手动框选微调（2/3页）」或「单页原位清除框外批注」，同步支持每页 1/2/4 版省纸拼版与 ±90°/180° 旋转。

### Q4：没有公网 IP 怎么实现 4G/5G 异地远程打印回家？
任选以下 4 种 **100% 永久免费** 网关之一，无需公网 IP 或端口映射：
1. **家人/闲置手机临时中转**：急用时让家人打开 App 切到「🏠 家中网关」1 分钟即可出纸；
2. **纯 Rust Windows 客户端 (`.exe`)**：托盘常驻仅 ≈5 MB，还能共享纯 USB 老式打印机（见 [Windows 指南](windows-client.md)）；
3. **群晖 / 飞牛 fnOS / Docker NAS 网关**（见 [NAS 指南](gateway-nas-docker.md)）；
4. **OpenWrt / iStoreOS 软路由插件 (`.ipk`)**：120 KB 零功耗全年值守，v1.4.8 支持一键在线升级（见 [OpenWrt 指南](gateway-openwrt.md)）。

### Q5：这个 GitHub 仓库是开源代码仓库吗？
**不是**。鹰眼打印 (HawkEye Print) 为闭源商业软件，本公开仓库仅用于产品宣传、中英双语教程、支持机型百科以及官方成品安装包 / 免费网关分发与 SHA-256 校验，不含任何源代码。详见 [LICENSE](../LICENSE)。

### Q6：如何获取技术支持？
- 🇨🇳 中文官网：[https://yingyandayin.com](https://yingyandayin.com)
- 🐧 官方交流 QQ 群：`740202108`
- ✈️ 官方 Telegram 交流群：[https://t.me/+XzgeGtfvDbZlNGE1](https://t.me/+XzgeGtfvDbZlNGE1)
- 🌍 国际官网：[https://hawkeyecopy.com](https://hawkeyecopy.com) ｜ 📧 `support@hawkeyecopy.com` ｜ 🐞 [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues)

---

<a id="english"></a>
## 🌍 English

### Q1: Why do normal mobile prints look blurry and jagged compared to desktop PC printing?
Default mobile print services downsample pages to 150–300 DPI 8-bit grayscale bitmaps, causing laser printers to apply fuzzy halftone dot dithering to text edges. **HawkEye Print** renders vectors natively at **600 / 1200 DPI** and streams crisp **1-Bit pure-black raster data** directly over TCP 9100 / IPP 631—matching wired USB desktop quality while reducing toner scatter.

### Q2: What is the new Offline AI Document Scanner & Physical De-Watermark V4?
- **Offline AI Document & Exam Scanner (Android v1.18.6)**: Runs 100% locally on-device with zero cloud uploads. Features live edge auto-capture, **2D Coons-Patch curved page flattening**, **mixed-lighting day/night shadow removal** (pure `#FFFFFF` white paper while preserving illustrations, colored borders & pastel yellow/pink callout boxes), ≈2–3s fast preview, 1-tap 600 DPI printing & Pro HD Image/Long-Image/PDF export.
- **"AI Optimize" & Physical De-Watermark V4**: On-device Vulkan (Android) and 3.4x faster AVX2+Winograd pure-Rust engine (Windows PC v2.3.0, ≈3.5s/page) eliminate dim-photo tiled watermarks & glare smudges while protecting red stamps and fine strokes.

### Q3: How can I print wide A3 / 11×17" Tabloid 2-column exams on an A4 / Letter printer at 100% scale?
Enable **A3/Tabloid Split to 2×A4** for 4-layer anti-clipping gutter splitting with **Saddle-Stitch booklet reordering (`[4|1], [2|3]` → `1, 2, 3, 4`)**. For 3-column sheets or removing unwanted margin notes, use **Custom 2/3-Box Split**, **1-Page Erase Outside**, and **1/2/4-Up N-Up Paper-Saving Layout**.

### Q4: How can I print remotely over 4G/5G without a public IP or router port forwarding?
Pick any of our **4 100% Freeware Home Gateways**:
1. **Family / Spare Phone App**: No 24/7 standby needed—ask a family member at home to open the app for 1 minute;
2. **Pure-Rust Windows PC Client (`.exe`)**: ≈5 MB tray RAM standby, even shares legacy USB-only printers ([Windows Guide](windows-client.md#english));
3. **Synology / FnOS / QNAP / Docker NAS Gateway** ([NAS Guide](gateway-nas-docker.md#english));
4. **OpenWrt / GL.iNet / iStoreOS LuCI Plugin (`.ipk`)**: 120 KB zero-extra-power 24/7 gateway with 1-click auto-update ([OpenWrt Guide](gateway-openwrt.md#english)).

### Q5: Is this GitHub repository open-source?
**No.** HawkEye Print is proprietary, closed-source software. This public repository is strictly for official bilingual documentation, product showcase, and official unmodified binary/gateway distribution with SHA-256 checksums—no source code is hosted here. See [LICENSE](../LICENSE).

### Q6: Support & Contact
- 🌍 Global Website: [https://hawkeyecopy.com](https://hawkeyecopy.com) ([Privacy Policy](https://hawkeyecopy.com/privacy-policy.html))
- 🇨🇳 Chinese Website: [https://yingyandayin.com](https://yingyandayin.com)
- ✈️ Telegram Community Group: [https://t.me/+XzgeGtfvDbZlNGE1](https://t.me/+XzgeGtfvDbZlNGE1)
- 📧 Email: `support@hawkeyecopy.com` ｜ 🐞 [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues)
