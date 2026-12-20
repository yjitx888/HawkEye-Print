# 🔒 隐私安全承诺与安装包校验指南 | Security, Privacy & Integrity Verification

> **简体中文** | [English](#english)  
> 官方多语言隐私政策全文（20 语种，最后更新 2026-12-20） / Official 20-Language Privacy Policy: [https://hawkeyecopy.com/privacy-policy.html](https://hawkeyecopy.com/privacy-policy.html)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

### 1. 隐私与本地优先承诺
鹰眼打印 (HawkEye Print) 在架构设计之初即坚持 **100% 本地处理优先**：

- **📄 文档零上传**：PDF、Word (`.docx`)、Excel、PPT、邮件/网页账单 (`.eml/.msg/.html`)、图片解析、字库排版、原生 600/1200 DPI 1-Bit 光栅化、物理逆透射去水印 V4 与端侧「AI智能优化」超分均在您的手机或电脑本地离线完成，**绝不将文档上传至第三方服务器转码或留存**。
- **📷 可选相机权限 (`CAMERA`) 与离线文档扫描**：仅在用户主动打开内置「离线 AI 试卷扫描仪」时按需申请相机权限，100% 在手机本地执行拍摄、自动寻边、2D 曲面展平与混合光去阴影处理，**绝不在后台调用相机，亦绝不上传或共享任何拍摄画面**；导出高清图片与多页 PDF 使用 Android 零敏感权限 `MediaStore` / SAF (`CreateDocument`) 与 `FileProvider`，绝不申请宽泛的外部存储或定位权限。
- **🚫 无广告与追踪 SDK**：无第三方广告 SDK、无强制账号登录墙；Google Play 国际版遵循 Google Play Data Safety 最小权限合规（0 数据收集、0 第三方共享）。
- **☁️ 可选异地远程打印中继**：仅当您主动启用「异地远程打印」功能时，本地先完成 600/1200 DPI 光栅化压缩与加密分片，再经临时通信通道透传至您家中绑定的 6 位配对码网关，**云端不存储、不持久化任何打印文档内容**。
- **🔑 家庭网关隔离与安全升级**：首次生成 6 位配对码自动执行云端占用避让，避免串台；所有网关均运行在您自己的电脑、NAS、路由器或旧手机本地局域网内，并支持 CRC32 + SHA-256 校验的安全自升级。

### 2. 官方安装包完整性校验 (SHA-256)
每次从本仓库或 GitHub Releases 下载安装包后，均可通过 [`SHA256SUMS.txt`](SHA256SUMS.txt) 核对 64 位文件指纹：

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v2.0.9.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-v2.0.9.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-cn-v1.13.9.apk
```
```bash
# macOS / Linux
shasum -a 256 hawkeye-gateway-pc.zip
sha256sum luci-app-hawkeye-gateway_1.4.0-1_all.ipk
```

### 3. 安全问题反馈
如发现任何安全隐患、异常网络行为或疑似仿冒分发渠道，请直接联系：`support@hawkeyecopy.com`（官方网站：[yingyandayin.com](https://yingyandayin.com) / [hawkeyecopy.com](https://hawkeyecopy.com)）。

---

<a id="english"></a>
## 🌍 English

### 1. Local-First Privacy Architecture (Zero Cloud Document Storage)
**HawkEye Print** is architected from the ground up for **100% on-device local processing**:

- **📄 Zero Document Uploads**: Parsing of PDF, Word (`.docx`), Excel, PowerPoint, email/web invoices (`.eml/.msg/.html`), font layout, native 600/1200 DPI 1-bit rasterization, Physical De-Watermark V4, and on-device "AI Optimize" super-resolution all run locally offline on your phone or PC. **Your documents are never uploaded to or stored on third-party servers.**
- **📷 Optional Camera Permission (`CAMERA`) & Offline Document Scanning**: Camera access is requested strictly on demand only when you open the built-in AI Exam & Document Scanner to photograph paper pages, detect edges, flatten curved sheets, and remove shadows 100% locally. **No background capture and zero image uploads.** HD image and multi-page PDF exports use Android's zero-permission `MediaStore`, SAF (`CreateDocument`), and `FileProvider` without requesting broad external storage or location permissions.
- **🚫 Zero Ads & Zero Tracking SDKs**: No third-party ad networks, no forced account sign-in; complies with Google Play Data Safety (zero personal data collected, zero third-party data sharing).
- **☁️ Optional Remote Print Relay**: When you actively use Remote Print, 600/1200 DPI compressed raster chunks are encrypted and transiently relayed in memory to your own 6-digit paired Home Gateway—**never persisted on any cloud server**.
- **🔑 Isolated Home Gateways & Verified Auto-Update**: Collision-checked 6-digit pairing codes keep every home gateway isolated on your own LAN; gateway v1.4.0 self-updates enforce CRC32 + SHA-256 verification before applying.

### 2. Official Binary Integrity Verification (SHA-256)
Verify every downloaded package against [`SHA256SUMS.txt`](SHA256SUMS.txt) before installation:

```powershell
# Windows PowerShell
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v2.0.9.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-v2.0.9.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-cn-v1.13.9.apk
```
```bash
# macOS / Linux
shasum -a 256 hawkeye-gateway-pc.zip
sha256sum luci-app-hawkeye-gateway_1.4.0-1_all.ipk
```

### 3. Security Contact
To report security concerns or unofficial/counterfeit distributions, please email `support@hawkeyecopy.com` (Official sites: [hawkeyecopy.com](https://hawkeyecopy.com) / [yingyandayin.com](https://yingyandayin.com)).
