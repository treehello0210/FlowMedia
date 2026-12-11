<div align="center">
  <img src="https://www.flowmedia.wiki/brand/flowmedia-wordmark.png" alt="FlowMedia" width="360">
  <p>面向私人媒体库的自托管多云媒体管理与自动化平台</p>
  <p>
    <a href="https://www.flowmedia.wiki">官方 Wiki</a> ·
    <a href="https://www.flowmedia.wiki/app">FlowMedia App</a> ·
    <a href="https://hub.docker.com/r/treehello/flowmedia">Docker Hub</a> ·
    <a href="https://t.me/nas_player">Telegram 群组</a>
  </p>
</div>

# FlowMedia

FlowMedia 是一套通过 Docker 部署的自托管多云媒体中枢，用于统一整理网盘和本地挂载目录中的电影、剧集、音乐、有声书、电子书与漫画，并提供内置五大媒体库、标准协议服务、资源搜索订阅、通知交互与日常运维能力。`App_FlowMedia` 覆盖 iOS、iPadOS、Apple TV、macOS、HarmonyOS、Android 与 Windows 全平台并统一连接 FlowMedia 内置媒体服务器；容器仍可按需集成 Emby、Navidrome 和 Audiobookshelf。

> 本仓库仅用于发布 FlowMedia 的项目说明、部署指引与客户端安装包发布记录，不包含核心业务源码、构建材料或运行凭据。FlowMedia 只提供自动化管理能力，不提供、不存储、不索引、不分发任何媒体资源。

## 功能特性

### 多云统一管理与个人网盘

- 支持 **115 网盘、123 云盘、阿里云盘、天翼云盘、光鸭云盘、迅雷云盘** 六家网盘。
- 提供账号认证（按网盘支持扫码、Cookie、Token 或账密）、原生目录浏览、分享资源识别、同盘转存、部分网盘离线下载提交、请求间隔限流与**云盘风控检测/定时巡检**。
- 115 页面使用扫码登录 Cookie 维持播放取链和既有 `115open` STRM 的目录引用；归档刮削与链接同步统一使用本地或 CloudDrive2 挂载目录，不再提供 115 原生 API 任务。
- **企业版内置用户「个人网盘」**：管理员可按内置用户单独开启个人网盘权限；用户在 App 内配置个人 123 云盘、115 网盘或天翼云盘后，观看对应网盘资源时先转存至个人网盘再 302 跳转播放，失败直接提示原因而不回退管理员网盘。
- **管理员 App 直接链接转存**：支持在 App 内提交分享链接或离线链接并幂等转存至已绑定 CloudDrive2 目录，实时查看转存进度与历史。

### 五类媒体自动整理与刮削

所有五类媒体均各自维护独立的规则、任务、**统一任务队列（并发控制、任务级取消与重试）**、归档历史、实时/Webhook/Cron 监控、失败隔离与单条重新刮削，互不干扰：

- **电影与剧集**：基于 TMDB 刮削目录、文件名、NFO 与封面；支持二级分类规则导入导出、**识别与命名规则**（替换/集数偏移/捕获组/在线测试）、**权重洗版**、**AI 辅助刮削**（兼容 OpenAI Chat Completions 接口）、**缺集查询**与**元数据补齐/定时刷新**。
- **音乐**：支持 **MusicBrainz、TheAudioDB、QQ 音乐、网易云音乐、酷狗音乐** 5 家来源（可自定义回退顺序），补全标签、专辑封面与外置/内嵌 LRC 歌词。
- **有声书**：支持 **Google Books、Open Library、Apple Books（iTunes）** 来源，补全书籍信息与旁车文件。
- **电子书**：支持 `.epub`、`.pdf`、`.txt`，结合本地元数据与 Google Books、Open Library、Amazon、豆瓣、Kobo 等多源补全书目与封面。
- **漫画**：支持 `.cbz`、`.zip`、`.cbr`、`.rar`、`.pdf`，结合本地元数据与 Bangumi、MangaUpdates、AniList、MangaDex 等来源补全卷册信息与封面。

### 内置五大媒体库、标准协议与全平台客户端

FlowMedia 内置完整媒体服务器，无需配置 Emby/Navidrome/Audiobookshelf 即可由 Web 端与多平台 `App_FlowMedia` 直接连接使用：

