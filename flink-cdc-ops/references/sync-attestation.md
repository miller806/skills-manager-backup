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

### 3.0 源库行数 > Doris 行数：先解释，别报成「不一致」

外部拿到两份行数对比时，**Doris 行数常比源库少几十行**，这几乎总是正常而非故障，成因两个，必须一并说明：

```
① CDC 秒级滞后   查询瞬时源库仍在新增，Doris 落后一点（max(created_time) 两侧通常一致 → 最新数据确实同步了）
② 硬删除不回删    作业未开 sink.enable-delete 时，源库物理删除的行仍留在 Doris
                  → 删减场景下 Doris 会「多出旧行」；这是本类提问里最容易被追问的点，单列
```

判据：`max(created_time)` 两侧一致 = 最新数据同步到位（差值来自上面两条，不是「没同步」）。**先查源库同名表，用 `count(*) + max(created_time)` 与 Doris 逐个对齐**，再下结论「同步正常 / 有缺口」。

**只知道一侧（只有 Doris 或只有源库）时不要下一致性结论。** 源库是 `auth_method` 之外的独立凭据，通常在 yml 里；从运维机直连源库（无 mysql 客户端就临时建 venv `pip install pymysql`，用完删）逐个 `count(*)` + `max(created_time)`。

**近静态表要单独标出来**：某表两侧行数都很小（个位数）、`max(created_time)` 停在几年前（如 3 行且停在 2023）= 源库本就是基础配置表，**不是未覆盖**。别把它塞进「异常项」。

## 3. 同一上游位置的唯一硬证据：checkpoint 的 binlog offset

**一条 pipeline 的 `Binlog offset for tables [...] on checkpoint N: {...}` 就是全部证据。** 关键在两点：

- 该行**列的是这条 pipeline 自己的那批表**，offset 是这批表共用的**同一个** file/pos（`parallelism: 1` 时尤其确定 —— 一个 source reader 一笔一笔推）。所以「这 N 张表覆盖在同一上游位置」可以直接由这一行判定。
- 必须**按 checkpoint 号对上**。同一个 TM 日志里混着集群里所有作业的 offset 行，直接取末几行会拿到别家作业的行，得出错误的截点 —— **按本作业的 checkpoint 号域过滤**。

⚠️ **checkpoint 号不是全局共享的 —— 每个作业一套自己的号域。** 同一个 TM 日志里会同时出现 `chk=2063`（ubs uat）、`chk=4213`（warehouse/udun）、`chk=2003`（marketing uat）等互不相干的号。**不要拿一个号去 grep 就当成「全集群当前 checkpoint」**；先 `GET /jobs/{J}/checkpoints` 拿本作业的 `latest.completed.id`，只用它过滤。

⚠️ **别拿「offset 行里没有我要的表名」当「这条 pipeline 没覆盖它」。** offset 行的 `tables [...]` 只是**该 split 的一小批表**（实测每行只列 3 张，如 `ubs_account.account_bill, ubs_account.customized_package, ubs_account.customized_package_equity`），被问的那几张表**可能根本不出现在任何 offset 行里**，因为它们在别的 split / 别的批次里。判定「某表有没有被覆盖」只有两条可靠证据：

```
① yml 的 tables 通配 + route 规则（ubs_\.*\.\* → ods_uat.$1_$2 覆盖全部 ubs_* 库表）
② Doris 目标端该表存在且行数非 0（见第 4 节）—— 这是「落库」证据
```

步骤：

1. 查 `/jobs/{J}/checkpoints`，取 `counts.completed` / `counts.failed` / `counts.restored`，以及 `latest.completed.id` 和 `latest.completed.external_path`。这个 `id` 就是本作业当前 checkpoint 号。
2. 在 TM 日志里 grep `Binlog offset for tables`，**用第 1 步的号域**做过滤（不要只按作业名），每个 TM 文件里只看落在该号域的那几行。

`failed: 0` + 号在推进 + offset 的 `ts_sec` 贴近当前时间 = 这条 pipeline 在 binlog 相位、健康。

**`parallelism=1` 要单独取证，它是「同上游位置」论断的前提。** 从作业 plan 拿，不要从 yml 猜：

```
GET /jobs/{J}/plan   → nodes[].parallelism   （source / transform / sink 三个算子都应 = 1）
```

三个算子都是 1 = 单一 source reader → 同 checkpoint 号下全部表共用一个 file/pos。**这条比 offset 行本身还硬**（offset 行只能证明「那一刻枚举器推到的批」），讲因果时先摆 parallelism，再摆 offset。

**旁证：拿源库的 `show master status` 与 offset 的 file/pos 对一次。** 源库 file 要与 pipeline 当前读的 file 相同、pos 略大于 offset pos（落后量 = 当前滞后，通常几 KB～几十 KB = 秒级）。差出几十 MB 或 file 不一致才是真落后/断流。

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

## 6b. 用户说「写成文档」时：正文给全 + .md 附件

用户要的是**能直接复制走**的应答文档，不是「见某文件」。固定形态：

```
① 正文先用代码块 + 对齐列表把关键事实给全（作业/位点/逐表行数/NACK）—— Discord 不渲染表格
② 异常项用 ⚠️ 单独标出（空表、行数差、近静态表）
③ 末尾把完整 .md 作为 MEDIA: 附件发出去
④ 全文不含任何账号口令 / 客户数据；凭据占位符原样保留，不展开
```

能给的（ACK）放前面、做不到的（NACK）单独一节、需要用户拍板的点用一句话收尾。不要先抛「我这也不知道」——开口第一句是平台事实（链路就是本机 Flink CDC，运维在管）。

## 7. 交付形态

- 事实用**对齐的代码块列举**（作业/jid/库/表/行数），别用 Markdown 表格 —— Discord 不渲染表格。
- 需要现场跑的 SQL / 命令 **贴正文全文**，别只给文件路径。
- 源库凭据是密文占位符时，**原样引用**，不要在回函里展开或替换成示例值。
