# 同步范围（tables）与落表路由（route）

判断「这条 pipeline 到底同步哪些表、落到哪个库的哪张表」，**读 yml 只是起点，证据在运行时日志**。

## 0. 铁律：点号语义与标准正则**完全相反**

CDC 3.6.0 对 `tables` / `source-table` 里的点号做了一次替换：**裸 `.` = 字面点（库表分隔符），`\.` = 正则的「任意字符」**。跟 Python 正则正好反过来。

直接证据在日志里（`TableIdRouter` 每次提交都打）：

```
yml 写的  source-table: (\.*).(\.*)
日志解析  Final standard RegExp table capture list: (.*)\.(.*)
          Expression after un-escaping dots as RegEx meta-character:
              (_dot_placeholder_*).(_dot_placeholder_*)
```

对照表：

```
yml 写法              实际正则           含义
ubs_\.*.\.*           ubs_.*\..*         ubs_ 开头任何库任何表       ✓ 全库
ubs_webhook\..*       ubs_webhook\..*    ubs_webhook 库任何表         ✓ 单库
ubs_webhook.\..*      ubs_webhook.\..*   ✗ 错，库里含点，匹配不到
ubs_webhook\\.\\.*    ✗ 两个反斜杠 = 字面反斜杠，discovery 直接失败
ubs_project.tproject_set                精确表名，裸点是对的        ✓
```

**两个反斜杠是纯语法错误，不是「更安全」。** 写 `\\.` 时 YAML 不报错，但枚举器启动即抛：

```
IllegalArgumentException: No matched tables found. Please verify:
1) The configured database(s) [[.*]] and table(s) [[ubs_webhook.\\.*]] exist;
2) The MySQL user has sufficient permissions to access them.
```

看到这条 `No matched tables found` 先查 `tables` 行的**字节级反斜杠个数**（`python3 -c "print([ord(c) for c in line])"`，92 = `\`），别去查权限或库名。

## 5.3 往某个环境的 yml 里批量加表（用户给「源表 → 目标表」对照清单）

常见需求：用户贴一串映射，让你改 `/opt/native/flink-cdc-<ver>-1.20/yml/<env>/` 下的配置。

**改前先读 yml 的结构再动手**：确认它是「全库通配」还是「逐表列举」。若是通配 `(\.*).(\.*)`，用户列的表**本来就已被覆盖**——
先查这些表在目标端存不存在、有没有数据，再告诉用户“不用改配置，是同步自身的问题”，而不是往里塞重复表名。

若确为逐表列举，固定改三处（**漏任一处都是静默失效**）：

```yaml
source:
  tables: <库>.<表1>,<库>.<表21>,...        # ① 源表清单（逗号分隔，不加空格）
route:
  - source-table: (<库>).(<表1>)
    sink-table: ods_<env>.$1_$2              # ② 路由：两条规则即可，不必一表一写
  - source-table: (<库>).(<表2>)
    sink-table: ods_<env>.easynode_$2        # 目标名与源表名不同名时必须显式写死
pipeline:
  parallelism: 1                             # ③ 新增表会从头快照，改动期间别调并行
