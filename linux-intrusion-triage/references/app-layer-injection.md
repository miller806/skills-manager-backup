# 应用层注入与工作流取证

## 1. 锁定实例和时间窗

先按业务端口查 PID、进程属主及父子关系。同名服务的多个实例分别取证。统一主机、PM2、JVM、网关、数据库的时区，用同一次启动事件交叉校准。

```bash
date -Is
ss -lntp
ps -p "$pid" -o pid,ppid,user,lstart,etime,comm
pstree -pT "$pid"
ls -l /proc/"$pid"/fd | grep -E '\.log'
tr '\0' '\n' < /proc/"$pid"/environ | grep -E '^pm_(out|err)_log_path='
```

按窗口覆盖 access、error、PM2 输出、轮转日志及上游调用方。先用 `grep -aEc 'ErrorVisitAspect|FlowableException|ELException|JuelExpression|java\.lang\.Runtime|UnknownServiceException' "$log"` 定位文件，再按 tid 去重和回查。异常切面可能记录完整请求头和请求体，输出仅保留脱敏字段。关键字行数不能代表请求数。对比正常日基线，避免高频权限错误掩盖低频异常。外部 URL 请求、表达式求值、系统命令执行分别查证。

## 2. 将业务超时关联到进程

先检查已有线程转储。允许 JVM 诊断且负载可承受时，用对应 JDK 的 `timeout 10 "$JAVA_HOME/bin/jcmd" "$pid" Thread.print -l` 获取现场。Attach 可能创建套接字并短暂停顿。按线程标题切段，每个线程对每类阻塞只计一次，重复栈帧不能累加为线程数。

- 分组看 Druid `getConnectionInternal`、`takeLast` 等候连接的线程，另查事务栈中同时出现工作流求值、业务入口和阻塞读取的线程。结合连接池活跃数、上限及上游超时判断，不用 TCP 连接数推断借出连接数。
- 用 `ps --ppid "$pid" -o pid,ppid,user,lstart,comm`、`readlink /proc/"$child"/fd/0`、`ps -p "$child" -o pid,wchan,comm` 核实子进程。受控环境内按 NUL 分隔检查真实 argv，禁止重放命令。命令字符串中的文件名可能仅是 shell 位置参数，读取程序可能仍在等待标准输入。管道等待不能证明文件已读或未读。
- 请求体包含表达式只证明提交。求值异常可能发生在已有副作用之后。用匹配的子进程参数、属主、启动时间、线程栈和请求日志交叉确认执行。文件打开与读取、外联尝试、成功传输分别找审计、流量或代理证据。异常文本出现 URL、当前无连接、封禁后的状态均无法证明历史传输结果。敏感凭据按可能暴露提出轮换，报告单列泄露是否证实。

## 3. 区分入口来源、执行触发方与外联目标

1. 用户提供策略截图或导出时，先从可见列定位疑似字段和语义，例如审批人列表里出现表达式。用字段中的可见特征定向复扫实际应用日志，补足通用关键词扫描的盲区。截图截断或把长整数显示为科学计数法时，从原表以文本取得完整 ID，避免误关联。\n2. 从异常切面的请求行提取 `tid`、路由、方法、首末时间和匹配行数，再在同一日志内按 `tid` 关联业务错误码。对带 `[tid:...]` 的日志，可用 `awk` 两阶段聚合：逐行用 `match($0,/\\[tid:[^]]+\\]/)` 提取 ID，分别记录命中、路由和错误码，最后遍历命中 ID 按路由和错误码计数。无 ID 的行只计行数，无错误码的请求标为未知。返回聚合结果，避免打印带凭据的原始请求头或完整请求体。用 `grep -aF -- "$tid" "$log"` 在受限环境内回查请求开始、调用链、异常及响应。阻塞请求可能到关停时才集中打印错误，按开始记录、子进程启动和结束时间重建时间线。操作后补采迟到日志，保留原快照。
3. 分开记录策略提交者和后续触发策略的业务请求。核对业务错误码、审计日志及落库结果。异常日志只覆盖报错请求，不能用其命中数估算成功落库或执行次数。内部 RPC 路径还要经网关映射才能确认公网入口。
4. 提取请求 ID、租户、CF-Ray、CF-Connecting-IP、X-Forwarded-For、X-Real-IP。核实可信代理是否覆盖客户端传入头，再用 Ray ID、时间和路径与边缘日志核对。多个头相同可能来自同一次复制，仅有应用日志时写「请求头记录的来源」。载荷中的目的地址单列，不把它当作入站 IP。

