> 自动生成，请勿在 Wiki 上编辑。来源：[`docs/quizbuks/operations.md`](https://github.com/staunch0515/jabiz/blob/1.3/quizbuks/docs/quizbuks/operations.md)（分支 `1.3/quizbuks`）。

> 第 2 / 2 部分（文档过长，按章节分页）：[1](QuizBuks-operations) · **2**

### 7.62 发起方的多张知识结构图（Q118a1）

`docs/quizbuks/plans/Q118-multiple-trees.md`。

- **上限**：普通参数 `qb.tree.sponsor.max-trees`，缺省 10（以前 1）。`QB_SETUP` 不改已建立的值：已有的安装在平台管理系统的参数中把它改成 10 一次（`PARAM_SET`），对之后的新建立即生效。到上限时新建报 422 `QB_TREE_LIMIT`；调低不影响已有的图。
- **跨图引用**：发起方图的条件只引用本图的节点。保存或提交草稿时，新加的跨图引用报 `QB_TREE_OTHER_GRAPH`（与其他问题一起按节点列出），草稿不能提交；已生效版本中原有的引用（引用学者平台图的节点）照旧有效，沿用到新版本也可以。不迁移、不告警；发起方问起时，说明改成本图的节点（Q118a2 之后可改成"有成就"）。平台模板与运营商副本的引用规则不变。
- **页面**：发起方页面的条件编辑器只列本图的节点；原有的跨图引用照旧显示名称（"…（平台的图 …）"）并可删除。
- **成就目录**（Q118a2-1）：每个发起方的成就在普通表 `qb_achievement`，只经 `QB_ACHIEVEMENT_SAVE` / `QB_ACHIEVEMENT_RETIRE`（发起方本人）写入，数量上限是普通参数 `qb.achievement.sponsor.max`（缺省 100，`QB_SETUP` 新建；已有的安装执行一次 `QB_SETUP` 即补上）。停用的成就不再能被新版本选用，已点亮的照旧有效。发起方图的节点选了成就，证书名称就是成就的名称；只有证书名称、没有成就的旧节点照旧签发证书。客服按发起方查目录读默认数据视图 `QbAchievement`（`qb.admin.trees.read`）。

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
