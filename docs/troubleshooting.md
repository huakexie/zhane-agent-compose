# 常见问题排查

## Agent 不上线

先查看容器日志。

方式一：

```bash
docker compose logs -f nezha-agent
```

方式二：

```bash
docker compose -f docker-compose.env.yml logs -f zhane-agent
```

## INSTALL_CMD 方式解析失败

如果日志里没有解析到 `server` 或 `client_secret`，检查 `docker-compose.yml` 中的 `INSTALL_CMD` 是否包含：

```text
NZ_SERVER=...
NZ_CLIENT_SECRET=...
```

命令应保持一整行，不要手动换行。

## .env 方式启动失败

检查 `.env` 是否至少包含：

```env
NZ_SERVER=nezha.example.com:443
NZ_TLS=true
NZ_CLIENT_SECRET=YOUR_CLIENT_SECRET
```

真实部署时把示例值替换为 Dashboard 面板生成的参数。

## HTTPS 443 连接失败

如果 Dashboard 使用 HTTPS 443，确认参数是：

```text
NZ_SERVER=你的域名:443
NZ_TLS=true
```

不要使用：

```text
NZ_SERVER=你的域名:443
NZ_TLS=false
```

## Dashboard 能打开但 Agent 不上线

这通常是反向代理只处理了 Web 请求，没有正确转发 gRPC。

检查：

```bash
curl https://你的域名/proto.NezhaService/ \
  -H "Content-Type:application/grpc" \
  -X POST -v
```

正常响应应包含 `content-type: application/grpc`。如果返回 HTML 或 404，请参考 [`reverse-proxy-nginx.md`](reverse-proxy-nginx.md)。

## Docker Compose 里的变量为空

Compose 会提前解析 `$VAR`。如果你修改 `command` 中的 shell 脚本，容器内变量需要写成 `$$VAR`。

示例：

```sh
SERVER=$$(echo "$$INSTALL_CMD" | grep -oE 'NZ_SERVER=[^ ]+' | cut -d= -f2)
```

## ARM 机器怎么用

当前两个 Compose 文件里的官方二进制下载地址使用 `amd64`。

如果宿主机是 ARM64 / aarch64，把下载地址中的：

```text
nezha-agent_linux_amd64.zip
```

改成：

```text
nezha-agent_linux_arm64.zip
```

查看架构：

```bash
uname -m
```

常见对应关系：

```text
x86_64  -> amd64
aarch64 -> arm64
```

## 清理旧 Agent

如果之前用第三方镜像或官方脚本安装过 Agent，建议先确认不要重复运行多个 Agent。

```bash
# 删除旧 Docker 容器
docker rm -f nezha-agent 2>/dev/null
docker rm -f zhane-agent 2>/dev/null

# 停止 systemd Agent
systemctl stop nezha-agent 2>/dev/null
systemctl disable nezha-agent 2>/dev/null
```
