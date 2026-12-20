# 🛜 OpenWrt / iStoreOS 软路由插件安装指南 (`luci-app-hawkeye-gateway`)

> **57 KB 极致轻量 · 全架构通用 (`all.ipk`) · 100% 永久免费 · 支持 LuCI 在线一键自动升级 · 365 天 × 24 小时零额外功耗值守**  
> 无需安装臃肿的 CUPS 套件，不占路由器宝贵闪存，只要家里路由器不断电，4G/5G 异地远程打印永不掉线！

---

## 1. 插件下载与环境要求

- **安装包下载**：[`luci-app-hawkeye-gateway_1.4.0-1_all.ipk`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.13.9/luci-app-hawkeye-gateway_1.4.0-1_all.ipk)（[仓库内文件](../downloads/openwrt/luci-app-hawkeye-gateway_1.4.0-1_all.ipk) · `57 KB`）
- **兼容架构**：全架构通用 (`all.ipk`)，支持 `x86_64`、`ARM64 / aarch64`、`ARMv7`、`MIPS`、`MT7621`、`GL.iNet`、`iStoreOS`、`ImmortalWrt` 等各类 OpenWrt 固件。
- **最小依赖**：仅需极简 `python3-light`（零第三方 Python 依赖，不依赖 `logging` / `urllib` / `http.server` 等重型模块）。

---

## 2. 安装步骤（LuCI 网页端，无需敲命令）

1. 下载 [`luci-app-hawkeye-gateway_1.4.0-1_all.ipk`](../downloads/openwrt/luci-app-hawkeye-gateway_1.4.0-1_all.ipk) 到电脑或手机。
2. 登录 OpenWrt / iStoreOS 路由器管理后台：
   - **标准 OpenWrt**：进入 **【系统 (System)】→【软件包 (Software)】** → 点击 **「上传软件包…」** 选择刚下载的 `.ipk` 并安装；
   - **iStoreOS**：进入 **【iStore 商店】→【手动安装】**，拖入 `.ipk` 一键安装。
3. （可选）如果系统提示缺少 `python3-light`，先点击「更新列表」安装 `python3-light`，或通过 SSH 执行：
   ```sh
   opkg update && opkg install python3-light
   opkg install /tmp/luci-app-hawkeye-gateway_1.4.0-1_all.ipk
   ```

---

## 3. 配置与获取 6 位配对码

1. 安装完成后**刷新路由器后台页面**，在左侧菜单找到 **【服务 (Services)】→【鹰眼打印】**。
2. 勾选 **「启用常驻网关」**。
3. 打印机 IP 配置：
   - 网关会自动扫描局域网 `TCP 9100 (RAW)`、`631 (IPP)`、`515 (LPD)` 端口的打印机（也可结合 `/proc/net/arp` 识别局域网设备）；
   - **强烈建议**：在路由器 DHCP 静态地址分配中给打印机固定一个局域网 IP（如 `192.168.1.150`），并在插件页面中填入该 IP 后点击 **「保存并应用」**。
4. 记下页面上显示的 **6 位配对码**（配对码会持久化保存在 `/etc/lasersharp/pairing_code`，路由器重启后永不改变），或直接访问 `http://您的路由器IP:19180` 查看二维码名片。

---

## 4. 外地手机连接使用

1. 打开手机上的 **鹰眼打印 App**（任意 4G/5G 流量或外地 Wi-Fi）。
2. 点击 **【☁️ 远程打印】→ 切换到【🌍 我在外地远程打印】**。
3. 输入路由器页面上的 **6 位配对码**（或扫码）完成绑定，此后在世界任何角落均可一键发送 600/1200 DPI 高清任务回家出纸！

---

## 5. 排障小贴士

- **菜单未出现「鹰眼打印」**：尝试退出 LuCI 重新登录，或 SSH 执行 `rm -rf /tmp/luci-indexcache /tmp/luci-modulecache/* && /etc/init.d/rpcd restart`。
- **查看实时日志**：在 LuCI 插件状态页可直接查看最近运行日志，或 SSH 查看 `/tmp/lasersharp_gateway.log`。
- **在线一键升级（v1.4.0 新增）**：LuCI 插件页与 `:19180` 控制台已内置新版本提醒与一键原子在线升级（CRC32 + SHA-256 校验，升级后永久保留原 6 位配对码），并支持 IPP 631 非 A4 纸张（B5 / Letter / Legal / A5 / A3）与多纸盒/出纸口属性透传。
- **多网段/旁路由场景**：如果 OpenWrt 作为旁路由部署，手动填入打印机的实际局域网 IP 即可稳定转发，不受自动扫描网段限制。
