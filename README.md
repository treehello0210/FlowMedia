<div align="center">
  <img src="https://www.flowmedia.wiki/brand/flowmedia-wordmark.png" alt="FlowMedia" width="360">
  <p>面向私人媒体库的自托管多云媒体管理与自动化平台</p>
  <p>
    <a href="https://www.flowmedia.wiki">官方 Wiki</a> ·
    <a href="https://hub.docker.com/r/treehello/flowmedia">Docker Hub</a> ·
    <a href="https://t.me/nas_player">Telegram 群组</a>
  </p>
</div>

# FlowMedia

FlowMedia 是一套通过 Docker 部署的自托管多云媒体中枢，用于把分散在网盘和本地挂载目录中的电影、剧集、音乐与有声书整理为结构清晰的私人媒体库，并衔接 Emby、Navidrome 和 Audiobookshelf 完成索引与播放。

> 本仓库仅用于发布 FlowMedia 的项目说明和部署指引，只包含本 `README.md`，不包含核心业务源码、构建材料或运行凭据。FlowMedia 只提供自动化管理能力，不提供、不存储、不索引、不分发任何媒体资源。

## 功能特性

### 多云统一管理

- 支持 115 网盘、123 云盘、阿里云盘、天翼云盘、光鸭云盘、迅雷云盘和夸克网盘。
- 提供账号配置、原生目录浏览、请求间隔控制与可选本地挂载接入。
- 可按业务能力完成分享资源识别、目录选择、同盘转存和播放取链。

### 三类媒体自动整理

- 电影与剧集：使用 TMDB 匹配信息，生成规范目录、文件名、NFO 与封面。
- 音乐：按 QQ 音乐、网易云音乐、酷狗音乐等来源补全元数据、封面与歌词。
- 有声书：通过 Google Books、Open Library、iTunes 等来源补全书籍信息与旁车文件。
- 每类媒体分别维护规则、任务、历史、监控与重试，避免不同工作流相互影响。

### 链接同步与播放

- 为电影、剧集和有声书生成 STRM。
- 为音乐生成软链接，并同步外置 LRC 歌词和内嵌歌词标签。
- 集成 Emby、Navidrome 与 Audiobookshelf，分别提供独立的服务配置和反向代理端口。
- 支持符合条件的云盘直连播放链路；实际效果取决于账号权益、网络出口、播放器和网盘风控策略。

### 订阅与自动化

- Telegram 公开频道资源订阅、TMDB 热门与搜索订阅。
- 定时同步、归档完成后联动链接同步。
- 企业微信与 Telegram 通知。
- 仪表盘集中展示系统状态、任务、最近入库、订阅日历和媒体服务活动。

### 运维与个性化

- Docker Compose 项目、容器与镜像管理。
- 外部 Linux 云服务器连接和资源状态查看。
- 独立导航桌面、自定义卡片与背景。
- 桌宠、封面、字体和站点图标等个性化能力。

## 部署要求

| 项目 | 建议 |
| --- | --- |
| 操作系统 | Linux；支持 Ubuntu、Debian、群晖、飞牛、Unraid 等 Docker 环境 |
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
  /volume1/docker/flowmedia/cover \
  /volume1/docker/flowmedia/fonts \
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
      - /volume1/docker/flowmedia/cover:/cover
      - /volume1/docker/flowmedia/fonts:/fonts
      - /volume1/docker/flowmedia/favicon:/favicon
      - /volume1/docker/flowmedia/images:/images
      - /volume1/media:/media
      - /volume1/music:/music
      - /volume1/audiobooks:/audiobooks
      - /volume1/CloudNAS:/CloudNAS:rslave
      # 仅在需要容器管理或从页面调整反代端口时启用：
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

1. 把 `LICENSE_KEY` 替换为有效授权码。
2. 把所有 `/volume1/...` 宿主机路径替换为实际路径。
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

## 端口说明

| 默认端口 | 用途 |
| --- | --- |
| `6688` | FlowMedia Web UI、API、设置与任务管理 |
| `6689` | Emby 反向代理 |
| `6699` | Navidrome 反向代理 |
| `7799` | Audiobookshelf 反向代理 |

反代端口可在 FlowMedia 页面中调整。保存新端口前，请先确认宿主机端口未被占用，并同步修改防火墙和容器端口映射。

## 首次登录

- 用户名默认为 `admin`，也可通过 `DEFAULT_USERNAME` 修改初始值。
- 如果配置了 `DEFAULT_PASSWORD`，使用该密码登录。
- 如果 `DEFAULT_PASSWORD` 留空，首次启动会把一次性随机密码写入持久化配置目录的 `.initial_admin_password`。以上述示例为例：

