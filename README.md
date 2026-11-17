# LX Music Desktop (桌面增强版)

基于 Electron 与 Vue 3 开发的跨平台桌面音乐播放器。本项目为原作者 **lyswhut (落雪无痕)** 开源项目 [lx-music-desktop](https://github.com/lyswhut/lx-music-desktop) 的增强分支 (Fork)，在完整保留原版优秀体验与稳定架构的基础上，深度拓展了多设备听歌统计、跨端 CRDT 数据同步以及私有云单曲 Web 分享单页等核心功能。

---

## 🌟 致敬原作者与开源致谢

本项目首先向原作者 **[lyswhut](https://github.com/lyswhut)** 致以崇高的敬意与感谢！原作者打造的落雪音乐系列以其极简优雅的 UI、轻量高效的架构和完全自由可控的设计，成为了广受喜爱的音乐工具。

- **原作者 GitHub**：[lyswhut](https://github.com/lyswhut)
- **上游官方仓库**：[lx-music-desktop](https://github.com/lyswhut/lx-music-desktop)
- **自定义音源推荐**：[lx-music-source (六音自定义音源)](https://github.com/pdone/lx-music-source)
- **官方使用文档**：[LX Music Document](https://lyswhut.github.io/lx-music-doc/)
- **常见问题解答**：[桌面端 FAQ](https://lyswhut.github.io/lx-music-doc/desktop/faq)

本项目严格遵循开源社区规范与 Apache-2.0 开源协议，所有二次开发改动均公开透明，仅供技术研究、学习与个人交流使用。

---

## 🎧 落雪全家桶 (LX Music Suite) 生态架构

本项目属于“落雪全家桶”协同生态的核心客户端之一。全家桶由“双客户端 + 双服务端”组成，打通了桌面端、移动端与云端自建服务的完整链路：

```text
               ┌───────────────────────────────┐
               │    落雪全家桶 (LX Music Suite)   │
               └───────────────┬───────────────┘
                               │
       ┌───────────────────────┴───────────────────────┐
       ▼                                               ▼
┌──────────────┐                               ┌──────────────┐
│  客户端集群   │                               │  服务端中枢   │
└──────┬───────┘                               └──────┬───────┘
       │                                               │
       ├─► LX Music Desktop (桌面端，本仓库)            ├─► LX Music Sync Server (多端数据同步服务)
       │   - 平台：Windows / macOS / Linux             │   - 协议：WebSocket 双向实时同步
       │   - 特性：大屏听歌统计、多端聚合、私有云分享     │   - 功能：歌单/黑名单同步 + CRDT 听歌统计
       │                                               │
       └─► LX Music Mobile (移动端客户端)               └─► LX Music Share Server (私有云音乐分享服务)
           - 平台：Android (React Native)              │   - 架构：FastAPI + APlayer + Nginx 206
           - 特性：后台播放、设备分桶、便捷分享          │   - 功能：单曲转存、沉浸单页、留言板、TTL 自动清理
```

1. **LX Music Desktop (桌面端客户端)**：
   - 基于 Electron + Vue 3 构建，运行于 Windows、macOS 与 Linux。
   - 内置听歌历史与可视化播放统计，支持按设备分桶的 CRDT 跨端聚合计算。
   - 歌曲操作菜单集成原生私有云分享弹窗，可自主选择有效期限，生成即开即播的专属单页。
2. **LX Music Mobile (移动端客户端)**：
   - 基于 React Native 构建，专注于 Android 生态的高保真播放体验。
   - 与桌面端共享同一套 CRDT 统计与同步逻辑，手机端点歌即时同步至云端。
   - 原生支持一键推送到私有分享服务，适配微信内置浏览器和手机系统分享。
3. **LX Music Sync Server (多端数据同步服务)**：
   - 基于 Node.js 与 WebSocket 开发的高性能同步中枢。
   - 负责实时双向同步用户的歌单、收藏、歌曲列表与 Dislike 黑名单。
   - 本套生态深度扩展了按设备分桶的状态型 CRDT 听歌统计数据结构，多端并发写入永不丢数。
4. **LX Music Share Server (私有云音乐分享服务)**：
   - 基于 Python FastAPI + APlayer 打造的免登录极简单页分享系统。
   - 客户端点击“分享歌曲”后，服务端全自动异步流式转存音频、专辑封面和 LRC 歌词。
   - 网页单页适配 220px 沉浸多行歌词视窗、MediaSession 系统通知栏控制、微信浮窗指引以及免登录听友互动留言板。
   - 支持设置 1天、3天、7天、30天或永久有效（TTL），后台守护协程定时自动销毁过期文件，释放云服务器磁盘。

---

## 🛠️ 落雪服务端保姆级部署教程

同步服务和可选的私有云分享服务独立部署。Docker、Node、systemd、Nginx 和客户端连接步骤见 [服务端部署指南](docs/SERVER-SETUP.md)。

### 一、部署 LX Music Sync Server (数据同步服务)

[展开步骤](docs/SERVER-SETUP.md#一部署-lx-music-sync-server-数据同步服务)。

#### 方式 1：Docker 一键部署 (推荐)

[展开步骤](docs/SERVER-SETUP.md#方式-1docker-一键部署-推荐)。

#### 方式 2：Node.js 源码直接运行

[展开步骤](docs/SERVER-SETUP.md#方式-2nodejs-源码直接运行)。

#### 配置 Nginx 反向代理与 SSL (必看)

[展开步骤](docs/SERVER-SETUP.md#配置-nginx-反向代理与-ssl-必看)。

#### 客户端连接步骤

[展开步骤](docs/SERVER-SETUP.md#客户端连接步骤)。

### 二、部署 LX Music Share Server (私有云音乐分享服务)

[展开步骤](docs/SERVER-SETUP.md#二部署-lx-music-share-server-私有云音乐分享服务)。

#### 1. 环境准备与源码安装

[展开步骤](docs/SERVER-SETUP.md#1-环境准备与源码安装)。

#### 2. Systemd 守护进程配置

[展开步骤](docs/SERVER-SETUP.md#2-systemd-守护进程配置)。

#### 3. Nginx 反向代理配置 (关键：Range 206 音频切片直出)

[展开步骤](docs/SERVER-SETUP.md#3-nginx-反向代理配置-关键range-206-音频切片直出)。

#### 客户端配置与使用

[展开步骤](docs/SERVER-SETUP.md#客户端配置与使用)。

## 💻 桌面端本地开发与构建

### 运行环境
- Node.js 22+
- npm 8.5.2+
- Git

### 安装依赖与启动调试

```bash
# 推荐使用 clean install 保证依赖树绝对一致
npm ci

# 启动本地开发热重载模式 (Electron + Vite)
npm run dev
```

### 代码质量门禁检查

在提交代码前，请确保通过以下静态检查：

```bash
# 代码风格校验
npm run lint

# 主进程与渲染进程 TypeScript 编译检查
npx tsc -p src/main/tsconfig.json --noEmit
npx tsc -p src/renderer/tsconfig.json --noEmit
```

### 打包客户端安装包

```bash
# 构建 Windows 平台便携包与安装程序
npm run pack:win

# 构建 Linux 平台安装包 (AppImage / deb)
npm run pack:linux

# 构建 macOS 平台安装包 (dmg / zip)
npm run pack:mac
```

---

## 📂 用户数据与安全规范

各操作系统默认数据目录如下：
- **Windows**: `%APPDATA%/lx-music-desktop`（若程序所在根目录存在名为 `portable` 的空文件夹，则会自动切换为便携绿色模式）
- **Linux**: `$XDG_CONFIG_HOME/lx-music-desktop` 或 `~/.config/lx-music-desktop`
- **macOS**: `~/Library/Application Support/lx-music-desktop`

> **安全提示**：个人配置文件、本地歌单数据库、自定义音源脚本、Cookie 以及多端同步连接码属于个人敏感凭据，严禁将其提交至公共 Git 仓库中。

---

## 📄 许可协议与免责声明

1. 本项目基于 [Apache License 2.0](LICENSE) 协议开源。
2. 本项目不提供、不储存任何受版权保护的音频或媒体资源。播放与分享功能所用音频直链均由用户本地配置的自定义规则或接口解析生成，内容的合法性与版权归属由相应原始来源及使用者自行承担，请自觉尊重版权并支持正版音乐。
3. 本项目为开源爱好者技术研究、架构演进与个人学习产物，严禁用于任何商业牟利、广告推广或违法违规场景。使用本项目即表示您已阅读并完全同意上述声明与上游软件条款。
