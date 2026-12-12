# MySQL 慢查询优化参考

## 一、EXPLAIN 各列详解

| 列名 | 说明 |
|---|---|
| `id` | Query Block 序列号，子查询/UNION 时会有多行 |
| `select_type` | SIMPLE（简单查询）、PRIMARY（最外层）、SUBQUERY（子查询）、DERIVED（物化表）、UNION 等 |
| `table` | 表名或别名 |
| `partitions` | 分区表命中的分区，NULL 表示非分区表 |
| `type` | 访问类型，见下方性能排序 |
| `possible_keys` | 可能使用的索引 |
| `key` | 实际选择的索引 |
| `key_len` | 使用的索引字节长度，可判断用到了联合索引的哪些列 |
| `ref` | 索引等值比较的对象（const 或前表列） |
| `rows` | 优化器预估扫描的行数 |
| `filtered` | 通过 WHERE 条件后剩余的百分比，越低说明浪费越多 |
| `Extra` | 额外信息，见下方常见值 |

### type 性能排序（从好到差）

```text
system > const > eq_ref > ref > ref_or_null > range > index_merge > index > ALL
```

- `const`：主键或唯一索引等值匹配，最多一行
- `eq_ref`：JOIN 时被驱动表用主键/唯一索引等值关联
- `ref`：非唯一索引或唯一索引前缀的等值查找
- `range`：索引范围扫描（IN、BETWEEN、>、< 等）
- `index`：全索引扫描（扫整个二级索引）
- `ALL`：全表扫描（扫聚簇索引）

### Extra 常见值

| 值 | 含义 |
|---|---|
| `Using where` | 索引扫描后用 WHERE 过滤行（正常） |
| `Using index` | 覆盖索引，不需要回表（好） |
| `Using filesort` | 需要额外排序（需关注，但不一定慢） |
| `Using temporary` | 使用了临时表（常见于 GROUP BY、DISTINCT、UNION） |
| `Using index condition` | 索引条件下推（ICP），在存储引擎层过滤 |

## 二、filesort 原理

### 什么是 filesort

当索引返回的行顺序不满足 `ORDER BY` 要求时，MySQL 必须额外排序：
- 结果集小于 `sort_buffer_size`：内存中排序
- 超过时：分块写磁盘文件再归并排序

名字里有 "file" 但不一定写磁盘。

### 何时能避免 filesort

`ORDER BY col1, col2` 能利用索引免排序，当且仅当：
1. ORDER BY 的列是所用索引的连续后缀
2. 这些列前面的所有索引列都是**等值条件**（`=`）
3. 排序方向与索引一致（或全部反向）

```text
索引 (a, b, c)

WHERE a=? AND b=? ORDER BY c        → 能避免（a、b 等值，c 是后缀）
WHERE a=? ORDER BY b,c              → 能避免（a 等值，b、c 是后缀）
WHERE a=? AND b IN (...) ORDER BY c → 不能（b 是范围条件，截断了 c 的有序性）
WHERE a=? AND b>? ORDER BY c        → 不能（b 是范围条件）
WHERE a=? ORDER BY c                → 不能（b 被跳过，c 不是连续后缀）
```

### IN 的特殊处理

- `IN (单个值)`：MySQL 优化为等值，后续列可排序
- `IN (两个及以上值)`：拆成多个索引区间，每个区间内有序但区间之间无序，等同于范围条件
- 这就是为什么 `status IN (1,2,3)` 会阻断后面 `id` 的排序

## 三、联合索引设计规则

### 列顺序原则

```text
等值列 → 排序列 → （范围列不放排序列前面）
```

1. **等值条件列放最前面**：`WHERE a=? AND b=?` → `(a, b, ...)`
2. **ORDER BY 列紧跟等值列之后**：`WHERE a=? ORDER BY c` → `(a, c)`
3. **范围条件列不要放在排序列前面**：会截断排序列的索引有序性
4. **选择性高的等值列优先**：区分度高（cardinality 大）的列放前面，缩小扫描范围
5. **GROUP BY 列类似 ORDER BY**：也可以利用索引有序性

### 典型案例

