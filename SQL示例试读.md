# SQL 示例试读：CREATE TABLE ... DISTRIBUTE BY HASH

> 本文档由 蒋雨佟（GitHub: jyt225）编写，用于课程 Git 作业：从 OpenTenBase 项目文档中选取一条 SQL 示例，
> 说明它的用途、阅读顺序和各部分的含义，并邀请同学试读。
> 请同学按第 3 节的顺序阅读原文，对照第 4 节的讲解，最后核对第 5 节的预期结果。

---

## 1. 原示例链接

- 官方仓库原文（含行号定位，示例位于第 361–432 行）：
  https://github.com/OpenTenBase/OpenTenBase/blob/master/doc/src/sgml/start.sgml#L361-L432
- 本 Fork 中同一位置：
  https://github.com/jyt225/OpenTenBase/blob/master/doc/src/sgml/start.sgml#L361-L432

示例出自 OpenTenBase 官方文档《Getting Started》（`doc/src/sgml/start.sgml`）中
「Creating a Postgres-XL cluster」一节的"快速体验"部分。文档源文件是 SGML 格式
（PostgreSQL 文档体系），其中的 `<screen>` 块记录的就是在 `psql` 里实际执行过的命令和输出。

---

## 2. 这条示例的用途

这条示例演示了 **OpenTenBase（Postgres-XL 体系）最核心的能力：创建一张按 HASH 分布的分片表，
并验证数据确实被打散存储到了不同的数据节点（Datanode）上**。

OpenTenBase 是腾讯开源的分布式数据库，集群由 GTM、Coordinator（协调节点，简称 CN）和
Datanode（数据节点，简称 DN）组成。一张表的数据放在哪个 DN 上，由建表时的
`DISTRIBUTE BY` 子句决定。理解了这条示例，就理解了 OpenTenBase 的"分布键"这一入门关键概念。

示例的完整动作链是：**建分布表 → 查看表定义确认分布方式 → 灌入 100 行数据 → 用聚合查询验证 100 行被拆散到两个 DN 上**。

---

## 3. 阅读顺序（建议四步）

打开原示例链接后，按下面四步、从上往下读（行号为原文中的位置）：

1. **第 364 行 · 建表语句** —— 先读 `CREATE TABLE disttab(...) DISTRIBUTE BY HASH(col1);`
   这条 SQL 本身：先看括号里的三个列定义，最后看表外的分布子句。
2. **第 366–375 行 · `\d+ disttab` 的输出** —— 验证表结构：对照第 1 步的建表语句，
   检查三列的类型是否和自己预期一致，重点看输出末尾的
   `Distribute By: HASH(col1)` 和 `Location Nodes: ALL DATANODES` 两行。
3. **第 399 行 · INSERT 灌数据** —— 读插入语句，思考 `generate_series` 生成的是什么数据，
   一共有多少行会被插入。
4. **第 408 行和第 424 行 · 两条 SELECT 验证** —— 先看 `count(*)` 确认总行数是 100；
   再看按 `xc_node_id` 分组的 `count(*)`，确认 100 行确实落到了两个不同的 DN 上。

> 提示：第 379–395 行还有一张 `DISTRIBUTE BY REPLICATION` 的复制表（repltab），
> 它是分布表（HASH）的对照物——复制表在每个 DN 上存完整副本。建议读完本示例后再回头对比，
> 第 424 行与第 437–448 行的差异正好说明"分片存储"与"整表复制"的区别。

---

## 4. 各部分的含义

### 4.1 建表语句（第 364 行）

```sql
testdb=# CREATE TABLE disttab(col1 int, col2 int, col3 text) DISTRIBUTE BY HASH(col1);
```

| 部分 | 含义 |
| --- | --- |
| `testdb=#` | psql 的提示符，说明当前连接在 `testdb` 数据库；`#` 表示当前用户是超级用户 |
| `CREATE TABLE disttab` | 创建一张名为 `disttab` 的表（disttab = distributed table 的缩写） |
| `col1 int, col2 int, col3 text` | 定义三个列：`col1`、`col2` 是整型，`col3` 是文本类型 |
| `DISTRIBUTE BY HASH(col1)` | **本示例的核心**：声明表的分布方式为按 `col1` 的哈希值分片，即同一行数据根据 `col1` 的哈希值路由到对应的 DN 存储。`col1` 就是这张表的"分布键" |

下一行 `CREATE TABLE` 是 psql 返回的命令成功提示。

### 4.2 `\d+ disttab` 的输出（第 366–375 行）

`\d+` 是 psql 的内部命令（以反斜杠开头，不是 SQL），用来查看表的详细定义：