```

**用户给的「源表 → 目标表」名字不一致的地方（如某表前缀被剥掉/限长）必须照抄用户的目标名**，
不要自己按 `$1_$2` 推导——推导出的名字与既有目标表不一致时，CDC 会另建一张新表，数据看起来“同步了”但落错表。

改完固定三步验收，不要只看“文件改了”：

```bash
python3 -c "import yaml;d=yaml.safe_load(open('<yml>'));print(d['source']['tables'][:200]);print(d['route'])"   # YAML 能解析 + 结构对
./bin/flink-cdc.sh <yml>                                                                                      # 真提交，不下发不算数
grep -a 'Final standard RegExp table capture list' $TM | tail -1                                                # 运行时确实收下了这批表
```

参考同目录已有的同类 yml（`<env>` 下其他 `*.yml`）对齐段名与缩进，不要凭记忆写段名。

## 0.2 route 到底有没有生效：唯一硬判据是「建表 SQL 落在哪个库」

**不要读 yml 判断 route 生效——yml 写对了也可能匹配不上。** 唯一可靠的证据是 sink 侧执行的真实建表语句：

```bash
grep -a 'CREATE TABLE IF NOT EXISTS' $JM | grep -oE 'IF NOT EXISTS `[a-z_]+`\.`[a-z_]+`' | sort | uniq -c | sort -rn
```

```
IF NOT EXISTS `ods_fat`.`easynode_address`     ← 目标库+目标表名，route 生效
IF NOT EXISTS `public`.`address`               ← 落到 public 库，route 没生效（静默失败）
```

同时用 stream load label 交叉验证（第二处证据，两者一致才敢下结论）：

```bash
grep -ao 'stream load started for _0_[a-z0-9_]*' $TM | sort | uniq -c | sort -rn | head
```

⚠️ **单 TM 混跑多个作业时，label 里的表名不能归因到具体作业**（多个作业表名会重名）——
只能当「route 有没有生效」的形态证据，归属判断要靠建表 SQL 所在的库名或 SchemaOperator 的归一化行。

⚠️ **同一份日志里会混着历史作业的建表 SQL**，`uniq -c` 计数含旧运行。判断本次有没有落对，
要先按时间戳/日志文件把本次运行的段落隔离出来（`sed -n '起,止p'` 或 `ls -t` 取当前在写的文件），
否则会数进上一次的 `public.<表>` 而误判「还在错」。

**改 route 后必须 cancel + 重新提交才生效**（route 是提交期解析的），改完不能只看文件。

### ⚠️ 自研 sink 可能**根本不消费 route**：库名恒取源端 schemaName

上面 §0.1 把「三段写法没匹配上」当成了 route 失效的一种。**但在用 `type: doris-tolerant`（SPI 自研 jar）时，
route 写对也可能完全不起作用** —— 这一层要单独判，不要和「正则没匹配上」混在一起调。

实测：9 张表逐一写成**显式精确映射**（`public.<表>` → `ods_easynode_fat.<表>`，无任何变量、无正则），
建表 SQL 仍全部落在 `` `public`.`<表>` ``。把几种写法全试过一遍（两段 / 三段 / 显式 9 条）都落 `public`，
说明**不是匹配问题，是这条 sink 压根没读 route 结果**。

判据在自研 jar 的类里，读字符串常量即可确认：

```bash
python3 - <<'PY'
import zipfile,re
z=zipfile.ZipFile('/opt/native/flink-cdc-<ver>-1.20/lib/flink-cdc-doris-tolerant.jar')
for n in ('io/cregis/cdc/DorisMetadataApplier.class',):
    b=z.read(n)
    print([s.decode() for s in re.findall(rb'[ -~]{5,60}',b) if b'SchemaName' in s or b'Database' in s])
PY
```

出现 `getSchemaName` / `getTableName` / `setDatabase` 这组名字 = **sink 是拿源端 tableId 的 schemaName 当 Doris 库名**，
PG 源的 schemaName 就是 `public`，于是无论 route 怎么写都落 `public` 库。

**处置方向（交编码侧，不是运维侧能改的）**：验收「sink 是否消费 route」这条，只能靠建表 SQL 判据；
确认不消费后，要么改 sink 让它读 route 结果，要么放弃 route、改由建表 SQL 直接写目标库名。
**别再反复改 route 写法** —— 已经试过通配/两段/三段/显式全排列，无效。

### ⚠️ 提交期硬门槛：`PgNumericLookup` 抛 `DuplicateKeyException` 时 config 怎么改都过不去

**在用带 `PG_EXACT` UDF 的自研 jar 时，route/transform 的任何调整都可能被提交阶段的崩溃整体挡掉。**
判别特征：进程 `exit=1`、**作业根本没提交上去**（`/jobs/overview` 里查不到新 jid），栈顶固定是：

```
Exception in thread "main" java.lang.IllegalStateException:
  Cannot read PostgreSQL numeric metadata from CDC pipeline: DuplicateKeyException
  at io.cregis.cdc.PgNumericLookup.discover(PgNumericLookup.java:69)
  at io.cregis.cdc.TolerantDorisDataSinkFactory.createDataSink(TolerantDorisDataSinkFactory.java:40)
  at ...FlinkPipelineComposer.translate(...) → CliExecutor.deployWithComposer → CliFrontend.main
