# 桌面端同步与分享服务部署

返回 [客户端 README](../README.md)。

## 服务端部署

要发挥落雪全家桶的完整威力，建议在自己的 VPS 或家庭 NAS 服务器上部署 `Sync Server`（用于同步歌单和统计）和 `Share Server`（用于生成单曲试听网页）。以下提供经生产验证的完整部署指南。

### 一、部署 LX Music Sync Server (数据同步服务)

Sync Server 负责桌面端与手机端的歌单、黑名单和 CRDT 听歌统计实时同步。

#### 方式 1：Docker 一键部署 (推荐)

创建 `docker-compose.yml` 文件：

```yaml
version: "3.8"

services:
  lx-music-sync:
    image: lyswhut/lx-music-sync-server:latest
    container_name: lx-music-sync
    restart: unless-stopped
    ports:
      - "9527:9527"
    environment:
      - PORT=9527
      - BIND_IP=0.0.0.0
      - LX_USER_user1=YourStrongSyncPassword123
    volumes:
      - ./data:/server/data
      - ./logs:/server/logs
```

启动容器：

```bash
docker compose up -d
```

> **参数说明**：
> - `LX_USER_<用户名>`：指定用户的连接密钥，例如 `LX_USER_user1=YourStrongSyncPassword123`，客户端连接时填入该密码即可。
> - `PORT`：监听端口，默认为 `9527`。

#### 方式 2：Node.js 源码直接运行

```bash
git clone https://github.com/lyswhut/lx-music-sync-server.git
cd lx-music-sync-server
npm install
npm run build

# 启动服务 (默认端口 9527)
npm start
```

若需持久运行，可使用 PM2 进行进程守护：

```bash
npm install -g pm2
pm2 start dist/index.js --name "lx-sync"
```

#### 配置 Nginx 反向代理与 SSL (必看)

公网部署必须通过 Nginx 配置 HTTPS 与 WebSocket 转发，示例配置如下：

```nginx
server {
    listen 80;
    server_name sync.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name sync.example.com;

    ssl_certificate     /etc/letsencrypt/live/sync.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sync.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:9527;
        proxy_http_version 1.1;
        
        # 核心：必须配置 WebSocket 握手升级，否则客户端实时同步会断连
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 60s;
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

#### 客户端连接步骤

1. 打开桌面端或移动端，进入“设置” -> “同步”；
2. 勾选“启用同步服务”；
3. 服务器地址填入：`https://sync.example.com`（若无域名且局域网调试，填 `http://服务器IP:9527`）；
4. 连接码输入配置的密钥（如 `YourStrongSyncPassword123`）；
5. 点击“连接”，状态变为“已连接”即表示实时多端同步生效。

---

### 二、部署 LX Music Share Server (私有云音乐分享服务)

Share Server 负责接收客户端推送的单曲信息并生成独立的免安装 Web 播放单页。

#### 1. 环境准备与源码安装

```bash
# 1. 准备目录与拉取代码
sudo mkdir -p /opt/lx-music-share
cd /opt/lx-music-share

# 2. 创建 Python 虚拟环境 (建议 Python 3.10+)
python3 -m venv venv
source venv/bin/activate

# 3. 安装后端核心依赖
pip install fastapi uvicorn httpx jinja2 python-multipart
```

在 `/opt/lx-music-share` 目录下放入服务主程序 `server.py` 与静态模板目录 `templates/player.html`。

#### 2. Systemd 守护进程配置

创建服务描述文件 `/etc/systemd/system/lx-music-share.service`：

```ini
[Unit]
Description=LX Music Share Web Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/lx-music-share
ExecStart=/opt/lx-music-share/venv/bin/uvicorn server:app --host 127.0.0.1 --port 8920 --workers 2
Restart=always
RestartSec=5

# 环境变量配置 (请修改为自己的真实域名与目录)
Environment="BASE_URL=https://music.example.com"
Environment="DATA_DIR=/opt/lx-music-share/data"
Environment="DEFAULT_TTL_DAYS=7"
# Environment="SHARE_TOKEN=YourCustomSecurityToken"  # 可选：如果希望限制只有自己能分享，可设置 Token

[Install]
WantedBy=multi-user.target
```

启动并设置开机自启：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lx-music-share
```

#### 3. Nginx 反向代理配置 (关键：Range 206 音频切片直出)

> **极度重要**：iOS Safari、微信内置浏览器与移动端网页播放音频时，强制要求服务端支持 HTTP 206 Partial Content (Range 请求)，否则会导致进度条无法拖动、歌曲无法从中间播放或直接静音。
> 配置中使用 Nginx 直接拦截 `/media/` 静态目录，利用 Nginx 原生性能实现超高速分片直出，极大减少 Python 进程的负载！

```nginx
# 80 端口自动重定向到 HTTPS
server {
    listen 80;
    server_name music.example.com;
    return 301 https://$host$request_uri;
}

# 443 端口：HTTPS 反向代理与媒体切片
server {
    listen 443 ssl http2;
    server_name music.example.com;

    ssl_certificate     /etc/letsencrypt/live/music.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/music.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # 客户端上传歌曲限制 (单曲音频与媒体包最大允许 100M)
    client_max_body_size 100M;

    # 1. 媒体资源直出 (Nginx 原生极速 Range 206 分片响应，适配 iOS Safari、微信与移动端)
    location /media/ {
        alias /opt/lx-music-share/data/media/;
        expires 7d;
        add_header Accept-Ranges bytes;
        add_header Access-Control-Allow-Origin *;
        add_header Cache-Control "public, max-age=604800";
        access_log off;
        error_page 404 = @fastapi;
    }

    location @fastapi {
        proxy_pass http://127.0.0.1:8920;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 2. 动态 API、留言板与单页路由反代到 FastAPI
    location / {
        proxy_pass http://127.0.0.1:8920;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60s;
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }
}
```

检查并重载 Nginx：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### 客户端配置与使用

1. 打开桌面端，点击右上角齿轮进入“设置” -> “基本设置”；
2. 找到“分享方式”，选择“私有分享服务”；
3. “分享服务器地址”输入自己的服务域名，例如：`https://music.example.com`；
4. 若服务端配置了 `SHARE_TOKEN`，在“访问 Token”栏填入，否则留空；
5. 在歌曲列表或正在播放栏右键任意歌曲，点击“分享歌曲”，在弹出的浮窗中选择有效期限（1天、3天、7天、30天或永久），点击“生成分享链接”即可一键复制或在浏览器中打开试听！

---
