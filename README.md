# 115 网盘 WebDAV 读写网关

本项目使用固定版本的 [OpenList v4.2.5](https://github.com/OpenListTeam/OpenList/releases/tag/v4.2.5)，通过 115 官方开放平台 API 将个人 115 网盘转换为可上传、下载和管理文件的 WebDAV 服务。公网入口由 Nginx Proxy Manager（NPM）提供 HTTPS；用于本机测试的 `5244` 端口默认只监听 `127.0.0.1`。

WebDAV 最终地址：

```text
https://你的域名/dav/
```

本机测试地址：

```text
管理页面：http://127.0.0.1:5244/
WebDAV：   http://127.0.0.1:5244/dav/
```

## 架构和限制

```text
WebDAV 客户端
      |
  HTTPS :443
      |
Nginx Proxy Manager
      |
Docker 外部网络 npm_proxy
      |
openlist:5244
      |
115 Open API
```

- 仅供个人使用。不要用于多人共享、图床、软件分发或公开的视频外链服务。
- OpenList 向 115 上传时支持分片；客户端到 WebDAV 的一次 `PUT` 中断后不保证续传，客户端通常需要重新上传。
- 日常单文件按小于 10 GB 配置。大量文件或超大批量上传建议改用 115 官方客户端。
- 115 Open 上传完成后可能存在短暂的元数据可见性延迟，同步客户端应允许稍后重试。
- NPM 不要再启用 Access List 的 Basic Auth，否则可能与 WebDAV 自身认证冲突。

## 1. 准备 Docker 网络

OpenList 和 NPM 必须加入同一个外部 Docker 网络。以下统一使用 `npm_proxy`：

```bash
docker network inspect npm_proxy >/dev/null 2>&1 || docker network create npm_proxy
```

在 NPM 的 `docker-compose.yml` 中把该网络加入 NPM 服务，确保容器重建后配置仍然存在：

```yaml
services:
  app:
    networks:
      - default
      - npm_proxy

networks:
  npm_proxy:
    external: true
    name: npm_proxy
```

NPM 服务名可能不是 `app`，应把 `networks` 加到实际运行 `jc21/nginx-proxy-manager` 镜像的服务下。修改后重建 NPM，并确认两个容器都在网络中：

```bash
docker network inspect npm_proxy
```

## 2. 启动 OpenList

复制环境变量示例，不要把生成的 `.env` 提交到 Git：

```bash
cp .env.example .env
mkdir -p data
```

默认以镜像内置的 `1001:1001` 用户运行。Linux 主机需要让该用户拥有数据目录：

```bash
sudo chown -R 1001:1001 data
```

如果希望使用当前 Linux 用户，则把 `.env` 中的 `OPENLIST_PUID` 和 `OPENLIST_PGID` 改为 `id -u`、`id -g` 的输出，并相应修改 `data` 目录所有者。

启动并检查状态：

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 openlist
```

本机打开 `http://127.0.0.1:5244/` 即可进入 OpenList。`.env` 中的 `OPENLIST_BIND_ADDRESS=127.0.0.1` 会阻止其他主机直接访问该端口；公网访问仍应只经过 NPM 的 HTTPS 入口。

首次启动后重置管理员密码：

```bash
docker compose exec openlist ./openlist admin random
```

该密码只用于首次登录后台，应立即在后台改为独立强密码。不要使用管理员账号作为 WebDAV 客户端账号。

## 3. 配置 Nginx Proxy Manager

在 NPM 创建 Proxy Host：

| 项目 | 值 |
| --- | --- |
| Domain Names | 你的 WebDAV 域名 |
| Scheme | `http` |
| Forward Hostname / IP | `openlist` |
| Forward Port | `5244` |
| Cache Assets | 关闭 |
| Block Common Exploits | 开启 |
| Websockets Support | 开启 |
| Access List | `Publicly Accessible`，不要叠加 Basic Auth |

在 SSL 页签申请证书，开启 `Force SSL` 和 `HTTP/2 Support`。然后在 Advanced 填入：

```nginx
client_max_body_size 10240m;

proxy_http_version 1.1;
proxy_request_buffering off;
proxy_buffering off;
proxy_max_temp_file_size 0;

proxy_connect_timeout 60s;
proxy_send_timeout 3600s;
proxy_read_timeout 3600s;
send_timeout 3600s;

proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

不要在 NPM 或 CDN 中缓存 OpenList 响应。若域名前还有 Cloudflare 等 CDN，应先关闭代理，仅使用 DNS 解析验证 WebDAV。

## 4. 授权 115 开放平台

按照 [OpenList 的 115 Open 官方说明](https://doc.oplist.org/guide/drivers/115_open.html) 获取令牌：

1. 打开 `https://api.oplist.org/`，选择“115 验证网盘”。
2. 勾选“使用 OpenList 提供的参数”，Client ID 和应用密钥留空。
3. 登录 115 并授权，保存页面返回的 Access Token 和 Refresh Token。
4. 登录自己的 OpenList 后台，进入“存储”并新增“115 开放平台”。
5. 挂载路径填写 `/115`，根文件夹 ID 填写 `0`。
6. 填入 Access Token 和 Refresh Token，保存后确认存储状态为正常。

令牌会保存在 `data` 持久化目录中。不要把令牌写进 Compose、`.env`、命令记录或本文档。

同一账号在同一应用获取第三组 Refresh Token 后，第一组可能失效。非必要不要重复授权；出现 `40140116 no auth` 时重新授权并更新存储配置。

## 5. 创建专用 WebDAV 用户

在 OpenList 后台进入“用户”：

1. 确认 `guest` 用户保持“停用”。
2. 不配置允许自动创建用户的 SSO。
3. 新建一个非管理员用户，使用独立强密码。
4. 基本路径设置为 `/115`。
5. 只启用以下权限：
   - WebDAV 读取
   - WebDAV 管理
   - 创建目录或上传
   - 重命名
   - 移动
   - 复制
   - 删除

客户端使用这个用户连接：

```text
URL:      https://你的域名/dav/
Username: 专用 WebDAV 用户
Password: 专用 WebDAV 密码
```

## 6. 验证读写功能

以下示例使用交互式密码提示，避免把密码直接放进 shell 历史。先设置非敏感变量：

```bash
export DAV_URL='https://你的域名/dav'
export DAV_USER='你的WebDAV用户名'
```

检查服务支持的方法：

```bash
curl --fail-with-body --user "$DAV_USER" -i -X OPTIONS "$DAV_URL/"
```

列出根目录：

```bash
curl --fail-with-body --user "$DAV_USER" -i \
  -X PROPFIND -H 'Depth: 1' "$DAV_URL/"
```

完整读写验证：

```bash
curl --fail-with-body --user "$DAV_USER" -i \
  -X MKCOL "$DAV_URL/codex-webdav-test/"

printf '115 webdav test\n' > /tmp/115-webdav-test.txt
curl --fail-with-body --user "$DAV_USER" -i \
  -T /tmp/115-webdav-test.txt "$DAV_URL/codex-webdav-test/test.txt"

curl --fail-with-body --user "$DAV_USER" \
  -H 'Range: bytes=0-7' "$DAV_URL/codex-webdav-test/test.txt"

curl --fail-with-body --user "$DAV_USER" -i \
  -X MOVE \
  -H "Destination: $DAV_URL/codex-webdav-test/renamed.txt" \
  "$DAV_URL/codex-webdav-test/test.txt"

printf 'overwrite test\n' > /tmp/115-webdav-test.txt
curl --fail-with-body --user "$DAV_USER" -i \
  -T /tmp/115-webdav-test.txt "$DAV_URL/codex-webdav-test/renamed.txt"

curl --fail-with-body --user "$DAV_USER" -i \
  -X PROPFIND -H 'Depth: 1' "$DAV_URL/codex-webdav-test/"

curl --fail-with-body --user "$DAV_USER" -i \
  -X DELETE "$DAV_URL/codex-webdav-test/renamed.txt"
curl --fail-with-body --user "$DAV_USER" -i \
  -X DELETE "$DAV_URL/codex-webdav-test/"
```

在 115 网页端核对上传文件的目录、大小和 SHA-1。再用实际客户端验证 1 GB 文件；接近 10 GB 的测试只在网络、磁盘和时间允许时执行。上传完成后立即执行一次 `PROPFIND`，若大小短暂显示为 `0` 或对象暂不可见，等待数秒后重试并记录客户端表现。

最后验证重启恢复：

```bash
docker compose restart openlist
docker compose ps
curl --fail-with-body --user "$DAV_USER" -X PROPFIND -H 'Depth: 1' "$DAV_URL/"
```

## 7. 备份和升级

升级或迁移前先停止 OpenList，完整备份 `data`：

```bash
docker compose stop openlist
tar -C . -czf "openlist-data-$(date +%Y%m%d-%H%M%S).tar.gz" data
docker compose start openlist
```

备份包含 OAuth Token 和账号信息，必须按敏感文件保存。备份压缩包已被 `.gitignore` 的常见路径规则隔离，但仍不要把它放进版本控制。

升级流程：

1. 查看 [OpenList 稳定版发布记录](https://github.com/OpenListTeam/OpenList/releases/latest)和安全公告。
2. 先备份 `data`。
3. 把 `docker-compose.yml` 中的镜像标签明确改为目标稳定版本，不使用 `latest` 或 `beta`。
4. 执行 `docker compose pull && docker compose up -d`。
5. 重跑 `OPTIONS`、`PROPFIND`、上传、Range 下载、覆盖和删除测试。

## 排查入口

```bash
docker compose ps
docker compose logs --tail=200 openlist
docker network inspect npm_proxy
curl -vkI https://你的域名/
```

- `502 Bad Gateway`：检查 NPM 和 OpenList 是否在同一网络，以及上游是否为 `openlist:5244`。
- `413 Request Entity Too Large`：检查 NPM Advanced 中的 `client_max_body_size`。
- `401/403`：检查是否使用专用用户、用户基本路径和 WebDAV/文件操作权限。
- 上传中途超时：检查 NPM 的四项超时、请求缓冲是否关闭，以及客户端是否主动中断。
- 115 返回鉴权错误：检查 Token 是否因重复授权失效，必要时重新获取并只保留最新授权。

参考文档：[OpenList Docker](https://doc.oplist.org/guide/installation/docker)、[反向代理](https://doc.oplist.org/guide/installation/reverse-proxy)、[WebDAV](https://doc.oplist.org/guide/advanced/webdav)、[用户权限](https://doc.oplist.org/guide/advanced/user)。