```

链路发生在 **CLI 翻译配置阶段**（`FlinkPipelineComposer.translate`），与源库数据、与作业运行时都无关。
`PgNumericLookup` 是配合 `PG_EXACT` 新增的类，做的事是查 `information_schema.columns` 拿 numeric 精度/scale
再回读 pipeline 的 `sink-table` / `tables`；它的字符串常量里有
`'No unique local CDC CLI pipeline file; retaining declared numeric types'`、`'Unsupported CDC table selection or mapping'`。

**先自己排除一件事**：把它的 SQL 在 PG 上手工跑一遍，确认源库返回**没有重复行**——
若源库本身无重复，就证明 `DuplicateKeyException` 来自它自己的 Map 构造，**不是源库脏数据**，
别再往源库方向查（这一步能省掉一整轮排查）。

⚠️ 这个异常**没有 `Caused by:` 链**，光看栈读不出具体哪两个 key 撞了；`PgNumericLookup.java:69` 那行
落在当前 jar 的行号区间内也证实跑的就是这一版。
**结论只能给到「该类有 bug，属应用侧」，不要试图用改 yml 绕过去** ——
实测在 route 通配 / 三段 / 显式 9 条三种形态下都在同一行崩，说明触发条件不在 route 写法上。


## 2. `tables` 正则：不要用 python `re` 静态推断，要读日志里的解析结果

用 `re.fullmatch` 拿 yml 原文去匹表名会得到「只能匹配 `ubs_a.b` 这种单字符库名」的错误结论——因为漏了第 0 节的点号替换。**正确姿势是读日志里那行解析结果**：

```bash
grep -a 'Final standard RegExp table capture list' $JM | tail -1
```

## 2. 运行时确认同步范围

```bash
TM=$(ls -t $FLINK_HOME/log/flink-root-taskexecutor-*.log | head -1)

# a) 解析后的捕获规则（每条 pipeline 一行，含所有 yml 的）
grep -a 'Final standard RegExp table capture list' $TM | sed -E 's/.*list: //' | sort | uniq -c

# b) 实际发现的表全集（快照阶段才有）
grep -a "including table '" $TM | sed -E "s/.*including table '([^']+)'.*/\1/" | sort -u

# c) 当前 binlog 正在跟的库（作业运行期持续刷，最能代表「现在同步谁」）
grep -a 'Binlog offset for tables' $TM | tail -1 \
  | sed -E 's/.*tables \[//; s/\].*//' | tr ',' '\n' \
  | sed 's/^ *//; s/\..*//' | sort -u
```

⚠️ **一条 pipeline 的 `Binlog offset for tables [...]` 只列它自己和的一批表，不是全库**；连 `tail -20` 拿到的是不同 pipeline 的行。要判断「某个库有没有被某条 pipeline 覆盖」，必须对**同一条 pipeline 的多行**求并集，或直接看 (a) 的捕获规则——单行结论会漏。

## 3. `route` 段：占位符与最易踩的缩进坑

全库同步走通配：

```yaml
route:
  - source-table: (\.*).(\.*)
    sink-table: ods_uat.$1_$2
```

单表补数走精确名，**`source-table` 写全名 `库.表`，不要只写表名**，避免不同库同名表互相抢路由：

```yaml
route:
  - source-table: ubs_project.tproject_set
    sink-table: ods_uat.ubs_project_tproject_set
```

### 坑：缩进一错，路由静默失效

```yaml
route:

source-table: tproject_set          # ✗ 顶格 = 变成顶层键
  sink-table: ods_uat.xxx           # ✗ 缩进也不对
```

YAML 不会报错（`route: null` 合法），作业照常 RUNNING，**但路由没生效，数据落到默认的同名表**。整个链路里唯一的痕迹在 sink 日志的 stream load label 上：

```
_0_tproject_set_<uuid>              ← 裸表名 = 路由没效力
_0_ubs_project_tproject_set_<uuid>  ← 目标表名正确 = 路由生效
```

**验收：`grep -ao 'stream load started for _0_[a-z0-9_]*'`，看 label 里的表名是不是你期望的目标表名。** 不要用「作业 RUNNING + 有写入」判断路由正确。

提交前先本地解析一次：

```bash
python3 -c "import yaml;d=yaml.safe_load(open('<yml>'));print(d.get('route'))"
```

输出 `None` 或 `[{'source-table': ...}]` 缺 `sink-table` 就是错的。

## 0.1 PG 源：`tableId` 是「库.模式.表」三段，route 必须带库名前缀

上面第 0 节的点号语义是 **MySQL** 源的（两段：库.表）。**PostgreSQL 源多一层 schema，`tableId` 是 `库.模式.表` 三段**，
所以 route 的通配写法也不同：

```yaml
# PG 源（如 easynode 库）—— 正确：带上库名前缀
route:
  - source-table: easynode.public.\.*        # 匹配 <库>.public.<表>
    sink-table: ods_fat.easynode_$2           # $1=库 $2=模式 $3=表，按 Capture 顺序取