```sql
-- 查询
WHERE merchant_id = ? AND status IN (1,2,3) AND type IN (0,4,5,6,7) AND is_popup = 1
ORDER BY id DESC LIMIT 5000

-- 好索引
(merchant_id, id)
-- merchant_id 等值，id 排序；status/type/is_popup 回表过滤

(merchant_id, is_popup, id)
-- 更好：merchant_id 和 is_popup 都是等值，id 排序
-- is_popup 选择性高时可大幅减少回表

-- 不好的索引
(merchant_id, status, id)
-- status IN (...) 是范围条件，id 无法用于排序，仍 filesort

(merchant_id, status)
-- status 是范围，且没有 id，必须 filesort + 回表
```

### 覆盖索引

如果查询只需要索引中的列，MySQL 不需要回表：

```sql
-- 索引 (merchant_id, id, status)
SELECT id, status FROM t WHERE merchant_id = ? ORDER BY id DESC
-- Extra: Using index（覆盖索引）
```

`SELECT *` 通常无法使用覆盖索引（除非把所有列塞进索引）。

### 索引冗余判断

- `(a, b)` 冗余于 `(a, b, c)`（前缀重复）
- `(a, b)` 和 `(a, c)` 不冗余（第二列不同）
- 加新索引前检查是否可以扩展已有索引

## 四、优化器选错索引的常见原因

### 成本估算偏差

MySQL 基于成本（CBO）选择执行计划，成本 = IO 成本 + CPU 成本：
- 统计信息过旧：`ANALYZE TABLE 表名;` 更新
- `eq_range_index_dive_limit`：IN 列表过长时跳过 index dive，用统计信息估算，可能不准
- 优化器高估了回表代价，选择全表扫描

### 典型反模式：为避免 filesort 走全表

```text
方案 A：走二级索引 → 精确定位 → 回表 → filesort
方案 B：走 PRIMARY → 全表倒序扫描 → 无 filesort
```

当 `LIMIT` 较小但 `filtered` 很低时，优化器可能认为方案 B 更便宜，
实际上为凑够 LIMIT 需要扫描大量行（`LIMIT / filtered`）。

## 五、索引成本估算

### 空间估算

InnoDB 二级索引每条记录：
- 索引列字节数之和
- 主键列字节数（如果索引未显式包含主键）
- 记录头约 5~7 字节
- 页填充率约 75%

快速估算：
```text
两个 BIGINT 列：约 30~40 字节/条
100 万行：约 35 MB
1000 万行：约 350 MB
1 亿行：约 3.5 GB
```

查询实际大小：
```sql
SELECT INDEX_LENGTH/1024/1024 AS index_mb
FROM information_schema.TABLES
WHERE TABLE_NAME='表名';
-- 加索引前后差值即为新索引大小
```

### 写入成本

- INSERT：每多一个二级索引多一次 B+Tree 插入
- UPDATE：只有更新索引列时才维护该索引
- DELETE：从每个二级索引中移除条目
- 随机插入（非自增列）可能导致页分裂

## 六、EXPLAIN ANALYZE

MySQL 8.0.18+ 支持实际执行并输出真实数据：

```text
-> Index scan on t using PRIMARY (reverse)  (cost=... rows=...)
    (actual time=... rows=... loops=...)
```

关键看 `actual rows`（实际扫描行数）与估算 `rows` 的差异。

## 七、完整案例

### merchant_notification 慢查询

**SQL：**
```sql
SELECT * FROM merchant_notification
WHERE merchant_id = 100042
  AND status IN (1,2,3) AND type IN (0,4,5,6,7) AND is_popup = 1
ORDER BY id DESC LIMIT 5000;
```

**表索引：** `PRIMARY(id)`, `idx_merchant_status(merchant_id, status)`

**EXPLAIN 结果：**

| 列 | 值 | 问题 |
|---|---|---|
| type | index | 全索引扫描 |
| key | PRIMARY | 为避免排序选了主键 |
| rows | 8227 | 预估扫描行数 |
| filtered | 3.04% | 97% 扫描被浪费 |
| Extra | Using where | 无 filesort 但需要逐行过滤 |

**诊断：** 优化器在「走 `idx_merchant_status` + `filesort`」和「走 `PRIMARY` 全表倒序扫描」之间选了后者，但 `filtered` 仅 3.04%，实际需扫描约 16 万行。

**推荐索引：** `(merchant_id, id)` 或 `(merchant_id, is_popup, id)`

**结果：** `type` 变为 `ref`，按 `merchant_id` 精确定位后按 `id` 倒序读取，无 `filesort`，扫描行数降到该商户的通知量级。
