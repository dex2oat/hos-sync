# HosPlayer 自托管云同步 · NAS 部署

在自己的 NAS 上运行一个 Docker 容器，就能让 Android 和鸿蒙设备共用同一个 HosPlayer 同步账号。比如在手机上添加一个允许同步的媒体源，换到平板时就能继续使用。

- **同步内容**包括已开启同步的媒体源、文件播放进度、弹幕源和通用偏好。视频文件不会上传，硬解选项和缓存大小等设置只保留在本机。
- **端到端加密**由客户端完成。请保存好同步口令，管理员无法代为找回或解密已有数据。
- **公开版仅支持纯本地存储**。数据库和同步附件均保存在 NAS 的 `data` 目录，无需单独安装数据库。

> 想要无服务器部署到 Cloudflare Workers + D1 的用户，请参阅 [Cloudflare 自托管版](https://github.com/dex2oat/hos-sync)。本页介绍 NAS 纯本地 Docker 部署。

| 镜像 | 用途 |
| --- | --- |
| `dex2oat/hos-sync-server:0.1.2` | 固定版本，本教程使用此标签 |
| `dex2oat/hos-sync-server:latest` | 跟随最新发布，拉取并重建后生效 |

使用 Unraid 等 NAS 图形界面的用户可以直接跳到下方的「使用 NAS 图形界面」一节。

两个标签都支持 `linux/amd64` 和 `linux/arm64`。使用支持自建同步的新版 HosPlayer 客户端。

## 用 Docker Compose 部署

下面以家庭局域网为例。准备一台已安装 Docker 和 Docker Compose 的主机，假设它的内网地址是 `192.168.1.100`。请将示例中的地址换成你的 NAS 或服务器地址。

> 首次启动后，单用户模式允许第一台设备注册唯一的同步账号。请先在可信内网完成注册，再配置外网访问。不要将 8080 端口直接映射到公网。

### 1. 创建目录和配置

在服务器上新建独立目录。后面的命令都在这个目录中执行。

```sh
mkdir hos-sync && cd hos-sync
```

新建 `compose.yaml`，复制以下内容。镜像直接从 Docker Hub 拉取，无需源码。

```yaml
services:
  hos-sync:
    image: dex2oat/hos-sync-server:0.1.2
    restart: unless-stopped
    ports:
      - "${HOST_IP:-127.0.0.1}:${HOST_PORT:-8080}:8080"
    volumes:
      - ./data:/data
    env_file:
      - .env
    environment:
      HOS_SERVER_EDITION: public
    logging:
      driver: json-file
      options:
        max-size: "20m"
        max-file: "3"
```

在同一目录创建或编辑 `.env` 文件。填写主机内网 IP，并在 `HOS_ADMIN_PASSWORD=` 后填入独立的随机长密码。**留空会导致首次启动失败。** 可用密码管理器生成，或运行 `openssl rand -hex 24`，将输出保存为管理员密码。

```dotenv
HOST_IP=192.168.1.100
HOST_PORT=8080
HOS_ADMIN_PASSWORD=
HOS_STORAGE_MODE=local
PUID=10001
PGID=10001
```

- 管理员密码至少 8 位，建议使用 20 位以上随机字母和数字。请勿分享 `.env` 或包含密码的截图。
- 如果端口被占用，只需改 `HOST_PORT`，例如改成 `18080`。容器内端口保持 `8080`。
- 如果在 NAS 上通过宿主机反向代理访问，将 `HOST_IP` 设为 `127.0.0.1`，参照下方的外网访问说明。

### 2. 启动并检查

公开版启动时会以 root 为专用 `/data` 目录、数据库和附件设置权限，然后切换到非 root 用户运行服务。默认 `PUID=10001`、`PGID=10001`，两项都可以省略。Unraid 用户可填 `99` 和 `100`。请使用正整数，无需打开特权模式。

只挂载同步服务专用目录。不要把整个 NAS 共享目录、媒体库或 `appdata` 根目录挂到 `/data`。

```sh
docker compose config -q
docker compose pull
docker compose up -d
docker compose ps
```

等待容器状态变为 `healthy`，用同一网络中的手机或电脑打开以下地址。

| 地址 | 预期结果 |
| --- | --- |
| `http://192.168.1.100:8080/healthz` | 返回 `{"ok":true}` |
| `http://192.168.1.100:8080/admin` | 使用刚设置的管理员密码登录，管理设备、账号和配额 |
| `http://192.168.1.100:8080` | 服务首页，也是 HosPlayer 要填写的地址 |

确认能登录后台并保存好密码后，可以从 `.env` 删除 `HOS_ADMIN_PASSWORD` 这一行，再执行 `docker compose up -d`。后台已在数据目录中保存密码校验信息，后续请在后台修改。更改环境变量无法重置已有密码。

### 3. 在 HosPlayer 中注册并连接

| 客户端 | 入口 |
| --- | --- |
| Android | 设置 → 云同步 → 自建服务器 |
| 鸿蒙 | 设置 → 云同步 → 关闭「使用 HosPlayer 官方服务器」 |

1. 输入服务器根地址 `http://192.168.1.100:8080`，点击「测试连接并检测状态」或「检测服务器」。地址要带协议，末尾不要加 `/admin` 或 `/v1`。
2. **第一台设备**填写设备名、用户名和新的端到端加密口令（至少 8 位），保存口令后选择「注册并开启」或「注册」。同步口令和后台管理员密码请分开设置。连接后会开始双向同步。
3. **其他设备**填写相同的服务器地址、用户名和同步口令，选择「登录」。也可以从已登录设备发起配对。配对链接和二维码仅供自己的设备使用。
4. 在一台设备上添加允许同步的媒体源，等同步完成后检查另一台设备是否出现该媒体源。

默认单用户模式允许一个账号、最多 10 台设备，账号配额为 64 MiB。需要多个独立账号时，可在管理后台切换到多用户模式，按需开放注册，完成后关闭注册。

## 使用 NAS 图形界面

在 Unraid 的 **Docker → Add Container** 中按下表填写，点击 **Apply** 即可。其他 NAS 也可以使用相同的容器配置。图形界面部署无需终端命令或 `.env` 文件。

> 已有安装请编辑原容器，保留原来的数据目录和端口，更新镜像后重建。首次使用请在可信内网尽快注册自己的同步账号。

| 设置项 | 填写内容 |
| --- | --- |
| 镜像 | `dex2oat/hos-sync-server:0.1.2` |
| 网络 | 桥接，NAS 内网端口 `8080` 映射到容器 `8080/TCP`，限制为可信内网访问 |
| 文件夹 | 选择独立的本地目录，例如 Unraid 的 `/mnt/user/appdata/hos-sync-server`，以读写方式映射到 `/data` |
| 运行身份 | 可选，Unraid 添加两个 Variable，`PUID` 填 `99`，`PGID` 填 `100`。留空使用默认值 |
| 特权模式 | 关闭。保留镜像默认启动命令，不设置 `--user` |
| 环境变量 | 首次启动设置 `HOS_ADMIN_PASSWORD`，值为自己生成的随机密码 |
| 重启策略 | `unless-stopped`，手动停止后保持关闭 |

启动后按上面的第 2 步检查地址，再按第 3 步连接客户端。手动创建容器时，直接在 NAS 界面设置端口，`HOST_IP` 和 `HOST_PORT` 只供本教程的 Compose 文件使用。

## 外网访问

优先通过 VPN 接入家庭网络。需要域名访问时，使用有效的 HTTPS 证书，在宿主机上配置反向代理。

- 同机代理将请求转发到 `http://127.0.0.1:8080`，公网仅开放 HTTPS 服务。客户端填写自己的域名，例如 `https://sync.example.com`。
- 在代理上限制 `/admin` 和 `/admin/*` 仅管理员内网可访问。确保 `/v1/sync/events` 支持 SSE 长连接，关闭响应缓冲。
- 首次注册可先通过家庭内网或 VPN 连接，再开放公开入口。关于监听地址，参见 [Docker 端口发布说明](https://docs.docker.com/engine/network/port-publishing/)。

## 备份、升级与迁移

**备份**时先停止服务，备份整个 `data` 目录。以下命令会在当前目录生成压缩包。确认备份成功后，将压缩包和配置文件安全保存到另一块磁盘。

```sh
umask 077
docker compose stop
docker compose run --rm -T --no-deps --entrypoint tar hos-sync -C /data -czf - . > "hos-sync-$(date +%Y%m%d-%H%M%S).tar.gz"
docker compose up -d
```

**升级**时将 `compose.yaml` 的镜像标签改为目标版本。使用 `latest` 时保持标签不变。保留原来的数据挂载，在原项目目录执行以下命令。

```sh
docker compose pull
docker compose up -d
docker compose ps
```

**迁移或恢复**时先停止旧实例。使用备份时的镜像版本，将压缩包解压到新主机的空 `data` 目录，恢复配置，并将专用目录以读写方式挂载，再启动并检查 `/healthz`。同一个数据目录只运行一个实例。

## 常见问题

| 现象 | 检查方法 |
| --- | --- |
| 容器反复重启 | 运行 `docker compose logs --tail=80 hos-sync`。新安装先检查管理员密码是否为空或过短，确认 `PUID` 和 `PGID` 是正整数。 |
| 提示 `unable to open database file` 或 `Permission denied` | 检查是否已更新到 0.1.2、`/data` 是否可读写、是否覆盖了容器运行用户。优先使用 NAS 本地磁盘。只读挂载或禁止更改属主的文件系统可能无法自动处理权限。 |
| 手机连不上 | 在手机浏览器先打开 `/healthz`。检查地址、端口、防火墙和 Wi-Fi 访客隔离。手机上的 `127.0.0.1` 指向手机自身。 |
| 提示仅限登录 | 单用户模式注册成功后会关闭注册。其他设备使用同一账号登录。若首次部署就出现此提示，请先检查后台账号列表。 |
| 重建后像全新安装 | 先停止容器，核对原来的项目目录和 `/data` 挂载，再连接原有数据。请保留原目录。 |
