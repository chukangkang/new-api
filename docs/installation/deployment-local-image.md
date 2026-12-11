# 本地构建镜像部署（外部 PostgreSQL / Redis）

本文档描述在一台**已具备 Docker 的 Linux 服务器**上，从拉取代码开始，**在目标机上本地构建镜像**并部署 new-api 的完整流程。适用于：

- 无法直接 `docker pull` 官方镜像（内网 / 私有镜像源 / 需要定制版本）的场景；
- 主数据库与缓存使用**外部** PostgreSQL 与 Redis（而非随容器一起起）的场景；
- 需要部署带特定特性的分支（例如 `v1.0.0-rc.52-anthropic-validation`）的场景。

> 本文以一次真实部署为蓝本：目标机 `10.130.0.84`（Debian x86_64，Docker 29.x），
> 外部 PostgreSQL `10.130.0.79:5432`、外部 Redis `10.130.0.78:6379`，
> 私有镜像源 `docker.chukk.cc:8082`。文中的主机名 / 凭据请按实际环境替换。

***

## 前置要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Linux x86_64（Debian / Ubuntu / CentOS 均可） |
| Docker | ≥ 24（BuildKit 默认开启） |
| 网络 | 目标机能访问：Go 模块代理、npm registry、基础镜像源 |
| 外部 PostgreSQL | ≥ 12，已创建目标库与账号 |
| 外部 Redis | ≥ 6，已设置访问密码（可选） |
| 端口 | 目标机 `3000` 未被占用 |

***

## 步骤一：拉取代码

在**构建发起机**（可以是目标机本身，也可以是能访问 Git 的开发机）克隆仓库并切到目标分支：

```bash
git clone git@github.com:<your-org>/new-api.git
cd new-api
git checkout v1.0.0-rc.52-anthropic-validation   # 换成你要部署的分支 / tag
git pull
```

> 若构建发起机与目标机不是同一台，后续会把源码打包传到目标机（见步骤三）。
> 若就在目标机上操作，可直接跳到步骤四。

***

## 步骤二：准备部署专用 Dockerfile

仓库自带的 [`Dockerfile`](../../Dockerfile) 用 `@sha256:` 精确锁定基础镜像 digest，并要求能直连
`docker.io` 与 `proxy.golang.org`。**内网 / 私有镜像源环境下这两点通常都不成立**，需要一个部署专用
Dockerfile，做两处调整：

1. **`FROM` 改用镜像源里已缓存的 tag**（去掉 `@sha256:`）。原因是私有镜像源上同名 tag 的实际
   digest 往往与上游不同，且裸 `docker.io/xxx` 名字经常拉取超时——必须用带前缀的完整名字
   （如 `docker.chukk.cc:8082/docker/golang:1.26.10-alpine`）。
2. **Go 构建阶段钉住可用的模块代理**。若 `proxy.golang.org` 不通，加
   `ENV GOPROXY=https://goproxy.cn,direct`（或你的内网 Go 代理）。

> 前端 `bun install --frozen-lockfile` 阶段保持默认 npm registry 即可——`--frozen-lockfile`
> 要求 registry 与 `web/bun.lock` 记录的一致，随意改 registry 反而会失败。只要目标机能访问
> npmjs（或 lockfile 记录的源）就没问题。

下面是一份可直接使用的部署 Dockerfile（`Dockerfile.deploy`），基于仓库 `Dockerfile` 改造：

