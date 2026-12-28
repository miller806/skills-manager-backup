# nullable DECIMAL 导致 sink NPE：根治配方

适用：TM 日志里同一条 `SinkWrapperException` 刷上千次，底层是

```
java.lang.NullPointerException: Cannot invoke
  "org.apache.flink.cdc.common.data.DecimalData.toBigDecimal()" because the return value of
  "org.apache.flink.cdc.common.data.RecordData.getDecimal(int,int,int)" is null
```

根因：源表有**可空且未声明 precision/scale** 的 numeric 列（PG 的 `numeric` 默认就是这种），行里该列为 NULL 时，
CDC 的 `RecordData.getDecimal` 返回 null，sink 侧直接 `.toBigDecimal()` 炸掉。**PG 源尤其常见**。

## 一、先确认源表确实是这个形态（别猜）

```sql
-- 列定义：numeric 且无 precision/scale
select column_name, data_type, numeric_precision, numeric_scale, is_nullable
  from information_schema.columns
 where table_schema='public' and table_name='<表>' and data_type='numeric';
-- NULL 占比：这是「能不能不修配置就绕过去」的依据
select count(*) total, count(*) filter (where <列> is null) nulls from public.<表>;
```

NULL 占比不低（实测 62 行里 28 行 NULL）就说明**不可能靠补数据解决**，必须改 pipeline。

## 二、三层配置，缺一层就漏

### 第 1 层：让 numeric 以字符串进 CDC

```yaml
source:
  debezium.decimal.handling.mode: string
```

PDB 的 decimal 处理开关。设成 `string` 后，numeric 列不再走 `DecimalData`，
`getDecimal(...)` 那条 NPE 路径直接不被走到。**这是止崩的一层。**

### 第 2 层：sink 收字符串

```yaml
sink:
  type: doris-tolerant
  sink.properties.num_as_string: 'true'
  sink.properties.strict_mode: 'true'
  sink.properties.max_filter_ratio: '0'
```

`num_as_string` 让 Doris stream load 按字符串收数值；`strict_mode: true` + `max_filter_ratio: 0`
保证类型不对时**报错而不是静默丢行**，避免「不崩了但数据悄悄少了」这种更坏的结果。

⚠️ 注意这层是 `doris-tolerant` 而不是 `doris`。切换 `type:` **不影响 checkpoint 恢复**（state 按算子 UID 匹配，不按算子名，见 SKILL.md「切换 sink 实现/配置但保留状态」）。

### 第 3 层：把精度归一，否则下游拿不到稳定的 DECIMAL

只有前两层时列变成了 STRING，Doris 侧类型会漂。用 transform 把它转回**确定了 precision/scale 的 DECIMAL**：

```yaml
transform:
  - source-table: public.<表A>
    projection: >-
      *,
      CAST(PG_EXACT(<col1>, 38, 18) AS DECIMAL(38,18)) AS <col1>,
      CAST(PG_EXACT(<col2>, 10, 4)  AS DECIMAL(10,4))  AS <col2>
  - source-table: public.<表B>
    projection: >-
      *,
      CAST(PG_EXACT(<col3>, 38, 18) AS DECIMAL(38,18)) AS <col3>

pipeline:
  transform.decimal.precision.mode: UP_TO_38
  user-defined-function:
    - name: PG_EXACT
      classpath: io.cregis.cdc.PgExactDecimal
  flink-conf:
    restart-strategy.type: none      # 验证期：遇错即停，别拖垮共享 TM
```

**`source-table` 写短表名**（`public.<表>`，不带库前缀）。

⚠️ **`route:` 段的 `source-table` 层数不要照抄模板 —— PG 源上写成三段（`<库>.public.\\.*`）在本环境实测会静默失效**：
匹不上 → 走默认路由 → 建表落到 Doris 的 `public` 库而非目标库，作业照常 RUNNING、零报错。
**用建表 SQL 实测哪层能匹配**（§五新检查项 + `references/table-scope-and-routing.md` §0.1/§0.2），
不要为「统一格式」去改 transform 或 route 任一处（它们层数本来就可能不同）。

`transform.decimal.precision.mode: UP_TO_38` 统一 decimal 精度上限，避免各列 scale 不一致。

## 三、⚠️ 必须用含该 UDF 的 CDC 目录提交

`io.cregis.cdc.PgExactDecimal` 是自研容错 jar 里的类，**不是每份 CDC 部署都有**。
本环境实测：旧版目录的 `flink-cdc-doris-tolerant.jar` 里**没有**这个类，新版目录才有。
用错目录 → 提交时 `classpath` 解析不到 → 作业起不来或 transform 不生效。

**先验证哪个目录的 jar 里有这个类，再决定用哪份 `flink-cdc.sh`：**

```python
import zipfile, glob
for j in sorted(glob.glob('/opt/native/flink-cdc-*/*/lib/flink-cdc-doris-tolerant.jar')):
    z = zipfile.ZipFile(j)
    hit = [n for n in z.namelist() if 'PgExactDecimal' in n]
    print(j, hit or 'NO-UDF')
```

