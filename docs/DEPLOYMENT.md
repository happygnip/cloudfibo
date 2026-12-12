# Docker Compose 离线部署

本文适用于 CloudFibo 单机体验与小规模部署。当前发布版本为 **v3.5.5-build.2026121202**，发布日期为 **2026-12-12**。生产部署请根据资源规模、可用性和备份要求评估容量。

## 版本与部署内容

标准包包含 PostgreSQL、Redis、Temporal、Prometheus、Alertmanager、CloudFibo Backend、CloudFibo Web 和 HTTPS 网关，共 8 个常驻服务；另有一次性数据库准备服务 `cloudfibo-migrate`。默认使用本地登录，不包含 Keycloak 与 Backstage。

| 项目 | 当前版本 |
| --- | --- |
| CloudFibo | 3.5.5 |
| 镜像标签 | `v3.5.5-build.2026121202` |
| 已验证平台 | Rocky Linux 9.7，x86_64 |
| 已验证容器环境 | Docker Engine 29.10.2、Docker Compose 5.8.1 |
| 部署目录包 | 约 29 KB，仅含部署脚本和静态配置 |
| Docker 镜像包 | 2,764,977,664 字节，约 2.6 GiB，包含 8 个镜像 |

以上是本次实际测试环境，不代表所有操作系统、CPU 架构或 Docker 版本均已验证。此包未进行 ARM64 验收。

## 前置条件

- 目标机预先安装 Docker Engine、支持 `docker compose` 命令的 Compose 插件；Linux 还需 Bash、OpenSSL 和 `tar`。
- 当前离线包用于 Linux x86_64 容器；Windows 部署应使用 Linux 容器模式，建议 PowerShell 7+。
- 为下载文件、导入镜像和后续数据库、监控数据增长预留磁盘空间。镜像 tar 文件大小不等于安装后的总占用。
- 使用 Docker 的账户需具备相应权限。
- 确定访问 IP 或域名和 HTTPS 端口，默认 HTTPS 为 8443；默认本机健康检查端口为 8080。已有服务占用时应调整端口。
- 正式对外使用准备受信任 CA 证书；体验环境可使用脚本生成的自签证书。

离线包包含应用及其依赖镜像，**不包含 Docker 安装程序或操作系统软件仓库**。完全隔离网络时，需另外准备 Docker、Compose、OpenSSL 等前置软件的离线安装介质。

## 下载同版本的四个文件

本版文件已发布到阿里云 OSS，可直接下载，无需 OSS 账号：

| 文件 | 下载与用途 |
| --- | --- |
| `cloudfibo-compose-v3.5.5-build.2026121202.tar.gz` | [部署目录包](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202.tar.gz)，解压后运行部署脚本 |
| `cloudfibo-compose-v3.5.5-build.2026121202.tar` | [离线镜像包](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202.tar)，由 `docker load` 导入，不要按部署目录解压 |
| `cloudfibo-compose-v3.5.5-build.2026121202-images.txt` | [镜像清单](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202-images.txt) |
| `cloudfibo-compose-v3.5.5-build.2026121202-SHA256SUMS.txt` | [SHA-256 校验文件](https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/v3.5.5-build.2026121202/cloudfibo-compose-v3.5.5-build.2026121202-SHA256SUMS.txt)，校验前三个文件 |

不要混用不同版本的部署目录、后端镜像、前端镜像或校验文件。本页 OSS 地址可直接使用，无需等待 GitHub Release。

可在联网中转机下载后，将这四个文件一起复制到目标机的同一目录：

```bash
VERSION=v3.5.5-build.2026121202
BASE_URL="https://cloudfibo-release.oss-cn-beijing.aliyuncs.com/compose/3.5.5/${VERSION}"

for SUFFIX in .tar.gz .tar -images.txt -SHA256SUMS.txt; do
  curl --fail --show-error --location --retry 3 \
    --output "cloudfibo-compose-${VERSION}${SUFFIX}" \
    "${BASE_URL}/cloudfibo-compose-${VERSION}${SUFFIX}" || exit 1
done
```

## Linux 离线安装

在保存四个文件的目录执行。将下方 `PUBLIC_HOST` 改为目标服务器 IP 或域名，保持与实际浏览器访问地址一致：

```bash
VERSION=v3.5.5-build.2026121202
PUBLIC_HOST=cloudfibo.example.com
HTTPS_PORT=8443

# 三项均应显示 OK；失败时立即停止，重新下载或检查传输过程。
sha256sum -c "cloudfibo-compose-${VERSION}-SHA256SUMS.txt" || exit 1

# 此版本解压后的顶层目录直接包含 deploy.sh 和 docker-compose.yml。
tar -xzf "cloudfibo-compose-${VERSION}.tar.gz" || exit 1
cd "cloudfibo-compose-${VERSION}" || exit 1
mkdir -p offline
cp "../cloudfibo-compose-${VERSION}.tar" offline/ || exit 1

chmod +x ./deploy.sh
./deploy.sh \
  --public-origin "https://${PUBLIC_HOST}:${HTTPS_PORT}" \
  --gateway-https-port "${HTTPS_PORT}" \
  --offline-images "offline/cloudfibo-compose-${VERSION}.tar"
```

若本机 8080 端口已占用，可另外指定 `--gateway-http-port 18080`，后续健康检查相应使用 18080。

脚本会自动生成 `.env`、随机数据库与 Redis 凭据、RSA 密钥、HTTPS 证书和告警回调 Token，导入离线镜像并校验编排配置。一次性准备服务成功后，后端与其他服务启动。

显式离线镜像路径不存在、导入失败或缺少镜像时会报错停止，**不会回退到远程拉取**；启动使用 `--pull never`。也可把同版本镜像包放入 `offline/` 让脚本自动发现，但首次安装建议像上述命令一样明确指定文件。

