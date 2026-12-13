# OpenUU 香港 / 自建跨网寻址与打洞中继部署指南

OpenUU 内置 **五层自动兜底架构**：
1. **同局域网 mDNS 直连**（`< 2ms`）
2. **国内原生公网 IPv6 端到端直连**（`10 ~ 35ms`，零服务器带宽消耗）
3. **IPv4 STUN / UDP 打洞 P2P 直连**（`15 ~ 45ms`，零中继流量）
4. **自建香港 `iroh-relay` HTTPS/WSS 443 专属中继兜底**（穿透移动对称型 NAT4 / 企业防火墙，`25 ~ 50ms`）
5. **`iroh` 全球公共中继 (`n0`) 终极保底**（未部署自建服务器前开箱即用）

---

## 3 分钟在香港云服务器一键部署

推荐规格：**1 核 1G 内存** 轻量香港云服务器（如阿里云香港 / 腾讯云香港轻量 30M~200M 峰值，无需 ICP 备案）。

### 1. 准备域名与防火墙
- 将两个子域名（如 `coord.yourdomain.com` 与 `relay.yourdomain.com`）A 记录解析到香港服务器公网 IP。
- 在云安全组放行端口：
  - **TCP `80`, `443`**（HTTPS 寻址 + WebSocket 穿透中继，抗运营商 UDP 封锁）
  - **UDP `443`, `3478`, `7842`**（STUN / QUIC 公网地址探测辅助打洞）

### 2. 启动服务
在香港服务器上克隆仓库并执行：

```bash
cd deploy
export OPENUU_COORD_DOMAIN=coord.yourdomain.com
export OPENUU_RELAY_DOMAIN=relay.yourdomain.com
docker compose up -d --build
```

验证健康状态：
```bash
curl https://coord.yourdomain.com/health
# 返回: {"registered_devices":0,"service":"openuu-coord","status":"ok"}
```

### 3. 在两台 Mac 的 OpenUU 中填入地址
打开 **OpenUU -> 设置与日志 -> 跨网穿透与自建中继**：
- **9位设备码寻址服务 (Coord URL)**：`https://coord.yourdomain.com`
- **自建打洞/中继服务器 (Relay URL)**：`https://relay.yourdomain.com`
- 保持勾选 **「保留全球公共节点作为终极兜底」**

保存后，被控端（Host）启动即自动注册本机 **9 位数字设备码**；控制端（Client）只需输入这 9 位设备码 + 首次配对口令即可秒连，后续在「已信任设备」列表点击即可免密一键重连。

---

## 手动构建协调服务镜像并自行反代（无 Caddy）

上游只提供了中继容器镜像（`n0computer/iroh-relay`），协调服务 `openuu-coord` 需要自己构建。本 fork 增加了 GitHub Actions 手动工作流，可把协调服务镜像（`linux/amd64` + `linux/arm64`）同时推送到 GHCR 和 Docker Hub。

### 1. 配置 Docker Hub 凭据（只需一次）

在仓库 **Settings → Secrets and variables → Actions** 中添加：

- **Variables**：`DOCKERHUB_USERNAME` = 你的 Docker Hub 用户名（用作镜像命名空间）
- **Secrets**：`DOCKERHUB_TOKEN` = Docker Hub 的 Access Token（在 Docker Hub 账号设置中创建，权限选 **Read & Write**）

GHCR 使用工作流内置的 `GITHUB_TOKEN` 登录，无需额外配置。首次推送后如果 GHCR 包是私有的，在 GitHub 个人主页 **Packages → openuu-coord → Package settings** 里把可见性改成 Public，服务器才能免登录拉取。

### 2. 手动触发构建

在仓库 **Actions → 手动构建协调服务镜像 → Run workflow**：

- **镜像版本标签**留空时使用 `VERSION` 文件，如 `v0.11.0`；也可以填自定义标签
- 默认同时推送 `latest` 标签

推送结果：

- `ghcr.io/birdxs/openuu-coord:<标签>`
- `docker.io/<你的DockerHub用户名>/openuu-coord:<标签>`

### 3. 部署两个容器（自行处理反代）

```bash
cd deploy
docker compose -f docker-compose.no-caddy.yml up -d
curl http://127.0.0.1:8787/health
```

想改用 Docker Hub 镜像时：

```bash
OPENUU_COORD_IMAGE=docker.io/<你的DockerHub用户名>/openuu-coord:latest \
  docker compose -f docker-compose.no-caddy.yml up -d
```

然后在你自己的 Nginx / OpenResty 等反代中配置：

- `coord.yourdomain.com` → `http://127.0.0.1:8787`
- `relay.yourdomain.com` → `http://127.0.0.1:3340`（必须开启 WebSocket 升级）

8787 / 3340 只绑定宿主机回环地址，不直接暴露公网；防火墙只需放行反代的 TCP 80/443，以及中继的 UDP 3478、7842。客户端里填的 Coord URL / Relay URL 与上面 Caddy 方案相同，均为 `https://` 域名。