### CAS / Thymeleaf 入口复核

1. 从首个可信异常向前扩窗，保全 CAS 应用与审计日志、Tomcat access、边缘日志和跨重启的审计记录。按记录内时间筛选，轮转文件名可能跨小时。用 `grep -aEl 'ProcessBuilder|TemplateInputException|Invalid template name|Error resolving template' "$dir"/*.log*` 定位明文文件，压缩轮转另用 `zgrep -lE`。用异常栈版本和启动日志核实当时加载的包，`unzip -Z1 "$war" | grep -E 'WEB-INF/lib/(cas-server-core|thymeleaf-)'` 只能说明候选 WAR 内容。
2. 按完整审计事件块提取 WHEN、ACTION、CLIENT IP ADDRESS，关联请求 ID 或同一线程的请求起止。不要沿用上一个事件的 IP 或向前取最近时间戳，并发请求会串行混写。确认 access 时间字段表示开始还是结束，再用耗时重建区间。登录流程触发不等于认证成功。
3. 分开统计原始行、唯一表达式摘要和唯一请求。`ProcessBuilder` 字面量、模板名 `[0]`、HTTP 200、长耗时与文件 ctime 同秒均不足以证明命令返回 0 或确定入口。按审计事件号关联 `EXECVE`、`SYSCALL`、`PATH` 和 JVM 父子进程，查独立 EDR 或代理记录。没有执行审计时注明覆盖缺口，禁止重放载荷。

## 4. 从源码追到持久化数据

先在项目目录搜索 `saveAndDeployModel|addCategoryDeploy|getByCategory|startProcessInstanceById|@TableName|@TableField|@Document`。用 `unzip -Z1 "$jar"` 定位运行包中的 `BOOT-INF/lib`，通过 `unzip -p "$jar" "$member"` 读取内嵌 JAR，在本地用 `zipfile.ZipFile(io.BytesIO(...))` 检查 Mapper XML、实体注解和服务类。常量命中仅说明符号存在，关键分支用源码及相应版本字节码核对。区分源码映射、部署包确认和生产记录命中。

UBS Flowable 排查顺序（按部署版本复核）

1. 从 `StrategyServiceImpl` 的创建与更新追到 `strategy.process_node_json` 中的审批节点及审批人，另查 `sign_person_json`、`strategy_rule.rule` 和 `strategy_decision.process_node_json`。保留逻辑删除记录。以 `team_id` 和 `strategy_id` 关联规则。核实哪些决策类型会部署流程。用 `rg -n 'S0016|checkStrategyEnableCreated|baseMapper.insert|saveAndDeployModel'` 比对错误码抛出位置与写入顺序。若新增请求在额度检查阶段返回 S0016，该调用尚未写入。追查更早的创建、更新及其他实例上的成功操作，不要按失败请求里的名称或团队整批删除。
2. 跟进 `FlowModelService` 的单人审批人映射和多人参数映射。查 `flw_category_param.model_id` 对应的 `param_key`、`param_value`。核对 `FlowServiceImpl` 如何把参数作为运行变量传给引擎。普通流程也会包含表达式，需结合字段语义判读。按创建和更新入口分别追到模型生成，检查节点递归是否覆盖全部后继节点。区分用户文本直接写入可求值字段与服务端固定表达式读取已校验变量值。检查分支条件等其他可求值字段时，先读调用方确认实际传入值和输入来源，再定性。
3. 先用 `information_schema.columns` 核对库、大小写、表前缀和类型。绑定团队参数后查当前映射，先返回元数据，避免在主库全表转换 BLOB。