# ✗ 错：只写 public.\.* —— 少库名前缀
#   后果：所有表被映射到同一张目标表（实测全指向 public.coin），
#   SchemaCoordinator 随后 startSchemaChangesEvolve 失败 → failJob
```

**PG 源的 route 写法存在版本/环境差异，不要照抄任何一段就信 —— 用下面第 0.2 节的建表 SQL 判据实测。**

两种写法都见过，且**哪层能匹配取决于 CDC 解析出的 `tableId` 到底是几段**：

```yaml
# 写法 A：带库名前缀（三段）
route:
  - source-table: easynode.public.\.*        # 期望匹配 <库>.<模式>.<表>
    sink-table: ods_fat.easynode_$2

# 写法 B：只写模式+表（两段）
route:
  - source-table: public.\.*                 # 期望匹配 <模式>.<表>
    sink-table: ods_fat.easynode_<>
```

**关键事实：同一个 PG 源，日志里 CDC 内部的 `tableId` 打印出来是 `public.<表>`（两段，不含库名）**，
例如 `CreateTableEvent{tableId=public.coin}`。`tables` 段必须写三段（`easynode.public.<表>`，PG connector 要求），
但 **route 的 `source-table` 匹配的是解析后的 `tableId`，两者层数不一定一致**。

⚠️ **实测过的一种失败**：`source-table: easynode.public.\.*`（三段）在该环境**完全没匹配上** →
route 落空 → 走默认路由 → 建表 SQL 变成 `` CREATE TABLE IF NOT EXISTS `public`.`<表>` ``
（写进 Doris 的 `public` 库，而不是目标库）。这个静默失败**在 3.6.0 和 3.7.0 上都存在**，
且从 3.6.0 时代就有 —— 任务照常 RUNNING、零报错，只是数据全落错库。

**所以：不要凭「三段才对 / 两段才对」下结论，按 §0.2 实测。** 层数记错就是把整库数据写到错库，且毫无报错。

另外 **`$1_$2` 的编号是按从左到右的捕获组排的**，PG 三段下 `$2` 是 schema 而不是表名 ——
目标表名要把表名那一段用对，必要时写死具体表名（见第 5.3 节「名字不一致时照抄用户目标名」）。

对比 3.6.0 里同类 PG 源的可用写法（`yml/fat/easynode-pg-to-doris.yml` 的 `easynode.public.\.*`）能最快对齐形态。

### 改反斜杠数量的坑（python 重写时）

用 `str.replace` 批量改 route 的反斜杠会**把反斜杠翻倍**（`\\.` 变成 `\\\\`），YAML 不报错但匹配不到表。
用 `re.sub` 按行重写再 `cat -A` 核对：

```python
import re
s = re.sub(r"^  - source-table: .*$", "  - source-table: <库>.public.\\\\.*", s, flags=re.M)
# 写回后 cat -A 目标行，确认是恰好的两个反斜杠字节（不是四个）
```

## 4. 多环境共用一个 Doris：靠 route 区分，不靠 fenodes

dev / fat / uat 三条 pipeline 的 `fenodes` 可能**完全一样**（同一个 selectdb 集群实例），环境隔离全靠 route 的目标库前缀：

```
dev → ods_dev.$1_$2
fat → ods_fat.$1_$2
uat → ods_uat.$1_$2
```

后果：TM/JM 日志里看到 `ubs_project_tproject_set` 被写入，**分辨不出是哪个环境的作业**——表名相同。判定归属只能看 SchemaOperator 的归一化行：

```
Refreshed evolved schemas: {ods_fat.ubs_project_tproject_set=columns={...}}
                            ^^^^^^^ 这一段是唯一的环境标识