- **内置视频媒体库**：支持命名媒体库、目录扫描、电影与剧集/分集/多版本索引、NFO 简介/演员/封面、相似推荐、媒体信息探测（ffprobe）、外挂字幕、带资源票据的本地 Range 与外部 302 播放、观影历史/热力图与收藏/待看管理。删除媒体库仅移除配置与索引，不删除实际媒体文件。
- **内置音乐库、OpenSubsonic 与音乐电台**：支持音乐库目录管理与扫描、专辑/歌手/歌曲/歌单/收藏管理、歌词与元数据编辑、Web 全局播放器；对外提供 **Subsonic / OpenSubsonic 兼容接口**（`/rest`），并为管理员提供公共目录**音乐电台**。
- **内置有声书库与客户端协议**：支持书库目录管理与扫描、系列/作者浏览、章节/书签/续听进度与 Web 播放器，并提供独立客户端协议接口。
- **内置电子书与漫画库、Web 阅读器与 OPDS**：支持在 Web 端或 App 的电子书/漫画页面原地建库与扫描（不移动或修改书籍，支持更名、启停、删库保留原文件与个人进度）；内置 **Web 电子书/漫画阅读器**，并开放 **OPDS 1.2 + OPDS-PSE** 协议供第三方阅读器挂载。
- **全平台原生客户端（`App_FlowMedia`）**：
  - 覆盖 **iPhone / iPad（iOS / iPadOS 17+）、Apple TV（tvOS 17+）、Mac（macOS 14+）、HarmonyOS（5.0+）、Android（8.0+）与 Windows（Windows 10/11）**。
  - 统一连接 FlowMedia 内置媒体服务器；支持多服务器连接管理（左滑提供「编辑」「复制」「删除」）、2FA 登录、跨客户端偏好自动同步、内置用户专属「最近入库」首页（仅获授权单一媒体类型时直入内容并隐藏底部二级切换栏），以及管理员资源搜索/订阅/转存/容器/下载器/云服务器/终端运维。
  - 各平台安装包下载指引见 [FlowMedia App 下载与安装](https://www.flowmedia.wiki/app#app-download) 与本仓库 [Releases](https://github.com/treehello0210/FlowMedia/releases/latest)。

### 链接同步、STRM 维护与第三方媒体服务集成

- 为电影、剧集和有声书生成 STRM（视频同时支持软链接模式），为音乐生成软链接并同步外置/内嵌歌词，均支持任务队列与历史追溯。
- **STRM 巡检与维护**：支持对视频与有声书 STRM 执行手动/Cron 定时巡检、查看有效/失效报告并勾选一键修复。
- **多实例服务集成**：统一管理 **Emby、Navidrome、Audiobookshelf、qBittorrent、Transmission、CloudDrive2**，同一类型支持多实例，每个媒体服务实例拥有独立连接配置、播放地址设置与反向代理端口（支持通过 Docker Socket 自动同步容器端口映射）。
- **Emby 深度管理**：支持静态/动态滚动封面生成（自定义背景色、字体、字号与译名）、Emby 插件管理、计划任务管理，以及 Webhook 观看事件采集、观影统计分析与**观影排行海报生成**。
- **六家网盘外部 302 硬契约**：视频 STRM 成功时强制返回经安全校验的外部 HTTPS 302 地址，视频正文不经过 FlowMedia 或 CloudDrive2；无法裸连时失败关闭。实际效果取决于账号权益、网络出口、播放器和网盘风控策略。

### 聚合搜索、PT 站点、下载器与订阅

- **四源聚合搜索**：统一整合 **PT 站点、颠影、聚影、Telegram 公开频道** 四类来源，支持自定义来源优先级、质量优先/来源优先策略、质量方案与一键提交下载或转存。
- **PT 站点与内置 CookieCloud**：支持多站点并发搜索、账号上传/下载/魔力/分享率定时刷新、定时与手动**自动签到**、**站点收件箱定时监听**、内置浏览器仿真，以及容器内置 **CookieCloud** 同步服务。
- **下载器管理**：统一查看多实例 **qBittorrent / Transmission** 种子队列、启停/删除、目录路径映射，以及后台持续采集的**累计流量与实时速度历史曲线**。
- **多源发现与双订阅日历**：视频支持 **TMDB、豆瓣、Bangumi、AniList** 热门与搜索订阅；音乐支持 5 大音乐源发现与订阅；提供电影剧集与音乐双订阅日历。

### 四渠道通知与双向交互

- 支持 **企业微信、Telegram、飞书（自建应用机器人）、QQ（官方机器人）** 四个通知渠道。
- 支持**通知时段规则**（日期/星期/时间窗口免打扰）、**自定义通知模板与预览**，以及 **24 类业务事件独立开关**（涵盖资源下载、订阅、五类归档与重整、三类链接同步、站点签到、站点收件箱、颠影/聚影签到与云服务器到期提醒）。
- 支持在四个聊天渠道内向机器人发送资源名交互检索分页下载，或直接发送网盘分享链接/离线链接触发自动转存与回执。

### 授权版本、账号安全与用户管理

- 个人版售价 **149 元**，企业版售价 **299 元**。容器按激活授权码自动识别版本，两种版本均遵循一机一容器一码规则。
- **账号安全与安装向导**：支持头像上传、修改密码自动轮换 JWT 密钥、**TOTP 二次验证（2FA）**，以及全新部署登录后的**首次安装向导**。
- **企业版「用户管理」**包含「内置用户管理」和「Emby 用户管理」两个标签页（个人版为「媒体用户管理」，提供 Emby 用户管理全部能力）：
  - **内置用户管理（企业版）**：支持账号增删改、启停、改密与备注；支持**直接按媒体库授权**（视频/音乐/有声书按库或全库，电子书/漫画按整类）与**用户分组/权益有效期**（按天/永久及等级回退）；支持开启**个人网盘**与查看**正在播放/播放历史**。内置用户仅能登录 App，不可登录 Web 管理后台；停用账号、撤权或重置密码后立即按最新权限校验。
  - **Emby 用户管理（个人版 / 企业版）**：支持创建与绑定远端用户、分组与有效期权益、**观看保号策略**，以及正在播放、设备管理与播放历史监控。

### 存储缓存、系统运维与界面个性化

- **可视化存储配置**：除环境变量外，可在 Web 后台「核心配置 → 存储配置」图形化配置与测试 **PostgreSQL 数据库**及 **Redis 播放缓存**；配套**全局数据源缓存管理**与受限宿主机 bind 挂载目录的**文件管理**。
- **Docker 与云服务器运维**：支持 Compose 项目管理、容器管理（概览、实时与历史性能图表、日志、**WebSocket 交互终端**、定时自动重启）、镜像更新检查与容器自重建更新；支持外部 Linux SSH 云服务器资源监控历史图表、**WebSocket SSH 网页终端**与**到期提醒**。
- **仪表盘与个性化**：支持 24 张可拖拽编排的仪表盘卡片、系统日志与问题反馈；内置 **6 套功能主题**（标准/影院玻璃/亮色/暗色/透明玻璃/雾蓝）、多源动态壁纸轮换（内置/TMDB/Bing/媒体库/本地/自定义 API）、支持免登录开关的独立导航桌面、自定义侧栏菜单与顶栏功能搜索，以及 **100 款内置互动桌宠**。

## FlowMedia App 客户端下载

Apple 全平台通过官方 TestFlight 公开链接安装；Android、Windows 与 HarmonyOS 安装包通过本仓库 Releases 分发（与 [官网 App 下载页](https://www.flowmedia.wiki/app#app-download) 地址一致）：

| 平台 | 系统要求 | 下载方式 / 直链 |
| --- | --- | --- |
| iPhone / iPad | iOS / iPadOS 17+ | [Apple TestFlight 加入测试](https://testflight.apple.com/join/kSZ4zdwM)（请使用 Safari 打开） |
| Apple TV | tvOS 17+ | [Apple TestFlight 加入测试](https://testflight.apple.com/join/kSZ4zdwM)（先在同 Apple ID 手机/Mac 接受邀请） |
| Mac | macOS 14+（Apple Silicon / Intel） | [Apple TestFlight 加入测试](https://testflight.apple.com/join/kSZ4zdwM) |
| Android | Android 8.0（API 26）及以上 | [FlowMedia-Android.apk](https://github.com/treehello0210/FlowMedia/releases/latest/download/FlowMedia-Android.apk) |
| Windows | Windows 10（2004+）/ Windows 11 x64 | [FlowMedia-Windows-x64.exe](https://github.com/treehello0210/FlowMedia/releases/latest/download/FlowMedia-Windows-x64.exe) |
| HarmonyOS | HarmonyOS 5.0（API 12）及以上 | [FlowMedia-HarmonyOS.hap](https://github.com/treehello0210/FlowMedia/releases/latest/download/FlowMedia-HarmonyOS.hap)（待签名包补传，详见 [Releases](https://github.com/treehello0210/FlowMedia/releases/latest)） |

- 全部安装包与发布记录：[GitHub Releases](https://github.com/treehello0210/FlowMedia/releases/latest)
- 客户端连接步骤与功能说明：[FlowMedia App 使用说明](https://www.flowmedia.wiki/wiki/app)

## 部署要求

| 项目 | 建议 |
| --- | --- |
| 操作系统 | Linux；支持 Ubuntu、Debian、群晖、飞牛、Unraid 等 Docker 环境（提供 AMD64 与 ARM64 镜像） |
| Docker | Docker 24.0 或更高版本 |
| Compose | Docker Compose v2 |
| 资源 | 建议至少 2 核 CPU、8 GB 内存 |
| 存储 | 配置目录建议预留 5 GB 以上，并单独备份 |
| 网络 | 需能访问 Docker Hub；TMDB、Telegram 等服务按所在网络环境配置代理 |
| 授权 | 有效的 `LICENSE_KEY`，一机一容器一码 |

## Docker Compose 部署

### 1. 准备目录

以下以 `/volume1` 为存储根目录，请按自己的系统修改：

```bash
mkdir -p /volume1/docker/flowmedia/config \
  /volume1/docker/flowmedia/plugins \
  /volume1/docker/flowmedia/cover \
  /volume1/docker/flowmedia/favicon \
  /volume1/docker/flowmedia/images \
  /volume1/media \
  /volume1/music \
  /volume1/audiobooks \
  /volume1/CloudNAS
```

### 2. 创建 `docker-compose.yml`

```yaml
services:
  flowmedia:
    # AMD64 使用 treehello/flowmedia:latest；ARM64 使用 treehello/flowmedia-arm64:latest
    image: treehello/flowmedia:latest
    container_name: flowmedia
    restart: always
    ports:
      - "6688:6688"
      - "6689:6689"
      - "6699:6699"
      - "7799:7799"
    volumes:
      - /volume1/docker/flowmedia/config:/app/config
      - /volume1/docker/flowmedia/plugins:/plugins
      - /volume1/docker/flowmedia/cover:/cover
      - /volume1/docker/flowmedia/favicon:/favicon
      - /volume1/docker/flowmedia/images:/images
      - /volume1/media:/media
      - /volume1/music:/music
      - /volume1/audiobooks:/audiobooks
      - /volume1/CloudNAS:/CloudNAS:rslave
      # 仅在需要容器管理、SDK 1 插件隔离运行或自动同步反代端口时启用：
      # - /var/run/docker.sock:/var/run/docker.sock
    environment:
      LICENSE_KEY: "请替换为你的授权码"
      DEFAULT_USERNAME: "admin"
      # 留空时首次启动会生成一次性随机密码。
      DEFAULT_PASSWORD: ""
      LOG_LEVEL: "INFO"
      TZ: "Asia/Shanghai"
      PUID: "0"
      PGID: "0"
      EMBY_REVERSE_PROXY_PORT: "6689"
      NAVIDROME_REVERSE_PROXY_PORT: "6699"
      AUDIOBOOKSHELF_REVERSE_PROXY_PORT: "7799"
      # 可选：115 网页接口最小请求间隔（秒，默认 2）
      # CLOUD115_OPEN_MIN_REQUEST_INTERVAL: "2"
      # 国内访问 TMDB / Telegram 时按需启用：
      # HTTP_PROXY: "http://192.168.1.10:7890"
      # HTTPS_PROXY: "http://192.168.1.10:7890"
      # ALL_PROXY: "socks5://192.168.1.10:7890"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

部署前至少完成以下调整：

1. 按宿主机 CPU 架构选择 `treehello/flowmedia:latest`（AMD64）或 `treehello/flowmedia-arm64:latest`（ARM64），并将 `LICENSE_KEY` 替换为有效授权码。
2. 将所有 `/volume1/...` 宿主机路径替换为实际路径。
3. 根据目录所有者设置 `PUID` 和 `PGID`；不熟悉权限时可先使用 `0` 验证。
4. 仅在确有需要时挂载 Docker Socket。它具有较高的宿主机 Docker 管理权限。
5. 三个媒体反代端口必须互不冲突。

### 3. 启动服务

在 `docker-compose.yml` 所在目录执行：

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f --tail=200 flowmedia
```

容器稳定运行后，在浏览器访问：

```text
http://服务器IP:6688
```

## 可选 PostgreSQL 与 Redis 播放缓存

### PostgreSQL 数据库

未配置 PostgreSQL 时，FlowMedia 默认使用 `/app/config/flowmedia.db`（SQLite WAL 模式），原有部署无需改动。支持以下两种方式启用 PostgreSQL（环境变量优先级高于页面保存的 `/app/config/storage.json`）：

1. **Web 后台配置**：在「核心配置 → 存储配置」填写连接信息，测试连通并保存后重启容器生效。
2. **环境变量配置**：同时配置以下五项环境变量：
   - `DB_POSTGRESQL_HOST`
   - `DB_POSTGRESQL_PORT`
   - `DB_POSTGRESQL_DATABASE`
   - `DB_POSTGRESQL_USERNAME`
   - `DB_POSTGRESQL_PASSWORD`

只配置其中一部分会在日志中告警并安全回退 SQLite；五项完整但不可达或凭据错误时阻止启动，不会静默回退。密码中的 `@`、`:`、`/` 等字符无需手工 URL 编码。

使用项目提供的 `docker/docker-compose.postgresql.yml` 叠加部署：

```bash
# 先在 docker/.env 写入 DB_POSTGRESQL_PASSWORD（及可选的 DB_POSTGRESQL_DATABASE / DB_POSTGRESQL_USERNAME）
cd docker
docker compose \
  -f docker-compose.yml \
  -f docker-compose.postgresql.yml \
  up -d
```

#### SQLite 自动迁移与内置迁移命令

启用 PostgreSQL 且目标业务表为空时，系统会在开放服务前自动执行一次完整迁移（SQLite WAL checkpoint + 完整性校验 + 按外键顺序分批迁移 + 逐表行数与确定性摘要核验 + 序列校准，保留源 `flowmedia.db` 作为回滚备份）。如需在正式启动前单独执行迁移器，可先停止主容器后运行：

```bash
cd docker
docker compose \
  -f docker-compose.yml \
  -f docker-compose.postgresql.yml \
  run --rm flowmedia migrate-sqlite-to-postgresql
```

### Redis 播放缓存（可选）

默认使用内存缓存保存短时播放取链与文件信息。如需使用 Redis，可在 Web「核心配置 → 存储配置」图形化切换，或通过 `docker/docker-compose.redis.yml` 叠加部署：

```bash
# 先在 docker/.env 写入 REDIS_PASSWORD
cd docker
docker compose \
  -f docker-compose.yml \
  -f docker-compose.redis.yml \
  up -d
```

常用 Redis 环境变量：`PLAYBACK_CACHE_BACKEND=redis`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_DATABASE`、`REDIS_USERNAME`、`REDIS_PASSWORD`、`REDIS_SSL`、`URL_CACHE_TTL`（默认 `600`）、`URL_CACHE_MAX_REUSES`（默认 `5`）、`FILE_INFO_CACHE_TTL`（默认 `7200`）。

## 常用环境变量速查

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LICENSE_KEY` | 必填 | 容器授权码（一机一容器一码） |
| `DEFAULT_USERNAME` / `DEFAULT_PASSWORD` | `admin` / 空 | 初始管理员账号与密码（留空时写入 `.initial_admin_password`） |
| `EMBY_REVERSE_PROXY_PORT` / `NAVIDROME_REVERSE_PROXY_PORT` / `AUDIOBOOKSHELF_REVERSE_PROXY_PORT` | `6689` / `6699` / `7799` | 三类媒体服务主实例默认反代端口 |
| `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` | 空 | 容器访问 TMDB、Telegram 等服务的网络代理 |
| `PLUGIN_DIR` / `PLUGIN_RUNTIME_IMAGE` / `FLOWMEDIA_CONTAINER_ID` | `/plugins` / `python:3.11-slim` / 自动探测 | 插件目录、SDK 1 沙箱镜像与自定义 hostname 时的容器 ID |
| `CLOUD115_OPEN_MIN_REQUEST_INTERVAL` | `2` | 115 网页接口最小请求间隔（秒） |
| `THEAUDIODB_API_KEY` | `123` | 音乐刮削 TheAudioDB API 密钥 |
| `FLOWMEDIA_COMPOSE_HELPER_IMAGE` | `docker:27-cli` | 容器自重建/Compose 辅助镜像 |

## 端口说明

| 默认端口 | 用途 |
| --- | --- |
| `6688` | FlowMedia Web UI、API、内置媒体服务、App 连接、Subsonic / OPDS / CookieCloud |
| `6689` | 默认 Emby 主实例反向代理 |
| `6699` | 默认 Navidrome 主实例反向代理 |
| `7799` | 默认 Audiobookshelf 主实例反向代理 |

新增媒体服务实例时，FlowMedia 会自动分配未占用端口；首次保存、修改端口或删除已映射实例时，如已挂载 Docker Socket 会同步容器端口映射，请同步检查宿主机防火墙放行情况。

## 首次登录

- 用户名默认为 `admin`（可通过 `DEFAULT_USERNAME` 修改）。
- 若未设置 `DEFAULT_PASSWORD`，首次启动会把一次性随机密码写入持久化配置目录：

```bash
cat /volume1/docker/flowmedia/config/.initial_admin_password
```

登录后可按**首次安装向导**完成基础配置，并立即前往「核心配置 → 用户」修改管理员密码（修改后一次性密码文件自动删除）及按需开启 TOTP 二次验证。

## 基本使用流程

1. **配置用户与网络**：修改管理员密码，按需配置网络代理、TMDB 与 AI 辅助刮削服务。
2. **接入网盘或挂载目录**：在「核心配置 → 网盘」完成所需网盘授权，并在宿主机挂载本地或 CloudDrive2 目录。
3. **配置媒体服务与下载器（按需）**：在「核心配置 → 服务配置」按实例配置 Emby、Navidrome、Audiobookshelf、qBittorrent、Transmission、CloudDrive2；若仅使用 `App_FlowMedia` 连接 FlowMedia 内置媒体库，则无需配置外部 Emby/Navidrome/Audiobookshelf。
4. **建立归档与刮削任务**：先用小样本验证五类媒体的归档规则、命名模板、封面与元数据效果。
5. **建立内置媒体库或链接同步任务**：
   - 使用 `App_FlowMedia` 或 Web 播放器/阅读器时，直接在对应媒体库页添加容器已绑定挂载的目录并扫描即可。
   - 使用第三方播放器（Emby、SenPlayer、Infuse、VidHub、网易爆米花、飞牛影视、极空间极影视等）时，创建链接同步任务输出 STRM 或软链接。
6. **扫描并验证播放**：确认扫描完成并执行真实起播、拖动与续播验证。

> **路径一致性要求**：FlowMedia 与消费软链接/STRM 的媒体服务器必须把同一宿主机目录映射为**相同的容器绝对路径**（例如同为 `/CloudNAS`，媒体服务器可只读挂载 `/volume1/CloudNAS:/CloudNAS:ro,rslave`）；改为相对软链接无法替代同路径挂载。

### STRM / 软链接播放地址与 302 机制

- 在 Emby / Audiobookshelf 服务实例配置中可显式填写 **「STRM 播放地址」**（Navidrome 为 **「软链接播放地址」**），例如 `http://NAS地址:6689` 或反代后的 `https://你的域名/emby`。
- 生成 STRM 时优先使用该实例显式填写的播放地址；留空时自动取该实例「服务器地址」的协议、主机名与当前反向代理端口组合生成绝对 URL（格式如 `http(s)://<播放地址>/fm-strm/v1/<cloud>/<base64url-id>/<HMAC>/<编码后的媒体文件名>`）。
- 同一份视频 STRM 可供 Emby、SenPlayer、Infuse、VidHub、网易爆米花、飞牛影视和极空间极影视读取；无法取得可信绝对播放地址或实例缺失时任务失败关闭，不写入相对路径。
- 六家网盘的视频 STRM 统一遵循外部 HTTPS 302 硬契约：FlowMedia 仅完成鉴权与官方取链并返回 `302 Location`，播放器直连网盘 CDN，不经 FlowMedia 或 CloudDrive2 转发视频正文；阿里云盘优先经 CloudDrive2 的阿里云盘 Open 只读控制面匹配原生 `file_id` 获取官方直链并进行单字节 Range 校验，不以 HLS 清单替代原文件。
- 从旧版升级时，历史 115 原生 API 归档/同步任务保留为只读退役记录并关闭调度；未收口事务目录会原子归档为 `cloud115_open_archive_sagas.retired-*` 只读审计副本，不自动删改远端文件。

更完整的配置步骤请阅读[官方 Wiki](https://www.flowmedia.wiki/wiki/)：

- [快速开始](https://www.flowmedia.wiki/wiki/quick-start) · [安装部署](https://www.flowmedia.wiki/wiki/install)
- [网盘接入](https://www.flowmedia.wiki/wiki/cloud-drives) · [归档刮削](https://www.flowmedia.wiki/wiki/archive)
- [链接同步](https://www.flowmedia.wiki/wiki/link-sync) · [反代与直连](https://www.flowmedia.wiki/wiki/reverse-proxy)
- [内置视频库](https://www.flowmedia.wiki/wiki/native-video) · [电子书与漫画](https://www.flowmedia.wiki/wiki/books)
- [用户管理](https://www.flowmedia.wiki/wiki/media-users) · [App 使用说明](https://www.flowmedia.wiki/wiki/app)
- [常见问题](https://www.flowmedia.wiki/wiki/faq)

## 更新与备份

升级前请先停止 FlowMedia 并备份 `/app/config` 对应的宿主机目录：

```bash
docker compose stop flowmedia
mkdir -p /volume1/backup
cp -a /volume1/docker/flowmedia/config \
  "/volume1/backup/flowmedia-config-$(date +%Y%m%d-%H%M%S)"

docker compose pull flowmedia
docker compose up -d flowmedia
docker compose logs -f --tail=200 flowmedia
```

`/app/config` 保存数据库、任务、历史和运行设置，切勿在升级或排障时删除。启用 PostgreSQL 后，升级前还需通过 `pg_dump` 或数据库卷快照备份 PostgreSQL 数据。

## 常见排查

| 现象 | 优先检查 |
| --- | --- |
| 页面无法打开 | `docker compose ps`、FlowMedia 日志、`6688` 端口和防火墙 |
| 容器反复重启 | 授权码、配置目录权限、端口冲突和启动日志 |
| 看不到媒体目录 | 宿主机路径是否存在、卷映射是否正确、`PUID`/`PGID` 是否有权限 |
| CloudDrive2 挂载不刷新 | FUSE 与挂载传播参数（`rslave` / `rshared`）是否匹配当前系统 |
| TMDB 或 Telegram 不可用 | 容器代理配置与实际网络出口 |
| 媒体服务扫描不到文件 | 两个容器中的目录绝对路径是否完全一致 |
| STRM 能索引但无法播放 | 检查实例「STRM 播放地址」是否为终端可达的完整 IP/域名与已放行反代端口、修改后是否已全量重建 STRM，以及网盘账号状态、播放器 UA 与风控限制 |
| 115/115open 首跳 302 但 CDN 返回 403 | 确认播放器在首跳和 CDN 次跳保持同一 User-Agent，并使用实际播放器验证 HEAD、Range 与 seek |
| 阿里视频返回 502 | 当前资源未取得可由播放器裸连的安全外部 HTTPS 地址，私有链路不会回退 FlowMedia 中继 |
| 容器管理不可用 | 是否按需挂载 `/var/run/docker.sock` 及容器运行权限 |

## 插件管理与插件市场

「插件管理」支持「已安装」与「插件市场」双标签，默认连接公开插件仓库 `treehello0210/FlowMedia-Plugins`（固定使用 `main` 分支）。支持从市场按版本安装、更新、回滚、启停与配置；也支持上传符合规范的 ZIP 自动发起 GitHub Pull Request 经审核后上架（GitHub Token 按用户及仓库加密保存）。

### SDK 1 与 SDK 2 双模式

- **SDK 1（独立隔离沙箱）**：`permissions: []`，在非 root、只读、禁网、受限 CPU/内存/PID 的独立 Docker 沙箱容器内运行；仅挂载自身代码与数据，支持配置表单、持久化数据、手动/启用事件与 Cron 调度。宿主机可预拉 `python:3.11-slim`（或通过 `PLUGIN_RUNTIME_IMAGE` 指定镜像），未预拉时会自动回退复用主容器本地镜像；自定义容器 hostname 时支持自动探测或通过 `FLOWMEDIA_CONTAINER_ID` 指定。
- **SDK 2（宿主托管受控能力）**：无需独立沙箱镜像，由主程序按显式权限白名单托管调度与专用界面。官方公开插件市场当前提供 5 款 SDK 2 插件：
  - **网络代理监控**（`network_proxy_monitor`）：Clash / Mihomo / v2rayA 监控、延迟探测、故障切换、节点优选与域名规则管理。
  - **蜂巢论坛签到**（`fengchao_signin`）：自动签到、数据同步、Webhook 通知与签到日历。
  - **药丸论坛签到**（`yaowan_signin`）：自动签到、Cookie 刷新与状态核验。
  - **自动辅种**（`auto_reseed`）：跨站 PT 自动辅种、拆包匹配、分片校验与人工审核。
  - **自动转种**（`auto_transfer`）：qBittorrent / Transmission 间做种迁移、路径映射、条件过滤与定时执行。

### 插件部署准备与开发约定

1. 持久化挂载 `./plugins:/plugins`（备份时同步保留 `/app/config/.plugin_repository_secret` 与 `/plugins`）；使用 SDK 1 沙箱插件时保留 Docker Socket 挂载。
2. ZIP 根目录必须直接包含 `manifest.json` 与 `plugin.py`（限制 ZIP ≤ 5 MiB、解压 ≤ 20 MiB、最多 128 个文件），入口类继承 `from flowmedia_plugin import FlowMediaPlugin`。同一 ID/版本不可覆盖，修改须递增版本号。
3. 插件须遵循 FlowMedia 插件清单与打包规范，上传与安装时校验大小、摘要与清单结构；市场支持热更新与回滚，新版本安装/回滚后默认停用，保存配置后手动启用。

## 安全提示

- 不要将授权码、密码、Cookie、Token、日志原文或 `/app/config` 上传到公开仓库。
- 不要把带有管理能力的 `6688` 端口直接暴露到公网；远程访问请配置 HTTPS 与访问控制。
- Docker Socket 具备宿主机容器管理权限，仅挂载给受信任实例。
- 正式与测试授权码均遵循一机一容器一码，请勿共享或在多实例同时使用。
- 跨平台视频 STRM 中的签名 URL 为长期播放凭证；仅提供给受信任设备，轮换密钥或重建配置卷后需全量重建 STRM。
- 容器会按当前官方发布记录核对最低可用镜像版本；使用 `latest` 拉取后请重新创建容器，AMD64 与 ARM64 请分别使用 `treehello/flowmedia` 与 `treehello/flowmedia-arm64` 官方镜像。常规配置修改、备份恢复均不会触发异常保护。
- 媒体内容及账号的来源、版权与使用方式由使用者自行负责。

## 获取授权与交流

- 授权说明：[FlowMedia 使用授权](https://www.flowmedia.wiki/donate)
- 官方文档：[https://www.flowmedia.wiki](https://www.flowmedia.wiki)
- App 下载与使用：[https://www.flowmedia.wiki/app](https://www.flowmedia.wiki/app)
- Telegram 群组：[https://t.me/nas_player](https://t.me/nas_player)

## 仓库说明

本仓库（`treehello0210/FlowMedia`）是 FlowMedia 的公开说明与客户端安装包发布仓库，仅维护本 `README.md` 与 Releases 安装包，Docker 镜像通过 Docker Hub `treehello/flowmedia`（AMD64）与 `treehello/flowmedia-arm64`（ARM64）发布；核心业务代码及其它内部文件不在此仓库中。
