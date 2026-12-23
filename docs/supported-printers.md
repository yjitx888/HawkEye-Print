# 🖨️ 支持打印机品牌机型清单与排障 | Supported Printers & LAN Troubleshooting

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

鹰眼打印 (HawkEye Print) 基于标准局域网打印协议（**TCP 9100 RAW / PJL**、**TCP 631 IPP**、**TCP 515 LPD**）以及 Windows 客户端的 **本机 USB 打印机转发**，广泛兼容市面上绝大多数家用与商用激光、喷墨及多功能一体机，**手机端无需安装厂商专属驱动或强制登录品牌云账号**。

### 1. 重点适配与验证品牌 / 机型
- **Brother 兄弟（激光 & 喷墨深度优化）**：`DCP-L1848W`, `DCP-L2628DW`, `DCP-1618W`, `HL-1218W`, `HL-2240D`, `DCP-B7520DW`, `DCP-B7535DW`, `DCP-B7500D`, `HL-B2080DW`, `HL-B2180DW`, `DCP-B7620DW`, `DCP-L2535DW`, `DCP-L2550DW`, `DCP-L2640DW`, `HL-L2350DW`, `HL-L2375DW`, `MFC-L2710DW`, `DCP-T420W`, `DCP-T425W`, `DCP-T426W`, `DCP-T436W`, `DCP-T520W`, `DCP-T720DW`, `DCP-T820DW`, `MFC-T920DW`, `DCP-J1050DW` 等全系机型。
- **HP 惠普**：LaserJet / Tank / Smart Tank / OfficeJet / DeskJet 网络机型（及通过 Windows 客户端共享的纯 USB 经典机型如 `HP LaserJet 1020 / 1020 Plus / P1007 / P1106`）。
- **Canon 佳能**：PIXMA / MAXIFY / imageCLASS 网络机型（含纯 USB 经典机型 `LBP2900` 经电脑网关共享）。
- **Epson 爱普生**：EcoTank 墨仓式 L 系列 / WorkForce 网络机型。
- **Pantum 奔图 / Lenovo 联想 / Fuji Xerox 富士施乐 / Kyocera 京瓷 / Ricoh 理光 / Xiaomi 小米 / Huawei 华为** 等所有支持标准局域网 IPP (631) 或 RAW JetDirect (9100) 的打印机。

> **纯 USB 老式打印机怎么用？** 将 USB 打印机插在家里的 Windows 电脑上并装好基础驱动，运行纯 Rust [**Windows 客户端 (v2.1.8)**](windows-client.md) 并开启永久免费的「本机作为家中网关」，即可让手机在局域网或 4G/5G 外网远程高清打印！

### 2. 局域网扫描不到打印机？快速排障指南
1. **确认同一局域网**：手机与打印机连接在同一路由器/光猫下（勿连接访客 Wi-Fi 或开启 AP 隔离的频段）。
2. **手动输入打印机 IP（最稳最快）**：在打印机面板打印「网络配置页」或在路由器后台查看其局域网 IP（如 `192.168.1.150`），在 App 或网关后台手动输入即可跳过广播直连。
3. **强烈建议绑定静态 IP**：在路由器「DHCP 静态地址分配 / IP 与 MAC 绑定」中固定打印机 IP，防止重启后失联。
4. **验证端口开放**：确认打印机后台开启了 `RAW Port 9100` 或 `IPP (631)` 端口。
5. **反馈未收录机型**：欢迎在 [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues) 或官方 QQ 群 `740202108` 提交您的型号反馈。

---

<a id="english"></a>
## 🌍 English

**HawkEye Print** communicates over standard LAN protocols (**TCP 9100 RAW / PJL**, **TCP 631 IPP**, **TCP 515 LPD**) and local USB forwarding via our Windows Client—compatible with nearly all home & office laser, inkjet, and multifunction printers **without installing vendor bloatware or cloud accounts**.

### 1. Verified Brands & Models
- **Brother (Laser & Inkjet Optimized)**: `HL-L2350DW`, `HL-L2375DW`, `DCP-L2535DW`, `DCP-L2550DW`, `DCP-L2640DW`, `MFC-L2710DW`, `DCP-B7520DW`, `DCP-B7620DW`, `HL-B2080DW`, `HL-2240D`, `DCP-T420W`, `DCP-T426W`, `DCP-T436W`, `DCP-T520W`, `DCP-T720DW`, `DCP-T820DW`, `MFC-T920DW`, `DCP-J1050DW`, and full Brother network lineup.
- **HP**: LaserJet, Smart Tank, OfficeJet & DeskJet network models (plus legacy USB-only models like `HP LaserJet 1020 / P1007 / P1106` via Windows Home Gateway).
- **Canon**: PIXMA, MAXIFY & imageCLASS network models (plus USB-only `LBP2900` via Windows Home Gateway).
- **Epson**: EcoTank & WorkForce network models.
- **Fuji Xerox / Kyocera / Ricoh / Pantum / Lenovo / Xiaomi / Huawei**: All network printers supporting standard IPP (631) or RAW JetDirect (9100).

> **Have a legacy USB-only printer?** Plug it into a home Windows PC, open our Pure-Rust [**Windows PC Client (v2.1.8)**](windows-client.md#english), and enable the 100% free **Home Gateway** mode to print from anywhere over 4G/5G!

### 2. Quick LAN Discovery Troubleshooting
1. **Same Subnet**: Ensure phone and printer share the same router/VLAN (avoid Guest Wi-Fi or AP Isolation).
2. **Manual Printer IP (Fastest)**: Print a Network Configuration page on the printer or check your router's DHCP list (e.g., `192.168.1.150`), then enter the IP directly in HawkEye Print.
3. **DHCP Static Reservation**: Bind a static IP to your printer's MAC address in your router so it never changes after reboots.
4. **Verify Ports**: Ensure `RAW Port 9100` or `IPP (631)` is enabled in your printer's embedded web settings.
5. **Report Models**: Share model/firmware feedback anytime via [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues) or `support@hawkeyecopy.com`.