```sql
SELECT s.team_id, s.id, s.is_delete, d.model_id, d.deploy_id,
       p.ID_ AS proc_def_id, b.ID_ AS resource_id, b.NAME_
FROM strategy s
LEFT JOIN flw_category_deploy d
  ON d.team_id = s.team_id AND d.category_id = s.id
LEFT JOIN ACT_RE_PROCDEF p ON p.DEPLOYMENT_ID_ = d.deploy_id
LEFT JOIN ACT_GE_BYTEARRAY b
  ON b.DEPLOYMENT_ID_ = p.DEPLOYMENT_ID_ AND b.NAME_ = p.RESOURCE_NAME_
WHERE s.team_id = ?
```

4. 分开核对 `ACT_RE_MODEL.EDITOR_SOURCE_VALUE_ID_` 指向的模型资源及实际部署的 BPMN。当前映射可能先删后插，按时间窗、租户和 `ACT_RE_DEPLOYMENT.CATEGORY_` 反查历史部署，先确认当前代码把策略 ID 写入该字段。分批只读检查限定资源，不执行 XML 或表达式。检查运行中实例、历史变量及缓存版本，禁止靠删审批节点恢复交易。
5. 根据 `@Document` 定位 MongoDB `strategy_log`。核对 BSON 类型后按 `teamId`、`bizId`、`logCategory` 查 `handler`、`handleTime`、`ip`、`deviceId`，与业务写入和部署时间交叉验证。日志缺失或事务回滚时保留不确定性。

6. 生成处置候选清单前，按 `ACT_RU_EXECUTION.PROC_DEF_ID_` 关联每个命中的流程定义，用 `COUNT(DISTINCT PROC_INST_ID_)` 统计在途实例，避免多分支重复计数。关联业务订单，分别列出待审核和待签名影响。核对 `StrategyServiceImpl.open/remove`、`removeCache`、`historyDataBack` 和实体 `@TableLogic`。禁用可能驳回在途业务，逻辑删除可能保留引擎部署，直接改状态会绕过缓存和审计。逐项列出业务 ID、模型、部署、流程定义、候选原因及恢复所需快照，保留审计记录。

## Nacos 外联与当前配置核查

1. 从 `ss -Hntp` 锁定 PID、对端和状态。核对服务版本、上下文路径与访问权限。Derby 数据页、归档和历史日志中的地址只作线索，旧值可能仍留在磁盘。
2. 在已授权的 Nacos v1 兼容接口上只读查询 `GET /nacos/v1/console/namespaces`，包括空 ID 的默认命名空间。逐空间查询 `GET /nacos/v1/cs/configs`，参数为 `search=accurate`、空 `dataId`、空 `group`、`tenant=<命名空间 ID>`、`pageNo` 从 1 开始、`pageSize=100`。按 `pagesAvailable` 翻页，每个空间按 `id` 去重并核对 `totalCount`。遇到权限限制、列表缺少正文或总数漂移时标记缺口。只在受控进程内匹配地址，报告仅保留命名空间、组、dataId、命中字段名和计数。
3. 按 tenant、group、dataId 回查单项与发布历史。记录本次查询时间和来源，排除自己产生的 `pull` 和 `get` 日志。配置存在、客户端订阅、实际加载、发起连接和传输成功分别核证。检查业务客户端记录与独立流日志，避免把配置中心保存的回调地址直接归因于其 JVM 外联。对端归属未定时说明证据缺口。

## 5. 取证交接

授权保存后使用 `umask 077` 和独立目录，记录来源、窗口、主机、进程、采集命令及截取范围。固定快照后生成 SHA-256 清单，校验传输前后每个文件和总数。校验仅证明副本一致。报告给出最后一次观测时间、已证实行为、未证实影响、业务状态与剩余风险。不要把一次快照描述成持续监控。