```dockerfile
# 基础镜像：改成你镜像源里【已拉取】的完整名字（去掉 @sha256:）
FROM docker.chukk.cc:8082/docker/oven/bun:1.4.4 AS builder

WORKDIR /build/web
COPY web/package.json web/bun.lock ./
RUN bun install --frozen-lockfile
COPY ./web ./
COPY ./VERSION /build/VERSION
RUN DISABLE_ESLINT_PLUGIN='true' VITE_REACT_APP_VERSION=$(cat /build/VERSION) bun run build

FROM docker.chukk.cc:8082/docker/golang:1.26.10-alpine AS builder2
ENV GO111MODULE=on CGO_ENABLED=0 GOWORK=off
ENV GOPROXY=https://goproxy.cn,direct          # ← 内网关键：proxy.golang.org 不通时
ARG TARGETOS
ARG TARGETARCH
ENV GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH:-amd64}
ENV GOEXPERIMENT=greenteagc

WORKDIR /build

ADD go.mod go.sum ./
# relaykit / tokenkit / pluginkit 是通过 replace 引用的本地子模块，
# 它们的 go.mod 必须先就位，go mod download 才能解析主模块图。
ADD relaykit/go.mod ./relaykit/go.mod
ADD tokenkit/go.mod ./tokenkit/go.mod
ADD pluginkit/go.mod ./pluginkit/go.mod
RUN go mod download

COPY . .
COPY --from=builder /build/web/dist ./web/dist
RUN go build -pgo="$(go list -m -f '{{.Dir}}' github.com/MoeForge/moejs)/default.pgo" \
    -ldflags "-s -w -X 'github.com/QuantumNous/new-api/common.Version=$(cat VERSION)'" -o new-api

FROM docker.chukk.cc:8082/docker/debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates tzdata libasan8 wget \
    && rm -rf /var/lib/apt/lists/* \
    && update-ca-certificates

COPY --from=builder2 /build/new-api /
COPY LICENSE NOTICE THIRD-PARTY-LICENSES.md /licenses/
EXPOSE 3000
WORKDIR /data
ENTRYPOINT ["/new-api"]
```

> ⚠️ 仓库根的 `VERSION` 文件通常是**空**的（版本号在构建期注入）。若要镜像自带正确的版本标识，
> 打包前把目标版本号写入 `VERSION`（例如 `v1.0.0-rc.52-anthropic-validation`），
> 这样 `$(cat VERSION)` 才会注入有意义的值。

***

## 步骤三：把源码传到目标机（若构建发起机 ≠ 目标机）

用 `git archive` 只打包被 Git 追踪的文件（自动排除 `.git`、构建产物、本地临时文件），再把填好的
`VERSION` 一并塞进包里：

```bash
# 在构建发起机（仓库根目录）
STAGE=_deploy_stage
rm -rf "$STAGE" && mkdir -p "$STAGE"
git archive --format=tar -o "$STAGE/_src.tar" HEAD
tar -xf "$STAGE/_src.tar" -C "$STAGE" && rm "$STAGE/_src.tar"
printf 'v1.0.0-rc.52-anthropic-validation' > "$STAGE/VERSION"   # 写入版本号（无换行）
tar -cf _deploy_src.tar -C "$STAGE" .
rm -rf "$STAGE"

scp _deploy_src.tar Dockerfile.deploy root@<target-host>:/root/
```

***

## 步骤四：在目标机构建镜像

```bash
# 在目标机
cd /root
tar -xf _deploy_src.tar -C /root/new-api-build   # 或任意构建目录
cp /root/Dockerfile.deploy /root/new-api-build/

cd /root/new-api-build
docker build -f Dockerfile.deploy -t new-api:v1.0.0-rc.52-anthropic-validation .
```

构建分三段并行：前端 `bun install` + `bun run build`、后端 `go mod download` + `go build`、
运行时 `apt-get`。全程约 2–4 分钟，产物镜像约 230–250MB。成功后：

```bash
docker images new-api --format '{{.Repository}}:{{.Tag}}  {{.Size}}'
# new-api:v1.0.0-rc.52-anthropic-validation  237MB
```

***

## 步骤五：配置外部 PostgreSQL / Redis 连接串

### PostgreSQL DSN

new-api 通过环境变量 `SQL_DSN` 识别数据库类型：以 `postgres://` 或 `postgresql://` 开头的 DSN
会被判定为 PostgreSQL（见 [`model/main.go`](../../model/main.go) 的 `chooseDB`），并直接交给 pgx 解析。

**关键坑：密码里若含 `@`，必须 URL 编码为 `%40`**，否则会被误当作 `user:pass@host` 的分隔符。

```text
# 假设：user=sub2api  password=TXGeePepAH6GWwJf@2026  host=10.130.0.79  port=5432  db=new-api
SQL_DSN=postgres://sub2api:TXGeePepAH6GWwJf%402026@10.130.0.79:5432/new-api?sslmode=disable
#                                        ^^ 密码里的 @ 编码成 %40
```

- `sslmode`：内网明文连接用 `disable`；跨网段 / 云托管按需改 `require` / `verify-full`。
- 首次启动会对空库自动执行 GORM 迁移建表，无需手工建表。

### Redis 连接串

