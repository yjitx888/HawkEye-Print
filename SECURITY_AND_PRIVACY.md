# 🔒 隐私安全承诺与安装包校验指南 (Security & Privacy)

> 官方隐私政策全文（多语言）：[https://hawkeyecopy.com/privacy-policy.html](https://hawkeyecopy.com/privacy-policy.html)

---

## 1. 隐私与本地优先承诺 (Local-First & Zero Cloud Document Storage)

鹰眼打印 (HawkEye Print) 在架构设计之初即坚持 **100% 本地处理优先**：

- **📄 文档零上传**：PDF、Word (`.docx`)、Excel、PPT、图片解析、字库排版、原生 600/1200 DPI 1-Bit 光栅化与端侧 Vulkan「AI优化」超分去底灰均在您的手机或电脑本地离线完成，**绝不将文档上传至第三方服务器转码或留存**。
- **🚫 无广告与追踪 SDK**：无第三方广告 SDK、无强制账号登录墙；Google Play 国际版已通过 Google Play Data Safety 审核（0 数据收集、0 第三方共享）。
- **☁️ 可选异地远程打印中继**：仅当您主动启用「异地远程打印」功能时，本地先完成 600/1200 DPI 光栅化压缩与加密分片，再经临时通信通道透传至您家中绑定的 6 位配对码网关，**云端不存储、不持久化任何打印文档内容**。
- **🔑 家庭网关隔离**：首次生成 6 位配对码自动执行云端占用避让，避免串台；所有网关均运行在您自己的电脑、NAS、路由器或旧手机本地局域网内。

---

## 2. 官方安装包完整性校验 (SHA-256)

每次从本仓库或 GitHub Releases 下载安装包后，均可通过 [`SHA256SUMS.txt`](SHA256SUMS.txt) 核对文件指纹，确保文件未被第三方篡改：

### Windows (PowerShell)
```powershell
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-setup-v1.6.8.exe
Get-FileHash -Algorithm SHA256 .\hawkeye-print-pc-v1.6.8.exe
```

### macOS / Linux
```bash
shasum -a 256 hawkeye-gateway-pc.zip
sha256sum luci-app-hawkeye-gateway_1.2.7-1_all.ipk
```

将输出的 64 位哈希值与 [`SHA256SUMS.txt`](SHA256SUMS.txt) 中对应条目比对一致即可放心使用。

---

## 3. 安全问题反馈

如果您在使用过程中发现任何安全漏洞、异常网络行为或疑似被仿冒的分发渠道，请勿公开披露敏感细节，请直接联系：

- 📧 邮箱：`support@hawkeyecopy.com`
- 🌐 官方网站：[https://yingyandayin.com](https://yingyandayin.com) / [https://hawkeyecopy.com](https://hawkeyecopy.com)
