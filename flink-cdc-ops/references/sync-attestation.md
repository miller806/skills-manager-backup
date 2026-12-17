# 对账/应答：证明某组表同步到了哪里、到什么位置

适用：外部团队（数据侧 / 上游 / 合规）拿一份「一致性说明」来问 —— 「哪些表在同步？能不能给同一时刻的完整快照？有没有按小时的批次清单？」。

**先纠正前提，再答。** 这类提问通常假设「这条链路讲不清楚 / 没人知道谁在同步」。绝大多数情况下链路是活的、在跑的，提问者只是不知道平台形态。开口第一句就是平台事实，别先顺着对方的框架走。

## 1. 定平台：UAT/dev 的同步就是本机 Flink CDC，不是「外部同步平台」

列当前作业：GET `http://localhost:8081/jobs/overview`，返回的 JSON 里每个作业取 `jid` / `state` / `name`。按作业名（`Sync <X> Database to Doris For <ENV>`）挑出目标那条，**记全 jid** —— overview 只显示前缀，拿截断的 jid 去查 `/jobs/{J}/*` 会拿到空 body。

同时把 yml 里的 `hostname` / `tables` / `sink-table` 拉出来，这三点就是对账的三要素。

## 2. 逐表核实「到底覆盖了没有」——**不要只看通配符就下结论**

`tables: ubs_\..*` 这类全库通配**声明**上覆盖了全部表，但要有**落库**证据才算数。逐表数 Doris 侧行数（见第 4 节的接口）：把七张表各自 `select count(*) from ods_<env>.<db>_<tbl>`。

**行数为 0 必须单独标出来。** 可能是源库本来就空（正常），也可能是这条 pipeline 没覆盖。这是提问里「独立确认真实删除或缩量」最容易命中的地方，**含糊带过等于漏答**；要区分就得回源库数一遍。

⚠️ **Doris 侧行数只是「读得到」的证据，不是「一致」的证据。** 不要因为七张表都能数出行数就回答「数据一致」。单表行数无法证明七表是**同一时刻**的状态。

## 3. 同一上游位置的唯一硬证据：checkpoint 的 binlog offset

**一条 pipeline 的 `Binlog offset for tables [...] on checkpoint N: {...}` 就是全部证据。** 关键在两点：

- 该行**列的是这条 pipeline 自己的那批表**，offset 是这批表共用的**同一个** file/pos（`parallelism: 1` 时尤其确定 —— 一个 source reader 一笔一笔推）。所以「这 N 张表覆盖在同一上游位置」可以直接由这一行判定。
- 必须**按 checkpoint 号对上**。同一个 TM 日志里混着集群里所有作业的 offset 行，直接取末几行会拿到别家作业的行，得出错误的截点 —— **按本作业的 checkpoint 号域过滤**。

步骤：

1. 查 `/jobs/{J}/checkpoints`，取 `counts.completed` / `counts.failed` / `counts.restored`，以及 `latest.completed.id` 和 `latest.completed.external_path`。这个 `id` 就是本作业当前 checkpoint 号。
2. 在 TM 日志里 grep `Binlog offset for tables`，**用第 1 步的号域**做过滤（不要只按作业名），每个 TM 文件里只看落在该号域的那几行。

`failed: 0` + 号在推进 + offset 的 `ts_sec` 贴近当前时间 = 这条 pipeline 在 binlog 相位、健康。

要回读那个位置的目录数据：按 `file/pos` 在源库上进 binlog 重放（`START REPLICA ... UNTIL` 或等价工具），或直接取快照 —— **这一步必须源库方参与，不是 Doris 侧能单独完成的**。回答时把责任边界讲清楚。

## 4. 从任意机器查 Doris sink：HTTP query 接口，不需要 mysql 客户端

**不要因为运维机上没有 `mysql` / `pymysql` 就放弃直接查目标端。** SelectDB / Doris 的 HTTP 接口就够了。

形态（用 python 拼，见下）：向 `http://<fe>:8080/api/query/default_cluster/<db>` 发 POST，Header `Content-Type: application/json` + `Authorization: Basic <base64(admin:password)>`，body 是 `{"stmt": "<SQL>"}`。返回 `{"data":{"type":"result_set","meta":[...],"data":[[...]]},"code":0}`。

**用 python 包一层**（`urllib.request` + `json.dumps` + `base64.b64encode`），不要在 shell 里手拼：

```python
import json, base64, urllib.request

def q(stmt, db="ods_uat"):
    body = json.dumps({"stmt": stmt}).encode()
    req = urllib.request.Request(
        f"http://{FENODE}/api/query/default_cluster/{db}", data=body,
        headers={"Content-Type": "application/json"})
    req.add_header("Authorization", "Basic " +
                   base64.b64encode(f"{USER}:{PWD}".encode()).decode())
    with urllib.request.urlopen(req, timeout=25) as r:
        return json.loads(r.read().decode())
```

坑：

- **手拼 JSON 经 ssh 多层引号会被截断**，服务端回一个 JSON 解析错误（字符串未闭合）—— 是引号问题，不是接口故障。**把脚本 base64 传上去再跑**，别在命令行里拼 json。
- 库名走 URL path（`/api/query/default_cluster/ods_uat`），也可在 stmt 里带全限定名。
- 打错路径拿到的是「No static resource」这类伪 500，别当接口故障去排查。
- 用完删远端的临时脚本 —— 里面通常内联了 Doris 密码。

## 5. 这类提问里两种「做不到」，要明确拒绝而不是含糊

- **同一时刻的完整快照（跨表一致截止）**：CDC 是持续流，只有 binlog offset，不保证跨表行级同刻。能给「同一 job / 同一 checkpoint / 同一 offset」，不能给同刻行级快照。
- **按小时的固定批次清单（batch_id + 不可变明细）**：CDC **没有批次语义**，无 batch_id 无截止。要做这个形态必须在 **sink 侧另建对象**独立构造，成本不在同步侧。

两条都要在回函里写成 **NACK / 待澄清**，别在「能给的证据」里混过去。对方文档若自身也强调「不要拿 ODS 的一组查询结果同时生成控制清单并充当被校验数据」，那是同一条道理 —— 独立构造才成立。

## 6. 回函结构（照对方的提问编号逐条答）

```
ACK（能给的）
  同步方 = 本机 Flink CDC Standalone（运维侧在管），不是外部平台 → 不必再向外找负责人
  平台/作业/jid/状态
  已有「同上游位置」证据：checkpoint 号 + binlog file/pos + ts
  逐表覆盖核实结果（含 0 行的那张，单独标记）
  目标库是否有 control/batch 对象（有就说，没有就说要新建）

NACK / 待澄清
  同刻快照做不到 → 只能给同一 offset
  按小时批次做不到 → 需 sink 侧独立构造

⚠️ 异常项
  行数为 0 的表：源库空 vs 未覆盖，必须回源库核实后再说
```

派发前把需要用户拍板的两点摆出来：**空表要不要立刻去源库核实**、**「每小时批次」是明确拒绝还是答应在 sink 侧新建对象实现** —— 后者决定整封回函的调子。

## 7. 交付形态

- 事实用**对齐的代码块列举**（作业/jid/库/表/行数），别用 Markdown 表格 —— Discord 不渲染表格。
- 需要现场跑的 SQL / 命令 **贴正文全文**，别只给文件路径。
- 源库凭据是密文占位符时，**原样引用**，不要在回函里展开或替换成示例值。
