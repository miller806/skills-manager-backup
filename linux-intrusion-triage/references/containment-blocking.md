# 封堵与阻断的生效性验证

封 IP / 加 iptables / 改 nginx 之后**必须实测**。规则显示正常而流量照进，是这一阶段最常见的假象，判据全部来自真实探活与计数器。

## 登录触发与可逆隔离

1. 将 `payload` 设为已核实的程序绝对路径。用 `grep -rFl -- "$payload" /etc/bash_completion.d /etc/profile.d /etc/profile /etc/bashrc /etc/bash.bashrc` 反查引用，补查用户 `.bashrc`、`.bash_profile`、`.profile` 和自定义补全目录。保留读取错误。用 `grep -nE 'progcomp|bash_completion|BASH_COMPLETION_COMPAT_DIR' /etc/profile.d/bash_completion.sh /usr/share/bash-completion/bash_completion` 核对实际加载条件。禁止 source 可疑文件或启动交互 shell 验证。启动路径与历史执行分开取证。
2. 对候选文件执行 `stat -c '%d %i %h %a %U %y %z %n' -- "$f"`、`sha256sum -- "$f"` 和 `rpm -qf "$f"` 或 `dpkg-query -S "$f"`。静态审阅完整内容，区分独立启动文件和含正常逻辑的共享脚本。无包归属和 ctime 均不能单独定性。
3. 授权后保全副本、业务基线与原路径清单。在同一文件系统可信父目录下新建 root 专用 0700 隔离目录，按原相对路径分层。逐项重核哈希、设备号、inode、链接数和路径组件。出现符号链接、额外硬链接、内容变化或目标已存在时暂停该项。只对独立恶意文件执行 `mv -n -- "$src" "$dst"`，先隔离触发文件再隔离载荷。
4. 新会话逐项核对 `test ! -e "$src" && test ! -L "$src"` 及目标哈希，`mv -n` 跳过冲突时也可能成功退出。核对清单总数、残留进程、启动引用及业务就绪。根路径 404 与之前一致只能说明响应未变。采集进程意外退出时记录退出状态，用 `/proc/<pid>/fd`、`cwd` 交叉检查，空输出不能当作零命中。

## 出站限制的只读验收

先分别用 `iptables -S OUTPUT` 和 `ip6tables -S OUTPUT` 核实规则顺序、方向、地址例外和匹配范围。使用 v1 net_cls 时，将 `net_cls.classid` 与规则值对齐，读取同目录 `cgroup.procs` 并核对 `/proc/<pid>/cgroup`。独立验收网络分组和冻结状态，两个控制器可以挂在不同层级。用 `grep -hE 'freezer|net_cls|^0::' /proc/$pid/task/*/cgroup | sort | uniq -c` 逐线程对照 `status` 的 Threads，回读冻结完成状态并证明业务 PID 未入组。记录变更前的组路径和规则快照，不为测试解冻。不要把保存防火墙规则等同于重启后进程仍归组，需另外核实创建组、分配成员及加载规则的启动顺序。在两个带 `date -Is` 的采样点执行 `iptables -nvxL OUTPUT --line-numbers`，确认期间规则未重建或清零。记录同一规则的包数增量，结合 `ss -Hntp` 和独立流日志核对端点。共享规则计数包含重传，不能据此确定具体 PID、目的地址、连接次数或数据外传。前置 DROP 会使后续目的地址规则计数不涨。SYN-SENT 仅说明尝试连接，验收时不要主动连接可疑对端。

## 1. docker 发布端口的规则不能加在 INPUT

`docker -p` 的端口在 `nat PREROUTING` 就被 DNAT 成容器地址，随后走 `FORWARD`（命中 `DOCKER-USER`），**根本不经过 INPUT**。表现特征：

```
iptables -L INPUT -v -n | grep <port>     # 规则在，计数器恒为 0
curl -sS -o /dev/null -w '%{http_code}' <public-url>   # 仍是 200
```

只要这两条同时成立，就不是「规则没生效」而是「链错了」。规则写入 `DOCKER-USER`（`-I DOCKER-USER`，它是唯一在 FORWARD 之前由用户可控的链），验证看计数增长：

```
iptables -I DOCKER-USER 1 -p tcp --dport <port> ! -s 10.0.0.0/8 ! -s 172.16.0.0/12 ! -s 192.168.0.0/16 -j DROP
iptables -L DOCKER-USER -v -n            # 打几次后再看，计数器必须涨
```

非 docker 的原生监听才用 INPUT。写规则前先 `ss -lntp` 确认监听者是 `docker-proxy` 还是业务进程，再决定链。

## 2. 不停服核对规则持久化

先用 `systemctl cat "$unit"` 和 `systemctl show "$unit" -p ActiveState -p UnitFileState -p After -p ExecStart` 核对实际恢复程序、规则路径及 Docker 启动顺序。对比受控保存的 `iptables-save` 输出和持久化配置，检查动态链是否可能被全量恢复覆盖。分开报告当前生效、持久化已配置、重启后实测。保业务期间不重启 Docker 或主机做验证，只在授权窗口复测。

## 3. 反代后面的管理端：location 正则不可信

`location ~ ^/(admin|api)/` 拦不住 `/admin;/toLogin`——**`;` 是合法的 path parameter 分隔符**，正则不匹配就落回 `location /` 的 proxy 分支，照样 200。同理 `//`、`%3b`、大小写、尾随 `;`。

按原文 URI 判，而不是按 location 解析后的 path：

```nginx
if ($request_uri ~* "^/(xxl-job-admin|api)(;|%3b|/|$)|\.\./") { return 403; }
```

必须逐个变体实测，全部 403 才算收口：

```
for u in '/admin/toLogin' '/admin;/toLogin' '/admin;//toLogin' '/ADMIN/toLogin' '/admin%3b/toLogin' '/admin;/' ; do
  printf '%-24s ' "$u"; curl -s -o /dev/null -w '%{http_code}\n' "https://<host>$u"; done
```

`nginx -t && nginx -s reload` 之后再跑一遍，不要只 reload 不测。

## 4. nginx 拦截是补丁，不是修复

后台确实要暴露给外部时，正确的顺序是：改默认口令 → 清空/禁用默认 admin 账号 → 执行器加 access-token → 加 Basic Auth + IP 白名单 → 前端反代只放行必要 path。**把后台从公网摘出去（只允许堡垒机/内网段）才是根治**，location 拦截只是争取时间。汇报里必须把「已止血」和「已修复」分开写。

## 5. 绑定地址要逐个端口收，别只改一个

同一产品常有两个以上监听面（例如 Flink 的 REST 8081 与 ZK clientPort 2181）。改 `rest.bind-address` 只解决一个；`ss -lntp` 逐个检查 `*:` 监听，ZK 要在 `zoo.cfg` 单独配 `clientPortAddress=127.0.0.1` 或前面加认证。宣布「已收口」前贴 `ss -lntp` 全表，而不是描述改了哪个配置。

## 6. 从外部真实探活，不要在本机 curl

本机 `curl 127.0.0.1:<port>` 走 loopback，不过 PREROUTING/FORWARD，一定通——用它验证封堵只会得到假阳性。验证一律从外部：`nc -G 3 -z -v <public-ip> <port>`，或从另一台机器 curl 公网域名。
