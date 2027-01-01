# Benign vs malicious: signal interpretation

A triage verdict hinges on explaining the loudest anomaly. Each row is what the signal looks like, how to confirm it is benign, and what confirmation would flip it to malicious.

| Signal | Benign when | Malicious when |
|---|---|---|
| `sshd[PID]: error: no more sessions` × tens of thousands | Exactly one pid emits it; 0 occurrences in the live `secure`; first/last timestamps bracket one session's open/close; `MaxSessions 10` with an IDE client attached | Multiple pids, ongoing in live log, or paired with session openings you cannot attribute |
| `Failed password` / `Invalid user` bursts | No `Accepted` from the same IP | An `Accepted` from that IP, any user, any method |
| `Accepted publickey for root from <ip>` | `<ip>` is a known operator/office egress; the key fingerprint matches a key you hold | Fingerprint absent from `authorized_keys`, or from an IP you cannot identify |
| Unknown key in `authorized_keys` | Its fingerprint equals your local operator key, and it appears in every `Accepted` line | Fingerprint not held by anyone on the team; line mtime predates/ignores known onboarding |
| `/tmp/*.sh` scripts | Names match prior triage sessions; no write/exfil primitives inside; dated to a known triage window | Contain `curl|wget` to an external host, `authorized_keys`, `crontab`, `base64 -d`, or setuid/chmod |
| Process pegging CPU | A JVM/known binary via `pmem`/`etime` matching its service start | `kdevtmpfsi`/`xmrig`/`kinsing`, or an ELF under `/tmp`, `/dev/shm`, `/var/tmp` |
| `0.0.0.0` listener on a sensitive port | External probe times out (security group drops it); connections all from 127.0.0.1/local subnet | Probe succeeds from the internet, or established conns from foreign IPs |
| Outbound `ESTAB` to a foreign IP | Correlates to a pid you can name (DB 3306, metrics agent, CDN 443) and repeats at a regular interval | An unnamed pid, a raw-IP destination, or beaconing at fixed short intervals |
| webshell extensions under webroot | None newer than the deployment window | New `.jsp/.php/.asp` with recent mtime, or access-log entries for them |
| `/etc/sudoers` mtime recently changed | Content is the distro/cloud-init default (`root ALL`, `%wheel ALL`, `ec2-user NOPASSWD:ALL` from cloud-init) | A new NOPASSWD line, a new user, or an ALL=(ALL) for an account you did not create |
| OOB 载荷（`oastify`/`interactsh`/`burpcollaborator`）落在上传目录 | 时间全聚在一轮扫描窗口内；文件名只有十来个技术族前缀（`XxeSvg*`/`SsiBfRce*`/`GsOutputFile*`/`AvColabM3u*`）；每个载荷带唯一 `NN.<32位>.<域>` 子域；同目录 webshell 代码计数 = 0、反弹 shell 计数 = 0 | 同目录出现 `Runtime.getRuntime().exec` / `<%@ page` / `eval($_POST` / `/dev/tcp/` / `bash -i >&`；或文件横跨数月、文件名随机 |
| 上传目录里几百个样本「堆着」无人清理 | 入口写入成功但从未被执行（access log 对这些文件名 0 命中），攻击者有探针无落地 | 访问日志里出现对这些文件的 GET/POST，或文件被应用进程读入过 |
| `auditd` active with `No rules` | Treated as a *hardening* gap, reported as such | Never evidence of intrusion by itself |

| `/bin/sh -c <read-a-file-cmd>` × N under one Java pid, etimes all different and growing | Parent is cron/systemd; fixed interval; entry exists in `crontab -l` / `/etc/cron.d` | `ppid` is a business JVM; no cron/systemd entry; `bash_history` = 0; count grows over minutes and `loadavg` climbs (load 1.3→4.9). Per-request `Runtime.exec` = **injection in progress**, go grep that service's error.log |
| Job-parameter log line containing `''.getClass().forName(...)` / `Runtime.getRuntime().exec` / `.newInstance('http://')` | — (never benign) | Real Flowable/EL/SpEL injection; the request body was executed server-side. Count it, extract source IP + exfil URL + executed command, then treat as compromised |
| Outbound to a raw IP:port with a `?d=` base64 payload | — (never benign) | OOB exfiltration channel. Even if the IP is unreachable from the host, the file was already read into memory — report "read" as fact, "exfil complete" as unknown |

## Fake `grep -a` trap on app logs

App logs that got binary junk interleaved make plain `grep` return `Binary file … matches` with no timestamp — that reads like "the attack stopped". Always `grep -a` / `grep -ac`. And when the log has both `Error while evaluating expression` (just tried) and evidence of actual execution (a live `sh -c` child), report them separately — the first proves attempt, only the second proves execution.

## 内核模块与 SSH 认证链复核

