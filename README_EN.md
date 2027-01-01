<div align="center">
  <img src="assets/app-icon.png" alt="HawkEye Print" width="110" />
  <h1>🦅 HawkEye Print (鹰眼打印)</h1>
  <p><strong>True PC-Grade 600 / 1200 DPI 1-Bit Direct Printing, Offline AI Document &amp; Exam Scanner, Pure-Rust Windows Client &amp; Free Remote Print Gateways</strong></p>

  <p>
    <a href="https://hawkeyecopy.com"><img src="https://img.shields.io/badge/Official_Site-hawkeyecopy.com-2563EB?style=for-the-badge" alt="Official Site" /></a>
    <a href="https://play.google.com/store/apps/details?id=com.hawkeye.print"><img src="https://img.shields.io/badge/Google_Play-com.hawkeye.print-10B981?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play" /></a>
    <a href="https://yingyandayin.com"><img src="https://img.shields.io/badge/中文官网-yingyandayin.com-0EA5E9?style=for-the-badge" alt="Chinese Site" /></a>
    <a href="https://github.com/yjitx888/HawkEye-Print/releases/latest"><img src="https://img.shields.io/badge/Downloads-v1.15.4_Releases-F59E0B?style=for-the-badge" alt="Releases" /></a>
    <a href="https://t.me/+XzgeGtfvDbZlNGE1"><img src="https://img.shields.io/badge/Telegram-Community_Group-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Community Group" /></a>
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

## 🌟 Why HawkEye Print? (Android v1.18.1 · Pure-Rust Windows PC v2.2.8 · Gateways v1.5.6)

Standard mobile print spoolers and cloud print apps frequently downsample documents into 150–300 DPI 8-bit grayscale bitmaps, triggering messy halftone dithering on monochrome laser drums, capping multi-page inkjet PDFs at blurry 300 DPI, breaking `.docx` layouts, and locking basic tools behind weekly subscriptions. **HawkEye Print** solves these issues with a 100% local-first native engine:

- **🎨 Full 600 DPI High-Quality Color Multi-Page PDFs on Wireless Inkjets + Auto-Duplex Orientation Fix (v1.18.1 / PC v2.2.8 / Gateways v1.5.6)**: Unlocks full 600 DPI sheet-by-sheet color output across multi-page PDFs when High-Quality mode is enabled on wireless inkjets (`Brother DCP-T436W / T420W / T720DW`, Epson `WF-7845 / EcoTank`, Canon & HP), paired with Brother inkjet sleep-wake protection and exact PWG/URF long-edge vs. short-edge auto-duplex back-side transforms.
- **🖨️ Native 600 / 1200 DPI 1-Bit Direct Transmission + 0.25pt Hairline Guard & Legacy IPP 1.1 Fix**: Bypasses blurry OS print spoolers and streams compressed 1-bit raster or vector jobs straight to **TCP Port 9100** or **Port 631 (IPP)** across Brother, HP, Canon, Epson, Fuji Xerox (`DocuPrint P355 d`), Kyocera, Ricoh, and Pantum printers—with `0.25pt` dark & pale-color hairline anti-dropout reinforcement.
- **📷 14 Paper & Photo Sizes (Full-Bleed 4R/5R/L + 1:1 mm ID Photos) & Offline AI Document Scanner**: Supports all 14 office, exam & photo sizes (`4×6" 4R`, `5×7" 5R`, `3.5×5" L`, `Hagaki`, `A4`, `Letter`, `Legal`, `Executive`, `A5`, `JIS B5`, `A6`, `16K`, `A3`) with 1:1 physical millimeter ID/Passport photo layout, plus a 100% offline AI Scanner (**2D curved page flattening** & **mixed-lighting shadow removal** in ≈2–3s).
- **✨ On-Device "AI Optimize" & Physical De-Watermark V4 Engine**: 1:1 parity across Android (Vulkan) and Pure-Rust Windows PC (AVX2+FMA+Winograd **3.4x faster**, ≈3.5s per full page). Eliminates dim-photo tiled watermarks & glare smudges while preserving red stamps and color annotations.
- **📐 A3 / 11×17" Split, 1/2/4-Up N-Up Layout & Tray/Bin Selection**: 4-layer anti-clipping A3→2×A4 split with **Saddle-Stitch reordering**, interactive 2/3-box cropping, 1-page erase outside, paper-saving 1/2/4-up layout, Input Trays, Output Bins & Manual Duplex Wizard.
- **📧 Direct Email & Web Invoice Print + Universal Formats**: Print `.eml`, Microsoft Outlook `.msg`, `.mhtml`, `.html` (preserving inline QR/barcodes & merging attachments), multi-page CCITT G4 Fax `.tiff`, vector `.svg/.svgz`, transparent `WebP/PNG` & local 1:1 `.docx` vector layout.
- **⚡ Pure-Rust Native Windows PC Client v2.2.8**: Ultra-lean architecture (**≈63 MB idle RAM**, **≈5 MB tray gateway standby**), silky 60+ FPS UI, 10 auto-detected languages & SHA-256 verified 1-click in-app self-updater.
- **☁️ 4 Free Zero-Port-Forwarding E2EE v3 Remote Gateways (`v1.5.6`)**: Revive legacy LAN or USB-only printers via a 6-digit pairing code with end-to-end encryption (zero cloud document storage) and 1-click gateway auto-update — **no static IP, no router port forwarding, no heavy CUPS setup**.
- **🚫 Zero Accounts · Zero Ads · Zero Weekly Subscriptions**: 100% localized in **21 languages** on Google Play with free daily printing, forever-free Home Gateways, and an optional one-time lifetime Pro unlock via Google Play Billing.

---

## 📦 Official Companion Downloads