通过 `REDIS_CONN_STRING` 传入，格式为标准 `redis://[:password@]host:port[/db]`：

```text
REDIS_CONN_STRING=redis://:ChangeMe_Redis_2026@10.130.0.78:6379
```

> 留空则不使用 Redis（退化为纯内存缓存）。

***

## 步骤六：启动容器

```bash
DATA_DIR=/root/new-api-data
mkdir -p "$DATA_DIR"

# 若已有同名容器先清掉
docker rm -f new-api 2>/dev/null || true

docker run -d \
  --name new-api \
  --restart unless-stopped \
  -p 3000:3000 \
  -v "${DATA_DIR}/logs:/app/logs" \
  -v "${DATA_DIR}/data:/data" \
  -e "SQL_DSN=postgres://sub2api:TXGeePepAH6GWwJf%402026@10.130.0.79:5432/new-api?sslmode=disable" \
  -e "REDIS_CONN_STRING=redis://:ChangeMe_Redis_2026@10.130.0.78:6379" \
  -e "TZ=Asia/Shanghai" \
  new-api:v1.0.0-rc.52-anthropic-validation
```

> 日志与数据分别挂到宿主机 `${DATA_DIR}/logs`、`${DATA_DIR}/data`，容器重建不丢数据。
> 生产环境建议在前面套一层 HTTPS 反向代理，并加 `-e SESSION_COOKIE_SECURE=true`。

***

## 步骤七：验证

### 1. 看启动日志

```bash
docker logs --tail 40 new-api
```

正常应依次看到：

```text
[SYS] ... | using PostgreSQL as database
[SYS] ... | database migration started
[SYS] ... | Redis is enabled
[SYS] ... | New API v1.0.0-rc.52-anthropic-validation started
  New API v1.0.0-rc.52-anthropic-validation  ready in ~1000 ms
```

> 全新库会出现 `system is not initialized and no root user exists`，属正常首启状态。

### 2. HTTP 探活

```bash
curl -s -o /dev/null -w 'status=%{http_code}\n' http://127.0.0.1:3000/api/status   # 期望 200
curl -s -o /dev/null -w 'front=%{http_code}\n'  http://127.0.0.1:3000/              # 期望 200
```

### 3. 确认数据库落库

宿主机若无 `psql`，可临时起一个 postgres 容器连外部库数表：

```bash
docker run --rm --network host \
  docker.chukk.cc:8082/docker/postgres:15-alpine \
  psql 'postgres://sub2api:TXGeePepAH6GWwJf%402026@10.130.0.79:5432/new-api?sslmode=disable' \
  -tAc "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='public';"
# 期望：数十张表（如 38）
```

### 4. 初始化管理员

浏览器打开 `http://<target-host>:3000`，注册第一个账号即为管理员，随后在控制台配置渠道、令牌等。

***

## 常见问题

| 现象 | 原因 / 处理 |
| --- | --- |
| `docker build` 卡在拉基础镜像 | 裸 `docker.io/xxx` 超时。改用镜像源带前缀的完整名字（见步骤二）。 |
| `go mod download` 报 `proxy.golang.org` 超时 | 在 builder2 阶段加 `ENV GOPROXY=https://goproxy.cn,direct`。 |
| 启动即退出，日志 `could not connect to server` | DSN 写错。重点检查密码里的特殊字符（尤其 `@` → `%40`）、`sslmode`、端口。 |
| 日志 `Redis is enabled` 但偶发缓存告警 | 核对 `REDIS_CONN_STRING` 密码与端口；确认目标机到 Redis 的网络放通。 |
| 页面能开但登录后跳回登录 | 多为反向代理未透传 / Cookie 安全属性问题；HTTPS 场景设 `SESSION_COOKIE_SECURE=true` 并配置可信 Origin。 |

***

## 回滚

由于是本地构建镜像，回滚只需换回上一个 tag 的镜像重新启动：

```bash
docker rm -f new-api
docker run -d --name new-api --restart unless-stopped -p 3000:3000 \
  -v /root/new-api-data/logs:/app/logs -v /root/new-api-data/data:/data \
  -e "SQL_DSN=<上一个版本的 DSN>" -e "REDIS_CONN_STRING=<同上>" -e TZ=Asia/Shanghai \
  new-api:<上一个 tag>
```

数据在外部 PostgreSQL 与挂载卷中，不受镜像切换影响。