1. 先用 `date -Is`、`uname -r`、`journalctl --list-boots` 确定窗口。分别执行 `journalctl -k -b 0 --no-pager | grep -F -- "$mod"` 和 `journalctl -k -b -1 --no-pager | grep -F -- "$mod"`，按需补查轮转内核日志。区分版本不匹配的失败尝试、签名告警、初始化成功和当前驻留。签名告警或 taint 单独不能证明恶意或成功初始化。最早可见事件只界定日志覆盖内的时间线。
2. 将 `mod` 设为待核模块名，`dep` 设为被引用模块名。在同一宿主视图重复采样 `grep -Fw -- "$mod" /proc/modules`、`modinfo -n "$mod"`、`ls -ld /sys/module/"$mod" /sys/module/"$dep"/holders/"$mod"` 和 `readlink -e /sys/module/"$dep"/holders/"$mod"`。区分模块自身行和其他模块的引用列。磁盘索引缺失无法证明隐藏。排除权限、容器挂载差异和卸载瞬态后，持续存在的引用、断链与自身行缺失构成强异常。
3. 用 `journalctl -b -o json --no-pager` 按窗口筛选，在可信端按 `_BOOT_ID`、`UNIT` 和启动事件分组，避免多个单元共用 Description 而误计。核对已隔离 unit 的 ExecStart 和原始副本。仅对副本静态检查 `sha256sum`、`strings -a "$sample" | grep -F -e "$mod" -e init_module -e finit_module`。相同哈希说明内容一致，字符串只支持关联假设。通过 `ausearch -m KERN_MODULE -i` 及同一审计事件的 SYSCALL、PID、exe 和返回值核实加载者。没有关联记录时保留未知，不能凭同时发生的 SSH 或 sudo 会话归因。
4. 对照保全副本和当前 `/etc/pam.d/sshd` 及其 include 链，查 `pam_exec.so`、`expose_authtok` 和目标程序归属。只记录必要字段，避免输出认证数据。该选项说明辅助程序可能接触认证令牌，是否实际执行、收集或外传分别取证。核对 RPM 系统的 `rpm -V openssh-clients openssh-server pam`，单独的 T 表示时间戳变化。区分 SSH 客户端、服务端与 PAM 配置，已移除的钩子和零条成功密码登录均无法排除历史凭据暴露。

## 跨视图复核与不停机启动检查

1. 在宿主机同一 PID 命名空间执行 `findmnt -t cgroup,cgroup2`。选取 v1 的 systemd 层级或 v2 统一挂载点。先列 `/proc` 数字目录为 A，再用 `find "$mount" -name cgroup.procs -type f -exec cat {} +` 读取根组和全部子组 PID 并去重为 G，最后再列 `/proc` 为 B。间隔采样三轮，优先核实每轮 `G − (A ∪ B)` 都出现的 PID。仅查根组会漏掉服务子组，`ps` 和 `/proc` 枚举也可能同时漏报。保留读取错误，排除短命进程、权限、hidepid 和命名空间差异。
2. 对差集直接读 `grep -E '^(Name|State|Tgid|PPid|Uid|Threads):' /proc/$pid/status`、`cat /proc/$pid/cgroup`、`readlink /proc/$pid/exe`、`sha256sum /proc/$pid/exe`，前后比对启动 ID 和 `/proc/$pid/stat` 第 22 字段，解析时先跳过完整括号内的 comm。逐 PID 捕获读取失败，内核线程可能没有 exe。若 exe 标记 deleted，授权后在暂停或终止前从该路径保全到受限目录，移除副本执行位并核对哈希。区分磁盘路径消失、进程被冻结和进程退出。仅有方括号名称、PPid 2 或 D 状态无法认定恶意。
3. 内核日志含 BPF 加载告警时，用 `grep -E '^(Name|Tgid):' /proc/$pid/task/$tid/status` 核对线程归属和时间窗。可用时只读 `bpftool prog show`、`bpftool link show` 并与授权监控基线比对。分别报告加载尝试、成功加载、当前挂载和实际影响。进程冻结或未见 BPF 文件描述符都不能证明程序已卸载。
4. 在 grubby/RPM 主机分别取 `uname -r` 和 `grubby --default-kernel`，对照 GRUB 菜单、一次性引导项及自定义 include。逐版本核查 `rpm -Vf "$image"`、`sha256sum "$image" "$initrd"`、`lsinitrd "$initrd"`，检查完整清单与退出状态。核对 dracut、modules-load.d、modprobe.d 和启动日志。RPM 的 M 代表模式差异，g 标记 ghost 文件，清单名称未命中不能证明内容完整。对照独立可信制品后再评价可信性。
5. 不重启做恢复盘点。对照 `systemctl is-enabled`、`systemctl is-active`、`/etc/rc.d/rc.local` 可执行位与实际进程 cgroup。对 PM2 只提取对应守护进程的 `PM2_HOME`，核对该用户的启动单元、dump.pm2 和在跑服务清单。缺少恢复依据时列为待验证，勿为补齐清单直接保存可疑现场或试重启。

## Log rotation traps

- `last` reads only the current `/var/log/wtmp`. After rotation it starts at the rotation time and every session looks recent — read `wtmp-<YYYYMMDD>` for the actual window.
- `zgrep` with `/var/log/secure*` transparently covers `.gz` rotations; a plain `grep` silently misses everything older than the current file.
- Before concluding "no logins at time T", confirm which file covers T and which was rotated away.

## Ordering of the verdict

1. Account integrity (UID 0 set, passwd/shadow mtime) — cheapest, most decisive.
2. Attribution of every `Accepted` login.
3. Attack-noise volume (failures, scans) — contextual only.
4. Persistence (cron, systemd units, `authorized_keys`, rc.local, `/tmp` executables).
5. Exposure (listening vs actually reachable).
6. Egress correlation.

Stop escalating at the first phase that fails; everything after it is scope, not verdict.