| 输出部分 | 含义 |
| --- | --- |
| `Table "public.disttab"` | 表名及其所属的模式（schema），`public` 是默认模式 |
| `Column / Type / Storage` 三行 | 逐列显示列名、数据类型、存储方式（`plain` 表示定长存储，`extended` 用于可能超长的 text 数据） |
| `Has OIDs: no` | 表没有对象标识符列（PostgreSQL 旧特性，现代版本默认关闭） |
| `Distribute By: HASH(col1)` | 确认分布方式为按 `col1` 哈希分片——与建表语句呼应 |
| `Location Nodes: ALL DATANODES` | 数据会分布在集群中**所有**的 Datanode 上 |

### 4.3 INSERT 语句（第 399 行）

```sql
testdb=# INSERT INTO disttab SELECT generate_series(1,100), generate_series(101, 200), 'foo';
```

| 部分 | 含义 |
| --- | --- |
| `INSERT INTO disttab SELECT ...` | 不写 `VALUES`，而是把 `SELECT` 的结果整批插入 `disttab` |
| `generate_series(1,100)` | 集合返回函数，产生 1, 2, 3, …, 100 共 100 个数，作为 `col1` |
| `generate_series(101, 200)` | 同样产生 100 个数：101, 102, …, 200，作为 `col2` |
| `'foo'` | 字符串常量，100 行里 `col3` 全部为 `'foo'` |

两个 `generate_series` 各产生 100 行、一行对一行配对，所以一共插入 **100 行**。
下一行输出 `INSERT 0 100` 中，`0` 是对象的 OID（本版本不再返回 OID），`100` 就是插入的行数。

### 4.4 两条 SELECT 验证语句（第 408 行、第 424 行）

```sql
testdb=# SELECT count(*) FROM disttab;
```

`count(*)` 统计表的总行数，用于确认第 3 步确实插入了 100 行——预期结果为 100。

```sql
testdb=# SELECT xc_node_id, count(*) FROM disttab GROUP BY xc_node_id;
```

| 部分 | 含义 |
| --- | --- |
| `xc_node_id` | OpenTenBase 的系统隐藏列，每行数据都带这个值，记录该行**实际存储在哪个 DN** 上 |
| `count(*) ... GROUP BY xc_node_id` | 按"存储在哪个 DN"分组计数，即统计每个 DN 各存了多少行 |

如果 100 行全部集中在一个 DN 上，这个查询只会返回 1 行——那就说明分布没有生效；
示例中返回 2 行（两个 DN 各存 42 行和 58 行），证明 **HASH 分布真的把数据拆散了**。
原文还特意提醒：两个节点行数不相等（42 对 58）是**正常现象**，因为哈希函数并不保证绝对均匀。

---

## 5. 预期结果（按原文输出推导标注）

下面列出的输出全部来自官方文档原文的记录，是本示例的**预期结果**。
其中与运行环境无关、可以确定的部分：总行数 100、返回 2 行（两个节点各一组）；
两个节点各自的行数 42 / 58 是官方文档中的示例输出，作为预期结果参考——
换一个集群或换一批数据，具体数字可能不同，但"总和等于 100、且分到多个节点"这两点必然成立。

**第 1 步预期结果：**

```
CREATE TABLE
```

**第 2 步预期结果（\d+ disttab）：**

```
                        Table "public.disttab"
 Column |  Type   | Modifiers | Storage  | Stats target | Description
--------+---------+-----------+----------+--------------+-------------
 col1   | integer |           | plain    |              |
 col2   | integer |           | plain    |              |
 col3   | text    |           | extended |              |
Has OIDs: no
Distribute By: HASH(col1)
Location Nodes: ALL DATANODES
```

**第 3 步预期结果：**

```
INSERT 0 100
```

**第 4 步预期结果：**

```
-- SELECT count(*) FROM disttab;
 count
-------
   100
(1 row)

-- SELECT xc_node_id, count(*) FROM disttab GROUP BY xc_node_id;
 xc_node_id | count
------------+-------
 -560021589 |    42
  352366662 |    58
(2 rows)
```

---

## 6. 请同学试读

请打开第 1 节的原示例链接（建议从 `#L361` 处开始），按第 3 节的四步顺序读一遍，
边读边对照第 4 节的表格解释，最后把原文里的输出和第 5 节的预期结果核对一下。
读完这条之后，推荐接着看原文第 379–448 行的复制表（REPLICATION）部分，
体会"分片存储"和"整表复制"两种分布方式在 `xc_node_id` 分组结果上的区别。
