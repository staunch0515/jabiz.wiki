> 自动生成，请勿在 Wiki 上编辑。来源：[`docs/quizbuks/operations.md`](https://github.com/staunch0515/jabiz/blob/1.3/quizbuks/docs/quizbuks/operations.md)（分支 `1.3/quizbuks`）。

> 第 2 / 2 部分（文档过长，按章节分页）：[1](QuizBuks-operations) · **2**

### 7.60 运营商结算：不分成与扣回（F-M12）

§7.13 "月结算"的细节。设计见 `plans/impl/F-M12.md`；结算单上每一行的意思见帮助 `help/operator-settlement.md`。

- **切换点**：每个运营商从它最后一张旧做法的结算（部署本项之前签发的）所覆盖的期间之后起按新做法结算，写在新结算的"覆盖起点"（`coveredFrom`）上；之前的月份、旧结算单与旧分录都不动，旧费用上用过的赠送额度不追溯扣回。部署后才建的运营商从第一笔费用算起。
- **每笔费用恰好算一次**：每次结算算入"期间不晚于结算月、还没有被算过"的费用，每笔写一行明细（`CHARGE`）；期间早于结算月的（如次月才记的配送费 `final` 行）照常算入并标"迟到"，按结算月的比例分成。之后才作废的账单在作废后的第一次结算写一行 `VOID`，按原来那次结算的比例扣回。费用上没有运营商的不算入，由核对报出（`OPERATOR_CHARGE_NO_OPERATOR`）。
- **哪些种类分成**：受控参数 `qb.operator.share.kinds`（缺省 `MONTHLY,MANUAL,AUDIENCE,DISTRIBUTION,EXPOSURE`，不含 `AI`）。不在清单里的种类也写明细，但不进分成基数；把一个种类加进清单只影响以后的费用。
- **赠送额度**：用赠送额度付的部分按来源由受控参数 `qb.operator.gift.treatment.<来源>` 决定：`PLATFORM`（平台承担：那部分不分成、不扣回；缺省为手工追加与点亮）或 `OPERATOR`（运营商承担：照常分成，再从分成中扣回含税的赠送额；缺省为入驻赠送与认证补发）。扣回的比例 `qb.operator.credit-recovery.rate`（缺省 1）；不在基数里的费用（如 AI）上用掉的赠送缺省不扣回（`qb.operator.gift.recover-outside-base`）。同一次结算中算入的费用与它的赠送成对相抵；费用先结算、赠送后付（后付账单晚付、贷项凭证退回）的，在付的那个月按原结算的比例带符号扣除或还给运营商。
- **扣回与结转**：先扣固定费、获客费用、贷项凭证、赠送与作废的扣除和上月结转，余下的分成再扣回赠送；不够扣的赠送单独结转到下月（与获客费用的结转分开两列）。赠送退回多于本月用掉的，差额还给运营商。结算从不使应付为负，也不向运营商追现金。
- **合同结束**：停用的运营商仍照常结算（不收固定费）；到最后一次结算仍结转着要扣回的赠送，不追缴：核对给出提示 `OPERATOR_GIFT_CARRY_OPEN`，由财务与运营商商定，系统不再自动扣。
- **就绪与期限**：一个月要等它的前一步都完成才结算：配送费与曝光费已结算该月（或 `final`），后付费用已有月账单。最多等到月末之后 `qb.operator.settlement.readiness-max-days` 天（缺省 5），过了期限照结，没到的费用下次作为"迟到"算入，不丢。上个月没结算的不会越过它先结下一个月。要立即放行，把天数改小（受控变更，另一位管理员发布；0 即当天照结）。
- **补跑**：漏跑或失败的时刻用 `JOB_RUN_REQUEST`（`job.run`，带原因），补跑 `qb.operator-settlement` 当天的计划时刻即可（取的是最早未结算的月份，不论哪天跑）；补跑不绕过就绪条件。不改 cron、不重启。
- **行数上限**：一次结算至多 20 000 行明细（部署设置 `quizbuks.operator-settlement.max-lines`）；放不下的费用留给下一次，按被留下那个月的比例与设置算入，钱只是推迟。连续两个月被截或最旧的未算入费用超过一个月，财务（`qb.reconcile`）收到待办；通常是某个运营商一个月的费用异常多，先查清来源。
- **分录**（每次结算至多两笔，来源都是这张结算）：分成：借 5130 分成 / 贷 2140 扣回赠送之前的应付 / 贷 4110 回收的成本（固定费、获客费用、贷项凭证、赠送与作废的扣除；为负时借 4110，即还给运营商）；扣回：借 2140 / 贷 5140 扣回额（还给运营商时反向，先抵掉的成本结转记贷 4110）。两笔合起来 2140 的净贷方 = 结算单的应付。
- **5130 与 4110 的往返（已知取舍）**：赠送与作废的扣除、贷项凭证的扣减从运营商的分成中扣回，现在记贷 4110（还给运营商时借 4110），所以损益表上 5130 与 4110 各自多出（或少了）同一数额，净额正确。月报在"运营商分成"处注明；要不要拆开由财务以后决定（`launch-checklist.md` 的财务确认）。
- **核对差异的处理**（每日核对，模板 `qb.system.recon-operator-settlement`，只核切换点之后）：
  - `OPERATOR_SETTLEMENT_WAITING`：某运营商最早未结算的月份过了起算点之后 `qb.operator.settlement.waiting-after-hours` 小时（缺省 48）仍没有结算。起算点：在等某一步时为期限（月末 + 等待天数），什么都不等时为月末与就绪时刻中较晚的一个（不晚于期限）。引用 `<月>:<步骤>` 说明它在等什么：`DISTRIBUTION` / `EXPOSURE` 去查该运营商发布的配送费或曝光费结算，`INVOICE` 去查后付费用的月账单任务；没有步骤只有月份时是结算任务本身失败，看任务记录与待办，修好后补跑。这一项会拦住分录导出，到结算完成为止。
  - `OPERATOR_SETTLEMENT_COVERAGE`：`<月>:<列>` 是结算单上的一列与它的明细不符（结算写错，交开发查）；`fee:<期间>` 是应当已被两次结算算入而没有明细的费用；`gift:<月>` 是应当已被两次结算算入而没有明细的赠送付款。后两种先看该运营商的结算是否连续被截（行数上限的待办），否则交开发查。
  - `GIFT_RECOVERY`：`recovered` 是结算上的扣回合计与来源为结算的 5140 净贷方不符（按 5140 核，不按 2140：还给运营商时先抵的成本记 4110）；`<月>` 是该月应扣 ≠ 实扣 + 结转出 − 结转入；`<月>:carried` 是本月结转入 ≠ 上月结转出。都交开发查，不手工改分录。
  - `OPERATOR_CHARGE_NO_OPERATOR`：费用上没有运营商（按发起方、期间），从各运营商最早的切换点起都算，不看发起方现在归哪个运营商（改派不会让它消失）；处理同上"怎么消除"：先由财务作废它的账单（四眼，`QB_FEE_REQUEST` 种类 `VOID`）；已开过贷项凭证、不能作废的才交开发；不手工补。
- **等待中的结算**（平台管理系统「运营商结算」，财务）：每个运营商最早未结算的月份与它在等的步骤，全部列出、不截断。当前月份按服务器的时钟与 `jabiz.fiscal-year-zone` 算（流程 `QB_OPERATOR_SETTLEMENTS_WAITING`，不由浏览器给出）；步骤为空写"等每日结算任务运行"。
- **数据库的 JIT 关闭**（#701 复核 M-1，总控 2026-11-14 的决定）：应用的连接带 `jit=off`（`application.yml` 的 `spring.r2dbc.properties.options`，测试配置相同）。原因：每日核对的运营商结算一项，查询本身约 1.2 s，PostgreSQL 为它的计划做 JIT 编译另花约 10 s（估算成本超过 `jit_inline_above_cost` 与 `jit_optimize_above_cost`），超过 5 s 的查询时限；关掉后分析过的库上 1.2 s。请求路径上的查询都短，JIT 没有好处。Flyway 的 JDBC 连接不在请求路径上，照服务器的设置。
  - **怎样确认生效**：CI 的 `AppConnectionsIT` 在应用的连接上执行 `SHOW jit`，必须为 `off`。部署上，环境变量 `SPRING_R2DBC_PROPERTIES_OPTIONS` 不得覆盖它；数据库开着 `pg_stat_statements` 时，应用的语句 `jit_functions` 为 0。用 `psql` 直接连库看到的 `SHOW jit` 是那个会话自己的设置，不代表应用的连接。
- **升级**：迁移 V129（费用按运营商与月份、赠送额度付款按付款时间的两个索引，`CONCURRENTLY` 建、不挡写入，同 V127；建到一半失败留下的 INVALID 索引按 V129 的注释处理）；部署后不需要运行 `QB_SETUP`。
  - `OPERATOR_GIFT_CARRY_OPEN`（提示）：见上"合同结束"。

### 7.61 学者的头像照片（Q114b）

- **是什么**：学者在"编辑资料 → 更换头像"中可以用自己的照片（`QB_AVATAR_SET`，文件策略 `qb.taker-avatar`：JPEG / PNG ≤ 2 MB，平台重新编码、去掉 EXIF 与 GPS）。只有本人看得到；换下或移除的照片当即删除，删除账号后由平台的文件清扫删除（`docs/quizbuks/plans/impl/Q114.md`）。
- **开关**：受控参数 `qb.avatar.photo.enabled`（缺省与首次上线都是 `false`，`QB_SETUP` 提出，另一位管理员发布）。**提到头像照片的隐私政策新版本（`docs/quizbuks/legal/` 第2条"学者"的个人资料一行）生效之后才打开**：一位管理员以 `CONTROL_CHANGE_PROPOSE` 提出 `true`，另一位发布。关着时"上传照片"不出现，服务器拒绝新选照片（422 `QB_AVATAR_PHOTO_DISABLED`）；已选的照片照常显示、可以移除，关掉不会删除它们。
- **部署**：迁移 `V136` 给 `qb_taker_avatar` 加 `photo` 列并换检查约束；部署后运行一次 `QB_SETUP` 提出开关（另一位管理员发布 `false` 的提案即可）。没有任务、告警或核对项。
- **学者说照片不见了**：多半是换了预设或首字（照片随即删除），或照片读不出来时页面改显示首字；平台管理系统的数据浏览 `QbTakerAvatar` 里看得到种类与文件编号，看不到照片本身。

### 7.62 发起方的多张知识结构图（Q118a1）

`docs/quizbuks/plans/Q118-multiple-trees.md`。

- **上限**：普通参数 `qb.tree.sponsor.max-trees`，缺省 10（以前 1）。`QB_SETUP` 不改已建立的值：已有的安装在平台管理系统的参数中把它改成 10 一次（`PARAM_SET`），对之后的新建立即生效。到上限时新建报 422 `QB_TREE_LIMIT`；调低不影响已有的图。
- **跨图引用**：发起方图的条件只引用本图的节点。保存或提交草稿时，新加的跨图引用报 `QB_TREE_OTHER_GRAPH`（与其他问题一起按节点列出），草稿不能提交；已生效版本中原有的引用（引用学者平台图的节点）照旧有效，沿用到新版本也可以。不迁移、不告警；发起方问起时，说明改成本图的节点（Q118a2 之后可改成"有成就"）。平台模板与运营商副本的引用规则不变。
- **页面**：发起方页面的条件编辑器只列本图的节点；原有的跨图引用照旧显示名称（"…（平台的图 …）"）并可删除。
- **成就目录**（Q118a2-1）：每个发起方的成就在普通表 `qb_achievement`，只经 `QB_ACHIEVEMENT_SAVE` / `QB_ACHIEVEMENT_RETIRE`（发起方本人）写入，数量上限是普通参数 `qb.achievement.sponsor.max`（缺省 100，`QB_SETUP` 新建；已有的安装执行一次 `QB_SETUP` 即补上）。停用的成就不再能被新版本选用，已点亮的照旧有效。发起方图的节点选了成就，证书名称就是成就的名称；只有证书名称、没有成就的旧节点照旧签发证书。客服按发起方查目录读默认数据视图 `QbAchievement`（`qb.admin.trees.read`）。

- **按答题记录得到的成就**（Q118d，`docs/quizbuks/plans/impl/Q118d.md`）：成就可带一条规则（答完、合格、满分、平均得分率（至少 M 次）、学分，可限一张图与一个起始时刻），只经 `QB_ACHIEVEMENT_SAVE` 设定（`QB_ACHIEVEMENT_RULE_INVALID` / `QB_ACHIEVEMENT_RULE_TREE`）。"有成就" = 有一条没有撤销的得到记录（只追加的 `qb_achievement_award_version`，来源 `NODE` 或 `RECORD`；撤销 `qb_achievement_award_revocation_version`）；节点颁发的照旧在点亮时当即写入，按记录的由 `QB_ACHIEVEMENT_EVALUATE`（`internal()`，锁同 `QB_TREE_EVALUATE`）写入：每分钟的逐项任务 `qb.achievement-records`（取前 5 分钟有答题或奖励变化、其主人有规则的人）与每天 04:23 UTC 的 `qb.achievement-records-daily`（全部，补上失败或停机错过的），撤销点亮后经事件 `qb.achievement.recheck` 重算。每次从答题记录重算，累计表 `qb_achievement_tally` 只是页面读进度的缓存，重跑不会重复得到。按记录得到的成就另有证书（`qb_certificate.source = RECORD`，一次得到一张）。每日核对的 `AWARD_MISSING`：颁发成就的点亮没有得到记录（每分钟的任务一直失败）：查 `QB_ACHIEVEMENT_EVALUATE` 的失败记录，修好后等下一次每日任务。任务失败由平台的 `jabiz-job-failed` 覆盖，不另加告警规则。
- **撤销成就与"现在就判断"**（Q118d-2，`docs/quizbuks/plans/impl/Q118d-2.md`）：撤销某人得到的成就只经 `QB_ACHIEVEMENT_REVOKE`（权限同撤销点亮 `qb.tree.lit.revoke`，四眼：审批规则 `qb.achievement.revoke.review`，审批人须是另一位成员），批准后由 `QB_ACHIEVEMENT_REVOKE_APPROVAL_RESULT` 写入 `kind = MANUAL` 的撤销：此人永远不能再得到这个成就（每分钟、每日的判断与点亮都跳过），没有解除的途径；随点亮撤销的记 `kind = LIT`（旧行没有 `kind`，同 `LIT`）。名单见模板 `qb.admin.achievement-awards` / `qb.operator.achievement-awards`。发起方改了规则后可 `QB_ACHIEVEMENT_REAWARD`（"现在就判断"）：登记一次 `qb_achievement_reaward`（`RUNNING`，一个成就同时一次），由每分钟的逐项任务 `qb.achievement-reaward` 逐人判断（只判断申请之前答过题的人，`qb_achievement_reaward_item` 一人一行，重跑不重复），全部判断完时同一任务结束它（`DONE`，判断与得到的人数）并通知发起方。每日核对的 `REAWARD_STUCK`：一次判断开始一天后仍未结束（任务一直失败）：查 `QB_ACHIEVEMENT_REAWARD_ITEM` 的失败记录。

### 7.63 发起方的自定义项目（Q119d）

`docs/quizbuks/plans/impl/Q119d.md`。

- **部署**：迁移 `V140` 建普通表 `qb_sponsor_criterion`（项目）与 `qb_sponsor_criterion_stat`（每日人数），并把 `qb_profile_attribute`、`qb_publication_criterion` 的 `criterion_key` 放宽到 40 字符（只放宽 varchar，不重写表与索引）。部署后执行一次 `QB_SETUP`：新建普通参数 `qb.criterion.custom.max`（每个发起方的项目数，缺省 10）。没有新的环境变量与权限。
- **是什么**：发起方自己写的问题（单选、多选或填一个数），学者在资料里给这个发起方答一次，只用于"谁能看、谁能答"。每个项目有自己的键（`c-` 加 32 位十六进制），学者的回答与发布的条件仍是 `qb_profile_attribute` / `qb_publication_criterion` 的普通行，匹配的定义不变（`AudienceMatch` 与三处模板）。
- **改动的限制**：有人答过的项目只能加选项、改文字，不能删选项（422 `QB_CRITERION_OPTION_IN_USE`）；数字题的上下限在新建时定下。停用（`QB_SPONSOR_CRITERION_DISABLE`）后不能选入新发布、学者不能再答；已提交的发布照冻结的条件判断，学者的答案保留。发起方问"怎么改问题的意思"：新建一个项目。
- **人数**：发起方看不到谁答了什么。分布来自每日任务 `qb.criterion-stats`（UTC 18:41，逐项，每个发起方一项 `QB_CRITERION_STATS_REFRESH`，只取 `qb.criteria:<发起方>` 锁），少于 5 的格子为空；按条件的人数（`QB_AUDIENCE_COUNT` 的 `steps`）与总数一样取整到 10、不足 20 不给数。任务失败由平台的任务告警覆盖；补跑用 `JOB_RUN_REQUEST`。
- **计费**：每个自定义项目一条、各自计费、合计（与性别、年龄等规则一样，Q47c）。平台管理系统「受众规则」中多出一行 `custom`，管所有自定义项目的开放与是否计费；运营商价目表里 `custom` 是"自定义项目（每条）"的日价（没设即 0），一个发布用了 3 个即 3 × 日价 × 天数。发起方问"为什么收了三份"：费用一节与收据逐条列出每个项目。
- **学者的回答**：每人所有发起方合计至多 900 行（`QB_CRITERION_ANSWERS_TOO_MANY`），以保证开始答题时一次读到全部。删除学者账号时随资料删除；删除发起方账号时删除其项目与人数（学者的回答随学者自己的账号）。
- **学者在哪里答**（App）：首页最上面一行"回答<发起方>的 N 个问题"（只在某个进行中的发布只因没答而看不到时出现，`qb.app.feed` 的 `prompts`）、发起方主页"知识问答"标签上的一行、"关于我"下的"给发起方的回答"（模板 `qb.app.criterion-sponsors`）；都去 `/taker/questions/s/<主页名>` 或 `/taker/questions/p/<发布>`（学者看不到发起方的编号）。开始答题时不拦着问。学者问"为什么首页让我答问题"：答案只用来决定能看到它的哪些知识问答，发起方看不到；不想答可以不答。

### 7.64 成为学者、成为发起方（Q123a）

平台图（㊸）上两个节点是"门槛"：点亮「成为学者」才是正式学者，点亮「成为发起方」才能在 App 中申请成为发起方。

- **成为学者的门槛**：受控参数 `qb.tree.gate.scholar-node`（值 `<图编号>/<节点编号>`，同其他门槛参数，§7.27）。**与其他门槛相反，没有这个参数 = 不启用，人人能答**（需求方 2026-12-05，Q123a 决定 Q1）；`QB_SETUP` 不建立它。发布即启用：从此新的开始若是发起方的知识问答、调用者没有点亮该节点（或点亮被撤销）即 422 `QB_NOT_SCHOLAR`；进行中的答题不受影响；门槛所在平台图上的知识问答照常能答（那就是成为学者的路）。参数写错（指不到生效的、点亮者为学者的平台图中的节点）即对所有人关闭：谁也不能开始发起方的知识问答，每日核对报 `GATE_INVALID`——**发布前先在平台管理系统的知识结构图页核对图与节点编号**。要停用就以受控变更删除参数值（发布空值）。
- **成为发起方的门槛**：Q124 起是一份门槛知识问答（受控参数 `qb.become-sponsor.publication`，见 §7.66），不再是平台图的节点。App 的"成为发起方"页（`/become-sponsor`，设置与抽屉里各有一行进入）显示它；合格后在电脑上申请。没有参数时该页只说"申请还没有开放"、不给申请按钮（2026-12-12 检查 B-02）。
- **每条路都要合格**（需求方 2026-12-13）：参数有值之后，注册守卫 `tree.SponsorApplyGuard` 在发起方入口的每条途径上都检查：App 中的加入、`/sponsor/` 的注册、它寄出的加入链接、邮件链接登录与单点登录的开户。已有账号的没合格即 403 `SIGN_UP_REFUSED`（原因 `qb.certification-required`）；**新地址**一律 403（原因 `qb.sponsor-gate-required`：先在 App 注册、挑战「成为发起方」合格，再用同一账号）。已有直营发起方行或入驻已批准的（首发配置的发起方）照旧不受限。参数写错（不是发布编号）或指向别的知识问答即对所有人关闭。没有参数时只有 App 的申请关闭，其他途径照旧（测试与首发之前的系统）。
- **首次上线**：首发配置的 `platformMap` 一节由系统建官方的平台图（点亮者为学者，`created_by` 为 `system`），配置中官方账号（运营商负责人的直营发起方）的知识问答以 `platformNode` 绑在它的节点上、照常审核上架，之后步骤 `qb:gate:scholar` / `qb:gate:referrer`（流程 `QB_FIRST_LAUNCH_GATE`，只接受这两个键与本次首发建的图）以受控变更设两个门槛参数（`qb.tree.gate.scholar-node`、`qb.tree.gate.referrer-node`）。成为发起方不再在平台图上（需求方 2026-12-13），首发不设 `qb.tree.gate.sponsor-apply-node`：「成为发起方」的知识问答写 `sponsorGate: true`（至多一份，不绑节点、没有奖励；Q124，§7.66），保存之后、提交之前由步骤 `qb:gate:sponsor`（同一流程，键 `qb.become-sponsor.publication`，值为发布编号，只接受官方运营商直营发起方的发布）设参数，因此提交时不要求奖励方式。有 `platformMap.achievements` 时，建图之前步骤 `qb:map:official-owner`（同一流程，值为默认运营商的负责人）设 `qb.achievement.official-owner`，再以他的名义逐个建成就（`qb:map:achievement:<key>`，`QB_ACHIEVEMENT_SAVE`）；节点条件中的成就代号换成它们的编号。`conditionOnly` 的成就（等级的辅助）不在 App 与发起方主页的成就列表中、不颁证书、不通知，只供节点条件读取。正式系统的首发配置没有这一节即不能执行（`platformMapMissing`）。图名、节点名、成就名与官方知识问答都要提供平台的三种语言（zh、ja、en）：名称缺一种为 `platformMapLanguages`，知识问答的版本缺一种完整的译文、发布的 `languages` 不含它或发布名没有它的译文为 `platformQuizLanguages`，都是校验失败（学者按界面语言看图与答题，缺了就会看到中文）。官方的知识问答没有奖励：绑在节点上、档位都是 0 的发布不要求奖励方式（`PublicationEditing.paysNothing`）。
- **官方知识问答的期限与重新发布**（需求方 2026-12-13）：官方知识问答是成为学者、推荐朋友、成为发起方等的关，要一直开着，所以首发配置给它们写 `endAt: max`，即开始后平台允许的最长期限（`PublishingLimits.MAX_RUNNING`，366 天；发布不能更长，也没有"不结束"）。**到期之前由官方账号（默认运营商负责人的直营发起方）在发起方页面复制每一份发布，照常审核上架**：新的发布要绑在同一个节点上，档位仍都为 0，可以开始于旧发布结束之前，两份并存不影响点亮。点亮的记录不随发布结束而消失，**已经点亮的人不受影响**；受影响的只是还没答过的人：旧的结束、新的还没上架的那段时间里，他们答不了这一关。
  - **提醒**：系统没有"发布快到期"的提醒，告警规则只看指标，而没有给出发布结束时刻的指标，所以首次上线当天要把"首次上线日 + 336 天"（结束前 30 天）记进运维日历，写明重新发布这 9 份官方知识问答。日期以平台管理系统中这些发布的结束时间为准（首发日志的 `qb:…:publication:…` 步骤也列出了它们）。每次重新发布之后，照新的结束时间再记一次。
- **官方的知识问答**：页面经模板 `qb.app.platform-gates` 找到门槛节点上此刻接受新答题的发布（"开始挑战"去那里）；没有即显示"还没有开放"。这样的发布由运营商的直营发起方绑定到平台图的节点（F-S2b1），没有奖励时页面写"这个知识问答没有奖励。"，作者行写品牌名与"官方 · 平台的技能图"。
- 一人一次照旧（"机会：每人 1 次"）；没合格的重答是另一包 Q123c。
- 答题路径：只在参数有值、新开始、卡片不在门槛的图上时锁外多读一条（节点、图与本人的点亮、撤销）；`AttemptStatementBudgetIT` 不变（它不设参数）。

### 7.65 学者区域：领奖、邀请名单的再发与退信（Q119e）

- **领奖**是一页（`/sponsor/scholars/prizes`）：等发起方处理的到店领取、现金与电子奖品在一列（`qb.sponsor.prize-queue`）。旧地址 `/scholars/prizes/cash`、`/digital` 转到 `?filter=cash|digital`。到店领取过了确认期限由任务 `qb.redemption-lapse` 照旧收走。
- **邀请名单**是学者区域的标签（`/sponsor/scholars/invitations`）。发起方可以对已寄出的一行"再发"（`QB_INVITATION_RESEND`）：距上次寄出满 24 小时、每个地址至多寄 3 次，计入每天的上限 `quizbuks.invitations.sends-per-day`。页面写"今天还能发 N 封"，上限与日期取自 SPA 入口页的值（`invitation-sends-per-day`、`fiscal-zone`，即 `jabiz.fiscal-year-zone`）。
- **退信**（Q119e-2）：发起方的邮件服务器在寄出时当场拒收收件地址（SMTP 5xx）时，平台把这封邮件记为 `REFUSED`、不再重试，并发出事件 `jabiz.mail.refused`（平台决策 D87）。邀请邮件带着邀请行的编号作来源键，订阅 `qb.invitation-bounced` 据此运行内部流程 `QB_INVITATION_BOUNCE`：还是 `SENT` 的行改为 `BOUNCED`，记下时间和平台给的原因码（`MAILBOX_UNKNOWN` / `MAILBOX_UNAVAILABLE` / `DOMAIN_UNKNOWN` / `POLICY` / `OTHER`），页面译成三语（"地址不存在"等）。其他状态的行不变（已删、已开始、已经是退回）。退回的行不能再发（`QB_INVITATION_STATE`），可以删掉；同一地址再加时是新的一行，照常计入上限。被拒收的那封照旧计入当天的上限与寄出次数，不退还；也没有不再寄送的名单（按建议先做，待需求方看过再调）。先接受、事后才寄回的退信不会出现在这里（平台不收邮件）。查原因：`sys_mail_attempt.detail` 有服务器的回答（不含地址），`sys_mail_message.source_key` 是邀请的编号。
- **只给受邀者看的发布也可以发通知**：通知只到达用账号打开过邀请的学者（名单中 `user_id` 不为空的行），人数也只算他们。

### 7.66 扫运营商的码成为发起方（Q124）

需求方 2026-12-13 的六条决定（`docs/quizbuks/plans/Q124-become-sponsor-push.md`）：

- **门槛知识问答**：受控参数 `qb.become-sponsor.publication`（发布编号；`QB_SETUP` 不建立，首发配置设，四眼修改）指的那份知识问答。它不在首页与搜索中，不要求先成为学者，**合格之前可以再挑战**（每次是新的一轮 `round`、题目重新打乱，沿用上一轮的推送码；普通发布照旧一人一次），**第一次合格即定**。第一次合格另记在 `qb_become_sponsor_pass`（每人一行，由事件 `qb.become-sponsor.passed` 的消费者 `QB_BECOME_SPONSOR_PASS_RECORD` 写入）：官方知识问答一年后重新发布、参数改指新的发布时，之前合格的人照旧可以申请，推送码的运营商照旧。
- **推送码**：每个运营商一个使用中的推送码（`qb_operator_push_code`，10 位随机字符），运营商在 O1 页以 `QB_OPERATOR_PUSH_CODE_ISSUE` 生成，也可「停用并重新生成」（旧码留下 `stopped_at`，扫旧码的人看到"链接已失效"，开始被拒 422 `QB_PUSH_CODE_STOPPED`；已经开始的那一轮照常继续）。链接 `/taker/become-sponsor?op=<码>`；二维码用短链 `/r/<码>`（`jabiz.web.redirects` 把 `/r` 转到 `/taker/r`）。扫码打开的访客由公开计数器 `qb.push-code-open` 按日计数（近似）。O1 的数字在模板 `qb.operator.recruit`。
- **归属**：开始门槛知识问答时记下推送码（`qb_attempt.push_code`），合格那一轮的码决定运营商，申请（`QB_SPONSOR_APPLY`）时写分配（`assigned_by = push:<码>`），审核交给该运营商；不是本人选的，也不存在浏览器里。已是发起方的人扫别的码不改运营商。从 App 直接进入（没有码）即新发起方的运营商（`default_for_new`）。合格之后、申请之前该运营商停用或不再接受发起方：改给平台运营商（`assigned_by = auto:push-fallback`），并以站内信通知本人（`OPERATOR_CHANGED`）。
- **赠送**：第一次合格带来平台费 Kudos，金额按合格时刻的参数（`qb.fee-credit.grant.enabled` / `.basic`）冻结，入驻通过后由 `QB_BECOME_SPONSOR_GRANT`（事件 `qb.become-sponsor.grant-due` 的消费者）经 `QB_FEE_CREDIT_GRANT` 记入，来源键与运营商手工确认的入驻赠送相同（`onboarding`，至多一笔），不计学分。事件漏掉的（批准时被封禁、之后解封；投递失败）由每日任务 `qb.become-sponsor-grant-retry`（03:41，`jabiz.fiscal-year-zone`，模板 `qb.system.become-sponsor-grants-due`）补上；任务失败由平台的 `jabiz-job-failed` 告警，错过的运行以 `JOB_RUN_REQUEST` 补跑（同一来源键不会发第二笔）。两端显示的金额都来自 `qb.app.become-sponsor-grant` / `qb.sponsor.become-sponsor-grant`。
- **手机 → 电脑**：合格页的主按钮先加入发起方入口（平台的已登录加入，守卫此时放行），再以 `QB_BECOME_SPONSOR_LINK_SEND`（每人 10 分钟至多 3 次）请求邮件 `qb.become-sponsor.open`：一次性的登录链接，30 分钟有效，指向发起方页面的申请步骤；邮件与页面都写出发起方页面的地址，说明用同一邮箱登录。邮件由消费者 `QB_MAIL_BECOME_SPONSOR` 发出，超过链接有效期的请求不再发。
- **常见问题**：扫码说"链接已失效"——码已停用，向运营商要新的；申请后运营商不是扫的那个——看分配的 `assigned_by`：`auto:push-fallback` 即合格后该运营商停用了，本人已收到站内信。

### 7.67 官方学习问答不合格可再挑战（Q126）

需求方 2026-12-13 的四条决定（`play.Retakes`，迁移 V173）：

- **范围**：发布方是官方发起方（`qb.achievement.official-owner` 指的发起方）、**没有任何奖励**的知识问答：档位最高奖励为 0、奖励方式是平台（或未设）、不收报名费、不带推荐广告、只给学者（不是发起方的挑战）、不是问卷。不按"是不是门槛问答"判断；门槛问答（§7.66）照旧可再挑战。**有奖励的问答每人一次**，官方学习问答不合格可再来。参数改指别的发起方或清空后，已经开始的会话照旧按开始时记下的轮次处理。
- **不合格只说答对几题**：不合格的那一轮不存答案与解析（`qb_attempt.result` 为空），只存答对的题数 `right_count`；结果页（`QB_ATTEMPT_RESULT`）与提交的输出不给题目、正确选项与解析，学者自己的会话数据视图也读不到（服务端不返回，不是页面隐藏）。合格后结果页与答案解析照常完整显示。
- **记录只看合格的那一轮**：不合格的轮次不计入答题记录（已答、活动、发起方记录、常答的发起方）、匹配条件"在我这里"、成就与规则预览；合格即与普通会话一样计入。发布的计数 `completions` / `passes` 照旧每轮都计（统计页的"完成人数"含不合格的轮次），题目统计没有不合格轮次的答案（不存 `result`）。
- **再挑战**：没有冷却，次数不限；在开始锁内删去不合格的那一轮、插入第 `round + 1` 轮（同一条唯一约束兜底），题目与选项按轮次重新打乱。详情页显示「再挑战」（模板 `qb.app.publication` 的 `myRetakeable`），"机会"一行写"没合格可以再挑战，次数不限"（同一模板的 `retakes`，规则即 `Retakes.retakeable`）；结果页照画板 ㉕+f。发布已结束、暂停或因别的原因不再接受新的答题时（结果的 `retakeOpen` 为 false），结果页写"这个知识问答已结束，不能再挑战了。"、只留「重看视频」，不合格的答案照旧不显示。
- **常见问题**：学者说"不合格看不到答案"——这是规则，合格后才显示解析；发起方的统计"完成人数"比答过的人多——每次再挑战都计一次完成；某份官方问答不能再挑战——看它是否有奖励、报名费或推荐广告，或发布方是否就是参数所指的官方发起方。Q126 上线之前已完成而不合格的会话没有轮次，照旧算答过、不能再挑战（上线前已显示过答案，不补；不做数据迁移：staging 在全部功能完成后重置，正式环境上线前没有数据，实际上不会有这种记录）。
- **运维**：不需要新的任务、告警或参数；部署后不需要再执行 `QB_SETUP`。语句数：再挑战的开始多出锁内删去旧一轮的几条（`AttemptStatementBudgetIT.aRetakeOfTheOfficialQuiz`），普通开始不变。

### 7.68 奖励方式与功能的开通申请（Q125）

- **七项**（学分、到店兑换、电子奖品、现金、赞助权益、提供权益、AI 出题）由发起方在「发起方资料 › 奖励方式与功能」申请，发起方所属运营商在运营商管理系统的「审核 › 开通申请」决定（权限 `qb.review.sponsor`，审批规则 `qb.sponsor-feature.review` 由 `QB_SETUP` 建立；部署后执行一次 `QB_SETUP`）。页面照画板 O2：左边排队、右边选中的一条，「开通」（现金连同每次上限）与「不通过…」（必填原因）两个按钮都经平台的 `APPROVAL_DECIDE`。平台总部在平台管理系统的同一标签只读、可按运营商筛选（模板 `qb.admin.feature-applications`，权限 `qb.admin.users.read`）。不通过须写原因，发起方在页面上看到并收到邮件，可以再申请。新发起方缺省只有 `qb.reward.default-methods` 给的（首次上线为电子奖品与到店兑换）。
- **现金的上限**：开通现金时填"每次最多"（按「开通」先存上限 `QB_SPONSOR_FEATURE_LIMIT_SET`、再批准）；没有填时按 `qb.reward.max-per-attempt`。批准绑定上限（Q125b）：存上限即以带上限的内容重新请求审核，发起方申请时的请求被取代；存了不同的上限之后，对之前那个请求的批准被拒（`APPROVAL_NOT_PENDING`），页面照常以存上限答复的请求批准。开通后改上限（Q125b2，画板 S32b / O2b，画布 1797223058-8cad，需求方 2026-12-14 确认）：发起方对已开通的现金按「申请改上限」再申请（不再勾选读过规则，可以填想改成的每次最多 `wantedCashLimit`，只供运营商参考），行仍是已开通、`changeStatus` 为审核中，排进同一队列（标「现金 · 改上限」，右边显示现在的上限与发起方想改成的）；运营商填新的上限（先填好发起方想要的数）按「改上限」（同样先存、再批准；新上限存在 `proposedCashLimit` 并绑定在审批内容中），审核期间照旧用现在的上限，批准后才换；不通过须写原因，现金照旧开着、上限不变，发起方看到原因可再申请。两种结果各有邮件（`qb.sponsor-feature.limit-changed` / `limit-rejected`）。
- **缺省就有的不能申请**（Q125b）：`qb.reward.default-methods` 或管理员的单独设定已给的方式，发起方页面显示「已开通」、没有申请按钮，服务器拒绝申请（`QB_SPONSOR_FEATURE_GRANTED`）。
- **结转**：迁移 V174 把当时已有的发起方记入 `qb_sponsor_feature_carry`（`PENDING`）。任务 `qb.sponsor-feature-carry`（每分钟）逐个运行 `QB_SPONSOR_FEATURE_CARRY`，把此刻实际可用的（缺省与单独设定给的方式、点亮门槛开通的、门槛未设而对所有人开放的学分、现金与 AI、点亮的两种权益）写成 `GRANTED` / 来源 `CARRIED`，该行改为 `DONE` 并记下条数（`carried`）。部署后一分钟内完成；在那之前旧发起方的页面暂时少列。核对：`SELECT status, count(*), sum(carried) FROM qb_sponsor_feature_carry GROUP BY status` 应只剩 `DONE`；结转的条数为 `SELECT feature, count(*) FROM qb_sponsor_feature WHERE source = 'CARRIED' GROUP BY feature`。任务失败由平台的任务告警覆盖。
- **挑战撤下**（Q125c，需求方 2026-12-13）：发起方页面没有「挑战与成就」了（旧地址 `/company/challenges`、`/company/certificates`、`/profile/challenges`、`/profile/certificates` 转到 `/company`）；发起方不再答题点亮节点，`qb.sponsor.challenge` 列入 `QbPermissions.RETIRED`（`QB_SETUP` 收回已有的授予）。发起方说找不到挑战或证书：照此答复，要用的功能在「发起方资料 › 奖励方式与功能」申请。已发的发起方证书照常可核实（核实页不变）。

### 7.69 学者看到的文字只按界面语言（三种语言第 4 包）

- **启动检查** `content.TakerTextCheck`（类别 `QUIZBUKS`，启动与 `platformCheck`）：学者能读的模板（`qb.app.*`、`qb.public.*`、`qb.me.*`）中，取自多语言来源（`I18nText` 字段、`translations` / `*Translations` 字段、有译文的原文字段如卡片的名称、发起方的公司名）的显示列只经 `qb_text(…, :__language, …)`；不读请求自带的语言参数（`:language`、`:lang`、`:languages` 等，只允许 `CAST(:x AS text) IS [NOT] NULL`）。一条问题一行：`QUIZBUKS | <模板> | <列> | <代码>: line N: …`，代码为 `PICK`（在显示列里自己打开多语言的值）、`ORIGINAL`（有译文的原文照原样显示）、`WHOLE`（整份多语言的值作显示列，三语都必填的除外）、`LANGUAGE_PARAM`。**正式模式下应用起不来**；只可能来自新代码（合并前 CI 的 `platformCheck` 就会失败）。处理：照报告把该列改为经 `qb_text`，不要加例外。
- 例外只在 `content.TakerTextExceptions`：`ALLOWED`（法律文本整份交给 App，由 `LEGAL_ORIGINAL` 的规则显示）与 `PENDING_PACKAGE_3`（第 3 包尚未改的模板，只减不增，`TakerTextCheckIT` 检查条目仍对得上、个数不超过上限）。
- 同一条规则的另两处检查不在启动时：Java 的 `TextPickingSourceTest`（业务代码不自己按语言代码取值、不按固定顺序回退，只经 `content.QbTexts`）与两个 SPA 的 `qb/text.rules.test.ts`（页面只经 `qb/text.ts`）。

### 7.70 AI 咨询（画板 SAI、B12；需求方 2026-12-18）

- **是什么**：发起方页面页头的「AI 咨询」（权限 `qb.ai-consult.use`，只给发起方角色，店员没有）。AI 一次问一个问题，问够 `qb.ai.consult.answers`（缺省 5）次后给方案。每次回答是一个 AI 作业（种类 `CONSULT`，作业类型 `qb.ai.consult`，引用 `consult:<咨询>`），**计入发起方现有的 AI 额度与 AI 限额**（与 AI 出题、翻译同一套，`QbAiUsage`、`qb.ai:<发起方>` → `qb.ai:*` 锁）；AI 没能回答（失败、被取消）**不向发起方收费**，用掉的部分记为平台的用量。AI 读帮助资料快照（发起方入口，`QbHelpMaterials`，作业的文件）、对话与发起方自己的汇总（知识问答、发布、技能树、成就，经发起方自己的模板）；不发学者的任何数据，`metadata.user_id` 是 `AiUserKeys`。
- **部署**：迁移 `V182` 建两张普通表 `qb_ai_consult`、`qb_ai_consult_message`，并放宽 `qb_ai_job` 的种类与状态检查（`CONSULT`、`ANSWERED`）。部署后运行一次 `QB_SETUP`：提出受控参数 `qb.ai.consult.enabled`（另一位管理员发布；首发配置按 `FirstLaunchSwitches` 直接生效为开），建普通参数 `qb.ai.consult.answers`（5）与 `qb.ai.consult.retention-days`（365）；给发起方补上 `qb.ai-consult.use`，给内容管理员补上 `qb.ai-consult.read`。
- **开关**：`qb.ai.consult.enabled` 不是 `true` 时请求被拒（`QB_AI_CONSULT_OFF`），平台也不领取排队的作业（`enabledBy`）；`qb.ai.enabled` 关闭时同样不可用（AI 的共同设置）。事故时同 §7.8：吊销密钥 → 四眼关闭开关 → `EXTERNAL_JOB_CANCEL`。
- **保存与删除**：对话保存 `qb.ai.consult.retention-days` 天（自开始起），由任务 `qb.ai-consult-retention`（UTC 19:33，逐项，`QB_AI_CONSULT_RETENTION`）删除；发起方删除账号时随 `PersonalDataEraser` 一并删除。
- **查看**：平台管理系统的「AI 咨询记录」（`qb.ai-consult.read`）：本周的次数与归纳、按时间的列表（模板 `qb.admin.ai-consult-week`、`qb.admin.ai-consults`，不含对话文字）；打开一段对话经 `QB_AI_CONSULT_OPEN`，操作记录即「谁、何时、哪一段」（`op_process`）。
- **招商网站访客**（画板 B11 / Ai，平台 D100 的匿名访客流程）：招商网站每页右下的「AI 咨询」与首页的一节，不登录，一轮 `qb.ai.consult.answers` 次免费回答（AI 的费用由平台负担）。流程 `QB_AI_CONSULT_VISITOR_ASK` / `_READ` 只经 `POST /api/public/processes/{流程}`，须开着 `jabiz.public.enabled` 与 `jabiz.public.visitor-processes.enabled`（QuizBuks 的 `application.yml` 缺省开，可以环境变量 `JABIZ_PUBLIC_VISITOR_PROCESSES_ENABLED=false` 关掉整条访客的路）。
  - **上限**：每个地址每小时 20 次回答、整个实例每小时 2000 次（`application.yml` 的 `jabiz.process.rate-limits`，超过 429 `RATE_LIMITED`）；全体访客一天的回答数是受控参数 `qb.ai.consult.visitor-daily`（缺省 200，按部署时区的一天；满了 422 `QB_AI_CONSULT_VISITORS_BUSY`，页面说「AI 现在有点忙」，不算在 5 次里）。参数缺少或不合格即当作 0（访客全部被拒）。同时提交的几个回答可能让当天的数略超过上限（每个回答都在自己那一轮的锁里数）。访客的作业仍计入全体每月 Token（`qb.ai.monthly-tokens`），到了即标为失败。
  - **运作**：访客的回答记下后发出事件 `qb.ai-consult.visitor-answered`，消费者 `qb.ai-consult-visitor-run` 以系统身份运行 `QB_AI_CONSULT_VISITOR_RUN` 开始作业 `qb.ai.consult-visitor`（与发起方的作业同一个处理器、同一个开关 `qb.ai.consult.enabled`，每类同时至多 20 个未结束）。作业在 `QbAiJob` 中记在 `system` 名下、不计费；平台管理系统「AI 作业」与「AI 咨询记录」照常看得到（访客的一轮没有发起方，标「访客」）。事件投递卡住时访客的回答停在「AI 正在回答」：查 `sys_outbox` 与平台的事件告警；5 分钟后页面允许「再试一次」。
  - **后来成为发起方**：同一浏览器在发起方页面登录后，页面以 `QB_AI_CONSULT_VISITOR_BECAME_SPONSOR` 把该浏览器的几轮标为 ✓（B12）。这只是统计的线索：拿到那个浏览器的随机键的任何发起方都能标。
  - **部署**：没有新迁移；运行一次 `QB_SETUP` 提出 `qb.ai.consult.visitor-daily`（重置时由首发直接发布）。

### 7.71 第一次打开的语言按所在地（需求方 2026-12-13、2026-12-26）

- **规则**：这台设备还没有记住语言（`localStorage` 没有 `jabiz.language`）时，按访客地址的国家定第一种语言；记住之后（所在地的猜测、本人在语言切换里选的、登录后账号保存的）严格按记住的，不再问所在地。国家取自 `GET /api/client/region`（平台 D74，不需登录，结果不保存）。
  - 学者 App 与发起方页面：由平台做（`@jabiz/client`，平台 D99；`main.tsx` 在第一次绘制前 `await languageReady()`，至多等 1.5 秒，等待时什么也不画、不转圈）。中国大陆（`CN`）→ 中文，日本 → 日语，其他与查不到 → 英语。带 `?ui=` 的邮件链接先于所在地。
  - 招商网站 `/biz/`：`quizbuks-web/biz/src/assets/site.js` 的 `languageOfRegion` / `guessByCountry`。只有从站外第一次打开英文页时才问；页面先隐藏（至多 1.5 秒），知道国家后直接到该语言的同一页，不出现先英文再跳转。映射与两个 App 相同。1.5 秒内没有回答即显示英文页，回答晚到（至多 10 秒）时记下来，访客还没碰页面就仍然转过去。
  - 香港、澳门、台湾（`HK`、`MO`、`TW`）→ 英语（需求方 2026-12-26 定；只有中国大陆是中文），三处一致。
  - 查不到国家（`known: false`）时不记住，下次打开再问。
- **招商网站的脚本只用 ES2017 以内的写法**（2026-12-25，太原一台手机的微信内置浏览器第一次打开是英文）：老的内置浏览器遇到一个不认识的写法（`?.`、`??`、对象展开、不带参数的 `catch`、数字分隔符、正则的后行断言）就整个脚本都不执行，所在地的跳转也就没有了，页面停在英文。`quizbuks-web/biz/test/syntax.test.ts` 把构建后的脚本按 ES2017 解析，写了更新的写法即测试失败。
- **排查"第一次打开不是我的语言"**：
  1. 请对方在同一个浏览器里打开 `/api/client/region`：`country` 是不是所在的国家。`known` 为 `false` 即地址查不到（地址库没放或过期见 §7.24；`JABIZ_TRUSTED_PROXIES` 不包括反向代理时所有人都是内网地址）。
  2. 国家是对的而语言不对：这个浏览器多半已经记住了语言（以前打开过、点过语言切换、或在这里登录过别的账号）。在页面的语言切换里选一次即可；要重现第一次打开，用无痕窗口或清掉这个站点的数据。
  3. 国家是对的、无痕窗口里仍是英文，且是较老的手机内置浏览器：看浏览器的内核版本；`/biz/` 的脚本能在 ES2017 的内核上解析，两个 App 的构建面向更新的浏览器，太老的内核打不开 App（不是语言问题）。
  4. 从中国大陆访问慢：回答可能晚于 1.5 秒，招商网站这一次先显示英文、回答到了再转；下一次打开已记住。

### 7.72 曝光视频（视频发布，Q127，需求方 2026-12-26）

一条视频加标题，没有题目也没有奖励（`docs/quizbuks/plans/impl/Q127.md`）；发起方这边叫「曝光视频」，学者这边叫「视频」。收的是曝光费（按看过的人数，每人的金额等于配送费的下限），不收配送费。照任何发布一样审核、暂停、下架；学者看够 `qb.exposure.seconds` 秒记一次「看过」（`qb_video_view`，每人每条一次）。

- **部署**：迁移 `V185` 给发布（只追加表，只加列）与卡片加列、建 `qb_video_view`；`V186` 给预付（普通表）加一列 `released_amount`。部署后运行一次 `QB_SETUP`：建下表的两个参数，`qb.video.views.max` 是受控参数，由另一位管理员发布；发布之前上限按 999,999,999。
- **看满即停**：每分钟的 `qb.video-ends`（第 30 秒）找出看过的人数 ≥ 预定人数的进行中视频发布，每个以 `QB_PUBLICATION_VIEWS_END` 结束（结束原因「预定的人数看满了」`VIEWS`，不是下架）。上报不取发布锁，所以任务运行前多出来的看过照记。任务失败由平台的任务告警覆盖；补跑用 `JOB_RUN_REQUEST`。
- **发起方自己结束**：`QB_PUBLICATION_END` 只用于视频发布（结束原因 `PUBLISHER`），进行中或已暂停时可用，结束后不能恢复。
- **没填结束日期**：上线时写成开始后 366 天；到期由 `qb.publication-tick` 照常结束。
- **参数**：

  | 参数 | 缺省 | 含义 | 改了以后 |
  |---|---|---|---|
  | `qb.video.views.max`（受控） | `1000000` | 一次发布预定人数的上限（1–999,999,999） | 只影响之后保存与提交的草稿 |
  | `qb.exposure.video.free-publishers`（受控，`QB_SETUP` 不建） | 首发：官方账号 | 曝光视频不收曝光费与受众费的发起方（用户编号，逗号分隔；空即没有） | 只影响之后提交的发布 |
  | `qb.video-view.daily-cap-per-user` | `0` | 每位学者每天（日本时间，`jabiz.fiscal-year-zone`）至多计多少条看过；`0` 即不限 | 立即生效；到上限后当天的上报答 `DAILY_CAP`、不记 |

- **曝光费**（费种与问答里的引导曝光视频相同：`EXPOSURE`，同一套预付、结算、核对与月报的类；开关同为 `qb.exposure.billing.enabled`）：提交时按 预定人数 × 运营商配送费价目的下限 + 税 冻结（`EXPOSURE` 预付），单价记在发布的 `exposureUnit`，预定人数同时是 `exposurePurchased`。**不用**运营商的曝光费价目、其范围与最少购买次数（那是引导曝光视频的）。只凭扫码或链接的曝光视频照收。结算由现有的 `qb.exposure-monthly` / `qb.exposure-final` 做：数的是 `qb_video_view` 的行，只算到预定人数，超出的照记不收；结束后的最终结算收完、其余由 `qb.prepayment-release` 退回（结束后一天内）。
  - **运营商没有配送费价目**：提交被拒 `QB_PUBLICATION_VIDEO_PRICE_MISSING`。由财务以 `QB_DISTRIBUTION_PRICE_SET` 给该运营商定价后再提交。
  - **追加人数**：`QB_VIDEO_VIEWS_TOP_UP`（报价 `QB_VIDEO_VIEWS_TOP_UP_QUOTE`），进行中或已暂停时可用；预定人数与已购一起增加，多冻结的是两个总数的差。不收曝光费的发布（提交时开关关着，或在免收名单上）只增加人数。问答的 `QB_EXPOSURE_TOP_UP` 不用于曝光视频。
  - **免收名单**：受控参数 `qb.exposure.video.free-publishers`（发起方的用户编号，逗号分隔；`QB_SETUP` 不建它）。名单上的发起方的曝光视频不冻结、不结算曝光费，按条件计费的受众费也不收；问答发布照收。首发把缺省运营商的负责人（官方账号）写进去并当场生效；以后改它走受控变更（一位提出、另一位发布），只影响之后提交的发布。
  - **快看满的提醒**：现有的 `qb.exposure-low` 也看曝光视频，邮件是 `qb.publication.viewers-low`（说的是人数；发起方可在账号里关掉）。
  - **审核期间的受众费**：按条件计费的受众费在提交时按「提交到结束」的天数冻结；上线时只收「上线到结束」的天数，审核占掉的那几天不收，留在预付里，结束后随 `qb.prepayment-release` 退回（结束后一天内）。**不是上线当场退回**（计划原写当场退回）：预付的应收额与报价明细在冻结时写定、此后不改，退回只有「撤回、未通过、审核超时、结束、账号删除」这几种原因，各带自己的分录与核对；为审核的几天另立一种「部分退回」要新增过账种类、月报的类与核对项，而这笔钱到结束时本来就由现有的释放退回。代价是这部分在发布进行期间不能另作他用。发起方在发布的费用页看到的是：冻结 N、剩余（审核那几天的部分）、已支付（按上线后的天数）；账单与收费记录上的金额同样只是上线后的天数。发起方问「审核那几天是不是也收了」时，对照该页的「已支付」与账单即可，剩余的一笔在结束后显示「已退回（发布已结束）」。
  - **预付退回后的「已支付」**：`qb_prepayment.released_amount`（V186）记下退回时还剩多少；`qb.sponsor.publication-prepayments` 的 `charged` 在退回后 = 冻结 − 退回的，之前 = 冻结 − 剩余。V186 之前已退回的行没有这个数，页面不显示「已支付」（此前页面在退回后把全额显示成已支付，是错的）。
  - **核对**：`qb.system.recon-exposure` 与 `qb.system.exposure-differences` 同样覆盖曝光视频（已结算数少于看过的、金额不符、结束后还有看过的记录）；处理办法同引导曝光视频的各项。
- **学者说看了却没记**：上报的答复说明原因。`TOO_SHORT` 没看够；`NOT_VISIBLE` 不在「谁能看」的范围里（地区、条件、未受邀、本人屏蔽了、境外视频在中国大陆）；`EXCLUDED` 是发布方本人或其店员；`NOT_LIVE` 已暂停或结束；`ALREADY` 以前记过。首页的预览与自动播放不计。
- **限流**：`QB_VIDEO_VIEW_REPORT` 每人每分钟 60 次、`QB_VIDEO_PUBLICATION_SAVE` 每人每分钟 120 次（`jabiz.process.rate-limits`）。

## 8. 升级到线 1.3（S0 的迁移 V29、V30）

S0（`shopify/S0-publisher.md`）给发布、档位、卡片、会话、分析、现金 / 兑换 / 电子奖品与码池、邀请加上 `publisher_kind`（已有的行全部为 `SPONSOR`），并把普通表的 `sponsor_id` 列改名为 `publisher_id`。
五张只追加表（发布、档位、现金、兑换、电子奖品的 `*_version`）由 V29 改名、V30 改回 `sponsor_id`：它们的行已被完整性封存，封存过的列不能改名（设计 21 §2.1，S0 §10）。
迁移只有 DDL、不改写行，但旧 jar 不能在新表上运行、新 jar 不能在旧表上运行（一步到位，同 V10 的锁拆分），所以**停机升级**：

1. 停止应用（`docker compose stop app` 或服务器的 `deploy-app.sh` 之前先停旧容器）。
2. 确认 Outbox 已投递完：`SELECT count(*) FROM sys_outbox WHERE delivered_time IS NULL`（表名以平台 `db/jabiz` 为准）为 0。
   事件 `qb.publication.status` 的载荷从 `sponsorId` 改为 `publisherKind` + `publisherId`：升级前未投递的这类事件，新版本的消费者读不到发布方，**什么也不做**（最坏丢一封发布状态的通知邮件，不影响数据）；钱包事件的载荷不变。
3. 启动新 jar：Flyway 依次执行 V29 与 V30（**一起执行，不要停在 V29**：只停在 V29 时一旦封存运行，V30 之后这些块会报告被改）。V29 做 `ALTER TABLE … RENAME COLUMN`、`ADD COLUMN … DEFAULT 'SPONSOR'` 再 `DROP DEFAULT`、`CHECK`、索引改名、重建视图 `qb_publication_owner`；V30 把五张只追加表的列名改回。`qb_attempt` 很大时 `CHECK` 的校验扫一遍表，秒级。
4. 升级后运行一次 `INTEGRITY_VERIFY`（或等每日的校验）：应当完好，升级前封存的行不报告 `MODIFIED`。
5. 启动检查无新告警；待审核的发布照常（审批绑定的内容不含发布方）；平台管理系统「发布」列表多出"发布方类型"一列。
6. 不需要再执行 `QB_SETUP`（没有新参数、新权限、新科目）。

回滚：恢复升级前的备份（§2.3）并启动旧 jar；没有反向迁移。