All Home Relay Gateways are **100% Freeware forever** (unlimited pages, no account). Download directly from **[GitHub Releases (v1.18.1)](https://github.com/yjitx888/HawkEye-Print/releases/latest)** or browse [`downloads/`](downloads/):

| Platform / Package | Version | Filename | Size | License | Direct Download |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **📱 Android App (Google Play Global)** | `v1.18.1` | `com.hawkeye.print` | Play Store | 21 Languages · Free Tier + One-Time Unlock | [Get on Google Play](https://play.google.com/store/apps/details?id=com.hawkeye.print) |
| **📱 Android App (CN Official APK)** | `v1.18.1` | `hawkeye-print-cn-v1.18.1.apk` | 13.24 MB | Free Gateway & Daily Quota + Optional Pro | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-print-cn-v1.18.1.apk) |
| **🖥️ Windows PC Client (Installer · Pure Rust)** | `v2.2.8` | `hawkeye-print-pc-setup-v2.2.8.exe` | 26.77 MB | Free Gateway & Preview + Trial / Optional Pro | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-print-pc-setup-v2.2.8.exe) |
| **💼 Windows PC Client (Portable · Pure Rust)** | `v2.2.8` | `hawkeye-print-pc-v2.2.8.exe` | 20.53 MB | Free Gateway & Preview + Trial / Optional Pro | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-print-pc-v2.2.8.exe) |
| **🛜 OpenWrt / GL.iNet / iStoreOS LuCI Plugin** | `v1.5.6-1` | `luci-app-hawkeye-gateway_1.5.6-1_all.ipk` | 120 KB | **100% Freeware** (1-Click Auto-Update) | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) |
| **🗄️ Synology / FnOS / Docker NAS Gateway** | `v1.5.6` | `hawkeye-gateway-nas.zip` | 102 KB | **100% Freeware** (1-Click Auto-Update) | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-gateway-nas.zip) |
| **💻 macOS / Windows / Linux Script Gateway** | `v1.5.6` | `hawkeye-gateway-pc.zip` | 107 KB | **100% Freeware** (1-Click Auto-Update) | [Download from Releases](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-gateway-pc.zip) |

Verify download integrity with [`SHA256SUMS.txt`](SHA256SUMS.txt). Full release history: [hawkeyecopy.com/changelog.html](https://hawkeyecopy.com/changelog.html).

---

## 🔬 Architecture & Visual Breakdown

### Print Pipeline Anatomy
<img src="assets/en/02-pipeline-anatomy.png" alt="Print Pipeline Anatomy" width="100%" />

### 8x Loupe Inspection: 8pt Serifs, Calculus Formulas & Barcodes
<img src="assets/en/03-macro-sheet-detail.png" alt="8x Loupe Inspection" width="100%" />

### 100% On-Device AI Cleanup, Physical De-Watermark V4 & Local DOCX Layout
<img src="assets/en/04-offline-vulkan-ai-docx.png" alt="On-Device AI Cleanup & Local DOCX" width="100%" />

### 11×17" Tabloid / A3 Spread Split & Manual Duplex Wizard
<img src="assets/en/05-tabloid-split-duplex.png" alt="Tabloid & A3 Split + Manual Duplex" width="100%" />

### 4 Free Zero-Port-Forwarding Remote Print Gateways
<img src="assets/en/06-remote-gateway-architecture.png" alt="Zero Port-Forwarding Remote Print Gateways" width="100%" />

---

## 📚 Companion Documentation (Bilingual CN / EN)

- 🖥️ [**Pure-Rust Windows PC Client Guide (v2.2.8 Installer / Portable / USB Printer Sharing)**](docs/windows-client.md#english)
- 🛜 [**OpenWrt / iStoreOS Router LuCI Plugin Installation Guide (v1.5.6-1)**](docs/gateway-openwrt.md#english)
- 🗄️ [**Synology / FnOS / QNAP / Docker NAS Gateway Deployment Guide (v1.5.6)**](docs/gateway-nas-docker.md#english)
- 💻 [**macOS / Windows / Linux Lightweight Gateway Script Guide (v1.5.6)**](docs/gateway-pc-mac.md#english)
- 🖨️ [**Supported Printer Brands & LAN 9100 / 631 Troubleshooting**](docs/supported-printers.md#english)
- ❓ [**Frequently Asked Questions & Technical Wiki (FAQ)**](docs/faq.md#english)
- 🔒 [**Security, Privacy & SHA-256 Verification Guide**](SECURITY_AND_PRIVACY.md#english)
- 📦 [**Downloads Index & Checksums**](downloads/README.md#english)

---

## 🌐 Official Links & Support

- **Global Website**: [https://hawkeyecopy.com](https://hawkeyecopy.com) ([Changelog](https://hawkeyecopy.com/changelog.html))
- **Google Play Store**: [https://play.google.com/store/apps/details?id=com.hawkeye.print](https://play.google.com/store/apps/details?id=com.hawkeye.print)
- **Privacy Policy (20 Languages)**: [https://hawkeyecopy.com/privacy-policy.html](https://hawkeyecopy.com/privacy-policy.html)
- **Chinese Official Website**: [https://yingyandayin.com](https://yingyandayin.com) ([更新日志](https://yingyandayin.com/changelog.html))
- **Telegram Community & Support Group**: [https://t.me/+XzgeGtfvDbZlNGE1](https://t.me/+XzgeGtfvDbZlNGE1)
- **Support Email**: `support@hawkeyecopy.com`
- **Issue Tracker / Printer Compatibility Reports**: [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues)

---

<div align="center">
  <sub>© 2026 HawkEye Print (鹰眼打印) · All Rights Reserved · Proprietary Software Showcase &amp; Companion Distribution Repository</sub>
</div>
