> 自动生成，请勿在 Wiki 上编辑。来源：[`docs/ROADMAP.md`](https://github.com/staunch0515/jabiz/blob/1.3/platform/docs/ROADMAP.md)（分支 `1.3/platform`）。

> 第 2 / 2 部分（文档过长，按章节分页）：[1](Platform-ROADMAP) · **2**

### 16p 降低 `LEDGER_POST` 与每个流程的平台开销（10–12 天）

由 QuizBuks 提出：Q10a 压测（`1.2/quizbuks-10a2-admission` 的 `docs/quizbuks/perf/Q10a-load-test.md` §4–§8）的退路 R2（Q5 平台缺口 14）连同同一节列出的"平台通用开销"。
2026-10-16 需求方决定先做 R2（平台），再做 QuizBuks 的锁拆分。补充 D4、D6、D11、D14、D27，需新增决策 **D46**（见"待确认 P-1"，草稿在本节末尾），不取代任何决策。
线 1.2 内兼容：接口、错误码与表结构不变，只加一个平台迁移（`V40`，一个函数），不开新线。
分支 `1.2/phase-16p-ledger-post-cost`，从 `1.2/platform`（`961b4b3`，16o 已合入）拉出。

**16p 状态**：计划已确认（2026-10-16，P-1–P-12 按缺省；P-8 只适用于 16p-2）。**16p-1 ✅ 已合并**（#165，分支 `1.2/phase-16p1-ledger-post-local`）；
QuizBuks 重测后先做了锁拆分（#167），再做 16p-2。**16p-2 ✅ 已实施**（分支 `1.2/phase-16p2-write-buffer`，待合并；2026-10-16 确认 P-2、P-8）。

**16p-2 实施说明**（详见 D46 的"实现说明（16p-2）"与 `docs/perf/phase-16p-statements.md`）：
- 实测（`StatementBudgetIT`，开 / 关）：`LEDGER_POST` 子流程自身 5 → 2（含根流程的事务 7 → 5）、根流程 6 → 5、`LEDGER_REVERSE` 10 → 10、`ORDER_PLACE` 13 → 11、`ORDER_SHIP` 16 → 13（评审前 12，见下）、
  带幂等键的根流程 4 → 3、按已知版本更新 4 → 4、`HoldLock` 3 → 3；开关关时与 16p-1 逐项相同（`StatementBudgetWithoutHeldWritesIT`）。
- 做法：缓冲随事务（`R2dbcStorageEngine` 的最外层事务）；缓冲中只有插入时随没有时限的平台查询以 `WITH … SELECT * FROM (<查询>) jabiz_m WHERE (<各部分计数之和>) >= 0` 发出（通常的计划中是先于查询的一次性的门）；
  缓冲的更新 0 行时在其位置以 `jabiz_stale_<n>` 的转换失败中止语句，回滚后再读给出原来的 404 / 409；子流程的操作号由根流程的插入预取（至多 8 个，按 `CallProcess` 步骤数）。
- 与计划不同之处：①应急开关关时回到 16p-1（验收标准），不是 P-8 所写的逐条执行（逐条执行仍是测试钩子）。②子流程的 `op_process` 能缓冲靠根流程预取操作号（计划未写如何在不发语句时取得号码）；
  未调用的子流程留下空号。③时态实体的时间线读取按声明的表判断（明细总与版本同时写出），不按文本中的 `op_process_item`。④阻塞步骤与 `inNewTransaction` 之前也写出（计划未列）：
  阻塞步骤可能调用外部系统，不应在一个注定失败的写入之后执行。⑤有时限的查询（数据视图）从不携带缓冲，先单独写出（评审 M2）。⑥模板一律先写出（计划只写按表名判断）。
  ⑦启动检查记下 schema 中视图读的表，并把 `op_process`、`op_process_result` 加入查找其他触发器的共享表。⑧`DictionaryRegistry.databaseDictionaries` 改经存储引擎，新增 ArchUnit 规则。
- **独立评审的修正**（中 2、低 7）：M1 一次性的门取决于计划（规划器证明查询为空时丢掉条件），缓冲中有更新时从不携带、单独写出（检查项在选择列表中，总会执行）；
  M2 有时限的读取不携带（时限与 503 只属于读取），`ORDER_SHIP` 因此 12 → 13、`LEDGER_REVERSE` 9 → 10；L1 只认确切的 `jabiz_stale_N` 消息与函数；L2 更正快照与外键检查的说明；
  L3 之后的步骤才冲突的缓冲写入单独报告；L4 `op_process`、`op_process_result` 的触发器只停止缓冲（`holdsShared`），不影响 16p-1 的合并；L5 ArchUnit 规则移到 `PlatformArchRules`，检查全部类与子类型、更多入口；
  L6 驱动的预备语句缓存缺省无上限，现缺省 256（`jabiz.storage.prepared-statement-cache-queries`）；L7 同一事务中再开始的根流程替换剩下的预取号，子流程只取大于父流程的号。
  新增测试见 D46 ⑫；QuizBuks 的预估不变（提交锁内的读取都在缓冲为空时，7 条）。
- 示范压测（同一 jar，开关关 / 开交替各两轮；评审之前测得，`ORDER_SHIP` 当时 12 条）：发货约 67.4 → 71.4 次 / 秒（+6 %）、p50 147 → 139 ms，下单 71.7 → 75.4 次 / 秒（本机 CPU 饱和、发货不在热门锁上）；
  QuizBuks 提交的发布锁内 14 → 7 条（预估），每个热门发布约 50 次 / 秒很可能达到、1.3 倍余量不确定，以 Q10 应用分支上的重测为准（`docs/perf/phase-16p-statements.md`）。
- 测试：`HeldWritesIT`（23，评审后）与开关关时的同一组；`WriteCombiningIT`、`IntegrityIT`、`ForeignTriggersIT`、`DictionaryRegistryIT`、`HoldLockIT`、`ProcessEngineIT`、`ImportIT`、`StatementBudgetIT` 各在开关关时再跑一次
  （`…WithoutHeldWritesIT`）；`ScenarioWithoutHeldWritesTest` 在开关关时回放全部场景并与同一快照比较；runtime 单元测试 `WriteBatchTest`（更新的部分、门、分块）、`R2dbcStorageEngineStatementsTest`、`TransactionStateTest`。

**16p-1 实施说明**（详见 D46 的"实现说明（16p-1）"与 `docs/perf/phase-16p-statements.md`）：
- 实测：`LEDGER_POST` 子流程 27 → 5、根流程 28 → 6、`LEDGER_REVERSE` 30 → 10、`ORDER_SHIP` 47 → 16、`ORDER_PLACE` 29 → 13、按已知版本更新 8 → 4（更新本身 3 → 1）、`HoldLock` 4 → 1、带幂等键的根流程 7 → 4（`StatementBudgetIT`，确切值）；
  示范压测发货约 52 → 77 次 / 秒、p50 205 → 129 ms。
- 与计划不同之处：①T5 的合并读取不经 `to_jsonb` 还原，改为各读取的列按编号连接（`VALUES` 加 `LEFT JOIN`），类型由驱动按原样解码；等价性以对应用每个数据视图的比较测试（`WriteCombiningIT`）代替 jqwik 属性测试。
  ②T4 的合并：每个变更的未知目标一条，一次提交中两个以上未知的（插入的）目标先一起预取。③T7 之外，不在读集中的普通实体更新同样把更新、审计与事件合成一条（3 → 2）。
  ④按已知版本更新的审计与事件以 `jsonb_populate_record` 随更新写出（`String` 参数在 `INSERT … SELECT` 中不能按列推断类型）。⑤`queryMany` 读主引擎，不读副本。
  ⑥`LEDGER_POST` 的"检查维度与来源"与"读科目"两个步骤合成一个（`CheckPosting`）。⑦新增观测 `jabiz.process.statements`。⑧计划中的分支名 `1.2/phase-16p1-statement-cost` 改为 `1.2/phase-16p1-ledger-post-local`。
- 测试：`StatementBudgetIT`（9 个预算）、`WriteCombiningIT`（17：时态插入的重复主键、同一提交的重复、只写一次、声明的唯一约束与重复主键的映射、多行分录的平衡触发器 `JZ002`、合并与逐条写出的审计逐行相同、
  引用的缺失与删除、写集与读集、只从默认视图复用、先读后删再引用、按已知版本更新的 409 / 404 / 违规 / 审计前值 / 失效、每个数据视图的合并读取等价、恒假条件不发语句）、
  `HoldLockIT` 新增 2（短上限之后事务的上限照旧、并发的重复幂等键受同一语句先设的上限约束）、`MetaModelConsistencyCheckerIT` 新增 1（其他触发器 → 告警且不合并）、`ObservabilityIT`（新指标）、
  runtime 单元测试 `WriteBatchTest`、`R2dbcStorageEngineStatementsTest`、`TransactionStateTest`、core `QueryCompilerTest`（恒假条件）；断言语句文本的 IT 改用 `SqlStatementLog.writing / mutatedTables / insertedTables`（识别 `WITH` 中的子语句）。
  封存与校验（`IntegrityIT`）、Outbox、幂等（`ProcessEngineIT`）、唯一性（`TemporalUniqueAndScopeIT`）、导入的保存点（`ImportIT`）与全部场景回放照旧通过（写入现在都经合并），场景快照不变。
- **独立评审的修正**（无严重或高的问题）：M1 审计的 `changes` 恢复以紧凑文本绑定（列是 `text`；曾误存为 `jsonb` 的规范文本），两条路径都断言确切文本；
  L1 字典读取经存储引擎（同一提交中新加的字典项可用），事务中读到的字典项不缓存；L2 一条语句中各表按登记顺序写出（`WITH … RETURNING 1` 由主查询依次读取），
  后面变更以非数据库错误失败时先写出之前的行，最早的冲突优先；L3 有平台之外的触发器（schema、替代表、共享表）时不复用读到的实例，`inNewTransaction` 结束后挂起的事务忘掉全部；
  L4 新事务中不带 `TransactionLockTimeout`；L5 触发器检查覆盖替代表与共享表；L6 新增并发的普通唯一索引与 D6 竞争、合并写入后的封存与篡改发现、按已知版本更新的审计与事件与逐条写出逐字段相同（含敏感与 `auditMasked`）、
  保存点回滚后的引用 `REFERENCE_NOT_FOUND`（引擎层的保存点，导入所用的同一机制）；I1 插入也计入 10 000 的上限；I2、I3 的局限写入 D46；I4 `jabiz_xact_lock` 设 `search_path = pg_catalog`（V40 尚未合并，原地修改）。
  `AdmissionGatePropertyTest` 的偶发失败属 16o，另由 `1.2/fix-admission-gate-order` 修正。
- 已知限制：按已知版本更新以变更中的主键原样查读集（主键以另一种形式给出时照旧先读，只是不省语句）；一个事务至多记 10 000 个读到的实例；合并的读取只在各读取的查询时限相同时合成一条。

**目标**：每次流程执行的**往返语句数**大幅减少，而每一项保证不变。Q10a 测得锁内每条语句约 0.78 ms，其中约 0.70 ms 是客户端往返（数据库执行合计只占锁内时间的约 15 %），
吞吐 ≈ 1 /（锁内语句数 × 往返）。所以本阶段只减少语句，不减少写入的行：同样的版本行、操作明细、审计、事件与幂等结果，在同一事务内写入。

**现状：逐条清单**（在 `961b4b3` 上测得：本机 PostgreSQL 16，专用库开 `log_min_duration_statement = 0`，运行 `LedgerEnhancementsIT`、`CommerceIT`，按事务整理语句日志；与 Q10a 的 27 条一致）

1. **`LEDGER_POST` 作为子流程**（QuizBuks 提交的形态：2 条分录、2 个以实体为来源的维度（用户、发布）、1 个来源单据（会话））：**27 条**。

| # | 语句 | 条数 | 为什么存在 | 类别 |
|---|---|---|---|---|
| 1 | `SELECT nextval('op_process_seq')` | 1 | 子流程的操作号（`ProcessSequence`） | 操作记录 |
| 2 | `INSERT INTO op_process` | 1 | 子流程本身是一次操作（D11 第 1 条） | 操作记录 |
| 3 | `pg_advisory_xact_lock_shared('jabiz.ledger.accounts')` | 1 | 科目层级锁：过账与"科目改为汇总"不互相越过（D24，`LedgerAccountCheck`） | 完整性 |
| 4 | 维度取值核对：每个本次用到、以实体为来源的维度一条（字典维度经 `DictionaryRegistry` 的缓存，0 条） | D（QB 2） | `LEDGER_DIMENSION_INVALID` | 校验 |
| 5 | 来源单据存在：经来源实体默认视图的 `findById` | S（QB 1） | `LEDGER_SOURCE_NOT_FOUND` | 校验 |
| 6 | 读科目：`QueryEntities`，`account_code IN (…)` | 1 | 科目存在、启用、非汇总 | 校验 |
| 7 | 交易：读该实例的全部版本（时间线） | 1 | 新实例"是否已存在"（`TemporalWriter.insert`） | 完整性（写前检查） |
| 8 | 交易：`INSERT INTO entity_registry` | 1 | 时态实例登记，其他表的外键目标（D4） | 完整性 |
| 9 | 交易：`INSERT INTO ledger_transaction_version` | 1 | 数据本身 | — |
| 10 | 交易：`INSERT INTO op_process_item` | 1 | 操作明细（历史、撤销，D4） | 操作记录 |
| 11 | 交易：`INSERT INTO sys_audit_record` | 1 | 审计（D27 第 1 条） | 审计 |
| 12 | 交易：`INSERT INTO sys_outbox_event`（`publishChanges`） | 1 | 实体变更事件（D14 第 4 条） | 事件 |
| 13 | 每条分录：引用 `transactionId` 存在（重读刚插入的交易，经交易视图及其数据期限范围） | N | `REFERENCE_NOT_FOUND` | 校验 |
| 14 | 每条分录：引用 `accountId` 存在（重读第 6 条刚读过的科目） | N | 同上 | 校验 |
| 15 | 每条分录：时间线 | N | 同第 7 条 | 完整性（写前检查） |
| 16 | 每条分录：`entity_registry`、`ledger_entry_version`、`op_process_item`、`sys_audit_record` | 4N | 同第 8–11 条 | 完整性、数据、操作记录、审计 |
| — | 封存（D27 第 4 条） | 0 | 由任务 `INTEGRITY_SEAL` 事后按"有没有条目"封存，不在写入路径上 | 封存 |
| — | 借贷平衡 | 0 | `LedgerPosting.validate` 在内存；数据库的延迟约束触发器在 `COMMIT` 时逐行再查（不是往返） | 完整性 |
| — | 只写一次、只追加触发器 | 0 | 唯一索引与 `BEFORE UPDATE/DELETE` 触发器，插入时不发额外语句 | 完整性 |
| — | 幂等结果 | 0 | 子流程不写（D11 第 1 条） | 幂等 |

   公式：子流程 = 10 + D + S + 7N（QB：10 + 2 + 1 + 14 = 27）；根流程再加设 `lock_timeout` 1 与 `COMMIT` 1 = 12 + D + S + 7N（实测 N=2 时 26，N=2、S=1 时 27，N=4、D=1 时 41）。
   **27 条 = 写入 14 条（`op_process` 1、交易 5、分录 8，每行一个往返）+ 序号 1 + 科目锁 1 + 校验读取 4 + 写前的重复检查与重读 7（第 7、13–15 条）。**

2. **平台提交路径的每一种写入**（`DatasetEntityManager`、`TemporalWriter`、`VersionAppender`、`TemporalStore`、`AuditRecorder`、`Outbox`、`OperationRecorder`）：

| 情形 | 语句 | 各自为什么 |
|---|---|---|
| 根流程开始 | 设 `lock_timeout` 1、`nextval` 1、`INSERT op_process` 1 | 事务内一切锁等待有上限（06 §4.1）；操作号；D11 第 1 条（带幂等键时，并发的重复请求在这里的唯一约束上等待，D11 第 4 条） |
| 子流程开始 | `nextval` 1、`INSERT op_process` 1 | 同上 |
| `HoldLock` | `current_setting` 1、`set_config` 1、取锁 1、恢复 1 | 只对这一条锁语句用步骤或执行选项的等待上限，之后恢复事务的上限（14o、16k） |
| 普通实体插入 | 每个写入的引用字段 1 + `INSERT` 1 + 审计 1 + 事件 0/1 | 引用存在（经目标默认视图的范围）；D27；D14 |
| 普通实体更新 | **先读** 1 + 改动的引用字段各 1 + `UPDATE … WHERE version = :v` 1 + 审计 1 + 事件 0/1 | 先读取得版本、前值（审计）、状态（生命周期与守卫）、范围；CAS 防并发 |
| 普通实体删除 | 先读 1 + 每个指向它的引用 1 + 保留与保全 0–2 + 删除 1 + 审计 1 + 事件 0/1 | `STILL_REFERENCED`、D27 第 5 条 |
| 时态插入 | 引用各 1 + **时间线** 1 + 唯一约束（每组值：大小写折叠 0/1、咨询锁 1、查 1，D6）+ `entity_registry` 1 + 版本行 1 + 明细 1 + 审计 1 + 事件 0/1 | 同上；D6 |
| 时态更新 | 时间线 1 + 改动的引用各 1 + 唯一约束（只在改到约束字段时）+ 版本行 1 + 明细 1 + 审计 1 + 事件 0/1；每个变基副本再加版本行、明细、审计各 1 | D1 的变基需要全部版本 |
| `PublishEvent` | `INSERT sys_outbox_event` 1 | D14 第 2 条：与业务写入同一事务 |
| 幂等结果 | `INSERT op_process_result` 1 | D4 第 3 条（只在带 `Idempotency-Key` 的根流程） |
| 条件为空的查询 | 1（`… AND 1 = 0`） | 无（`QueryEntities` 的 `In` 为空列表时照样发语句） |
| `COMMIT` | 1 | — |

3. **示范 `ORDER_SHIP`**（`app`；取订单锁、读订单、行与库存，两个时态实体的更新，以子流程 `LEDGER_POST` 记销售：2 条分录、来源为订单、无维度）：**47 条**（含 `COMMIT`）：
   根流程开始 3、`HoldLock` 4、读 3、`LEDGER_POST` 25、读客户与客户账户 2（后者条件为空：`1 = 0`）、库存更新（时间线、版本、明细、审计）4、订单更新（同上 + 事件）5、`COMMIT` 1。
4. **QuizBuks 提交**（Q10a §4.2，取得发布锁之后到 `COMMIT`）：**48 条**——恢复超时 1、重读会话、计数、卡片 3、钱包锁 4、读钱包 1、`LEDGER_POST` 27、事件 1、
   写会话、计数、钱包（普通实体：先读、更新、审计）9、幂等结果 1、`COMMIT` 1。开始的锁内 12 条：恢复超时 1、读 3、插入会话（2 个引用检查、插入、审计）4、计数（先读、更新、审计）3、`COMMIT` 1。

**设计**

不变的约束（每一项都有测试，见"测试"）：借贷平衡（写前校验 + 提交时的延迟触发器）、科目与维度与来源的校验及其错误码、科目层级锁的顺序（锁在读科目之前）、只写一次、只追加触发器、
审计记录的内容（同样的行、同样的前后值与遮蔽）、封存与校验（D27）、Outbox 与业务写入同一事务、幂等（D4、D11 第 4 条）、唯一性"取锁之后的新语句再查"（D6）、违规一次报全（D11 第 6 条）。

分两步做，中间实测（见 P-2）：**16p-1** 只改单个步骤或单次提交之内的做法（局部、各自可单独回退）；**16p-2** 让写入在事务内缓冲，跨步骤与提交合并到下一条必须发出的语句上。

**16p-1：局部的减少**

- **T1 `HoldLock` 一条语句**：
  - 等待上限与事务已设的 `lock_timeout` 相同（没有步骤与执行选项的更短上限，最常见）时，只发取锁语句。事务的上限由执行器在开始时设定并放进 Reactor 上下文，`HoldLock` 不再读 `current_setting`。
  - 上限更短时，调用新的平台函数 `jabiz_xact_lock(key text, shared boolean, timeout text)`（迁移 `V40__xact_lock.sql`，plpgsql：读当前值、`set_config(…, true)`、取锁、恢复，一条语句之内按顺序执行）。
    超时照旧是 SQLSTATE 55P03 → 409 `busy()`；超时时事务已中止，恢复与否无关。
  - 省：每个 `HoldLock` 3 条（QB 钱包锁 3 条，发布锁之后的恢复 1 条在锁内）。
  - 风险：低。函数要随平台迁移进入每个 schema（测试的独立 schema 同样由 Flyway 建）。
  - 测试：`HoldLockIT` 原有用例（共享与排他、步骤上限 409、执行选项的上限）+ 新增"短上限的锁之后，事务中的行锁等待仍用事务的上限"（证明恢复了）+ 语句预算。
- **T2 操作记录一条语句**：
  - 根流程：`INSERT INTO op_process (…) SELECT nextval('op_process_seq'), … FROM (SELECT set_config('lock_timeout', :t, true)) s RETURNING process_seq_id`（子查询中的易变函数先于插入执行）；子流程：`nextval` 写进 `INSERT … RETURNING`。
  - 只在使用缺省的 `DatabaseProcessSequence` 时这样做；应用替换了 `ProcessSequence` Bean 时照旧两条。
  - 省：根流程 2 条，子流程 1 条（QB 的 `LEDGER_POST` 在锁内省 1 条）。
  - 风险：并发的重复幂等请求在这条语句的唯一约束上等待，等待须受同一语句先设的 `lock_timeout` 约束。测试：`ProcessEngineIT` 的并发重复请求（第一个提交后第二个重放、第一个回滚后第二个执行）+ 等待上限。
- **T3 时态插入不先读时间线**：
  - 新实例不可能已有版本，除非主键重复：`entity_registry` 的主键（以及只写一次实体的主键唯一索引、`(主键, version_no)` 唯一约束）在数据库中保证这一点。
    插入不再读时间线，`entity_registry_pkey` 的冲突映射为今天同样的 `ConcurrentUpdateException`（"already exists"，409）。只对 `INSERT`；更新、删除、取消预定照旧读时间线（D1 的变基需要全部版本；见 P-4）。
  - 省：每个时态插入 1 条（`LEDGER_POST` 3 条）。
  - 风险：错误来自数据库而不是写前检查；保存点内（导入）同样只回滚到保存点。测试：以已有主键插入 → 同样的 409 与响应体；同一提交中两个相同主键；导入中一行重复只拒该行。
- **T4 引用检查复用本事务的读写**：
  - 不再查：目标是本事务中经平台**插入**的（写集），或本事务中经**目标的默认数据视图、同一范围、同一时间切片**读到的（读集：`LoadEntity`、`QueryEntities`、`DatasetEntityManager` 的读取登记实例的主键）。
    读集只记"存在且在范围内"，任何对该实例的平台写入使之失效。数据期限经引用的范围（`withinDataPeriod("引用字段", …)`）不复用，照查。
  - 其余的：同一次提交中的全部引用检查合成一条语句（每个目标一支 `= ANY(:ids)`，`UNION ALL`），缺少的照旧一次报全。
  - 省：`LEDGER_POST` 4 条（交易是写集、科目是读集）；QB 开始 1–2 条（发布与版本若在本事务中经默认视图读过即 0）。
  - 为什么不弱化：今天的引用检查也不锁目标行（READ COMMITTED），保证的是"目标在本事务的某条语句中存在且在范围内"；本事务中更早的读取同样满足它，之后的并发删除今天同样看不到。
    科目层级的竞态仍由科目锁与 `LedgerAccountCheck` 防住（锁在读科目之前，不变）。
  - 测试：目标不存在、被删除、在调用者范围之外、在数据期限之外 → 照旧 `REFERENCE_NOT_FOUND`；读集来自另一个视图或另一个范围时不复用；本事务先读后删再引用 → 照旧拒绝。
- **T5 校验读取合成一条**：
  - 新增 `DatasetEntityManager.queryMany(List<读取>)`：每个读取照旧由 `QueryCompiler` 编译（范围、数据期限、逻辑删除、时间切片都不变），
    包成 `SELECT :k AS jabiz_q, to_jsonb(r) AS jabiz_row FROM (计划) r`，以 `UNION ALL` 一条语句执行，按 `jabiz_q` 分开后经 `FieldValueCoercer` 还原为实例。
  - `CheckPosting` 与"读科目"合成一个步骤：全部维度的取值、来源单据与科目一条语句（错误码与报告方式不变：每个维度、每条分录各自报告）。
  - 科目锁**仍是单独、在前的一条**：同一语句的快照在语句开始时取得，若在语句中等锁，读到的是等锁之前的科目，会让"科目改为汇总"越过过账。
  - 平台步骤 `QueryEntities.all(…)`（多个读取一个步骤）同样开放给应用（QuizBuks 的锁内重读可以用它，不在本阶段）。
  - 省：D + S 条（QB 3 条）。
  - 风险：经 JSON 还原的类型（`numeric` 的小数位、`timestamptz`、`uuid`、数组、`jsonb` 的多语言文本、敏感与遮蔽字段）。测试：jqwik 对每种语义类型比较"直接读"与"经 `queryMany` 读"得到的实例完全相同；
    `LedgerEnhancementsIT` 的维度与来源用例照旧通过。
- **T6 一次提交的写入合成一条**（`commitBatch` 之内）：
  - 一次 `commitBatch` 的全部读取（时间线、引用、唯一约束的锁与查询、保留检查）照旧先发；全部插入行（`entity_registry`、版本行、普通实体的行、`op_process_item`、`sys_audit_record`、`sys_outbox_event`）
    收集起来，以**一条**语句写出：每张表一个多行 `INSERT … VALUES (…), (…)`（行序即登记顺序，自增的 `record_no` 顺序因此不变），多张表用数据修改的 CTE 连成一条。
    非延迟的外键在语句结束时检查（同一语句中先登记的 `entity_registry` 行可见）；平衡触发器照旧在 `COMMIT` 时逐行执行。
  - 绑定参数超过 30 000 个时分成多条（PostgreSQL 上限 65 535）。
  - 冲突映射：按约束名映射回当初的那一处（声明的唯一约束 → 400 `UNIQUE_VIOLATION`、`entity_registry_pkey` → 409、`(主键, version_no)` → 409 stale），与逐条执行时相同。
  - 启动检查 `METAMODEL` 增加一项：批量写入的表上除平台的触发器（只追加、账本平衡）外若另有触发器，该实体不合并写入（告警），因为别的触发器可能依赖逐条执行的顺序。
  - 省：`LEDGER_POST` 交易 5 → 1、分录 8 → 1（T3、T4 之后），共 11 条；`ORDER_SHIP` 的库存与订单更新（时态）各省 2、3 条（时间线照读，版本、明细、审计与事件合成一条）。
  - 风险：最大的一项局部改动（`TemporalStore.append`、`VersionAppender`、`AuditRecorder`、`Outbox`、`OperationRecorder` 改为"产出行"，由提交写出）。测试见下：审计内容逐行相同、封存与校验、只追加触发器、平衡触发器、冲突映射、场景快照不变。
- **T7 普通实体按已知版本更新（不先读）**：
  - 更新的实例在本事务中经平台读过（读集中有完整状态与版本），且写入视图的范围能在内存中判断（`DatasetEntityManager.withinScope`）时，以读集中的状态为"当前"：
    不再先读；`UPDATE … WHERE pk = :id AND version = :v` 与审计、事件合成一条（`WITH u AS (UPDATE … RETURNING 1), a AS (INSERT INTO sys_audit_record … SELECT … FROM u) …`），**只有更新成功时才写审计与事件**。
  - 为什么等价：每次平台写入都使版本加一，普通表只经 `DatasetEntityManager` 写入（模板只读；启动检查与 ArchUnit 保证没有别的写入途径），所以版本相同即状态相同；
    生命周期、守卫、不可变字段、检查与审计前值都按这个状态计算，与先读的结果相同。
  - 失败路径：CAS 更新 0 行时再读一次，区分今天的 404（已删除或不在范围内）与 409（版本不同），响应与今天相同。
  - 读集的实例在本事务中被平台写过即失效；敏感字段若不在读取结果中，该实例不进读集（照旧先读）。
  - **时态实体不做**：当前版本的版本号不一定是最大的版本号（追溯更正在过去生效、版本号更大），"读到的版本 + 1"可能冲突，变基也需要全部版本（见 P-4）。
  - 省：每次更新 2 条（QB 写会话、计数、钱包 9 → 3）。
  - 测试：并发修改（另一事务在读取与提交之间更新）→ 同样的 409；已删除 → 404；非法迁移、守卫、不可变字段 → 同样的违规；审计前值与逐条执行时相同；读集失效（本事务先写后再更新）。
- **T8 条件恒假的查询不发语句**：`In` 为空列表等在编译时即为假的条件直接返回空结果。省：`ORDER_SHIP` 1 条（QB Q10a §5.2 提到的 `1 = 0`）。测试：`QueryCompiler` 单元测试 + IT。

**16p-2：事务内写缓冲**

- **T9 写缓冲**（`R2dbcStorageEngine`，事务的 Reactor 上下文中）：T6 的"一次提交的行"扩大为"整个事务中尚未写出的行"：
  - **可缓冲**：T6 的各表、子流程的 `op_process`、`PublishEvent` 的事件、幂等结果、T7 的按已知版本更新（连同其审计与事件，写出时逐个核对更新行数）。
  - **不缓冲**：根流程的 `op_process`（并发的重复幂等请求要尽早在唯一约束上等待）、`sys_event_consumption`（D14 第 3 条：重复投递要在主键上等待）、编号（`AssignNumber`、`NumberSequence`）与其他平台记录、
    经 `DatabaseClient` 直接执行的语句（现有：`DictionaryRegistry`、`DatabaseProcessSequence`、启动时的检查；它们执行前先写出缓冲，ArchUnit 规则限定 `DatabaseClient` 的使用者）。
  - **写出规则**：下一条必须发出的语句若读或写缓冲中的表（按编译出的计划与写入的表名判断），先单独写出；否则缓冲的行作为前置 CTE 随这条语句一起发出（取锁语句、读别的表的查询、更新别的表）。
    保存点之前与之内（`inSavepoint`：建立前写出，释放前写出，回滚时丢弃保存点之后缓冲的行）、`COMMIT` 之前一定写出。
  - **错误**：写出时的冲突按 T6 的映射报告同样的错误码；日志写明行来自哪个步骤。
  - **应急开关**：`jabiz.storage.write-batching.enabled=false` 回到逐条执行（同一份代码，只是每次登记行都立即写出），也用于等价性测试。
  - 省（16p-1 之后）：QB 提交 16 → 9、开始 7 → 5–6；`LEDGER_POST` 子流程 5 → 2（取科目锁时带上子流程的 `op_process`，读取 1 条，写入随父流程的下一条语句）。
  - 风险：横切存储层，最难调试。缓解：开关、等价性测试（全部场景回放开与关逐字段相同）、写出规则只按表名判断（保守）、ArchUnit。

**不做的**

| 想法 | 为什么不做 |
|---|---|
| 跨事务缓存科目、维度取值 | 科目可变（启用、汇总、删除），维度取值的实例可删除；多实例下缓存的失效需要 `LISTEN/NOTIFY` 或每次再查一次版本（又是一条语句）。合并后锁内的读取只剩 1 条，缓存最多再省这 1 条。维度定义本来就是 Bean；字典已有缓存与失效规则，不变 |
| 时态更新不读时间线 | 见 T7：版本号与变基需要全部版本；以后可按"只读当前版本与最大版本号"缩小，另行决定（P-4） |
| R2DBC 管线（不等回答就发下一条） | 驱动的行为与错误顺序不受平台控制；T6、T9 已用一条语句拿到同样的效果，且语义清楚 |
| `unnest` 数组代替多行 `VALUES` | `changed_fields` 是每行一个 `text[]`，`unnest` 会把二维数组展平；多行 `VALUES` 与今天的单行插入类型绑定相同。见 P-5 |
| 把科目锁并进读科目的语句 | 快照在语句开始时取得（见 T5），会削弱 D24 的层级保证 |

**预估的收益**（方法同 Q10a §6：锁内每条语句约 0.70 ms 往返 + 数据库执行；数据库执行不变——写入的行一样多）

| 流程 | 现在 | 16p-1 后 | 16p-2 后 |
|---|---|---|---|
| `LEDGER_POST` 子流程（QB 形态） | 27 | 5（`op_process` 1、科目锁 1、合并读 1、交易 1、分录 1） | 2 |
| `LEDGER_POST` 根流程（2 条、1 个维度、来源，含 `COMMIT`） | 28 | 6 | 5 |
| `ORDER_SHIP`（含 `COMMIT`） | 47 | 16 | 12 |
| QB 提交：锁内 | 48 | 16 | 9 |
| QB 开始：锁内 | 12 | 6–7 | 5–6 |

QB 提交锁内 48 → 16（16p-1）的明细：恢复超时 1 → 0（T1）、重读 3 → 3（应用）、钱包锁 4 → 1（T1）、读钱包 1、`LEDGER_POST` 27 → 5（T2–T6）、事件 1、写会话、计数、钱包 9 → 3（T7）、幂等结果 1、`COMMIT` 1。
16p-2 再把事件、三次更新、幂等结果与 `LEDGER_POST` 的写入合成 `COMMIT` 前的一条：3 + 1 + 1 + 2 + 1 + `COMMIT` 1 = 9。

| | 每次完成的锁内时间（开始 + 提交） | 预估吞吐（单个热门发布） |
|---|---|---|
| 现在（R1，实测） | 12.0 + 37.5 = 49.5 ms | 约 20 次 / 秒 |
| 16p-1 | 约 6.5 + 16.5 = 23 ms | **约 38–43 次 / 秒** |
| 16p-2 | 约 5.5 + 12 = 17.5 ms | **约 50–57 次 / 秒**（模型，未实测） |
| 16p-2 + 锁拆分（Q10a §6.5） | max(5.5, 12) ms | 约 80 次 / 秒（理论上限，锁外工作与 CPU 会先成为瓶颈） |

- 每次完成的全部语句（Q10a：约 130 条，含读者与事件消费）同样减少，数据库与应用的 CPU 随之下降；Q10a §8 显示 CPU 饱和时吞吐会减半，所以真实的收益可能大于模型。
- 大语句（一条写十几行）的数据库执行时间比一条单行插入长，模型按"数据库执行不变"估计，偏乐观约 1–2 ms；**以 Q10 的压测为准**。
- 16p-2 若实测达到约 50 次 / 秒，QuizBuks 的锁拆分可能不再需要（P-10）。

**模块与类**

| 模块 | 类 / 文件 | 改动 |
|---|---|---|
| runtime | `process.steps.HoldLock`、`process.ProcessExecutor`、迁移 `db/jabiz/V40__xact_lock.sql` | T1、T2 |
| runtime | `operation.OperationRecorder`、`process.DatabaseProcessSequence` | T2（`INSERT … RETURNING`）、T9（行产出） |
| runtime | `TemporalWriter`、`temporal.TemporalStore`、`temporal.VersionAppender` | T3、T6 |
| runtime | `DatasetEntityManager`（`verifyReferences`、`update`、`queryMany`、读集与写集）、`process.ChangeSetCommitter` | T4、T5、T6、T7 |
| runtime | `audit.AuditRecorder`、`event.Outbox` | 产出行而不是直接执行（T6、T9） |
| runtime | `storage.StorageEngine`、`storage.R2dbcStorageEngine`（新 `WriteBatch`：多行与 CTE 的渲染、绑定分块、约束名映射；T9 的事务缓冲、保存点） | T6、T9 |
| runtime | `query.QueryCompiler`（恒假条件） | T8 |
| runtime | `ledger.CheckPosting`、`ledger.LedgerProcesses`（合并的校验读取步骤） | T5 |
| runtime | `process.steps.QueryEntities`（`all(…)`） | T5（开放给应用） |
| runtime | `entity.MetaModelConsistencyChecker`（批量写入的表上的其他触发器）、ArchUnit（`DatabaseClient` 的使用者） | T6、T9 |
| runtime | `observability.PlatformObservations` | 观测 `jabiz.process` 增加每次的语句数（分布，标签只有流程名，D16） |
| app 测试 | `it.fixture.SqlStatementLog`（按连接与事务分组）、`it.process.StatementBudgetIT`（新） | 语句预算 |
| app | `loadTest`：`LOAD_SHIP=yes`（下单后发货，发货过账） | 示范压测 |
| docs | 09 D46；06 §3.1、§4.1；04 §2（插入靠登记表主键）；03（`queryMany`、读集）；11 §1（`LEDGER_POST` 的语句）；21 §1（审计与数据同一语句写出，仍同一事务）；13；`docs/perf/phase-16p-statements.md`；CLAUDE.md；ROADMAP | — |

**测试**

- **单元（core、runtime）**：`HoldLock.timeout` 与"相同上限不设"；`WriteBatch` 的 SQL 渲染（多行、CTE、显式 NULL 的类型、绑定分块的边界、表与列只来自元数据并经 `SqlIdentifiers.require`）；
  约束名映射（每种约束 → 原来的异常与错误码）；读集（拷贝不可变、失效、范围判断、跨视图不复用）；`queryMany` 的还原（jqwik：每种语义类型、NULL、敏感字段，与直接读取相同）；`QueryCompiler` 恒假条件。
- **保证仍成立的 IT（真实 PostgreSQL，BlockHound 开）**：
  1. 借贷不平：`LEDGER_POST` 422（`LedgerIT` 原有）；测试钩子绕过写前校验写入不平的多行分录 → 提交时 `JZ002`（证明延迟触发器对多行插入照样逐行生效）。
  2. 科目不存在、停用、汇总；维度取值无效（每个维度、每条分录各自报告）；来源不存在——错误码与参数逐项与现在相同（`LedgerEnhancementsIT`、`LedgerMultiCurrencyIT`、`LedgerPropertyIT` 原有用例）。
  3. 科目层级的竞态：过账与"科目改为汇总"并发（原有用例）照旧不互相越过。
  4. 只写一次：更新、删除、撤销 422 `WRITE_ONCE`；重复主键插入 409（经数据库约束）。
  5. 只追加：`AppendOnlyGuardIT` 断言时态表上没有 `UPDATE` / `DELETE`（语句判断改为识别 CTE 中的子语句）。
  6. 审计内容：同一组写入在开关开与关时的 `sys_audit_record` 逐行相同（除 `record_no` 的绝对值；顺序相同），敏感字段只有 `***`。
  7. 封存：批量写入后 `INTEGRITY_SEAL` 与 `INTEGRITY_VERIFY` 通过；改动一行后校验照旧发现。
  8. Outbox：流程失败时没有事件；成功时事件恰好一次投递（`OutboxDelivererIT` 一类原有用例）；16p-2 中事件随缓冲写出、回滚时没有。
  9. 幂等：重放、并发的重复请求（第一个提交后重放、回滚后执行）、结果行存在；16p-2 中结果行随最后一条写出。
  10. 唯一性（D6）：时态实体的并发唯一冲突照旧 400 `UNIQUE_VIOLATION`；普通实体的唯一索引冲突映射不变。
  11. 按已知版本更新：并发修改 409、已删除 404、违规照旧、读集失效。
  12. 保存点（16p-2）：导入中失败的行回滚其缓冲的行，成功的行照常写入（`ImportIT` 原有用例 + 新增"失败行之前已缓冲的审计不留下"）。
  13. 等价性（16p-2）：全部场景回放（`ScenarioTest`）在开关开与关时快照逐字段相同。
- **语句预算（回归）**：`StatementBudgetIT` 用 `SqlStatementLog` 按事务计数，断言**确切的条数**（失败时列出语句，改变须有意识地更新预算）：
  `LEDGER_POST` 根流程（2 条分录、1 个实体维度、1 个字典维度、来源）、`LEDGER_POST` 子流程、`LEDGER_REVERSE`、`ORDER_SHIP`、`ORDER_PLACE`、一个普通实体按已知版本更新的测试流程、
  `HoldLock` 有与没有更短上限、带幂等键的根流程；16p-1 与 16p-2 各一组数字（开关关时为 16p-1 的数字）。
- `HoldLockIT`、`ProcessEngineIT`、`ProcessAdmissionIT`、`JobItemsIT`、`ImportIT`、`ObservabilityIT`、场景回放照常；`./gradlew check`（含 `platformCheck`、ArchUnit、BlockHound、覆盖率）通过；
  涉及 SQL 生成，完成后 `/code-review` 与 `/security-review`。
- **示范压测**（不在 `check` 中）：`app` 的 `loadTest` 增加 `LOAD_SHIP=yes`（下单、发货，发货过账），16p 之前、16p-1、16p-2 各测一次 `ORDER_SHIP` 与 `ORDER_PLACE` 的吞吐与 p95，
  并以语句日志统计每个事务的语句数，报告 `docs/perf/phase-16p-statements.md`。QuizBuks 在 Q10 的应用分支上照 Q10a §8 的方法重测（验收在那里判定）。

**风险**

- **写入路径的改动面大**（T6、T9）：所有时态与普通实体的写入都经过它。缓解：分两步、开关、等价性测试、语句预算、场景快照。
- **错误出现的位置变化**：批量或缓冲写出时，冲突在写出那条语句上出现；错误码与响应不变，日志的"失败步骤"可能是写出的那一步（日志另写行来自哪一步）。
- **读集的正确性**（T4、T7）依赖"普通表只经平台写入、每次写入版本加一"：有别的写入途径（运维脚本在事务中途写同一行）时，CAS 照样拒绝不一致的更新（409），不会写错；引用复用的保证同 T4。
- **`queryMany` 的类型还原**：JSON 中的数字与时间；以逐种语义类型的属性测试覆盖。
- **准备语句缓存**：多行 `VALUES` 的语句文本随行数变化；行数以 `LedgerPosting.MAX_LINES`、`maxWriteBatchSize` 为界，分块后语句种类有限。
- **应用的测试**：断言 SQL 文本的应用测试（使用 `SqlStatementLog` 一类）可能要改；平台自己的已在本阶段改。
- **模型偏乐观**：大语句的执行时间、CPU；以实测为准。

**验收标准**

- [x] 16p-1：`LEDGER_POST` 子流程（2 条分录、2 个实体维度、来源）≤ 5 条语句，根流程（同上，含设超时与 `COMMIT`）≤ 6 条；`ORDER_SHIP` ≤ 16 条；`HoldLock` 1 条；普通实体按已知版本更新 1 条（`StatementBudgetIT`）。
- [ ] 16p-2：同上分别 ≤ 2、≤ 5、≤ 12；开关关时回到 16p-1 的数字（实测 2、5、**13**；关时 5、6、16）。`ORDER_SHIP` 未达到：评审 M2 要求有时限的读取不携带缓冲，读客户之前过账的写入单独一条（需求方决定是否接受）。
- [x] （16p-1 部分：1–11；16p-2：12、13 与开关关时的同一组）"测试"中的 1–13 全部通过：借贷平衡、科目与维度与来源的校验、层级竞态、只写一次、只追加、审计内容逐行相同、封存与校验、Outbox、幂等、唯一性、已知版本更新、保存点、场景等价。
- [x] 错误码、接口、OpenAPI 不变；只有迁移 `V40`；`./gradlew check` 通过（16p-1）。
- [x] （16p-1 前后）示范压测报告 `docs/perf/phase-16p-statements.md`：`ORDER_SHIP` 每个事务的语句数与吞吐的前后对照。
- [x] 文档（D46、06、04、03、11、21、13、CLAUDE.md、ROADMAP）已更新（16p-1）。

**预估**

| 部分 | 天 |
|---|---|
| 16p-1：语句预算的测试工具（按事务计数）与基线 | 0.5 |
| T1 `HoldLock`（含迁移）、T2 操作记录、T8 恒假条件 | 0.75 |
| T3 时态插入不先读（含约束映射） | 0.5 |
| T4 读集与写集、引用检查的复用与合并 | 1 |
| T5 `queryMany`、合并的账本校验读取、`QueryEntities.all` | 1 |
| T6 一次提交的写入合成一条（行产出、渲染、分块、映射、触发器检查） | 1.5–2 |
| T7 按已知版本更新 | 0.75 |
| 保证的 IT、示范压测、文档 | 0.5–1 |
| **16p-1 合计** | **6.5–7.5** |
| 16p-2：T9 缓冲、写出规则、保存点、`DatabaseClient` 使用者与 ArchUnit、按已知版本更新的延迟核对 | 2–2.5 |
| 等价性测试（场景开关对照）、保存点 IT、语句预算、压测、文档 | 1.5–2 |
| **16p-2 合计** | **3.5–4.5** |
| **合计** | **10–12** |

两个 PR：16p-1（`1.2/phase-16p1-statement-cost`）与 16p-2（`1.2/phase-16p2-write-buffer`）；16p-1 合入后先由 QuizBuks 重测（P-2、P-10）。

**不在本阶段**：QuizBuks 自己的改动（锁内的三次重读用 `QueryEntities.all` 合成一条、锁拆分、R4）；时态更新不读全部版本（P-4）；跨事务的缓存（P-3）；职责分离规则的缓存与幂等重放查询的时限（16o 的 A-12）。

**待确认**

| 编号 | 问题 | 缺省（建议） |
|---|---|---|
| P-1 | 新增决策 D46（补充 D4、D6、D11、D14、D27，不取代任何决策；草稿见下）？ | **新增**：写入的时机与语句形态是今后所有写入路径都要遵守的约定（读之前写出、哪些表不缓冲、预算测试），应成文 |
| P-2 | 分两步、中间实测？ | **是**：16p-1 风险局部、可单独回退，预估已到约 40 次 / 秒（Q10a 的 R2 + 通用开销）；16p-2 横切存储层，视 16p-1 的实测与 QuizBuks 的目标再做 |
| P-3 | 跨事务缓存科目与维度取值？ | **不做**：可变、多实例失效要额外的机制或语句；合并后锁内只剩 1 条读取 |
| P-4 | 时态更新也不先读？ | **本阶段不做**：版本号与变基需要全部版本；以后可改为"当前版本 + 最大版本号"一条读取（时间线随版本数增长，大实例上也更快），另写计划 |
| P-5 | 多行 `VALUES` 还是 `unnest`？ | **多行 `VALUES`**，绑定超过 30 000 个分块；`unnest` 不能表达每行一个数组的列 |
| P-6 | `HoldLock` 的短上限用 plpgsql 函数（迁移）还是嵌套子查询？ | **函数**：执行顺序由 plpgsql 保证、可单独测试；嵌套子查询依赖规划器不改写易变函数的顺序 |
| P-7 | 缓冲写出时出错，错误归属于哪一步？ | 错误码与响应不变；日志写明行来自哪个步骤；不为此逐条执行 |
| P-8 | 应急开关的缺省？ | `jabiz.storage.write-batching.enabled=true`；`false` 即逐条执行（16p-1 的局部合并同样受它控制） |
| P-9 | 语句预算断言确切值还是上限？ | **确切值**：减少与增加都要有意识地改预算，失败信息列出语句 |
| P-10 | QuizBuks 的锁拆分何时再定？ | **16p-1 合入并重测后**；16p-2 的模型（约 50 次 / 秒）若被实测证实，锁拆分可不做或推后 |
| P-11 | 读集是否覆盖 `LoadParams` 与模板（`RunTemplate`）的结果？ | **不覆盖**：只登记经数据视图读到的完整实例；模板的列是投影，不是实例的完整状态 |
| P-12 | `QueryEntities.all` 是否本阶段开放给应用？ | **是**（实现 T5 时一起，成本低）；QuizBuks 的锁内重读另行采用 |

**D46 草稿**（确认后写入 `docs/design/09-decisions.md`）

> ## D46 流程事务内的写入合并与按已知版本更新
>
> **背景**：Q10a 测得热门锁内每条语句约 0.78 ms，其中约 0.70 ms 是往返；`LEDGER_POST` 一次 27 条、`HoldLock` 4 条、普通实体的每次更新 3 条，而数据库执行只占锁内时间的约 15 %。
> 写入的行本身都是必要的（数据、操作记录、审计、事件、幂等结果），多余的是逐行一个往返、写前的重复检查与重读。本条补充 D4、D6、D11、D14、D27，不取代任何决策。
>
> **决策**
> 1. **读之前写出**：平台在一个事务中登记的插入行（时态版本、`entity_registry`、`op_process_item`、审计、事件、子流程的操作记录、幂等结果）与按已知版本的更新可以缓冲，
>    以多行插入与数据修改的 CTE 合成一条语句写出；任何读或写缓冲中的表的语句之前、保存点的边界、提交之前必须写出，所以事务中的每一次读取看到的都是逐条执行时会看到的数据。
>    冲突按约束名映射回原来的错误码。根流程的操作记录、事件消费标记与编号不缓冲（它们的唯一约束要尽早等待）。应急开关 `jabiz.storage.write-batching.enabled`。
> 2. **时态插入不先查是否已有**：由 `entity_registry` 的主键与只写一次实体的唯一索引保证，冲突为同样的 409。
> 3. **引用检查复用本事务的读写**：目标是本事务插入的，或本事务经目标的默认数据视图在同一范围与时间切片读到的，不再查；其余合成一条。
> 4. **普通实体按已知版本更新**：本事务中经平台读到完整状态的实例，以该状态为当前、以 `version` 的 CAS 更新兜底，审计与事件只在更新成功时写入；失败时再读以区分 404 与 409。时态实体照旧读全部版本。
> 5. **锁在读之前**：`HoldLock` 与科目锁照旧是单独、在相应读取之前的语句（同一语句的快照早于等锁），可以带上缓冲的写入，但不与读取合并。
> 6. **不跨事务缓存可变的参考数据**（科目、维度取值的实例）。
> 7. **语句预算**：平台的标准写入路径（账本过账与冲正、示范的发货与下单、按已知版本更新、`HoldLock`、带幂等键的根流程）有确切的语句数测试，改变须同时改预算。
>
> **理由**：热门锁的容量由锁内的往返次数决定；同样的行以更少的语句写入、去掉数据库约束已保证的重复检查与本事务已知的重读，吞吐约翻倍而每一项保证不变。
> "读之前写出"使缓冲对一切读取不可见，正确性不依赖于知道哪些读取需要哪些行。
>
> **放弃的方案**：①跨事务缓存科目与维度取值（多实例失效需要额外的机制，且只省一条读取）；②R2DBC 管线（错误的顺序与驱动的行为不受平台控制）；
> ③把锁并进读取的语句（快照早于等锁，削弱 D24 的层级保证与 D6 的"取锁之后的新语句"）；④时态更新只按读到的版本加一（追溯更正使当前版本不一定是最大版本）；
> ⑤由数据库触发器写审计（D27 已否定）。

### 16q Q10b 安全审查的平台修正（2.5–3.5 天）

来源：QuizBuks Q10b 独立安全审查（中危 M4、文件名的跟进、依赖升级）；计划见 `1.2/quizbuks-10b-security` 的 `docs/quizbuks/plans/Q10b-security-fixes.md` §1，
2026-10-17 确认（S-1、S-2 全按建议）。分支 `1.2/phase-16q-security`，从 `1.2/platform`（`7ab5826`，16p-1 已合入）拉出。决策 **D47**。

**16q 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| P1 | Spring Boot 4.0.1 → 4.0.8 | `build-logic` 的插件版本（唯一固定处）；随 BOM：reactor-netty 1.3.7（CVE-2026-47874）、netty 4.2.17、Spring Framework 7.0.9、Jackson 3.1.5、logback 1.5.38、PgJDBC 42.7.13、r2dbc-postgresql 1.1.2。springdoc 仍为 3.0.1。行为与快照的差异见下 |
| P2 | `FilePolicy.privateMetadata()` | 14 §5.1：非上传者且不持有 `file.read` 时 `originalName`、`uploadedBy` 为 `null`，`uploadedTime` 截到日，下载名为中性名；公开文件一律中性名（`FileContent.neutralName` 共用）；`FilePolicyExport` 带上 `privateMetadata`，前端 `FileFieldMeta` 加同名可选字段 |
| P3 | 登录类接口限流 | 10 §4.1：`SignInRateLimits`，登录、OIDC 回调、二次验证（登录第二步与 step-up）、刷新四类各自的桶：地址 + 名字（登录与二次验证，每分钟 20、突发 10）、地址（IPv6 按 /64，300、突发 100）、IPv6 /48（1 000、突发 300）、实例（每秒 200）；429 `RATE_LIMITED` + `Retry-After`；按账号的锁定不变 |
| P4 | 口令哈希的并发上限 | 10 §4.2：`PasswordHashingLimit`，含口令步骤的根流程在事务前排队（复用 D45 的 `AdmissionGate`，不占连接、不占线程），计算另经同样大小的信号量；超过 2 秒 503 `AUTH_BUSY` + `Retry-After`（三种语言） |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`；端到端 `pnpm e2e`。
- [x] `SignInRateLimitIT`：同一地址的同一名字超出突发即 429（对的口令同样拒绝、大小写不算另一个名字、不写登录记录）、同一地址的其他人照常、一个地址试许多名字到地址的上限、不同地址独立、IPv6 按 /64、可信代理之后按真实地址、四类请求各自的桶、按账号的锁定不变。
- [x] `PasswordHashingLimitTest`：并发不超过上限、等待超时 503 `AUTH_BUSY`、含口令步骤的流程等到许可才开始事务（不订阅即不借连接）、失败与取消都归还许可；`PasswordHashingLimitIT`：许可全被占用时登录 503、不写记录、不开流程，空出后照常登录。
- [x] `FilePrivateMetadataIT`：上传者、`file.read` 持有者、其他读者三种视角，原件与变体的下载名，未声明的策略照旧，公开文件的中性名。
- [x] D47、10 §4.1–§4.2、14 §5.1、13、CLAUDE.md（文件一条）、ROADMAP 已更新。

**升级（P1）带来的差异**：`./gradlew check`、场景回放与 OpenAPI 快照（`OpenApiSnapshotIT`）、公开模板目录快照在升级后不需要更新，没有行为差异。

**端到端测试的配置**：e2e 的共用管理员从本机登录数十次。修订后的缺省（地址 + 名字突发 10）下仍有 1 个用例在登录时收到 429；CI 的 `e2e` 作业与 CLAUDE.md §6 因此只放宽这一个桶（`JABIZ_SECURITY_SIGN_IN_RATE_LIMIT_PER_USER_ADDRESS=6000`、`JABIZ_SECURITY_SIGN_IN_RATE_LIMIT_USER_BURST=1000`），地址的桶照缺省，44 个用例全部通过。

**独立评审之后的修订**（2026-10-17，M1–M3、L1–L5，见 D47 实现说明⑤）：哈希许可在运行真正结束时才归还；限流改为地址 + 名字与宽松的地址桶，另有 IPv6 /48 与实例上限，表满时新键无突发；只配置 `server.forward-headers-strategy` 即启动失败（`dev` 下警告）；经 `CallProcess` 的口令流程同样在事务前排队；PDF / Office 内部元数据不在 `privateMetadata()` 之列。

**未做（登记为平台缺口）**：`sys_generated_file` / `sys_document_run` 的保留期（见阶段 16 的待办）。

### 16r 受保护授权的四眼、会计年度的时区、随机文件编号（3–4 天）

来源：16q 之后的安全审查跟进（授权本身没有四眼、首个管理员的凭据在部署配置中、保留期按 UTC 划分会计年度、D47 记下的文件编号局限）。2026-10-17 产品负责人确认范围。
分支 `1.2/phase-16r-controls`，从 `1.2/phase-16q-security`（`4618c31`）拉出，#171 合入 `1.2/platform` 后并入。决策 **D48**。

**16r 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| R1 | 受保护授权的四眼 | 10 §16：受保护的权限（缺省 `*`、`security.user-role.write`、`security.role.write`、`approval.decide`、`control.publish`、`ledger.post`、`ledger.reverse`、`platform.param.write`）；分配角色、角色增加权限、对持有人重设密码 / 二次验证 / 关联外部账号经 `SEC_USER_ROLE_ASSIGN`、`SEC_ROLE_PERMISSION_ADD`、`SEC_USER_IDENTITY_LINK`、`SEC_USER_SET_PASSWORD`、`SEC_MFA_RESET` 登记为待审批（`SecProtectedChange`，对象 `jabiz.security.protected-change`，层级由平台固定），批准后由 `SEC_PROTECTED_CHANGE_APPLY` 带许可写入；申请人与所针对的用户不能批准，审批要二次验证；其他途径在 `VersionAppender` 中 422 |
| R2 | 建立期与首个管理员 | 首个管理员之外有两位 `*` 管理员之前当即生效，之后永久需要审批（`sec_protected_grants_armed`）；有另一位管理员后首个管理员 403 `BOOTSTRAP_ADMIN_RETIRED`；`jabiz.security.protected-grants.enabled`（缺省开）、`.always` |
| R3 | 会计年度的时区 | 21 §3.1：`jabiz.fiscal-year-zone`（缺省 UTC），保留期的日期、今天与报告边界按它；其他使用处核对过（账本、报表、单据号不涉及会计年度） |
| R4 | 随机文件编号 | 14 §5.1：`privateMetadata()` 的文件为 UUIDv4，存储键 `r/<前两位>/<fileId>/…`，清扫按文件系统时间判断这类无行对象的年龄 |
| R5 | 前端 | 流程表单页与行操作对 `approval: PENDING` 的输出提示"已提交审批"；审批在已有的待办页进行 |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`；端到端 `pnpm e2e`。
- [x] `ProtectedGrantIT`、`ProtectedGrantSetupIT`、`ProtectedGrantsOffIT`（见 10 §16.5）；core `ProtectedPermissionsTest`。
- [x] `RetentionZoneTest`（东京 1 月 1 日 00:00–08:59 的边界、今天、无效时区）、`FiscalYearZoneIT`（删除拦截、到期报告、今天）。
- [x] `FileKeysTest`（随机编号的键）、`FilePrivateMetadataIT`（这类文件为 UUIDv4，其他为 UUIDv7）、`FileSweepIT`（随机编号的孤儿与无行对象）。
- [x] D48、10 §16、18 §3.3–§3.4、21 §3.1、14 §5.1、CLAUDE.md、ROADMAP 已更新。

**兼容（线内）**：现有应用、示范流程、e2e 与演示数据脚本不需要改动：它们只有首个管理员（建立期）或不授予受保护的权限。`SEC_USER_SET_PASSWORD` 与 `SEC_MFA_RESET` 的输出增加字段（`status`、`changeId`、`approval`、`approvalRequestId`）。
已有两位以上 `*` 管理员的部署升级后，下一次写安全实体即结束建立期：之后受保护的授权须审批，首个管理员退出受保护的操作。
应用流程若以 `ChangeSet` 授予受保护的权限（例如注册角色含这类权限），建立期结束后会被拒绝。

**独立安全评审之后的修订**（2026-10-18，H1、H2、M1–M3、L1、L2，见 D48 实现说明⑤）：批准绑定给出的受保护权限与所针对的用户，生效时增长即失败，待审批的变更视同已生效；
审批人须持有给出的全部受保护权限（凭据类改由管理员审批）；`always=true` 的首次启动；判断授权先取职责分离的锁，职责分离也检查撤销与取消预定；
获得者的凭据须是本人设置的，授予生效时结束其会话；管理员按现在或之后计，首个管理员永久退役；审批人取自判断记录，二次验证重置绑定其编号，关闭时留操作记录，注册角色持有受保护权限时警告。

**评审复核之后的修订**（2026-10-18，见 D48 实现说明⑥）：凭据按所有权链判断（管理员以用户身份"本人"改出的密码不算本人的，邮件证明、本人注册才算），事实给出凭据的全部历史；
以恢复码登录不使二次验证变成别人的；生效只认本变更自己的审批请求，审批人在生效时还须持有 `approval.decide` 与层级的权限；`jabiz.*` 事件只由平台的步骤发出；
之后请求的待审批变更不再使之前的变更 `CHANGE_GREW`；`SEC_BOOTSTRAP_ADMIN` 再建的管理员同样是首个管理员，不能再建时记错误日志。

**评审复核三之后的修订**（2026-10-18，见 D48 实现说明⑦）：持有人的邮箱改为受保护的变更并通知旧地址，别人改过的地址在账号不干净时不能申请验证；
事实给出当前地址的来历与可信域标记，历史总是保留建立账号的一行；二次验证按最近的新密钥判断，版本与操作顺序不一致时从严；
覆盖只认仍然有效、期限不窄的批准；驳回按请求记录判断。

**未做**：申请人撤回请求；按细分权限（而不是 `*`）判断管理员（这类部署设 `always=true`）。

### 16s 收件偏好按登录入口、模板显示名与邮件语言（1–1.5 天）

来源：QuizBuks Q7 计划（`1.2/quizbuks-7-plan` 的 `docs/quizbuks/plans/Q7-messages-legal.md`）平台缺口 P1 与 Q7-13（选 A），2026-10-18 确认。
分支 `1.2/phase-16s-mail-preferences`，从 `1.2/platform`（`1d92bbc`，16q 已合入）拉出。决策 **D49**（D48 由进行中的 16r 使用）。没有迁移。

**16s 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| P1 | 模板声明适用的入口 | `MailTemplate…entries("app", …)`，缺省全部入口；`GET /api/auth/mail/preferences` 只列令牌入口的 NOTIFICATION 模板；POST 对其他入口的模板与未知名称同样 422 `INVALID_VALUE`；启动检查 `MAIL`：入口须可用 |
| P2 | 显示名 | 消息 `mail.<名>.name`（三语）；偏好每项新增 `displayName`（请求语言 → 缺省语言 → 模板名）；NOTIFICATION 缺显示名时启动检查告警 |
| P3 | 邮件语言 | 新增 `GET /api/auth/account/locale`（`locale`、`effective`、`languages`）；`@jabiz/client` 的 `getMailPreferences` / `setMailPreference` / `getMailLanguage` / `setMailLanguage` / `mailLanguageOffer`；切换界面语言只**询问**（`@jabiz/ui` 的 `offerMailLanguage`，带按钮的提示，接受才修改），通用后台顶栏已调用 |
| P4 | 积木 | `@jabiz/ui` 的 `MailPreferences`（每个通知一个开关、邮件语言选择、即时保存，主题 token，亮暗两种外观过 axe）；通用后台安全设置页的"邮件"一节，示范门户账户页；`notify` 增加可选的 `action` |
| P5 | 文档与接口 | D49、18 §5.6、12 §6 / §10 / §12、CLAUDE.md（待办与通知一条）；OpenAPI 快照与 `pnpm gen:api` |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`；示范门户 `app:check`、`lint`、`typecheck`、`test`；端到端 `pnpm e2e`。
- [x] `MailPreferencesIT`：后台入口只看到全部入口的模板、门户看到自己的与全部入口的；显示名按请求语言，未知语言取缺省；其他入口的模板与未知名称、TRANSACTIONAL 同样拒绝且不写记录；请求体中的 `userId` 不被读取，只改本人的；退订链接不看入口；读写本人的邮件语言，空为缺省，非平台语言 400，非用户 403、匿名 401。`MailIT` 的退订流程不变（偏好多一个字段）。
- [x] `MailChecksTest`：缺显示名的告警（只对 NOTIFICATION）、不可用的入口报错；`MailTemplateTest`：入口的声明与校验、`appliesTo`、原四参构造。
- [x] 前端：`mail.test`（client 的五个函数与询问的判断）、`MailPreferences.test`（开关与保存、失败保持原值、语言选择、无通知、换界面语言重读、axe；`offerMailLanguage` 接受才修改）、`AccountSecurityPage.test`（"邮件"一节）、`AppLayout.test`（切换语言后询问）、门户 `App.test`。

**兼容**（线 1.2 内）：接口只新增字段（`TemplatePreference.displayName`）与 `GET /api/auth/account/locale`；未声明入口的模板照旧对所有入口列出；`MailTemplate` 保留原四参构造；`TemplatePreference` 保留原两参构造。
唯一的行为变化：示范的 `commerce.order-shipped` 只在门户的偏好中列出。

**独立评审之后的修订**（2026-10-18）：
1. 其他入口的模板不再在控制器中预先拒绝，改由流程 `SEC_MAIL_PREFERENCE_SET` 以请求的入口判断，与未知名称同一路径（`MailPreferencesIT` 以流程的拒绝计数断言）。
2. 询问被接受后，打开着的 `MailPreferences` 立即显示新的语言（`@jabiz/client` 的 `onMailLanguageChange`）；e2e 不再重新加载页面。
3. 用户关闭过的其他入口的模板列在"您关闭的其他邮件"中（`otherEntry`），可重新开启；D49 与 18 §5.6 说明了原先退订会"看不见"的问题。
4. 询问一直显示到回答（"用于邮件" / "暂不"），并说明以后在哪里修改。
5. 邮件语言可选"默认"（`locale: null`，接口新增 `defaultLocale`）；选择框总有一项选中（不在界面语言中的选择显示为默认）；读取失败时有"重试"。
6. `.entries(...)` 写在 TRANSACTIONAL 模板上时启动检查告警；D49 记下 record 组件数的变化。
7. `MailIT`：已在门户关闭的门户模板不再发送（`SKIPPED` / `UNSUBSCRIBED`，收件箱中没有）。

**未做**：退订页（`MailUnsubscribePage`）仍只在通用后台（Q7 计划 P2，不做）；`AuthFrame` 的语言切换（登录前的页面）不询问邮件语言（无会话）。

### 16t 外部作业的文件与输入上限（3–4 天）

来源：QuizBuks Q8 计划（`1.2/quizbuks-7-plan` 的 `docs/quizbuks/plans/Q8-ai.md`）平台缺口 P1–P3（P4 只写明），A-13 选 A，2026-10-18 确认。
分支 `1.2/phase-16t-external-job-files`，从 `1.2/platform`（`bc029b6`，16r、16s 已合入）拉出。决策 **D50**。迁移 `V42__external_job_files.sql`。

**16t 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| P1 | 按类型的输入上限 | `ExternalJobType…maxInputSize(字节)`：缺省 64 KiB（不变），1 KiB – 1 MiB（启动检查 `EXTERNAL`）；`EXTERNAL_JOB_INPUT_TOO_LARGE` 的 `max` 为类型的上限 |
| P2 | 文件输入 | `inputFiles(个数, 大小, 策略…)`、`StartExternalJob…files(ctx -> 编号)`：登记时按请求人的读取权限（`file.read` 或策略的读取权限）、策略与大小检查，不符同一个 422 `EXTERNAL_JOB_INPUT_FILE`（个数、大小 `EXTERNAL_JOB_INPUT_FILE_LIMIT`）；执行器在尝试前把这些文件从 `FileStore` 复制到上传区，处理器经 `ExternalJobContext.files()` 同步读取，尝试结束即删除副本 |
| P3 | 文件输出 | `outputFiles(策略, 个数, 大小)`、`ExternalJobResult…file(键, 名称, 字节)`：开始须持有输出策略的上传权限；`FileUploadService.storeGenerated` 走上传的流水线（按内容判定、重新编码、策略的上限、随机编号），以请求人运行 `FILE_REGISTER`（带 `jobId`）；`ExternalJobCompletion.files()` / `file(键)`；超限、被拒为永久失败 |
| P4 | 输入永久保存 | 只写明（D50 第 5 条、21 §3.1、11 §4a） |
| 记录 | 哪个作业读取、产生了哪个文件 | 只追加的 `sys_external_job_file`（`INPUT` / `OUTPUT`），只读实体 `ExternalJobFile`；输出文件不论尝试结局都记下，未被引用的由 `FILE_SWEEP` 清扫 |
| 示范 | `commerce.product-image` | `PRODUCT_IMAGE_REQUEST`（`actsOn Product`）把商品照片交给 `demo-ai-images`（与 `demo-ai` 同一地址与密钥、响应上限 16 MiB）的 `POST /v1/images`，回答的图片以请求人的 `commerce.image` 上传登记，`PRODUCT_IMAGE_APPLY` 换上新照片；`tools/demo/ai-stub` 增加 `/v1/images` |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`（接口不变）；端到端 `pnpm e2e`。
- [x] `ExternalJobFilesIT`：按类型的输入上限（100 KiB 通过、超过 200 KiB 与缺省 64 KiB 被拒）；可读者能给出文件、无权 / 不存在 / 其他策略同一个拒绝、`file.read` 可以、个数与大小上限；
  处理器读到的内容与 `sys_file` 的摘要相同，要别的文件即失败，尝试后副本已删、留下的对象不能再读；开始后删除的文件使作业永久失败；
  输出经流水线（类型、重新编码后无 EXIF/GPS、变体、请求人为上传者与操作人、`input_summary` 带作业号、审计记录、`sys_external_job_file`）；`privateMetadata()` 的策略为 UUIDv4 且对他人隐藏原名；
  无上传权限 403；SVG、HTML、PDF（不在策略中）、坏图片、超过个数与大小、类型不声明输出时永久失败且什么也没存下；JPEG 与 HTML 的多语种文件只以重新编码的 JPEG 存下；
  失败前存下的文件 24 小时后被清扫、来历记录仍在；运行中取消不存储；示范的照片作业（服务收到完整照片、商品换上请求人的新照片、回答 SVG 时不换）。
- [x] core `ExternalJobFilesTest`（声明与边界、旧构造器、结果的文件、完成的 `file(键)`、上下文只给自己的文件）；runtime `ExternalJobChecksTest`（策略存在、输出上限不超过策略）、
  `ExternalJobExecutorTest`（存储前的拒绝、租约、存储失败带回已存的文件）；`ArchitectureTest.handlersReadFilesOnlyThroughTheirContext`（读存储、自行存储的处理器被规则抓住）。
- [x] BlockHound（测试始终开启）：复制、存储、重新编码都不在事件循环上；业务代码不见响应式类型（`businessModuleDoesNotUseReactor`、`coreAndBusinessMethodsNeverReturnReactiveTypes`）。
- [x] D50、11 §4a、14 §1 / §11、06 §2.3、21 §3.1、CLAUDE.md、ROADMAP 已更新。

**兼容**（线 1.2 内）：只新增。已有作业类型的上限与行为不变；`ExternalJobType`、`ExternalJobResult`、`ExternalJobCompletion`、`StartExternalJob.Metadata`、`FileProcesses.RegisterInput`
新增 record 组件，原构造器保留（D50 第 6 条）。上传接口、OpenAPI 不变。`demo-ai` 不变（图片用另一个服务 `demo-ai-images`）。

**未做**：场景回放的 `completeExternalJob` 不带文件（有文件的作业以集成测试覆盖，没有新场景）；权限只在开始时判断；未被完成流程及时引用的输出文件可能在 `jabiz.files.orphan-after` 之后被清扫（Outbox 长时间失败时）；
开放中的作业所读的文件不阻止清扫（开始后被删除即作业失败）。

**安全自查**（2026-10-18）：
1. 借作业读别人的文件：登记时的判断与 `/api/files/{id}/content` 相同（`file.read` 或策略的读取权限，且须属于类型声明的策略），不存在、无权与其他策略同一个回答；处理器只拿到这些文件的副本，没有存储的句柄，尝试后副本删除、对象失效。
   剩余：以系统身份运行的流程（事件消费者、定时任务）可以给任何属于类型策略的文件——这类流程若把用户提供的编号交给作业，须自己判断（与系统身份写数据相同）。
2. 经输出夹带不安全的文件：类型按内容判定、SVG / HTML / 脚本永不允许、图片解码后重新编码（JPEG + HTML 的多语种文件只剩重新编码的 JPEG，测试覆盖）、PDF 等照旧以附件 + `sandbox` 提供；处理器给的名称只经清洗作下载名，从不决定类型或路径。
3. 大小与拒绝服务：输入 JSON ≤ 1 MiB；输入文件每个作业 ≤ 20 个、每个 ≤ 100 MiB（磁盘上的副本，不在内存），输出每次尝试 ≤ 20 个、每个 ≤ 50 MiB 且不超过策略的上限（处理器在内存中持有）；
   图片照旧受 `maxPixels` 与解码并发上限约束；复制与存储的时限随声明的大小增长；每次尝试的输出合计受 `maxTotalBytes` 与实例的输出预算约束（修订后）；作业数量受 `maxOpenPerRequester`、并发与入口限流约束。最坏情况的输入磁盘约 16 GB（每实例 8 个尝试都用满上限），应用应按实际需要声明小得多的上限（示范为 1 个、10 MB）。

**独立评审之后的修订**（2026-10-18，见 D50 的修订说明）：
1. M1：每次尝试的输出合计 `maxTotalBytes`（缺省 ≤ 16 MiB，至多 200 MiB，`OUTPUT_FILES_TOO_LARGE`）；每实例的输出预算 `jabiz.external-jobs.files.output-budget`（缺省 256 MB），领取时预留；`GeneratedFile` 不再复制字节。
2. M2：复制与存储的时限按声明的大小（`work-minimum`、`work-per-mib`）；存储失败在尝试内以同样的字节重试（`store-retries`），之后的新尝试会再次调用提供方（已写明，不做跨尝试暂存）。
3. L1：`ExternalJobFile` 的文件编号与摘要为遮蔽字段（`file.read`，`reveal`），`privateMetadata()` 的记录用随机编号、时间到日；`requestedBy` 不遮蔽的理由见 D50。
4. L2：示范图片走 `demo-ai-images`（16 MiB），`demo-ai` 恢复 64 KiB。L3：副本写入前登记，取消也删除；可用空间检查 `INPUT_FILE_NO_SPACE`。
5. L4：示范只在照片未被他人更换时换上新照片（`task.commerce.product-image.stale`）；本地桩输出 ≤ 2048 像素的 JPEG。L5：规则传递地检查应用自己的类，处理器不是沙箱（D50、14 §11）。
6. L6 与信息项：见 D50 的修订说明中的测试；`deadline()` 从复制之后算起；副本重算摘要；`StartExternalJob` 保留三参构造。

### 16u 受保护变更的审批权限与细分权限的管理员（1–1.5 天）

来源：QuizBuks Q7a 的工作（产品负责人 2026-10-18 确认修正），另含 QuizBuks 评审中的两项平台小问题。
分支 `1.2/phase-16u-protected-grant-roles`，从 `1.2/platform`（`bc029b6`，16q、16r、16s 已合入）拉出。决策 **D51**（修改 D48 第 1 条的管理员、审批人与缺省清单及实现说明⑥）。没有迁移；OpenAPI 不变。

**16u 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| 1 | 谁算管理员 | `jabiz.security.protected-grants.administrator-permissions`（缺省 `security.user-role.write`、`security.role.write`；`*` 总是算）；建立期的计数、首个管理员的退役与审批人的覆盖都用它（`ProtectedGrants.admins`、`ProtectedChangeDecisionCheck`）；格式错误为启动错误、不受保护时警告 |
| 2 | 专门的审批权限 | `security.protected-change.decide` 代替 `approval.decide` 决定受保护的变更（审批时与生效时 `mayDecide`）；`APPROVAL_DECIDE` 入口接受两者之一（core 新增流程的备选权限 `orPermissions` / `permissionsFor`），取得请求后按对象要求其一（`ApprovalDecisionCheck.decidePermission`），所以它不能决定业务审批、`approval.decide` 也不再能决定受保护的变更；覆盖、申请人与目标的限制、二次验证照旧；它本身加入缺省清单并总是受保护 |
| 3 | 时间参数的范围 | `FieldValueCoercer` 只接受 `timestamptz` / `date` 能保存的值（模板参数、筛选、实体属性），请求的 `asOf` / `knownAt` 同样（`TimeTravel`）；超出即 400 `INVALID_VALUE`，不再是 500 `22008` |
| 4 | `Combobox` 加载状态 | 列表带 `aria-busy`，加载中保留已有选项，转圈移到 `role=listbox` 之外（axe `aria-required-children`） |
| 5 | 文档 | D51、10 §5 / §16、18 §3.4、05 §4、`guide/platform-features.md` |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`；端到端 `pnpm e2e`；演示数据 `tools/demo/seed.sh`。
- [x] `ProtectedGrantFineAdminsIT`：细分权限的安全管理员使首个管理员退役、两位之后结束建立期；以 `security.protected-change.decide` 审批另一位申请的授权并生效；申请人、目标、只有 `approval.decide`、
  没有近期二次验证的都不能；覆盖照旧（审批时按令牌、生效时按库中实际持有）；给出 `security.protected-change.decide`（分配只含它的角色、给有用户的角色加上它）本身要审批。
- [x] `ProtectedGrantIT`：`approval.decide` 单独不能审批（批准与驳回都 403）；生效前失去新权限时 `APPROVER_NOT_ALLOWED`；其余审批改用新权限。`ApprovalIT`：新权限不能决定业务审批（403）。
- [x] 单元测试：`ApproverCoverageTest`（可配置的管理员权限、`mayDecide` 不认 `approval.decide`、配置检查）、`ProtectedPermissionsTest`（新权限总是受保护）、`ProcessDefinitionBuilderTest`（备选权限）、
  `FieldValueCoercerTest`（范围与边界）；`AdvancedQueryExecutorIT` 与 `ValueBindingIT`（超出范围为 400，边界值在真实数据库上可查询）；`combobox.test.tsx`（加载中 `aria-busy`、保留选项、转圈在列表外，亮暗两种外观过 axe）。

**升级说明**（线 1.2 内）：
- 以 `*` 管理与审批的部署（含示范应用、端到端测试、演示数据与快速开始）不受影响。
- **用细分权限管理的部署行为改变**：首个管理员之外出现一位持有管理员权限（缺省 `security.user-role.write` / `security.role.write`）的用户，首个管理员即退役；出现两位，建立期即结束（下一次写安全实体或检查受保护变更时记录，永不回退）。
  此后受保护的变更要由另一位持有 `security.protected-change.decide` 与管理员权限并覆盖所给权限的用户审批。**升级前**先把 `security.protected-change.decide` 加入安全管理员的角色
  （在 16r 上它还不受保护，直接写入）；否则升级后给出它本身需要审批，可能无人能批（出路：以 `jabiz.security.protected-grants.enabled=false` 启动一次，给好后改回）。
  若应用以自己的权限码管理安全，配置 `administrator-permissions`。把安全管理与 `approval.decide` 分开的职责分离规则不必修改。
- 以非 `*` 的 `approval.decide` 审批受保护变更的部署：审批人改持 `security.protected-change.decide`；升级前这样批准而尚未生效的变更生效时为 `APPROVER_NOT_ALLOWED`，重新申请即可。
- `ProcessDefinition` 增加 record 组件（16 → 17）：经 `ProcessDefinition.define` 声明的应用不受影响，原 16 参构造保留。
- 时间超出 PostgreSQL 范围的请求由 500 变为 400。

**安全评审之后的修订**（2026-10-18）：
1. H1：职责分离规则禁止审批人持有的受保护权限不要求覆盖（`*` 除外；审批时与生效时各按当时已发布的规则；事实 `sodExempt`）——QuizBuks 的安全管理员因此能任命内容与财务管理员（`ProtectedGrantSodIT`、`ApproverCoverageTest`）。
2. M2：写入的 `effectiveTime`（数据视图提交、`SEC_USER_ROLE_ASSIGN`、`SEC_ROLE_PERMISSION_ADD`）与导出的 `asOf` / `knownAt` / `reportsFrom` / `reportsTo` 超出范围为 400（`TimeRangeIT`）。
3. M3：`APPROVAL_DECIDE` 的职责分离按实际使用的权限（对象的审批权限与层级的权限）在流程中检查，入口不再按启动时的那一组检查（`ProtectedGrantSodIT`：层级权限上的规则拦下决定；`approval.decide` 上的规则不再误拒受保护的变更）。
4. L4：下限改为 ISO 年 -4712-01-01（-4713 年的值被驱动绑定为 `-infinity`），并有写入后读回的测试。
5. L5：不受保护的管理员权限为启动错误；不含两项改权限的权限时警告。L6：行操作按对象隐藏不做（记入 D51）；`approval.read` 能读事实（记入 D51）。L7：`Combobox` 常驻提示区、加载中旧选项不能选。
6. 应用流程声明 `orPermissions` 时启动警告；Javadoc 的条目号。

**QuizBuks 需要的修改**（不在本分支；把本阶段合入 `1.2/quizbuks` 时一起做）：
- `QbRoles`：`QB_ADMIN_SUPER` 增加 `security.protected-change.decide`（审批任命）与 `approval.read`（读审批的事实与受保护变更的列表；不在 `qb.sod.security-administration` 中）。
- `QB_SETUP` 的顺序：给角色加这两项权限必须在建立期结束之前（或在 16r 的版本上）完成——已有两位 `QB_ADMIN_SUPER` 之后再加，`security.protected-change.decide` 本身要审批而无人能批；
  已上线的部署先以旧版本运行一次新的 `QB_SETUP`，再升级平台。
- IT：合入后 `:quizbuks:test` 575 个中 7 个失败（`BanIT` 2、`BanAdminRolesIT` 1、`TakedownIT` 4），都是测试直接写入 `QB_ADMIN_SUPER` 的分配时得到 422 `PROTECTED_CHANGE_REQUIRES_APPROVAL`：
  两位超级管理员出现后建立期按 D51 结束。测试支持（`AccountItSupport.userWithRole` / `assignRole`）应在第二位超级管理员之后改用 `SEC_USER_ROLE_ASSIGN` + 另一位超级管理员以 `APPROVAL_DECIDE` 批准，
  或这些测试类以 `jabiz.security.protected-grants.enabled=false` 运行（它们不是在测四眼）；任命内容与财务管理员的批准由职责分离的豁免支持（`ProtectedGrantSodIT` 按 QuizBuks 的规则复现）。

### 16v 外部作业的结局与暂停、按入口的退订页、无障碍辅助函数、存档的保留（4–5.5 天，分 16v-1 / 16v-2 两个 PR）

来源：QuizBuks 的 AI 出题（Q8）与上线检查提出的平台缺口，16v 计划（产品负责人 2026-10-19 确认）。决策 **D52**（第 1–4 条；第 6–8 项是实现说明）。
没有迁移；OpenAPI 不变。

**确认的问题与回答**（V-1 至 V-10，全部已确认）：

| # | 问题 | 回答 |
|---|---|---|
| V-1 | 是否做流式结果推送（第 2 项） | **暂不做**。记为"未做；QuizBuks 20 题试运行中超过约 5% 的 AI 尝试超时时再考虑" |
| V-2 | 类型暂停时排队的作业怎样 | 等待（不用掉尝试、不失败） |
| V-3 | 暂停时 `StartExternalJob` 是否照常登记 | 照常登记 |
| V-4 | 参数缺失或不是布尔值 | 按暂停处理 |
| V-5 | 取消步骤的授权 | 流程自己的权限，加上步骤声明的作业类型（其他类型与不存在同一个 404）；**独立评审后细化**（M1）：缺省只取消请求人（流程的操作人）自己的作业，别人的同样 404；`.requestedBy(…)` 指明所有人，`anyRequester()` 必须显式 |
| V-6 | 退订页的形式 | `@jabiz/ui` 的积木，配置 `jabiz.mail.unsubscribe-paths.<入口>` |
| V-7 | 暗色占位文字对比度的修法 | 调亮 token，并调浅控件背景 |
| V-8 | 是否做存档的保留（第 8 项） | 做；`audit.read` 可读，不含内容、文件名与标题 |
| V-9 | 分几个 PR | 两个（16v-1、16v-2） |
| V-10 | 决策 | 一条新决策 D52，含第 1、3、4、5 项（不含流式）；第 6–8 项为实现说明 |

#### 16v-1 外部作业的取消结局、按入口的退订页、对比度、axe 辅助函数、存档的保留（3–4 天）

分支 `1.2/phase-16v1-job-outcomes`，从 `1.2/platform`（`651a44e`，16u 已合入）拉出。

**16v-1 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| 1 | D38 的剩余风险写明 | D52 第 1 条、D38 的"剩余风险"、11 §4a、06 §2.3：不流式的请求最长 2 分钟、慢回答被放弃而可能照样计费；处理器看不到业务开关（16v-2 的 `enabledBy`）；提供方不按幂等键去重时可能重复计费（`recordUsage`、按估计计费、提供方的支出上限） |
| 4 | 取消的结局与从流程中取消 | core `ExternalJobType…onCancelled(流程)`（`internal()`）、`ExternalJobCancellation`（含全部尝试的用量、取消人与时间、是否有尝试运行过）；取消的作业结束时 `EXTERNAL_JOB_COMPLETE` 以子流程调用它一次，接口的取消也一样；不声明即照旧不调用。平台步骤 `CancelExternalJob.of(类型, ctx -> 作业号)[.ifOpen()]`：流程自己的权限，缺省只取消该类型、由操作人开始的作业（其他类型、别人的与不存在同一个 404；`.requestedBy(…)` 指明所有人，`.anyRequester()` 须显式，评审 M1），已结束 422 `EXTERNAL_JOB_FINISHED`（`.ifOpen()` 不报错），取消人为流程的操作人，与流程同一事务。原 `runtime.external.CancelExternalJob` 改名为包内的 `CancelRequestedJob`，两者共用 `ExternalJobRecorder.cancel`。启动检查 `EXTERNAL` 检查 `onCancelled` |
| 5 | 按入口的退订页 | `@jabiz/ui` 的积木 `MailUnsubscribe`（`api`、主题 token、三语，只 POST 一次，`working` / `done` / `invalid` / `failed`），通用后台的 `MailUnsubscribePage` 只是包装；`jabiz.mail.unsubscribe-paths.<入口>`（相对 `app-path`）：声明了 `.entries(...)` 的模板链接到其中第一个配置了路径的入口的页，其他照旧用 `jabiz.mail.unsubscribe-path`；令牌与接口不变。启动检查 `MAIL`（错误）：相对路径、入口可用、位于某个 SPA 之下。示范门户在 `/portal/mail/unsubscribe` 挂载它，`commerce.order-shipped` 的链接指向门户 |
| 6 | 暗色占位文字的对比度 | 暗色 `--muted-foreground` `#a1a1aa` → `#a8a8b0`；输入框、文本框、选择框（与标签输入）的暗色背景 `dark:bg-input/30` → `/20`，选择框悬停 `/50` → `/30`；`theme.test.ts` 按组件源码中的透明度计算混合后的背景（background、card、popover），静止与悬停都 ≥ 4.5:1，原来的值不通过（12 §11） |
| 7 | axe 辅助函数的导出 | `@jabiz/ui/testing`（Vitest 的 `expectAccessible(root?)`，亮暗两种外观）与 `@jabiz/ui/testing/playwright`（`expectAccessible(page, 名称, { expect })`、`accessibilityViolations(page)`、`animationsSettled(page)`、`setAppearance(page, 外观)`（修订后））；`vitest`、`vitest-axe`、`@playwright/test`、`@axe-core/playwright` 为可选 peer，`app:check` 在 SPA 有它们时要求平台的版本；平台的测试改用这两个出口（12 §11 / §12、`guide/app-spa.md`） |
| 8 | 存档的保留 | 只读平台实体 `GeneratedFile`（`sys_generated_file`，自 `createdTime`）与 `DocumentRun`（`sys_document_run`，自 `issuedTime`）：只有编号、类型或版式、大小、摘要、对象、创建人或签发人、时间与 `processSeqId`；数据视图只读、需要 `audit.read`。应用可声明 `RetentionPolicy.of("GeneratedFile" | "DocumentRun")`，进入到期报告，可按编号或对象放置法律保全（21 §3.1、14 §10、22 §4.2） |
| 文档 | | D52、D38 的剩余风险、11 §4a、06 §2.3、18 §5.6、12 §11 / §12、21 §3.1、14 §10、22 §4.2、`guide/app-spa.md`、CLAUDE.md |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`（接口不变）；示范门户 `app:check`、`lint`、`typecheck`、`test`；
  `JABIZ_ADMIN_EXTENSION=../backend/app/admin-extension pnpm ext:check`；端到端 `pnpm e2e`。
  （2026-10-19，评审修订后：core 865、ext-geo 5、runtime 520、app 1204 个测试；前端 Vitest 754 个；门户 10 个；扩展 7 个；e2e 46 个，全部通过。）
- [x] `ExternalJobCancelIT`：排队中的作业经流程取消即不执行、取消流程只运行一次（系统身份、取消人、没有尝试与用量）；执行中的作业经流程取消，尝试结束后取消流程得到它记下的全部用量；
  操作员与请求人经接口取消同样调用取消流程并带上取消人；没有 `onCancelled` 的类型照旧不调用；步骤对其他类型的作业与不存在的作业回答相同的 404（`.ifOpen()` 也一样）；
  已结束的作业 422、`.ifOpen()` 为不报错且不再记录；流程回滚后作业仍开放并照常完成；取消流程不能经 `/api/processes` 调用（`*` 也 403 `PROCESS_INTERNAL`）。`ExternalJobIT` 的取消测试不变。
- [x] 单元测试：core `ExternalJobTypeTest`（`onCancelled` 与原构造器）、`ExternalJobCancellationTest`；runtime `ExternalJobChecksTest`（取消流程须存在、`internal()`、输入类型）、`CancelExternalJobTest`
  （只认声明的类型、操作人与时间、`ifOpen`、未声明的类型）。
- [x] 邮件：`MailIT`（只声明门户的模板链接到门户的页、全部入口的模板仍用全局路径、旧链接照常退订）；`MailChecksTest`（不在 SPA 之下、未知入口、非相对路径都是错误；相对路径的判断）。
- [x] 前端：`MailUnsubscribe.test`（四种状态、只 POST 一次、读地址栏、亮暗两种外观过 axe）、后台 `MailUnsubscribePage.test`（不变，仍通过）、门户 `App.test`（退订页无需登录、只 POST 一次）；
  `theme.test.ts`（混合背景的对比度、原来的值不通过、各组件的类名）；`testing.test.tsx`（违规即失败并说出规则、检查两种外观、失败后不留暗色、可限定根元素）；`app-check.test.ts`（测试工具的版本）；
  `a11y.spec.ts` 改用 `@jabiz/ui/testing/playwright` 并加上门户的退订页。
- [x] `RetentionIT`：两种存档可声明保留期并进入到期报告；按对象与按编号的法律保全计为保全；数据视图只读、需要 `audit.read`、不含内容、文件名与标题。`RetentionChecksTest`：两种实体从时间字段起算可通过。

**兼容**（线 1.2 内）：只新增。`ExternalJobType` 增加 record 组件 `onCancelled`（17 → 18），原 14 参与 17 参构造保留；`MailTemplates`、`MailChecks` 原构造保留。
没有 `onCancelled` 的类型、没有配置 `unsubscribe-paths` 的部署行为不变；`StatementBudgetIT` 的预算不变。有意的可见变化：暗色的次要文字稍亮、暗色控件背景稍亮；示范门户的退订链接指向门户。

**独立评审之后的修订**（2026-10-19）：
1. M1 缺省拒绝：`CancelExternalJob` 缺省只取消该类型、由流程的操作人开始的作业，别人的与不存在同一个 404；`.requestedBy(ctx -> 用户)` 代表已知所有人，`.anyRequester()` 须显式（D52 第 2 条、11 §4a、CLAUDE.md）。
2. M2 从应用 SPA 证明测试辅助函数：`@jabiz/client/vite` 在 Vitest 中把 `vitest`、`vitest-axe` 指向 SPA 自己的副本（`TEST_PACKAGES`）；Playwright 的辅助函数只用 `@playwright/test` 的类型，
   由调用方交出 `expect`（`expectAccessible(page, 名称, { expect })`，另有 `accessibilityViolations(page)`）；`useAppearance` 改名 `setAppearance`，去掉 e2e 的 `rules-of-hooks` 例外；
   示范门户新增 Vitest 测试 `src/a11y.test.tsx` 与以 `tsconfig.e2e.json` 做类型检查的 Playwright 示例 `e2e/a11y.spec.ts`（门户没有自己的 Playwright 配置：它的页面在平台的 e2e 中检查），
   devDependencies 增加 `vitest-axe`、`@playwright/test`、`@axe-core/playwright`（平台的版本，`app:check` 检查）。
3. Low：执行器补记过期租约时以 `SKIP LOCKED` 取作业行（业务流程在长事务中取消不会使领取等待）；取消时先补记该作业的过期租约；`MailUnsubscribe` 读出令牌后即从地址栏去掉，
   状态在一个常驻的 live region 中变化；`theme.test.ts` 比较原始比值并检查 `Combobox` 的触发按钮；`WCAG_TAGS` 冻结且只定义一处；`validRelativePath` 去掉多余的判断；
   11 §4a 写明被取消的尝试的输出文件成为孤儿被清扫；D52 的兼容说明写明 17 参构造保留。
4. 新增测试：`ExternalJobCancelIT`（别人的作业 404 且与不存在相同、`requestedBy` 与 `anyRequester`、结果记录后再取消为 422、取消前租约已过与取消后租约才过时 `onCancelled` 都只一次、
   多次尝试的用量合计、取消后执行中的尝试永久失败仍为 `CANCELLED`、另一事务持有作业行时领取不等待）、`CancelExternalJobTest`、`MailTemplatesTest`（第一个入口没有路径、无效路径在运行时回落）、
   `MailUnsubscribe.test`（`StrictMode` 中只 POST 一次、地址栏去掉令牌）、`vite.test.ts`（测试工具的别名）、门户 `a11y.test.tsx`。
5. CLAUDE.md §6 的 e2e 环境变量加上 `JABIZ_SECURITY_SIGN_IN_RATE_LIMIT_PER_USER_ADDRESS` 与 `..._USER_BURST`（与 CI 相同）。

**未做**：流式结果推送（V-1）；暂停中断正在执行的尝试；长时间暂停后自动失败；`GET /api/external-jobs/{id}` 显示"已暂停"；提供方侧的幂等；RFC 8058 一键退订；到期存档的物理删除；官方 SDK 客户端。

#### 16v-2 按业务参数暂停作业类型（1–1.5 天）

分支 `1.2/phase-16v2-job-gate`，16v-1 合入后从 `1.2/platform` 拉出。实施 D52 第 4 条。

**16v-2 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| 3 | 按业务参数暂停作业类型 | core `ExternalJobType…enabledBy(参数键)`（record 组件 18 → 19；键格式错误由 `problems()` 报告）。runtime `ExternalJobGate`：每次轮询（与 `runPending()`）在任何领取事务之前，对声明了 `enabledBy` 的每个键以系统身份经 `ParamService` 读一次此刻（`Clock`）生效的值；不是布尔 `true`（缺失、`false`、其他类型、读不出来）即暂停。暂停的类型的领取事务名额为 0：照常补记过期租约、给出已取消与次数用尽的结局，不插入领取——排队与等待重试的作业等待、不用掉尝试；执行中的尝试照常结束。`StartExternalJob` 与取消照常（V-3）。暂停、恢复与原因的变化记 INFO，量规 `jabiz.external.job.held`（只有 `job_type`）。`completeWithoutHandler` 暂停时为 `ExternalJobTypeHeldException`，`ScenarioRunner` 报告为该步骤的失败并说明原因。启动检查 `EXTERNAL`：键不在任何 `ControlledParams` 中为警告 |
| 文档 | | D52 第 4 条与 16v-2 的实现说明、11 §4a（"按业务参数暂停"、观测、启动检查、场景回放）、06 §2.3（"暂停作业类型"）、07 §3.1、13（仪表）、CLAUDE.md、`guide/platform-features.md` |

示范应用不声明 `enabledBy`：受控参数要先存在（新建也经受控变更或迁移），否则示范的作业、场景与 e2e 全部暂停；没有自然的用法，不为示范而加迁移（D52 实现说明）。

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm check:api` 不变（接口不变，前端未改动）。
  （2026-10-19，评审修订后：core 867、ext-geo 5、runtime 530、app 1218 个测试，全部通过；`pnpm check:api` 一致。）
- [x] `ExternalJobGateIT`：参数为 `false` 时排队的作业等待、不插入领取、不用掉尝试，开始照常登记，暂停只记一次日志；等待重试的作业同样等待，打开后以第 2 次尝试成功；
  执行中的尝试在参数关闭后照常成功，而下一个作业不被领取；打开后下一次轮询即恢复（暂停与恢复各一条 INFO）；参数缺失或为文本 `"true"` 即暂停；
  预定的修改（`PARAM_SCHEDULE`）到时生效，打开与关闭都一样；暂停中的作业经接口取消，`onCancelled` 得到没有尝试的结局；其他类型不受影响；
  暂停时过期租约照常补记为 `LEASE_EXPIRED`、最后一次的过期使作业 `FAILED`，而不再领取；暂停中的 `completeWithoutHandler` 以 `ExternalJobTypeHeldException` 说明原因；
  场景中 `runExternalJobs` 不领取、`completeExternalJob` 是第 3 步的失败并说明参数为 `false`；
  （独立评审之后）参数读不出来即暂停、只记一条 WARN，恢复后照常；只有一个空位的实例中暂停的类型不占空位；暂停时最后一次租约过期调用失败流程；
  暂停时次数用尽的作业照常 `FAILED` `ATTEMPTS_EXHAUSTED`；各测试只看自己的作业，不看全局的执行数。
- [x] 单元测试：core `ExternalJobTypeTest`（`enabledBy` 的声明与格式、18 参构造器不暂停）；runtime `ExternalJobGateTest`（只有布尔 `true` 放行、每个键只读一次且以系统身份、
  没有参数的类型不读、读不出来即暂停、量规只带类型名、缺失与读不出来记 WARN 而 `false` 记 INFO、读错误不在每次轮询记）、`ExternalJobChecksTest`（键格式错误为错误、不受控为警告、受控的通过、
  启动时没有生效的值或读不出来为警告）。

**独立评审之后的修订**（2026-10-19）：M1 路线图中 16v 一节重复（旧的一份与错放的 16u 的 QuizBuks 块）已删去，QuizBuks 的后续修改写明先建 `qb.ai.enabled`；
L1 缺失或读不出来的参数记 WARN，启动检查对没有生效的值警告；L2 读错误只在变化时记；L3 11 §4a 写明暂停在约一个轮询间隔内生效、正在进行的领取仍可能照常；
L4 共享仪表的注释；L5 13 写明每个键每次轮询多一个查询观测与一条 SELECT；不受控键的警告写明四眼的取舍。

**兼容**（线 1.2 内）：只新增。`ExternalJobType` 增加 record 组件 `enabledBy`（18 → 19），原 14 参、17 参与 18 参构造器保留，都不暂停；`ExternalJobChecks` 原四参与五参构造保留。
不声明 `enabledBy` 的类型行为不变，也不读参数；没有迁移，OpenAPI 不变，`StatementBudgetIT` 的预算不变。

**未做**：暂停中断正在执行的尝试；长时间暂停后自动失败；`GET /api/external-jobs/{id}` 显示"已暂停"（D52 的"未做"）。

**QuizBuks 需要的修改**（不在平台分支；每个平台 PR 合入后在 `1.2/quizbuks` 以同步 PR 做）：
- 16v-1 之后：`qb.ai.questions` 与 `qb.ai.cover` 声明 `.onCancelled(QB_AI_JOB_CANCELLED)` 按实际用量结算，删去 `QB_AI_JOB_STOPPED` 及其 `jabiz.external-job.finished` 订阅；
  `QB_AI_CANCEL` 改用步骤 `CancelExternalJob`；配置 `jabiz.mail.unsubscribe-paths.sponsor` 与 `.app` 并在两个 SPA 中挂载 `<MailUnsubscribe/>`，从运维 §1.2 与上线检查表中去掉"能打开 `/admin/`"的要求；
  改用 `@jabiz/ui/testing(/playwright)` 并删去复制的辅助函数；可选为日记导出声明 `RetentionPolicy.of("GeneratedFile")`。
- 16v-2 之后：两个 AI 类型声明 `.enabledBy("qb.ai.enabled")`，并把 `qb.ai.enabled` 列入 `ControlledParams`；删去 `quizbuks.ai.halted` / `QB_AI_HALTED`，相应修改测试。
  **先建 `qb.ai.enabled`**（布尔，经受控变更或应用自己的迁移写入 `true`），再部署声明了 `enabledBy` 的版本：参数缺失即暂停，否则部署后**所有 AI 作业都暂停**（启动检查对此警告）。

### 16w 外部作业的采用缺口：几种类型的取消、没有用量的尝试、扩展的测试出口（16w-1：1.5–2 天；16w-2 流式推后）

来源：QuizBuks 采用 16v 之后发现的平台缺口，16w 计划（产品负责人 2026-10-19 确认，W-1 至 W-11 全部按建议）。决策 **D52** 的补充（第 2 条可声明几种类型、第 5 条没有用量的尝试、
第 1 条报告没有用量的尝试数）、D38 实现说明第 5 条的修改；12 §9 / §11 的 `@jabiz/admin/testing` 是 D22、D34 的实现说明。没有迁移；OpenAPI 不变；`StatementBudgetIT` 不变。

**确认的问题与回答**（W-1 至 W-11，全部已确认）：

| # | 问题 | 回答 |
|---|---|---|
| W-1 | 是否做流式结果（16w-2） | **推后**：QuizBuks 20 题试运行中超过约 5% 的 AI 尝试超时时才做；做时另立决策 D53 |
| W-2 | 几种类型怎样给出 | `CancelExternalJob.of(List<String>, …)`，不用可变参数 |
| W-3 | 没有用量的尝试给到什么程度 | 只给个数 `unrecordedAttempts`，不给逐次的清单 |
| W-4 | 什么算没有用量的尝试 | 结局为 `LEASE_EXPIRED` 或 `TIMED_OUT` 且没有用量行；`FAILED` 不算（处理器自己的结局，它有机会先记下用量：没有回答的调用先 `recordUsage(估计)` 再重新抛出，评审 M1） |
| W-5 | 迟到实例的用量 | 照记到那次 `LEASE_EXPIRED` 的尝试上（只一次）；结果、输出文件与结局仍不变 |
| W-6 | QuizBuks 怎样为没有用量的尝试计费 | 每次按预留的输入加 `maxTokens` 的输出，与 `ClaudeApi.unanswered` 同一依据（在 QuizBuks 的同步 PR 中） |
| W-7 | 扩展的 lint 是否收紧 | 拒绝 `@jabiz/ui(/*)`、`@jabiz/client(/*)`（提示经 `@jabiz/admin`）与 `@jabiz/ui/testing`（提示 `@jabiz/admin/testing`），`@jabiz/admin/testing` 只在测试中 |
| W-8 | 决策的形式 | 现在只补充 D52 与 D38 的实现说明；D53 只在做 16w-2 时才立 |
| W-9 | 流式请求的上限（只用于 16w-2） | 最长 15 分钟，闲置缺省 30 秒 |
| W-10 | 示范（只用于 16w-2） | 示范应用改用流式 |
| W-11 | PR | 16w-1 一个 PR |

#### 16w-1 几种类型的取消、没有用量的尝试与迟到的用量、扩展的测试出口

分支 `1.2/phase-16w1-adoption-gaps`，从 `1.2/platform`（`1d347de`，16v-2 已合入）拉出。

**16w-1 状态**：✅ 已实施（PR 待建）。

| # | 内容 | 实施 |
|---|---|---|
| 1 | 一个取消步骤可声明几种类型 | runtime `CancelExternalJob.of(List<String>, ctx -> 作业号)`（列表不得为空或重复，保持顺序）；`Metadata` 增加 `jobTypes`（6 → 7，原六参构造保留，`jobType` 为第一个）；判断为 `jobTypes.contains(…)`，缺省拒绝、`.requestedBy` / `.anyRequester()`、同一个 404、`.ifOpen()` 与 422 都不变；`execute` 与 `problems()` 一次报告全部未声明的类型 |
| 2 | 扩展的测试出口 | `frontend/src/lib/testing.ts` 即 `@jabiz/admin/testing`（转出 `@jabiz/ui/testing` 的 `expectAccessible`、`WCAG_TAGS`；只有 Vitest 的，不做 Playwright 版本）；`tsconfig.extension.json` 的 `paths` 与 `vite.config.ts` 的别名（在 `@jabiz/admin` 之前）；扩展的 lint（W-7）分页面与测试两份配置；`src/lib/testing.test.ts` 保证 `@jabiz/admin` 与生产源码不引用测试出口（生产包没有 Vitest 与 vitest-axe）；示范扩展的页面测试以它在亮暗两种外观下过 axe |
| 3a | 没有用量的尝试数 | core `ExternalJobCancellation`（10 → 11）、`ExternalJobFailure`（9 → 10）、`ExternalJobCompletion`（9 → 10）在最后增加 `unrecordedAttempts` 与 `hasUnrecordedAttempts()`，原构造保留（为 0）；runtime `ExternalJobRecorder.attemptUsage` 一条语句（尝试 `LEFT JOIN` 用量）读出合计与个数，代替 `RunExternalJobCallback` 中的 `usage()`，语句数不变；操作记录的摘要带上个数 |
| 3b | 迟到实例的用量 | `ExternalJobExecutor.recordAttempt` 插入尝试冲突时，已记的尝试为 `LEASE_EXPIRED` 且没有用量行即在同一事务（持有作业行锁）中补记用量（`ExternalJobRecorder.insertLateUsage`，`ON CONFLICT (job_id, attempt_no, metric) DO NOTHING`）；结果、输出文件与结局不变（`DISCARDED`）；提交后计入 `jabiz.external.usage` 并记 WARN；结局流程之前到的使那次尝试不再算没有用量，之后到的只改变用量报表、不再调用流程（11 §4a） |
| 文档 | | D52（第 1 条的一点、第 2 条的补充、第 5 条、理由、放弃的方案、16w-1 实现说明）、D38 实现说明第 5 条、11 §4a、06 §2.3、12 §8 / §9 / §11、CLAUDE.md §4、`guide/admin-extension.md`、`guide/platform-features.md`、用量报表模板的说明 |

**验收**
- [x] `./gradlew check` 全部通过（含 `:app:platformCheck`、场景快照、覆盖率门禁）；前端 `pnpm lint`、`typecheck`、`test`、`check:api`（接口不变）；
  `JABIZ_ADMIN_EXTENSION=../backend/app/admin-extension pnpm ext:check`；示范门户 `app:check`；端到端 `pnpm e2e`。
  （2026-10-19，评审修订后：core 873、ext-geo 5、runtime 540、app 1235 个测试；前端 Vitest 769 个；扩展 8 个与 bundle 步骤；e2e 46 个（修订前；修订不改界面），全部通过。）
- [x] `CancelExternalJobTest`：列出的任何类型都取消（操作人、时间、操作）、列表外的类型与不存在相同、空与重复的列表被拒、全部未声明的类型一次报告、单一类型的形式不变、
  `requestedBy` 与 `anyRequester` 对几种类型同样适用。
- [x] `ExternalJobCancelIT`：两种类型的步骤各取消一个；第三种类型的作业与不存在同一个 404（`ifOpen` 也一样）；别人的作业仍 404。
- [x] `ExternalJobUnrecordedIT`（新）：失败计入租约过期的尝试；完成计入之前过期的尝试；取消计入实例死掉的执行中尝试；排队中取消的为 0；超时而没有用量的计入、有用量的不计；
  `FAILED` 而没有用量的不计；结局流程之前到的迟到用量照记并使个数为 0（计数器增加）；之后到的只进报表、不再调用流程；重复的迟到记录只写一次；迟到的结果与文件仍不交出；
  各测试之后断言 `sys_external_job*` 上没有 UPDATE / DELETE / TRUNCATE。`ExternalJobIT.aLateInstanceDropsItsResultAndTheCompletionRunsOnce` 另断言迟到的用量照记、完成流程得到合计且个数为 0。
- [x] 单元测试：core `ExternalJobCancellationTest`、`ExternalJobOutcomesTest`（新：原构造器、`hasUnrecordedAttempts`、`toString` 不含结果与消息）；runtime `ExternalJobAttemptUsageTest`（新：只有过期与超时而没有用量的计入）。
- [x] 前端：`extension-lint.test.ts`（`@jabiz/admin/testing` 在测试中允许、在页面中拒绝；`@jabiz/ui`、`@jabiz/client`、`@jabiz/ui/testing` 被拒并提示替代；测试中其他规则照旧）、
  `src/lib/testing.test.ts`（即 `@jabiz/ui/testing` 的辅助函数；`@jabiz/admin` 与生产源码不引用它）、示范扩展 `StockOverviewPage.test.tsx` 的 axe 测试。

**兼容**（线 1.2 内）：只新增。四个 record 增加组件（`CancelExternalJob.Metadata` 6 → 7、`ExternalJobCancellation` 10 → 11、`ExternalJobFailure` 9 → 10、`ExternalJobCompletion` 9 → 10），原构造器全部保留；
只有 record 解构与按组件的反射需要改写，字面量 `CancelExternalJob.of(null, …)` 有了歧义；把这三种输入写成 JSON 交给流程接口的测试（伪造的完成，期望 403）要带上
`unrecordedAttempts`，否则在权限检查之前即因缺少原始类型的值而 400（示范场景 `product_copy.yml` 相应加上）。不用 `unrecordedAttempts` 的应用没有变化。
有意的可见变化：迟到实例的用量出现在 `sys_external_job_usage`、报表 `jabiz.external_job_usage` 与计数器中。扩展的 lint 只拒绝 D22 本来就不允许的引用
（示范扩展与 QuizBuks 的扩展都只引用 `@jabiz/admin`，不受影响）。

**未做**：尝试中报告的用量立即写入；平台自己估计没有用量的尝试的用量；逐次的清单；`@jabiz/admin/testing` 的 Playwright 版本；报表中没有用量的尝试一列；流式结果（16w-2）；
迟到的用量与结局流程的事务恰好同时提交的并发测试（一条语句一个快照，由设计保证；结局流程的步骤中不能阻塞地等待）。

**独立评审之后的修订**（2026-10-19，没有 High）：
1. M1：`FAILED` / `EXTERNAL_CALL_FAILED` 而没有用量的尝试照 W-4 不计入个数；D52 第 5 条、11 §4a 与 CLAUDE.md 写明调用计费的提供方的处理器捕获 `ExternalCallException`、
   先 `recordUsage(估计)` 再重新抛出，去掉"处理器回答了"的错误说法；测试 `aFailedAttemptWhoseCallGotNoAnswerIsNotUnrecorded`。
2. M2：扩展的 lint 以 `no-restricted-syntax` 拒绝 `import()` / `require()` 引用 `@jabiz/ui*`、`@jabiz/client*` 与（非测试中）`@jabiz/admin/testing`，`files` 扩大到全部 JS / TS 扩展名；
   测试的范围加上 `test/` 目录（共用辅助文件放在那里，`guide/admin-extension.md`）；构建后的检查：Vite 插件 `noTestCodeInBundle` 在通用后台的每次构建中、`ext:check` 的 `bundle` 步骤
   在带扩展构建后读回 `assets/*.js`，有 Vitest、`@vitest/*`、vitest-axe 或 axe-core 即失败（以页面中引用 `@jabiz/admin/testing` 手工验证过会失败）；`testing.test.ts` 的模式认出副作用
   import、`import()`、`require()` 与 `export … from`。
3. M3：上面 W 表的 W-8 至 W-11 改正（原表把不做 Playwright 版本当作 W-8，移到第 2 项）。
4. Low：`CancelExternalJob.Metadata` 只要求 `jobType` 是 `jobTypes` 之一、没有 null（L1）；11 §4a 写明超时尝试的部分用量可能偏少（L2）与迟到的用量可能改变已结束的月份（L5）；
   重复的记录（已记的尝试不是 `LEASE_EXPIRED`）回答作业的结局而不是 `DISCARDED`、不记迟到的 WARN（L3，`ExternalJobIT.aRecordRepeatedAfterItsCommitReportsTheJobsOutcome`）；
   `guide/admin-extension.md` 改正 `@jabiz/admin` 导出的内容、12 §11 加上"经 `@jabiz/admin`"（L4）；用量合计溢出时停在 `Long.MAX_VALUE` 并记 WARN。
5. 新增测试：租约先被记为 `LEASE_EXPIRED` 的超时尝试（有用量与没有用量）、取消时补记过期租约之后迟到的用量（`ExternalJobUnrecordedIT`）。
   `unrecordedAttempts` 在 JSON 中保持严格（缺少即转换失败，拒绝而不是放行）。

**QuizBuks 需要的修改**（不在平台分支；合入后在 `1.2/quizbuks` 以同步 PR 做）：
- 取消：`QB_AI_CANCEL` 用一个步骤 `CancelExternalJob.of(List.of(AiQuestionsJob.TYPE, AiCoverJob.TYPE), ctx -> externalJobId).ifOpen()`；删去 `QB_AI_CANCEL_QUESTIONS_JOB`、
  `QB_AI_CANCEL_COVER_JOB`、`cancelPlatformJob`、两处 `CallProcess.when` 及其消息、`MessagesTest` 与 `ProcessAccessIT` 中的条目，并修改文档。
- axe：`admin-extension/src/ai.test.tsx` 改用 `@jabiz/admin/testing` 的 `expectAccessible()`，删去复制的辅助函数。
- 计费（W-6）：`QB_AI_JOB_CANCELLED`、`QB_AI_JOB_FAILED`、`QB_AI_JOB_COMPLETED` 对每次没有用量的尝试计 `reservedInputTokens` 的输入加 `maxTokens` 的输出
  （题目 `ClaudeApi.maxTokens(count)`，封面 `AiCoverJob.MAX_TOKENS`；取自作业保存的参数，费用经 `AiCost`），测试 `anAttemptWhoseInstanceDiedIsChargedItsEstimate`
  （失败、取消、完成各一）与 `aLateAttemptsRecordedUsageIsChargedNotTheEstimate`；运维 §7.8 删去"实例崩溃的尝试计零"。

#### 16w-2 流式结果（推后）

**16w-2 状态**：⏸ 计划中、推后（W-1）。只在 QuizBuks 20 题试运行中超过约 5% 的 AI 尝试超时时才做；做时另立决策 **D53**（W-8），W-9（最长 15 分钟、闲置缺省 30 秒）、W-10（示范改用流式）只适用于那时。

### 16y 手工处理待办（0.5 天）

来源：QuizBuks 的核对待办（Stripe 答复不符等）没有流程会关闭，后台也没有关闭的操作（需求方 2026-10-22 同意）。分支 `1.2/phase-16y-task-resolve`，从 `1.2/platform`（`4b54187`）拉出。

- 流程 `TASK_RESOLVE`（权限 `task.resolve`，平台不授予任何角色）：本人看得到的开放待办以 `DONE` / `CANCELLED` 关闭，说明必填，记关闭人与 `closeNote`（迁移 V43）；
  审批待办拒绝（`TASK_CLOSED_BY_ITS_PROCESS`），已关闭的拒绝（`TASK_NOT_OPEN`），看不到的 404。设计 18 §5.3a。
- 通用后台 `/tasks` 的"处理"（持有 `task.resolve` 时，非审批待办）。
- 测试：app `TaskIT`（看得到才能处理、说明必填、只处理一次、审批待办拒绝、记入审计）、前端 `TasksPage.test.tsx`。

**16y 状态**：✅ 已实施（PR 待建）。

### 16z 登录页显示构建的提交（0.2 天）

来源：需求方 2026-10-22，为确认部署的是最新版本。分支 `1.2/phase-16z-build-commit`。约定插件把 `JABIZ_BUILD_COMMIT` 作为 `VITE_JABIZ_BUILD_COMMIT` 传给 SPA 的构建，
通用后台的登录页在表单下显示前 12 位；`SignInForm` / `AuthFrame` 加可选的 `footer`；平台 `Dockerfile` 收 `--build-arg JABIZ_BUILD_COMMIT`。设计 17 §3.1。
测试：`LoginPage.test.tsx`（有与没有提交）。

**16z 状态**：✅ 已实施（PR 待建）。

### 16za 验证邮箱的较早链接仍有效（0.3 天）

来源：需求方 2026-10-23（QuizBuks：注册后两封验证邮件，第一封的链接无效）。分支 `1.2/phase-16za-verify-links`。决策 D53：验证邮箱的较早、未过期的链接仍有效，
先用的生效（`MailTokens.consumeAnyUnused`）；注册完成页的重新发送放在"没有收到邮件？"之后，链接无效页加一句提示。设计 18 §5.6。测试：`SignUpIT`、`blocks.test.tsx`。

**16za 状态**：✅ 已实施（PR 待建）。

### 16zb 以邮件中的链接登录（2 天）

来源：需求方 2026-10-23（QuizBuks：分享一个发布的链接，只输入邮箱即可开始答题）。分支 `1.2/phase-16zb-email-link`。决策 D54：入口开启 `email-link` 后，
`POST /api/auth/email-link` 寄出一次性登录链接（任何地址同样答复），打开链接登录、接管可预占的账号或为无人使用的地址开户，第二因素照旧；
`@jabiz/client` 的 `requestEmailLink` / `signInWithEmailLink`，`@jabiz/ui` 的 `EmailLinkForm` 与 `MailLinkPage` 的 `email-link` 页。设计 10 §15.11。
测试：`EmailLinkIT`、`SignInEntriesTest`、`EmailLink.test.tsx`、`AuthContext.test.tsx`、`account.test.tsx`。

**16zb 状态**：✅ 已实施（PR 待建）。

### 16zc 可以尚未设置的业务参数（0.5 天）

来源：需求方 2026-10-23（QuizBuks：银行转账充值尚未配置时，商家看到的是一串"业务参数 … 没有生效的值"）。分支 `1.2/phase-16zc-optional-params`。
平台步骤 `LoadParams.optional(ctx -> 业务时间, 结果键, key…)`：没有生效值的键在 `ParamValues` 中缺席而不报 `PARAM_NOT_FOUND`；
`ParamValues.find(key, 类型)`（`Optional`）与 `has(key)`；`ParamService.loadAvailable`（平台代码）。兼容的新增，`LoadParams.of` 不变。设计 04 §9、06 §2.1。
测试：`ParamValuesTest`、`ParamServiceIT.optionalParametersWithoutAValueAreAbsent`。

**16zc 状态**：✅ 已实施（PR 待建）。

### 16zd 每一页都标明测试系统（0.5 天）

来源：需求方 2026-10-24（QuizBuks：测试环境与正式环境运行同一镜像，页面要非常明显地区分）。分支 `1.2/phase-16zd-environment-badge`。
运行时设置 `jabiz.web.environment`（环境变量 `JABIZ_WEB_ENVIRONMENT`）：`production` 为正式系统，其他名字（缺省 `test`）为测试系统——没有声明自己是正式的系统永远不会看起来像正式的。
`GET /api/auth/entries/{name}` 多返回 `environment`，前端登录前就读到；`@jabiz/client` 的 `useEnvironment()`，`@jabiz/ui` 的 `EnvironmentBanner`（警示色的通栏横条：
环境名大写 + "测试环境，不是正式版"，三种语言，并在文档标题前加 `[TEST]`；正式系统与尚未读到时什么也不显示），`AppShell` 与 `AuthFrame` 自己渲染它，
通用后台与建在它们上的控制台因此每一页（含登录页）都有；自带外框的前端把它放在外框顶部。名字只允许字母、数字、空格、连字符（至多 32 字符），
`SpaConfigCheck` 检查。设计 17 §3.2、10 §15.1。
测试：`SpaConfigCheckTest`、`SignUpIT`（`environment: test`）、`environment.test.tsx`、`environment-banner.test.tsx`、`app-shell.test.tsx`、`LoginPage.test.tsx`、e2e `login.spec.ts`。

**16zd 状态**：✅ 已实施（PR 待建）。

### 16ze 应用邮件中的登录链接与按地址退订（1 天）

来源：需求方 2026-10-24（QuizBuks：只开放给指定邮箱的发布，给清单中的每个地址寄一封邮件，点链接直接进入答题页；选了一封邮件、一次点击的方案）。
分支 `1.2/phase-16ze-mail-invite`。决策 D55：`MailTemplate.signInLink(有效期)`（应用模板能取的唯一平台令牌 `jabiz.signIn`，随之声明 `entry` 与 `to`；
有效期 ≤ `jabiz.security.email-link.max-ttl`，缺省 30 天，启动检查）；`SendMail` 发送时检查入口与返回路径（422 `MAIL_SIGN_IN_LINK`）；打开链接即 D54 的流程。
通知可发给没有账号的地址：退订令牌代表地址，`SEC_MAIL_ADDRESS_OPT_OUT`（`internal()`，由退订接口以系统身份运行）写 `sys_mail_address_optout`（迁移 `db/jabiz/V44`，
平台实体 `MailAddressOptOut`），投递对该地址的该模板记 `SKIPPED`。设计 18 §5.6、10 §15.11。
测试：`MailTemplateTest`、`MailChecksTest`、`JwtServiceTest`、`MailIT`（应用邮件的链接开户与登录、入口与路径的拒绝、地址退订与大小写）、`ProcessAccessIT`。

**16ze 状态**：✅ 已实施（PR 待建）。

### 16zf-a 裸域名转向到一个路径（0.2 天）

来源：需求方 2026-10-25（QuizBuks：答题人前端移到 `/taker/`、招商网站在 `/biz/`，裸域名 `https://{host}` 缺省转到 `/biz/`）。分支 `1.2/phase-16zf-a-root-redirect`。
`jabiz.web.root-redirect`（环境变量 `JABIZ_WEB_ROOT_REDIRECT`）：对恰好 `/` 的 `GET` / `HEAD` 在查找 SPA 之前 302 到该路径；只能是本主机的绝对路径（`SpaConfigCheck`）。
`jabiz.web.redirects[i].from` / `.to`：搬走的前缀，其下路径 301 到新前缀下的同一路径（此前印出、寄出的链接仍有效）。两者都保留查询串。不设时与从前相同。设计 17 §3.2。
测试：`SpaFallbackFilterTest`、`SpaConfigCheckTest`。

**16zf-a 状态**：✅ 已实施（PR 待建）。

### 16zf-b 静态站点的多页（0.2 天）

来源：需求方 2026-10-25（QuizBuks 招商网站 `/biz/`：每种语言一组页面，地址如 `/biz/zh/pricing/`）。分支 `1.2/phase-16zf-b-static-pages`。
`StaticPages`：没有入口的 SPA 的每个目录可以有自己的 `index.html`，启动时扫描一次，`SpaFallbackFilter` 对命中目录的路由交出该页；其他路由仍回退到首页。设计 17 §3.2。
只算该站点自己拥有的目录（`/` 上的站点看得到所有 SPA 的文件，别的 SPA 的页面归它们）；目录名带点的不是客户端路由，不算。`HEAD` 与从前一样不回退（只有 `GET` 的路由回退）。
测试：`SpaFallbackFilterTest`、`StaticPagesTest`（含 jar、嵌套 jar 与展开目录的地址）。

**16zf-b 状态**：✅ 已实施（PR 待建）。

### 16zg 经应用自己的邮件服务器发信（1 天）

来源：需求方 2026-10-25（QuizBuks Q29：商家用自己的 SMTP 服务器发邀请，平台的服务器只发平台自己的邮件）。分支 `1.2/phase-16zg-mail-sender`。决策 D56。
核心 `MailSenderSettings`（主机、端口、TLS、用户名、密封的密码、发件地址与名称，`problems()` 给出平台拒绝的理由）与 `MailSenderSource`（应用声明的实体与键字段，同步地把一行换成设置）；
核心 `SealedSecrets`（AES-GCM，`JABIZ_SEAL_KEY`），运行时 `SecretSealer` 与步骤 `SealSecret`；`SendMail.via(ctx -> 键)`，`sys_mail_message.sender_key`（V45）；投递经 `MailSenders` 为每次发送建发送器（超时、认证、TLS、证书校验），
失败记服务器的理由、绝不回退到平台的服务器；启动检查 `MAIL`（一个来源、实体与字段存在、有密封密钥；测试开关在非 dev 告警，且只对本机的服务器生效）。设计 18 §5.6、10 §6。
测试：`MailSenderSettingsTest`、`MailSenderSourceTest`、`SealedSecretsTest`、`MailChecksTest`（来源的检查）；`MailIT` 以第二个本地 SMTPS 服务器（要登录）：以商家名义到达、
密码错 / 键不存在 / 未验证 / 只有明文的服务器都 `FAILED` 且平台的服务器收不到，改正后重试经商家的服务器发出。
独立评审之后：测试开关只放宽本机的服务器（误开在生产不削弱商家服务器的校验）；两个来源经 `SendMail.problems` 不再抛异常而由 `MailChecks` 一次报告；D56 的剩余风险写明可达性探测、`sensitive()` 由应用声明、`SealSecret` 的密钥检查只覆盖邮件来源。

**16zg 状态**：✅ 已实施（PR 待建）。

### 16zi 菜单分节（0.5 天）

来源：需求方 2026-10-26（QuizBuks Q34b：商户后台的左边菜单按业务分组、组间加分割线）。分支 `1.2/phase-16zi-nav-groups`。兼容的新增，向前合并到 1.3。
`@jabiz/ui` 的 `ShellNav` 新属性 `groups`（`ShellMenuGroup`：`key`、可选的 `label`、`items`），代替 `items` 使用：每节一个 `SidebarGroup`，
有标题的节以 `role="group"` 与标题命名，第二节起前面一条 `SidebarSeparator`，空节不显示；`items` 的用法不变。设计 12 §12。
测试：`app-shell.test.tsx` 的分节（空节不显示、两条分割线、带标题的节是有名称的组且包含其项、没有标题的节不是组、当前页标记、axe）。

**16zi 状态**：✅ 已实施（线 1.2，PR #244），向前合并到 1.3。

### 16zj 提示安装到主屏幕（1 天）

来源：需求方 2026-10-27（QuizBuks Q38：引导答题者把 App 添加到手机桌面）。分支 `1.2/phase-16zj-pwa-install`。兼容的新增，向前合并到 1.3。
浏览器不允许网页自动添加到主屏幕：`@jabiz/client` 的 `useInstallPrompt()`（纯函数 `installSituation`：`prompt` / `ios` / `menu` / `in-app` / `installed` / `none`；
`registerServiceWorker` 一开始就接住 `beforeinstallprompt`）与 `@jabiz/ui` 的 `PwaInstallBanner`、`PwaInstallGuide`（iOS 的分步指引、主屏幕 App 须再登录；
关掉后 30 天不再出现、3 次后不再出现，`localStorage`；`dismissible={false}` 作为固定入口）。示范门户在登录后的外框中显示。设计 12 §PWA。
测试：`install.test.ts`（各浏览器与 App 内置浏览器的 UA、iPad 自称 Mac、已安装、事件只用一次、拒绝后再提供、`appinstalled`、关闭的记忆与存储不可用）、
`install.test.tsx`（各情况的文字与按钮、iOS 指引、关闭规则、固定入口、亮暗 axe）。

**16zj 状态**：✅ 已实施（线 1.2，PR #258），向前合并到 1.3。

### 16zk Facebook 与 LINE 登录（2 天）

来源：需求方 2026-10-27（QuizBuks Q40：答题者与商户可用 Facebook、LINE 注册与登录，登录页参考淘宝，邮箱按方案 A）。分支 `1.2/phase-16zk-social-oidc`。兼容的新增，向前合并到 1.3。决策 D61。
提供方的 `kind` 增加 `facebook` / `line`（缺省 issuer、`client_secret_post`、Facebook 的发现文档地址与令牌端点）；`IdTokenValidator` 只对 `line` 接受 HS256（client secret）；
提供方设置 `sign-up-unverified-email`：不担保的邮箱照样开户（未验证、可预占、寄出验证邮件）；`SPONSOR_EMAIL_VERIFY` 在本账号的会话中（已登录的 `/api/auth/account/verify-email/check|confirm`）代替当前密码，`@jabiz/client` 的 `checkVerificationLink` / `confirmVerificationLink` 有会话时先在会话中问；
`@jabiz/ui` 的 `FacebookMark`、`LineMark` 与 `OidcButtons` 的 `layout="icons"`（`SignInForm` 的 `oidcLayout`）。设计 10 §12、§15.7、12 §auth。
测试：`IdTokenValidatorTest`（HS256 正确与错误的密钥、`line` 以外拒绝 HS256、`none`、以 RSA 公钥作 HMAC 密钥）、`OidcProvidersTest`（新种类的缺省与启动检查）、
`OidcClientTest`（`client_secret_post`、Facebook 的发现文档与缺省令牌端点）、`OidcUnverifiedSignUpIT`（LINE 的 HS256 与 `client_secret_post`、未担保的邮箱开户为可预占、寄出验证、已被使用即 403、没有邮箱不开户、本人会话中验证保留关联、他人以链接接管删除关联）、
前端 `blocks.test.tsx`（`OidcButtons` 的图标排列与标志、会话中验证、会话不被接受时改为匿名并提示，亮暗 axe）。

**16zk 状态**：✅ 已实施（线 1.2，PR #266；决策改号 D61，PR #275），向前合并到 1.3。

---

## 阶段 17：线 1.3 的通用能力（外部商店平台的接入）

线 1.3 的阶段（版本线表）：应用要作为第三方商店平台（Shopify 一类）的应用上架时，平台需要的通用能力。各阶段先出计划、经确认再实施。

### 17a 入站 Webhook：只签正文的 HMAC 方案、不签名的事件号与重放、验签失败的状态码（已确认 2026-10-26，已实施，决策 D57）

**缘由**：D37 的两种签名方案（`stripe`、`hmac-sha256`）都签了时间戳与事件号，所以"时间容差 + 按事件号去重"能挡住重放。
Shopify 一类的发送方只对**原样正文**签名（`X-Shopify-Hmac-SHA256` = Base64(HMAC-SHA256(密钥, 正文))），时间（`X-Shopify-Triggered-At`）、
主题（`X-Shopify-Topic`）、事件号（`X-Shopify-Event-Id`，同一事件的各次投递相同；`X-Shopify-Webhook-Id` 是投递号）与账户（`X-Shopify-Shop-Domain`）都在**不签名的请求头**里；
正文本身多数不含事件号与主题。它的应用审核还要求验签失败答 **401**（D37 第 6 条是 400）。这三点都要改 D37，所以新增决策。

**实施结果**（分支 `1.3/phase-17a-inbound-shopify`）：按下表实施，写成决策 D57（补充 D37），设计见 11 §2.5.1。与计划不同的两处（D57"实施中的细化"）：
- 17a-4 的正文护栏与事件号唯一键都**按类型**：`(provider, event_type, external_event_id)` 与 `(provider, event_type, body_sha256) WHERE replay_guard`。
  Shopify 的一次动作给几个主题同一个事件号，`orders/create` 与 `orders/updated` 的正文可以相同，跨类型的键会吞掉合法事件；因此不建 `sys_inbound_ignored`，白名单外的类型照旧不存储。
  代价：截获者能以另一个已列出的主题再送一次同一正文，主题不可信（消费者以正文判断含义）。
- 17a-5 的元数据不加到平台实体 `InboundEvent`（没有 JSON 字段类型），只经事件载荷与 `LoadInboundEvent` 给出。
- 另：外部类型的 `/` 在 Outbox 事件类型中换成 `.`（`orders/paid` → `jabiz.inbound.<提供方>.orders.paid`，平台事件类型不允许 `/`）；拒绝状态码由 `InboundRejectedException` 带出，控制器不变。

**决定（已确认，写成决策 D57，补充 D37，不取代）**

| # | 决定 |
|---|---|
| 17a-1 | **新签名方案 `body-hmac-sha256`**（core `com.jabiz.inbound`，同步纯函数）：签名头名、编码（`base64` / `hex`）与"事件号头""类型头""账户头"都写在提供方配置的 `signed-body` 下（缺省即 Shopify 的四个头名与 Base64），方案名不叫 `shopify`（平台不绑一家）。常量时间比较，多个密钥任一匹配即通过（换密钥）。签名头缺失或重复、不是合法 Base64 / hex 即 `MALFORMED` |
| 17a-2 | **没有签名的时间**：`InboundVerification` 的 `signedTime` 对这种方案为空，`sys_inbound_event.signed_time` 改为可空（迁移）；配置 `tolerance` 对它是启动错误（不能给出它做不到的保证）。消费者见到的时间只有接收时间 |
| 17a-3 | **事件号、类型取自不签名的请求头**（`signed-body` 方案专有）：格式照旧（事件号 1–255 个可见 ASCII，类型过白名单）；缺失即 400。文档与 `LoadInboundEvent` 的说明写明：**这两项不可信，只用来去重与路由**，消费者必须从已签名的正文核对内容（同 D37 第 2 条"签名不等于内容可信"）|
| 17a-4 | **重放护栏**：因为事件号不签名，截获一次请求的人可以换个事件号再送同一正文。对这种方案另加唯一键 `(provider, body_sha256)`：同一提供方的同一正文只存一次，第二次答 200 并记 `DUPLICATE`（发送方的重试本就是同一正文，行为不变）。白名单外的类型也只记哈希（不存正文），使"以别的主题重放"同样落空 |
| 17a-5 | **账户等元数据头**：提供方可列出 `metadata-headers`（至多 8 个，每个值至多 255 个可见 ASCII），按原样存进新列 `sys_inbound_event.metadata`（jsonb），事件载荷与 `LoadInboundEvent` 给出；同样标明**不签名**。不在列表中的头一概不存 |
| 17a-6 | **拒绝的状态码按提供方配置**：`reject-status`（`400` 缺省、可选 `401`）只用于签名失败（`MISSING_HEADER`、`MALFORMED`、`NO_MATCH`）；其他拒绝（大小、编码、JSON）仍是 400。正文与原因照旧不回给发送方 |
| 17a-7 | **示范与工具**：`app` 的 `application-dev.yml` 加一个 `demo-shop` 提供方（`body-hmac-sha256`、`reject-status: 401`、元数据头 `X-Shopify-Shop-Domain`），`tools/demo/inbound-demo.sh` 能为它签名；场景回放步骤 `inbound` 支持给出请求头（`headers:`）|

**不在 17a（建议移到"宿主入口"阶段，17b）**：ROADMAP 版本线表与需求的 17a 写了"公开接口的限流"。现有公开接口只读，已按客户端地址限流（15 §5、D47）。
商店前台对应用的匿名请求经商店平台的**应用代理**（App Proxy）到达：来源地址都是平台的代理，按地址的桶会把所有商店的访客挤进同一个桶；
真正的客户端地址在不签名的 `X-Forwarded-For` 中，代理请求由查询参数 `signature`（hex HMAC，签全部查询参数）认证。
所以前台的限流只能在"验签过的代理请求"这一入口上按（商店、访客键、转发的地址）做，与入口本身一起设计才有意义。

**要改的模块与类**
- core `com.jabiz.inbound`：新 `BodyHmacSignature`（实现 `InboundSignatureScheme`；`sign` 供测试与回放）、`InboundSchemes` 登记；`InboundVerification` 允许接受而无签名时间（构造检查随之放宽）。
- runtime `com.jabiz.runtime.inbound`：`InboundWebhookProperties`（`signed-body`、`metadata-headers`、`reject-status` 与校验）、`InboundWebhookChecks`（新组合的启动检查：`tolerance` 与 `signed-body` 同时出现、头名重复或非法、元数据头过多）、
  `InboundEventExtractor`（按方案从头或正文取事件号与类型）、`InboundReceiver`（`body_sha256` 去重、元数据）、`RecordInboundEvent` / `InboundEvents` / `LoadInboundEvent`（元数据，空的签名时间）、`InboundWebhookController`（按提供方的拒绝状态码）、`InboundEntities`（实体 `InboundEvent` 加 `metadata`）。
- 迁移 `db/jabiz/V46__inbound_body_hmac.sql`：`signed_time` 去掉 NOT NULL；加 `metadata jsonb`；部分唯一索引 `(provider, body_sha256) WHERE replay_guard`（`replay_guard boolean NOT NULL DEFAULT false`，只有新方案的行为真）；白名单外的哈希另存 `sys_inbound_ignored`（`provider`、`body_sha256` 唯一、`received_time`，保留策略同 `InboundEvent`）。全部只追加（`jabiz_protect_append_only`），封存照常。
- 文档：`11-ledger-events-jobs.md` §2.5、`09-decisions.md` D57、`07-quality.md`（回放步骤的 `headers`）、根 `CLAUDE.md` 入站 Webhook 一句（不新增规则，只补"不签名的头只用于去重与路由"）。

**测试清单**
- core：`BodyHmacSignatureTest`（Base64 与 hex、多密钥、篡改一字节、头缺失 / 重复 / 非法编码、常量时间比较的路径）、jqwik 性质测试（签名后必通过、任一字节变化必失败）。
- runtime 单元：`InboundWebhookPropertiesTest` / `InboundWebhookChecksTest`（新配置的每个错误）、`InboundEventExtractorTest`（从头取事件号与类型、缺失、非法）、`InboundReceiverTest`（拒绝状态码按提供方）。
- app 集成 `InboundWebhookIT` 新用例：`demo-shop` 的正确请求 → 存档、发布事件、元数据可读；签名错 → 401，大小超限 → 400；同一正文换事件号再送 → `DUPLICATE`、不再发布；白名单外的类型 → 200 且只记哈希，再以白名单内的类型送同一正文 → `DUPLICATE`；`signed_time` 为空；只追加表上没有 UPDATE / DELETE。原有 `stripe` 与 `hmac-sha256` 的用例不变。
- 场景回放：一个 `demo-shop` 场景（带 `headers:`）与快照；已有场景快照不变。
- `./gradlew check`（含 `platformCheck`、覆盖率门禁）、`StatementBudgetIT` 不变（入站不在其路径上）。

**风险**
- 不签名的事件号与账户头：靠"只用于去重与路由、内容以签名正文为准"的约定与 17a-4 的正文哈希护栏；截获请求需要攻破 TLS 或泄露日志，平台不记录正文与签名。
- 正文哈希去重会把两个字节完全相同的不同事件当成一个：只对新方案启用；同一正文的重复事件对消费者本应是幂等的（在 D57 中写明）。
- 迁移改的是 1.3 的平台表（1.3 是最新线，可以加迁移）。

**工作量**：2 天（core 0.5、runtime 与迁移 0.75、测试与示范 0.5、文档 0.25）。

**待确认的问题**
1. 方案名用中性的 `body-hmac-sha256`（缺省按 Shopify 的头名），还是直接叫 `shopify`？建议中性名。
2. 17a-4 的正文哈希护栏是否要（建议要：代价是一列与一个部分索引）。
3. "公开接口的限流"移到 17b（应用代理入口）一起做，是否同意？

### 17c 封存过的列不再存在时报告（已确认 2026-10-26，已实施，决策 D58）

**缘由**：封存为每个块记下各表封存时的列，校验按这些列重算（21 §2.1）；封存过的列被改名、删除或改类型，此前封存的每一行都会在每日校验时报告为 `MODIFIED`。
QuizBuks 的 S0 迁移正是如此（五张只追加表的 `sponsor_id` 被改名），CI 全部通过，要到部署后才会发现（应用以 S0b 的 V30 改回）。平台自己的迁移与其他应用同样没有保护。

**决定（已确认：警告、夹具放在 runtime `testFixtures`、QuizBuks 同步后改用夹具）**

| # | 决定 | 实施 |
|---|---|---|
| 17c-1 | 测试夹具 `SealedColumnsHistory` | runtime `testFixtures`：`platform(db)` / `application(db, 位置)` 逐版本执行迁移（Flyway `afterEachMigrate` 回调，一次执行），记下只追加表（判定同封存，封存自己的表除外）的列名与类型（含长度与小数位）；`check()` 给出不见了的列与表；`neverReleased(版本, 理由)` 只排除从未单独发布的版本，理由必填 |
| 17c-2 | 平台自己的测试 | `app` 的 `SealedColumnsHistoryIT`：平台 `db/jabiz` 与示范应用的迁移都没有违规（风险中担心的历史违规不存在）；另以 `it/sealed-history/*` 的迁移演示改名、删列、改小数位、删表都报告，加列与普通表的改动不报告 |
| 17c-3 | 启动检查 | `IntegrityChecks`（类别 `INTEGRITY`）比较 `IntegrityStore.sealedColumns`（各块记下的列与最早的块）与 `currentColumns`，封存过的列或表不在了即警告，写明列、块与修法 |
| 17c-4 | 警告，不阻止启动 | 迁移已在检查之前执行，拒绝启动只会停机 |
| 17c-5 | 读取成本 | 迁移 `V47__integrity_seal_columns_index.sql`：索引 `(table_name, columns, seal_no)`，跳跃查询只读不同的清单；100 万行约 2 毫秒（全表扫描约 240 毫秒），写入 21 §2.3 |
| 17c-6 | 文档 | 21 §2.1、§2.3，D58，指南 `new-business-object.md`，根 `CLAUDE.md` 审计一条 |

**测试**：`SealedColumnsHistoryIT`（6 例）、`SealedColumnsCheckIT`（改名、删列、删表的警告与改回后消失；跳跃查询与全表 `DISTINCT` 结果一致、经索引）、`IntegrityIT` 不变。

**之后**：同步到 `1.3/quizbuks` 后，QuizBuks 的 `SealedColumnsMigrationIT` 改用夹具（保留 V29 的 `neverReleased`）。

### 17b 凭外部平台签发的令牌登录、按入口放行内嵌（已确认 2026-10-27，已完成 #257，决策 D59；审查修正见 17e）

**缘由**：商店平台（Shopify）的内嵌后台由平台后台以 iframe 打开，页面经平台的脚本取得**会话令牌**（HS256 的 JWT，以应用密钥签名，约 1 分钟有效，
`iss` = `https://<店铺>/admin`、`dest` = `https://<店铺>`、`aud` = 应用的 API key、`sub` = 店员编号）。平台现在只有密码、邮件链接与 OIDC 三种登录，
SPA 的 CSP 固定为 `frame-ancestors 'none'`，外部服务只按精确主机放行；这三点都挡住内嵌应用。原定 17b 的"应用代理与店面限流"顺延为 17d（需求方 2026-10-27 同意）。

**决定（需求方 2026-10-27 确认）**

| # | 决定 |
|---|---|
| 17b-1 | 新的登录方式**外部签名令牌**：入口 `jabiz.security.entries.<名>.external-token`（提供方名），提供方 `jabiz.security.external-tokens.<名>`：签名密钥（只取自环境变量，至少 32 字节）、`audience`、签发方形式（`https://{tenant}/admin`，`tenant` 须匹配提供方的 `tenant-pattern`，如 `[a-z0-9][a-z0-9-]*\.myshopify\.com`）、`dest` 形式、时钟容差（缺省 10 秒，至多 60 秒）。接口 `POST /api/auth/external-token`：HS256 验签（常量时间）、`exp` / `nbf`、`aud`、`iss` 与 `dest` 指向同一个租户、`jti` 只用一次；通过后签发平台自己的令牌。写登录记录的流程、`SignInGuard`、D47 的限流照常 |
| 17b-2 | **身份 = 租户中的一个人**：外部主体 `(提供方, 租户, sub)` 经 `SecUserIdentity` 关联一个平台用户；入口允许注册时首次登录自动开户（无邮箱、无密码，角色只取入口接受的缺省角色）。同一个人在两个租户是两个用户。登录记录不另加租户列（实施时改：会话记下所用的身份，身份的主体即租户与人，D59 第 3 条） |
| 17b-3 | 平台步骤 **`VerifyExternalToken.of(提供方, ctx -> 令牌, 键)`**：应用的流程以它核对店员递来的会话令牌（同样的验签与声明，并要求令牌的主体就是操作人），结果（租户、sub）放进上下文；不消耗 `jti`（同一令牌可在登录后再用于一次业务调用）。规则在 core（`ExternalTokenRules`：HS256 与声明，纯计算），JSON 由 runtime 解析 |
| 17b-4 | 外部服务的 **`allowed-host-patterns`**：只允许"一个标签 + 固定后缀"（`*.myshopify.com`），照旧拒绝内网地址（实施时改：模式写在 `allowed-hosts` 中；平台原本就不按解析出的地址拒绝内网，D59 第 5 条） |
| 17b-5 | SPA 的 **`embedding`**（实施为 `embedding: <提供方名>`）：`frame-ancestors-from-tenant`（提供方名）时，页面响应按请求的租户参数（`shop`，同样的形式）写 `frame-ancestors https://{tenant} <提供方的后台地址>`；参数不合格时仍是 `'none'`。不开 CORS、不用 Cookie |
| 17b-6 | 示范与文档：`app` 的示范入口与 SPA 路径（不提具体应用）、决策 D59、设计 10 与 17、ROADMAP |

**不做**：登录时交换外部平台的访问令牌（需求方：必须时才交换，由应用的流程以外部服务调用）；店员的角色细分（应用的成员关系决定）。

### 17d 应用代理入口与店面限流（已确认 2026-10-27，已实施，决策 D60）

**缘由**：商店应用的店面组件（QuizBuks S2）跑在商户的店铺页面上，顾客匿名；店面的请求经商店平台转发（`/apps/...`）并在查询中签名。平台没有"验签之后同步运行流程"的入口。
原在 17a、17b 的"公开接口的限流"一并在此（需求方 2026-10-27 确认计划，按默认建议）。

| # | 内容 |
|---|---|
| 17d-1 | 配置 `jabiz.app-proxies.<名>`：密钥（只取自环境变量，可写两个，同 17e 的占位符检查）、租户参数与形式、顾客与访客键参数、时间窗口（缺省 90 秒，与 Shopify 自己的库相同，至多 10 分钟）；启动时一次报告全部问题 |
| 17d-2 | 接口 `GET|POST /api/proxy/{名}/{流程}`：入口过滤器挡掉未知代理（404）与其他方法（405）；验签（核心 `AppProxySignature`，以 Shopify 的库 @shopify/shopify-api 15.0.1 的算法交叉核对）、时间、租户与顾客，一切不符 401 `APP_PROXY_REFUSED`，不说明原因；以 `AppProxyCaller` 运行，答复即输出，不缓存 |
| 17d-3 | 流程用途 `appProxy(名)`（`ProcessAccess.APP_PROXY`）：只经该代理，不经流程接口与子流程；权限 `app-proxy.<名>` 由声明带上；不能要求二次验证、已验证邮箱或替代权限 |
| 17d-4 | 限流 `per-tenant`、`per-visitor`（`jabiz.process.rate-limits`），只用于代理流程；超限 429 |
| 17d-5 | 观测 `jabiz.app_proxy.refused`（标签代理名与原因）；操作记录的操作人为代理身份 |
| 17d-6 | 测试与文档：核心 `AppProxySignatureTest`（与 Shopify 的库同值、篡改、过期、格式）；`AppProxiesTest`（启动检查与绑定）；`ProcessAdmissionChecksTest`（代理的限流）；集成测试 `AppProxyIT`（签名的请求以代理调用者运行、旧密钥、`+` 与 `%2F` 的解码、带来的凭据不影响；各种不符一律 401 且流程未运行；别的代理、开放流程、未知流程、版本路径 404，PUT 405，流程接口 403；按访客与租户限流）；`ProcessAccessRulesTest`、`ProcessChecksTest`、`ProcessRateLimitsTest` 的代理分支；场景回放把代理流程的步骤当作入口；D60、10 §15.13、06 §8、07 §3 |

**不做**：示范应用中的代理流程（只在测试中声明，示范没有店面）；按地址限流时识别商店平台转发的真实顾客地址（未在开发店铺上核实是否转发，见 10 §15.13）。

### 17e 外部签名令牌的审查修正（已确认 2026-10-27，已实施，决策 D59）

**缘由**：17b 合并后的代码审查发现三处安全问题与两处行为问题，核实属实（需求方 2026-10-27 同意按建议修正）。17c 已用于 D58，17d 留给应用代理与店面限流。

| # | 问题 | 修正 |
|---|---|---|
| 17e-1 | 核对在令牌最后时刻（`exp` + 容差）之前、登记在之后时，登记前的清理会删掉第一次使用的记录，同一 `jti` 被接受两次 | `ExternalTokens.useOnce` 在最后时刻及之后即拒绝（`EXPIRED`）；清理只删过了最后时刻再加 60 秒（容差上限）的记录，各实例的时钟相差不超过它时都删不到仍可能被重放的记录 |
| 17e-2 | `VerifyExternalToken` 的 403 说出了原因（签名、过期、不属于操作人），违反 10 §15.12 | 403 一律为 "External token refused"，原因只记日志 |
| 17e-3 | 没有缺省值的占位符在环境变量缺失时原样留下，超过 32 个字符即被当作密钥 | 启动检查拒绝含 `${` 的密钥与 `audience`（"is its environment variable set?"）；文档与示范的示例改为带空缺省值 |
| 17e-4 | 登录接口把服务器故障（数据库、繁忙）也答成 401 `LOGIN_FAILED` | 只有令牌与身份的拒绝是 401，服务器故障照常 5xx（客户端以新令牌重试）；守卫的拒绝与未验证的地址仍是 403。`OidcController` 有同样的写法，不在本阶段 |
| 17e-5 | `destination-format` 带路径（如 `https://{tenant}/`）时内嵌静默失效 | 启动检查要求它是 https 源（`https://{tenant}`） |

**测试**：`ExternalTokenProvidersTest`（占位符密钥经环境绑定后被拒、目的地须为源）；`ExternalTokenIT`（最后时刻前核对、之后登记的重放被拒且只留一条记录；
各种拒绝的 403 说明相同；服务器故障为 5xx；守卫的拒绝仍是 403 `SIGN_IN_REFUSED`）。先写的测试在修正前全部失败。

### 17f 单页应用公开路由的服务器端标题与预览信息、按公开模板生成 sitemap（2026-10-27 记录，**待开发**，未确认）

**缘由**：需求方 2026-10-27 要做 QuizBuks 的公开问卷页面（`docs/quizbuks/plans/Q44-public-quiz-pages.md`，在 `1.3/quizbuks`）：
不登录也能浏览正在进行的问卷，搜索引擎与社交网络能收录、能显示预览。单页应用的 `index.html` 是静态的（`SpaFallbackFilter` 对前缀下没有扩展名的路径都返回同一份），
社交网络的预览抓取不执行脚本，看到的只有应用的固定标题；平台没有为单页应用的某条路由按数据给出 `<title>` 与 Open Graph 信息的办法，也不能按数据生成 `sitemap.xml`。
需求方决定这件事整体放在线 1.3，先记录，以后开发（当时急着做上线演练）。开工前先写本阶段的计划与决策（新决策号接 1.3 当时的最后一个）、经确认后实施。

**设想**（细节在计划中确定）：
- 单页应用（`jabiz.web.spa[i]`）声明**公开路由**：路径模式（如 `/taker/p/{publicationId}`、`/taker/explore`）→ 一个**公开模板**（设计 15，`access: public`）与参数的对应 →
  结果的列到 `<title>`、`<meta name="description">`、`og:title`、`og:description`、`og:image`、`og:url`、`<link rel="canonical">` 的映射；固定文案的路由可以不用模板、按请求语言给出。
- 返回该路由的 `index.html` 时，服务器把这些值写进 `<head>` 的固定位置（HTML 转义、按长度截断），其余原样；模板没有结果（数据已不公开、不存在）或参数不合格时返回原样的 `index.html`
  并加 `<meta name="robots" content="noindex">`；只写 `<head>`，不渲染页面内容，不引入模板引擎。
- 同一机制按公开模板生成 `sitemap.xml`（列出公开路由的全部 URL，有条数上限、超过时分页成 sitemap 索引），可与静态站点（如 QuizBuks 的 `/biz/`）已有的 sitemap 合并或互相引用；可选的根 `robots.txt`。
- 缓存随公开模板的 `cacheSeconds`；出错（模板超时等）时退回原样的 `index.html`，从不让页面打不开；观测标签只有路由名与结果（13、D16）。
- 启动检查（`PlatformCheck`）：公开路由引用的模板必须是公开模板，参数与映射的列必须存在于其参数与结果中，路径模式不与其他单页应用或接口冲突。

**测试**：插入位置、转义与截断、没有结果时 `noindex`、参数不合格、缓存、出错时退回原样、未声明的路由不变、sitemap 的上限与分页、启动检查；示范应用 `app` 中一条公开路由。

**使用者**：QuizBuks Q44b（`/taker/p/<id>` 与 `/taker/explore` 的预览信息与 sitemap）。

**17f 状态**：📝 待开发（2026-10-27 记录，计划未写、未确认）。

### 17g 单页应用入口页的部署值（已确认 2026-10-27）

**缘由**：被 Shopify 一类平台内嵌的前端要在入口页里给出它在那个平台上的应用 key（如 `<meta name="shopify-api-key">`，平台的脚本读它），只能在构建时写入。
测试环境与正式环境是那个平台上的两个应用、两个 key，而部署只构建一个镜像、几处共用，正式就会拿到测试环境的 key。平台没有让入口页随部署取值的办法。

| # | 内容 |
|---|---|
| 17g-1 | 配置 `jabiz.web.spa[i].index-values.<名>`（名为小写字母开头、至多 40 字符；值非空单行、至多 2000 字符），由 `JabizWebProperties` 与启动检查校验 |
| 17g-2 | `SpaIndexes`：启动时从静态位置读入口页，把每个 `="{{jabiz:名}}"`（标签中双引号属性的完整值，不在 `script` / `style` 的内容中）换成 HTML 转义的值；其他写法、没有值的占位与读不出的入口页是启动错误（`WEB`，只报告不抛出），没用到的值、jar 中没有入口页是告警（照原样提供） |
| 17g-3 | `SpaFallbackFilter`：有部署值的 SPA，客户端路由与直接请求入口页（Service Worker 预存它）都回渲染好的页面（与其他入口页相同的页面策略、`no-cache`；强 ETag，重新验证回 304）；文件与没有部署值的 SPA 不变 |
| 17g-4 | 测试与文档：`SpaIndexesTest`（替换与转义、各种不允许的写法含脚本与样式、未闭合、值像占位、没有值与没用到、写法错的不再报没用到、读不出、jar 中没有、从第一个有它的静态位置读、配置校验、过滤器回页面、直接请求入口页、304 与 HEAD、文件照旧）；集成测试 `MultiSpaIT`（PWA 入口页带部署值，经完整的过滤链）；设计 17 §3.2、指南 `app-spa.md`、根 `CLAUDE.md` |

**使用者**：被外部平台内嵌、入口页要给出应用 key 的应用前端。

**17g 状态**：✅ 已实施。

### 17h 文档发布到 GitHub Wiki（已确认 2026-10-28）

**缘由**：需求方 2026-10-28 要求把文档自动同步到仓库的 GitHub Wiki（公开仓库，Wikis 已开启、首页已建）。文档分布在各线的平台与应用分支上，
Wiki 只有一份；平台与应用各发布自己的一节，只发布最新的线。不改陈旧的 `main`，workflow 放在各自的线分支上（合并方向不变）。

| # | 内容 |
|---|---|
| 17h-1 | `tools/wiki/sync.mjs`：按节写页面（节名 + 路径为页面名、重名即失败）、改写相对链接（文档 → Wiki 页面，其他文件 → GitHub，代码与占位不动）、每页注明来源、超过约 400 KB 的文档在标题前分页、节的目录页、`Home` 与 `_Sidebar` 中只替换本节的块 |
| 17h-2 | `tools/wiki/publish.sh`：只有最新的线发布；克隆、同步、提交、推送，推送失败在新的 Wiki 上重做三次；Wiki 未开启或令牌无权时给出明确的错误 |
| 17h-3 | `.github/workflows/wiki.yml`：推送到 `<线>/platform` 且改了 `docs/design`、`docs/guide`、`docs/perf`、`docs/ROADMAP.md` 或脚本时，或手动运行；`GITHUB_TOKEN`，可改用 secret `WIKI_TOKEN` |
| 17h-4 | 测试 `tools/wiki/sync.test.mjs`（命名与重名、链接、代码与占位、标题、块、整节替换与删除、分页）与 `tools/test/wiki-publish.test.sh`（旧线不发布、工作分支拒绝、发布、没有变化不提交、推送被拒后重做），在 CI 的 `app-paths` 作业中运行；指南 `docs/guide/wiki.md`（含应用一节的写法） |

**使用者**：平台文档；QuizBuks 在 `1.3/quizbuks` 上以自己的 workflow 发布 `docs/quizbuks/`（同步本阶段后另一个 PR）。

**17h 状态**：✅ 已实施。

### 17m 登录页先给邮件链接、国产浏览器与内置浏览器的安装指引（已确认 2026-10-28）

**缘由**：需求方 2026-10-28：有的地区打不开 Google、Facebook、LINE（应用只能经网页与"添加到主屏幕"的 PWA 到达那里的用户），登录页要让邮箱最显眼；
那里的手机多用华为、小米、QQ、UC 的浏览器，它们不给出 `beforeinstallprompt`，16zj 因此什么都不提示；微信、QQ 的内置浏览器提示叫人用 Safari 或 Chrome 打开，
而"在浏览器打开"其实在右上角的"···"里。17i–17l 已为另一组工作预留，本阶段用 17m。不改变约束，不新增决策。

| # | 内容 |
|---|---|
| 17m-1 | `SignInForm` 的 `emailLink`：入口开启了 `email-link`（`GET /api/auth/entries/{name}` 的 `emailLink`）时，`EmailLinkForm` 在最上面（链接回到 `returnTo`），密码在"或用密码登录"之下；身份提供方照旧在最后。未开启或未要求即不显示 |
| 17m-2 | `SignInForm` 的 `userNameLabel="email"`：名字一栏写作"邮箱"（`inputmode=email`，空时"请输入电子邮箱"）；服务端照旧接受用户名或邮箱，`autocomplete=username` 不变 |
| 17m-3 | `installBrowser`（`@jabiz/client`，纯函数）与 `InstallPrompt.browser`：`wechat`、`qq-app`、`huawei`、`xiaomi`、`qq`、`uc`、`firefox`、`other`。没有事件的 Android 浏览器一律 `menu`（只有 Chrome 本身与 Samsung 仍等事件、为 `none`）；HarmonyOS（`OpenHarmony`）按 Android |
| 17m-4 | 内置浏览器加入 QQ（` QQ/`，与 QQ 浏览器的 `MQQBrowser` 区分）、微博、钉钉、支付宝与 Android WebView（`; wv)`） |
| 17m-5 | `PwaInstallGuide` 的 `situation="menu"`、`browser`：菜单按钮、"添加到桌面"（华为的"添加至"、小米 / QQ / UC 的"工具箱"）、确认三步，三语；除 Firefox 外提示开启浏览器的"桌面快捷方式"权限。横幅的 `menu` 有"查看步骤" |
| 17m-6 | 内置浏览器的横幅为警示样式；微信、QQ 写明"点右上角的'···'，再选'在浏览器打开'"；中文的通用文案不再写 Safari / Chrome |
| 17m-7 | 示范：门户入口开启 `email-link`（`JABIZ_PORTAL_EMAIL_LINK`，缺省开）、处理 `auth/email-link`，登录页用 `emailLink` 与 `userNameLabel="email"` |
| 17m-8 | 测试：`install.test.ts`（一组真实 UA：华为含 HarmonyOS NEXT、小米、QQ 浏览器、UC、vivo、Edge、Samsung、平板 Chrome、微信 X5 与 iOS、QQ、支付宝、WebView）；`install.test.tsx`（各浏览器的步骤与权限提示、微信与 QQ 的文案与警示样式、三语，axe）；`blocks.test.tsx`（邮件链接在密码之上、`to`、"邮箱"标签、入口未开启时不显示，axe）；e2e `pwa.spec.ts`（华为浏览器的菜单指引、微信的"在浏览器打开"，axe）、`portal.spec.ts` |
| 17m-9 | 文档：12"登录与账户的积木"与"安装到主屏幕"、10 §15.11、指南 `app-spa.md` |

**不做**：按语言或地区自动改变登录方式的顺序（由应用按自己的界面语言传 `emailLink`）；国产浏览器的菜单文字随版本而变，步骤写的是常见的写法，须在真机上确认（应用的上线检查）。

**17m 状态**：✅ 已实施。

### 17i 账号删除与个人信息抹除（已确认 2026-10-28，决策 D62）

**缘由**：上架 Google Play 与 App Store 要求 App 内能删除账号，并有不装 App 也能申请删除的网页（需求方 2026-10-28，QuizBuks Q49）。平台没有删除用户的途径
（登录记录等引用用户，墓碑即 `STILL_REFERENCED`），个人信息还以副本留在审计、操作摘要、登录记录、邮件等只追加表中；D5 预留的受控清除从未实施。
需求方 2026-10-28 全部按建议确认：冷静期 14 天、期间账号照常可用、保留期内的单据保留原样、另一个数据库登录作维护连接、执行后不再寄信。分两个 PR：

| # | 内容 | 阶段 |
|---|---|---|
| 17i-1 | 决策 D62；设计 10 §17、21 §2.5、04 §10；根 `CLAUDE.md` 一条 | 17i-a |
| 17i-2 | 迁移 `V49__account_erasure.sql`：`sys_erasure`、`sys_erasure_purge`、`sys_erasure_item`（只追加）、`sec_user_version.erased_at`、`sys_integrity_check.erased_count` | 17i-a |
| 17i-3 | `ACCOUNT_ERASE`（`internal()`）：停用、`erasedAt`、清空、墓碑关联 / 二次验证 / 角色 / 收件偏好、结束会话、运行应用的抹除声明、保全与保留时拒绝；事件 `jabiz.account.erased` | 17i-a |
| 17i-4 | 维护连接 `MaintenanceStorage`（`jabiz.erasure.datasource.*`）与 `ERASURE_PURGE`（事件的消费者）：在独立事务中按 10 §17.2 的范围覆盖，逐行写清除条目并以封存密钥签名，取封存锁；没有维护连接时 422 `ERASURE_PURGE_UNAVAILABLE`；每天的定时任务 `jabiz.erasure-purge` 对未清除的抹除再运行 | 17i-a |
| 17i-5 | 校验的 `ERASED`：从封存的摘要沿签名成立的清除的条目连到当前摘要的行只计数，连不上的、伪造的条目照旧 `MODIFIED` | 17i-a |
| 17i-6 | core `PersonalDataEraser`（`ErasedEntity`、`ErasureLoad`、`ErasureNotice`、`ErasureSubject`）与启动检查 `ERASURE`；示范 `CustomerPersonalData`（客户保留、名字覆盖） | 17i-a |
| 17i-7 | 测试：`ErasureIT`（全表搜索找不到个人信息、校验 `ERASED` 与篡改、伪造的条目、重复、他人后来使用的地址、退订与定时任务的再清除、法律保全、启动检查）、`ErasureWithoutMaintenanceIT`、core `ErasedEntityTest`、`ErasureEvidenceTest` | 17i-a |
| 17i-8 | 申请：入口 `account-deletion`、本人在 App 中（近期身份确认）与凭邮件确认的网页申请、冷静期 `jabiz.security.account-deletion.cooling-off`（14 天）、撤回、申请邮件、到期申请的逐项定时任务、管理员代为安排、受保护权限的持有人不能自助、申请前的提示（`notices`） | 17i-b |
| 17i-9 | 前端：`@jabiz/ui` 的账户页删除积木与网页申请页、邮件链接页；示范门户；三语；axe | 17i-b |

**已知与未做**：保留期内保留原样的单据，到期后的清除不在本阶段（到期报告列出它们）；第三方处的副本不在平台范围内；
没有维护连接的环境，抹除照常完成，清除等到配置维护连接后由每天的定时任务完成。

**17i 状态**：17i-a 已实施（#304）；17i-b 已实施：入口 `account-deletion`（`admin` 与接受 `*` 的入口不能开启），本人申请（近期二次验证或当前密码，
`Reauthentication` 与关联外部账号共用）与撤回，凭邮件链接申请（只寄往已验证的地址），管理员安排与撤回，冷静期与逐项定时任务 `jabiz.account-deletion`，
提示的确认，受保护权限的持有人被拒，没有维护连接时启动失败；清除与退订只按已验证的地址（安全复查的遗留项）。未做：申请邮件中的撤回链接（本人登录后撤回）、
Playwright 端到端（需维护连接与数据库角色，以 Vitest 与 `AccountDeletionIT` 覆盖）。

### 17n CI 不重复检查已检查过的代码（已确认 2026-10-28）

**缘由**：需求方 2026-10-28：PR 合并前已检查过，合并后却又有一批工作流与测试。应用分支的一次合并会再运行平台的全部 CI（`./gradlew check` 含应用模块约 39 分钟、
平台的前端、端到端与 compose），与应用自己的工作流、部署工作流的测试同时排队（作业等待运行器 25–37 分钟）。不改变约束，不新增决策。

| # | 内容 |
|---|---|
| 17n-1 | `ci.yml` 的推送只对 `<线>/platform` 运行；应用分支的推送不再运行（合并进来的改动已在 PR 中检查） |
| 17n-2 | 作业 `scope`：有 `.jabiz-app-paths` 的应用分支上只运行 `build-application`（应用模块的 `check`，按 settings 的自动包含求出）与 `app-paths`；平台的 `build`、`frontend`、`e2e`、`compose` 只在平台分支及其 PR 上运行（平台代码在应用分支上不可改，`app-paths` 保证） |
| 17n-3 | 平台的 `build` 只含平台模块，时限回到 30 分钟 |
| 17n-4 | 文档：17 §2、§3.3 |

**已知**：PR 检查的是 PR 与当时目标分支的合并结果；目标分支其后又合并了别的 PR 时，合并后的组合不再单独检查（分支保护可要求合并前与目标分支同步）。

**17n 状态**：✅ 已实施。

### 17o 管理员建号的邀请邮件（已确认 2026-10-29，决策 D63）

**缘由**：需求方 2026-10-29：QuizBuks 的财务负责人由管理员建号、分配角色后，在后台用"忘记密码"收不到邮件。管理员填写的邮箱不可信（D36），找回密码不寄；
没有密码又不能登录去验证邮箱，账号交不到本人手里。需求方确认：邀请链接有效期 72 小时，权限沿用建号的 `security.user.create`，给持有受保护权限的人发邀请不需要审批
（代码审查与安全复查发现这会绕过 D48 的第二位管理员，改为：建立期内照常寄出，建立期结束后对持有人拒绝、接受时再查一次，先收回权限再邀请，见 D63 第 5 条；
替换已有的密码另需 `security.user.password`）。

| # | 内容 |
|---|---|
| 17o-1 | 决策 D63；设计 10 §15.14（新）、§15.7、§16.2；根 `CLAUDE.md` 一句 |
| 17o-2 | 流程 `SEC_USER_INVITE`（`actsOn(SecUser)`）与 `SEC_USER_CREATE` 的 `invite`；邮件模板 `jabiz.auth.invitation`（令牌 `jabiz.invite`，`jabiz.security.invitation.ttl` 缺省 72 小时，三语） |
| 17o-3 | 只寄给启用、有邮箱、邮箱未验证、地址自建号后无人改过的用户（`AddressVerifiable.unchanged`，所有权链的 `addressAsCreated`）；邮件未开启即 `MAIL_DISABLED`；建立期结束后不邀请受保护权限的持有人；错误码 `INVITATION_NOT_NEEDED`、`INVITATION_ADDRESS_CHANGED`、`INVITATION_USER_DISABLED` |
| 17o-4 | 接受：`POST /api/auth/invitation/confirm`（`SPONSOR_INVITATION_ACCEPT`），与找回密码相同的设定密码、证明邮箱、结束会话、登录记录；所有权链把它算作邮件证明 |
| 17o-5 | 前端：`@jabiz/client` `acceptInvitation`，`@jabiz/ui` `MailLinkPage` 的 `invitation` 页（`InvitationPanel`），后台路由 `/auth/invitation`，示范门户与指南 `app-spa.md` 的邮件链接页；OpenAPI 快照与生成的类型 |
| 17o-6 | 测试：`InvitationIT`、`InvitationWithoutMailIT`、`CredentialChainTest`、`AuthPages.test.tsx`、`blocks.test.tsx`（axe） |

**不做**：批量邀请；邀请的撤回（新的邀请、停用账号或改地址都令旧链接失效）。

**17o 状态**：✅ 已实施。

### 17p 密码栏可显示输入的字符（需求 2026-10-29）

**缘由**：需求方 2026-10-29：平台后台与所有使用平台登录积木的应用前端，登录、注册等页面上的每个密码栏都要有按钮，以明文显示输入的密码并可再次隐藏。
只改 `@jabiz/ui` 的积木，不改变约束，不新增决策。

| # | 内容 |
|---|---|
| 17p-1 | `@jabiz/ui` 导出 `PasswordInput`（`src/auth/PasswordInput.tsx`）：输入框右端的图标按钮（`Eye` / `EyeOff`，`ghost`，只用 token）在 `password` 与 `text` 之间切换；`type="button"`、`aria-pressed`、`aria-controls`，名称在各状态相同（切换按钮的约定），可用键盘到达，有焦点环；输入框 `pr-10`；表单提交时（捕获阶段）恢复为隐藏，密码管理器看到的仍是密码栏；`autoComplete` 照旧 |
| 17p-2 | `AuthField` 的 `type="password"` 一律使用它：`SignInForm`、`SignUpForm` 与邮件链接页的 `NewPasswordFields`（新密码与确认各自一个按钮）、验证邮箱的 `PasswordStep`、邀请与找回密码、`ChangePasswordForm`；`AccountDeletion` 与 `LinkedIdentities` 对话框中的当前密码改用 `PasswordInput` |
| 17p-3 | 名称（命名空间 `auth` 的 `common.showTyped`）："Show typed characters" / "显示输入的字符" / "入力した文字を表示"，不含"密码"一词：按名称定位密码栏（Playwright 的 `getByLabel('Password')` 是子串匹配）不会同时命中按钮 |
| 17p-4 | 测试：`PasswordInput.test.tsx`（切换类型与按下状态、键盘、禁用、三语名称、登录提交后恢复隐藏、注册两栏各自切换、改密码三栏，axe 亮暗）；`AccountDeletion.test.tsx`、`LinkedIdentities.test.tsx`（对话框中可显示）；文档：12"登录与账户的积木"一句 |

**不做**：后台流程表单（`SchemaForm`）中 `format: password` 的字段不在登录、注册页上，保持原样。

**17p 状态**：✅ 已实施。

### 17q 维护连接的 URL 格式错误时给出一行启动错误（已确认 2026-10-29）

**缘由**：需求方 2026-10-29：QuizBuks staging 的 `JABIZ_ERASURE_DATASOURCE_URL` 写成了 Flyway 用的 JDBC 格式，新版本启动时在建立维护连接处抛出一大段堆栈、部署回滚。
需求方确认：平台给出一行明确的启动错误，应用的运维文档补上这三个变量。

| # | 内容 |
|---|---|
| 17q-1 | `MaintenanceStorage.urlProblem`：只接受 `r2dbc:` 开头的 URL，指出给的是 JDBC 还是别的（只说格式，不重复 URL，可能带凭据） |
| 17q-2 | 格式不对时 `erasureMaintenanceStorage` 不建立连接（清除照旧 422 `ERASURE_PURGE_UNAVAILABLE`），启动检查 `AccountDeletionChecks` 报 `ERASURE \| jabiz.erasure.datasource.url`，与其他问题一次报告；设计 10 §17.2 一句 |
| 17q-3 | 测试：`MaintenanceStorageTest`、`AccountDeletionIT` 的启动检查用例 |

**17q 状态**：✅ 已实施。

### 17r 只寄给地址的通知不在用户的邮件偏好中（已确认 2026-10-29）

**缘由**：QuizBuks 的 Q48 获客邮件（`qb.prospect`、`qb.prospect.follow-up`）寄给还不是用户的商户地址，为了让退订链接指向商家后台的退订页而声明了 `entries("sponsor")`，
结果出现在每个已注册商家的邮件偏好中（e2e `topup.spec.ts` 因此失败）。需求方确认：从偏好中去掉。平台此前没有"只寄给地址"的声明。

| # | 内容 |
|---|---|
| 17r-1 | `MailTemplate.Builder.addressesOnly()`（记录字段 `addressesOnly`，只能用于 NOTIFICATION）与 `listedAmongPreferences()`；旧的构造器照旧 |
| 17r-2 | 偏好接口不列出它；`MAIL_PREFERENCE_SET` 在会话中拒绝它（`INVALID_VALUE`，同不是通知的名字）；退订链接照旧按地址退订；`SendMail` 把它寄给用户即流程失败；启动检查不要求它的显示名 |
| 17r-3 | 设计 18 §5.6 一条、根 `CLAUDE.md` 一句；测试：`MailTemplateTest`、`MailPreferencesIT`（不列出、不能设置）、`MailIT`（按地址退订、寄给用户即失败），测试夹具 `it.prospect` |

**17r 状态**：✅ 已合并（#329）。

### 17s 列表的行操作收进一个菜单（需求 2026-10-30）

**缘由**：需求方 2026-10-30：用户（`SecUser`）列表上以用户为对象的流程有十几个（关联登录账号、分配角色、发送邀请、封禁、改邮箱……），
连同编辑、删除、历史、审计记录在操作列中排成一长串链接。需求方要求合并成一个下拉菜单。

| # | 内容 |
|---|---|
| 17s-1 | `RowActions` 改为一个菜单（`@jabiz/ui` 的 `DropdownMenu`，非模态）：流程（显示条件照旧，16 §8）、分隔、历史与审计记录（链接）、分隔、删除（`destructive`，最后）；触发按钮是"…"图标（名称"更多操作"，三语），详情中写"操作"；没有任何项时不显示 |
| 17s-2 | 确认对话框在菜单之外、由菜单项打开（只有主键的流程、删除），取消后焦点回到菜单按钮，行已不在时回到表格（照旧）；回看时点时菜单中没有流程 |
| 17s-3 | 列表上只直接显示"编辑 / 查看"；`DatasetListPage` 把历史、审计、删除交给菜单；`ChildEntityList` 与详情的流程同样在菜单中 |
| 17s-4 | 测试：`RowActions.test.tsx`（菜单、无项不显示、两种流程）、`DatasetListPage.test.tsx`（菜单的项与顺序、axe、取消后的焦点）、`EntityFormDrawer.test.tsx`；e2e 以 `support.ts` 的 `rowMenu` 打开菜单（`a11y.spec.ts` 另检查打开的菜单）；设计 12 §6 一条 |

**17s 状态**：✅ 已合并（#333）。

### 17t 列表的每行可复制主键（需求 2026-10-30）

**缘由**：需求方 2026-10-30：数据下的所有列表加一列，内容是复制的小图标，单击即把这条数据的 ID 复制到剪贴板；鼠标悬停时提示出这个 ID。

| # | 内容 |
|---|---|
| 17t-1 | `meta/idColumn.tsx`：列表的第一列"ID"（三语 `list.id`），每行 `CopyButton`（名称 `list.copyId`："Copy ID" / "复制 ID" / "ID をコピー"），值为该行的主键；不排序；`DatasetListPage` 与 `ChildEntityList` 都用它 |
| 17t-2 | `@jabiz/ui` 的 `CopyButton` 增加可选的 `tooltip`（悬停提示，缺省为名称）：提示是主键本身，读屏软件读出的名称仍是"复制 ID"，不念出一长串编号 |
| 17t-3 | 测试：`display.test.tsx`（提示与名称分开）、`DatasetListPage.test.tsx`（首列、提示、复制、不可排序）、e2e `list.spec.ts`；设计 12 §6 一条 |

**17t 状态**：✅ 已合并（随 17s，#333）。

### 17u 注册卡片中的其他注册方式（需求 2026-10-29）

**缘由**：需求方 2026-10-29（手机截图）：登录页的 Google / Facebook / LINE 在卡片里，注册页的却在卡片之外、页面最下方（应用自己把按钮放在 `SignUpForm` 之后），条款的说明也在最下方，而且写的是"其他方式登录"。

| # | 内容 |
|---|---|
| 17u-1 | `SignUpForm` 新增 `oidc`（`returnTo`、`layout`、`providers`、`start`）：身份提供方的按钮放在注册卡片里，"已有账号？登录"之下，同登录卡片；开始失败时在卡片中报错（`sign-up-error`）。不给即没有（照旧） |
| 17u-2 | `OidcButtons` 新增 `purpose`（`signIn` 缺省 / `signUp`）：注册时写"其他方式注册" / "或通过以下方式注册"（三语 `signUp.otherWays`、`signUp.orWith`）；提供方第一次登录即开户（入口允许注册时，D39），所以按钮本身不变 |
| 17u-3 | `SignUpForm` 新增 `note`：卡片底部的小字（如注册所同意的条款） |
| 17u-4 | 测试：`blocks.test.tsx`（按钮与小字在卡片中、注册的字样、开始、失败、axe；不给即没有）；设计 12 一句 |

**17u 状态**：✅ 已合并（#336）。

### 17v 通用后台用应用的名称与标志（需求 2026-10-29）

**缘由**：需求方 2026-10-29：应用的标识要集中在一处，换一份就像另一个系统（每个品牌单独部署，QuizBuks Q52）。管理后台与运营商后台是平台的通用后台，名称（`app.title`，"jabiz"）、浏览器标签与图标都是平台的，扩展无法替换。

| # | 内容 |
|---|---|
| 17v-1 | `AdminExtension.brand`（`AdminBrand`：`name` 一个或按语言、`logo`、`favicon`）：登录卡片、邮件链接页、退订页、外框左上角显示标志与名称；没有时照旧 `app.title` |
| 17v-2 | 启动时与切换语言时把名称写进浏览器标签、图标换成 `favicon`（`applyBrandHead`） |
| 17v-3 | `checkedExtension`：给了 `brand` 却没有名称即报告；`@jabiz/admin` 导出 `AdminBrand` |
| 17v-4 | 测试：`brand.test.ts`（名称按语言、标签与图标）、`registry.test.ts`、`AppLayout.test.tsx`（外框的标志与名称）、`LoginPage.test.tsx`；设计 12 §9、指南 `admin-extension.md` |

**17v 状态**：✅ 已合并（#338）。

### 17w 后台的列表可搜索、可排序（需求 2026-10-29）

**缘由**：需求方 2026-10-29：后台的列表都不能排序；系统管理中的数据与流程连查询都没有；有些列表的查询条件太少。

| # | 内容 |
|---|---|
| 17w-1 | `useLocalList`（浏览器中的整份列表：搜索、按列排序、分页；文字按语言的排序规则，数字按大小，空值总在最后，新的搜索或排序回到第一页）与 `ListSearch`（搜索框，显示"共 N 项中的 M 项"，三语） |
| 17w-2 | 数据目录（名称、ID）、流程目录（名称、ID、版本；说明也可搜索）可搜索与排序；导入目录、报表目录可搜索；导入记录、报表存档、单据可搜索与排序（缺省最新的在前） |
| 17w-3 | 系统实体的列表视图：用户的显示名与邮箱可筛选、排序；用户角色、二次验证有排序与缺省排序；待办、受保护的变更、审批限额、受控变更（生效时间）、审批请求（加上单据标识与时间列）有缺省排序；科目名称、参数的值与说明可筛选 |
| 17w-4 | 测试：`useLocalList.test.ts`、`CatalogPages.test.tsx`（搜索、排序、没有匹配、axe）；设计 12 §6 一行 |

未包括：审计（服务端分页）、会话、封存、访问审查、保留与待办页仍无排序，留待后续。

**17w 状态**：✅ 已合并（#339）。

### 17x 服务维护或重启时，页面整页说一次（需求 2026-10-30）

**缘由**：需求方 2026-10-30：QuizBuks staging 维护时，已打开的 App 钱包页每个区块各显示一次"出错了，请重试"，维护结束也不会自己恢复。
维护时反向代理（Caddy）以维护页回答一切请求（503、HTML、`Retry-After`），前端把它当作普通错误。

| # | 内容 |
|---|---|
| 17x-1 | `@jabiz/client`：`observedFetch` 记下每个请求有没有得到服务的回答：502 / 503 / 504 而非 JSON（代理自己的页面），或在线时连接失败（取消的请求与离线不算）即"服务不可用"（`serviceUnavailable`、`useServiceUnavailable`、`onServiceRestored`）；应用自己的 503（`PROCESS_BUSY`、`QUERY_TIMEOUT`）是 JSON，不算。`api` 与 `sessionFetch` 都经过它 |
| 17x-2 | 探测：按 `Retry-After`（限制在 10–300 秒；连接失败为 10 秒）以 `GET /api/auth/entries/<入口>` 探测，并发共用一次；任一请求或探测得到回答即恢复，`useServiceUnavailable` 让外围的 QueryClient 重新读取 |
| 17x-3 | `@jabiz/ui`：`ServiceUnavailableNotice`：不可关闭的警示对话框（"系统维护中"，下次检查的倒计时不是实时区域，"立即重试"），三语；`OfflineBanner` 在线时显示它（应用的 SPA 不用改），通用后台的外壳另放一个 |
| 17x-4 | 测试：`availability.test.tsx`（判定、间隔的上下限、连接失败、恢复与处理器、`api` 与 `sessionFetch`、`PROCESS_BUSY` 不算、恢复后重新读取）、`banners.test.tsx`（对话框、不可关闭、立即重试、三语、离线时让给离线提示）、e2e `maintenance.spec.ts`（打开的列表遇到维护页：整页一次、axe；恢复后立即重试即关闭、重新读取）；前端测试的公共初始化每个测试后清除该状态；设计 12 一条 |

**17x 状态**：✅ 已合并（#353）。

### 17y 入口的范围：运营商只看到自己的商户（需求 2026-10-30，决策 D64）

**缘由**：需求方 2026-10-30：QuizBuks 按语言建三个运营商，"运营商只看到自己的商户"（Q59c-2，即 Q48e）。同一入口的不同会话要看到不同的行，
审批与待办要只给所属的运营商；此前平台没有这种约束（10 §13.4）。

| # | 内容 |
|---|---|
| 17y-1 | core：`EntryScope`、`EntryScopeResolver`（`entry`、`scope`、`loads`、`resolve`）、`RequestContext.entryScope`；`SignInGuards` 在守卫之后算出值（空即拒绝），登录与刷新的会话带上它；令牌的 `scope` 声明，声明了范围的入口缺少即 401；启动检查（入口存在、至多一个、名字） |
| 17y-2 | 数据视图：`DatasetScope.withinEntryScope`（直接、经对照实体）与 `withinEntryScopeTag`；查询编译、模板、写入（经对照或标记的拒绝）、启动检查（字段、对照实体为普通表） |
| 17y-3 | 审批与待办：迁移 V51 给审批请求、决定、评估、待办与通知加 `scope_name` / `scope_value`；`ApprovalCase.scope`、`TaskSpec.scope`（缺省为创建的会话的范围）；平台的数据视图以标记约束；`/api/tasks/mine`、规则预览、决定与撤回对范围外为 404；有范围的待办只通知看得到的人 |
| 17y-4 | 流程步骤 `RequireScope.of(名, ctx -> 值[, ctx -> 名称])` |
| 17y-5 | 示范应用：入口 `warehouse`（角色 `WAREHOUSE`）、`WarehouseStaff`（迁移 V19）与 `WarehouseScope`；库存数据视图以范围约束（模板 `commerce.stock_availability` 随之），`STOCK_RECEIVE` 以 `RequireScope` 核对仓库 |
| 17y-6 | 测试：`EntryScopeCompilerTest`（三种约束的解析与 SQL、名字与值）、`SignInGuardsTest`（解析在守卫之后、空与失败即拒绝、其他入口、启动检查）、`EntryScopeIT`（登录带值、调动在刷新时生效、移出即 401、没有仓库即 403、缺少范围的令牌 401、库存的数据视图与模板、`RequireScope`、经对照的读与拒绝写、审批与待办的标记、决定 404、总部看到全部）；设计 03、10 §13.4、决策 D64；`/security-review` |

| # | 补充（需求 2026-10-30，QuizBuks Q59c-2） |
|---|---|
| 17y-7 | 经对照约束、只由流程写入（`processOnlyWrites`）的数据视图：对照只约束读取，有范围的会话的流程照常写入（流程经同一范围读到对象并以 `RequireScope` 核对）；QuizBuks 的发布、奖励等缺省数据视图因此可以按运营商约束读取，运营商的下架、作废等流程照常写入。写入路径与时态写入器核对所改版本时都不以对照拒绝。测试：`EntryScopeIT`（测试夹具 `ItEntryScopeFixtures`：普通表与只追加表各一个，插入与修改、`RequireScope` 拒绝别的仓库的、读取受限） |

**17y 状态**：✅ 17y-1 至 17y-6 完成（#359）；17y-7 ✅ 已合并（#360）。

### 17z 公开计数器：匿名访客的浏览与点击（需求 2026-10-31，决策 D65）

**缘由**：QuizBuks 的商户主页与分享页是公开页面，访客大多没有登录；需求方要按日统计主页浏览与商品链接点击（Q60c），并选择连匿名访客一起计（2026-10-31）。
D17 下匿名不能写任何东西（15 §10）。

| # | 内容 |
|---|---|
| 17z-1 | core：`PublicCounter`（名字、`keys(公开视图, 字段)`、`zone`）；启动检查 `PublicCounterCheck`（名字、重复、视图公开、字段在白名单且类型合适） |
| 17z-2 | runtime：`POST /api/public/counters/{计数器}/{键}`（`PublicAccessWebFilter` 只为它放行 `POST`）；键按公开视图判定并记住；每访客每天一次（地址与 `User-Agent` 的摘要，只在内存中）；内存累加、定时与停止时写入 `sys_public_counter_day`（迁移 V52）；平台实体与数据视图 `PublicCounterDay`（`public-counter.read`）；观测 `jabiz.public.counter` |
| 17z-3 | 前端：`@jabiz/client` 的 `countPublic`（`sendBeacon`，退而 `fetch` + `keepalive`，失败忽略） |
| 17z-4 | 示范与测试：`app` 的 `commerce.product-view`；`PublicCounterTest`、`PublicCountersTest`、`PublicCounterIT`、`PlatformCheckIT`、`countPublic` 的单元测试；15 §10、决策 D65；`/security-review` |

| 17z-5 | 所有人：`PublicCounter.owner(字段)`（白名单内的文本、代码或标识字段），计数时与可见性一同读出并存入 `owner_key`（迁移 V53）；平台实体的 `ownerKey`；应用以 `fromContext("ownerKey", …)` 的数据视图给每个所有人自己的计数（D65 第 7 条）。测试：`PublicCounterTest`、`PublicCountersTest`、`PublicCounterIT`（每个所有人只读到自己的键） |

| 17z-6 | 随账号删除：`PublicCounter.ownerIsUser()`（须有 `owner`）；`ACCOUNT_ERASE` 在同一事务中删除这些计数器里所有人是该用户的行，`PublicCounters.forgetOwner` 丢弃内存中未写入的（D65 第 8 条）。测试：`PublicCounterTest`、`PublicCountersTest`、`ErasureIT`（该用户的计数删除，别的所有人与不随账号删除的计数器保留） |

**17z 状态**：✅ 17z-1 至 17z-5 完成（#377、#379）；17z-6 ✅ 已合并（#388）。

### 17za 注册前的应用检查与登录后加入另一个入口（需求 2026-10-31，决策 D66）

**缘由**：已有账号、已登录且邮箱已验证的用户，要得到另一个入口的注册角色只能再注册一次并点开"您已有账号"邮件的链接；应用也无法在给出注册角色之前拒绝
（被封禁客户的账号经邮件链接仍能重新得到门户的角色），更不能只对某一条途径另有要求（10 §15.15）。

| # | 内容 |
|---|---|
| 17za-1 | core：`SignUpGuard`（`loads`、`check`）、`SignUpAttempt`（入口、`Path`、用户编号、邮箱、`emailVerified`、时间、预读）、`SignUpDecision`（`ALLOW`、`refuse(原因码)`）；错误码 `SIGN_UP_REFUSED`（403）与三种语言的消息 |
| 17za-2 | runtime：`SignUpGuards`（预读同 `SignInGuards`，新账号不读；失败即拒绝；缺少文字的原因改用 `refused`；启动检查）、平台步骤 `SignUpGuardStep`、`SignUpRefusedException`（问题带 `reason`）；注册（查地址之前、没有用户）、邮件加入、邮件登录链接开户、提供方开户、外部令牌开户都在写入之前问守卫；OIDC 与外部令牌的登录接口保留 403 |
| 17za-3 | 登录后加入：`POST /api/auth/account/entries/{entry}/join`（流程 `SEC_ACCOUNT_ENTRY_JOIN`，已验证的邮箱，不存在与不开放注册同为 404，按用户限流），与邮件加入共用 `addRoles`；受保护的注册角色照旧 422 |
| 17za-4 | 前端：`@jabiz/client` 的 `joinEntry`；OpenAPI 快照与生成的类型 |
| 17za-5 | 示范与测试：`app` 的 `PortalSignUpGuard`（被封禁客户的账号不能加入门户，原因 `commerce.customer-blocked`）；`SignUpGuardTypesTest`、`SignUpGuardsTest`、`SignUpGuardIT`、`PortalIT`、`account.test.tsx`；10 §15.15、决策 D66 |

**17za 状态**：✅ 完成（#389）。

### 17zb 一个实体按几个用户字段抹除（需求 2026-11-01，决策 D62 第 8 条）

**缘由**：QuizBuks 抹除答题者时，邀请表与店员表中他的行由另一个字段指向他（邀请的认领人、店员本人），而商户的抹除已按发出人、商户声明了这两张表；平台只许一个实体声明一次，清除也只认最后一条声明的行，前一条的审计记录不被遮蔽。

| # | 内容 |
|---|---|
| 17zb | 同一实体可按不同的用户字段声明几次（启动检查改为同一实体、同一用户字段只一次）；`ACCOUNT_ERASE` 同一行只写一次（有 `delete` 即删除，否则清空各条的字段）；`ERASURE_PURGE` 对一张表一条语句（每列只在声明它的声明找到该行时覆盖），审计与单据按找到该行的声明处理，清除条目的签名顺序与数据库的返回顺序无关。测试：`AccountErasureTest`、`ErasureEvidenceTest`、`ErasureIT`（两个用户字段与两者都找到的行：个人信息与审计都不留，另一声明的字段保留，封存仍可校验；同一用户字段两次是启动错误） |
| 17zb-2 | 抹除删除的普通表行在清除时已不在表中：按审计记录中声明的用户字段曾是该用户编号（插入、删除或改动该字段的记录）找到，其审计照样遮蔽（17i 起的缺口，测试 QuizBuks Q71 时发现；Q70 商户删除的普通表也受益）。测试：`ErasureIT`（抹除时删除的行，其审计中的个人值不留；没有修复时失败） |

**17zb 状态**：✅ 17zb 完成（#392）；17zb-2 ✅ 已合并（#394）。

### 17zc 列表的卡片模式：手机上的 `DataTable`（需求 2026-11-02，QuizBuks 第三项）

**缘由**：需求方 2026-11-02（QuizBuks，`docs/quizbuks/05-console-requests.md` 第三项）："商户的所有列表页面增加 Card 模式，这样在手机显示比较友好。"
`@jabiz/ui` 的 `DataTable`（TanStack Table，服务端分页、排序、筛选）没有响应式行为：手机上横向滚动，列多的列表（交易、发布、审计）难用。
界面组件只在平台一处（决策 D34），所以先在平台给 `DataTable` 加卡片模式，应用（QuizBuks 的 11 个列表页、门户）只给列加标注。

| # | 内容 |
|---|---|
| 17zc-1 | **列的卡片标注** `ColumnMeta.card`：`'title'`（卡片标题，一列）、`'subtitle'`、`'badge'`（标题旁的徽章行）、`'actions'`（卡片底部的按钮；缺省取 `pinned: 'right'` 的列）、`'hidden'`（卡片不显示，如编号）；其余列按"标签：值"排成 `DescriptionList`（标签即列头的文字，`header` 是函数时取其渲染结果；`layout="horizontal"`）。没有任何列标注即照旧只有表格。`renderCard?: (row) => ReactNode` 可整张自定义。卡片是 `<ul>` / `<li data-slot="data-table-card">`，`rowProps` 的属性（`data-testid`、`data-state`、`className`）照样加到卡片上（类型放宽为 `HTMLAttributes<HTMLElement>`）；`renderExpanded` 在卡片上是"展开 / 收起"按钮与其下的内容；加载为三张骨架卡，空与 `stale`（`inert`、变淡）同表格 |
| 17zc-2 | **显示方式**：有卡片标注时在表格右上角给 `SegmentedControl`"表格 / 卡片"（图标 + 文字，`aria-label`"显示方式"）；缺省 `'auto'`：窄于 `md`（768px，新钩子 `useMediaQuery`，SSR 与测试安全）为卡片、否则表格；用户的选择按 `storageKey` 记在 `localStorage`（`jabiz.data-table.view.<storageKey>`，没有 `storageKey` 即不记）；也可受控（`view` / `onViewChange`）。切换不重新读取数据 |
| 17zc-3 | **卡片模式下的排序与筛选**：有 `onSortingChange` 时卡片列表上方给一个 `Select`"排序"（可排序的列 × 升 / 降，"名称 ↑"），同一个 `sorting` 状态；列头里的筛选控件（`column.setFilterValue`）只在表格里有，筛选照既有做法放 `FilterBar`（设计 12 §6 写明）；分页器两种方式共用 |
| 17zc-4 | 文案三语（`dataTable.view*`、`sortBy`、`sortAscending` 等已有的复用）；`index.ts` 导出类型；设计 12 §6（卡片模式与标注）、§11（卡片列表的角色与名称）各一段；`docs/guide/app-spa.md` 一行（应用的列表怎样给标注） |
| 17zc-5 | **平台自己的列表**：`DatasetListPage`（元数据生成的列表）给标注——实体的显示字段（`eb.display`，没有即第一列）为标题，编号列 `hidden`，操作列 `actions`，`storageKey` 为数据视图编号：所有元数据列表在手机上自动成卡片；审计、单据等以展开行为主的页面暂不标注（照旧表格）。示范门户（`backend/app/portal` 的 `OrdersPage`）给标注作为应用的示例 |
| 17zc-6 | 测试：`data-table.test.tsx`（切换与记忆、按宽度的缺省（`matchMedia` 桩）、卡片的标题 / 徽章 / 标签值 / 隐藏 / 操作、`rowProps` 到卡片、排序下拉调用 `onSortingChange`、卡片上的展开、加载 / 空 / `stale`、两种方式都过 axe）；`DatasetListPage` 的卡片测试；门户 `OrdersPage` 的测试；e2e：后台 `a11y.spec.ts` 以手机视口打开一个列表（卡片）过 axe |

未包括：虚拟滚动、卡片的多选、拖拽排序。**估计 2 天**（17zc-1–3 一天，17zc-4–6 一天）。
**风险**：按 `role="row"` 计数的既有测试在桌面不受影响（缺省表格）；QuizBuks e2e 的 `dataRows` 辅助在桌面视口照旧；窄屏自动成卡片后，手机上既有的 e2e（App 为手机视口，但 App 不用 `DataTable`）不受影响。

**需要确认**：（1）缺省按宽度自动（窄于 `md` 为卡片），切换按钮在所有宽度都显示；（2）卡片模式的排序用下拉，筛选只经 `FilterBar`；（3）元数据列表的标题取显示字段；（4）编号 17zc，分支 `1.3/phase-17zc-data-table-cards`。合入后 QuizBuks 一侧为 Q80（11 个列表页给标注，1.5 天）。

**17zc 状态**：需求方 2026-11-02 确认；✅ 已合并（#418）。实施：`data-table.tsx`（`meta.card`、`cards` / `view` / `onViewChange` / `storageKey` / `renderCard`、卡片模式的排序下拉、两种方式共用的 `Pager`，`useIsMobile` 给按宽度的缺省）、文案三语、`DatasetListPage` 与门户 `OrdersPage` 的标注、`data-table.test.tsx` 的卡片测试、`DatasetListPage` 与门户的测试、`a11y.spec.ts` 的手机视口、设计 12 §6 / §11、`app-spa.md`。

### 17zd 保留期按字段的值：单据按版式（需求 2026-11-02，QuizBuks Q77；决策 D70）

**缘由**：保留期按实体、一个实体一个策略；QuizBuks 为收据把 `DocumentRun` 保留 10 年，答题者的证书因而在删除账号后仍保留在单据存档中（Q77 计划 §10 第 10 条）。

| # | 内容 |
|---|---|
| 17zd | core `RetentionPolicy.only(字段, 值…)`、`covers`；`RetentionPolicies.covering` 按记录的值选用策略，删除拦截（与账号抹除对单据的清除）随之；启动检查：同一实体的几个策略须都以 `only` 覆盖同一字段、值不重叠，字段须已声明且不可变；到期报告每个策略一行并给出范围（OpenAPI 加 `onlyField` / `onlyValues`），通用后台的保留期页显示范围。测试：`RetentionPolicyTest`、`RetentionChecksTest`、`RetentionIT`（`app` 的夹具按版式声明：发票 10 年、通知 1 年、其他版式不保留，删除拦截与到期报告各自计算）、`RetentionPage.test.tsx` |

**17zd 状态**：✅ 已合并（#422）。

### 17ze 应用按地址改变页面所示的环境（需求 2026-11-02，QuizBuks）

**缘由**：QuizBuks 上线前，正式域名暂时由 staging 的应用回答（为通过 Google AdSense 的审核），页面上的测试系统横条（16zd）与 `[STAGING]` 标题前缀会让审核判为未完成的网站。
横条由服务器的 `jabiz.web.environment` 决定，`AppShell`、`AuthFrame` 自己读它，应用改不了。

| # | 内容 |
|---|---|
| 17ze | `@jabiz/client` 的 `configureClient({ environment })`（类型 `EnvironmentOverride`：服务器的环境与页面的主机 → 要显示的环境或空）：`useEnvironment()` 给出改写后的值，横条、标题前缀、`AppShell` 与 `AuthFrame` 都随之；返回空或抛出即照服务器所说；随时设置或撤去即时生效、不再问服务器。服务器与通用后台不变。示范：门户 `src/environment.ts`（构建变量 `VITE_PORTAL_PUBLIC_HOST`，示范中不设）。测试：`environment.test.tsx`（改写、返回空、抛出、即时生效、`setEnvironment` 也经改写）、`app-shell.test.tsx`、`environment-banner.test.tsx`（标题随之）、门户 `environment.test.ts` |

**17ze 状态**：✅ 已合并（#425）。

### 17k 推送通知（需求 2026-10-28，QuizBuks Q49；确认 2026-11-01，决策 D69）

**缘由**：答题者 App 要以推送告诉用户新问卷、中奖与审核结果；App Store 不收"只是网站外壳"的 App（审核指南 4.2）。需求方确认：Android 与浏览器用 Web Push，偏好按模板。分 17k-a（Web Push）与 17k-b（APNs）。

| # | 内容 | PR |
|---|---|---|
| 17k-1 | core `PushTemplate`；runtime `SendPush`（事件 `jabiz.push.queued`）、消费者 `PUSH_DELIVER`、`DeliverPush`（偏好、入口、会话、语言、链接）；`PushTemplates`、启动检查 `PUSH`；错误码 `PUSH_DISABLED`、`PUSH_SUBSCRIPTION_INVALID`、`PUSH_PARAM_SECRET` | 17k-a |
| 17k-2 | `WebPushCrypto`（RFC 8291 `aes128gcm`，以 RFC 的例子测试）、`WebPushSender`（VAPID、只限允许的推送服务、5 秒、404 / 410 即删除设备）、`PushProperties`（`jabiz.push.*`） | 17k-a |
| 17k-3 | 设备与偏好：迁移 `V56__push.sql`（`sec_user_device`、`sec_user_push_preference_version`）、实体 `SecUserDevice` / `SecUserPushPreference`、流程 `SEC_DEVICE_REGISTER` / `SEC_DEVICE_REMOVE` / `SEC_PUSH_PREFERENCE_SET`、接口 `/api/auth/account/push/**`；设备随会话；`ACCOUNT_ERASE` 删除设备与偏好 | 17k-a |
| 17k-4 | 前端：Service Worker 显示通知与点按打开页面（只开本站）；`@jabiz/client` 的 `enablePush` / `disablePush` / `pushEnabledHere` / `pushSettings` / `setPushPreference`；`@jabiz/ui` 的 `PushPreferences`；OpenAPI 快照与类型 | 17k-a |
| 17k-5 | 示范：发货时推送 `commerce.order-shipped`（门户的用户，链接到订单）；测试 `WebPushCryptoTest`、`PushPropertiesTest`、`PushIT`（测试推送服务：加密、签名、语言、链接、偏好、入口、回滚、410、退出、抹除、不允许的端点与坏的密钥、换账号）、`worker.test.ts`、`push.test.ts`、`PushPreferences.test.tsx`；测试夹具 `TestPushService` | 17k-a |
| 17k-6 | 文档：决策 D69、18 §5.7、根 `CLAUDE.md` | 17k-a |
| 17k-7 | `PushProperties.Apns`（`jabiz.push.apns.*`：团队、密钥、bundle ID、环境；启动检查）、`ApnsSender`（ES256 的提供方令牌共用、每 40 分钟换一次、被拒满 20 分钟才重签；HTTP/2；只有 410 删除设备，`BadDeviceToken` 记警告；`apns-collapse-id`）、`DeliverPush` 的 Apple 提醒负载（至多 4096 字节）；登记 `kind: apns`（十六进制令牌）；设置的 `apns` | 17k-b |
| 17k-8 | 前端：`configureClient({ nativePush })`（iOS 外壳交出设备令牌），`enablePush` / `disablePush` / `pushEnabledHere` / `PushPreferences` 经它工作；OpenAPI 快照与类型；指南 `app-spa.md` 6a | 17k-b |
| 17k-9 | 测试：测试夹具 `TestApnsService`（本地的 APNs：验证提供方令牌、按令牌回答）、`ApnsSenderTest`、`PushPropertiesTest`、`DeliverPushTest`、`PushIT`（iPhone 的令牌收到 Apple 的提醒、不是令牌的拒绝、410 即删除）、`push.test.ts`、`PushPreferences.test.tsx`；文档 D69 第 6 条、18 §5.7、根 `CLAUDE.md` | 17k-b |

**17k 状态**：17k-a ✅ 已合并（#408）；17k-b ✅ 已合并（#413）。

### 17j Sign in with Apple（需求 2026-10-28，QuizBuks Q49；确认 2026-11-01，决策 D67；即推后的 16f-2）

**缘由**：App Store 要求提供第三方登录的 App 也提供 Apple 登录（审核指南 4.8），App 内删除的账号要撤销 Apple 的授权（5.1.1(v)）。需求方确认：App 与商户后台两个入口都提供，撤销在本阶段。
分两个 PR：17j-a 登录，17j-b 撤销。

| # | 内容 | PR |
|---|---|---|
| 17j-1 | `kind: apple`：缺省 issuer 与范围、`apple.team-id` / `key-id` / `private-key` / `form-post-uri` 与启动检查（不用 `client-secret`）；`AppleClientSecret`（ES256、1 小时、缓存）、`client_secret_post`、不带 PKCE | 17j-a |
| 17j-2 | `POST /api/auth/oidc/{id}/form-post`：按 state 找到该提供方尚未使用的一轮（不消费），303 转到该轮入口的回调（`state`、`code` 或 `error`），限流 `OIDC_FORM_POST`；迁移 `V54__oidc_provided_name.sql`（`sec_oidc_state_name`，用完即删），首次授权的姓名作开户的显示名 | 17j-a |
| 17j-3 | 前端：`OidcButtons` 的 Apple 标志与 Apple 规定的标题（三语）；OpenAPI 快照与生成的类型 | 17j-a |
| 17j-4 | 测试：`OidcProvidersTest`（检查）、`OidcClientTest`（签出的密钥、表单、无 PKCE、刷新令牌）、`AppleClientSecretTest`（签名、重签、私钥的写法、姓名的组成）、集成测试 `OidcAppleIT`（隐藏邮箱开户并以首次的姓名为显示名、再次登录、取消、未知或别的提供方的 state、非 Apple 提供方 404）、`blocks.test.tsx`（Apple 按钮，axe）；测试夹具 `TestOidcProvider.asApple` | 17j-a |
| 17j-5 | 文档：决策 D67、10 §12、根 `CLAUDE.md` 单点登录一条 | 17j-a |
| 17j-6 | 刷新令牌密封保存（`SEC_IDENTITY_TOKEN_KEEP`、实体 `SecIdentityToken`、迁移 `V55__identity_token.sql`、没有密封密钥即启动报错）；定时任务 `jabiz.identity-token-revocation` 找出关联已不在的令牌，`SEC_IDENTITY_TOKEN_REVOKE` 经提供方客户端调用 `revocation_endpoint`（重试的间隔倍增、至多 12 次）；同一 Apple 账号的新关联取代旧令牌；放弃后给管理员登记待办；测试 `IdentityTokensTest`、`OidcClientTest`、`OidcAppleIT`（密封保存、审计与操作记录中没有、关联在时不撤销、抹除后撤销并删除、本人解除后撤销、拒绝后按间隔重试、再次登录换令牌、新关联取代旧令牌不撤销、12 次后登记待办并不再尝试）；10 §12 | 17j-b |

**17j 状态**：✅ 完成（17j-a #401，17j-b #402）。

### 17l 原生 App 的接入（需求 2026-10-28，QuizBuks Q49；确认 2026-11-01，决策 D68）

**缘由**：答题者 App 以原生外壳上架（Q49b TWA、Q49c Capacitor）。Google 拒绝在嵌入的网页视图中登录，第三方登录要在系统浏览器中进行再回到 App；邮件中的链接要直接打开 App，
需要域名根上的关联文件（此前由 QuizBuks 以 Caddy 与脚本提供）；外壳中的网页不是 standalone，安装提示会请已经装了 App 的人"添加到主屏幕"。

| # | 内容 |
|---|---|
| 17l-1 | `@jabiz/client`：`configureClient({ openAuthorization })`（缺省页面自己跳转），`startProviderSignIn` 与 `startIdentityLink` 经它打开提供方的页面，回调照旧是入口的 `login/oidc`（binder 不变） |
| 17l-2 | `configureClient({ nativeShell })` 与 `nativeShell()`：外壳中安装的判断视同已安装，安装提示与指引不出现 |
| 17l-3 | `jabiz.web.native-apps[i]`（`path`、`ios`、`android[j].package-name` / `.fingerprints`）：`NativeAppAssociations` 提供 `/.well-known/apple-app-site-association`（只开该 SPA 的路径）与 `/.well-known/assetlinks.json`；公开（凭据不看）、JSON、一小时缓存、`GET` 与 `HEAD`；过滤器而不是接口（不在 OpenAPI 中），没有 App 时请求往下走（静态文件或 404）；SPA 的路由不应答它们；`SpaConfigCheck` 检查；外壳打不开页面时忘掉这一轮的 binder |
| 17l-4 | 测试：`NativeAppAssociationsTest`（两个文件、404、不归 SPA、全部格式问题）、`MultiSpaIT`（经完整的过滤链：公开、JSON、缓存、无页面策略、带过期令牌也 200）、`oidc.test.ts`（外壳打开页面、关联同样、外壳失败即失败）、`install.test.ts`（外壳中视同已安装） |
| 17l-5 | 文档：决策 D68、12 §4、17 §3.2、指南 `app-spa.md` 6a、根 `CLAUDE.md` |

**17l 状态**：✅ 已合并（#405）。

### 17zf 通行密钥（Passkey / WebAuthn）：快捷登录与二次验证（需求 2026-11-03，确认 2026-11-03，决策 D71）

**缘由**：需求方 2026-11-03：中国大陆等地打不开 Google，短信与微信登录要资质；账号的底座只能是邮箱（D54 邮件链接、密码、TOTP）。通行密钥免资质、零成本、防钓鱼，
适合作**已有账号的快捷登录与二次验证**；微信等内置浏览器与无谷歌服务的安卓机支持不全，所以只作附加凭据。需求方确认：通行密钥登录算作两个因素、后台也可以用、
没有密码的用户先经邮件确认再绑定。17zf-a 后端，17zf-b 前端与示范。

| # | 内容 | PR |
|---|---|---|
| 17zf-1 | 配置 `jabiz.security.passkeys.*`（`rp-id`、`rp-name`、`origins`、`challenge-ttl`、`max-per-user`）与入口的 `passkeys`；启动检查 `SECURITY`（入口开启而未配置、来源不是 https（`localhost` 除外）、RP ID 不是来源的主机或其上级域名） | 17zf-a |
| 17zf-2 | 迁移 `V57__passkeys.sql`：`sec_user_passkey`（普通表，只经流程写入）、`sec_passkey_challenge`（一次性，用完即删，开始新的一轮时删去过期的）；实体 `SecUserPasskey`（公钥敏感）；`PasskeyVerifier`（webauthn4j，attestation 不验证，ES256 / RS256 / EdDSA，要求用户验证） | 17zf-a |
| 17zf-3 | 登录：`POST /api/auth/passkey/options`、`POST /api/auth/passkey`，流程 `SPONSOR_PASSKEY_SIGN_IN`（因素 `PASSKEY`，算作两个因素：访问令牌带 `mfa_at`）；限流 `PASSKEY`；无效的断言不写登录记录、不计失败 | 17zf-a |
| 17zf-4 | 第二步与 step-up：`MFA_REQUIRED` 的挑战下以通行密钥完成（`/api/auth/challenge/passkey/**`），`MFA_ENROLLMENT_REQUIRED` 下可绑定通行密钥代替 TOTP；`/api/auth/step-up/passkey/**`；有通行密钥即算"已设置二次验证" | 17zf-a |
| 17zf-5 | 本人管理：`/api/auth/account/passkeys/**`（列出、绑定须近期二次验证或当前密码或邮件确认、改名、删除），流程 `SEC_PASSKEY_REGISTER` / `_RENAME` / `_REMOVE`、邮件 `jabiz.auth.passkey-confirm`（确认链接）与 `jabiz.auth.passkey-added`（已添加的通知）；管理员 `SEC_PASSKEY_REMOVE_ADMIN`（`security.user.mfa-reset`，管理级二次验证）；`ACCOUNT_ERASE` 删除通行密钥 | 17zf-a |
| 17zf-6 | 测试：`PasskeyPropertiesTest`、`PasskeyVerifierTest`、`PasskeyIT`（测试夹具 `TestAuthenticator` 经真实接口）、`ErasureIT`、OpenAPI 快照 | 17zf-a |
| 17zf-7 | 文档：决策 D71、10 §15.16、根 `CLAUDE.md` | 17zf-a |
| 17zf-8 | `@jabiz/client`（`passkeySupport`、`signInWithPasskey`、`addPasskey` 等）、`@jabiz/ui`（`SignInForm` 的 `passkey`、积木 `Passkeys`、第二步与 step-up 的通行密钥）、通用后台账户页、`MailLinkPage` 的 `passkey-confirm`、Apple 关联文件的 `webcredentials`（配置了通行密钥时自动列出 iOS App）、示范门户（`JABIZ_PORTAL_PASSKEYS`，`JABIZ_PASSKEYS_RP_ID` / `_ORIGINS`）、e2e `passkey.spec.ts`（Chromium 虚拟认证器） | 17zf-b |

**不做**：只凭通行密钥开户；验证厂商证明（attestation）；Capacitor 的 Android 原生外壳（TWA 即 Chrome，照常可用）。

**17zf 状态**：17zf-a ✅ 已合并（#441）；17zf-b ✅ 已合并（#448）。

### 17zg 只改文档或前端内容的拉取请求不跑后端检查（需求 2026-11-04，QuizBuks Q95）

**缘由**：需求方 2026-11-04：只改招商网站的 PR 也要等四五十分钟的 `build-application`。

| # | 内容 |
|---|---|
| 17zg-1 | `tools/ci-backend-scope.sh`：读改动的路径，全部在 `docs/**` 下或匹配 `.jabiz-ci-no-backend`（写法同 `.jabiz-app-paths`）时输出 `false`；空列表与其他一律 `true` |
| 17zg-2 | `ci.yml`：`scope` 作业输出 `backend`（拉取请求按合并提交的两个父提交比较；推送与手动运行总是 `true`），`build` 与 `build-application` 以它为条件；测试 `tools/test/ci-backend-scope.test.sh` 在 `app-paths` 作业中运行 |
| 17zg-3 | 文档：17 §2、根 `CLAUDE.md` §8 |

**17zg 状态**：✅ 已合并（#451）。

### 17zh 邮件文字与信纸的在线定制（需求 2026-11-05，QuizBuks 首次上线 P2 / Q107、规格 F-C8 与 F-C9；决策 D72）

**缘由**：需求方 2026-11-05：系统发出的所有邮件都要能在后台修改文字（按模版与语言）并共用一张信纸，不改程序、不重新部署；验证邮箱、找回密码、链接登录与安全通知改了须另一位管理员批准，
普通通知改了即时生效。三个拉取请求：a 文字与规则，b 信纸，c 通用后台的页面。

| # | 内容 | PR |
|---|---|---|
| 17zh-1 | core `MailTextRules`（一次报告全部问题，错误码 `MAIL_TEXT_*` 三语）：声明过的占位符、必须保留的参数 / 令牌 / 退订链接、令牌与登录链接与退订链接只在以 `{baseUrl}` / `{entryUrl…}` 开头的链接目标中、链接只许 http(s) / mailto / 相对且绝对链接只到本站或 `jabiz.mail.texts.allowed-link-hosts`、无图片、无原始 HTML、标题一行、长度按 `jabiz.mail.texts.max-subject-length`（300，取代 `MailRenderer.MAX_SUBJECT`）与 `max-body-length`（20000）；启动检查对缺省文字用同一套规则；`MailTemplate.sample(…)`、`.protectedText()` | 17zh-a |
| 17zh-2 | 迁移 `V60__mail_texts.sql`：时态实体 `MailText`（`sys_mail_text_version`），`sys_mail_attempt` / `sys_notification` / `sys_document_delivery` 加列 `text_version_no`，`sys_mail_message` 加列 `rendered_*`（测试信） | 17zh-a |
| 17zh-3 | 流程 `MAIL_TEXT_SAVE`（普通类即时生效，安全类 422 `MAIL_TEXT_NEEDS_APPROVAL`）、`MAIL_TEXT_RESET`、`MAIL_TEXT_TEST_SEND`（只寄给本人、`[TEST]`、不生成令牌、缺省每人每小时 10 次）；命名锁与 `baseVersionNo`（409）；权限 `mail.text.read` / `mail.text.write`；受控变更目标 `MailText`（`MailTextControlTarget`，提出与发布要求二次验证）；守卫 `MailTextGuard`；`GET /api/mail/texts`、`POST /api/mail/texts/preview`（不写记录） | 17zh-a |
| 17zh-4 | 发信时取生效的文字（`MailTexts`），失效的覆盖退回缺省并告警（观测 `jabiz.mail.text.fallback`，启动检查 `MAIL` 告警）；待办通知（`jabiz.task-notification`）与单据邮件（`jabiz.document-mail`）经同一处取文字 | 17zh-a |
| 17zh-5 | 测试：`MailTextRulesTest`、`MailChecksTest`、`MailTextIT`；OpenAPI 快照；文档 D72、18 §5.6、22 §5、根 `CLAUDE.md`；示范 `commerce.order-shipped` 的示例值 | 17zh-a |
| 17zh-6 | 信纸：core `MailLayout`、`MailLayoutRules`（显示名与替代文字一行、标志只用本站图片、页脚只用 `{baseUrl}` / `{entryUrl.<入口>}` 且照文字的链接规则；错误码 `MAIL_LAYOUT_*`）、`MailRenderer.wrap` / `plain`；迁移 `V61__mail_layouts.sql`（时态实体 `MailLayout`，三张投递表加列 `layout_version_no`，两张表的唯一索引挡住并发的首次写入）；缺省值 `jabiz.mail.layout.<语言>.*`（示范 `app` 三语）；修改只经受控变更 `MailLayout`（`MailLayoutControlTarget`、守卫 `MailLayoutGuard`），`MAIL_LAYOUT_RESET`、`MAIL_LAYOUT_TEST_SEND`（缺省每人每小时 10 次）；`GET /api/mail/layouts`、`POST /api/mail/layouts/preview`；模版邮件、待办通知、单据邮件、预览与测试信都放在信纸上并记版本；启动检查（缺省值不合格即错误，存的不合格告警）；17zh-a 安全审查的跟进 F5（按写入的流程判定是否经审批）与 F6b（只有平台的测试信按已渲染内容发出）；测试 `MailLayoutRulesTest`、`MailRendererTest`、`MailLayoutIT`、`MailTextIT`；文档 D72 第 6、7 条、18 §5.6、根 `CLAUDE.md` | 17zh-b |
| 17zh-7 | 通用后台的"邮件模版"（`/mail/texts`：每个模版一行，类别、是否须审批、各语言状态含"待审批"，窄屏卡片）与编辑器（`/mail/texts/edit`：按语言的页签、占位符点选插入、必须保留的项缺了标红、防抖预览于无脚本的沙箱 `iframe`、测试发送、恢复默认（页内确认）、普通类保存（`baseVersionNo`，409 提示重新读取，400 的问题按字段显示）、安全类提出修改（受控变更 `MailText`，step-up）、待审批的变更与提出人、链到受控变更列表、本人撤回、历史与逐行对比、以此版为草稿），"邮件信纸"（`/mail/layout`：显示名、标志、页脚，预览、测试发送、恢复默认，只能提出修改，待审批、历史与对比）；菜单按 `mail.text.read`，写入控件按 `mail.text.write`；三语；Vitest 与亮暗 axe（`@jabiz/ui/testing` 的 `expectAccessible` 不再进入框架内部，框架元素本身照查）；文档 12 §6、18 §5.6 | 17zh-c |

**17zh 状态**：17zh-a ✅ 已合并（#470）；17zh-b ✅ 已合并（#473）；17zh-c ✅ 已合并（#476）。

### 17zm 平台 CI 的 Playwright 作业固定 Ubuntu 24.04（2026-11-07，QuizBuks 首次上线 P8）

**缘由**：`ubuntu-latest` 已是 Ubuntu 26.04，Playwright 1.56 在其上装不了 Chromium（"does not support chromium on ubuntu26.04-x64"），平台的 `e2e` 作业在跑测试之前即失败。

| # | 内容 |
|---|---|
| 17zm | `ci.yml` 的 `e2e` 作业 `runs-on: ubuntu-24.04`（只有它装 Playwright）；升级到支持 26.04 的 Playwright 后改回 `ubuntu-latest` |

**17zm 状态**：✅ 已合并（#460）。

### 17zi 刷新令牌的重用宽限（2026-11-07，QuizBuks 首次上线 P1；决策 D73）

**缘由**：页面在续期的答复到达前被刷新、复制标签页、答复丢在途中，客户端会再次送出刚被轮换的刷新令牌，按 D12 第 1 条整个会话被吊销，用户被登出（QuizBuks T13，e2e 偶发失败）。

| # | 内容 |
|---|---|
| 17zi-1 | 迁移 V58：`sec_refresh_token.parent_hash`（换出它的令牌，部分索引）、只追加表 `sec_refresh_token_regrant`（主键为被换下的令牌的哈希，至多一次） |
| 17zi-2 | `RefreshTokenStore`：读令牌时一并读出使用时刻；已用过的令牌在宽限内、同一入口、后继未用、未补发过时在同一事务中补发同族的兄弟令牌，否则照旧吊销；使用表主键冲突（两个请求同时首次使用）重试一次；`Rotated.regranted`、`InvalidRefreshTokenException.reused()` |
| 17zi-3 | 配置 `jabiz.security.refresh.reuse-grace`（缺省 30 秒）与启动检查 `RefreshReuseGraceCheck`（0–120 秒，`SECURITY`）；指标 `jabiz.auth.refresh.reuse`（`result` = `granted` / `revoked`），补发 INFO、吊销 WARN |
| 17zi-4 | `@jabiz/client`：`session.store` / `storeShared` 先写入刷新令牌，再交出访问令牌并通知 |
| 17zi-5 | 测试：`RefreshReuseGraceIT`（宽限内补发、第二次吊销、后继已用、超时、不同入口、复制标签页两边续期、同时刷新、无宽限、只插入）、`RefreshReuseGraceCheckTest`、`SignInIT`（重用检查改为后继已用之后）、`refresh.test.ts`（先存后用）、e2e `sessions.spec.ts`（丢失答复后刷新页面仍在登录中）；设计 10 §3、决策 D73、根 `CLAUDE.md` |

**17zi 状态**：✅ 已合并（#463）。

### 17zn 受控变更的列表显示并可按参数名筛选（2026-11-07，QuizBuks 首次上线 P7）

**缘由**：受控参数的四眼发布（D40）中，通用后台 `SysControlChange` 的列表只显示对象的实体，看不出是哪一个参数；参数名只在 `changeValues` 的 JSON 中，不能筛选。

| # | 内容 |
|---|---|
| 17zn-1 | 迁移 V59：`sys_control_change_version.target_key`（只加列，带索引）；字段 `targetKey`（不可变），列表视图的列、筛选与排序 |
| 17zn-2 | `ControlTarget.Proposal` 增加 `key`：参数为 `paramKey`，审批规则与职责分离规则为 `ruleCode`，限额为 `subject`；`CONTROL_CHANGE_PROPOSE` 记入。之前的变更没有（表只追加，仍在 `changeValues` 中） |
| 17zn-3 | 测试：`ControlledParamIT`（按 `targetKey` 筛选得到该参数的全部变更）、`ApprovalControlTargetKeyTest`；场景快照 `monthly_close` 随之更新。列表页由元数据生成（`DatasetListPage` 的测试与 axe 照旧覆盖） |

**17zn 状态**：✅ 已合并（#466）。

### 17zl 按客户端地址的国家 `ClientCountry`（2026-11-07，QuizBuks 首次上线 P5；决策 D74）

**缘由**：QuizBuks 含境外视频的发布不给中国大陆的请求看、不让答（Q106、F-S11）；平台没有按地址判断国家的能力。

| # | 内容 |
|---|---|
| 17zl-1 | core `ClientCountry`（两位代码或未知、`mainlandChina()`）；runtime `IpCountryDatabase`（CSV 地址段 `first,last,country`、可为 `.gz`、IPv4 / IPv6、二分查找、只认地址字面量）、`ClientCountries`（`jabiz.geoip.database` / `required` / `max-age`，文件更新后在工作线程中重新读入；启动检查 `GEOIP`） |
| 17zl-2 | 流程接口把客户端地址放进 Reactor 上下文（`ClientAddressContext`）；平台步骤 `LoadClientCountry.into(键)`（0 条语句，结果不保存、不进 `input_summary`） |
| 17zl-3 | `GET /api/client/region`（匿名、`no-store`、`Vary: *`）；`@jabiz/client` 的 `clientRegion()`；OpenAPI 快照与生成的类型 |
| 17zl-4 | 测试：`ClientCountryTest`、`IpCountryDatabaseTest`、`ClientCountriesTest`、`ClientCountryIT`（测试地址库以文档地址段给出 CN / JP / HK / US）、`region.test.ts`；设计 10 §18、决策 D74、根 `CLAUDE.md`、`platform-features.md` |

**17zl 状态**：✅ 已合并（#468）。

### 17zj 应用框架组件与三种页面模板（2026-11-07，QuizBuks 首次上线 P3；Q108）

**缘由**：QuizBuks 的发起方后台与学者 App 共用的框架（Q108 §3、§4、§6.1 第 5 条）：菜单越来越多、主按钮在宽屏上离标题太远、页面布局不统一。平台先行（根 `CLAUDE.md` §8）。

| # | 内容 |
|---|---|
| 17zj-1 | `AppShell`：`collapsible="icon"`（图标窄条，名称为提示，分组点击先展开）、`create`、`bottomBar`（只在窄屏，`--bottom-bar-offset`）、`routeKey`（路由改变时焦点到标题）；`ShellNav` 的提示 |
| 17zj-2 | `PageHeader` 的 `icon`、`primaryAction`（标题旁 / 手机上的 `Fab`）、`tabs`；`PageTabs`（链接、`aria-current`、横向滚动、方向键）；`GlobalCreate`；`BottomBar`（项数由应用给出、`raised`、徽标、"更多"抽屉） |
| 17zj-3 | 主题 token `--content-max`、`--content-form-max`、`--bottom-bar-height`；`PageContent`、`ListPage`、`DetailPage`、`FormPage`（保存条、未保存的提示、`useUnsavedChanges`）；文案 `create.*`、`templates.*` 三语 |
| 17zj-4 | 示范：门户改用 `AppShell`（图标窄条、新建、底部菜单）与三种模板（订单列表、下单、账户）；通用后台"我的待办"用 `ListPage`；e2e `portal.spec.ts` 按导航定位链接、以 `form-page-save` 下单 |
| 17zj-5 | 测试：`app-frame.test.tsx`、`theme.test.ts`、门户 `App.test.tsx`、`TasksPage.test.tsx`（均含 axe 亮暗）；设计 12 §13、`app-spa.md` |

**17zj 状态**：✅ 已合并（#467）。

### 17zo 审批请求与待办移到另一个入口范围（2026-11-07，QuizBuks 首次上线 S2 的平台缺口；决策 D76）

**缘由**：审批请求与待办记着所属的入口范围且不可变（D64）。QuizBuks 的商户改派给另一个运营商时，其待审批的请求与开放的待办留在原运营商的范围：新运营商看不到，原运营商仍看得到；应用只能在审核未结时拒绝改派（422 `QB_SPONSOR_REVIEW_PENDING`）。

| # | 内容 |
|---|---|
| 17zo-1 | 子流程 `APPROVAL_SCOPE_MOVE`（版本 1，`subProcessOnly()`，`ApprovalScopeMove` / `MoveApprovalScope`）：输入 `{scopeName, toValue, requests: [{subject, entityId}], taskSourceKeys?, reason}`，输出 `{requestIds, taskIds, skipped}`；案件按序取锁、整体读出未结的请求（待审批，或已批准而未被取代），按读到的版本只改 `scopeValue`（并发决定即 409），请求的开放审批待办与所列来源键的开放待办随之移动；范围名不同即 422 `APPROVAL_SCOPE_MISMATCH`（三语）；有范围的会话 422 `OUT_OF_SCOPE`；`taskSourceKeys` 不能列审批待办（422 `INVALID_VALUE`）；先查权限再查输入；一个来源键的开放待办达上限即失败（与 `TaskWriter.close` 共用 `TaskWriter.openTasks`） |
| 17zo-2 | 权限 `approval.scope.move`（由步骤检查调用者；不是受保护的权限） |
| 17zo-3 | `SysApprovalRequest` / `SysTask` 的 `scopeName` / `scopeValue` 不再不可变；守卫 `ApprovalScopeGuard`（`TemporalWriteGuard`）只放行带该子流程的许可 `ApprovalScopeGrant`（同一实例、操作、新值，名不变、请求待审批 / 待办开放）的改变，其余 422 `IMMUTABLE_FIELD`；决定与评估不动 |
| 17zo-4 | 测试：`ApprovalScopeMoveIT`（移动与可见性、下一层级的待办在新范围、已批准的请求随之移动后新范围能取代而原范围不能、审批待办的来源键被拒、无未结与已在新值不移动、范围名不同或没有范围 422、无权限 403（输入无效时同样先 403）、直接调用 `PROCESS_INTERNAL`、有范围的会话 `OUT_OF_SCOPE`、其他流程与数据视图 API 改不了范围、审计记录、两表只追加）、`ApprovalScopeGuardTest`；设计 18 §3.8、10 §13.4、决策 D76、根 `CLAUDE.md` |

**17zo 状态**：✅ 已合并（#475）。

### 17zp 场景回放中把用户的邮箱标为已验证（2026-11-07，QuizBuks 首次上线 S2 F-S1a 的平台需要）

**缘由**：场景回放（07 §3）中 `SEC_USER_CREATE` 建的用户邮箱未验证，验证只能经寄出的链接，回放跟不了；回放只把操作人本身视为已验证。QuizBuks 要求运营商的负责人有已验证的邮箱，10 个场景因此建不出缺省的运营商。

| # | 内容 |
|---|---|
| 17zp-1 | 场景步骤 `verifyEmail: 用户编号`（只在 testFixtures 中：`Scenario.VerifyEmail`、`ScenarioRunner`）；用户编号照例写作保存的变量（`"${hana}"`）；值不是文本即解析错误 |
| 17zp-2 | testFixtures 中不登记、不是 Bean 的流程 `SCENARIO_EMAIL_VERIFY`（`ScenarioEmailVerification`，`internal()`，以系统身份运行）：写入平台验证所写的 `verifiedEmail` 与 `emailVerifiedAt`（注入时钟的操作时刻），经流程变更集与平台写入路径追加用户版本，审计记录照常；用户不存在或没有邮箱即该步骤失败。主代码不变 |
| 17zp-3 | 测试：`ScenarioParserTest`（有效与无效的写法）；示范场景 `app` 的 `scenarios/security/verify_email.yml`（门户要求已验证的邮箱：验证前登录 `EMAIL_NOT_VERIFIED`，验证后 `SUCCESS`）及其快照；`ScenarioVerifyEmailIT` 断言审计记录（`system`、版本 2、`verifiedEmail` 前后值）；设计 07 §3.1 |

**17zp 状态**：✅ 已合并（#477）。

### 17zk 入口页模板（2026-11-07，QuizBuks 首次上线 P4 / F-F2；需求方选方案 A）

**缘由**：各前端的登录、注册、第二步、找回密码、第三方回调与邮件链接页是宽屏上居中的一张窄卡片，回调页没有品牌与语言，429 没有倒计时，第三方登录后的第二步丢掉返回地址，
学者端没有"我是发起方"、帮助与条款（QuizBuks F-F2，原型 p4-prototype 的 132 条清单、11 个缺口与建议①–⑥）。需求方选方案 A：统一的入口页模板。
**规则：不删、不简化任何现有行为**——模板只管排列，认证流程与接口一处不改；清单逐条有位置。

| # | 内容 |
|---|---|
| 17zk-1 | `@jabiz/ui` 的 `EntryLayout`（`AuthFrame` 即它，原属性不变）与 `EntryLayoutProvider`：提示区（环境横条在最上；`EntryNotice`，手机上只展开一条，其余收成一行；`useEntryNotices`）、顶栏（品牌 `h1`、右上角语言选择，建议⑤）、宽屏左栏（`intro`：一句话、要点、示意图，手机上一行，建议②）、表单卡片（标题 `h2` 或标签、`below`）、`otherEntry`（建议①、缺口 7）、页脚（`links` 帮助 / 条款 / 隐私（缺口 8）、亮暗、构建号）；`EntryTabs`、`EntryLink`、`useIsWide`；三语文案 `entry.*`、`common.retryIn` |
| 17zk-2 | `SignInForm`：`order`（按入口与界面语言；`emailLink` / `emailLinkButton` / `passkey` / `providers` / `password`，没列的照以前的顺序接上，一个不丢；缺口 1、建议③）、`tabs` 与 `signInPath`（建议④，查询参数随标签）、`below`、`oidcLayout="responsive"`、`resumeStep`；`SignUpForm` 的 `tabs` / `signUpPath`；`SignUpSent` 带标签 |
| 17zk-3 | 429（缺口 5）：`ApiError.retryAfter`、`retryAfterSeconds`（`@jabiz/client`）、`useRetryWait`；登录、注册、邮件链接、找回密码的按钮与第三方按钮按 `Retry-After` 停用并倒计时 |
| 17zk-4 | 第二步的返回地址（缺口 2）：`keepSignInStep` / `pendingSignInStep` / `forgetSignInStep`（本标签页、按入口、至多 5 分钟）；`OidcCallback` 先保存，内存中的交接照旧优先；`SignInForm` 的 `resumeStep`（缺省关、闲置退出后不接）刷新后接着并去记下的地址，过期的挑战丢掉后回到密码 |
| 17zk-5 | `OidcCallback` 在模板中（`brand`、`appearance`；缺口 4）；`MAIL_LINK_PAGES`（缺口 3）；"确认通行密钥"未登录时的登录链接（缺口 10）；`PwaInstallBanner` 的内置浏览器提示分开计数（`.in-app`，缺口 11）；`MailUnsubscribe` 取提供者的品牌 |
| 17zk-6 | 示范：通用后台（单栏、无亮暗、构建号，回调页带品牌）；门户用 `EntryLayoutProvider`（三语左栏、`useEntryNotices`）、登录与注册两个标签、注册页的第三方与条款说明、已登录时 `/signup` 与 `/password-reset` 转走（缺口 9）、第二步照旧在内存中交接并开启 `resumeStep` |
| 17zk-7 | 测试：`entry.test.tsx`（21 例，均含 axe 亮暗）、`problem.test.ts`、`signInStep.test.ts`、门户 `App.test.tsx`（模板与标签、已登录转走）、后台 `OidcCallbackPage.test.tsx`（标题移到卡片）与 `AuthPages.test.tsx`（登录链接）；原有单元测试与平台 e2e 照旧通过；设计 12 §14、10 §15、根 `CLAUDE.md` |
| 17zk-8 | 修正（17zk-b，QuizBuks 接入时的评审发现）：注册页的标签与登录页一样只在入口接受自助注册时显示，否则照旧显示"已有账号？登录"的链接（`SignUpForm` 以 `useEntryOffers` 读入口信息）；`entry.test.tsx` 加一例 |

**验收（原型清单 132 条，逐组）**：A 公共外框（27）：品牌、环境横条、语言（移到右上角）、亮暗（页脚，后台照旧无）、构建号、提示区（离线、服务不可用的对话框、新版本、内置浏览器提示）
与字段、密码、按钮、结果的写法全部保留；B 登录（39）：字段、通行密钥按钮与名字栏的自动提示、内置浏览器的说明、邮件链接、第三方（图标 / 按钮、按入口取、Apple 的标题、品牌色、启动失败）、
忘记密码、注册（链接或标签）、各种错误、闲置退出、返回地址、会话选项都不变，429 新增倒计时；C 第二步（8）：验证码、通行密钥、开启二次验证与加强验证不变，第三方后的返回地址补上；
D 回调（7）：处理中、错误、Apple 取消、`OIDC_ACCOUNT_EXISTS`、关联用途不变，进入模板；E 注册（12）：表单、错误、"请查收邮件"、第三方注册、条款说明、试用来源（`?src=` 随标签）、已登录转走不变，门户补上；
F 找回密码（2）、G 邮件链接页（23）、H 登录前的公开框架（12）、I 退出（2）：全部不变（G 的页面进入模板，确认通行密钥补上登录链接；H、I 属应用，不在本阶段改动）。
不能放进模板而被删去的：无。QuizBuks 自己的部分（缺口 6 发起方公开框架的环境横条、学者与发起方的左栏文案与示意图、`otherEntry`、页脚链接、各入口的 `order`）在其应用分支上采用。

**17zk 状态**：17zk ✅ 已合并（#478）；17zk-b ✅ 已合并（#483）。

### 17zq sys_file 按上传者的索引（2026-11-07，QuizBuks 首次上线 S3 F-C2 的平台需要）

**缘由**：QuizBuks 按上传者统计存储用量（F-C2：`SELECT count(*), sum(size_bytes) FROM sys_file WHERE uploaded_by = …`），`sys_file` 却只有主键与清扫用的 `(uploaded_time)` 索引，按上传者的查询（包括 `SysFile` 默认列表按 `uploadedBy` 筛选）在数据多时读全表。

| # | 内容 |
|---|---|
| 17zq-1 | 迁移 `V62__sys_file_uploader_index.sql`：`sys_file_uploaded_by_idx (uploaded_by, uploaded_time)`。同一索引满足按上传者的计数与求和、按上传者筛选并按时间排序（任一方向）或取时间范围；清扫按 `(uploaded_time, file_id)` 分页、不带上传者，照旧用原索引；平台没有其他按上传者的查询，不另建索引 |
| 17zq-2 | 测试：`FileUploadIT` 断言索引存在（`pg_indexes`）、按上传者的计数与求和正确，关闭顺序扫描时用量查询与"按上传者、按时间倒序"的列表查询的计划都用该索引（后者不排序）；设计 14 §2 |

**17zq 状态**：✅ 已合并（#488）。

### 17zr 服务器下载链接中的图片（2026-11-07，QuizBuks 首次上线 P6 / F-C6；决策 D75）

**缘由**：商家导入内容时给出插图的链接，确认页逐张列出能否使用，能用的由服务器取来、成为商家上传的文件；批量生成内容的外部作业也要按链接取图。业务代码不能自己联网（D38），
`ExternalService` 只通向声明的白名单主机，而按用户给出的地址由服务器发请求是 SSRF 的典型入口（本机、内网、云的元数据服务）。评审否决了在业务流程事务中下载的第一版（占连接池与锁）。

| # | 内容 |
|---|---|
| 17zr-1 | core：`PublicAddresses.isPublic(InetAddress)`（纯计算：IPv4 排除 IANA 特殊用途段，IPv6 只承认 2000::/3 并排除 2001::/23、2001:db8::/32、3fff::/20，映射 / 兼容 / 6to4 / NAT64 按所含 IPv4 判断）；`RemoteImageLink`（只有 https、无用户信息、允许的端口、常规写法的主机，国际化域名转 ASCII，`shown()` 去掉查询）；`RemoteImages`（作业处理器的同步下载接口与 `Refused`）；注解 `@MaskedLink`；错误码 `FILE_FETCH_NOT_HTTPS` / `_LINK_INVALID` / `_ADDRESS_NOT_PUBLIC` / `_TOO_MANY_REDIRECTS` / `_TOO_LARGE` / `_NOT_IMAGE` / `_TIMEOUT` / `_FAILED`（`reason`），三语 |
| 17zr-2 | runtime：`POST /api/files/fetch?policy=…`（`FileController`，正文 `{url}`，201 `FileInfo`）与 `RemoteImageService`：上传权限、策略接受图片、链接、限流、每人与本实例的同时下载名额，在事务之外下载（`RemoteImageFetcher`：每跳解析一次、全部地址须公网、连接已解析的地址并以主机名做 SNI 与证书校验、客户端解析器只接受已检查的地址、手动跟随至多 `max-redirects` 次重定向并逐跳重新检查与计入其主机的限流、固定请求头、不复用不重试不经代理、响应头上限、超时与整体时限、边收边计数、被包装的网络错误也只给 `reason`），再经 `FileUploadService.storeFetched`（只收图片）与上传的同一登记 `FILE_REGISTER` |
| 17zr-3 | 外部作业：`ExternalJobContext.remoteImages().fetch(url, maxBytes)`（执行器的虚拟线程上阻塞、不占连接，按请求人限流，等名额至时限；在非阻塞线程上即拒绝），处理器以输出文件返回，D50 的流水线登记 |
| 17zr-4 | 配置 `jabiz.files.fetch.max-redirects`（3）/ `connect-timeout`（5 s）/ `read-timeout`（20 s）/ `deadline`（60 s）/ `allowed-ports`（443）/ `max-concurrent`（16，超过 503 `PROCESS_BUSY`）/ `max-concurrent-per-user`（2，超过 429），启动检查 `RemoteFetchChecks`（`FILE`）；测试接缝 `RemoteFetchNetwork`（只由测试配置以 `@Primary` 替换） |
| 17zr-5 | 限流：`jabiz.process.rate-limits.FILE_FETCH`（限流键，不是流程）新增 `per-host`（只用于它），`ProcessRateLimits.checkFetch` / `checkFetchHost` 按人、主机（每一跳）、实例计数，平台缺省 30 / 60 / 300 每分钟；`ProcessAdmissionChecks` 相应检查 |
| 17zr-6 | 记录与观测：链接不进 `FILE_REGISTER` 的记录；`SensitiveDataMasker` 按 `@MaskedLink` 的名字把流程输入中的链接写成 `https://主机/路径?…`；观测 `jabiz.file.fetch` 只带 `outcome` |
| 17zr-7 | 前端：OpenAPI 快照与生成的类型；`@jabiz/client` 的 `fetchFileFromLink(policy, url)`（与 `uploadFile` 同处）及其测试。示范：没有专门的示范流程，`RemoteImageFetchIT` 以商品图（取得文件再经数据视图写进 `imageFileId`）与测试中的外部作业示范两个入口 |
| 17zr-8 | 测试：core `PublicAddressesTest`、`RemoteImageLinkTest`；runtime `RemoteImageFetcherTest`、`RemoteFetchChecksTest`、`ProcessRateLimitsTest`、`ProcessAdmissionChecksTest`、`SensitiveDataMaskerTest`；app `RemoteImageFetchIT`（测试夹具 `HttpsStubServer`：本机 HTTPS 桩服务，`keytool` 现场生成证书；成功路径与 EXIF/GPS 去除、http 与端口、私网 / 元数据 / 各种写法的地址、重定向到私网 / http / 其他端口 / 过多、重定向计入其主机的限流、DNS 重绑定（第二次解析到私网时未连接私网桩）、证书主机名、非图片、超大（有无长度、分块、到连接关闭）、超时与整体时限、请求头、权限、按主机限流、每人 429 与本实例 503、下载期间连接池没有多借连接、观测标签、记录中没有链接、外部作业的下载与登记、示范的商品图）；前端 `files.test.ts`；设计 14 §12、06 §2.3、10 §15.10、13、决策 D75、根 `CLAUDE.md` |

**17zr 状态**：✅ 已合并（#490）。

### 17zs 管理员手动补跑定时任务（2026-11-07，QuizBuks 首次上线；决策 D77）

**缘由**：定时任务只在 cron 的时刻运行（D14）：停机期间错过的时刻不补跑，单流程任务失败的时刻就此错过，逐项任务失败的项要等下一次运行（D42）。QuizBuks 首次上线时运维要在修好数据或外部服务恢复后让某个过去的计划时刻再跑一次，只能改 cron 或重启。

| # | 内容 |
|---|---|
| 17zs-1 | 接口 `POST /api/jobs/{job}/runs`（正文 `{scheduledTime, reason}`，可带 `Idempotency-Key`）答复 202 `JobRunAccepted {requestSeqId, job, scheduledTime, replayed}`；平台流程 `JOB_RUN_REQUEST`（版本 1，`entryOnly()`，权限 `job.run`，`requiresMfa(ADMINISTRATION)`，原因必填至多 2 000 字符）：时刻须是该任务 cron（调度所用的同一 `CronExpression` 与时区）的真实时刻（422 `JOB_RUN_NOT_SCHEDULED`）、不晚于当前时钟（422 `JOB_RUN_NOT_DUE`）、不早于 `jabiz.jobs.manual-run.max-age`（缺省 `P90D`，422 `JOB_RUN_TOO_OLD`）；未知任务 404；错误码三语（`JobRunProcesses`、`JobRunRequests`、`JobPermissions`） |
| 17zs-2 | 执行：入口按流程接口的顺序检查权限、输入、二次验证、职责分离，再取该任务的 ShedLock 集群锁（被持有即 409 `JOB_BUSY`，`JobBusyException`），然后运行 `JOB_RUN_REQUEST`；提交后在虚拟线程上以 `JobRunner.executeRequested` 在该锁下运行、结束即释放（`tryLock` 不保留 `lock-at-least-for`）；时刻在取锁之前先检查；锁之后的失败与客户端断开释放锁；同一调用者与 `Idempotency-Key` 已有的请求不取锁即重放，不再开始运行。幂等键与计划运行相同：已提交的单流程任务 `REPLAYED`，逐项任务已成功的项 `REPLAYED`、其余照常执行，补跑不按退避滤掉；每项仍以系统身份运行 |
| 17zs-3 | 迁移 `V63__job_manual_runs.sql`：`sys_job_run` 只加列 `requested_by`、`request_seq_id`（指向 `op_process`），计划运行为空（D58） |
| 17zs-4 | `GET /api/jobs` 改为有类型的答复（`JobView` / `JobRunView` / `ItemCountsView` / `FailingItemView`，原有字段不变）：运行加 `requestedBy`、`requestSeqId`，任务加 `running`（锁被持有）与 `rerunTimes`（最近 20 个计划时刻与最近运行的时刻，限于最长期限） |
| 17zs-5 | `job.run` 加入受保护权限的缺省清单（`ProtectedPermissions.DEFAULT`，D48）：授予须另一位管理员审批 |
| 17zs-6 | 通用管理系统的"定时任务"页 `/jobs`（菜单需 `job.read`）：任务、种类、计划与下次时刻、最近运行（结果、项数、发起人）、运行记录与连续失败的项（侧栏）；持有 `job.run` 时"补跑"对话框（从 `rerunTimes` 选时刻，先选最近一次未全部成功的，填写原因），按请求轮询（`GET /api/jobs/{job}/runs?requestSeqId=`），结束后提示结果，超过 5 分钟停止并提示稍后查看；错误照常提示（二次验证由客户端加强验证）；三语，`@jabiz/ui` 组件 |
| 17zs-7 | 测试：`JobRunRequestIT`（7 例：按请求找到较早时刻的补跑、逐项任务只重跑未成功的项且不受退避限制、单流程任务重放与补跑错过的时刻、同一请求键不再运行、422 三种、404 / 400 / 403 / `MFA_REQUIRED` / 401、409 `JOB_BUSY`、操作记录与原因、`requested_by`、不对只追加表 UPDATE / DELETE）、`ProtectedGrantIT`（`job.run` 待审批后生效）、`JobRunProcessesTest`（2 例：可补跑的时刻与提供的时刻）、`JobsPage.test.tsx`（6 例，含等待超时，含 axe 亮暗）；OpenAPI 快照与生成的类型；设计 11 §4.2、10 §5 与 §16.1、决策 D77、根 `CLAUDE.md`、`docs/guide/platform-features.md` |

**验收**：管理员选一个过去的计划时刻并填写原因即可补跑，已成功的部分不重复，只运行未成功的部分；不是计划时刻、未到、过旧、任务忙、无权限或无近期二次验证一律拒绝且不运行；
请求是带原因的操作，执行记录写明请求人；授予 `job.run` 须另一位管理员审批；页面三语、亮暗通过 axe。

**17zs 状态**：✅ 已合并（#491）。

### 17zt 平台小修：连接、受控变更的值上限、限流的原子性（2026-11-07，QuizBuks 首次上线）

**缘由**：17zr 的 `RemoteImageFetchIT` 在任何下载开始前就看到连接池中有一个连接被借出，测试只好与基线比较；D72 的剩余风险写着接近正文上限、大量需要转义的邮件正文可能提不上受控变更；
`ProcessRateLimits` 先看全部桶再逐个取令牌，两步之间没有原子性。

| # | 内容 |
|---|---|
| 17zt-1 | 查明被借出的连接：是 `DictionaryChangeListener` 为 `LISTEN jabiz_dict_changed` 一直占用的连接（02 §5，设计如此），不是泄漏：`pg_stat_activity` 中该会话最后的语句即 `LISTEN`，关掉监听（`jabiz.dictionary.listen.enabled=false`）后借出数为 0。`RemoteImageFetchIT` 改为断言恰好这一个（监听在运行、借出数 = 1），下载期间不变 |
| 17zt-2 | 受控变更的值：上限的标题（300）与正文（20 000）全用控制字符时，写成 JSON（每个转义为 6 个字符）约 12 万字符，原先 400 `TOO_LONG`（列 `varchar(30000)`）。迁移 `V64__control_change_values_text.sql` 把 `change_values` 改为 `text`（文本改长度不改变封存的摘要，D58；不重写行），字段不限长；各目标以 `ControlTarget.maxValuesLength()` 给出值的上限（缺省 30 000，超过即 422 `TOO_LONG`），`MailText` 取配置的标题与正文上限之和的 6 倍另加 1 000：凡 `MAIL_TEXT_SAVE` 接受的文字都能提出。D72 的剩余风险与 18 §3.5、§5.6 随之更新 |
| 17zt-3 | 限流的原子性：一个请求的全部桶（按人、地址、实例、租户、访客、主机）在该流程（或 `FILE_FETCH`）的一把锁下先看后取，全取或全不取；`Retry-After` 仍取第一个拒绝的桶，观测在锁外记录。此前并发时被拒的请求会已取走前面桶的令牌（单个桶本身不会超限）。10 §15 随之更新。登录类接口的 `SignInRateLimits`（D47）有同样的空隙（被拒的登录耗掉其他桶的令牌，使正当用户多被拒绝）：改为每种请求一把锁下先看后取，`Retry-After` 仍取拒绝的桶中最长的，口令哈希的并发上限不变；10 §4.1 随之更新 |
| 17zt-4 | 测试：`RemoteImageFetchIT`（断言已知的唯一持有者）；`MailTextIT.theLongestTextsTheRulesAcceptCanBeProposed`（上限的控制字符标题与正文可以提出，记下的值超过 12 万字符；多一个字符是规则的 `MAIL_TEXT_TOO_LONG`；同样长度的文字经 `MAIL_TEXT_SAVE` 存入；修改前 400 `TOO_LONG`）、`MailTextControlTargetTest`（2 例：缺省与放大的上限都容得下最坏的 JSON；其他字符转义后不超过 6 个）；`ProcessRateLimitsTest.requestsAtOnceTakeAllTheirBucketsOrNone`（4 000 个操作人、16 个线程、每人 1、每实例 1 000：恰好放行 1 000，被拒者再请求时由实例而不是本人的桶拒绝；修改前 4 次运行 4 次失败）；`SignInRateLimitsTest.requestsAtOnceTakeAllTheirBucketsOrNone`（同一地址与名字 4 000 个并发的登录、名字的突发 1 000、地址的突发 4 000：恰好放行 1 000，地址余下的 3 000 个令牌另一名字全部可用；修改前 4 次运行 4 次失败） |

**验收**：空闲时被借出的连接有明确的持有者且测试断言之；任何经 `MAIL_TEXT_SAVE` 能存的文字都能作为受控变更提出；并发的请求（流程接口与登录类接口）不会让被拒的请求消耗其他桶的令牌，放行数不超过限额。

**17zt 状态**：✅ 已合并（#494）。

### 17zu 告警规则与试发（2026-11-07，QuizBuks 首次上线的上线准备 A）

**缘由**：首次上线清单要求监控与告警已配置并试发，其中平台的新告警：刷新补发次数异常（D73）、磁盘用量、地址库缺失或过旧（D74）。
此前只有仪表盘，没有任何告警规则；地址库只在启动时检查，运行中变旧看不到；磁盘没有指标。

| # | 内容 |
|---|---|
| 17zu-1 | 地址库的仪表 `jabiz.geoip.ranges` / `jabiz.geoip.stale`（与启动检查 `GEOIP` 同一判断，运行中也更新；没有配置地址库不登记）；磁盘指标 `disk.free` / `disk.total` 的缺省测量范围加上上传文件的目录（`JabizDefaultProperties`）。13 §2 随之更新 |
| 17zu-2 | `docker/grafana/alerting/jabiz-alerts.yaml`：16 条平台规则（健康、启动检查、流程错误、准入、事件、任务、入站、外部调用与作业、刷新补发与吊销、地址库、磁盘）、联系点 `jabiz-oncall`（邮件）与路由；部署相关的值为占位符，由 `render.sh` 在容器启动时以环境变量填入（Grafana 不展开规则查询中的变量），缺失或含非法字符即启动失败。`docker-compose.yml` 的 `lgtm` 给出缺省值；13 §7 |
| 17zu-3 | 试发 `tools/ops/alert-fire-test.sh`：`rules`（全部求值无误）、`notify`（经联系点投递，未送达即失败）、`fire`（推送满足各条规则的假数据并等到 pending/firing）、`disk <目录>`（真的把文件系统填到阈值以上，告警后删除） |
| 17zu-4 | 测试：`ClientCountriesTest.gaugesShowTheRangesAndWhetherTheDatabaseIsStale`、`ObservabilityIT.diskSpaceIsMeasuredForTheWorkingDirectoryAndTheUploadedFiles`、`tools/test/alert-render.test.sh`（CI，9 项）。对真实的 `grafana/otel-lgtm:0.34.0` 与打包的应用核对：指标名与标签一致；16 条规则全部求值无误；`fire` 使可伪造的 15 条全部进入 pending/firing；`notify` 的邮件送到本地的 SMTP 接收器；`disk` 把 200 MB 的文件系统填到 96 % 后告警、删除临时文件。核对中发现并改正：`min(...) == 0` 的值本身是 0，阈值表达式永不成立（改为 `count(... == 0)`） |

**验收**：上线清单中平台的告警都有规则与处理说明；每条规则都可以在测试环境试发（`jabiz-metrics-absent` 以停掉应用试）；值的修改只在部署配置中。

**17zu 状态**：✅ 已合并（#497）。

### 17zv 恢复核对与演练（2026-11-07，QuizBuks 首次上线的上线准备 B）

**缘由**：上线清单要求恢复演练做过一次并记录 RTO 与 RPO；`operations.md` §2.4 的核对全是手工的（登录、二次验证、`INTEGRITY_VERIFY`、抽查文件），
不同的人做出不同的结果，也查不出"文件卷与库不是同一时刻"或"带去的 MFA 密钥不对"这类只在真正恢复时才发现的问题。备份工具尚未选定，恢复本身由工具完成。

| # | 内容 |
|---|---|
| 17zv-1 | 核对模式 `jabiz.ops.verify-restore.enabled`：`RestoreVerificationProperties` 以最高优先级关掉邮件、推送、定时任务、事件投递与外部作业，只在回环地址的空闲端口上服务；`RestoreVerifier` 核对最后的操作与目标时刻（恢复点）、`INTEGRITY_VERIFY`、全部 TOTP 密钥能否以配置的密钥解开、文件存储与 `sys_file` 一致，以及应用声明的模板（返回 0 行即通过）；`RestoreVerificationRunner` 写日志与 JSON 报告后以退出码停止。13 §8 |
| 17zv-2 | 演练脚本 `tools/ops/restore-drill.sh`：可选地执行并计时备份工具的恢复命令，以镜像或 jar 在核对模式下启动一次，写出演练记录（T、RTO、恢复点、各项结果） |
| 17zv-3 | 测试：`RestoreVerificationIT`（3 例）、`RestoreVerificationPropertiesTest`（2 例）。对真实的库演练：源应用开二次验证并上传文件，以 `pg_dump` 复制为"恢复"，演练通过；换一把 MFA 密钥则失败。演练中发现并改正：核对自己的 `INTEGRITY_VERIFY` 记下的操作晚于 T，使恢复被判为越过 T（改为最先核对并排除核对自己的操作；修改前新测试失败） |

**验收**：一条命令完成恢复后的全部平台核对并写出带 RTO 与恢复点的记录；带错密钥、文件不全、恢复越过 T 都被报告；核对期间不发邮件、不跑任务、不投递事件。
密钥轮换的演练在 C（D78）合并后加入同一脚本。

**17zv 状态**：✅ 已合并（#498）。

### 17zy `APPROVAL_SCOPE_MOVE` 的单次上限改为配置（2026-11-07，QuizBuks 首次上线 S2 的改派）

**缘由**：单次上限是包内常量 `MAX_ITEMS = 500`，应用的改派流程分批时只能自己再写一遍 500。

| # | 内容 |
|---|---|
| 17zy-1 | 配置 `jabiz.approval.scope-move.max-items`（缺省 500，1–10 000）；公开的 Bean `ApprovalScopeMoveSettings`（`maxItems()`，启动检查 `APPROVAL`）；常量 `ApprovalScopeMove.DEFAULT_MAX_ITEMS`、`MAX_LIMIT`；输入的 `@Size` 声明硬上限，步骤按配置检查，超过即与 `@Size` 同样的 400 违规（字段 `requests` / `taskSourceKeys`），在读取之前。D76 修订、18 §3.8 |
| 17zy-2 | 测试：`ApprovalScopeMoveSettingsTest`（缺省、范围、越界的启动检查）、`ApprovalScopeMoveLimitIT`（上限 2：3 个案件与 3 个来源键各被 400 拒绝，2 个照常通过）；`ApprovalScopeMoveIT` 照旧通过 |

**验收**：应用引用 `ApprovalScopeMoveSettings.maxItems()` 而不写 500；上限可配置且越界即启动失败。

**17zy 状态**：✅ 已合并（#502）。

### 17zw 密钥轮换（D78，2026-11-07，QuizBuks 首次上线的上线准备 C）

**缘由**：四把密钥都只接受一把，换 MFA、SEAL 密钥就会丢失（解不开）数据，换 JWT 密钥全员登出、旧邮件的退订链接失效，换封存密钥旧块报 `OTHER_KEY`。
需求方决定上线前就要能轮换（正式使用后不能出事时手忙脚乱）。

| # | 内容 |
|---|---|
| 17zw-1 | 旧密钥并存：`JABIZ_JWT_SECRET_PREVIOUS`、`JABIZ_MFA_KEY_PREVIOUS`、`JABIZ_SEAL_KEY_PREVIOUS`、`JABIZ_INTEGRITY_KEY_PREVIOUS`（`PreviousKeys`）；`JwtService` 依次验签；`MfaSecretCipher`、`SealedSecrets` 按存储值的密钥标识选密钥（`keyIdOf`、`storedPrefix`）；`IntegrityKeys` 与 `SealChain.check` 按块的 `key_id` 选密钥，抹除的证据同样 |
| 17zw-2 | 重新加密：`KEY_ROTATION_REKEY`（`internal()`）与任务 `jabiz.key-rotation`（每 10 分钟，可补跑）：按前缀找出旧密钥下的 TOTP 密钥与声明的密封值，经普通写入路径以当前密钥重新存储，解不开的原样保留并计数 |
| 17zw-3 | 应用的声明 `SealedFields` / `SealedField`（core）；平台声明 `SecIdentityToken.sealedToken`；启动检查 `KEYS`（声明有误为错误，轮换进行中为警告）；示范应用补上 `JABIZ_SEAL_KEY` 的映射 |
| 17zw-4 | 恢复核对加 `sealed-secrets` 与 `jabiz.ops.verify-restore.rekey`；`restore-drill.sh` 的 `DRILL_ROTATE=true`（新密钥 + 旧密钥重新加密到底，再以新密钥单独核对）；手册 `docs/guide/key-rotation.md`（定期轮换、泄露时、应用要做的事）；D78；13 §8、CLAUDE.md |
| 17zw-6 | 全员重新绑定二次验证（需求方选定的 A）：`SEC_MFA_REENROLL_ALL_REQUEST` / `_APPROVE`（另一位管理员，24 小时内），任务收回批准之前确认的二次验证（`reenroll_required`）并结束会话，各登录途径共用的第二步要求重新设定；旧 JWT 密钥保留期 `jabiz.security.jwt.previous-retention`（缺省 365 天，`sec_key_first_seen`）；迁移 `V65`；B（改写历史密文）记入 D78 的"不做" |
| 17zw-5 | 测试：`SealedSecretsTest` / `MfaSecretCipherTest`（旧密钥下的值能解开、新值用当前密钥、撤下后解不开、上下文仍绑定）、`SealChainTest`（旧密钥签的块以它校验，不让未签的块通过；密钥环）、`JwtServiceTest`（旧密钥签的访问令牌与退订链接在保留期间有效）、`KeyRotationIT`（旧密钥下的二次验证照常登录；重新加密 1 个 TOTP 密钥与 1 个密封值、上下文不符的 1 个原样保留；之后照常登录、再次运行什么也不剩；经写入路径产生新版本）、`RestoreVerificationIT`（`sealed-secrets`）、`MfaReenrollmentIT`（申请人不能批准、只批准一次、过期；收回后会话结束、旧代码不能登录、登录要求重新设定、新设定的不再收回）、`JwtServiceTest`（过了保留期即拒绝）。真实演练见 PR |

**验收**：四把密钥都能在不停机、不丢数据的情况下更换；重新加密完成后撤下 MFA、SEAL 的旧密钥，一切照常；演练脚本在恢复出的副本上演练过一次轮换。

**17zw 状态**：✅ 已合并（#500）。

### 17zx 平台运维要点与上线前的设置检查（2026-11-07，QuizBuks 首次上线的上线准备 D/E）

**缘由**：今天加入的功能（D72–D78）各有设置、指标与处理办法，散在设计文档中；上线清单"安全"一节的各项（测试开关、密钥、代理、环境横条）全靠人眼核对。

| # | 内容 |
|---|---|
| 17zx-1 | `docs/guide/platform-operations.md`：上线前检查、告警与试发、恢复演练、密钥轮换的入口，以及刷新补发、地址库、链接图片、手动补跑、限流、受控变更的值、邮件文字与信纸、恢复核对、密钥轮换各自的设置、观测与处理 |
| 17zx-2 | `tools/ops/env-check.sh`：只读检查正式环境的设置文件（密钥齐全、互不相同、不是测试密钥；不含 dev；首个管理员的变量已删；二次验证没关；可信代理与环境标志；告警的收件人与 SMTP），只打印变量名；应用以规则文件加自己的检查 |
| 17zx-3 | 测试：`tools/test/env-check.test.sh`（CI，12 项：正确的设置通过；同一密钥用两次、测试密钥、过短、dev、首个管理员、关掉二次验证、测试横条、占位的收件人各被拒；轮换中只是警告；应用规则；任何输出中都没有值） |

**验收**：运维只看一页就知道平台各功能怎么设、看什么、出了事怎么办；上线前一条命令核对设置，不泄露值。

**17zx 状态**：✅ 已合并（#501）。

### 17zz 准入门：交出许可时恰逢取消，许可丢失（2026-11-07，#500 CI 中 `AdmissionGateStressTest` 的一次失败）

**缘由**：#500 的 CI 中 `AdmissionGateStressTest` 失败一次（结束后仍有 1 个许可未归还），本地 15 次未复现。查明是代码的竞态，不是测试的问题：
在调度器上交出许可（`sink.success`）的同时调用方取消时，Reactor 的 `MonoCreate` 若在自己的两次检查之间遇到取消（先读到"未取消"，再读到取消已把状态置为终止），
把值交给 `onNextDropped`（缺省只记调试日志）而不是 `onDiscard`；门依赖的 `doOnDiscard(Permit::release)` 不会执行，取消一侧又因"已交出"而不归还，许可就此丢失。
上线后的后果：热门锁的一个键（或全门）少一个并发名额，直到重启；多次后该键永远排队超时（503 `PROCESS_BUSY`）。

| # | 内容 |
|---|---|
| 17zz-1 | `AdmissionGate`：许可到达订阅者时（`doOnNext`）记为已收到；交出的一侧在 `success` 返回后、取消的一侧在 `onCancel` 中，各在等待者自己的锁下记下自己一侧并查看另一侧，后到的一方见到"已交出、已取消、未收到"即归还（`Permit.release` 幂等，两边都归还也只算一次）。保留 `doOnDiscard`（值暂存在 sink 中、尚无请求时被取消） |
| 17zz-2 | 测试：`AdmissionHandOverRaceTest`（并发上限 1，持有者归还与等待者取消在屏障后同时发生，2 万轮，每轮断言全部许可归还）；修改前在第 125、581 轮失败，修改后 2 万轮全部通过（重复 4 次）。`AdmissionGateTest`、`AdmissionGatePropertyTest`、`AdmissionGateStressTest`、`ProcessAdmissionIT`、`ProcessAdmissionControlIT`、`CommerceAdmissionIT`、`PasswordHashingLimitIT` 照旧通过 |

**验收**：交出与取消同时发生时许可不丢失（复现测试修改前失败、修改后通过）。

**17zz 状态**：✅ 已合并（#506）。

### 17zz2 公开计数器：以引用为主键的普通表，键按 uuid 绑定（2026-11-07，S3 报告）

**缘由**：计数器的键是普通表的主键、而该主键是对只追加实体的引用时（QuizBuks 的 `QbPublicationCard.publicationId`，列 `uuid`），`QueryCompiler` 对主键只按本实体规整（普通表的标识是文本），键以文本绑定到 `uuid` 列：`POST /api/public/counters/…` 答 500（`operator does not exist: uuid = character varying`）。

| # | 内容 |
|---|---|
| 17zz2-1 | `QueryCompiler.coerce`：主键同时是引用时，再按被引用实体规整（只追加实体即 `UUID`），与其他引用字段一致；非法的值照旧是 `INVALID_VALUE`（计数器把它当作不可见的键）。同样修正了数据视图按这类主键筛选、读取时的绑定 |
| 17zz2-2 | 测试：`PublicCounterReferenceKeyIT`（测试迁移 `V1016__it_product_card.sql`：以商品编号为主键的普通表与公开视图、计数器；修改前 500，修改后两次浏览计 2、不存在的键不计）；`TemporalQueryCompilerTest` 新例（按 `UUID` 绑定、非法值拒绝、不认识被引用实体时照旧）。`PublicCounterIT`、`PublicAccessIT`、`DatasetEntityManagerIT`、`EntryScopeIT` 与 core 全部照旧通过 |

**验收**：以引用为主键的普通表上的计数器正常计数（复现测试修改前失败、修改后通过）。

**17zz2 状态**：✅ 已合并（#510）。

### 17zzz 未声明的密封字段：轮换中按密文前缀找出（D78 第 8 条，2026-11-07，总控提出）

**缘由**：重新加密只处理 `SealedFields` 声明的字段；应用经 `SealSecret` 写进、却没有声明的字段，撤下旧 `JABIZ_SEAL_KEY` 后就解不开，而 `KEYS` 只检查已有的声明，不会发现。

| # | 内容 |
|---|---|
| 17zzz-1 | `RetiredSealScan`：配置着旧密封密钥时，对每个有数据视图的实体一条语句（经存储引擎，参数绑定，表名列名取自元数据），按 `count(*) FILTER (WHERE 列 LIKE ANY(:旧密钥前缀))` 统计每个文本字段（列确实是文本类型：`MetaModelConsistencyChecker.textColumns`，按表缓存；声明的字段除外）；不受数据视图范围限制，时态实体只看各实例当前的版本；只返回计数。仪表 `jabiz.keys.undeclared-sealed` |
| 17zzz-2 | 启动检查 `KEYS`：每个这样的字段一条——`platformCheck` 中为错误，应用启动时为警告（轮换中途重启不停服）；告警 `jabiz-keys-undeclared-sealed`（`severity: page`，13 §7） |
| 17zzz-3 | 任务 `jabiz.key-rotation`：新的最后一步 `CheckUndeclaredSealed`。本次没有可重新加密或收回的东西而仍有这样的值时运行失败（422 `KEY_ROTATION_UNDECLARED_SEALED`，三种语言），有工作时照常提交；输出新增 `undeclaredSealed` 与 `retiredKeysRemovable`（旧 MFA 与密封密钥下什么都不剩时为真，日志写明可以撤下）。恢复演练的 `key-rotation` 项同样以此为不通过 |
| 17zzz-4 | 文档：D78 第 8 条（第 4 条改为"任务报告可以撤下之后"）、`docs/guide/key-rotation.md`、13 §7 与仪表表、CLAUDE.md |
| 17zzz-5 | 测试：`KeyRotationUndeclaredIT`（未声明的仓库名中有一个旧密钥密文、另一个以 `s1:` 开头的普通文本不算：扫描找到 1 个、仪表为 1、`KEYS` 启动时为警告而严格时为错误、任务失败并给出错误码；值换掉后任务报告可以撤下、仪表为 0；一开始什么都没有时也报告可以撤下）；`KeyRotationIT` 补断言（打不开的值仍在时不报告可以撤下） |

**验收**：未声明字段里有旧密钥下的密封值时，`platformCheck` 报错、启动时警告并告警、任务不报告可以撤下（没有其他工作时失败）；清零后任务报告可以撤下。

**17zzz 状态**：✅ 已合并（#509）。

### 17zz3 备份工具的平台部分：pgBackRest 恢复演练与只检查规则的设置文件（2026-11-07，QuizBuks 备份）

**缘由**：需求方定了 pgBackRest + Cloudflare R2 的备份（应用分支 `deploy/quizbuks/backup`）。平台的演练脚本只接受手写的恢复命令；在测试环境演练时发现，恢复出的副本继承了 `archive_mode=on`，会把自己的 WAL 推进生产的仓库（演练中只因数据目录不同而失败；容器中目录相同，就会推进去）。备份的设置文件不是应用的设置，`env-check` 却总套平台的规则。

| # | 内容 |
|---|---|
| 17zz3-1 | `tools/ops/restore-drill.sh`：`DRILL_PGBACKREST`（运行方式）、`DRILL_PGBACKREST_PG_PATH`（新的空数据目录）、`_STANZA`（缺省 `main`）、`_REPO`（缺省 1），脚本组成 `restore --type=time --target=T --target-action=promote --archive-mode=off` 并计时；手写的 pgBackRest 恢复命令缺 `--archive-mode=off` 即拒绝；`DRILL_RESTORE_ONLY=true` 只恢复并写记录。13 §8 |
| 17zz3-2 | `tools/ops/env-check.sh --app-only <文件> <规则>`：只按规则文件检查；新规则 `warn-unset`、`min-length`、`different`。`docs/guide/platform-operations.md` §1 |
| 17zz3-3 | 测试：`tools/test/restore-drill.test.sh`（以替身记下参数：时间目标、提升、不归档、仓库与 stanza；拒绝的设置），`tools/test/env-check.test.sh` 新例；CI 的 `app-paths` 作业运行前者。以真实的 pgBackRest 2.50 对 S3 替身（moto）演练：全量、差异、两个仓库的 WAL、恢复到 T（数据正确，副本不归档），`restore-drill.sh` 的只恢复模式实测 |

**验收**：演练脚本以 pgBackRest 恢复到 T 且副本绝不归档；备份的设置文件可以只按应用的规则检查。

**17zz3 状态**：✅ 已合并（#512）。

### 17zz4 密钥轮换任务按数据视图的提交上限分批（D78 第 9 条，2026-11-07，S3 报告）

**缘由**：任务一次最多处理 `jabiz.key-rotation.batch-size`（缺省 500）个值，而同一实体的改动一起提交，超过其数据视图的 `maxWriteBatchSize`（缺省 100）即整次运行失败（`BATCH_TOO_LARGE`："Batch size [101] exceeds dataset limit [100]"），轮换永远完不成；启动检查没有发现。

| # | 内容 |
|---|---|
| 17zz4-1 | `FindRetiredValues.writeLimit(实体)` = `min(batch-size, maxWriteBatchSize)`；每次运行按实体记剩余额度（`TakeBackSecondFactors` 与重新加密共用 `SecUserMfa` 的额度），装满即 `more=true`。`KEYS`：声明的密封字段所在数据视图的上限小于 10 时警告 |
| 17zz4-1b | 一行一条更新（S3 报告）：`StoreUnderCurrentKey` 把同一行的各个密封字段合成一条按版本的更新；此前每个字段各一条、都用读到的版本，同一行两个密封字段时第二条 409（"expected version [1], stored version [2]"），整批回滚，恢复演练的 `DRILL_ROTATE` 同样失败。收回二次验证与重新加密同一行时只写收回那一条（原已如此） |
| 17zz4-2 | 测试：`KeyRotationBatchIT`（另加一例：测试迁移 `V1017__it_sealed_pair.sql`，一行两个密封字段，修改前 409，修改后一次运行两者都重新密封、行版本只加 1）（101 个旧密钥下的仓库名：修改前整次运行失败；修改后第一次存 100 个、`more=true`，第二次存最后 1 个，第三次报告可以撤下；上限为 2 的数据视图得到警告，100 的不报）。`KeyRotationIT`、`KeyRotationUndeclaredIT`、`MfaReenrollmentIT`、`RestoreVerificationIT` 照旧通过 |

**验收**：数据视图的提交上限小于任务批量时，轮换照常分几次完成（复现测试修改前失败、修改后通过）。

**17zz4 状态**：✅ 已合并（#514）。

### 17zz6 依赖的已知漏洞：Spring Boot 4.0.9、SCRAM 3.4、前端工具链（2026-11-07，QuizBuks 首次上线 checklist"安全"）

**缘由**：上线清单要求评估依赖与镜像的已知漏洞。以 GitHub Advisory Database（已审核的条目）对照 `:app` 的运行时依赖，以 `pnpm audit` 对照前端与示范门户：
- 后端：Jackson 2.21.5 / 3.1.5 有解析请求正文时的拒绝服务与类型校验绕过（GHSA-7hhh-6rmp-j9qf、GHSA-p6pp-m3f8-5c89、GHSA-cxp5-3px4-pw24、GHSA-q4xh-88c3-wmh7、GHSA-wv8q-qhhj-9h54 等，高）；
  两个 PostgreSQL 驱动仍用 SCRAM 3.2（GHSA-p9jg-fcr6-3mhf，通道绑定被静默降级，高）。
- 前端：都在构建与测试工具中（Vite 开发服务器、Vitest、jsdom 带的 undici、eslint 插件带的 zod、Tailwind 带的 source-map-js），不进打包结果。

| # | 内容 |
|---|---|
| 17zz6-1 | Spring Boot 4.0.8 → 4.0.9（`build-logic` 的插件版本，唯一固定处）：随 BOM Jackson 3.1.7 / 2.21.7、PgJDBC 42.7.14、r2dbc-postgresql 1.1.3 |
| 17zz6-2 | `runtime` 以依赖约束把 `com.ongres.scram:scram-client` / `scram-common` 定为 3.4（驱动仍要 3.2；BOM 的驱动要 3.3 及以上时删去） |
| 17zz6-2b | Reactor Netty 1.3.7 → 1.3.8（随 BOM）自己在排空流水线请求后继续读连接：`PipelinedReadResumerTest` 中两个"没有它就停读"的探针因此失败（16c-2 设的触发条件）。两例改为断言 Reactor Netty 自己继续读；`PipelinedReadResumer` 暂留（读两次即一次，现在不改变行为），是否删去待确认 |
| 17zz6-3 | 前端与示范门户：Vite 8.3.5、Vitest 5.0.5、jsdom 30.1.3（undici 8.12.3），锁文件中 zod 4.6.7、source-map-js 1.2.2；只选发布满两周的版本（`--config.minimum-release-age=20160`）；门户的版本与平台一致（`app:check`） |

**不处理（说明）**：
- OpenTelemetry API 1.55.0（GHSA-ccrj-gw8r-854m、GHSA-rcgg-9c38-7xpx，中）：解析请求头 `tracestate` / `baggage` 的耗费随头的长度增长，请求头总长受 `server.max-http-request-header-size`（缺省 8 KB）限制；随 Spring Boot 的 BOM 升级，不单独越过 BOM。
- eslint 带的 minimatch 10（GHSA-g3hv-75wg-m249，中）：只在 lint 时匹配仓库内的路径模式，eslint 自己的版本范围不允许 11。

**验收**：`./gradlew check` 与前端 `pnpm lint && pnpm typecheck && pnpm test && pnpm build`、`app:check`、`ext:check` 通过；对照结果中高与严重的条目为零。

**17zz6 状态**：✅ 已合并（#523）。

### 17zz7 删去 `PipelinedReadResumer`（2026-11-08，总控决定）

**缘由**：Reactor Netty 1.3.8（17zz6 随 Spring Boot 4.0.9）在排空流水线请求后自己继续读连接，16c-2 为 1.3.1–1.3.7 加的绕过不再需要（17zz6 中探针已改为断言这一点）。
它是平台内部的绕过、不是用户可感知的功能，由总控决定删去（2026-11-08）。

| # | 内容 |
|---|---|
| 17zz7-1 | 删去 `PipelinedReadResumer`（`NettyServerCustomizer`）及其单元测试（装入管线、交换结束后补读） |
| 17zz7-2 | 回归测试 `PipelinedReadingTest`：对不加任何处理器的 Reactor Netty 服务器，流水线请求立即答复后（含只带部分正文的 `POST`），同一连接上的下一个请求照常得到答复（各 20 个连接）；应用层的 `PipelinedRequestsIT`（Service Worker 守卫的 404 排在健康检查之后）照旧 |

**验收**：`./gradlew check` 通过；以上两个回归测试通过。

**17zz7 状态**：✅ 已合并（#524）。

### 17zz8 迁移的顺序检查（2026-11-08，总控排入）

**缘由**：`1.3/quizbuks` 上一个 PR 的 V80 在另一个 PR 的 V81 之后合入，Flyway 拒绝更旧的待应用版本，staging 部署两次失败并回滚。平台分支的序列（`db/jabiz`、示范应用）同样可能并行撞号或乱序。

| # | 内容 |
|---|---|
| 17zz8-1 | `tools/check-migration-order.sh <base> <head> [<序列>…]`：PR 新增或改名的 `V<n>__*.sql`（`git diff base...head`）必须大于 `<base>` 最新提交上同一序列的最大号，同一序列不重号；失败时写明"基线已到 V<m>，请改为 V<m+1>"。序列是目录的正则；缺省为平台的三条（`db/jabiz`、示范应用的 `db/migration` 与测试迁移 `db/testmigration`） |
| 17zz8-2 | `ci.yml` 作业 `migration-order`（PR 时，草稿也跑）：平台序列加应用分支 `.jabiz-migration-sequences` 中的序列 |
| 17zz8-3 | 离线测试 `tools/test/check-migration-order.test.sh`（14 例：落后、在后、三条序列各自独立、改名、重号、目标分支在 PR 之后前进、序列外的测试夹具、应用序列中基线 V81 而 PR 为 V80）；`docs/guide/version-lines.md`"迁移的顺序"（合并带迁移的 PR 之前再看一次基线） |

**验收**：重放 `1.3/quizbuks` 的 #505（以合入时的基线）报"基线已到 V81，请改为 V82"；重放平台的 #491（V63，基线 V62）通过；当前 `1.3/platform` 通过。

**17zz8 状态**：✅ 已合并（#530）。

### 17zz9 试发应用自己的告警规则（2026-11-08，总控排入）

**缘由**：告警的试发只经 `tools/ops/alert-fire-test.sh`（13 §7），但它只认平台的文件夹 `jabiz` 与平台规则的假数据，应用自己的规则（QuizBuks 的每日核对差异、Stripe、AI 暂停等）无法试发；
另外 17zzz 加的 `jabiz-keys-undeclared-sealed` 没有假数据，不带参数的 `fire` 在它那里中止。

| # | 内容 |
|---|---|
| 17zz9-1 | `ALERT_FOLDERS`（空格分隔，缺省 `jabiz`）：`rules` 与 `fire` 覆盖的文件夹（应用的文件以文件名为文件夹）；`ALERT_FAKES`：应用的假数据文件，每行 `<uid> timer <指标> <次数> [键=值…]`、`<uid> gauge <指标> <单位或 -> <值> [键=值…]`、`<uid> log <消息…>` 或 `<uid> skip <原因…>`（不能伪造，打印原因）；同一规则可有几行 |
| 17zz9-2 | `jabiz-keys-undeclared-sealed` 的假数据（仪表 `jabiz.keys.undeclared-sealed` = 1） |
| 17zz9-3 | 离线测试 `tools/test/alert-fire.test.sh`（CI，15 项，假的 `curl`）：缺省与 `ALERT_FOLDERS` 的文件夹；不带参数的 `fire` 对平台的每条规则都有假数据（`jabiz-metrics-absent` 除外，规则清单取自 `jabiz-alerts.yaml`，以后新加规则而忘了假数据即失败）；应用规则的四种行、一条规则多行、跳过、缺文件、未知的规则与种类、不反应的规则 |

**验收**：CI 绿；`13-observability-ops.md` §7"试发"写明应用规则的做法。

**17zz9 状态**：✅ 已合并（#534）。

### 17zz10 构建镜像时 Gradle 发行包的下载（2026-11-08，总控排入）

**缘由**：QuizBuks 的 CI 构建镜像时，wrapper 下载 `gradle-9.1.0-bin.zip` 连续两次在 10 秒处 SSL 读取超时（#539 的 run 42464310109），一次服务器变慢就让 CI 失败。
两个 Dockerfile 的 BuildKit 缓存挂载（`/root/.gradle`）在 CI 的一次性构建器之间不保留，每次构建都重新下载发行包；层缓存（`cache-from: type=gha`）则会保留。

| # | 内容 |
|---|---|
| 17zz10-1 | `gradle-wrapper.properties` 的 `networkTimeout` 10 s → 60 s |
| 17zz10-2 | 平台的 `Dockerfile`：`GRADLE_USER_HOME=/opt/gradle-home`；先只复制 `gradlew` 与 `gradle/wrapper`，在单独的一层中 `./gradlew --version` 下载发行包（失败后等 15、30、60、120 秒再试，共 5 次，约 4 分钟：services.gradle.org 转到 GitHub 的发行下载，后者曾连续几分钟答 504），这一层只随 wrapper 的文件失效，有层缓存的构建不再下载；缓存挂载只留依赖（`/opt/gradle-home/caches`）。应用的 Dockerfile 照此（QuizBuks 在同步时改） |

**验收**：CI 绿；镜像照常构建（compose 作业）。

**17zz10 状态**：✅ 已合并（#542）。

### 17zz12 应用的整套后端测试的时限（2026-11-08，总控排入）

**缘由**：`ci.yml` 的 `build-application`（应用分支的整套后端测试，QuizBuks 约 300 个测试类，多数是连接 PostgreSQL 的集成测试）时限 45 分钟；
QuizBuks 的 #545、#546、#547 用了 43.5–45 分钟，#545 到点被取消。

| # | 内容 |
|---|---|
| 17zz12-1 | `build-application` 的 `timeout-minutes` 45 → 75，先止血；把测试分片并行、压到 30 分钟内另作评估（结论报总控，先不做） |

**验收**：CI 绿；同步到 `1.3/quizbuks` 后 QuizBuks 的拉取请求不再到点取消。

**17zz12 状态**：✅ 已合并（#548）。

### 17zz11 登录与注册守卫读业务参数（2026-11-08，总控排入；决策 D79）

**缘由**：QuizBuks 的守卫（F-S2c2）要读受控的业务参数（如 `qb.tree.gate.sponsor-apply-node`），而守卫的数据此前只经 `loads()`（按用户编号读的行，D36、D66）。
需求方 2026-11-08 确认 D79（补充 D36 实现说明第 1 条与 D66 第 1 条，不取代）。设计 10 §15.17。

| # | 内容 |
|---|---|
| 17zz11-1 | core：`GuardParam.required/optional(键)`；`SignInGuard` / `SignUpGuard` 的缺省方法 `params()`；`SignInAttempt` / `SignUpAttempt` 加 `params()`（`ParamValues`），保留原有的构造器 |
| 17zz11-2 | runtime：`GuardParams` 按尝试的时间以系统身份一次读出全部守卫的参数（键取并集，必须有值优先），在预读之后读（同一事务、不并发）；必须有值的键没有值或读取失败即拒绝、不问守卫；不声明即不读 |
| 17zz11-3 | 启动检查（`SECURITY`）：键的格式（错误）、同一个键必须有值与可以未设置并存（警告）、`params()` 抛异常（错误） |
| 17zz11-4 | 示范：`app` 的 `PortalSignUpSwitch`（参数 `commerce.portal.sign-up-closed`，bool、可以未设置；原因 `commerce.sign-up-closed`，三语） |
| 17zz11-5 | 测试：`GuardParamTest`、`GuardParamsTest`、`SignUpGuardIT` 的示范开关（排定的关闭到时生效；匿名注册、登录后加入门户都被拒；其他入口不受影响） |

**验收**：CI 绿；同步到 `1.3/quizbuks` 后 S2 的守卫可用 `params()`。

**17zz11 状态**：✅ 已合并（#549）。

### 17zz15 守卫的预读：按参数值的条件与不按用户的读取（2026-11-08，总控排入；决策 D80）

**缘由**：QuizBuks 申请成为发起方的门槛（F-S2c2）要读参数所指的节点行（与用户无关）与本人在该节点上的点亮、撤销记录；预读此前只能读本人的全部行（至多 100 行）。
需求方 2026-11-08 确认 D80（补充 D36 实现说明第 1 条与 D66 第 1 条并扩展 D79，不取代）。设计 10 §15.18。

| # | 内容 |
|---|---|
| 17zz15-1 | core：`SignInLoad` 加条件（`whereParam(字段, 参数键[, 取值函数])`）、`SignInLoad.global(名, 数据视图)`、`paramKeys()`；三个参数的构造器与 `of` 不变 |
| 17zz15-2 | runtime：`SignInGuards` / `SignUpGuards` 先读参数再预读；条件值来自参数（经取值函数），缺值或为 null 即该项预读为空、不查库；函数抛异常即拒绝；global 预读在注册时也读 |
| 17zz15-3 | 启动检查（`SECURITY`）：条件字段不存在、参数键未在本守卫的 `params()` 中声明、global 没有条件（错误）；同名预读按形状比较（不比较取值函数）；`GuardLoadIndexCheck`：比较的列都不是索引首列（警告） |
| 17zz15-4 | 示范：`PortalSignUpSwitch` 的参数 `commerce.portal.launch-product`（SKU）与 global 预读 `launchProduct`，商品不存在或停售即 `commerce.launch-over`（三语） |
| 17zz15-5 | 测试：`SignInLoadTest`、`GuardParamsTest`、`GuardLoadChecksIT`、`SignUpGuardIT`、`PlatformCheckIT`（测试夹具的预读补上索引，`V1019`） |

**验收**：CI 绿；同步到 `1.3/quizbuks` 后 S2 的 F-S2c2（c2b）可按参数所指的节点预读。

**17zz15 状态**：✅ 已合并（#555）。

### 17zz13 应用的后端测试分片并行（2026-11-08，总控排入，采纳 17zz12 评估的方案 A）

**缘由**：QuizBuks 的整套后端测试在一台机器上 43–45 分钟（17zz12）。本地实测：297 个测试类，190 个 IT 类各起新的 Spring 上下文与 schema，测试一个接一个跑，
没有单个大类拖慢；分到几台机器上几乎按比例见效。

| # | 内容 |
|---|---|
| 17zz13-1 | `backend/build-logic` 的 `TestShards`：`-Pjabiz.test.shard=<i>/<n>` 只跑第 i 片的测试类（嵌套类随外层类）；按模块根目录的 `test-timings.txt`（`<类> <秒>`）由长到短分给当前最轻的一片（耗时超过 1 秒的类另加 5 秒，算上类之外的上下文启动），没列出的类按类名哈希；各片算出同一个分配。`backend/build.gradle.kts` 对所有测试任务生效 |
| 17zz13-2 | `tools/ci/test-timings.py`：由一次运行的 JUnit 结果写出 `test-timings.txt`（jqwik 容器的时长跨整个运行，改计其测试之和）；离线测试 `tools/test/test-timings.test.sh`（`app-paths` 作业） |
| 17zz13-3 | `ci.yml`：`build-application-shard` 三片（matrix，`fail-fast: false`）；第 1 片跑应用模块的 `check`（含 `platformCheck`、`spaCheck`），其余跑 `test`；报告的 artifact 按片命名；汇总作业 `build-application` 在全部分片成功时成功、分片被跳过时跳过，分支保护的必需检查名不变 |
| 17zz13-4 | 时限：各片暂留 75 分钟；分片稳定后改为 40 分钟（另一个 PR） |
| 17zz13-5 | （2026-12-07 补）`ci.yml`：每片无论成败都上传各类的 JUnit 结果（`test-results-shard-<i>`，只含 `TEST-*.xml`，留 7 天）：`test-timings.txt` 由一次绿的运行的三个 artifact 重新生成。缘由：QuizBuks 的时间表停在 11 月 12 日（387 / 537 个类），其余按类名分配，分片漂到 24–37 分钟并数次撞上 40 分钟时限；本机的用时是 CI 的 0.6–5.8 倍，不能用来分片，而 CI 此前只在失败时留下结果 |

**验收**：平台分支上 `build-application` 不运行，分片在应用分支上验证：QuizBuks 的同步 PR（带 `backend/quizbuks/test-timings.txt`）三片都绿、各约 15–20 分钟，汇总检查名为 `build-application`；
`TestShardsTest`（解析、读表、分配、每个类恰在一片、嵌套类）；本地 `:core:test` 分三片跑出的类与不分片完全相同。

**17zz13 状态**：✅ 已合并（#550）。

### 17zz14 大批写入的参数绑定（2026-11-08，F-S6 中发现）

**缘由**：
- QuizBuks 导入 100 题、三语的 Quiz 要 30 秒，不带翻译时 50 题 2 秒、100 题 8.5 秒、300 题 32 秒，接近平方增长；千题题库（F-S6）因此不可用。
- 原因：流程把插入缓存起来，以多行语句写出（每条至多 `WriteBatch.MAX_BINDS` = 30 000 个值）。`R2dbcStorageEngine` 把这些值逐个交给 `DatabaseClient` 的 `bind`；Spring 的执行规格每次 bind 都复制此前绑定的全部值，一条语句的绑定就是平方。
- 所有在一个事务里写很多行的流程都受影响，比如导入、复制、密钥轮换的大批。

| # | 内容 |
|---|---|
| 17zz14-1 | `R2dbcStorageEngine`：缓存的插入（`execute`）与带缓存写入的查询（`send`）把全部值放进一个 Map，以一次 `bindValues` 绑定；类型化的空值用 `Parameters.in(类型)`，即 `bindNull` 所用的同一个值。语句与语句数不变 |
| 17zz14-2 | 测试：`R2dbcStorageEngineStatementsTest`（按名称、按顺序一次绑定 5 000 个值）；`BulkWriteIT`（测试表 `it_bulk_row`，一个流程一次提交 3 000 行：修复后约 1.5 秒，修复前约 15 秒，断言 8 秒内） |

**验收**：CI 绿；`StatementBudgetIT` 不变；同步到 `1.3/quizbuks` 后，QuizBuks 导入 100 题三语约 1 秒，此前 30 秒（本地实测）。

**17zz14 状态**：✅ 已合并（#553）。

### 17zz16 应用测试分片的时限改为 40 分钟（2026-11-08，17zz13-4 的后续）

**缘由**：17zz13 的分片暂留 75 分钟，约定分片稳定后改为 40 分钟。QuizBuks 分片后的运行：#551 与 #557 三片各 13–18 分钟。

| # | 内容 |
|---|---|
| 17zz16-1 | `ci.yml` 的 `build-application-shard`：`timeout-minutes` 75 → 40（注释写明依据） |

**验收**：CI 绿（平台分支上分片不运行；下一个应用同步 PR 中三片在 40 分钟内完成）。

**17zz16 状态**：✅ 已合并（#560）。

### 17zz17 关闭时定时任务调度器不再报 TaskRejectedException（2026-11-09，S2 报告）

**缘由**：`:quizbuks:platformCheck` 结束（及任何上下文关闭）时，`JobScheduler.scheduleNext` 抛出两次 `TaskRejectedException`（"ExecutorService in shutdown state"），由 Spring 的 `TaskUtils$LoggingErrorHandler` 记为 ERROR。一个正在运行（或恰好触发）的任务结束后为自己安排下一次，而执行器已在 `stop()` 中关闭。结果不受影响，只有误导的错误日志。

| # | 内容 |
|---|---|
| 17zz17-1 | `JobScheduler`：`stop()` 一开始即置 `stopping`，`scheduleNext` 此后不再提交；与关闭竞争而被拒绝的提交在 `stopping` 时视为预期，正常运行中的拒绝照旧抛出。宽限期与 `runner.stop()` 的顺序不变 |
| 17zz17-2 | 测试：`JobSchedulerShutdownTest`（任务运行中关闭，断言无 ERROR 日志；修复前失败） |

**验收**：`:runtime:check`、`:app:test --tests '*Job*'` 绿；`:app:platformCheck` 输出无 `TaskRejectedException`。

**17zz17 状态**：✅ 已合并（#586）。

### 17zz18 账本：科目 + 第一维度的索引（2026-11-12，QuizBuks F-M5）

**缘由**：应用要在钱包锁内加总某科目对某个 `dimension_1` 取值的全部历史（经 SQL 模板，`WHERE accountId = ? AND dimension1 = ? GROUP BY direction`）。现有的两个单列索引各读整个科目或整个取值的分录。

| # | 内容 |
|---|---|
| 17zz18-1 | 迁移 `V66`：同名索引存在且 INVALID 时先在 `DO` 块中删去（普通 `DROP INDEX`；有效的从不删。锁表只有在没有会话还在建时才短暂：别的客户端会话（`backend_type = 'client backend'`；看不到类型的交给等锁时限）持有该表的 SHARE UPDATE EXCLUSIVE 锁即 `RAISE` 不排队，删除等锁至多占位符 `drop_lock_timeout`，缺省 `3s`，`PlatformScriptPlaceholders`），再 `CREATE INDEX ${concurrently} IF NOT EXISTS ledger_entry_version_account_dimension_1_idx ON ledger_entry_version (account_id, dimension_1) WHERE dimension_1 IS NOT NULL`（不带 `INCLUDE`：模板的时态外壳另按 `is_deleted`、`effect_start_time` 过滤，总要读表）。平台迁移中第一个并发建索引（决策 D81）：`V66__….sql.conf` 设 `executeInTransaction=false`；占位符 `concurrently` 由 `PlatformSchemaMigration` 缺省设为 `CONCURRENTLY`，并行迁移多个 schema 的测试设为空；平台脚本的 Flyway 用会话级咨询锁（`PlatformScriptPlaceholders.NON_TRANSACTIONAL_LOCK`，只作用于平台那一次运行，应用不需设置）。实测：默认的事务级锁在另一条连接上开着事务，建索引等它的 virtualxid、Flyway 等建索引，永远等下去。不加列、不改名，封存与只追加触发器不受影响 |
| 17zz18-2 | 平台迁移的锁等待时限 `jabiz.schema.migration.lock-timeout`（缺省 `0s` 不限；设了即以 Flyway 的 `initSql` 对平台迁移的连接 `SET lock_timeout`，接在应用的 `initSql` 之后） |
| 17zz18-3 | 启动检查 `SCHEMA`（`SchemaIndexChecks`）：默认连接池当前 schema 的 INVALID 索引一律为警告（从不阻止启动），按"可能正在建"（`pg_stat_progress_create_index` 或另一会话持有该表的 SHARE UPDATE EXCLUSIVE 锁）、`REINDEX CONCURRENTLY` 的临时索引、失败留下的三种说法；仪表 `jabiz.schema.invalid-indexes`（不计可能正在建的）与告警 `jabiz-schema-invalid-indexes`（`for: 15m`；13 §7，`alert-fire-test.sh` 的假数据） |
| 17zz18-4 | 已合并的迁移不改：撤回对已合并的 `V62` 的注释修改（其校验和不变），`tools/check-migration-order.sh` 拒绝修改、删除、改名基线已有的迁移与增改删其 `.sql.conf`（PR 自己的迁移照旧可改）；例外文件 `.jabiz-migration-exceptions` / `.jabiz-app-migration-exceptions`（每行 `<路径> <YYYY-MM-DD> <原因>`）只允许原样改名尚未上线的已合并迁移（`version-lines.md`） |
| 17zz18-5 | 测试：`LedgerAccountDimensionIndexIT`（索引有效、不带 INCLUDE；以平台发出的模板语句与其绑定值 EXPLAIN，计划读该索引）、`ConcurrentIndexMigrationTest`（同名 INVALID 索引被重建、有效的保留；别的会话仍在建时立即报错、repair 后完成；删除等锁超过 `drop_lock_timeout` 即失败；锁等待超时使 V66 记为失败 → 下次启动停在校验 → repair → 完成；`initSql` 的拼接）、`SchemaIndexChecksIT`（失败的并发建唯一索引 → 警告与仪表 1；持有表锁时为"可能正在建"、仪表 0；删去后为 0；应用自己的 Flyway 仍用事务级锁）、`check-migration-order.test.sh`、`alert-fire.test.sh` |
| 17zz18-6 | 文档：设计 11 §1.5、13 §2 与 §7、决策 D81（已确认，需求方 2026-11-12）、运维要点 §6（直连数据库、长事务、锁等待时限、大表时放宽启动探针或先单独迁移、repair）、`CLAUDE.md` 第 4 节 |

**验收**：`:runtime:check`、`:app:platformCheck` 绿；封存、`SealedColumnsHistory`、`StatementBudgetIT`、账本测试不变。

**17zz18 状态**：✅ 已合并（#631）。

### 17zz19 对话框缺省的高度上限（2026-11-12，QuizBuks e2e 中发现）

**缘由**：`@jabiz/ui` 的 `DialogContent` 没有高度上限，也不滚动：内容比屏幕高时，对话框（固定定位，背后的页面不滚动）末尾的确认按钮被挤出屏幕、无法到达。QuizBuks 的 e2e 中实际发生过，应用当时在 4 个对话框上临时加了类。

| # | 内容 |
|---|---|
| 17zz19-1 | `DialogContent` 与 `AlertDialogContent` 的缺省类加上 `max-h-[calc(100dvh-2rem)] overflow-y-auto`（`cn` 即 tailwind-merge：调用者的 `max-h-*`、`overflow-*` 替换缺省，`CommandDialog` 的 `overflow-hidden` 照旧）；Javadoc 写明固定页脚的做法 |
| 17zz19-2 | 核对现有对话框：平台前端与 `@jabiz/ui` 中没有自定义 `max-h` 或固定页脚的对话框（`FilePreview` 的图片 `max-h-[75vh]` 在框内，不冲突），示范应用（门户、扩展）不用 `Dialog` |
| 17zz19-3 | 测试：Vitest `dialog.test.tsx`（缺省类、调用者替换、警示对话框，`expectAccessible` 亮暗两种）；Playwright `e2e/dialog-height.spec.ts`（320×420 窗口，会话页"结束会话"对话框填 30 行原因：确认与取消按钮都能滚动到并完整在视口内，框不超出视口，axe 亮暗两种）。去掉修改时该测试失败（确认按钮不在视口内），恢复后通过 |
| 17zz19-4 | 文档：设计 12 §12 |

**验收**：前端 lint、typecheck、全部 Vitest 绿；e2e 全绿。

**17zz19 状态**：✅ 已合并（#639）。

### 17zz20 合并读取的代价从乘积改为和（2026-11-12，QuizBuks 替换题库时发现）

**缘由**：`QueryEntities.all`（几个互不依赖的查询一条语句，16p T5）生成 `FROM (VALUES (0), (1), …) k LEFT JOIN b0 ON k.jabiz_q = 0 LEFT JOIN b1 ON k.jabiz_q = 1 …`。条件只涉及外侧的编号，PostgreSQL 只能以嵌套循环逐对检验：结果是各查询之和，处理的却是乘积。QuizBuks 的题目、选项、译文三个查询合起来约 7,900 万行对、8.9 秒，超过 5 秒的查询时限。

| # | 内容 |
|---|---|
| 17zz20-1 | `R2dbcStorageEngine.executeQueries`：`LEFT JOIN LATERAL (… WHERE k.jabiz_q = i) bi ON true`，编号成为各读取内的一次性条件（One-Time Filter），每个读取只在自己那一行执行。列、类型、行号、排序与拆分不变，仍是一条语句（`StatementBudgetIT` 不变）。比较过的写法：`UNION ALL` 加标记不可行（其他读取的列只能是无类型的 NULL，多路合并时先解析为 text，遇 uuid 等报 "UNION types text and uuid cannot be matched"）；`FULL JOIN … ON false` 同样线性，但依赖优化器对常量假条件的特例 |
| 17zz20-2 | 测试 `CombinedReadCostIT`（先写，旧写法上失败）：300、1,200、3,000 行的三个读取合成一条，每个读取的行与单独读取相同；实际执行的语句以绑定的值 `EXPLAIN (ANALYZE)`，Memoize 开与关两种计划中，任何一步处理的行（返回的行 × 循环次数，加过滤掉的行）不超过读取行数之和的 20 倍。实测：旧写法 4,504,500，新写法 4,500 |
| 17zz20-3 | 文档：决策 D46 第 7 项后加一行带日期的说明（原文不改，规则不变）、设计 03 §3.1 |

**验收**：`:runtime:check`、`WriteCombiningIT`、`StatementBudgetIT`、`CombinedReadCostIT` 绿。

**17zz20 状态**：✅ 已合并（#648）。

### 17zz21 时态实体的连续删除先预读（2026-11-12，QuizBuks 替换题库时发现）

**缘由**：删除时态实体时，平台每行读一次它的版本、每种指向它的引用读两次（当前与以后生效的版本）、读一次法律保全，墓碑在下一行读同一张表之前逐行写出。没有引用的实体每行 3 条语句，1.9 万行约 39 秒（S3 实测）。

| # | 内容 |
|---|---|
| 17zz21-1 | `DatasetEntityManager` 把一次提交中连续删除同一时态实体的变更分为一段，第一个删除之前预读（`DeletePrefetch`，只在这一段的 Reactor 上下文中）：`TemporalStore.loadAll`（这些实例的版本，`= ANY`）、每种引用一条"当前"（逐行检查所用的计划，以 `unnest(:targets) JOIN LATERAL (… LIMIT 1)` 逐个目标探测，找到第一个引用者即止；引用者视图的当前切片不能带入条件时，一次读切片、只取被引用的目标）与一条"以后生效"（`TemporalStore.referrersLater`，同样逐个目标、带上限）、`DeletionGuard.holdsInForce`（法律保全，一次）。自引用要知道引用者是谁，每个目标至多读 `jabiz.storage.delete-prefetch.max-referrers`（缺省 100）个，超出即该行照旧查库。按 `jabiz.storage.delete-prefetch.chunk-size`（缺省 1000，上限 30000）分块。只读或只写一次的实体、没有数据视图或字段不能这样问的引用不预读 |
| 17zz21-2 | `TemporalWriter.delete` 先取预读的版本（每个实例取一次，同一实例再删一次时照旧查库）；引用检查与保全检查先问预读：自引用的引用者在同一段中先被删除时，该行照旧查库，所以结果与逐行时相同。删除照旧逐行经 `VersionAppender` 规划、检查、追加墓碑与审计 |
| 17zz21-3 | 应急开关 `jabiz.storage.write-batching.enabled=false`（以及 `WriteBatching.statementByStatement`）时不预读，与原来逐行相同 |
| 17zz21-4 | 语句数（`StatementBudgetIT`）：一次删 5 个没有引用的实例 7 条（开关关闭时 19 条）；被自身、另两个时态实体与一个普通实体引用的（`ItPrice`）14 条（54 条），在分块之内与行数无关。预读出错（如引用者的查询超时）会先于这一段中前面各行自己的错误报出，只在异常情况下可见 |
| 17zz21-5 | 测试 `TemporalDeleteBatchIT`（块大小 3、自引用上限 2；`TemporalDeleteBatchWithoutHeldWritesIT` 在开关关闭时再跑一遍）与测试夹具 `ItDeleteFixtures`（`ItTag`：时态、可预定、发布变更事件；`ItPriceMark`：普通实体；测试迁移 V1020）：版本按块读、墓碑一条语句写出、表上没有 UPDATE / DELETE；`ItNote`、`ItPrice`、`ItTag` 与逐行删除的版本（含生效时间）、操作项、审计（含前值）、事件逐项相同，事件确有，墓碑只有一个操作号且与操作项一致；拒绝与逐行时相同（同一行、同一违规、整批不写入）：被时态实体引用、被普通实体引用、自身与另一实体以后生效的版本中的引用、自引用（两种顺序，以及超过上限的引用者）、法律保全、同一实例在一段中出现两次、一段中间版本过期（409）、经带范围的视图越界（404）；一个目标被 50,000 行引用时 422 照旧，语句数有界，引用探测的执行计划中任何一步处理的行少于 100；同一提交中先插入、先更新再删除；封存与校验完好。去掉预读时语句数的断言失败 |
| 17zz21-6 | 实测（`TemporalDeleteTimingIT`，按需运行：`JABIZ_TEST_DELETE_TIMING=19000`；本机 PostgreSQL 16，190 次提交、每次 100 行）：19,000 行的删除，预读前 43.3 秒，预读后 7.4 秒 |
| 17zz21-7 | 文档：决策 D46 后加一行带日期的说明（不改变 D46 的规则）、设计 06 §3.1、`CLAUDE.md` 第 4 节"语句数" |

**验收**：`:runtime:check`、`TemporalDeleteBatchIT`、`StatementBudgetIT`、`WriteCombiningIT` 绿。

**17zz21 状态**：✅ 已合并（#650）。

### 17zz22 注销提示的预读：个数、合计与固定条件（2026-11-13，QuizBuks 发现）

**缘由**：应用以 `PersonalDataEraser.loads()` 为"申请注销前的提示"读数据，原来只能读"用户字段 = 本人"的整行，至多 100 行、超出即整个申请失败（`ErasureNotices`）。QuizBuks 的学者兑换券、发起方的发布与现金奖励都可能超过 100 行，这些人因此申请不了注销；而提示只需要个数（按状态）或合计。

| # | 内容 |
|---|---|
| 17zz22-1 | core `ErasureLoad`：读法 `ROWS`（`of`，照旧）、`COUNT`（`count`）、`SUM`（`sum(…, 字段)`）；`.where(字段, 值…)` 加固定条件（一个值为等于，几个为 `IN`，几个条件都要成立；值是代码中的常量）。原来的三参数构造与 `of` 不变 |
| 17zz22-2 | core `ErasureSubject`：加 `counts`、`sums`，以 `count(名)`（long）、`sum(名)`（BigDecimal）取用；名字没有声明或读法不对时抛错，不给 0；以 `rows(名)` 读个数或合计的预读也抛错（改成 `count` 后残留的 `rows` 不会让提示悄悄消失）。原来的两参数构造保留 |
| 17zz22-3 | runtime：`ErasureNotices` 按读法读：整行照旧至多 100 行（多取一行发现超限）、个数用 `DatasetEntityManager.count`、合计用新的 `DatasetEntityManager.sum` → `StorageEngine.sum`（`SELECT coalesce(sum(列), 0) …`，列名来自元数据并经 `SqlIdentifiers.require`，值都参数绑定）；都在数据视图的范围内、时态实体读当前版本；`sum` 自己也拒绝敏感、遮蔽与非数值的字段（纵深防御） |
| 17zz22-4 | 启动检查（`AccountDeletionChecks`，类别 `ERASURE`）：条件或合计的字段不存在、是敏感或遮蔽的字段、条件要用的运算（一个值为等于、几个为 `IN`）字段不允许、条件的值字段保存不了（字典外的码、不是 UUID 的引用或主键：以查询编译器的转换检查，与读取时相同）、合计的字段不是数值或金额、同名的预读读法或条件不同 → 错误 |
| 17zz22-5 | 语句数：每个预读一条语句（与原来相同），个数与合计只返回一行、与行数无关；示范应用 `CustomerPersonalData` 改用 `count` |
| 17zz22-6 | 测试：core `ErasureLoadTest`；`ErasureLoadTotalsIT`（测试夹具 `ItErasureFixtures`、测试迁移 V1021：一人 150 行，个数、按状态的个数、合计、两个条件、没有行的合计为 0，五个预读五条语句；数据视图的固定范围照旧；读整行 150 行照旧报错，加条件后读得到 30 行；时态实体的个数；启动检查的十二种错误（含不能做等于比较的用户字段、不是 UUID 的引用）；同名的预读条件顺序不同或 `10` 与 `10L` 视为相同；时态实体两个版本加一个墓碑时个数为 1、合计取当前版本）；`AccountDeletionIT`、`ErasureIT` 照旧 |
| 17zz22-7 | 文档：设计 10 §17.3（示例、预读、启动检查、测试）、21 §2.5、决策 D62 后加一行带日期的说明（不改变 D62 的规则）、`CLAUDE.md` 第 4 节"账号删除" |

不做：`SignInLoad`（登录与注册守卫的预读）的 100 行上限与按参数的条件不变；几个预读不合成一条语句。

**验收**：`:core:test`、`:runtime:check`、`ErasureLoadTotalsIT`、`AccountDeletionIT`、`ErasureIT` 绿；`/code-review` 与 `/security-review` 的结果写在 PR 中。

**17zz22 状态**：进行中。

### 17zz23 首发配置：一个配置文件，启动即完成首发初始化（2026-11-18，QuizBuks F-LAUNCH）

**缘由**：全新系统的初始化原来要两位管理员按步骤操作，需求方要求"不要页面，必须更简单"。计划与审查见 QuizBuks 应用分支的 `docs/quizbuks/plans/impl/F-LAUNCH.md`（需求方已确认）。设计 23。分三个 PR：17zz23a（运行器）、17zz23b（内容阶段的三项能力与 D82）、17zz23c（账号与等人阶段）。

| # | 内容 |
|---|---|
| 17zz23a-1 | core `com.jabiz.firstlaunch`：`FirstLaunchHandler`（应用的扩展点）、`FirstLaunchConfig`、`FirstLaunchAccount`、`FirstLaunchStep`、`FirstLaunchResults`、`FirstLaunchProblem` |
| 17zz23a-2 | runtime `FirstLaunchConfigReader`：主文件（YAML）、配置哈希（目录中每个文件）、平台的段与问题（版本、域名白名单、账号、秘密形状的键、符号链接与大小）；`FirstLaunchConfig.Files` 只读目录之内 |
| 17zz23a-3 | runtime `FirstLaunchRunner`：启动时的判断（没有配置、核对模式、试运行、已有用户、运行中、失败、内容完成、已结束）、整份校验即启动失败（含与引导管理员、`.always` 互斥）、应用就绪后在后台执行内容阶段、失败即记录并退出、另一实例运行时等待与过时判断 |
| 17zz23a-4 | 流程 `FIRST_LAUNCH_START`、`FIRST_LAUNCH_RECORD`（`internal()`）、`FIRST_LAUNCH_STEP`（`entryOnly()`，步骤以子流程运行，请求编号 `first-launch-<运行>-<步骤键>`）；迁移 V67：`sys_first_launch_run`（单例）、`sys_first_launch_event`（状态机） |
| 17zz23a-5 | 就绪门 `FirstLaunchGate` / `FirstLaunchGateWebFilter`：内容阶段中 503 `FIRST_LAUNCH_IN_PROGRESS` + `Retry-After`；错误码与三种语言的日志文字 |
| 17zz23a-6 | 平台各部分的扩展点 `FirstLaunchPlatformSteps`（17zz23c 的账号接在这里）、`FirstLaunchRuns` |
| 17zz23a-7 | 测试：core `FirstLaunchTypesTest`；runtime `FirstLaunchConfigReaderTest`；`FirstLaunchIT`（503、等待的步骤、步骤间的输出、至多一次运行、内容阶段结束后不再有步骤与失败、只追加）、`FirstLaunchFailureIT`（失败的记录、退出码、之后的启动失败）、`FirstLaunchStartupIT`（已有用户不执行、全部问题一次报告、试运行不写、核对模式） |
| 17zz23a-8 | 文档：设计 23、指南 `first-launch.md`、`CLAUDE.md` |
| 17zz23b-1 | 决策 D82：首发配置的内容阶段对 D23、D40 的窄例外（参数初值发布、首发审批、首发代行），`CONTENT_DONE` 后永久关闭 |
| 17zz23b-2 | runtime `FirstLaunchPowers`（是本运行的步骤、仍在内容阶段、对象是本运行做的、从未有过凭据的账号）、步骤 `FirstLaunchCheck`；core `FirstLaunchHandler.publishableControlKeys()`（原 `settableParams`）、`actingProcesses()` |
| 17zz23b-3 | `CONTROL_CHANGE_FIRST_LAUNCH_PUBLISH`（`subProcessOnly()`，发布人 `first-launch`）、`APPROVAL_FIRST_LAUNCH_DECIDE`（`subProcessOnly()`，每级一条决定 `first-launch:<级>`，理由为配置哈希，带限额的级拒绝，照常发 `jabiz.approval.approved`）；运行器与 `FIRST_LAUNCH_STEP` 的代行（`asAccount`） |
| 17zz23b-4 | 测试 `FirstLaunchPowersIT`：内容阶段中发布审批规则与参数、以本运行建的账号送审、两级审批由首发批准并发出事件；未列出的目标键、非本运行的请求与提议、非步骤的请求编号、陌生的用户、未列出的代行流程都被拒；内容阶段后三项能力都被拒 |
| 17zz23b-5 | 文档：决策 D82、设计 23 §6、04 §9.1、10、18 §3.5、`CLAUDE.md` 第 4 节"审批与职责分离" |
| 17zz23b-6 | 审查修正：三项能力按 `op_process` 血缘判断（顶层是本运行的 `FIRST_LAUNCH_STEP`），不再看请求编号；`RequestContextWebFilter` 替换客户端给出的 `first-launch…` 请求编号；参数初值发布只限受控参数与审批规则、提议人须是系统；"从未有过凭据"含会话与成功的登录；启动检查 `FIRST_LAUNCH`；`FirstLaunchActing` 与架构测试；过时的运行由另一实例先记失败时照样启动失败 |
| 17zz23b-7 | 测试：`FirstLaunchPowersIT` 的探查改为真实的步骤（伪造的请求编号、账号调用发布、带限额的级、本人有了密码后不再代行）；`FirstLaunchFailureIT`（失败后不再有步骤）；`FirstLaunchStartupIT`（与 `.always` 互斥）；`FirstLaunchStaleIT`（超时的运行由下一次启动记为失败，运行中的实例随之退出）；`RequestContextWebFilterTest` |
| 17zz23c-1 | 账号：平台步骤 `FirstLaunchAccountSteps`（`waiting-role`、`account:#n`，代号不进 `op_process`）、待命角色 `FIRST_LAUNCH_PENDING` 与 `WaitingRoleWriteCheck`（`FIRST_LAUNCH_ROLE_RESERVED`）、V68 `sys_first_launch_account`；校验入口接受待命角色、邮件开启 |
| 17zz23c-2 | 等人阶段：任务 `jabiz.first-launch`（`FIRST_LAUNCH_ADVANCE`：邀请与再邀请、授予、管理员最后且须指纹确认、撤下待命角色、`DONE` / `EXPIRED`、报告 `FIRST_LAUNCH_REPORT`） |
| 17zz23c-3 | 改邮箱的补救（D83）：`FIRST_LAUNCH_EMAIL_REVISE`、`CredentialChain` 的窄例外、`ConfigShape`、`FirstLaunchRevisions`、`REVISED` |
| 17zz23c-4 | 测试：`GrantPlanTest`、`EmailRevisionTest`、`ConfigShapeTest`、`CredentialChainTest`、`FirstLaunchAccountsIT`、`FirstLaunchWaitingIT`、`FirstLaunchExpiryIT`；文档：设计 23 §8、D83、10 §15.14、指南、`CLAUDE.md` |
| 17zz23c-5 | 抹除：`ErasurePurger` 也清除用户邮件（如邀请）的审计记录中的地址与参数（原来遗漏，与首发无关的已有缺口，由首发账号的全库搜索发现） |
| 17zz23d-1 | 文件步骤：core `FirstLaunchStep.file`、`FileSource`（策略、相对路径、取出字节、名称），`FirstLaunchHandler.filePolicies()`；文件步骤必须代行；runtime `FirstLaunchFiles`（声明的策略，经 `FileUploadService.storeGenerated` 存储后在 `FIRST_LAUNCH_STEP` 之下以子流程 `FIRST_LAUNCH_FILE_REGISTER` 登记为该账号的上传：行锁、内容阶段、代行条件，登记失败删除对象；输出文件编号），配置目录的文件按启动时的摘要读取（新增、改写即拒绝），运行器先于代行流程的检查处理文件步骤，启动校验与试运行一次报全文件步骤的问题；启动检查 `FIRST_LAUNCH` 要求策略存在、不空白；架构测试 |
| 17zz23d-2 | 测试 `FirstLaunchFilesIT`：从包中取出的图片以代行存储（上传者为该账号、重新编码、文件名不进记录）；带 EXIF/GPS 的 JPEG 存储后不含 GPS；`privateMetadata()` 策略得随机编号；试运行输出含文件步骤；登记的父流程是 `FIRST_LAUNCH_STEP`；出目录的路径、绝对路径、中途的符号链接、启动后新增或改写的文件、不是图片的内容、超出策略大小、未声明的策略、取出为空、系统身份、非本运行的账号、有会话的账号都被拒且不留下行；内容阶段后被拒。`FirstLaunchConfigReaderTest`（摘要）。`FirstLaunchChecksTest`（不存在的策略）。文档：设计 23 §6、D82 补充、`CLAUDE.md` 文件 |
| 17zz23c2-1 | 账号就绪后的应用步骤：`FirstLaunchHandler.whenAccountReady`、`accountReadyProcesses()` 与启动检查、选项 `r…`、`FIRST_LAUNCH_ACCOUNT_READY`、V69 `sys_first_launch_ready`（每步一次）、失败不影响他人并列入报告；测试 `FirstLaunchReadyChecksTest`、`FirstLaunchReadyIT`；设计 23 §9 |
| 17zz23e | #740 复核的后续：文件步骤的问题与排除的设置一次报全，文件步骤的账号须是配置中的、且其建号步骤在前；启动检查拒绝以 `FIRST_LAUNCH_*` 作代行流程；架构测试只允许 `runtime.file` / `external` / `firstlaunch` 依赖 `FileUploadService`；`FirstLaunchFilesIT` 断言被拒的步骤不留下行与存储的对象；文档：设计 14 §13、`CLAUDE.md` 的 `sys_file` 写入途径、`FirstLaunchFiles` 类注释 |

### 17zz24 子流程只读已存储的状态：写明并留痕（2026-11-18，QuizBuks S6 报告）

**缘由**：流程先 `ctx.changes().update` 用户的邮箱、再以 `CallProcess` 调用 `SEC_USER_INVITE`，邀请检查并寄到**旧地址**。查明不是 D46"读之前写出"的漏洞：`AddressVerifiable`（`ProtectedGrants.credentials`）与收件人解析都经 `StorageEngine.select`，引擎的缓冲写入在读其表之前一律先写出；原因是 `ctx.changes()` 登记的变更要到流程结束或 `SaveChanges` 才提交，`CallProcess` 不替父流程提交，子流程读到的是已存储的状态。总控决定不改行为（改了会动 D11 的语义与所有子流程调用点的语句数），写明并留痕。

| # | 内容 |
|---|---|
| 17zz24-1 | 测试 `CallProcessSeesOnlyCommittedChangesIT`（真实 PostgreSQL）：父流程先 `SaveChanges` 再调 `SEC_USER_INVITE`，子流程看得到新地址（邀请被拒 `INVITATION_ADDRESS_CHANGED`）；不 `SaveChanges`，邀请寄给旧地址、新地址在父流程结束时才存储 |
| 17zz24-2 | `CallProcess`：带着未提交变更调用子流程时记 DEBUG 日志（不刷 WARN）；Javadoc 写明 |
| 17zz24-3 | 文档：设计 06 §2.1（`SaveChanges` 一行）与 §5（父流程登记、尚未提交的变更对子流程不可见） |

**验收**：`CallProcessSeesOnlyCommittedChangesIT` 绿；`StatementBudgetIT` 不受影响（只加日志）。

**17zz24 状态**：草稿 PR 待合并。

### 17zz26 Gradle 拉依赖遇到 429 时多等一会儿再试（2026-11-18，QuizBuks 的 e2e 冷启动失败）

**缘由**：QuizBuks 的 e2e 与 package 作业在冷启动的运行器上解析 `spring-boot-gradle-plugin:4.0.9` 的依赖（`spring-boot-buildpack-platform`、`spring-boot-loader-tools`、`spring-core`）时，Maven Central 对共享出口返回 429（`Could not GET … Received status code 429`）或 `Could not find`（#737、#739）。Gradle 9.1 已把 408、429 与 5xx 当作暂时的网络问题并指数退避，但只试 3 次、首次间隔 1 秒，不够。与 17zz25（`pluginManagement` 列出仓库，#745）配合：那一项让根工程直接问 Central，这一项让它在被限流时多等。

| # | 内容 |
|---|---|
| 17zz26-1 | `backend/gradle.properties`（新）：`systemProp.org.gradle.internal.network.retry.max.attempts=6`、`…network.retry.initial.backOff=2000`（传输层，每次下载）；`…repository.max.tentatives=5`、`…repository.initial.backoff=1000`（仓库访问层，模块元数据） |
| 17zz26-2 | 核对属性名与默认值取自 Gradle 9.1 的类（`NetworkOperationBackOffAndRetry`：3 次、1000 毫秒；`NetworkingIssueVerifier` 对 408、429 与服务器错误重试；`ErrorHandlingModuleComponentRepository`：`max.tentatives`、`initial.backoff`）；本地以 `-Dorg.gradle.internal.repository.max.tentatives=0` 验证构建读取该属性（解析报 "Unexpected state"，不设时正常） |

**验收**：本地联网 `./gradlew :core:compileJava` 通过；CI 绿。429 本身无法在本地复现，效果以之后冷启动的运行为准。

**17zz26 状态**：草稿 PR 待合并。

### 17zz27 测试系统的标志改为不占版面的角标（2026-11-21，需求方）

**缘由**：16zd 的 `EnvironmentBanner` 是占着页面最上方一行的通栏横条，影响测试页面的版面（需求方："取消网站试测试的标志，换个提示方式，目前这个提示放在页面最上方，占位置，影响测试页面"）。改成固定在页面一角的小角标，仍让人一眼知道不是正式系统。

| # | 内容 |
|---|---|
| 17zz27-1 | 设计：17 §3.2（测试系统的标志）、12 §（入口页的提示区）、指南 `app-spa.md` |
| 17zz27-2 | `@jabiz/ui` 的 `EnvironmentBadge`：固定在左下角（让出安全区，不遮右下角）、略透明（90%）的小胶囊（警示图标 + 大写环境名，悬停与读屏给出"测试环境，不是正式版"），"收起"变小圆点、再点展开，收起状态只按标签页记在 `sessionStorage`（`try/catch`）；仍是 `role="note"` 带无障碍名称、文档标题前缀 `[名字]` 不变；正式系统与尚未读到时什么也不显示。`EnvironmentBanner` 保留为别名；`AppShell` 与 `AuthFrame`/`EntryLayout` 不再给它留版面 |
| 17zz27-3 | 三语消息（收起、展开）；Vitest（`environment-badge.test.tsx`、`app-shell`、`entry`、`LoginPage` 受影响的断言）与 Playwright（`login.spec.ts`），亮暗两种外观过 axe |

**验收**：前端 lint、typecheck、全部 Vitest 绿；`pnpm check:api` 不变；e2e 的登录页断言绿。QuizBuks 侧受影响的断言等同步后在 `1.3/quizbuks` 另提。

**17zz27 状态**：✅ 已合并（#749）。后续修正（#755，不另立阶段号）：QuizBuks 的 e2e（axe 的 `target-size`）指出角标的收起键只有 20 px，改为 24 px（`size-6`），与收起后的小圆点一致。又一处修正（不另立阶段号）：QuizBuks 的 e2e 发现角标挡住了「我的」页的退出键。胶囊本体改为 `pointer-events-none`，只有收起键与小圆点接收点击，除此之外角标不截任何点击；展开 6 秒（`autoCollapseMs`，0 为不自动收起）后自动收成小圆点（照旧只按标签页记住），收起时读屏仍读到环境名与说明。测试：Vitest（`environment-badge.test.tsx`）与 Playwright（`login.spec.ts`，角标所在处取元素不是角标）。

### 17zz28 CI 的 Gradle 依赖只下载一次（2026-11-21，#745 之后仍 429）

**缘由**：每个作业的 `gradle/actions/setup-gradle` 缓存按作业名分键、拉取请求上只读，作业之间不共用；1.3/quizbuks 的推送上没有任何作业写缓存（`ci.yml` 只在 `*/platform` 的推送上跑，`quizbuks.yml` 只在拉取请求上跑），所以 QuizBuks 的拉取请求只取到旧条目（#751 的 e2e (1/3)：缓存恢复了，但没有 `spring-core:7.0.10`，向 Central 取即 429），几个拉取请求同时跑时一起冷下载。

| # | 内容 |
|---|---|
| 17zz28-1 | 组合动作 `.github/actions/gradle-deps`：以 `backend/**/*.gradle.kts`、`gradle.properties`、包装器属性的哈希为键（`gradle-deps-v1-<OS>-<哈希>`，退回同前缀的最新条目），`actions/cache/restore` 取 `~/.gradle/caches/modules-2` 与 `~/.gradle/wrapper/dists`，`setup-gradle` 只校验包装器（`cache-disabled`）；`save: 'true'` 时停守护进程、去掉锁文件后 `actions/cache/save` |
| 17zz28-2 | `ci.yml`：`build`、`build-application-shard`、`e2e` 都用它；`*/platform` 的推送在 `build` 通过后保存，拉取请求只读（不写进别人读的缓存） |
| 17zz28-3 | 应用分支照用：1.3/quizbuks 另提，`quizbuks.yml` 在线分支的推送上加一个保存缓存的作业，其余作业只恢复 |

**验收**：`*/platform` 推送后的运行里出现 `gradle-deps-v1-Linux-…` 的保存；之后拉取请求的 Gradle 作业恢复到它，构建日志里不再向 Central 下载已有的依赖。

**17zz28 状态**：草稿 PR 待合并。

### 17zz29 首发报告按说明列出就绪账号未运行的步骤（2026-11-21，QuizBuks #747）

**缘由**：首发报告"就绪账号的应用步骤没有运行"一行列出的是步骤的键（`FirstLaunchStep.key`）。键是处理器自己的标识，随运行记录、不能含账号代号（QuizBuks 的成员步骤为 `::`），读报告的人看不懂。

| # | 内容 |
|---|---|
| 17zz29-1 | `ReadySteps.notRunDescribed`：与 `notRun` 同一判断，按步骤的说明（`describedAs`，没有说明时即键）列出；报告（`FirstLaunchWaiting.remaining`）改用它。等待的判断（`waitingFor`）与运行记录仍用键 |
| 17zz29-2 | `ReadyStepsTest.theReportNamesAStepByItsDescription`；`FirstLaunchReadyIT` 的步骤带说明，断言报告列出说明 |

**验收**：`:runtime:test --tests '*ReadyStepsTest'`、`:app:test --tests '*FirstLaunchReady*' --tests '*FirstLaunchWaitingIT'` 绿。不需要迁移。

**17zz29 状态**：草稿 PR 待合并。

### 17zz30 时间线式的外观：只有图标的底部菜单、文字宽的标签指示条、开放式入口页（2026-11-24，QuizBuks Q113）

**缘由**：QuizBuks 的学者 App 照 X 的布局与操作改版（QuizBuks `docs/quizbuks/plans/Q113-taker-ui-tone.md`、`impl/Q113.md` 的阶段 P）。底部菜单只有图标且随滚动变淡、标签的指示条与文字同宽、
登录页不画卡片而用胶囊按钮与框内标签的输入框，这些平台组件现在表达不了；应用不得自写组件（12 §11、D34），所以先在平台补为可选的外观。缺省不变。

| # | 内容 |
|---|---|
| 17zz30-1 | 设计：12 §13.1 |
| 17zz30-2 | `BottomBar`：`variant="icons"`、`activeIcon`、`dim`；token `--bottom-bar-icons-height` |
| 17zz30-3 | `PageTabs`：`indicator="label"`、`fill` |
| 17zz30-4 | `FloatingInput`；`EntryLayoutSettings.look` 与 `mark`；`SignInForm`、`SignUpForm`、邮件链接与找回密码的表单在 `look="open"` 时用胶囊按钮与 `FloatingInput` |
| 17zz30-5 | Vitest 与 axe（亮暗）；示范门户的 `?look=open` |

**验收**：前端 lint、typecheck、全部 Vitest 绿；缺省外观的现有测试一条不改；`pnpm check:api` 不变。

**17zz30 状态**：✅ 已完成（PR #760，2026-11-25 合并；QuizBuks Q113f 首先使用开放式入口页）。

### 17zz31 时间线式的悬浮按钮：距边 20px、随滚动变淡，`AppShell` 按菜单的高度留位（2026-11-25，QuizBuks Q113）

**缘由**：QuizBuks Q113 §9 的悬浮按钮"扫一扫"距右边与底部栏各 20px、随滚动与底部栏一起变淡到 0.3（§9.1a）。17zz30 的底部菜单已能变淡，`Fab` 还不能，
且距离固定为 16px；`AppShell` 给底部菜单留的高度固定为标签版的 64px，只有图标的菜单只有 53px。应用不得自写组件（12 §11、D34），所以在平台补上。缺省不变。

| # | 内容 |
|---|---|
| 17zz31-1 | 设计：12 §13.1 |
| 17zz31-2 | `Fab`：`variant="timeline"`（变量 `--fab-inset`，20px）、`dim`（0.17 秒线性） |
| 17zz31-3 | `AppShell`：`--bottom-bar-offset` 取自菜单（`variant="icons"` 为 53px 加上边线，并给悬浮按钮 20px）；页面末尾的留白用它 |
| 17zz31-4 | Vitest（`page-action.test.tsx`、`app-frame.test.tsx`）与 axe；门户 e2e 在 `?look=open` 的手机上量菜单、按钮与留白 |

**验收**：前端 lint、typecheck、全部 Vitest 绿；缺省外观的现有测试只改断言的写法（偏移由内联样式改为类）；门户 e2e 绿；`pnpm check:api` 不变。

**17zz31 状态**：PR 待合并。

### 17zz32 统一的"继续"：登录与注册同一个入口（2026-11-26，QuizBuks Q113 §9.4）

**缘由**：需求方 2026-11-24 决定 QuizBuks 的登录与注册统一（一个"继续"，第二步对所有邮箱相同，新用户点链接后"完成注册"，不透露邮箱是否注册过）。
平台的口令注册与邮件链接开户（立即开户、没有名字）都不够；应用不得自写认证流程（D36、D54），所以在平台补上。缺省不变。决策 D84。

| # | 内容 |
|---|---|
| 17zz32-1 | 设计：10 §15.19、12"登录与账户的积木"、决策 D84 |
| 17zz32-2 | 入口的 `unified-sign-in`（配置、启动检查、`GET /api/auth/entries/{name}`）；注册接口对它 422 |
| 17zz32-3 | 邮件链接：加入链接（守卫、`addRoles`）；`POST /api/auth/email-link/check`；开户先完成注册（显示名、语言） |
| 17zz32-4 | `@jabiz/client`：`checkEmailLink`、`signInWithEmailLink` 的显示名；`@jabiz/ui`：`SignInForm` 的 `flow="continue"`、`CompleteSignUp`；示范门户 |
| 17zz32-5 | `EmailLinkIT`、`SignUpGuardIT`、`SignInEntriesTest`、Vitest 与 axe（亮暗）；OpenAPI 快照；`/security-review` |

**验收**：`./gradlew check` 与前端全部检查绿；未开启的入口的现有测试不改；`/security-review` 没有未处理的问题。

**17zz32 状态**：设计已确认（2026-11-26）；PR 待合并。

### 17zz33 开放式入口页显示登录第一步的标题（2026-11-29，QuizBuks Q113 §9.4）

**缘由**：需求方 2026-11-29 指出，统一的"继续"页上看不出是登录还是注册：`look="open"` 时第一步的标题"登录或注册"只给读屏，屏幕上只有品牌与按钮。
缺省不变（标题仍只给读屏），`SignInForm` 加可选的 `showTitle`；`flow="continue"` 时同时显示已有消息 `continue.hint` 的说明。不涉及接口与决策。

| # | 内容 |
|---|---|
| 17zz33-1 | 设计：12"入口页的 `look="open"`" |
| 17zz33-2 | `@jabiz/ui`：`SignInForm` 的 `showTitle`（`AuthFrame` 的 `quietTitle` 按它取消、`continue` 时的说明）；示范门户开启 |
| 17zz33-3 | `entry-open.test.tsx`：缺省只给读屏、`showTitle` 时可见、`continue` 时的说明、有标签时不起作用；亮暗两种外观过 axe |

**验收**：前端全部检查绿；未设 `showTitle` 的现有测试不改。

**17zz33 状态**：需求方 2026-11-29 确认；PR 待合并。

### 17zz34 后台转到 OneDesk：jabiz 给出生成后台所需的元数据（2026-11-30，需求方定下最终方向）

**缘由**：需求方 2026-11-30 定：jabiz 的网页后台逐步转到 OneDesk 的网页版（OneDesk 总设计第十四章），现在的后台照常运行、逐项搬迁；
OneDesk 以通用的 jabiz 连接器按元数据画出页面；个人信息不留在 OneDesk。需求方 2026-11-30 确认计划：分 17zz34a（显示名与个人信息）、17zz34b（页面描述）与应用的描述三步。决策 D85。

| # | 内容 |
|---|---|
| 17zz34a-1 | 设计：12 §2、02 §8、05 §2.1 与 §6、06 §9、19 §3.2；决策 D85 |
| 17zz34a-2 | 流程的说明与输入的显示名：消息 `process.<流程>.description` / `.input.<路径>` / `.hint.<路径>`、共用的 `process.input.<名>`（`ProcessInputLabels`）；`GET /api/meta/processes` 按语言给出 |
| 17zz34a-3 | 启动检查 `PROCESS`：目录中的流程缺少任何一种语言的文字即警告；平台与示范应用的流程补齐三种语言 |
| 17zz34a-4 | 个人信息：实体导出的 `personal`（`PersonalFields`：平台的个人字段与抹除共用一处、`PersonalDataEraser`、敏感与遮蔽字段）；模板头部 `personal:`、模板目录的列与模板上的 `personal`；启动检查 `SQL_TEMPLATE`（`PersonalColumnChecks`） |
| 17zz34a-5 | 后台：`SchemaForm` 的流程表单显示输入的名字与说明（报表与导入参数不变） |
| 17zz34a-6 | `ProcessInputLabelsTest`、`ProcessChecksTest`、`SqlTemplateFileTest`、`PersonalFieldsTest`、`MetaCatalogIT`；Vitest 与 axe；OpenAPI 快照 |
| 17zz34b-1 | 设计：12 §15、D85 第 6 条；交接 OneDesk `docs/handoff/jabiz-console-api.md`，其答复（2026-11-30）已采纳：每页的 `legacy`、`formerIds`、三个目录的 `ETag` |
| 17zz34b-2 | core `com.jabiz.console`：`ConsoleView`（`list` / `detail` / `controlled`）、`ConsoleSource`、`ConsoleAction`（`input` / `prefill` / `when`）；"直接设置"即带 `prefill` 的列表 |
| 17zz34b-3 | `GET /api/meta/console`（按模板与流程权限过滤、按语言命名、`format`）；启动检查 `CONSOLE`（`ConsoleChecks`：引用、输入、列、参数、`personal:`、消息） |
| 17zz34b-4 | 示范 `CommerceConsole`（三个新模板）；`ConsoleViewTest`、`ConsoleChecksTest`、`ConsoleIT`、`CommerceIT` 按描述运行；OpenAPI 快照 |

**验收**：`./gradlew check` 与前端全部检查绿；`platformCheck` 在示范应用上没有新的警告；现有后台除流程表单的名字与说明外不变，不删除功能。

**17zz34 状态**：17zz34a 已合并（#812）；17zz34b 格式已定稿，PR 待合并。

### 17zz35 "继续"的寄出页、密码一步、加入与通行密钥的邮件页按学者画板；中文用"你"（2026-12-03，QuizBuks Q120e）

**缘由**：需求方 2026-12-03 确认了学者 App 的登录画板（原型 `1JTTSLyfTm81D6mgTVG5V1` v197：㉟ MailSent、㉞c PasswordStep、㉞d PasswordWrong、㉟i JoinEntry、㉟j PasskeyAdd；
差异见 QuizBuks 分支 `docs/quizbuks/plans/impl/QP2-board-gaps.md` G4 的 P1、P5 与第 0 节）。文字由应用以 `addMessages(AUTH_NAMESPACE, …)` 覆盖；平台只补应用覆盖不了的结构：
寄出页的正文结构、"打开邮箱"、重寄的倒数、垃圾邮件提示，密码一步的地址行、框外标签、本步专用的说明、密码错误的位置，加入链接显示地址与"用别的邮箱"，通行密钥邮件页多出的两行。
另把平台 `auth/messages.ts` 的中文从"您"改为"你"（49 行）。
**不在本阶段**（等需求方定）：打开邮件链接自动登录（㉟e）、设好新密码即登录（㉟m）、本人换邮箱（㉟g ㉟h）、找回密码的预填与重设页（㉞e ㉞f ㉟m，第 2 批）。

**逐个画板怎么做**

1. **㉟ 寄出页**（`SignInForm` `flow="continue"` 的 `sent` 一步）
   - 正文改为三段：`continue.sentLead`（"我们发了一封邮件到"一类，缺省仍是不透露的说法："如果这个邮箱可以在这里登录或注册，我们已寄出链接到"）、粗体的地址独占一行、
     `continue.sentNext`（"点邮件里的链接回到这里"一类；有效期的分钟数由应用写进文字，平台不读服务器的 `ttl`）。去掉现在的绿色 `Outcome` 框；旧键 `continue.sent` 删除。
   - 按钮依次（都占满一行）："打开邮箱"（主按钮，有网址时才有）→"改用密码登录"（`continue.usePassword`）→"重新发送"（倒数中为 `continue.sendAgainIn` "重新发送（{{seconds}} 秒后）"，禁用）
     →"换一个邮箱"（`continue.otherAddress`）。现在后两个是文字链接，改成描边按钮。
   - **打开邮箱**：新导出 `mailboxUrl(email)`（`@jabiz/ui`，同步、无网络）：按地址的域名给出常见网页邮箱的收件箱地址（gmail/googlemail、outlook/hotmail/live/msn、yahoo、icloud/me/mac、
     qq/foxmail、163/126/yeah、sina、sohu、aliyun、naver、yahoo.co.jp），不认识的域名不显示按钮。`SignInForm` 新属性 `mailbox?: false | ((email) => string | null)`：
     缺省用 `mailboxUrl`，`false` 关掉，函数由应用自己给（如在原生外壳中打开邮件 App）。新标签页打开，`rel="noopener noreferrer"`，地址只在本机拼出、不发给服务器。
   - **重寄倒数**：新属性 `resendAfter?: number`（秒，缺省 60；0 为现在的行为）：每次寄出后本机计时，与 429 的 `Retry-After` 取较长者（`useRetryWait` 加一个本地起点）。
     不改服务器的限流（按邮箱每小时 3 次，D47）。
   - **没收到？**：`continue.checkSpam` 一行，在本步最下方（次要色）；应用把它覆盖为空字符串即不显示。
2. **㉞c 密码一步**
   - 地址行：地址与"换一个邮箱"（`continue.otherAddress`，文字按钮）放在一个细边框的行里，位于标题下、密码框上；去掉现在页底的"使用其他邮箱"。
   - **框外标签**：`EntryLayoutSettings` 新增 `fieldLabels?: 'inside' | 'above'`（只对 `look="open"`，缺省 `inside` 即 17zz30 的框内标签）：`above` 时 `AuthField` 在框上方画 `<label>`、
     框高 48px、不用占位字。设在 `EntryLayoutProvider` 上，所有入口页的字段（登录、注册、找回、设新密码、完成注册）一起变，与 ㉞ ㉟m 的画板一致。
   - "忘记密码"在 `continue` 中改为占满一行的描边按钮，位于"登录"与"改用邮件链接登录"之间（顺序同画板，现在是居中的文字链接）。
   - **本步专用的说明**：`below` 可以是函数 `(step: 'start' | 'sent' | 'password') => ReactNode`（仍可给节点，各步都显示，同现在）；应用在 `password` 一步给"还没有账号的，用邮件链接登录……"，
     在第一步给条款句，`sent` 一步不给。
3. **㉞d 密码不对**：`continue` 的密码一步收到 401 `LOGIN_FAILED` 时，不再在上方弹红框，而是作为密码框的错误显示在框下、"登录"按钮上方（`aria-invalid`、红框），
   文字为新键 `continue.passwordWrong`（中文缺省"邮箱或密码不对。"）。不存在的地址、没有密码与密码错误仍是同一句（D84 第 1 条）。其他失败（429、`SIGN_IN_REFUSED`、邮箱未验证）照旧在上方。
   普通登录表单不变（仍显示服务器的 `LOGIN_FAILED`）。
4. **㉟i 加入**（统一入口上，加入链接打开的是 `email-link` 页，D84 第 3 条）
   - **服务器**：`POST /api/auth/email-link/check` 的答复由 `{signUp}` 扩为 `{signUp, join, email?}`：`join` 为真表示这是加入链接（已有账号、还没有该入口的注册角色）；
     `email` **只在 `join` 时**给出（令牌对应的地址，持有令牌即能读该邮箱的人，邮件本身就写着它）。仍是试运行、不消费令牌、限流计 `LINK`。
     `EmailLinkProcesses.OpenOutput` 增加 `joining`；地址经 `@Sensitive(returned = true)` 只给调用者，不进 `op_process` 的记录（试运行本也不写）。`@jabiz/client` 的 `checkEmailLink` 随之返回三项。
   - **页面**：`EmailLinkPanel` 在 `join` 时：标题 `emailLink.joinTitle`、正文 `emailLink.joinHint`（以 `<b>{{email}}</b>` 加粗地址，`Trans`）、次要的 `emailLink.joinNote`、
     主按钮"继续"（`account.continue`，即现在的登录点击）、描边按钮"用别的邮箱"（`emailLink.joinOtherAddress`，到 `signInPath`，没有则到入口的 `app-path`）。
     登录链接与开户链接的页面不变。
   - 非统一入口的 `/auth/join`（`JoinPanel`）只加"用别的邮箱"按钮；它的令牌没有试运行，显示地址要新接口，不在本阶段。
5. **㉟j 通行密钥邮件页**（`PasskeyConfirmPanel` 的可添加状态）：说明下加次要色的第二段 `passkeys.confirmPageDetail`；按钮下加一整行可点的
   "以后在……里管理"（`passkeys.manageRow` 与小字 `passkeys.manageRowHint`，右侧 ›），到 `MailLinkPageBase` 新属性 `passkeysPath`（不给即不显示这一行）；
   页底 `passkeys.confirmPageNotYou`（"不是你要加的？不用理会这封邮件……"）。
6. **"你"**：`auth/messages.ts` 的中文 49 行全部改为"你"（含 banner、install、sessions、unsubscribe、account deletion 等），其余语言不变。

**对其他应用与示范的影响**

- 所有用 `@jabiz/ui` 登录积木的前端（通用后台、示范门户、QuizBuks 学者与发起方 App、其他应用分支）的中文从"您"变"你"。通用后台自己的文字（`frontend/src/i18n/resources.ts`）、
  示范门户的文字、服务器的消息（`core/.../messages_zh.properties` 46 行，如 `LOGIN_FAILED`）与平台邮件模板仍用"您"：同一页上会两种并存。建议另起一个平台小阶段统一，本阶段不改（见下"请确认"）。
- 只影响开启了 `unified-sign-in` 的入口（示范门户 `JABIZ_PORTAL_UNIFIED_SIGN_IN`、QuizBuks 学者入口）：寄出页的结构、按钮样式、60 秒重寄倒数、"打开邮箱"、密码错误的位置。普通登录表单不变。
- `fieldLabels` 缺省不变；`below` 给节点时不变；`mailbox` 与 `resendAfter` 有缺省值。删除的键：`continue.sent`（覆盖过它的应用要改用新键；QuizBuks 当前只覆盖了 `entry.emailLink`）。
- `check` 的答复只增加字段，旧客户端不受影响；OpenAPI 快照与 `pnpm gen:api` 一起提交。
- 示范门户：开启 `fieldLabels: 'above'` 不做（保持框内），只在测试中覆盖；门户的统一入口自动得到新结构。

| # | 内容 |
|---|---|
| 17zz35-1 | 设计：10 §15.19（`check` 答 `join` 与 `email`）、12"登录与账户的积木"（寄出页、密码一步、`fieldLabels`、`below` 的函数、`mailbox`、`resendAfter`、`passkeysPath`）；D84 第 4 条补一句"细化：`check` 也答是否加入及加入时的地址" |
| 17zz35-2 | runtime：`EmailLinkProcesses.OpenOutput.joining`、`EmailLinkController.EmailLinkCheck(signUp, join, email)`；`EmailLinkIT` 三种链接的 `check` 答复（加入时有地址，登录与开户时没有，`check` 后令牌仍可用） |
| 17zz35-3 | `@jabiz/client`：`checkEmailLink` 的类型；`@jabiz/ui`：`SignInForm`（寄出页、密码一步、`passwordWrong`、`mailbox`、`resendAfter`、`below` 的函数）、`mailboxUrl`、`AuthField` 与 `EntryLayout` 的 `fieldLabels`、`EmailLinkPanel` 的加入、`JoinPanel` 的"用别的邮箱"、`PasskeyConfirmPanel` 的两行与 `passkeysPath` |
| 17zz35-4 | `auth/messages.ts`：新键三种语言；中文"您"→"你"；`AuthPages.test.tsx` 随之改 |
| 17zz35-5 | 测试（Vitest，每例亮暗两种外观过 axe）：`Continue.test.tsx`（寄出页的三段与按钮顺序、打开邮箱有无、倒数与 429 取长者、垃圾邮件提示可关、地址行与"换一个邮箱"、"忘记密码"按钮、`LOGIN_FAILED` 在密码框下而其他失败在上方、`below` 按步）；`mailboxUrl` 单元测试；`entry-open.test.tsx`（`fieldLabels: 'above'`）；`EmailLink.test.tsx`（加入页的地址与"用别的邮箱"，登录与开户不变）；`Passkeys.test.tsx`（两行、无 `passkeysPath` 时没有管理行）；一条测试断言中文消息里没有"您" |
| 17zz35-6 | OpenAPI 快照与 `pnpm gen:api`；`frontend/` 的 `pnpm lint && pnpm typecheck && pnpm test`、`pnpm check:api`；`./gradlew :runtime:test --tests '*EmailLinkIT'` 与 `:app:test --tests '*OpenApiSnapshotIT'` |

**风险**：`check` 给出地址是新的暴露面（只给加入链接的持有人；链接被转发时对方能看到地址，与邮件本身相同）；`fieldLabels: 'above'` 只在开放式外观中实现，卡片外观忽略；
"打开邮箱"的网址表要维护，不认识的域名不显示；改中文语气后，同一页上平台积木与应用、服务器文字的语气可能暂时不一致。

**请确认**（主会话转需求方或代批）：
1. "打开邮箱"按域名给出网页邮箱的地址，不认识的不显示按钮——可以吗？（另一种是始终显示、用 `mailto:`，但那会打开写信而不是收件箱。）
2. 重寄倒数缺省 60 秒（画板为"42 秒后"，是倒数中的样子）。
3. ㉞c 的框外标签作为入口页的外观选项（`fieldLabels: 'above'`），影响该应用所有入口页的字段，与 17zz30 的框内标签并存。
4. 加入链接的 `check` 答复给出地址（只在加入时）：需要一句对 D84 第 4 条的细化。
5. "你"只改 `auth/messages.ts`；服务器消息、平台邮件与通用后台的"您"另起阶段，还是本阶段一并改？
6. 阶段号用 17zz35（与 Q120 其他工作包若也开平台阶段请主会话协调编号）。

**确认**（2026-12-03，主会话代需求方）：第 1、2、3、5、6 条照建议；第 4 条（`check` 给出加入链接的地址）是对 D84 的细化，需求方 2026-12-03 同意（"Yes, show it"）：
地址（runtime、09 D84 第 4 条与 10 §15.19 的细化、页面上的地址）在单独的提交中，保留。服务器消息、平台邮件与通用后台的"您"另起阶段。

**17zz35 状态**：已合并（#830，2026-12-03）。

### 17zz36 找回密码、设新密码、邮件链接与外部账号的页面按学者画板（2026-12-03，QuizBuks Q121g）

**缘由**：需求方 2026-12-03 "开始第 2 批"：原型 `1JTTSLyfTm81D6mgTVG5V1` v209 的 ㉞e 找回密码、㉞f 已寄出、㉟m 设新密码、㉟e 正在登录、㉟f 链接用不了、
㉟k 已有账号、㉟l 没能登录，以及 ㉙b 所需的数据（差异见 QuizBuks 分支 `docs/quizbuks/plans/impl/QP2-board-gaps.md` G4 的 P2–P4）。
遵守 QP2 第 12 条（打开邮件链接不自动登录，保留再点一下）；第 14 条（设好即登录）与第 15 条（本人换邮箱）以后再做。新决策 D86。

| # | 内容 |
|---|---|
| 17zz36-1 | 设计：D86（取代 D84 第 4 条 17zz35 细化中的"登录与开户链接不答地址"与 D67 的取消静默回登录页）；10 §12、§15、§15.19；12"找回与链接的页面" |
| 17zz36-2 | runtime：`SPONSOR_PASSWORD_RESET_CHECK` 与 `POST /api/auth/password-reset/check`；`email-link/check` 三种链接都答地址，认得而用不了的登录链接 422 带 `email`（`MailTokens.addressOf`、`LinkInvalidException`）；`OIDC_ACCOUNT_EXISTS` 带 `email`（`ReturnedEmail`，`GlobalExceptionHandler`）；入口信息加 `emailLinkTtlSeconds`、`passwordResetTtlSeconds`、`passwordMinLength`；`Me.passwordSet` |
| 17zz36-3 | `@jabiz/client`：`checkPasswordReset`、`keepResetAddress` / `takeResetAddress`、`problemEmail`、`pendingProvider`、`passwordSet`；`@jabiz/ui`：`PasswordResetRequest`、`PasswordResetConfirm`、`EmailLinkPanel`、`OidcCallback`、`ChangePasswordForm`、`MailSent`、`AuthField` 的 `hint`、`SignInForm` 的 `above` 与 `fieldHint`（主会话 2026-12-03 追加，供 Q122b 的 ㉞ ㉞b；示范门户用 `fieldHint`）；新键三种语言（中文用"你"） |
| 17zz36-4 | 测试：`PasswordResetIT`（check 答地址且不用掉、记录中没有、`passwordSet`）、`UnifiedSignInIT`（三种链接答地址、用不了的登录链接带地址而不认得的不带、记录中没有、入口的三个值）、`OidcProvisionIT`（problem 带地址、`detail` 不带）、`OpenApiSnapshotIT`；Vitest（各画板的文字与按钮、交接读一次、`initialEmail` 优先、预填、提供方名与再试一次、取消不再静默、"还没设过"，新页面亮暗两种过 axe） |

**与计划的不同**：邮件链接的 `check` 仍只在统一入口上问（未改为各入口都问），地址因此只在统一入口的"正在登录"页显示；QuizBuks 的学者入口是统一入口。

**17zz36 状态**：已合并（#843，2026-12-04）；应用接上（㉙b 等）由 QuizBuks Q121f 做。

### 17zz37 学者设置页在平台积木中的遗留：删除日期、凭邮件申请删除的文字、推送不可用、服务器中文用"你"（2026-12-05，QuizBuks Q123p）

**缘由**：QuizBuks 设置页（Q121f，#849、#861）的原型核对发现几处只能在平台改的：㉖c 删除日期带着今年的年份；㉖d 凭邮件申请删除的页面不能用画板的文字
（`accountDeletion.requestTitle` 同时是确认页的标题），末尾是零散的文字链接"返回登录"；㉚ 推送不可用时的"此处不提供通知。"生硬，应用也无从得知该不该显示整节；
服务器的中文消息（错误与平台邮件的缺省文字）仍用"您"（登录页面在 17zz35 已改"你"）。线内兼容：只加可选属性，没有迁移，不新增决策。

| # | 内容 |
|---|---|
| 17zz37-1 | `formatDueDate`：与今天同一年时不写年（`AccountDeletion` 的状态与 `AccountDeletionConfirm` 的"已申请"）。10 §17 |
| 17zz37-2 | `AccountDeletionRequest` 的 `title`、`hint`、`submitLabel`、`below`、`back`（缺省为整行的描边按钮，`false` 不显示；原为文字链接），`MailLinkPage.accountDeletionRequest` 原样转交（类型 `AccountDeletionRequestWords`）。10 §17 |
| 17zz37-3 | `PushPreferences` 的 `whenUnavailable="hide"`，`pushAvailability`、`usePushAvailability`；`pushPreferences.disabled` / `unsupported` 三种语言的新文字（中文"这个 App 暂时不发通知。"）。18 §5.7 |
| 17zz37-4 | `jabiz/messages_zh.properties`（错误码与平台邮件的缺省文字）、示范应用的中文消息与门户的文字、通用后台的一处："您"→"你"。已经在线上改过的邮件文字（`MailText`）不受影响 |
| 17zz37-5 | 测试：`AccountDeletion.test.tsx`（同年无年份、跨年带年份三种语言；应用的文字、页下说明、没有返回按钮、确认页标题不变；缺省的返回是按钮；axe）、`PushPreferences.test.tsx`（新文字、`hide` 不画、`pushAvailability` 与 `usePushAvailability`）、`MessageCatalogTest.platformChineseSaysNi`、`MailIT` |

**17zz37 状态**：已合并（#863，2026-12-04）；应用接上（㉖d、㉚ 与测试的新文字）由同步 PR 做。

### 17zz38 合并读取不超过选择列表的上限（2026-12-05，QuizBuks Q118d-2 报告）

**缘由**：QuizBuks 的统计任务（`QB_PUBLICATION_STATS_CHUNK`）一次插入 24 行，每行引用一个 76 列的 `QbPublication`；插入的引用检查把 24 个目标合成一条读取，
选择列表 1 + 24 × 76 = 1824 项，超过 PostgreSQL 的上限 1664（"target lists can have at most 1664 entries"），整块失败。`R2dbcStorageEngine.executeQueries` 合并读取时不看列数。
线内兼容：没有迁移（只有测试迁移），不新增决策（D46 后加带日期的说明）。

| # | 内容 |
|---|---|
| 17zz38-1 | `executeQueries` 按读取的顺序分组，每组的选择列表（每个读取：列数 + 行号一项；语句另加两项）不超过 `MAX_SELECT_LIST` = 1664，每组一条语句、依次发出，结果按读取的顺序。一个读取至多 1600 列，总能单独成组；常见的读取仍是一条语句（`StatementBudgetIT` 不变）。03 §3.1、D46 |
| 17zz38-2 | 测试：`CombinedReadWidthIT`（测试迁移 `V1022__it_wide_row.sql`、`ItWideFixtures`：402 列的实体；6 个读取修改前 1664 的错误，修改后两条语句、每个读取的行都在；4 个读取正好一条语句）；`CombinedReadCostIT`、`StatementBudgetIT`、`WriteCombiningIT` 照旧通过 |

**17zz38 状态**：已合并（#881，2026-12-05）；QuizBuks 经同步 PR #890 接上。

### 17zz39 入口页的品牌栏样式（2026-12-05，QuizBuks Q119h）

**缘由**：QuizBuks 发起方页面的入口页画板 S1（登录、注册）与 S2（邮件链接页）是左边整高的品牌栏（品牌、作为页面标题的一句话、要点、应用自己的一块如"成为发起方要四步"、
底部"我是学者 · 打开 App"），右边右上是并排的语言、中间一张卡、卡下是页脚链接。`look` 的 `card` 与 `open` 都排不出来（品牌在顶栏、左栏不是整高、另一方入口在卡下、
语言是下拉框、没有放应用那一块的位置）。线内兼容：只加可选属性，没有迁移，不新增决策。

| # | 内容 |
|---|---|
| 17zz39-1 | `EntryLook` 加 `panel`：宽屏左边整高的品牌栏（颜色取 `--entry-panel` / `--entry-panel-foreground`，未设时为主色），有 `intro` 时那句话是页面的 `h1`、品牌是栏顶的一行；右边是提示区、语言、卡片（标签、表单、`below` 为卡内的浅底说明）、页脚。手机上品牌栏只剩品牌与那句话，表单仍在第一屏，另一方入口在卡下。表单的字段与按钮同 `card`（标签在框上），整行按钮与标签为胶囊。12 §14.1 |
| 17zz39-2 | `EntryIntro.aside`：要点之下应用自己的一块（只在宽屏）；`card` 与 `panel` 都画。12 §14 |
| 17zz39-3 | `EntryLayoutSettings.languageChoice`：`select`（缺省）或 `links`（各语言并排，当前的加粗、`aria-pressed`）。12 §14.1 |
| 17zz39-4 | 示范：门户 `?look=panel` 显示品牌栏样式与并排的语言。测试：`entry-panel.test.tsx`（栏内的品牌、标题、要点、应用的一块、另一方入口；卡内的标签与说明；并排的语言与切换；没有 `intro` 时品牌为标题；登录表单同 `card`；亮暗 axe）；`entry.test.tsx`、`entry-open.test.tsx` 照旧通过 |
| 17zz39-5 | 各块的可选项（S1b、S2 的画板；缺省全部关闭，原有的块照旧）：`EntryLayoutSettings.titleIcons` 与各状态的 `titleIcon`（`ok` ✓、`mail` ✉、`alert` !，标题上方的圆；有标签时不画），`Outcome` 在开启时为平文的一段。12 §14.2 |
| 17zz39-6 | `SignUpForm`：`lead`（引导句）、`providersFirst`（第三方在前，之后"或者用邮箱"）、`nameFirst`、`confirmPassword={false}`、`mailLanguage={false}`（邮件语言即页面语言，不问）、`emailHint`、`passwordRule`（入口策略的最短长度）、`sentActions="buttons"`（已寄出的一张卡：图标、"再寄一次"与"换个邮箱"两个按钮）。12 §14.2 |
| 17zz39-7 | `SignInForm.passkeyHint`：通行密钥按钮下一行说明（`aria-describedby`）。`MailLinkPage`：`confirmPassword={false}`（设新密码只输一次，地址写在说明里 `reset.forBefore` / `forAfter`）、`otherAddress={false}`（加入时不显示"用别的邮箱"）、`invalidLink="signIn"`（不能用的链接只说明并回到登录，不放重寄表单）、`notMe`（邮件登录页的"不是我"）；验证成功的标题与下一步按钮为 `account.verifiedTitle` / `verifiedNext`。测试：`entry-options.test.tsx`（各选项、axe、缺省不变） |

**17zz39 状态**：已合并（#882，2026-12-05；编号原为 17zz38，与 #881 重复，改为 17zz39）；QuizBuks 经同步 PR #890 接上。

### 17zz40 发送时被拒收的邮件与请求链接的浏览器（2026-12-06，QuizBuks Q119 §3.3、§6 第 4 条；画板 S19b、S2⑤）

**缘由**：邀请寄往不存在的地址时发起方要看到"退回"，平台只记失败并重试；邮件链接页要显示是哪个浏览器请求的。线内兼容：只加列、事件与可选属性。决策 D87，迁移 `db/jabiz/V70`。

| # | 内容 |
|---|---|
| 17zz40-1 | `DeliverMail`：发送时收件人被 5xx 拒绝（`MailRefusals`）→ `REFUSED` 尝试与事件 `jabiz.mail.refused`（模板、来源键、原因，不含地址），同一事务、不重试；计数器 `jabiz.mail.refused`（模板、原因）。18 §5.6 |
| 17zz40-2 | `SendMail.source(ctx -> 键)`：来源键记在 `sys_mail_message.source_key`，超过 100 字符 422 `MAIL_SOURCE_INVALID`。18 §5.6 |
| 17zz40-3 | 登录链接的邮件记下请求的浏览器与系统的代码（`ClientAgentContext`、`UserAgentLabels`）；`POST /api/auth/email-link/check` 答 `requestedAt`、`requestedBrowser`、`requestedOs`；`ErasurePurger` 清空。10 §15.11、§17 |
| 17zz40-4 | `EmailLinkPanel`：地址下一行「12:58 从 Chrome 请求的」（`requestedLine`，缺省显示）；`checkEmailLink` 带回 `requested`。12 |
| 17zz40-5 | 测试：`MailRefusalsTest`、`MailRefusedIT`、`EmailLinkIT`、`ErasureIT`、`StatementBudgetIT`；OpenAPI 快照；Vitest `EmailLink.test.tsx`、`account.test.tsx` |

**17zz40 状态**：开发中（`1.3/phase-17zz40-mail-refused`）。

### 17zz41 账号删除的冷静期按登录入口设定（2026-12-06，QuizBuks：发起方 30 天、学者 14 天；画板 S38）

**缘由**：只有一个全局冷静期，发起方要等更久；页面说不出天数。线内兼容：只加可选配置与回答的字段。决策 D88（修订 D62 第 2 条），无迁移。

| # | 内容 |
|---|---|
| 17zz41-1 | `jabiz.security.entries.<名>.account-deletion-cooling-off`，缺省为全局 `jabiz.security.account-deletion.cooling-off`；启动检查：大于 0、至多 365 天，只在开启 `account-deletion` 的入口上（全局值同样检查）。`SignInEntries.accountDeletionCoolingOff(入口)` / `accountDeletionCoolingOffFor(角色)`。10 §17.5 |
| 17zz41-2 | 到期时间：本人登录用会话的入口，邮件链接用寄出时的入口，管理员安排用全局值与接受该用户角色、开启删除的入口中最长的。10 §17.5 |
| 17zz41-3 | `DeletionStatus.coolingOffSeconds`、`EntryInfo.accountDeletionCoolingOffSeconds`；OpenAPI 快照与 `pnpm gen:api` |
| 17zz41-4 | `AccountDeletion`、`AccountDeletionRequest`、确认页：整天数时写「N 天后删除」（三种语言），否则照旧 |
| 17zz41-5 | 测试：`SignInEntriesTest`、`AccountDeletionCoolingOffIT`（两个入口 30 / 14 天：本人、邮件链接、管理员、状态与入口）、`AccountDeletionIT`；Vitest `AccountDeletion.test.tsx` |

**17zz41 状态**：开发中（`1.3/phase-17zz41-deletion-cooling-off`）。

| # | 内容 |
|---|---|
| 17zz41b-1 | 在没有开启 `account-deletion` 的入口上设冷静期由启动错误改为警告（QuizBuks 的发起方入口缺省关闭删除、按部署开启，冷静期 P30D 写在应用配置中）；时长的范围仍是错误。D88 第 2 条、10 §17.5；测试 `SignInEntriesTest` |

**17zz41b 状态**：开发中（`1.3/phase-17zz41b-cooling-off-warning`）。

### 17zz42 入口页各块的呈现选项（2026-12-07，QuizBuks Q119n 走查：画板 S1a、S1b、S2）

**缘由**：发起方的登录、注册与邮件链接页与已确认的画板只差在平台的块里（主按钮是哪种方式、「忘了密码」的位置、密码字段的名字、邮件链接页的规则行、字号与按钮排列），应用改不了。
线内兼容：只加可选项，缺省不变；不改约定，无新决策、无迁移、无接口变化。

| # | 内容 |
|---|---|
| 17zz42-1 | `SignInForm`：`primary="passkey"`（通行密钥为主按钮，"登录"近黑）、`forgotPassword="field"`（在密码的标签行末或框下）；`AuthField` 的 `labelEnd`，`AuthSubmit` 的 `tone`。12 §14.3 |
| 17zz42-2 | `fieldLabels="above"` 在 `panel` 样式中生效（标签在框上、44px）。12 §14.1 |
| 17zz42-3 | `SignUpForm passwordLabel="password"`；`NewPasswordFields` 的 `label`。12 §14.3 |
| 17zz42-4 | `MailLinkPage`：`passwordRule={false}`、`text="even"`、`actions="inline"`，经 `MailLinkCardLookProvider` 交给各页（`card.tsx`）。12 §14.3 |
| 17zz42-5 | 测试：Vitest `entry-form-options.test.tsx`（每项与缺省、亮暗 axe）；已有的入口与块的测试不变 |

未包括：S1a ③ 手机上品牌栏不显示要点（`panel` 样式手机条的既定排列，17zz39）；QuizBuks 使用这些选项（同步后应用另做）。

**17zz42 状态**：完成（#906）。

### 17zz43 入口页的警示色与手机上的要点（2026-12-07，QuizBuks Q119t：画板 S2-6、S1a ③）

**缘由**：17zz42 之后发起方入口页与画板只差两处，都在平台的模板里：链接不能用时标题上的「!」画板为暖橙（`#fbe9d6` 底、`#8a3b00`），平台固定为红色；
画板 S1a 在 390 宽时品牌栏叠在卡片上方并列出三条 ✓ 要点，`panel` 样式的手机条不显示要点（17zz39）。线内兼容：只加可选项，缺省不变；不改约定，无新决策、无迁移、无接口变化。

| # | 内容 |
|---|---|
| 17zz43-1 | `EntryLayoutProvider alertTone: 'destructive' \| 'warning'`：`warning` 时 `alert` 标题图标取品牌变量 `--entry-warn` / `--entry-warn-foreground`（亮暗各一），未设时为主题的 `--warning`（底为其 12% 的色调）。12 §14.1、§14.3 |
| 17zz43-2 | `EntryLayoutProvider phonePoints`：`panel` 样式在手机上也在品牌条中列出 `intro.points`（15px），卡片在其下；应用的一块与插图仍只在宽屏。12 §14.1、§14.3 |
| 17zz43-3 | 测试：Vitest `entry-tone-points.test.tsx`（每项与缺省、页面自己的值优先、其他图标与样式不变；亮暗两种外观、有无品牌色的 axe） |

未包括：QuizBuks 开启这两项（同步后的合并 PR 中做）。

**17zz43 状态**：开发中（`1.3/phase-17zz43-entry-warn`）。

### 17zz44 邮件验证链接在新标签页中取得注册人标签页的会话（2026-12-07，QuizBuks S-1：画板 S2 ② ⑥）

**缘由**：真实系统的走查中，新注册的发起方点验证邮件（新标签页）要输入密码、读到"已有人用此邮箱注册了账号"，验证后仍未登录，「继续申请」回到登录页。
原因：注册不建立会话；发起方入口的会话只在标签页中（`persistence: tab`）；D61 第 4 条在会话之外要密码。用过的链接要先点确认才说不能用。决策 D89（保留 D61、D43，不取代任何决策）；线内兼容；无迁移。

| # | 内容 |
|---|---|
| 17zz44-1 | `VerifyCheck` 另答 `ownSession`（会话中且为链接的用户时为真；匿名与别人的会话为假）；会话中的 `POST /api/auth/account/verify-email/own` 以绑定在请求者公钥上的令牌散列的证明（HMAC-SHA256）回答 `ownSession`（`MailTokens.heldBy`，只读）。`SignUpIT` 加两例（别的用户、换了公钥的证明、不是散列做密钥、未登录 401、用过后为假）。OpenAPI 快照与 `schema.d.ts`。10 §15.7 |
| 17zz44-2 | `@jabiz/client`：`requestVerificationHandoff` / `listenForSessionHandoff`（`auth/handoff.ts`：同源按入口的 `BroadcastChannel`，ask（公钥与证明，不含验证令牌）→ offer → take → give/fail/cancel，ECDH + AES-GCM 加密的刷新令牌，落地页取得会话后自己用掉链接，时限、只取第一个应答、每分钟至多 5 个请求，`admin` 与设备上的会话不参与）；`AuthProvider` 安装应答；`session.adopt`、`refreshSettled`。D89 |
| 17zz44-3 | `@jabiz/ui`：验证页打开即 `check`（不能用的链接当即说明），没有会话时向标签页要会话，取得即"已验证"、已登录；`SignUpForm signInAfter`。12 §14.2 |
| 17zz44-4 | 测试：Vitest `handoff.test.ts`（频道上没有验证令牌及其散列、证明与服务器的算法一致、偷听的证明换了公钥不成立、本人的标签页移交、别的用户的标签页不应答、两个标签页只有一个交出、没有标签页、密文、超时保留、`cancel`、重复与格式不对的消息、每分钟上限、`admin` 与设备不参与）；`blocks.test.tsx`（真实频道上的移交、用过的链接、`signInAfter` 三例）；`entry-options.test.tsx` 改为打开即检查 |

未包括：QuizBuks 开启 `signInAfter` 与真实流程的 e2e（同步后的合并 PR 中做）；平台的 e2e 没有会话在标签页中的示范入口（示范门户为 `device`），真实浏览器中的验证由 QuizBuks 的 `sponsor-verify.spec.ts` 覆盖。

**17zz44 状态**：开发中（`1.3/phase-17zz44-signup-session-handoff`）。

### 17zz45 缺省不寄的通知（2026-12-07，QuizBuks 画板 ㉚：学者的"答过的发起方"与"平台消息"缺省为关）

**缘由**：通知的偏好只记"关闭"，没有办法声明一种只寄给自己开启了的人的通知。决策 D90（不取代任何决策）；线内兼容；无迁移。

| # | 内容 |
|---|---|
| 17zz45-1 | core：`MailTemplate.Builder.offByDefault()`（只限列在偏好中的 NOTIFICATION）、`PushTemplate.Builder.offByDefault()`，`subscribedByDefault()`；旧的构造函数照旧为缺省开启。`MailTemplateTest`、`PushTemplateTest` |
| 17zz45-2 | runtime：偏好的读出（邮件与推送）没有选择时给出模板的缺省、删除的行视为没有选择；`SEC_MAIL_PREFERENCE_SET` / `SEC_PUSH_PREFERENCE_SET` 只写与缺省不同的选择；`DeliverMail`、`DeliverPush` 按"选择，否则缺省"跳过。18 §5.6、§5.7 |
| 17zz45-3 | 示范：`commerce.offers`（邮件与推送，门户，缺省为关；三语消息）。测试：`MailIT`（没有选择即跳过、开启后寄出、退订链接再关）、`PushIT`（列为关、开启后推送、再关）、`MailPreferencesIT` 的列出 |

未包括：QuizBuks 的"答过的发起方"与"平台消息"（同步后的 QuizBuks PR 中做）。

**17zz45 状态**：开发中（`1.3/phase-17zz45-off-by-default`）。

### 17zz46 应用自己画"完成注册"（2026-12-08，QuizBuks 画板 ㉟b：名字只问一次）

**缘由**：开户链接先经平台的"完成注册"问名字，学者 App 的欢迎页 ㉟b 又问一次。决策 D91（细化 D84 第 4 条）；线内兼容；无迁移，服务端不变。

| # | 内容 |
|---|---|
| 17zz46-1 | `@jabiz/ui`：`MailLinkPage` / `EmailLinkPanel` 的 `signUpForm(step)` 与 `signUpTitle`；`SignUpStep`（`email`、`error`、`complete(displayName, afterSignIn?)`），`afterSignIn` 在离开之前运行（第二步之后亦然），失败不拦页面。10 §15.19 |
| 17zz46-2 | 测试：`Continue.test.tsx`（应用的一步代替 `CompleteSignUp`、标题、地址、拒绝由应用显示且不运行 `afterSignIn`、开户后先运行再离开、它失败照常离开） |

未包括：QuizBuks 以 ㉟b 作这一步（同步后的 QuizBuks PR 中做，含真实流程的 e2e）。

**17zz46 状态**：开发中（`1.3/phase-17zz46-sign-up-form`）。

### 17zz47 退订后的撤销（2026-12-08，QuizBuks 画板 ㉚b：说出哪一类、哪个地址，"点错了，继续寄"）

**缘由**：退订链接只答 204，页面说不出退订了什么，误点无法撤销。决策 D92（细化 D35 第 4 条、D52 第 3 条、D55）；线内兼容（退订的答复由 204 改为 200 带正文）；迁移 `db/jabiz/V71`。

| # | 内容 |
|---|---|
| 17zz47-1 | `sys_mail_unsubscribe_link`（`MailUnsubscribeLink`，按令牌的 SHA-256）；`SEC_MAIL_PREFERENCE_SET` / `SEC_MAIL_ADDRESS_OPT_OUT` 的 `@Sensitive linkHash`：退订时记下，撤销时核对用户、模板与 `jabiz.mail.unsubscribe.undo-window`（缺省与上限 7 天）；同一用户与模板以命名锁排队；`ACCOUNT_ERASE` 删除用户的记录。18 §5.6 |
| 17zz47-2 | `POST /api/auth/mail/resubscribe`；两个接口答 200 `{displayName, address}`（地址遮蔽），按客户端地址限流（`jabiz.mail.unsubscribe.rate-limit.per-address`，60/小时） |
| 17zz47-3 | `@jabiz/ui` 的 `MailUnsubscribe`：名称与遮蔽的地址、`undo`、`children`、`render`；三种语言的消息。12 §12 |
| 17zz47-4 | 测试：`MailUnsubscribeUndoIT`（重复使用、期限、别的模板、别人的令牌、地址令牌、遮蔽、删除的账号）、`MailUnsubscribeLinkTest`、`SignUpRateLimitsTest`、`MailUnsubscribe.test.tsx`；既有退订的 IT 改为 200 |

**17zz47 状态**：开发中（`1.3/phase-17zz47-unsubscribe-undo`）。

### 17zz48 删除账号邮件的第一句（2026-12-08，QuizBuks 画板 ㉖d ㉖e ㉖f）

**缘由**：模板 `jabiz.auth.account-deletion` 的正文开头说"我们收到了删除此邮箱账号的申请"，而寄出链接时什么也没有申请：在链接的页面确认后才申请（10 §17.5、D62）。只改三种语言的缺省文字，占位符、链接与令牌不变；线内兼容（应用以 `MailText` 覆盖过的文字不受影响）。

| # | 内容 |
|---|---|
| 17zz48-1 | `mail.jabiz.auth.account-deletion.body` 的第一句（zh / en / ja）：有人要删除用这个邮箱登录的账号，点下面的链接，确认后才会申请删除 |

**17zz48 状态**：完成（#958）。

### 17zz49 分段控件的圆角与入口页的描边按钮（2026-12-09，QuizBuks 画板 ⑰c ⑯ ㉞ ㉟）

**缘由**：应用的主题把各级圆角都设为 0（QuizBuks Q34）时，`SegmentedControl` 也成了方角，画板画的是 12px 圆角的轨道、9px 的选项；`look="open"` 的入口页在暗色外观中把描边按钮（"用通行密钥登录""改用密码登录""重新发送""换一个邮箱"）填成灰色（主题描边按钮的 `dark:bg-input/30`），画板是不填充的描边；㉟ 的"改用密码登录"带锁的图标，画板只有文字。线内兼容：缺省与以前相同（后台的分段控件、卡片样式的入口页不变）。

| # | 内容 |
|---|---|
| 17zz49-1 | `@jabiz/ui` 的 `SegmentedControl`：轨道与选项的圆角取变量 `--segmented-radius` / `--segmented-item-radius`，缺省为主题的 `lg` / `md` 两级（与以前相同）。12 §12 |
| 17zz49-2 | `Button` 标出 `data-variant`；`look="open"` 的入口页中描边按钮不悬停时不填充（亮暗相同）；"继续"寄出一步的"改用密码登录"去掉图标。12 §13.1 |
| 17zz49-3 | 测试：`segmented-control.test.tsx`（缺省与变量的类、选项不再单侧方角）、`entry-open.test.tsx`（寄出一步的描边按钮、无图标、axe） |

**17zz49 状态**：开发中（`1.3/phase-17zz49-segmented-entry-outline`）。

### 17zz50 邮件链接页与登录回来的页面照画板（2026-12-09，QuizBuks 画板 ㉟e ㉟g ㉟h ㉟j ㉟k ㉟l ㉟m，v197；㉟e ㉟m 为 v249）

**缘由**：在真的 jar 上逐页对照 QuizBuks 学者画板（P7，`docs/quizbuks/plans/P7-maillink-legal.md`）：验证邮箱的页面没有地址、按钮是绿色、确认后是提示框且回到首页；
按"登录"之后只是按钮变灰；第三方回来时两条灰条；句子里把按钮上的"用 Google 继续"当作提供方的名字；通行密钥确认页的按钮带图标；重设链接用不了时是零散的文字链接。
线内兼容：新参数缺省关闭，接口只加字段。

| # | 内容 |
|---|---|
| 17zz50-1 | 验证邮箱的 `check`（匿名与已登录）答 `email`（`@Sensitive(returned = true)`，决策 D93）；`@jabiz/client` 的 `checkVerificationLink` 给出 `email`。10 §15.7 |
| 17zz50-2 | `VerifyEmailPanel`：`verifiedSign` 时的地址（检查前灰条；缺省不显示，发起方 S2 ② 的文字不变）、主按钮、页底 `account.verifyNotYou`；`verifiedPath`、`verifiedSign`；`ContinueTo` 的 `main`；`look="open"` 也画标题的图标。12 §14.2 |
| 17zz50-3 | `EmailLinkPanel` 按下后"正在登录…"、地址与三条灰条；`OidcCallback` 三条灰条、提供方名按 `kind`（`oidcProviderName`）；通行密钥确认按钮去掉图标；重设链接失效时"发送链接"为整行按钮 |
| 17zz50-5 | ㉟e ㉟m 照 v249（保留 D54、D36 第 5 条）：链接登录页的当天文字与 `{{device}}`、按钮下的 `emailLink.clickNote`；重设密码的 `resetSignIn`（✓、地址、其他设备已退出、"去登录"）与 `handSignInAddress` / `takeSignInAddress`，`SignInForm` 以交来的地址打开密码一步。12 §14.2 |
| 17zz50-4 | 测试：`SignUpIT`（两个 `check` 答地址、操作记录中没有）、`maillink-boards.test.tsx`、`EmailLink.test.tsx`、`blocks.test.tsx`（OidcCallback）、`Passkeys.test.tsx`、`Continue.test.tsx`（交来的地址） |

**17zz50 状态**：已合并（#968）。

### 17zz51 登录页与"去邮箱点链接"的余下差异（2026-12-09，QuizBuks 画板 ㉞ v144、㉟ v197）

**缘由**：在真的 jar 上逐页对照 QuizBuks 学者画板（P12）：㉞ 的通行密钥在"继续"下面、与邮箱之间没有"或"；㉟ 没有"打开邮箱"（地址的域名不是已知的网页邮箱时不显示）、多了一行标志与名字、标题行没有 ✉。
深色下描边按钮是灰底、㉟"改用密码登录"带锁与底色已由 17zz49 修好，本阶段只核对；"用其他账号登录"的关联按钮写成"关联 用 Google 继续"。线内兼容：新参数缺省关闭，原有呈现不变。

| # | 内容 |
|---|---|
| 17zz51-1 | `SignInForm` 的 `orDivider="form"`："或"在地址（或密码）表单与它前后的登录方式之间，通行密钥也算，只此一条（提供方不再画自己的"或用以下方式"），相邻的提供方与通行密钥是一组等距的按钮（`sign-in-pills`）（缺省照旧只在密码前、前面有通行密钥以外的方式时）；`passkeyIcon="person"`：通行密钥按钮的图标为带钥匙的人（缺省指纹）。12 §14.2 |
| 17zz51-2 | `SignInForm` 的 `sentStep`（`brand: false` 手机与平板（`lg` 以下）不画标志与名字的一行，名字仍是读屏的 h1；`sign` 标题行画 ✉；`mailboxIcon: false` "打开邮箱"只有文字；`spamAtFoot` "没收到？"一行在手机的页底（画板核对 2026-12-09））；`EntryLayout` 的 `brandOnPhone`；`titleIconInline` 也用于 `mail`；`MailSent` 的 `mailboxIcon`。12 §14.2 |
| 17zz51-3 | `mailAppUrl` / `mailboxOrMailApp`：不认识的域名在 iPhone、iPad 上开"邮件"（`message://`，iPad 以触屏识别）、在 Android 上开缺省的邮件 App（`APP_EMAIL` 的 intent），电脑上没有；网页邮箱照旧在新标签页、App 在本页打开。12 §14.2 |
| 17zz51-4 | `LinkedIdentities` 的句子与按钮用品牌名（"关联 Google"，`oidcProviderName`，提供方的 `label` 是登录按钮上的"用 Google 继续"），轮廓按钮（关联、解除）暗色下不填底色（画板核对 2026-12-09）；`oidcProviderName` 导出、也接受关联的账号。12 §14.2 |
| 17zz51-5 | 测试：`entry-leftovers.test.tsx`（两种顺序的"或"只有一条、按钮一组、只有通行密钥、缺省不变、图标、发出页的三项与缺省、手机的邮件 App、`mailAppUrl`）、`LinkedIdentities.test.tsx`（品牌名、暗色不填底色）、页底的"没收到？"；示范门户用 `orDivider="form"` 与 `mailboxOrMailApp` |

**17zz51 状态**：开发中（`1.3/phase-17zz51-entry-leftovers`）。

### 17zz52 7 位账号的遮蔽显示末 3 位（2026-12-09，QuizBuks 画板 ⑰b、⑯）

**缘由**：`MaskStyle.LAST4` 对短于 8 个字符的值整体为 `****`，日本的 7 位银行账号在学者的收款方式 ⑰b 显示「普通 ****」，画板是「普通 ****567」；钱包 ⑯ 的「尾号」同样。线内兼容：8 个字符及以上的输出不变。

| # | 内容 |
|---|---|
| 17zz52-1 | `LAST4` 对正好 7 个字符的值显示末 3 个字符（Java 与 SQL 两种形式，始终至少 4 个字符不显示）。10 §13.1、决策 D94 |
| 17zz52-2 | 测试：`MaskedFieldTest`（长度 4–12 的读取与审计形式、SQL 形式）、`MaskedFieldIT`（数据库与 Java 逐值比对含长度 4–12 与非 ASCII；7 位账号的读取、历史、审计、模板与数据导出） |

**17zz52 状态**：开发中（`1.3/phase-17zz52-short-account-mask`）。

### 17zz53 只开邮件链接的入口也显示请求链接的时刻与浏览器（2026-12-09，QuizBuks 发起方画板 S2 ⑤）

**缘由**：S2 ⑤ 写「这个链接是 12:58 从 Chrome 请求的」；`EmailLinkPanel` 只在开启 `unified-sign-in` 的入口上调用 `email-link/check`，发起方入口只开 `email-link`。不为发起方开"继续"（会改变注册）。线内兼容：不改接口。

| # | 内容 |
|---|---|
| 17zz53-1 | `EmailLinkPanel` 在开启 `email-link` 的每个入口上载入时调用 `check`（试运行）；没有"继续"的入口只显示请求的时刻与浏览器，其余照旧，登录仍在按钮之后；用不了的链接载入时即说。10 §15.11、决策 D95 |
| 17zz53-2 | 测试：`EmailLinkIT`（只开 `email-link` 的入口：有效、用过、过期的链接，`check` 不使用令牌、不开户）、`EmailLink.test.tsx`、`Continue.test.tsx` |

**17zz53 状态**：开发中（`1.3/phase-17zz53-email-link-origin`）。

### 17zz54 入口表单的余下差异、入口自己的登录链接有效期、上次改密码的时刻（2026-12-10，QuizBuks 发起方画板 S1b ③、S2 ③ ⑥、S38 ①）

**缘由**：发起方走查 B-3、B-5（P26）中只有平台能改的几处：注册页空着提交时说"请输入**新**密码"、名字不检查（S1b ③）；重设密码的链接无效时仍是表单而不是"这个链接不能用了"的卡片（S2 ③）；
发起方的登录链接 30 分钟、学者的 15 分钟（S2 ⑥，全局一个值做不到）；账户页的"10月3日改过"（S38 ①，平台不记时刻）。线内兼容：只加可选配置、可选属性与答复字段。

| # | 内容 |
|---|---|
| 17zz54-1 | `jabiz.security.entries.<入口>.email-link-ttl`（缺省全局 `jabiz.security.email-link.ttl`；正、至多 24 小时）；平台登录链接的令牌按入口的值到期，`/api/auth/entries/{名}` 的 `emailLinkTtlSeconds` 为入口的值。10 §15.11、决策 D96 |
| 17zz54-2 | `SignUpForm`：`passwordLabel="password"` 时空密码说 `login.passwordRequired`（`NewPasswordFields` 的 `requiredMessage`）；`nameRequired` 时名字必填（`signUp.displayNameRequired`）。12 §14.3 |
| 17zz54-3 | `PasswordResetConfirm` 照 `invalidLink="signIn"`：用不了的链接只给"回到登录"（标题 `account.invalidTitle`，同其他邮件链接页）。12 §14.3 |
| 17zz54-4 | `SecUser.passwordChangedAt`（迁移 V72），设定密码的流程写入、接管与删除账号时清除；`GET /api/auth/me` 与 `@jabiz/client` 的会话给出它。10 §15.20、决策 D97 |
| 17zz54-5 | 测试：`SignInEntriesTest`、`EmailLinkIT`（两个入口各自的有效期、入口信息）、`AccountPasswordIT`、`PasswordResetIT`、`entry-forms-17zz54.test.tsx` |

**17zz54 状态**：开发中（`1.3/phase-17zz54-entry-forms`）。

### 17zz55 首发不再要运维以指纹确认管理员的角色（2026-12-12，需求方在 staging 实测后决定）

**缘由**：首发的等人阶段，使人成为管理员的角色要运维从日志取 12 位指纹、写进 `JABIZ_FIRST_LAUNCH_CONFIRM_ADMINS` 再重启才授予。需求方认为只多手续，决定去掉（决策 D98）。线内兼容：只删去一个设置，旧部署留着它照常启动。

| # | 内容 |
|---|---|
| 17zz55-1 | `GrantPlan`：去掉 `AwaitConfirmation` 与 `fingerprint`；管理员的角色同样在接受邀请并绑定二次验证后授予，仍排在一轮的最后、在自己的事务中（`x` 选项）。23 §8、决策 D98 |
| 17zz55-2 | `WaitingSettings`：删去 `jabiz.first-launch.confirm-admins`；仍设着时启动警告一次"已不再使用"。`FirstLaunchWaiting` 不再写"待确认"的日志 |
| 17zz55-3 | 文档：09 D98（D83 剩余风险注明）、23 §8、`docs/guide/first-launch.md`、`CLAUDE.md`「首发配置」 |
| 17zz55-4 | 测试：`GrantPlanTest`、`WaitingSettingsTest`、`FirstLaunchWaitingIT`（管理员的角色在接受并绑定后的下一轮即授予；留着旧设置照常启动）、`FirstLaunchHandoverIT` |

**17zz55 状态**：开发中（`1.3/phase-17zz55-first-launch-no-fingerprint`）。

### 17zz56 应用测试分四片、时间表取几次运行的平均（2026-12-12，QuizBuks 的 PR 一再撞上 40 分钟时限）

**缘由**：QuizBuks 的 PR #1035、#1039、#1040、#1042 各有一片在 40 分钟时被取消，重跑即通过。查 #1042（run 48964234197）的三片结果：没有挂住的测试，
各片测试 28–35 分钟（类的时间 1 049–1 430 秒，另有每个 IT 类约 4.7 秒在类之外），合计约 96 分钟（562 个类），11 月初分片时是 43–45 分钟；
同一片在另一台机器上慢到 1.35 倍（第 3 片取消时已跑 37 分钟，重跑 28 分钟；各片实测与时间表之比 0.85–1.18）。12 月 11 日刚重生成过时间表，
三片按表已均衡，余量却只剩几分钟，机器稍慢即超时。

| # | 内容 |
|---|---|
| 17zz56-1 | `ci.yml` 的 `build-application-shard`：三片 → 四片（`-Pjabiz.test.shard=<i>/4`），时限仍为 40 分钟（每片约 24 分钟的测试，慢 1.35 倍也在时限内）；汇总的必需检查 `build-application` 不变 |
| 17zz56-2 | `tools/ci/test-timings.py` 接受几个运行的结果目录（每个目录是一次运行各片的 `TEST-*.xml`），一个类取它出现的各次的平均；`tools/test/test-timings.test.sh` 加用例 |
| 17zz56-3 | 文档：`CLAUDE.md` 第 6 节、17 §2 |

**验收**：`tools/test/test-timings.test.sh` 通过；同步到 `1.3/quizbuks` 的 PR（带以几次运行的平均重生成的 `test-timings.txt`）四片都绿、各在 30 分钟左右以内。

**17zz56 状态**：开发中（`1.3/phase-17zz56-four-test-shards`）。

### 17zz57 界面语言跟着人的选择走，界面与邮件语言合为一个设定（决策 D99）

需求方 2026-12-13 在 staging 实测：选了日语、收到日语邮件，在手机上打开邮件中的登录链接却是英文界面。原因：界面语言只在各浏览器的 `localStorage`、登录后从不应用账号的语言、链接不带语言、首次只看浏览器语言；邮件链接开户取打开链接的浏览器的语言。
需求方决定：首次按国家（中国中文、日本日语、其他英语），选过之后各处严格按选择；界面语言与邮件语言合为一个设定（取代 D49 第 3、6 条）。

| # | 内容 |
|---|---|
| 17zz57-1 | `@jabiz/client`：语言带来源（`guess` / `choice` / `saved`，`i18n/choice.ts`）；首次以 `GET /api/client/region` 猜、`languageReady()`；URL 的 `ui` 算选择并从地址中去掉；`changeLanguage` 登录中即保存到账号；`syncAccountLanguage()` 由 `AuthProvider` 在会话认出用户后调用（未登录时的选择优先并保存，否则显示账号的）；`setMailLanguage` 也改界面语言；`mailLanguageOffer` 废弃 |
| 17zz57-2 | `@jabiz/ui`：`MailPreferences` 撤下邮件语言的选择，改为说明邮件随界面语言；`offerMailLanguage` 废弃；通用后台顶栏不再询问；通用后台与示范门户的 `main.tsx` 渲染前等 `languageReady()` |
| 17zz57-3 | 服务端：`MailRenderer` 给进入入口前端的链接（`{entryUrl…}`）加 `ui=<邮件的语言>`（含改过的文字与预览）；`MailMessageParams` 给出邮件的语言；`EMAIL_LINK_OPEN` 开户取它（所有入口） |
| 17zz57-4 | 测试：`choice.test.ts`、`account.test.ts`、`AuthContext.test.tsx`、`MailPreferences.test.tsx`、`AccountSecurityPage.test.tsx`、`MailRendererTest`、`EmailLinkIT`；e2e 以浏览器的选择为中文运行（`e2e/language.ts`），`mail-preferences.spec.ts` 改为切换即改账号语言 |
| 17zz57-5 | 文档：决策 D99（D49 第 3、6 条注明被取代）、12 §10 / §12、18 §5.6、10 §1 / §15.11、`docs/guide/app-spa.md`、`CLAUDE.md` |

**验收**：首次访问按国家显示；登录后显示账号的语言，未登录时选的语言在登录时存入账号；登录中切换即改邮件语言；邮件中进入前端的链接带 `ui`，在另一个浏览器打开即是邮件的语言；邮件链接开的账号取请求时的语言。

**17zz57 状态**：开发中（`1.3/phase-17zz57-lang-follows-choice`）。

### 17zz58 第三方登录按钮的文字跟着界面语言变（决策 D99 的补漏）；入口页的手机窄边距

需求方 2026-12-14 在 QuizBuks 的学者登录页发现：界面是 English，「Googleで続ける」等三个第三方登录按钮却是日语，只有通行密钥是英文。原因：按钮文字由服务端按请求的 Accept-Language 给出（`OidcController.providers`），Accept-Language 随界面语言（17zz57），但 `useOidcProviders` 只在挂载时取一次，在页面上换语言之后不再重取。

| # | 内容 |
|---|---|
| 17zz58-1 | `@jabiz/ui`：`useOidcProviders` 以当前界面语言为依赖，换语言即重取；重取期间仍显示原来的列表，旧语言的迟到应答丢弃。登录、注册、`LinkedIdentities`、`OidcCallback` 都用它 |
| 17zz58-2 | 测试：`oidc-language.test.tsx`（换语言后按钮文字改变、旧语言的迟到应答不覆盖新的、`LinkedIdentities` 的关联按钮随之改变） |
| 17zz58-3 | `EntryLayout` 的 `open` 样式加选项 `compactPhone`（缺省关闭，与之前相同）：手机上表单栏左右各 24px、标志与名称一行靠左（QuizBuks 画板 ㉞；原为 38px、居中，原型核对 #1063 时指出的偏离）；12 §14.5；测试 `entry-compact-phone.test.tsx` |

**验收**：在登录页把界面从日语换成英语，第三方登录按钮随即变成英文；关联账号页同样。开启 `compactPhone` 的入口页在 360、390 宽下表单栏距两边 24px、品牌行靠左；不开启的页面不变。

**17zz58 状态**：已合并（#1066）。

### 17zz59 入口页的手机页脚改为整行

QuizBuks 原型核对 #1069 时指出：开启 `compactPhone` 的入口页，页底的「帮助 用户条款 隐私政策」仍是一排小字链接，而画板 ㉞g（v267，需求方 2026-12-14 确认）与 ㉖+、②c 一样，每个链接各占一整行。

| # | 内容 |
|---|---|
| 17zz59-1 | `EntryLayout` 的 `open` 样式在 `compactPhone` 时，手机上（窄于 `lg`）页脚的链接各占一整行：高 44px、左右 24px、14px、行间细线，上面 8px 的底色带；外观按钮（圆形、带细边）单独一行靠右，在最后。宽屏与不开启 `compactPhone` 的页面不变；12 §14.5 |
| 17zz59-2 | 测试 `entry-footer-rows.test.tsx`（不开启时仍是一行；开启时链接成行、外观一行靠右且在最后；axe） |

**验收**：开启 `compactPhone` 的入口页在 360、390 宽下，页脚三个链接各一整行、外观按钮在下面靠右；宽屏与其他入口页不变。

**17zz59 状态**：已合并（#1071）。

### 17zz60 二维码积木

QuizBuks 的运营商页（画板 O1）要在后台扩展中显示推送码的二维码并下载 PNG 去印刷；扩展只能引用 `@jabiz/admin`，平台没有二维码组件（只有二次验证页内部用 `qrcode` 画的 canvas）。各应用不应各写一份。

| # | 内容 |
|---|---|
| 17zz60-1 | `@jabiz/ui` 的 `QrCode`（`@jabiz/admin` 照旧整体再导出）：只在浏览器中由值画出（不向服务器发任何东西），SVG 图片、四个模块的静区、亮暗两种外观都是白底黑码加细边；`label` 是图片的可读名称；画出之前是同样大小的灰色占位，值不能做成二维码时在原处说明；给出 `download`（文件名）即在下面加"下载二维码图片"按钮，存为 1024px、最高纠错级别的 PNG；另导出 `qrCodeImageUrl`、`qrCodePng`、`qrCodeFileName`。文案在命名空间 `ui`，三种语言；12 §12 |
| 17zz60-2 | 示范：`app` 的后台扩展"库存概览"按仓库筛选时显示货架标签（扫码打开该仓库的库存，`?warehouse=`），可下载 PNG |
| 17zz60-3 | 测试 `qr-code.test.tsx`（图片与名称、占位、值改变时不显示旧码、下载的文件名与 PNG 大小、语言、不能生成与保存失败、axe 亮暗）；扩展的 `StockOverviewPage.test.tsx`（标签与地址、从地址打开即筛选、axe） |

**验收**：扩展只引用 `@jabiz/admin` 就能显示二维码并下载 PNG；亮暗两种外观都过 axe；Web 接口不变（不需要更新 OpenAPI 快照）。

**17zz60 状态**：开发中（`1.3/phase-17zz60-admin-qr-code`）。

### 17zz61 模板中调用者的语言

QuizBuks 的学者在英文界面下看到中文的发布名（发起方主页的往来）：模板读原文，取哪种语言由各页面自己传 `:languages` / `:language`，规则各不相同，约 50 个模板根本不带语言。请求已带 `Accept-Language`（`@jabiz/client` 按界面语言发送，D99），平台也已解析，但模板读不到。

| # | 内容 |
|---|---|
| 17zz61-1 | 保留参数 `:__language`：模板不声明即可使用（`TemplateChecks.LANGUAGE_PARAMETER`），`AdvancedQueryExecutor` 用到它时绑定为请求的语言（支持的语言，否则缺省语言）；调用者传入即 400 `UNKNOWN_FIELD`；经模板 API、公开模板、`RunTemplate`、导出与签发都一样（同一执行器）；05 §4 |
| 17zz61-2 | 测试：`TemplateChecksTest`（不声明可用、声明仍是保留名）；`QueryTemplateApiIT`（ja、zh-CN、en-GB 与不支持的 fr，调用者不能给出） |

**验收**：模板以 `:__language` 读到观看者的语言而不必声明参数、页面不必传；Web 接口不变（不需要更新 OpenAPI 快照）。

**17zz61 状态**：开发中（`1.3/phase-17zz61-template-language`）。

### 17zz62 匿名访客流程

QuizBuks 的公开页（B11）要让未登录的访客向 AI 顾问问几个问题。公开访问只读（D17），匿名写入只有公开计数器，应用不能自写匿名接口。决策 D100。

| # | 内容 |
|---|---|
| 17zz62-1 | core：用途 `ProcessAccess.PUBLIC_VISITOR` 与 `pb.publicVisitor()`（权限 `public-process.<流程>` 由声明加上）、`PublicVisitorCaller`（操作人 `public-visitor`）、错误码 `IDEMPOTENCY_KEY_NOT_ACCEPTED`、`PUBLIC_BODY_TOO_LARGE`（三语） |
| 17zz62-2 | runtime：`POST /api/public/processes/{流程}`（`PublicVisitorProcessController`：只找最新的 `publicVisitor()` 流程否则 404、拒收幂等键、按流程限流、正文上限 413、`no-store`、观测 `jabiz.public_visitor.process`）；`PublicAccessWebFilter` 放行 POST（另需 `jabiz.public.visitor-processes.enabled`，缺省关，其他方法 405）；执行器、`ProcessChecks`、`JobChecks`、`ImportChecks` 与 `appProxy()` 并列拒绝 |
| 17zz62-3 | 启动检查：限流须有 `per-address` 与 `per-instance`、不能有 `per-user` / `per-tenant` / `per-visitor`（`ProcessAdmissionChecks`）；权限恰是自己的、不声明替代权限 / 二次验证 / 已验证邮箱 / `actsOn`，启动外部作业给出警告（`PublicVisitorProcesses`，类别 `PUBLIC_VISITOR`） |
| 17zz62-4 | `@jabiz/client` 的 `runPublicProcess`（不带凭据、带界面语言）；示范 `DEMO_PUBLIC_SHIPPING_QUOTE`（只计算，`application.yml` 中两种限流并开启） |
| 17zz62-5 | 测试：`PublicVisitorProcessIT`（运行与操作人、令牌不改变调用者、无 Cookie 与 CORS、校验、幂等键、413、405 与 404、流程接口 403、按地址 429）、`PublicVisitorProcessOffIT`、`PublicVisitorProcessesTest`、`ProcessAdmissionChecksTest`、`ProcessAccessRulesTest`、`publicProcess.test.ts` |
| 17zz62-6 | 文档：09 D100、06 §8–§9、10 §15.10 与 §15.21、15 §5 与 §11、根 CLAUDE.md |

**验收**：只开公开读取的应用没有新入口；声明了 `publicVisitor()` 而缺少两种限流的应用启动失败；访客经 `runPublicProcess` 运行流程、操作记录的操作人为 `public-visitor`；流程接口与子流程都不能运行它。
`/api/public/**` 不在 springdoc 的文档中（与公开计数器相同），OpenAPI 快照不变。

**17zz62 状态**：开发中（`1.3/phase-17zz62-public-visitor-process`）。

### 17zz63 入口页内容变化时不跳动

需求方 2026-12-19：登录与注册切换时页面抖动很大，内容一变元素就跳动、容器变大小。入口页的卡片与表单栏在宽屏上垂直居中，内容变高即上下跳；`panel` 的品牌栏被高的卡片撑高，那句话跟着移动；`brandOnPhone={false}` 的一步去掉了品牌行，表单栏上移；字段的错误行出现时把下面的字段与按钮推下去。

| # | 内容 |
|---|---|
| 17zz63-1 | `EntryLayout`：宽屏的卡片（`panel`）与表单栏（`open`）从固定位置开始，不垂直居中；`open` 的 `mark` 仍在页面中居中；`panel` 的品牌栏一屏高、`sticky`；12 §14.6 |
| 17zz63-2 | `brandOnPhone={false}` 的行在窄屏上占位而不可见，名称另以只给读屏的 `h1` 给出 |
| 17zz63-3 | `fieldMessages="reserved"`（缺省 `shown`）：`AuthField`（字段名在上方）每个字段下预留一行错误 |
| 17zz63-4 | 测试 `entry-steady.test.tsx`；`entry-leftovers.test.tsx` 改为占位的品牌行 |

**验收**：同一入口的各步、标签与错误出现时，表单的卡片或栏的上沿不动；预留错误行时错误出现不移动下面的字段与按钮；缺省的 `fieldMessages` 与之前相同；Web 接口不变（不需要更新 OpenAPI 快照）。

**17zz63 状态**：开发中（`1.3/phase-17zz63-entry-no-jump`）。

### 17zz64 "账号已存在"页的登录链接带入口前缀

来源：需求方 2026-12-19（QuizBuks 学者端 `/taker/`，日文）：用 Google 登录而邮箱已是以前用邮件登录的账号（`OIDC_ACCOUNT_EXISTS`，㉟k），点"给 地址 发登录链接"后显示"项目「to」的值不正确"，链接没有寄出。
`OidcCallback` 把路由的返回路径（`/p/7`）原样作为 `to`，服务器（D54）只收入口 `app-path` 之内的路径（`/taker/p/7`）；示范的 `admin` 入口在 `/`，所以没有测出来。兼容的修复。

| # | 内容 |
|---|---|
| 17zz64-1 | `@jabiz/ui` 的 `OidcCallback` 新增 `hrefOf`（同 `SignInForm`）：寄出登录链接的 `to`（及替换的 `requestLink` 收到的地址）为 `hrefOf(返回路径)`；记下的返回路径只取一次，重寄与"再试一次"沿用它（原先第二次落到 `fallbackPath`）；`start` 照旧收路由的路径 |
| 17zz64-2 | 通用后台 `OidcCallbackPage`（`VITE_BASE=/admin/` 时）与示范门户（`/portal/`）传 `hrefOf` |
| 17zz64-3 | 测试：`blocks.test.tsx`（`/portal/` 下寄出的 `to` 带前缀、被拒后重寄仍是同一路径）、`OidcCallbackPage.test.tsx`（`/admin` 基路径）；服务器一侧 `EmailLinkIT` 已断言门户入口拒收 `/p/1`、接受 `/portal/p/123`，不另加 |
| 17zz64-4 | 查过的其他调用：`SignInForm`（邮件链接与 `EmailLinkForm` 已用 `hrefOf`）、`EmailLinkPanel`（`to` 取自链接、已在 `app-path` 之内）、`OidcButtons` / `LinkedIdentities` 的 `start`（返回路径只记在本标签页，不发给服务器）、`MailLinkPage` 与加入入口（不发送路径）；`to` 是接口中唯一由前端给出的返回路径（`EmailLinkRequest`） |
| 17zz64-5 | 文档：12 §14、`docs/guide/app-spa.md` |

**17zz64 状态**：开发中（`1.3/phase-17zz64-oidc-link-to`）。

### 17zz65 页内标签的数字出现时标签不移动

需求方 2026-12-19、12-20（QuizBuks 布局跳动审查）：页面切换状态时什么都不许移动、变大小。`PageTabs` 的数字（徽标）在标签的文字流里：数字读到时标签变宽、文字（`label` 时与指示条）移开、后面的标签右移；数字从 9 变 10 时也一样。把数字悬在标签外不够：`99+` 加间距约 39px，大于标签左右的 16px（`fill` 时 8px），会盖住下一个标签的文字。兼容的修复。

| # | 内容 |
|---|---|
| 17zz65-1 | `PageTab.badge` 可为 `null`（有数字、还没读到）；有数字的标签（`badge` 不是 `undefined`）总是留出数字的位置，宽同 `99+`，数字为 0、`null` 或读到之后标签的大小与文字的位置都不变；没有数字的标签不留；12 §13 |
| 17zz65-2 | `indicator="label"`：指示条只在文字下面（原来连同数字） |
| 17zz65-3 | 测试 `page-tabs.test.tsx`（两种外观：`null`、0、5、120 时除数字外 DOM 相同；没有数字的不留位置；axe） |

**验收**：带数字的标签在数字读到、变化与归零时宽度与文字位置不变；不带数字的标签与以前相同；Web 接口不变。

**17zz65 状态**：已合并（#1187）。

**17zz65b**（2026-12-20，修复）：留位置的 `99+` 原是一段隐藏的文字，虽不显示、不进可访问的名字，却在链接的 `textContent` 里（「待确认」读成「待确认99+2」，应用按文字核对标签的测试因此失败）。改为生成内容（`after:content-['99+']`，`aria-hidden`）：宽度不变，标签的文字只有名字与数字；`page-tabs.test.tsx` 核对 `textContent`。分支 `1.3/phase-17zz65b-badge-sizer-text`。

### 17zz66 邮件链接开户的最后一步设密码

需求方 2026-12-22「确认，开始开发」（QuizBuks 学者画板 ㉟b2）：经邮件链接注册的新用户在"完成注册"一步同时设密码，否则下次停在从未设过的密码上；经 OIDC 注册的不问。决策 D101（细化 D84 第 4 条、D91 第 2 条）。兼容的新增，缺省关闭。

| # | 内容 |
|---|---|
| 17zz66-1 | 入口配置 `sign-up-password`（缺省 false，须开启 `unified-sign-in`，启动检查 `SECURITY`）；`GET /api/auth/entries/{name}` 答 `signUpPassword`；10 §15.19 |
| 17zz66-2 | `POST /api/auth/email-link/confirm` 增加 `@Sensitive` 的 `password`：开户链接在入口要求时必填，规则同重设密码，缺少或不合格 400（令牌不消费）；BCrypt 在 `HashPasswordStep` 中、与开户同一事务；登录与加入链接忽略 |
| 17zz66-3 | `@jabiz/client`：`EmailLinkSignUp.password`、`EntryInfo.signUpPassword`；`@jabiz/ui`：`SignUpStep.password` / `complete(…, 密码)`、`CompleteSignUp` 的新密码栏；12 §14 |
| 17zz66-4 | 测试：`UnifiedSignInIT`（设上密码并能以密码登录、太短或缺少 400 且链接仍可用、名字仍先于密码、不进记录、登录链接忽略、未开启的入口不变）、`OidcProvisionIT`（OIDC 开户不设密码）、`SignInEntriesTest`、`Continue.test.tsx`；OpenAPI 快照 |

**验收**：开启的入口上新地址开户后即能以邮箱和密码登录；未开启的入口与 OIDC 开户与以前相同；密码不进记录。

**17zz66 状态**：开发中（`1.3/phase-17zz66-sign-up-password`）。

### 17zz67 手机上的入口页一屏放下

需求方 2026-12-22「确认，开始开发」（QuizBuks 学者画板 ㉞2，v298）：手机上的登录页一屏放下，外观与语言放在标志那一行的右边，页脚的链接一行；语言的按钮在三种语言中一样大（需求方不接受随语言变宽的按钮）。
兼容的新增，缺省关闭（语言按钮的固定大小除外，见 17zz67-3）；12 §14.5。

| # | 内容 |
|---|---|
| 17zz67-1 | `EntryLayoutProvider`（或页面）`phoneControls="brandRow"`（缺省 `apart`）：只对 `open` + `compactPhone`、窄于宽屏布局时，外观（34px 圆形描边按钮）与语言放在标志与名称一行的右边（一行 44px，间距 8px，标志 28px，名称 17px 一行），不再有上面单独的一行与页脚的外观一行；宽屏不变 |
| 17zz67-2 | `phoneFooter="row"`（缺省 `rows`）：只对 `compactPhone`、窄屏，页脚的链接一行，在表单栏的左右边距之内，每格按字宽（左右各 8px），两端对齐边距、格间距相等，52px 高、上面一条细线、12px；文字只在自己的换行处（`\n`）分行 |
| 17zz67-3 | 模板的语言按钮（`select`）在所有样式中固定 96×34：名字在箭头左边的格子里居中，13px / 600，箭头 14px，圆角为胶囊；换语言时箭头与边缘都不动 |
| 17zz67-5 | 统一"继续"的表单：入口页 `fieldMessages="reserved"`、字段名在上方时，地址下面那句话（`fieldHint`）放进该字段的那一格（`data-slot="entry-field-slot"`，`data-testid="continue-field-hint"`），出错时错误在同一格代替它，下面什么都不动；不是邮箱地址的样子（无 @、无带点的域名、含空格）即在字段下说「请输入正确的邮箱地址」（`account.emailInvalid`），不寄链接 |
| 17zz67-4 | 示范门户 `?look=fit`（`open` + `compactPhone` + 两个新选项）；测试 `entry-phone-fit.test.tsx`（缺省、开启、宽屏、`brandOnPhone={false}`、页脚一行、语言按钮、axe）、门户 `App.test.tsx`；`Continue.test.tsx`（同一格、不寄出） |

**验收**：缺省时与以前相同（语言按钮除外：大小固定）；开启时窄屏上外观与语言在标志一行的右边、页脚一行；宽屏不变。

**17zz67 状态**：开发中（`1.3/phase-17zz67-entry-fit`）。

### 17zz68 首发发布职责分离规则（D102）

需求方 2026-12-24「甲，改成自动打开」（QuizBuks 改为按职责分开的账号）：首发可以发布应用列出的职责分离规则，审批人限额照旧不行。兼容的放宽：应用不列出职责分离规则时与以前相同。

| # | 内容 |
|---|---|
| 17zz68-1 | 决策 D102（修订 D82 的"参数初值发布另限"）；`FirstLaunchCheck.PUBLISHABLE_ENTITIES` 加 `SysSodRule`，拒绝的说明改为"只限参数、审批规则与职责分离规则"；`FirstLaunchHandler.publishableControlKeys` 的说明 |
| 17zz68-2 | 测试 `FirstLaunchPowersIT`：本次运行由系统提议、应用列出的职责分离规则被发布；未列出的被拒；审批人限额照旧被拒 |
| 17zz68-3 | 设计 23 §（首发的三项能力）与运维指南 `docs/guide/first-launch.md` |

**验收**：首发能发布应用列出的职责分离规则；未列出的规则与审批人限额被拒；其他应用不受影响。

**17zz68 状态**：开发中（`1.3/phase-17zz68-first-launch-sod`）。

### 17zz69 第二步的挑战过期时如实说明（D103）

staging 2026-12-23：设置两步验证的页面放了约 33 分钟后输入正确的码，`POST /api/auth/challenge/enroll/confirm` 因挑战过期答 401 `LOGIN_FAILED`，
页面在旧的二维码下显示"用户名或密码错误"。兼容的修复：新增错误码，其他拒绝不变。

| # | 内容 |
|---|---|
| 17zz69-1 | 决策 D103；runtime `JwtService.InvalidTokenException.expired()`（签名、类型、签发者都对、只是过期）；`MfaController`、`PasskeyController` 的挑战答 401 `CHALLENGE_EXPIRED`；core `PlatformErrorCodes.CHALLENGE_EXPIRED` 与三种语言的消息 |
| 17zz69-2 | `@jabiz/client` 的 `SignInStep` 带 `expiresAt`（`challengeExpiresAt`）与 `receivedAt`，`keepSignInStep` 一并保存；`@jabiz/ui` 的 `SignInForm`（属性 `now`）在到期时或收到 `CHALLENGE_EXPIRED` 时把第二步与绑定换成"这一步已超过 N 分钟，请重新登录"与"重新登录"（保留用户名）；`EmailLink` 的第二步收到它时说明并给出重新发送链接 |
| 17zz69-3 | 测试 `JwtServiceTest`（只有真的令牌才算过期）、`MfaIT`（验证、绑定确认与通行密钥的过期挑战答 `CHALLENGE_EXPIRED`，改过的令牌照旧 `LOGIN_FAILED`）、`challenge-expiry.test.tsx`（到期、页面回到前台、每秒检查、服务器的答复、未知时长、续上的步骤、设备时钟不准、中日文、axe）、e2e `mfa.spec.ts`（绑定页放置过久） |

**验收**：在绑定或验证码一步超过挑战时长后，页面显示超时与"重新登录"，绝不显示密码错误；其他拒绝照旧。

**17zz69 状态**：开发中（`1.3/phase-17zz69-mfa-challenge-expiry`）。

### 17zz70 在入口的登录中直接加入（D104）

staging 2026-12-23：只持有运营商角色的 `official` 在 `/sponsor/` 登录四次，记录都是 `NO_ROLE`，页面只说"用户名或密码错误"；能走通的只有注册页寄出的加入邮件。
需求方 2026-12-23 定"改成直接加入"。兼容的新增：新错误码与新接口，其他拒绝不变。

| # | 内容 |
|---|---|
| 17zz70-1 | 决策 D104；core `LoginOutcome.JOIN_OFFERED`、`SignUpAttempt.Path.SIGN_IN_JOIN`、`PlatformErrorCodes.JOIN_AVAILABLE` 与三种语言的消息 |
| 17zz70-2 | runtime `SponsorSignInProcess.joinOfferSteps`（密码登录、第二步、通行密钥登录）、`SignUpGuardStep` 可把拒绝交给流程、`SponsorSignInJoinProcess`（`JoinCheckStep`、`JoinLoginRecordStep`）、`POST /api/auth/challenge/join`、`JwtService.Purpose.JOIN`、401 `JOIN_AVAILABLE` 带挑战 |
| 17zz70-3 | `@jabiz/client` 的 `joinOffer`、`AuthState.joinAndSignIn`；`@jabiz/ui` 的 `SignInForm` 加入一步（属性 `joinOffer`）；OpenAPI 快照 |
| 17zz70-4 | 测试 `SignInJoinIT`、`SignUpGuardIT`（登录处提出加入）、`join-offer.test.tsx` |
| 17zz70b | 决策 D105：加入的一步有自己的标题（`SignInForm` 的 `joinTitle`，缺省 `login.joinTitle`），不再沿用"两步验证"等被换下的标题 |

**验收**：没有入口角色、可以加入的账号在该入口输入密码（与验证码）后看到"加入并登录"，按下即在该入口登录；守卫拒绝、密码错误等照旧 `LOGIN_FAILED`。

**17zz70 状态**：完成（#1236）；17zz70b 开发中（`1.3/phase-17zz70b-join-title`）。

### 线 1.3 的候选（未排期，2026-11-08 总控：首次上线前不做）

| 候选 | 缘由 | 粗估 |
|---|---|---|
| 补投放弃的事件 | 事件消费者用满 `jabiz.events.delivery.max-attempts`（缺省 10）后只记 error 日志，11 §2 写"由运维处理"却没有工具（2026-11-08 staging 的邮件因出站 465 被封全部放弃）。做法：受保护的权限、必填原因、按消费者与时间范围补投；邮件另有年龄限制（发信时才生成令牌的旧消息记为 `SKIPPED`，不在几小时后寄出登录链接）；`DeliverMail` 已跳过 `SENT` 的消息，不会重复 | 约 2 天 |
| 经 HTTPS 发信 API 发信（如 Cloudflare Email Sending） | 服务器的出站 SMTP 端口被托管商封锁时不依赖端口。`NotificationSender` 的第二个实现，`jabiz.mail.transport` 选择；令牌只取自环境变量、出站主机白名单、4xx 不重试；附件视 API 而定（不支持则 `DOCUMENT_SEND` 明确拒绝）；应用登记的发信服务器（D56）仍走 SMTP。设计 18 §5.6 增节，可能需要新决策 | 约 1.5–2 天 |
| 升级 Playwright 前：axe 与沙箱 frame | 2026-11-12 查明：Playwright 1.56.1 配 Chromium 153（build 1243，非配套）时，`sandbox=""` 的邮件预览 frame 中注入的定时器永不触发，`AxeBuilder.analyze()` 挂到超时（QuizBuks `mail-layout.spec.ts` 本机复现，CI 用配套的 build 1194 通过）。升级到自带 Chromium ≥ 153 的 Playwright 时 CI 也会挂。做法：升级时先把管理系统的 `/mail/layout` 与 `/mail/texts/edit` 加进平台的 `e2e/a11y.spec.ts`（亮暗两种），让平台 CI 先发现；遇到沙箱 frame 用哪种办法（等 Playwright / axe 修复，或 `accessibilityViolations` 不进入不允许脚本的 frame，与 Vitest 版的 `iframes: false` 一致，属于改变 axe 的检查范围），到那时再决定。本机规避见 `docs/guide/app-spa.md` §4 "浏览器的版本" | 约 0.5 天（不含所选办法） |
| 合并读取关掉 JIT | 17zz38 中实测（本机 PostgreSQL 16，`jit` 缺省开）：合并许多窄读取的语句估计代价过了 `jit_above_cost` 后，JIT 编译本身要几秒——165 个 7 列的读取执行 2.5 秒，`SET LOCAL jit = off` 时 0.17 秒；150 个时 0.12 秒。流程中一次读上百个目标（批量插入引用上百个不同的目标）会碰到查询时限。做法：合并读取的语句前 `SET LOCAL jit = off`（多一条语句，`StatementBudgetIT` 要改），或限制一条语句的读取个数，或部署关掉 `jit`；先在 `CombinedReadCostIT` 加 150–200 个读取的用例量一下 | 约 0.5 天 |
| 审批人的应用层检查接入点 | 被封禁的用户在访问令牌到期之前（缺省 15 分钟）仍能用平台的 `APPROVAL_DECIDE` 审批：应用的封禁（如 QuizBuks）写在 `SignInGuard` 中，只在登录与刷新时检查；审批决定上平台只有自用的 `ApprovalDecisionCheck`（runtime、返回 `Mono`），应用插不进自己的检查（2026-11-13 总控）。做法：core 加同步、声明式的 `ApprovalGuard`（同 `SignInGuard`：`loads()` 以 `SignInLoad` 预读、`check` 返回拒绝或放行，可按审批对象限定），平台以一个 `ApprovalDecisionCheck` 在记录决定之前对审批人（与可选的对象）逐个运行，拒绝为 403、写入审计；启动检查同 `SignInGuard` 的预读；示范应用的封禁客户不能审批；文档 18 §3.4、10 §15.3、决策 D23 后加带日期的说明。在此之前的应急办法：封禁时同时吊销其会话（`SEC_USER_SESSIONS_REVOKE`），刷新令牌立即失效，剩余的访问令牌至多 15 分钟 | 约 1–1.5 天 |