顺手核一下 `mtime`：`ls -l` 该 jar 的编译时间，与源目录里 yml 的最后改动时间对一下，
确认自己改的是**该目录**的 yml（本环境存在同名 yml 散落在多份 CDC 部署里，很易改错一份）。

## 四、可整段抄的 yml 模板

```yaml
################################################################################
# Description: Sync <源库> (Postgres) to Doris  [<ENV>]
# DECIMAL 修复版：debezium string 模式 + 精度归一 UDF
################################################################################
source:
  type: postgres
  hostname: <源库IP>
  port: 15432
  username: postgres
  password: {{SECRET_xxx}}
  tables: >-
    <库>.public.<表1>,
    <库>.public.<表2>
  decoding.plugin.name: pgoutput
  slot.name: <未占用的槽名>
  schema-change.enabled: true
  server-time-zone: Asia/Shanghai
  debezium.decimal.handling.mode: string
  scan.incremental.snapshot.chunk.size: 30000
  chunk-key.even-distribution.factor.upper-bound: 1.05
  scan.snapshot.fetch.size: 10240
  connection.pool.size: 8
  connect.timeout: 60s
  connect.max-retries: 5
  heartbeat.interval: 30s

sink:
  type: doris-tolerant
  sink.properties.num_as_string: 'true'
  sink.properties.strict_mode: 'true'
  sink.properties.max_filter_ratio: '0'
  fenodes: <doris fenodes>
  username: admin
  password: {{SECRET_yyy}}
  table.create.properties.light_schema_change: true
  table.create.properties.replication_num: 1

transform:
  - source-table: public.<表A>
    projection: >-
      *,
      CAST(PG_EXACT(<col>, 38, 18) AS DECIMAL(38,18)) AS <col>

route:
  # ⚠️ 层数按实测定：三段（<库>.public.\\.*）在本环境实测静默失效（落错库），
  #    先按两段 public.\\.* 试，提交后用 §五③ 的建表 SQL 判据确认落到目标库
  - source-table: public.\\.*
    sink-table: <ods_env>.<前缀_><>
    replace-symbol: <>
    description: route public tables to <ods_env>

pipeline:
  name: Sync <源库> Database For <ENV>
  parallelism: 1
  schema.change.behavior: ignore
  transform.decimal.precision.mode: UP_TO_38
  user-defined-function:
    - name: PG_EXACT
      classpath: io.cregis.cdc.PgExactDecimal
  flink-conf:
    restart-strategy.type: none
```

## 五、提交前必做的三件检查

```bash
# ① yml 语法（缩进错会让作业起不来）
python3 -c "import yaml; yaml.safe_load(open('<yml路径>')); print('OK')"
# ② replication slot 没被别人占（active 必须是 f）
psql -c "select slot_name, active from pg_replication_slots where slot_name='<槽名>';"
# ③ 备份原 yml，命名沿用目录里已有 .bak_ 风格
cp <yml> <yml>.bak_$(date +%Y%m%d-%H%M%S)
```

**提交后立刻验 route 落库**（这一步常被跳过，跳过就等于赌）：

```bash
grep -a 'CREATE TABLE IF NOT EXISTS' $JM | grep -oE 'IF NOT EXISTS `[a-z_]+`\.`[a-z_]+`' | sort | uniq -c | sort -rn
# `public`.`<表>`      = route 没生效，数据落到错库
# `<ods_env>`.`<表>`   = route 生效
```

⚠️ 日志里会混着历史作业的建表 SQL，先按时间戳/文件隔离本次运行再看。

## 六、验收：只看五条，不看 REST 计数

```
1 /jobs/{J}/exceptions              异常条数 = 0
2 新 TM 日志 NPE 计数                 = 0（务必按日志文件+时间戳隔离新老记录，见下）
3 原崩溃表出现                        Finished exporting ... for split public.<原崩溃表>
4 原崩溃表有落地证据                  grep 'stream load started for _0_<原崩溃表>'
5 /jobs/overview                     期望作业数全部 RUNNING
```

⚠️ **NPE 计数必须隔离新老记录。** TM 日志是轮转的，TM 重启后会写**另一个**
`flink-root-taskexecutor-N-*.log`。对文件全量 `grep -c` 会数进上一个进程遗留的历史 NPE，
得出「还在崩」的假结论。做法：`ls -t` 拿最新文件 → 看它的**首行时间戳**是否晚于本次提交时刻 → 再计数。
残留的 `.out`/`.log.N` 同理，别把它们的历史命中算进来。

## 七、收尾

- **验证期过后把 `restart-strategy.type` 改回 `fixed-delay`**（写进 `pipeline.flink-conf` 即可，不必动集群级配置，见 SKILL.md「重启策略：配在哪、怎么验证」）。
  忘了改的话线上小问题会 FINAL 停机不自动恢复。
- 记录本次「已改回」这件事，别留个 `none` 在 yml 里没人知道为什么。
- 备份文件（`<yml>.bak_<时间戳>`）保留，用于对照回滚；3.6/3.7 等多份 CDC 部署里的同名 yml 若改了没用上，**该还原就还原**，别留一份「改了但没生效」的配置误导下一个人。