```bash
cat /volume1/docker/flowmedia/config/.initial_admin_password
```

登录后请立即进入“媒体管理 → 核心配置 → 用户”修改密码。修改成功后，一次性密码文件会被删除。

## 基本使用流程

1. **配置用户与网络**  
   修改管理员密码，并按需设置 TMDB、Telegram 等外部服务使用的网络代理。

2. **接入网盘或挂载目录**  
   在“核心配置 → 网盘”中配置实际使用的网盘。需要本地扫描、归档或音乐软链接时，再接入 CloudDrive2 或其它可靠挂载工具。

3. **配置媒体服务**  
   填写 Emby、Navidrome 或 Audiobookshelf 地址和账号，并完成连接测试。

4. **创建归档任务**  
   先用可删除的小样本建立规则和任务，核对命名、目录、封面、NFO、Tag 或书籍旁车文件。

5. **创建链接同步任务**  
   将视频/有声书 STRM 或音乐软链接输出到对应媒体服务器能够访问的目录。

6. **扫描并验证播放**  
   让媒体服务器扫描目标目录，再通过 FlowMedia 对应的反代端口完成一次真实播放、拖动和续播验证。

> FlowMedia 与媒体服务器必须把同一宿主机目录映射为相同的容器绝对路径。音乐软链接和有声书 STRM 场景还需要媒体服务器能访问它们指向的 `/CloudNAS` 源路径。

更完整的配置方式请阅读[官方 Wiki](https://www.flowmedia.wiki/wiki/)：

- [安装部署](https://www.flowmedia.wiki/wiki/install)
- [网盘接入](https://www.flowmedia.wiki/wiki/cloud-drives)
- [归档刮削](https://www.flowmedia.wiki/wiki/archive)
- [链接同步](https://www.flowmedia.wiki/wiki/link-sync)
- [反代与直连](https://www.flowmedia.wiki/wiki/reverse-proxy)
- [常见问题](https://www.flowmedia.wiki/wiki/faq)

## 更新与备份

升级前先停止 FlowMedia，并备份 `/app/config` 对应的宿主机目录：

```bash
docker compose stop flowmedia
mkdir -p /volume1/backup
cp -a /volume1/docker/flowmedia/config \
  "/volume1/backup/flowmedia-config-$(date +%Y%m%d-%H%M%S)"

docker compose pull flowmedia
docker compose up -d flowmedia
docker compose logs -f --tail=200 flowmedia
```

`/app/config` 保存数据库、任务、历史和运行设置。不要在升级、重建或排障时删除该目录。需要回滚时，应同时恢复升级前的镜像版本和配置备份。

## 常见排查

| 现象 | 优先检查 |
| --- | --- |
| 页面无法打开 | `docker compose ps`、FlowMedia 日志、6688 端口和防火墙 |
| 容器反复重启 | 授权码、配置目录权限、端口冲突和启动日志 |
| 看不到媒体目录 | 宿主机路径是否存在、卷映射是否正确、PUID/PGID 是否有权限 |
| CloudDrive2 挂载不刷新 | FUSE、挂载传播参数，以及 `rslave` / `rshared` 是否符合当前系统 |
| TMDB 或 Telegram 不可用 | 容器代理配置和实际网络出口 |
| 媒体服务扫描不到文件 | 两个容器中的目录绝对路径是否完全一致 |
| 能索引但不能播放 | 网盘账号状态、播放器 UA、Range/HEAD、网络出口与风控限制 |
| 容器管理不可用 | 是否按需挂载 `/var/run/docker.sock`，以及当前实例是否受信任 |

## 安全提示

- 不要把授权码、密码、Cookie、Token、日志原文或 `/app/config` 上传到公开仓库。
- 不要把带有管理能力的 `6688` 端口直接暴露到公网；远程访问应配置 HTTPS 和访问控制。
- Docker Socket 等同于授予容器较高的宿主机 Docker 管理能力，请只提供给受信任实例。
- 正式授权码与测试授权码均为一机一容器一码，请勿共享或在多个实例同时使用。
- 正式环境启用批量任务前，先用独立小目录验证“归档 → 同步 → 扫描 → 播放”闭环。
- 媒体内容及账号的来源、版权和使用方式由使用者自行负责。

## 获取授权与交流

- 授权说明：[FlowMedia 使用授权](https://www.flowmedia.wiki/donate)
- Telegram 群组：[https://t.me/nas_player](https://t.me/nas_player)
- 项目文档：[https://www.flowmedia.wiki](https://www.flowmedia.wiki)

## 仓库说明

本仓库是 FlowMedia 的公开说明仓库。仓库只维护 `README.md`，Docker 镜像通过 `treehello/flowmedia` 发布；核心业务代码及其它内部文件不在此仓库中。
