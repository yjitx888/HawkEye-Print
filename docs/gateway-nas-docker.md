# 🗄️ 群晖 Synology / 飞牛 fnOS / Docker NAS 远程打印网关部署指南

> **内存占用 < 10~30 MB · 100% 永久免费 · 支持 `:19180` 网页一键在线升级 · 365 天 × 24 小时无人值守**  
> 适用系统：**群晖 Synology DSM**、**飞牛私有云 fnOS**、**威联通 QNAP**、**绿联 UGOS**、**极空间**、**TrueNAS**、**Unraid**、**CasaOS** 及任意 Linux 主机。

---

## 1. 下载官方 NAS 网关包

- **下载文件**：[`hawkeye-gateway-nas.zip`](https://github.com/yjitx888/HawkEye-Print/releases/download/v1.13.9/hawkeye-gateway-nas.zip)（[仓库内文件](../downloads/nas-docker/hawkeye-gateway-nas.zip) · `57 KB` · `v1.4.0`）
- **压缩包内容**：
  - `lasersharp_gateway.py`（跨平台零外部依赖远程网关核心）
  - `docker-compose.yml` & `Dockerfile`（Docker Compose 一键部署配置）
  - `start_nas_background.sh` & `stop_nas_background.sh`（免 Docker 后台启停脚本）
  - 中英文详细部署说明文档

---

## 2. 三种部署方式（任选其一）

### 方案 A：群晖 Synology 免 Docker 10 秒部署（最稳最快，推荐！）

群晖 DSM 7.x 原生自带 Python 3，完全无需折腾 Docker 镜像源：

1. 打开群晖 **【File Station（文件管理）】**，将 `hawkeye-gateway-nas.zip` 解压上传到共享文件夹，例如：  
   `/volume1/docker/hawkeye/`
   > 提示：可在 File Station 中右键点击 `lasersharp_gateway.py` →【属性】复制真实「位置」路径。
2. 打开群晖 **【控制面板】→【任务计划】**。
3. 点击 **【新增】→【触发的任务】→【用户定义的脚本】**：
   - **常规设置**：任务名称填 `hawkeye_gateway`，用户账号选 `root`，事件选 `开机`。
   - **任务设置（用户定义的脚本）**：填入以下命令（请将路径替换为您实际上传的目录）：
     ```sh
     nohup python3 /volume1/docker/hawkeye/lasersharp_gateway.py --headless --web-port 19180 >/dev/null 2>&1 &
     ```
4. 点击确定保存，选中刚创建的 `hawkeye_gateway` 任务，点击顶部 **【运行】** 即可！

---

### 方案 B：飞牛私有云 fnOS / 群晖 Container Manager / Unraid（Docker Compose 部署）

1. 在 NAS 文件管理中新建目录（如 `/docker/hawkeye`），将 `hawkeye-gateway-nas.zip` 解压后的全部文件放入该目录。
2. 打开飞牛 fnOS 的 **【Docker】**（群晖为 **【Container Manager】**）→ 切换到 **【Compose / 项目】** → 点击 **【新增项目】**：
   - 项目名称：`hawkeye-print`
   - 路径：选择刚上传的 `/docker/hawkeye` 文件夹（会自动识别内置 `docker-compose.yml`）
   - 勾选「创建项目后立即启动」，点击完成即可自动构建运行！
3. 如果您习惯 SSH 终端操作，也可进入目录后直接执行：
   ```bash
   docker compose up -d
   ```

> **提示**：`docker-compose.yml` 默认使用 `network_mode: host` 以便自动扫描局域网打印机，并将 6 位固定配对码持久化在 `./data` 目录中；您也可以在环境变量 `PRINTER_IP=` 中直接预设打印机固定 IP。

---

### 方案 C：Linux / 威联通 / 飞牛 SSH 免 Docker 一键后台运行

如果您的 NAS 或 Linux 服务器已开启 SSH 且内置 Python 3，解压后执行：

```bash
chmod +x start_nas_background.sh stop_nas_background.sh
./start_nas_background.sh
```

如需停止后台进程，执行 `./stop_nas_background.sh` 即可。

---

## 3. 打开网页后台查看 6 位配对码

部署启动后，在局域网任意电脑或手机浏览器打开：

```text
http://您的NAS局域网IP:19180
```
（例如 `http://192.168.1.100:19180`）

1. 页面会直接展示 **6 位数字配对码** 与配对二维码；
2. 系统会自动发现同一局域网内的打印机；如未自动识别，可在页面底部输入家里打印机的固定局域网 IP（如 `192.168.1.150`）并点击 **【手动保存 IP】**；
3. 在外地用手机 4G/5G 打开 **鹰眼打印 App** → **【☁️ 远程打印】→【🌍 我在外地远程打印】** → 输入该 6 位配对码即可随时高清打印！
