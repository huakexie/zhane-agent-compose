# Nginx / OpenResty 反向代理配置

Nezha V1 以后 Dashboard Web 和 Agent gRPC 通信使用同一个 Dashboard 暴露端口。

如果 Dashboard 通过 HTTPS 443 反代暴露，Agent 通常应使用：

```text
NZ_SERVER=nezha.example.com:443
NZ_TLS=true
```

## gRPC 检测

Dashboard 页面能打开不代表 Agent gRPC 通信正常。可以用下面的命令检测：

```bash
curl https://nezha.example.com/proto.NezhaService/ \
  -H "Content-Type:application/grpc" \
  -X POST -v
```

正常响应通常包含：

```text
< HTTP/2 200
< content-type: application/grpc
< grpc-message: unknown method  for service proto.NezhaService
< grpc-status: 12
```

如果返回 `404` 或 Dashboard HTML，说明 `/proto.NezhaService/` 没有被转发到 gRPC。

## 示例配置

需要在普通 Web 反代规则前面添加更精确的 gRPC location：

```nginx
location ^~ /proto.NezhaService/ {
    grpc_set_header Host $host;
    grpc_set_header nz-realip $remote_addr;
    grpc_read_timeout 600s;
    grpc_send_timeout 600s;
    grpc_socket_keepalive on;
    client_max_body_size 10m;
    grpc_buffer_size 4m;
    grpc_pass grpc://127.0.0.1:8008;
}

location ^~ / {
    proxy_pass http://127.0.0.1:8008;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header REMOTE-HOST $remote_addr;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_connection;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Port $server_port;
    proxy_http_version 1.1;
}
```

修改后执行：

```bash
nginx -t && nginx -s reload
```

再重新运行 gRPC 检测命令。

## 说明

本项目只提供容器化运行 Agent 的 Compose 模板，不替代 Nezha 官方 Dashboard 或 Agent 文档。反向代理配置请以你的实际 Dashboard 部署方式为准。
