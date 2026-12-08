# 用 Docker Compose 运行 HTTP SDK Demo

在 Linux AMD64 主机上准备 Docker 和 Docker Compose。Demo 使用仓库内的 AMD64 SDK 包，连接已部署的 Cloud API 2 底座。

1. 将 `deploy.env.local-sdk` 复制到仓库外，例如 `~/.config/fh-skeleton/demo.env`，并用 `chmod 600` 限制文件权限。用 `openssl rand -hex 32` 生成 `FH_JWT_SECRET`，为 `MYSQL_ROOT_PASSWORD` 和 `FH_DB_PASSWORD` 填写相同的新密码。
2. 把地址占位符换成实际底座地址。业务 API 和通知使用底座业务端口（通常为 `30812`）。`VITE_FH2_ASSET_HOST` 和 `FH2_ASSET_UPSTREAM` 使用实际的门户 HTTP 地址和端口，两处都要填写。业务入口必须能被后端和浏览器访问，资源入口必须能被浏览器和 Demo 前端容器访问。
3. 按底座配置填写前后端鉴权字段和值。用驾驶舱时填写 `VITE_FH2_PRJ_ID`。首次创建 Demo 账号时可设置 `FH_USER_REGISTRATION_ENABLED=true`，创建后改回 `false`，再运行同一条启动命令应用配置。
4. 默认只监听本机。若要从其他机器访问，将 `FH_DEMO_BIND_ADDRESS` 设置为小服务器的内网地址，并按需修改 `FH_DEMO_HTTP_PORT`。

在 `devkit/skeleton` 目录执行：

```bash
docker compose -f docker-compose.local-sdk.yml \
  --env-file ~/.config/fh-skeleton/demo.env up -d --build --wait
```

打开 `http://<Demo 地址>:<端口>`，检查登录、设备列表和 SDK 初始化。直播需要底座下发浏览器可访问的播放地址。Demo 页面使用 HTTP 时，DRTC 的令牌入口仍由底座提供，通常使用 HTTPS `8443` 和底座 CA。

停止服务可将启动命令的 `up -d --build --wait` 换成 `down`，数据库卷会保留。
