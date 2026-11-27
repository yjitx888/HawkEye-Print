<div align="center">
  <img src="assets/app-icon.png" alt="HawkEye Print" width="110" />
  <h1>🦅 HawkEye Print (鹰眼打印)</h1>
  <p><strong>True PC-Grade 600 / 1200 DPI 1-Bit Direct Printing, On-Device Offline Vulkan Scan Cleanup &amp; Zero-Port-Forwarding Remote Print Gateways</strong></p>

  <p>
    <a href="https://hawkeyecopy.com"><img src="https://img.shields.io/badge/Official_Site-hawkeyecopy.com-2563EB?style=for-the-badge" alt="Official Site" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.hawkeye.print"><img src="https://img.shields.io/badge/Google_Play-com.hawkeye.print-10B981?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play" /></a>
    <a href="https://yingyandayin.com"><img src="https://img.shields.io/badge/中文官网-yingyandayin.com-0EA5E9?style=for-the-badge" alt="Chinese Site" /></a>
    <a href="https://github.com/yjitx888/HawkEye-Print/releases/latest"><img src="https://img.shields.io/badge/Downloads-Releases-F59E0B?style=for-the-badge" alt="Releases" /></a>
  </p>

  <p>
    <a href="README.md">简体中文</a> | <strong>English</strong>
  </p>
</div>

> **Proprietary Software Notice**: This repository serves strictly as the **official product showcase, companion documentation hub, and official binary/plugin distribution center** for **HawkEye Print (鹰眼打印)**. **HawkEye Print is proprietary, closed-source software**—no application source code is published here. See [LICENSE](LICENSE) for details.

---

<div align="center">
  <img src="assets/en/01-hero-macro-comparison.png" alt="150 DPI Halftone vs Direct 1-Bit 600/1200 DPI" width="100%" />
</div>

## 🌟 Why HawkEye Print?

Standard mobile print spoolers and cloud print apps frequently downsample documents into 150–300 DPI 8-bit grayscale bitmaps, triggering messy halftone dithering on monochrome laser drums, breaking `.docx` layouts, and locking basic tools behind weekly subscriptions. **HawkEye Print** solves these issues with a local-first native printing engine:

- **🖨️ Native 600 / 1200 DPI 1-Bit Direct Transmission**: Bypasses blurry OS print spoolers and streams compressed 1-bit raster jobs straight to **TCP Port 9100 (RAW/PJL)** or **Port 631 (IPP)**. Delivers PC-identical crispness across Brother, HP, Canon, Epson, Xerox, Kyocera, Ricoh, Pantum, and generic network printers—while cutting toner waste by ~35%.
- **✨ 100% On-Device Offline Vulkan "AI Optimize"**: Neural 2x super-resolution and shadow/watermark cleanup runs locally on your GPU (works even in Airplane Mode on local Wi-Fi, with zero cloud uploads). Supports per-page scope selection (`All`, `Page 1`, `Current`, or custom ranges like `1, 3-5`) with a persistent 3-tier cache.
- **📐 A3 / 11×17" Tabloid Split to Full-Size A4 / Letter + Manual Duplex Wizard**: Automatically splits wide 2-column spreads into 2 full-scale sheets with **Saddle-Stitch booklet reordering (`[4|1], [2|3]` → `1, 2, 3, 4`)**, interactive 2/3-box drag cropping, batch ±90°/180° page rotation, and a foolproof Odd/Reverse-Even manual duplex wizard for single-sided printers.
- **📝 Local 1:1 Office (`.docx`) Vector Layout**: Metric-compatible open-source font engine (plus local `.ttf/.otf` font import) keeps desktop tables, pagination, and STEM formulas intact locally.
- **☁️ 4 Free Zero-Port-Forwarding Remote Gateways (Works Behind CGNAT)**: Revive legacy LAN or 15-year-old USB-only printers (e.g., HP LaserJet 1020, Brother HL-2240D, Canon LBP2900) for remote 600/1200 DPI printing via a collision-checked 6-character pairing code—**no static IP, no router port forwarding, no heavy CUPS setup**.
- **🚫 Zero Accounts · Zero Ads · Zero Weekly Subscriptions**: Free daily 600/1200 DPI LAN quota on Android + 100% freeware Windows PC client & gateways + optional one-time lifetime mobile unlock via Google Play Billing.

