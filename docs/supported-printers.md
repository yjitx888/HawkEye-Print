# 🖨️ 支持打印机品牌机型清单与局域网连接排障

鹰眼打印 (HawkEye Print) 基于标准局域网打印协议（**TCP 9100 RAW / PJL**、**TCP 631 IPP**、**TCP 515 LPD**）以及 Windows 客户端的 **本机 USB 打印机转发**，广泛兼容市面上绝大多数家用与商用激光、喷墨及多功能一体机，**手机端无需安装厂商专属驱动或强制登录品牌云账号**。

---

## 1. 重点适配与验证品牌 / 机型

### 🔷 Brother 兄弟（全系激光 & 喷墨深度优化）
- **兄弟黑白/彩色激光系列**：
  `DCP-L1848W`, `DCP-L2628DW`, `DCP-1618W`, `HL-1218W`, `HL-2240D`, `DCP-B7520DW`, `DCP-B7535DW`, `DCP-B7500D`, `HL-B2080DW`, `HL-B2180DW`, `DCP-B7620DW`, `DCP-L2535DW`, `DCP-L2550DW`, `DCP-L2640DW`, `HL-L2350DW`, `HL-L2375DW`, `MFC-L2710DW` 等全系机型
- **兄弟喷墨连供系列**：
  `DCP-T420W`, `DCP-T425W`, `DCP-T426W`, `DCP-T520W`, `DCP-T720DW`, `DCP-T725DW`, `DCP-T820DW`, `MFC-T920DW`, `DCP-J1050DW` 等全系机型

### 🔷 其他主流网络打印机品牌（支持局域网 IPP 631 / RAW 9100）
- **HP 惠普**：LaserJet / Tank / Smart Tank / OfficeJet / DeskJet 网络机型（含通过 Windows 客户端共享的纯 USB 经典神机如 `HP LaserJet 1020` / `1020 Plus` / `P1007` / `P1106`）
- **Canon 佳能**：PIXMA 腾彩 / MAXIFY / imageCLASS 网络机型（含通过 Windows 客户端共享的纯 USB 机型如 `LBP2900`）
- **Epson 爱普生**：EcoTank 墨仓式 L 系列 / WorkForce 网络机型
- **Pantum 奔图**：M6500 / M6550 / P2500W / BM5100 等无线激光系列
- **Lenovo 联想 / 小新**：M7206W / LJ2206W / 至像系列
- **Fuji Xerox 富士施乐 / Kyocera 京瓷 / Ricoh 理光 / Xiaomi 小米 / Huawei 华为** 等所有支持标准局域网 IPP (631) 或 RAW JetDirect (9100) 的打印机

> **纯 USB 老式打印机怎么用？**  
> 只要将 USB 打印机插在家里的 Windows 电脑上并安装好官方基础驱动，运行纯 Rust [**鹰眼打印 Windows 客户端 (v2.0.9)**](windows-client.md) 并开启永久免费的「本机作为家中网关」，即可让手机在局域网或 4G/5G 外网远程高清打印到这台纯 USB 打印机！

---

## 2. 局域网扫描不到打印机？快速排障指南

1. **确认同一局域网**：手机与打印机需连接在同一个路由器/光猫下（注意不要把手机连到访客 Wi-Fi 或开启了 AP 隔离的频段）。
2. **手动输入打印机 IP（最稳最快）**：
   - 在打印机面板菜单打印一张「网络配置页」，或登录家里路由器后台查看打印机分配到的局域网 IP（如 `192.168.1.150`）；
   - 在鹰眼打印 App 或网关网页后台直接手动输入该 IP 即可跳过广播发现直接建连。
3. **强烈建议绑定静态 IP**：在路由器后台的 **「DHCP 静态地址分配 / IP 与 MAC 绑定」** 中为打印机固定局域网 IP，防止路由器重启后打印机 IP 变动导致失联。
4. **验证端口开放**：绝大多数网络打印机默认开启 `9100`（RAW）或 `631`（IPP）端口；如果打印机管理页曾手动关闭了 `RAW Port 9100` 或 `IPP`，请将其重新开启。
5. **反馈未收录机型**：如遇到特定固件的特殊纸盒/双面/分页兼容性问题，欢迎在 [GitHub Issues](https://github.com/yjitx888/HawkEye-Print/issues) 或官方交流 QQ 群 `740202108` 附上打印机型号反馈！
