---
name: caddy-reverse-proxy
description: Use when adding/fixing a site on the local Caddy proxy.
---

# 本机 Caddy 反代 / 路径分流维护

本机（macOS + Docker Desktop）的 `caddy` 容器是**纯 HTTP 路径分流器**：TLS 由 tailscale funnel 终结，
Caddy 只监听 `:8443`（+ `:80` 本地跳转），按 `/<前缀>/*` 把请求转给本机各后端容器。
新增一个后端服务 = 在 `:8443` 块里加一段路由 + validate + reload，不重启容器、不申请证书。

## 路径分流架构

维护前用 `tailscale serve status --json` 核对监听和 `AllowFunnel`。下图描述 Funnel 启用时的链路，实际访问范围以回读为准。迁出路径分流时，加载 `tailscale-service-exposure` 并按其中的共享反代迁移清单执行。

```
浏览器 → https://miller-mini.tail69f0ce.ts.net/<前缀>   (tailscale funnel 终结 TLS)
       → tailscale serve → http://127.0.0.1:8443         (本机 Caddy，纯 HTTP 路径分流)
       → host.docker.internal:<宿主端口> → 各后端容器
```

- **所有路由都在 `etc/Caddyfile` 的 `:8443` 块里**，一个服务一段
  `handle_path /<前缀>/* { reverse_proxy ... }` + 一行 `redir /<前缀> /<前缀>/ 308`。
- `etc/sites/` 现在只剩 `README.md`；旧 `*.apple806.cc` 站点文件在 `etc/sites/.disabled/`
  与 `etc/sites/*.bak-*` —— **是存档，别当活配置改**。
- 服务列表首页也是内联的：`:8443` 末尾的 `handle /`（`respond <<HTML`），没有静态文件。
- Caddy 不再监听 443、不再申请证书（`acme_dns tencentcloud` 那套已移除）。
- 前端硬编码绝对路径的后端需要额外 `handle` 块（剥前缀后仍打根路径）：hermes-dash 的 `/api/*`；
  viewdeck 的 `/static/* /login /logout /manage /ui/* /reports/* /health`。加新服务时照抄现有段落。

## 固定布局

```
~/docker/compose/caddy/
  docker-compose.yml      # 镜像 caddy-dns:local；./etc 目录挂载到 /etc/caddy:ro
  etc/Caddyfile           # 唯一活配置：全局块（admin 2019、trusted_proxies、h1 h2）+ :8443 路由 + :80 跳转
  etc/sites/              # 仅 README.md；.disabled/ 是旧 *.apple806.cc 存档
  backups/                # 整目录备份
~/docker/volume/caddy/{data,config,logs}
```

## 改路由流程

1. **先看现状**（不改东西）
   ```bash
   docker exec caddy cat /etc/caddy/Caddyfile          # 容器内看到的就是活的（目录挂载）
   docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}' | grep -E 'caddy|dash|viewdeck|sui'
   ```
   容器内配置是权威来源；宿主 `etc/` 里的 `.bak-*` 和 `.disabled/` 会干扰判断，别被带偏。
2. **备份**：`cd ~/docker/compose/caddy/etc && cp -p Caddyfile Caddyfile.bak-$(date +%Y%m%d-%H%M%S)`。
3. **改 `:8443` 块对应段落**（新增 = 新 `handle_path` + `redir`），末尾
   `handle { respond "Not Found" 404 }` 兜底块保持不动。
4. **validate 再 reload**（不要 restart）：
   ```bash
   docker exec caddy caddy validate --config /etc/caddy/Caddyfile   # 期望 Valid configuration
   docker exec caddy caddy reload   --config /etc/caddy/Caddyfile
   ```
   reload 打印 `Caddyfile input is not formatted` 只是格式提醒，不影响生效。
5. **公网验证**（看状态码**和 content-type**）：
   ```bash
   curl -sI https://miller-mini.tail69f0ce.ts.net/ | head -6
   curl -s -o /dev/null -w '%{http_code}\n' https://miller-mini.tail69f0ce.ts.net/<前缀>/
   ```
   怀疑路由转错层时直连宿主端口对照：`curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:<宿主端口>/`。
   `/deck/` 返回 303 跳 `/login` 是 `VIEW_MODE=login` 的预期，不是错。

## 坑

- **`respond <<HTML` 不设 Content-Type 会退化成 `text/plain`**：Caddy 的 heredoc 响应不会嗅探类型，
  浏览器把首页 HTML 当源码显示。修法是在同一个 `handle` 块里加
  `header Content-Type "text/html; charset=utf-8"`；用户报「页面显示成源码」先看 `curl -sI` 的 content-type。
- **先分清哪一层在 404**：Caddy 只管路由；后端根路径本来就是 404（如 sui-server 只有 `/health` 返回 200）
  不是代理问题，别去改 Caddyfile。
- **`etc/` 是目录挂载**（macOS 编辑器原子保存会锁死单文件 inode），改完直接 reload 即可，无需 recreate。
- **config 改动 reload，凭据/镜像改动才 recreate**；`.env` 变更后 `up -d --force-recreate`。
- **`logging:` 属于 service 层**，写在 compose 顶层报 `additional properties 'logging' not allowed`。
- **上游只绑 `127.0.0.1:<port>`** 时用 `host.docker.internal:<宿主端口>`，别改成 `0.0.0.0`，也别为用容器名去重建网络。

## 历史（已废弃，仅在用户要求恢复旧入口时参考）

- 旧链路：`https://<sub>.apple806.cc:555` → 路由器 555→443 → Caddy `:443`（DNS-01 泛域名证书）→ 应用，
  站点文件在 `etc/sites/.disabled/`。这条入口现在连不上，**别再往报告/文档/回复里写 `:555` 地址**。
- 旧的「一个子域一个站点文件 + DNSPod 泛解析 + tencentcloud DNS 证书 + 本地 dig / DoH 校验」流程已不适用：
  新服务只需在 `:8443` 加一段路由，域名就是 `miller-mini.tail69f0ce.ts.net/<前缀>`，不申请证书。
- 本地 `127.0.0.1:<宿主端口>` 直连仍可用于绕开代理排查（viewdeck `8200`、hermes-dash `8210`、sui `8089`）。

## 汇报

中文、简洁代码块 + 对齐列表，不要花哨卡片；先说改了哪个文件（附备份路径）、为什么这么写、
再列验证输出。异常/需用户确认的项用 ⚠️ 单独标出（如顺带发现其他前缀 404 是后端自身行为）。