---

## 📦 Official Companion Downloads

All companion desktop binaries and remote print gateways are **100% Freeware** (no account required, unlimited pages). Download directly from **[GitHub Releases (v1.10.3)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** or browse [`downloads/`](downloads/):

| Platform / Package | Version | Filename | Size | License | Direct Download |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **🖥️ Windows PC Client (Installer)** | `v1.6.8` | `hawkeye-print-pc-setup-v1.6.8.exe` | 15.42 MB | **100% Freeware** | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-pc-setup-v1.6.8.exe) |
| **💼 Windows PC Client (Portable Single-File)** | `v1.6.8` | `hawkeye-print-pc-v1.6.8.exe` | 15.05 MB | **100% Freeware** | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-pc-v1.6.8.exe) |
| **📱 Android App (Google Play Global)** | `v1.10.3` | `com.hawkeye.print` | Play Store | Free Tier + One-Time Unlock | [Get on Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) |
| **📱 Android App (CN Official APK)** | `v1.10.3` | `hawkeye-print-cn-v1.10.3.apk` | 10.35 MB | Free Tier + Optional Pro | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-print-cn-v1.10.3.apk) |
| **🛜 OpenWrt / GL.iNet / iStoreOS LuCI Plugin** | `v1.2.7` | `luci-app-hawkeye-gateway_1.2.7-1_all.ipk` | 27 KB | **100% Freeware** | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/luci-app-hawkeye-gateway_1.2.7-1_all.ipk) |
| **🗄️ Synology / FnOS / Docker NAS Gateway** | `v1.2.7` | `hawkeye-gateway-nas.zip` | 30 KB | **100% Freeware** | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-gateway-nas.zip) |
| **💻 macOS / Windows / Linux Script Gateway** | `v1.2.7` | `hawkeye-gateway-pc.zip` | 30 KB | **100% Freeware** | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.10.3/hawkeye-gateway-pc.zip) |

Verify download integrity with [`SHA256SUMS.txt`](SHA256SUMS.txt).

---

## 🔬 Architecture & Visual Breakdown

### Print Pipeline Anatomy
<img src="assets/en/02-pipeline-anatomy.png" alt="Print Pipeline Anatomy" width="100%" />

### 8x Loupe Inspection: 8pt Serifs, Calculus Formulas & Barcodes
<img src="assets/en/03-macro-sheet-detail.png" alt="8x Loupe Inspection" width="100%" />

### 100% On-Device Vulkan AI Cleanup & Local DOCX Layout
<img src="assets/en/04-offline-vulkan-ai-docx.png" alt="On-Device Vulkan AI Cleanup & Local DOCX" width="100%" />

### 11×17" Tabloid / A3 Spread Split & Manual Duplex Wizard
<img src="assets/en/05-tabloid-split-duplex.png" alt="Tabloid & A3 Split + Manual Duplex" width="100%" />

### 4 Free Zero-Port-Forwarding Remote Print Gateways
<img src="assets/en/06-remote-gateway-architecture.png" alt="Zero Port-Forwarding Remote Print Gateways" width="100%" />

---

## 🌐 Official Links & Support

- **Global Website**: [https://hawkeyecopy.com](https://hawkeyecopy.com)
- **Google Play Store**: [https://play.google.com/store/apps/details?id=com.hawkeye.print](https://play.google.com/store/apps/details?id=com.hawkeye.print)
- **Privacy Policy**: [https://hawkeyecopy.com/privacy-policy.html](https://hawkeyecopy.com/privacy-policy.html)
- **Chinese Official Website**: [https://yingyandayin.com](https://yingyandayin.com)
- **Support Email**: `support@hawkeyecopy.com`
- **Issue Tracker / Printer Compatibility Reports**: [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues)

---

<div align="center">
  <sub>© 2026 HawkEye Print (鹰眼打印) · All Rights Reserved · Proprietary Software Showcase &amp; Companion Distribution Repository</sub>
</div>
