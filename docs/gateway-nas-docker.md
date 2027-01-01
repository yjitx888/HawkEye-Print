# 🗄️ 群晖 / 飞牛 / Docker NAS 网关指南 | Synology, FnOS & Docker NAS Gateway Guide (`v1.5.6`)

> [简体中文](#中文版) | [English](#english)

---

<a id="中文版"></a>
## 🇨🇳 简体中文

> **内存占用 < 10≈30 MB · 100% 永久免费 · 支持 `:19180` 网页一键在线升级 · 365 天 × 24 小时无人值守**  
> 适用系统：**群晖 Synology DSM**、**飞牛私有云 fnOS**、**威联通 QNAP**、**绿联 UGOS**、**极空间**、**TrueNAS**、**Unraid**、**CasaOS** 及任意 Linux 主机。

### 1. 下载官方 NAS 网关包
- **下载文件**：[`hawkeye-gateway-nas.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-gateway-nas.zip)（[仓库内文件](../downloads/nas-docker/hawkeye-gateway-nas.zip) · `102 KB` · `v1.4.8`）
- **内含文件**：`lasersharp_gateway.py`、`docker-compose.yml`、`Dockerfile`、`start_nas_background.sh` / `stop_nas_background.sh` 及中英部署说明。

### 2. 三种部署方式（任选其一）
- **方案 A · 群晖免 Docker 10 秒部署（推荐）**：解压至 `/volume1/docker/hawkeye/` →【控制面板】→【任务计划】→ 新增 `root` 开机触发用户定义脚本并立即运行：
  ```sh
  nohup python3 /volume1/docker/hawkeye/lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
  ```
- **方案 B · 飞牛 fnOS / 群晖 Container Manager / Unraid（Docker Compose）**：解压至 `/docker/hawkeye` → 在 Docker Compose 新建项目指向该目录并启动（或 SSH 执行 `docker compose up -d`），6 位配对码自动持久化于 `./data` 数据卷。
- **方案 C · Linux / QNAP SSH 免 Docker 后台运行**：
  ```bash
  chmod +x start_nas_background.sh stop_nas_background.sh && ./start_nas_background.sh
  ```

### 3. 查看配对码与一键升级
浏览器打开 `http://您的NAS局域网IP:19180` 查看 **6 位配对码** 与二维码，支持手动固定打印机 IP 及 `:19180` 网页端一键在线升级至最新版本。

---

<a id="english"></a>
## 🌍 English

> **< 10–30 MB RAM · 100% Freeware · `:19180` Web Console with 1-Click Auto-Update · 24/7 Unattended Standby**  
> Supports **Synology DSM**, **QNAP**, **TrueNAS**, **Unraid**, **FnOS**, **CasaOS**, and any **Linux / Docker** server.

### 1. Download Official NAS & Docker Package
- **Package**: [`hawkeye-gateway-nas.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.18.1/hawkeye-gateway-nas.zip) ([In-Repo Copy](../downloads/nas-docker/hawkeye-gateway-nas.zip) · `102 KB` · `v1.4.8`)
- **Includes**: `lasersharp_gateway.py` (zero external Python dependencies), `docker-compose.yml`, `Dockerfile`, and `start_nas_background.sh` / `stop_nas_background.sh`.

### 2. Three Deployment Methods
- **Option A · Synology DSM 10-Second No-Docker Setup (Recommended)**: Extract to `/volume1/docker/hawkeye/` → **Control Panel → Task Scheduler → Create → Triggered Task (Boot-up, User: `root`)**:
  ```sh
  nohup python3 /volume1/docker/hawkeye/lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
  ```
- **Option B · Docker Compose (All NAS / Linux)**: Extract to `/docker/hawkeye` → create a Compose project in Container Manager / Docker (or run `docker compose up -d`). Uses `network_mode: host` for automatic LAN printer discovery and persists your 6-digit pairing code in `./data`.
- **Option C · Direct Linux / QNAP SSH Script**:
  ```bash
  chmod +x start_nas_background.sh stop_nas_background.sh && ./start_nas_background.sh
  ```

### 3. Get Your 6-Digit Pairing Code & Auto-Update
Open `http://YOUR_NAS_IP:19180` in any LAN browser to view your **6-digit pairing code** & QR card, bind a static printer IP if desired, and use the built-in 1-click self-updater (`v1.4.8`) whenever new versions release.