## Windows / PowerShell

先安装支持 Linux 容器的 Docker 环境，确认 `docker info` 和 `docker compose version` 正常。当前发布的实际验收在 Linux 完成，下面是包内 PowerShell 脚本的对应用法。

使用校验文件核对下载的前三个文件：

```powershell
$ErrorActionPreference = 'Stop'
$Version = 'v3.5.5-build.2026121202'
Get-Content "cloudfibo-compose-$Version-SHA256SUMS.txt" | ForEach-Object {
    $ExpectedHash, $FileName = $_ -split '\s+', 2
    $FileName = $FileName.Trim()
    $ActualHash = (Get-FileHash -Algorithm SHA256 -LiteralPath $FileName).Hash
    if ($ActualHash -ine $ExpectedHash) { throw "SHA256 校验失败: $FileName" }
    Write-Host "OK: $FileName"
}

tar -xzf "cloudfibo-compose-$Version.tar.gz"
if ($LASTEXITCODE -ne 0) { throw '解压失败' }
Set-Location "cloudfibo-compose-$Version"
New-Item -ItemType Directory -Force offline | Out-Null
Copy-Item "../cloudfibo-compose-$Version.tar" offline/
.\deploy.ps1 `
  -PublicOrigin "https://cloudfibo.example.com:8443" `
  -GatewayHttpsPort 8443 `
  -OfflineImages "offline/cloudfibo-compose-$Version.tar"
```

## 检查服务与首次登录

在解压后的部署目录执行：

```bash
docker compose ps -a
curl --fail --silent --show-error http://127.0.0.1:8080/healthz
curl --insecure --fail --silent --show-error https://127.0.0.1:8443/healthz
curl --insecure --fail --silent --show-error https://127.0.0.1:8443/api/v1/system/version
docker compose logs --tail=100 cloudfibo-migrate cloudfibo-backend
```

自签证书体验环境的 curl 命令使用 `--insecure`；换用受信证书后应改为证书 SAN 匹配的实际域名 URL，并去掉该参数。浏览器访问 `https://<服务器 IP 或域名>:8443/`。

新建空数据库时，默认管理员为 `admin`，初始密码为 `Admin@2025`；首次登录后请立即修改。已有数据库沿用原账号和密码，重新部署不会重置管理员密码。

`cloudfibo-migrate` 是一次性任务，正常结果为 `Exited (0)`，不是常驻服务。其他服务应运行，定义了健康检查的服务应为 `healthy`。网关 `/healthz` 正常仅说明入口可用，还需查看版本接口并实际登录确认后端状态。

## 配置并导入 License

包内不包含客户 License 或签发私钥。业务访问需要与当前安装实例指纹匹配的有效 License；未授权时业务接口可能返回 403，不能将“页面可打开”视为授权完成。

1. 从 CloudFibo 支持渠道获取与所申请 License 对应的**可信验签公钥**。
2. 在部署脚本生成的 `backend/config.yaml` 中配置顶层 `license.public_key`。使用原始 32 字节 Ed25519 公钥的 Base64 字符串，或支持渠道提供的 licensegen 公钥 JSON。此版本不支持 PEM 格式；与 `crypto.public_key` 的 RSA 加密密钥用途不同。不要自行替换为测试签发密钥，也不要配置签发私钥。
3. 修改配置后执行 `docker compose restart cloudfibo-backend`，查看后端日志确认配置正常。
4. 登录“系统管理 → 许可证”，获取平台指纹，按 [License 申请说明](https://github.com/happygnip/cloudfibo/blob/main/docs/LICENSE_REQUEST.md) 提交申请。
5. 导入收到的 `.lic` 文件，确认状态、有效期、授权功能和配额。

配置结构示例（占位内容不能直接用于验签）：

```yaml
license:
  public_key: "<CloudFibo 提供的 32 字节 Ed25519 公钥的 Base64 字符串>"
```

## 停止、重建与升级

停止服务可使用 `docker compose stop`。仅重建容器并保留数据卷：

```bash
docker compose down
docker compose up -d --pull never
```

上述操作会中断服务。请始终保留相同的部署目录、`.env` 和 Compose 项目名，避免误连到新建的空数据卷。**不要添加 `-v`**；`docker compose down -v` 会删除本项目数据卷。

升级前备份 PostgreSQL、监控数据卷以及 `.env`、`backend/config.yaml`、`redis/redis.conf`、网关证书和密钥、告警 Token 等运行配置。保留旧版本镜像和备份，在隔离副本上验证迁移后再切换。

本次验证覆盖空库安装和同版本容器冷重建，**未验证从 3.3.5 到 3.5.5 的原地数据库升级或回滚**，不能直接用更换版本标签代替升级评估。

## 本版验证记录

2026-12-12 在独立 Compose 项目中完成：

- 空镜像存储、空数据卷安装，8 个常驻服务正常，数据库准备任务退出码 0。
- 仅导入本版离线镜像，安装和重建期间远程镜像拉取次数为 0。
- 重建前后各 12 项 HTTP/API 检查通过；实际浏览器登录、首页访问和刷新通过。
- 删除容器后使用原数据卷冷重建，所有容器重新创建，数据库数据和 License 状态保留。
- 许可证导入及签名校验共 10 项检查通过；测试临时许可证和密钥均未加入发布包。
- 本次验收的前置 Docker 软件在线安装，未物理断开网络；验证的是应用镜像离线安装路径。

此记录不替代生产容量、高可用、跨版本升级或全部业务场景验收。请勿将服务器凭据、客户 License、平台指纹或真实运行配置发布到公开 Issue、Discussion 或 Wiki。
