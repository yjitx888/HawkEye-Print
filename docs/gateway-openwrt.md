# 🛜 OpenWrt / iStoreOS 软路由插件指南 | OpenWrt Router LuCI Plugin Guide (`v1.5.6-1`)

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

> **120 KB 极致轻量 · 全架构通用 (`all.ipk`) · 100% 永久免费 · 支持 LuCI 在线一键自动升级 · 365 天 × 24 小时零额外功耗值守**  
> 无需安装臃肿的 CUPS 套件，不占路由器宝贵闪存，只要家里路由器不断电，4G/5G 异地远程打印永不掉线！

### 1. 插件下载与环境要求
- **安装包下载**：[`luci-app-hawkeye-gateway_1.5.6-1_all.ipk`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.6/luci-app-hawkeye-gateway_1.5.6-1_all.ipk)（[仓库内文件](../downloads/openwrt/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) · `120 KB`）
- **兼容架构**：全架构通用 (`all.ipk`)，支持 `x86_64`、`ARM64 / aarch64`、`ARMv7`、`MIPS`、`MT7621`、`GL.iNet`、`iStoreOS`、`ImmortalWrt` 等各类 OpenWrt 固件。
- **最小依赖**：仅需极简 `python3-light`（零第三方 Python 依赖）。

### 2. 安装步骤（LuCI 网页端，无需敲命令）
1. 下载 [`luci-app-hawkeye-gateway_1.5.6-1_all.ipk`](../downloads/openwrt/luci-app-hawkeye-gateway_1.5.6-1_all.ipk)。
2. 登录路由器后台：**标准 OpenWrt** 进入 **【系统】→【软件包】→「上传软件包…」** 安装；**iStoreOS** 进入 **【iStore 商店】→【手动安装】** 拖入安装。
3. （可选 SSH 安装）：
   ```sh
   opkg update && opkg install python3-light
   opkg install /tmp/luci-app-hawkeye-gateway_1.5.6-1_all.ipk
   ```

### 3. 配置、获取 6 位配对码与在线一键升级
1. 刷新 LuCI 页面，打开 **【服务 (Services)】→【鹰眼打印】**，勾选 **「启用常驻网关」**。
2. 建议在路由器 DHCP 静态分配中为打印机固定局域网 IP（如 `192.168.1.150`）并填入保存。
3. 记下页面上的 **6 位配对码**（持久化在 `/etc/lasersharp/pairing_code`，重启不变），或访问 `http://路由器IP:19180` 扫码绑定。
4. **v1.4.8 在线一键升级与非 A4 透传**：LuCI 页与 `:19180` 后台内置新版本检测与一键原子升级（CRC32 + SHA-256 校验，升级后保留原配对码），并支持 IPP 631 非 A4 纸张（B5 / Letter / Legal / A5 / A3）及多纸盒/出纸口透传。
5. **排障提示**：若菜单未刷新，SSH 执行 `rm -rf /tmp/luci-indexcache /tmp/luci-modulecache/* && /etc/init.d/rpcd restart`；实时日志位于 `/tmp/lasersharp_gateway.log`。

---

<a id="english"></a>
## 🌍 English

> **120 KB Ultra-Light · Universal `all.ipk` · 100% Freeware · 1-Click LuCI Online Auto-Update · 24/7 Zero-Extra-Power Standby**  
> No heavy CUPS stack, no port forwarding, no public IP—keep remote 600/1200 DPI printing always online on your home router!

### 1. Download & Requirements
- **Package**: [`luci-app-hawkeye-gateway_1.5.6-1_all.ipk`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.6/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) ([In-Repo Copy](../downloads/openwrt/luci-app-hawkeye-gateway_1.5.6-1_all.ipk) · `120 KB`)
- **Supported Architectures**: Architecture-independent (`all.ipk`) — works on `x86_64`, `ARM64/aarch64`, `ARMv7`, `MIPS`, `MT7621`, `GL.iNet`, `iStoreOS`, and `ImmortalWrt`.
- **Minimal Dependency**: Only `python3-light` (zero third-party pip packages).

### 2. Installation (LuCI Web UI or SSH)
1. Open LuCI → **System → Software → Upload Package…** and upload `luci-app-hawkeye-gateway_1.5.6-1_all.ipk` (or use **iStore → Manual Install** on iStoreOS).
2. Or install via SSH:
   ```sh
   opkg update && opkg install python3-light
   opkg install /tmp/luci-app-hawkeye-gateway_1.5.6-1_all.ipk
   ```

### 3. Configuration, Pairing Code & 1-Click Auto-Update
1. Refresh LuCI and open **Services → HawkEye Print**, then enable the gateway.
2. Assign a DHCP static IP to your printer (e.g., `192.168.1.150`), enter it in the plugin page, and click **Save & Apply**.
3. Note your persistent **6-digit pairing code** (stored in `/etc/lasersharp/pairing_code`) or visit `http://ROUTER_IP:19180` for the QR card, then enter it in the HawkEye Print mobile/Windows app under **Remote Print**.
4. **v1.4.8 Highlights**: Built-in new-version banner & 1-click atomic self-upgrade (CRC32 + SHA-256 verified while keeping your pairing code), plus IPP 631 non-A4 media (`Letter / Legal / B5 / A5 / A3`) and paper tray/output bin forwarding.
5. **Tip**: If the menu does not appear immediately, run `rm -rf /tmp/luci-indexcache /tmp/luci-modulecache/* && /etc/init.d/rpcd restart`. Live logs: `/tmp/lasersharp_gateway.log`.
