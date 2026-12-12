---
name: mysql-slow-query-optimize
description: 分析和优化 MySQL 慢查询。当用户提供 EXPLAIN 结果、慢 SQL、执行计划，或询问索引优化、filesort、SQL 调优时使用。覆盖执行计划解读、联合索引设计、filesort 判断、索引成本估算。
---

# MySQL 慢查询优化

## 工作流程

### 1. 收集信息

需要拿到：

- 完整 SQL 文本
- `SHOW CREATE TABLE` 结果（表结构和现有索引）
- `EXPLAIN` 结果（若环境支持 MySQL 8.0.18+，优先取 `EXPLAIN ANALYZE`）
- 表当前行数量级（用于评估回表代价和索引空间占用）

如果当前会话已配置数据库连接或只读查询工具，直接通过只读语句自动拉取，不要让用户手抄：

```sql
-- 表结构（DDL + 现有索引）
SHOW CREATE TABLE <table>;

-- 执行计划
EXPLAIN <原始SQL>;

-- 表行数（大表可改查 information_schema.TABLES 的 TABLE_ROWS 预估值）
SELECT TABLE_ROWS, DATA_LENGTH, INDEX_LENGTH
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = '<db>' AND TABLE_NAME = '<table>';
```

若当前没有数据库连接，向用户一次性索取 `SHOW CREATE TABLE` 和 `EXPLAIN` 输出后再进入分析。

### 2. 确定业务场景

在本地代码仓库中搜索该 SQL 或对应 DAO/Mapper 方法，输出具体的代码文件路径与行号，说明该查询所处的业务入口、调用频率预期以及返回结果用途。

### 3. 分析执行计划

逐项检查 `EXPLAIN` 输出：

| 字段 | 关注点 |
| --- | --- |
| `type` | `ALL`/`index` 是危险信号；期望 `ref`/`range`/`const` |
| `key` | 实际选中的索引；若为 PRIMARY 但 WHERE 不含主键列，说明优化器在逃避排序 |
| `key_len` | 判断联合索引用到了哪些列 |
| `rows` | 预估扫描行数，越小越好 |
| `filtered` | 过滤后剩余比例；低于 10% 说明大量扫描被浪费 |
| `Extra` | `Using filesort`（额外排序）、`Using temporary`（临时表）需关注；`Using index` 是覆盖索引（好） |

**重点判断**：优化器是否为了避免 `filesort` 而选择了全表或全索引倒序扫描。典型特征是 `key=PRIMARY`、`type=index`、`filtered` 很低，但 `Extra` 没有 `Using filesort`。

### 4. 诊断根因

对照以下常见问题：

- **缺少过滤+排序兼容的索引**：WHERE 有等值条件，ORDER BY 有排序列，但索引无法同时支持两者
- **范围列截断索引**：`IN`/`BETWEEN`/`>`/`<` 等范围条件之后的索引列无法用于排序
- **统计信息不准**：`rows` 估算与实际偏差大，导致优化器选错索引
- **回表代价被高估**：优化器认为回表太多，倾向全表扫描
- `SELECT *` 导致无法使用覆盖索引

### 5. 设计索引

遵循以下规则（详见 [reference.md](reference.md)）：

1. **等值条件在前，排序列在后**：`WHERE a=? AND b=? ORDER BY c` → 索引 `(a, b, c)`
2. **范围列放在排序列之前会阻断排序**：`WHERE a=? AND b IN (...) ORDER BY c` → 索引用 `(a, c)` 而非 `(a, b, c)`
3. **不要把范围列和排序列混放**：`IN` 列表有 2 个以上值时，后续列无法保证全局有序
4. **选择性高的等值列优先**：区分度高的列放索引前面
5. **覆盖索引**：如果查询只取少数列，考虑把这些列都放进索引避免回表
6. **检查现有索引冗余**：新索引是否是旧索引的前缀扩展，能否替代旧索引

### 6. 评估成本

新增索引前估算：

- **空间**：二级索引每条记录约 = 索引列字节数 + 主键字节数 + 10~15 字节开销。两个 BIGINT 列约 30~40 字节/条
- **写入**：INSERT 需要维护新索引；UPDATE 只有涉及索引列时才维护；DELETE 需要从索引移除
- **参考量级**：100 万行约 35 MB，1000 万行约 350 MB（两个 BIGINT 列）

### 7. 验证

加完索引后执行：

```sql
EXPLAIN ANALYZE SELECT ...;
```

确认：

- `key` 命中新索引
- `type` 变为 `ref` 或 `range`
- `actual rows` 大幅下降
- 无 `Using filesort`（如果索引设计正确）

### 8. 输出优化结论

最终输出**必须包含以下全部内容，可按需补充其他关键信息**：

1. **完整的执行计划**：贴出原始 `EXPLAIN` / `EXPLAIN ANALYZE` 的完整结果（含 `type`、`key`、`key_len`、`rows`、`filtered`、`Extra` 等所有字段），不得省略或只给结论。
2. **业务场景**：这条 SQL 对应的业务语义（如“取最新 N 条”“按条件游标分页”等），结构化说明其调用背景。
3. **代码位置**：SQL 在本地项目中的具体文件路径与行号（`file_path:line_number`），指明调用入口（若仅分析独立 SQL 无仓库上下文，注明未提供代码仓库）。
4. **原因**：慢查询的根因分析（如缺索引、`filesort`、优化器逃避排序、回表代价过高、`SELECT *` 等），说明执行计划为何是当前形态。
5. **优化建议（含推导过程）**：给出具体优化方案（改 SQL / 加索引 / 改分页方式等），并写出推导过程——为什么这样排布等值列、排序列与范围列，备选方案对比与取舍理由；给出推荐的索引 DDL，以及是否可以下线冗余旧索引。
6. **预期执行计划变更**：优化后 `EXPLAIN` 预计如何变化（`type`、`key`、`rows`、`Extra` 的前后对比，是否消除 `filesort`）。
7. **索引成本估算**：新增索引的空间占用、对写入（INSERT/UPDATE/DELETE）的影响，按当前表行数量级估算。

## 核心规则速查

```text
联合索引列顺序：等值列 → 排序列 → （范围列不要放在排序列前面）

能避免 filesort 的条件：
  ORDER BY 的列必须是索引的连续后缀
  这些列前面的索引列必须全部是等值条件（=）
  IN 列表只有一个值时等值，多个值时算范围

type 性能排序：
  system > const > eq_ref > ref > range > index > ALL
```