```

```bash
grep -a 'Refreshed evolved schemas' $TM | grep -o 'ods_[a-z]*\.[a-z0-9_]*' | sort | uniq -c
```

排查「这张表数据不对」时，先确认你说的是哪个 `ods_*` 库，再谈是谁写的。

## 5. 单表补数（repair）pipeline 的生命周期

补一张表的标准做法是**另起一条独立 pipeline**，不动主任务：

```yaml
source:
  type: mysql
  hostname: <与主任务同一源库>
  tables: <库>.<表>            # 精确全名
  server-id: <一段未被占用的号>  # 与主任务不冲突即可并存
  scan.startup.mode: initial     # 补历史必须 initial

sink:
  type: doris-tolerant
  fenodes: <同主任务>

route:
  - source-table: <库>.<表>
    sink-table: ods_<env>.<库>_<表>

pipeline:
  name: ... For <ENV> Repair
  parallelism: 1
  schema.change.behavior: evolve
```

### 5.1 bootstrap 建表 pipeline：目标端表不存在时的一次性任务

这个变体**与 repair 不同**：目的不是补数据，是让 Doris 把表建出来，随后就能 cancel。适合「新库/新表从未同步过，但 `evolve` 收到 DDL 就直接 failJob」的场景（详见主 SKILL.md 同名章节）。

与 repair 的三个差异：

```
① tables 写显式表名列表，别用通配
   ubs_webhook.webhook_config,ubs_webhook.webhook_operation_log,...
   理由：显式名在 discovery 阶段能准确命中，避开点号语义的歧义
② 不带 -s 提交
   理由：必须从空 schema 状态开始，CDC 才肯下发 CreateTableEvent；
         带 -s 会恢复 checkpoint 里的 schema，建表事件被判 redundant 丢掉
③ 建完立刻 cancel，不常驻
   理由：它会跟主任务抢 binlog 连接和 server-id 段
```

验收只能看这两行，缺一不可：

```
Successfully applied schema change event CreateTableE...
Finished exporting N records ... for split <表名>
```

然后才做第 2 步：从主任务的 checkpoint 恢复。**顺序反了就白做**，因为主任务一起来就又撞 `table not found`。

验收 Doris 侧（不要靠日志推断）：

```python
q("show tables like '%<keyword>%'")   # 期望 = 源库表数
```

再比一遍源库行数——源库本来空的表，Doris 建完 0 行是**正确**的，别当成没同步。

### 5.2 repair 作业的注意事项

要点：

- **`server-id` 必须和主任务不同段**，否则同一源库上直接复现 server-id 冲突。`grep -H 'server-id' yml/*/*.yml` 先看现有分配。
- **`scan.startup.mode: initial` 会重跑一次全量**。单表通常几十秒（千行级 7-8 秒），成本可接受，不必费劲找 checkpoint。
- **`initial` + 精确 `tables` 的组合默认不覆盖目标表**：CDC 会先 `CREATE TABLE IF NOT EXISTS` 再灌，已存在的表结构不会被重置。需要「先清空再灌」必须手工 `TRUNCATE` 或 `DROP`，CDC 不做。

### 补完之后：cancel ≠ 同步完成

repair 作业在跑快照 → 跟随 binlog，是**持续同步**的。一旦 `cancel`，源表后续的增删改**不再同步**，目标表就静止在 cancel 那一刻。

所以交付时要讲清楚两种模式的区别，别让用户以为「补过一次就永久对齐了」：

```
一次性补历史   跑完快照即可 cancel，但之后源端变更不会同步
常驻同步       保持 RUNNING，占固定 server-id 段，与主任务并存
```

判断「主任务会不会自己接手这张表」时，不要只看主任务 yml 的 `tables` 通配——按第 1 节的结论用运行时日志确认，两组证据都指向「不覆盖」才敢下结论。

### 回答「这个 yml 对吗」的方式

先做三件事再开口，不要凭读配置推断：

1. 拉现网同类 yml（`uat/ubs-mysql-to-doris.yml`、已有的 `*-repair.yml`）做逐段对照；
2. `python3 -c "import yaml;..."` 实际解析，看 `route` 等结构有没有被缩进搞坏；
3. 查该作业历史上跑过没有、`stream load label` 落的是哪张表。

历史里出现过的同名作业（`For UAT` / `For UAT11` / `For UAT Repair`）说明这个 yml 被反复用过，**先看它上次为什么被 cancel，再回答「能不能用」**。
