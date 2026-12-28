# PerfettoSQL pipe 语法参考

> **警告：**pipe 语法是**实验性的、不稳定的**。**不要**在仪表盘、脚本或生产查询中依赖它。任何内容都可能并且终将发生破坏，恕不另行通知。在 PerfettoSQL 标准库之外，需要通过 `PERFETTO PRAGMA pipelines = 1;` 在连接上启用它。

相关页面：

- [PerfettoSQL pipe 语法入门指南](/docs/analysis/perfetto-sql-pipe-getting-started.md)
- [迁移到 PerfettoSQL pipe 语法](/docs/analysis/perfetto-sql-pipe-migration.md)
- [PerfettoSQL pipe 运算符实现说明](/docs/design-docs/perfetto-sql-pipelines.md)

---

## Pragma 与语句形式

### `PERFETTO PRAGMA pipelines` {#perfetto-pragma-pipelines}

为当前连接开启或关闭 pipe 语法。标准库始终可以使用它。

```sql
PERFETTO PRAGMA pipelines = 1;  -- 开启
PERFETTO PRAGMA pipelines = 0;  -- 关闭
```

该值必须是非负整数字面量；任何非 `0` 的值都会开启 pipeline。该 pragma 名称区分大小写。

### 顶层形式

pipeline 可以是一条独立的语句，也可以作为 `PERFETTO TABLE` 的主体：

```sql
<pipeline>;

CREATE [OR REPLACE] PERFETTO TABLE <table_name> [(<schema>)] AS
<pipeline>;
```

它目前还不能作为视图、函数或 `WITH` 子句的主体，也不能出现在子查询内部。

一个 `<pipeline>` 由一个源加上任意数量的阶段组成：

```railroad pipeline
Diagram(
  NonTerminal('source-clause'),
  ZeroOrMore(Sequence(Terminal('|>'), NonTerminal('stage'))))
```

- `|>` 的 `|` 和 `>` 之间必须连续书写、不能有空格。
- `TREE`、`ACCUMULATE`、`UP`、`DOWN`、`INTERVAL`、`INTERVALS`、`INTERSECTION`、`FLATTEN`、`FILL`、`GAPS`、`EVENTS`、`KEEPING`、`OPEN`、`CLOSING`、`AGGREGATE`、`PER`、`EXTEND`、`GRAPH`、`BFS`、`DFS`、`DOMINATOR`、`NODES` 和 `EDGES` 不是保留字，因此仍可在 SQL 中用作名称。
- 别名始终需要 `AS`：应写 `FROM slice AS s`，而不是 `FROM slice s`。

`<source-clause>` 是 [`FROM`](#from)、[`INTERVAL INTERSECTION OF`](#interval-intersection-of) 或 [`GRAPH ... TREE`](#graph-tree)。`<stage>` 是以下之一：

```railroad stage
Diagram(Choice(0,
  Link(Terminal('WHERE'), '#where'),
  Link(Terminal('DISTINCT'), '#distinct'),
  Link(Terminal('ORDER BY'), '#order-by'),
  Link(Terminal('LIMIT'), '#limit'),
  Link(Terminal('LIMIT ... PER'), '#limit-per'),
  Link(Terminal('INTERVAL FLATTEN'), '#interval-flatten'),
  Link(Terminal('INTERVAL FILL GAPS'), '#interval-fill-gaps'),
  Link(Terminal('INTERVAL KEY OVERLAPPING'), '#interval-key-overlapping'),
  Link(Terminal('INTERVAL MERGE OVERLAPPING'), '#interval-merge-overlapping'),
  Link(Terminal('INTERVALS FROM EVENTS'), '#intervals-from-events'),
  Link(Terminal('TREE ACCUMULATE'), '#tree-accumulate'),
  Link(Terminal('TREE KEY PATHS'), '#tree-key-paths'),
  Link(Terminal('TREE MERGE PATHS'), '#tree-merge-paths'),
  Link(Terminal('AGGREGATE'), '#aggregate'),
  Link(Terminal('SELECT'), '#select'),
  Link(Terminal('EXTEND'), '#extend'),
  Link(Terminal('DROP'), '#drop'),
  Link(Terminal('RENAME'), '#rename'),
  Link(Terminal('SET'), '#set'),
  Link(Terminal('AS'), '#as')))
```

### 共享规则

`<source>` 是一个表或子查询，可带可选的别名：

```railroad source
Diagram(
  Choice(0,
    NonTerminal('table-name'),
    Sequence(Terminal('('), NonTerminal('select-stmt'), Terminal(')'))),
  Optional(Sequence(Terminal('AS'), NonTerminal('alias'))))
```

`<column>` 可以由别名限定：

```railroad column
Diagram(Optional(Sequence(NonTerminal('alias'), Terminal('.'))), NonTerminal('name'))
```

`<per-clause>` 列出用于将行划分为组的列：

```railroad per-clause
Diagram(Terminal('PER'), OneOrMore(NonTerminal('column'), Terminal(',')))
```

重复列出的列不会产生新的分组，且只输出一次。

### 限制

- pipeline 最多输出 256 列。
- 源的每一列都必须有一个互不相同的名称，由字母、数字和 `_` 组成且不以数字开头。即使对于会被后续阶段删除的列也是如此：
  - 没有名称的列（如 `SELECT 1 + 1`）会失败并报错 `expected every column to have a name, but column <n> has none: give it one with AS`。
  - 不是有效标识符的名称会失败并报错 `expected every column to have a valid name, but '<name>' is not one: give it one with AS`。
  - 两个列共用一个名称会失败并报错 `expected distinct column names, but there are two named '<name>'`。

---

## 源

### `FROM` {#from}

```railroad
Diagram(Terminal('FROM'), NonTerminal('source'))
```

- `<table-name>` 是表、视图，或展开后为这两者之一的宏。不支持 `main.t` 这类带 schema 限定的名称。
- `<select-stmt>` 是任意 SQL `SELECT`。
- **限定符：**`FROM slice` 允许把列写成 `slice.<col>`；`FROM slice AS s` 则改为 `s.<col>`。未加别名的子查询没有限定符，直到后续的 `|> AS <alias>` 为止。

### `INTERVAL INTERSECTION OF` {#interval-intersection-of}

找出两个或多个源的区间相互重叠的位置：

```railroad
Diagram(
  Terminal('INTERVAL'), Terminal('INTERSECTION'), Terminal('OF'),
  Terminal('('), OneOrMore(NonTerminal('source'), Terminal(',')), Terminal(')'),
  Optional(NonTerminal('per-clause')))
```

#### 要求

- 至少两个源。
- 每个源都有自己的别名。表名本身就是自己的别名；子查询需要 `AS <alias>`。
- 每个源都有 `ts` 和 `dur`，以及每一个 `PER` 列。`PER` 中按不带别名的方式命名这些列。

#### 输出

对于在 `PER` 列上取值一致的行，每个源各有一行相互重叠的每个区域 `[ts, ts + dur)`，都会产生一行。

| 列 | 按裸名称可找到 | 通过别名可找到 |
| :--- | :--- | :--- |
| 区域 `ts`、`dur` | 是 | 否 |
| 每个源自己的 `ts`、`dur` | 否 | `<alias>.ts` |
| 第一个源的 `PER` 列 | 是 | 是 |
| 后续源的 `PER` 列 | 否 | 是 |
| 其余所有源列 | 是，仅当只有一个源拥有该列 | 是 |

被两个源共有的裸名称是有歧义的；当某处引用它时就会出错。

`*`、`|> AS <alias>` 以及在交集处结束的 pipeline 的结果，都持有按裸名称可找到的列：先是区域的 `ts` 和 `dur`，然后是按顺序排列的各源的列。当两个源共用一个列名时，两份副本都会出现在结果中，这样的结果便无法保存为表。请添加一个 `|> SELECT`，通过别名来命名这些列。

区间规则：

- **半开：**`[0, 10)` 与 `[10, 20)` 不重叠。
- **点：**`dur = 0` 的行是 `ts` 这一时刻。当 `a <= ts < b` 时，它与 `[a, b)` 重叠；它也与同一时刻的另一个点重叠。产生的区域 `dur = 0`。
- **`NULL` 边界：**`ts` 或 `dur` 为 `NULL` 的行会被跳过。
- **负边界：**`ts` 或 `dur` 为负会报错 `ts or dur is below zero`。这包括未完成 slice 或 `INTERVALS FROM EVENTS ... KEEPING LAST OPEN` 产生的 `dur = -1`：请先过滤掉这些行，或先用 `CLOSING LAST AT` 闭合它们。
- **溢出：**`ts + dur` 超出 64 位范围会失败并报错 `integer overflow`。
- **`PER` 列中的 `NULL`：**在某个 `PER` 列上为 `NULL` 的行在该列上视为一致，与 `GROUP BY` 的行为相同。

### `GRAPH ... TREE` {#graph-tree}

把图归约为一棵树，覆盖从一组种子出发可达的节点：

```railroad
Diagram(
  Terminal('GRAPH'), Choice(0, Terminal('BFS'), Terminal('DFS'),
    Terminal('DOMINATOR')),
  Terminal('TREE'),
  Terminal('NODES'), NonTerminal('source'),
  Terminal('EDGES'), NonTerminal('source'),
  Terminal('FROM'), NonTerminal('source'))
```

```sql
GRAPH DOMINATOR TREE
  NODES heap_graph_object
  EDGES (SELECT owner_id AS src, owned_id AS dst FROM heap_graph_reference)
  FROM (SELECT id FROM heap_graph_object WHERE root_type IS NOT NULL)
|> TREE ACCUMULATE UP SUM(self_size) AS retained_size
```

#### 要求

- `NODES` 有一个 `id` 列，`EDGES` 有 `src` 和 `dst` 列，`FROM` 有一个 `id` 列。它们都持有整数。
- 任何两个节点的 `id` 都不相同，且每个节点都有一个。

#### 输出

从种子可达的每个节点产生一行，包含 `NODES` 的所有列和 `parent_id`（即该节点在树中的父节点的 `id`）。根节点的 `parent_id` 为 `NULL`。名为 `parent_id` 的 `NODES` 列不会被携带。父节点排在其子节点之前。`NODES` 可以指定别名，用于限定它的列。

| 类型 | 根 | 节点的父节点 |
| :--- | :--- | :--- |
| `BFS` | 每个种子 | 搜索到的第一个有边指向它的节点 |
| `DFS` | 未被更早的种子到达的每个种子 | 到达它时所来自的节点 |
| `DOMINATOR` | 每个种子 | 它的直接支配节点 |

#### 图规则

- **顺序：**种子按其行到达的顺序被搜索，每个节点的边也按同样的顺序被跟随。当一个节点可以从多个同等合适的父节点到达时，由该顺序决定选哪一个，因此可以对 `FROM` 或 `EDGES` 排序来控制选择。
- **缺失节点：**`id` 不是任何节点或为 `NULL` 的边或种子会被忽略。`NODES` 可以是 `EDGES` 所描述的图的子集。
- **支配节点：**一个节点的支配节点，是从种子到它的每条路径都会经过的节点，就好像还有一个额外的节点向每个种子连了一条边。

---

## 聚合

`INTERVAL FLATTEN`、`TREE ACCUMULATE` 和 `AGGREGATE` 接受一个 `<aggregate-list>`，并以相同的方式处理每个聚合：

```railroad aggregate-list
Diagram(OneOrMore(
  Sequence(NonTerminal('aggregate'), Terminal('AS'), NonTerminal('name')),
  Terminal(',')))
```

```railroad aggregate
Diagram(Choice(0,
  Sequence(Terminal('COUNT'), Terminal('('), Terminal('*'), Terminal(')')),
  Sequence(
    Choice(0, Terminal('COUNT'), Terminal('SUM'), Terminal('MIN'),
           Terminal('MAX')),
    Terminal('('), NonTerminal('column'), Terminal(')')),
  Sequence(
    Terminal('ARG_MAX'), Terminal('('), NonTerminal('arg'), Terminal(','),
    NonTerminal('value'), Terminal(')')),
  Sequence(
    Terminal('PERCENTILE_DISC'), Terminal('('), NonTerminal('column'),
    Terminal(','), NonTerminal('fraction'), Terminal(')'))))
```

- **形式：**每个聚合都需要一个 `AS` 名称。表达式、`DISTINCT`、`FILTER`、`OVER` 和其他函数都会被拒绝。
- **`COUNT(*)`** 对行计数，**`COUNT(column)`** 对该列不为 `NULL` 的行计数。
- **`SUM`、`MIN` 和 `MAX`** 会跳过 `NULL`，并在所有值都为 `NULL` 时返回 `NULL`。
- **`ARG_MAX(arg, value)`** 给出 `value` 最大的那一行的 `arg`，例如最长 slice 的名称。`value` 为 `NULL` 的行会被跳过；所有 `value` 皆如此时返回 `NULL`。在并列最大的行中，`AGGREGATE` 里最先到达的获胜；在其他场合哪一行获胜没有定义。ClickHouse 称之为 `argMax`，DuckDB 称之为 `arg_max`，Trino、Spark 和 Snowflake 称之为 `max_by`。
- **`PERCENTILE_DISC(column, fraction)`** 给出按顺序排在列值 `fraction` 位置上的值，因此 0.5 对应中位数，0.99 对应第 99 百分位。与 SQLite 一致，它会向下取整到实际值之一，并跳过 `NULL`。`fraction` 是写在查询中的 0 到 1 之间的数字。它会把每个值都保存在内存中。带 `ORDER BY` 的 `OVER` 会对每个新行重新读取至此为止的所有值，因此对数千行规模的分区较慢。
- **类型：**`COUNT`、`MIN` 和 `MAX` 接受任意列，`SUM` 和 `PERCENTILE_DISC` 接受数值列。`ARG_MAX` 的 `arg` 可以是任意类型，`value` 须为数值。来自 SQL 源、类型无法预先确定的列会被当作整数读取，并在查询运行时检查。
- **结果：**计数的结果是 `LONG`。`SUM`、`MIN`、`MAX` 和 `PERCENTILE_DISC` 给出其列的类型，`ARG_MAX` 给出其 `arg` 的类型。`MIN` 和 `MAX` 按字节比较字符串，比较双精度浮点数时 `-0.0` 等于 `0.0`。整数 `SUM` 溢出会报错；双精度浮点 `SUM` 按值到达的顺序相加。
- **作用域：**每个聚合读取的都是该阶段之前的行，因此一个聚合不能读取另一个聚合。
- **名称：**聚合可以采用其他列已有的名称。该名称因此变得有歧义，后续阶段引用它时会出错。

---

## 表达式 {#expressions}

`SELECT`、`EXTEND` 和 `SET` 可以通过以下内容计算值：

- 列、`NULL`，以及数字和字符串字面量。
- 作用于数字的 `+`、`-`、`*`、`/` 和 `%`。任一操作数为 null 时结果为 null，除以零或对零取余的结果也为 null，与 SQLite 一致。整数溢出会导致查询失败，而 SQLite 在这种情况下会返回一个双精度浮点数。

- `=`、`==`、`!=`、`<>`、`<`、`<=`、`>` 和 `>=` 的结果为 0 或 1，任一侧为 null 时结果为 null。字符串按其字节比较。整数与浮点字面量的比较是精确的，与 [`WHERE`](#where) 中一样；与其他浮点值的比较则按双精度浮点数进行。字符串与数字比较会出错。

- `<expr> [NOT] GLOB <string>` 与 `<expr> [NOT] REGEXP <string>` 的结果为 0 或 1，`<expr>` 为 null 时结果为 null。模式必须是字符串字面量，且 `<expr>` 必须是字符串。除非模式自身带有锚定，`REGEXP` 匹配字符串的一部分，与 SQL 的 `REGEXP` 行为一致；无法编译的模式会报错。
- `<expr> IS [NOT] NULL` 的结果为 0 或 1。
- `<expr> [NOT] IN (<literal>, ...)` 的结果为 0 或 1，`<expr>` 为 null 时结果为 null。列表中含 `NULL` 时，`<expr>` 未被列出则结果为 null 而不是 0。整数与列表中双精度浮点数的比较是精确的，因此 2 匹配 `2.0`，永远不匹配 `2.5`。
- `<expr> [NOT] BETWEEN <expr> AND <expr>`，等价于 `<expr> >= low AND <expr> <= high`。
- `AND`、`OR` 和 `NOT` 的结果为 0 或 1，答案未知时为 null，与 SQL 一致：`NULL AND 0` 为 0，`NULL OR 1` 为 1。它们的操作数是条件，因此必须是数字。`TRUE` 和 `FALSE` 分别是 1 和 0。

- `CASE [<expr>] WHEN <expr> THEN <expr> ... [ELSE <expr>] END`，以及 `coalesce(<expr>, <expr>, ...)`、`ifnull(<expr>, <expr>)` 和 `iif(<condition>, <expr>, <expr>)`，它们本质上都是 `CASE`。没有 `ELSE` 的 `CASE` 在没有任何 `WHEN` 成立时给出 `NULL`。它的各个值必须全是数字或全是字符串：整数与双精度浮点数混用时得到双精度浮点数，`NULL` 可与任何类型搭配。条件为非零数字时视为真。每个分支都会在每行上计算，因此某个分支中的整数运算可能在并未走该分支的行上溢出，导致查询失败。
- `max(<expr>, <expr>, ...)` 和 `min(<expr>, <expr>, ...)`，给出一行中两个或更多数字中的最大值和最小值；任一为 null 时结果为 null。只要有一个是浮点值，结果就是浮点值。尚不支持字符串。只有一个参数时它们是聚合，可用于 [`AGGREGATE`](#aggregate) 和 [`OVER`](#window-functions)。

其他任何形式（如调用其他函数）尚不支持。

### 窗口函数 {#window-functions}

`SELECT` 和 `EXTEND` 的各项可以通过 `LEAD` 和 `LAG` 读取其他行的值，也可以用 [`AGGREGATE`](#aggregate) 的任意函数对它们做聚合：

```
LEAD|LAG(<expr> [, <offset> [, <default>]]) OVER (<window>)
<function>(<column>, ...) OVER (<window>)
COUNT(*) OVER (<window>)

<window>:
  [PARTITION BY <column>, ...] [ORDER BY <column> [ASC|DESC], ...]
```

- `LEAD` 给出其分区内当前行之后第 `<offset>` 行上的 `<expr>`，`LAG` 给出之前第 `<offset>` 行上的值。`<offset>` 是大于等于 0 的整数字面量，省略时为 1。
- 当该行位于分区之外时，调用给出在当前行上计算的 `<default>`，未提供时给出 `NULL`。`<default>` 必须与 `<expr>` 有共同的类型，两者都会转换为该类型。
- 不带 `ORDER BY` 的聚合对每行给出其整个分区的结果。带 `ORDER BY` 时给出累计结果，覆盖截至当前行（含）的各行。在 `ORDER BY` 上并列的行会被一起计入，因此它们得到相同的结果。这与 SQLite 一致。
- 调用与其他表达式并无不同，因此 `ts - LAG(ts) OVER (...)` 是可用的。
- 没有 `PARTITION BY` 时所有行同属一个分区；没有 `ORDER BY` 时行保持其到达该阶段的顺序。在 `ORDER BY` 上并列的行也保持该顺序，而 SQLite 对此未作定义。
- 该阶段输出的行按分区分组，各分区按其第一行到达的顺序排列，分区内按 `ORDER BY` 排序。后续的 [`ORDER BY`](#order-by) 可以改变这一点。
- 该阶段之后的 `WHERE` 过滤的是其输出：它绝不会改变这些调用读取的行。

帧（`ROWS`、`RANGE`、`GROUPS`、`BETWEEN`、`EXCLUDE`）、`FILTER`、命名窗口、其他窗口函数、`NULLS FIRST` 和 `NULLS LAST`、列以外的键和聚合参数，以及整数字面量以外的偏移量尚不支持。

---

## 阶段

### `WHERE` {#where}

保留条件为真的行：

```railroad
Diagram(Terminal('WHERE'), NonTerminal('expr'))
```

- 条件是任何给出数字的[表达式](#expressions)。当结果既不为 null 也不为 0 时该行被保留，与 SQL 一致，因此 `NULL` 匹配不到任何内容，`NOT NULL` 也匹配不到。
- 由 `AND` 连接、把列与字面量作比较的条件会先被测试，如 `dur > 1000`、`name GLOB 'Graphics*'`、`name REGEXP '^a'`、`track_id IN (1, 2)`、`ts BETWEEN 0 AND 10` 或 `parent_id IS NULL`：在可行之处通过搜索表的已排序列和索引来完成。其他条件（如 `a > 2 OR b > 2` 或 `ts + dur > end_ts`）则在之后测试。除此之外，各条件的计算顺序未作规定，因此被其他条件丢弃的行上的溢出仍可能导致查询失败。
- 字符串永远不会被转换为数字，数字也不会被转换为字符串。数值列与字符串比较、或字符串列与数字比较都会报错：`dur = '5'` 会失败并报错 `expected a number to compare with a numeric column, but got a string`。对 Perfetto 表执行普通 SQL 在这里不会报错：只是匹配不到任何行。
- 保留所有列和别名，以及行的顺序。

### `DISTINCT` {#distinct}

移除重复的行：

```railroad
Diagram(Terminal('DISTINCT'))
```

- 当两行在所有按裸名称可找到的列上都一致时，它们相等。`NULL` 之间视为相等。
- 只有通过别名才能找到的列（如交集的 `x.ts`）不参与比较，并且会被丢弃，因为它们在每行上没有唯一的值。别名会保留，只持有参与过比较的列。
- 每组相等的行只保留第一行，保留下来的行维持原有顺序。
- 行最多可以有 64 列。

### `ORDER BY` {#order-by}

对行排序：

```railroad
Diagram(
  Terminal('ORDER'), Terminal('BY'),
  OneOrMore(
    Sequence(NonTerminal('column'),
      Optional(Choice(0, Terminal('ASC'), Terminal('DESC')))),
    Terminal(',')))
```

- 第一个键决定顺序，后续每个键用来消解前面键相同时的并列。每个键默认为 `ASC`。
- 键是一个列，可以带限定符。尚不支持表达式。
- 字符串按其字节排序，与 SQLite 默认的 `BINARY` 排序规则一致。
- 与 SQLite 一致，升序时 `NULL` 排在最前，降序时排在最后。
- 在所有键上都相等的行保持原有顺序。
- 保留所有列和别名。
- `JOIN`、各 interval 阶段、`TREE ACCUMULATE`、`GRAPH TREE` 和 `AGGREGATE` 会以自己的方式排列行，因此应把 `ORDER BY` 放在它们之后。

### `LIMIT` {#limit}

跳过一些行后，保留最前面的行：

```railroad
Diagram(
  Terminal('LIMIT'), NonTerminal('count'),
  Optional(Sequence(Terminal('OFFSET'), NonTerminal('skipped'))))
```

- 按到达顺序跳过 `<skipped>` 行，然后最多保留 `<count>` 行。要保留排序后最前面的行，请把它放在 [`ORDER BY`](#order-by) 之后。
- `<count>` 和 `<skipped>` 是整数字面量。与 SQL 一致，负的 count 保留所有行，负的 offset 不跳过任何行。
- 保留所有列和别名。

### `LIMIT ... PER` {#limit-per}

跳过每个组的一些行后，保留每组最前面的行：

```railroad
Diagram(
  Terminal('LIMIT'), NonTerminal('count'),
  Optional(Sequence(Terminal('OFFSET'), NonTerminal('skipped'))),
  Terminal('PER'), OneOrMore(NonTerminal('column'), Terminal(',')))
```

- 组是在每个 `PER` 列上都相等的行。`NULL` 之间视为相等，与 [`DISTINCT`](#distinct) 一致。
- 对每个组，先跳过其前 `<skipped>` 行，然后按到达顺序最多保留其中 `<count>` 行。要按排序保留每组最前面的行，请把它放在 [`ORDER BY`](#order-by) 之后。
- `<count>` 和 `<skipped>` 与 [`LIMIT`](#limit) 中相同。
- 保留所有列和别名，且保留的行维持原有顺序。

例如，每条 track 上最长的三个 slice：

```sql
FROM slice
|> ORDER BY dur DESC
|> LIMIT 3 PER track_id;
```

在 SQL 中这需要窗口函数，例如只保留 `row_number() OVER (PARTITION BY track_id ORDER BY dur DESC)` 不超过 3 的行。ClickHouse 将其写作 `LIMIT 3 BY track_id`。

### `JOIN` {#join}

为每行追加键与之匹配的另一关系中各行的列：

```railroad
Diagram(
  Optional(Choice(0, Terminal('INNER'), Terminal('LEFT'))), Terminal('JOIN'),
  NonTerminal('source'),
  Choice(0,
    Sequence(Terminal('ON'),
             OneOrMore(Sequence(NonTerminal('column'), Terminal('='),
                                NonTerminal('column')),
                       Terminal('AND'))),
    Sequence(Terminal('USING'), Terminal('('),
             OneOrMore(NonTerminal('column'), Terminal(',')),
             Terminal(')'))))
```

- `ON` 的每个等式为每一侧各命名一个列，二者必须相等。`USING` 命名两侧都有的列，并且只保留输入一侧的那一份。当每一对列都相等时，该行匹配成功。
- 键可以是整数、双精度浮点数或字符串。整数与同值的双精度浮点数匹配。字符串永远不与数字匹配：那是错误。
- 无论哪一侧，任何键列中为 null 的值都不匹配任何内容。
- 右侧每个与其键相同的行都会让该行被输出一次。
- 内连接会在内存中持有预计在其 `WHERE` 之后持有成本更低的一侧，并让另一侧流过它。左连接持有其右侧。如果后续的 `WHERE` 或 `JOIN` 反正会丢弃未匹配的行，那么这个 `LEFT JOIN` 会按内连接运行。三个或更多表的连续连接会按预期产生最少行的顺序进行，与书写顺序无关。
- 内连接丢弃没有匹配的行，左连接则保留一次，右侧各列填 null。
- 先输出输入的列，然后是右侧的列。行没有已知的顺序。右侧的别名（如果有）限定其列。

### `INTERVAL FLATTEN` {#interval-flatten}

把重叠的区间切分成段，并对每段中处于活动状态的行做聚合：

```railroad
Diagram(
  Terminal('INTERVAL'), Terminal('FLATTEN'), Optional(NonTerminal('per-clause')),
  Terminal('AGGREGATE'), NonTerminal('aggregate-list'))
```

- **区间：**裸的 `ts` 和 `dur`，它们必须是整数列。输入不需要预先排序。
- **分组：**每种 `PER` 值的组合各自单独扁平化。没有 `PER` 时，所有行为一组。`NULL` 键归为一组。
- **聚合：**至少一个；参见[聚合](#aggregates)。每个聚合都在覆盖某个段的行上计算。
- **输出：**`ts`、`dur`、`PER` 列，然后是聚合列。其余所有列和所有别名都会被丢弃。列出两次的 `PER` 列只输出一次。

区间规则：

- **段：**输出在每个输入的起点和终点处切分。没有行的间隙不产生输出。相邻的段即使值相同也不会合并。
- **点：**同一时刻上 `dur = 0` 的行会额外产生一个 `dur = 0` 的段。该段的聚合覆盖这些点以及在该时刻处于活动状态的区间：在该时刻开始的区间计入，在该时刻结束的区间不计入。点不计入其他段。
- **`NULL` 边界：**`ts` 或 `dur` 为 `NULL` 的行会被跳过。
- **负边界：**`ts` 或 `dur` 为负会报错 `ts or dur is below zero`。这包括未完成 slice 或 `INTERVALS FROM EVENTS ... KEEPING LAST OPEN` 产生的 `dur = -1`：请先过滤掉这些行，或先用 `CLOSING LAST AT` 闭合它们。
- **溢出：**`ts + dur` 超出 64 位范围会失败并报错 `integer overflow`。

示例参见[扁平化重叠区间](/docs/analysis/perfetto-sql-pipe-getting-started.md#flattening-overlapping-intervals-interval-flatten)。

### `INTERVAL FILL GAPS` {#interval-fill-gaps}

保留每一行，并为背景区间中没有任何行覆盖的每一段补一行：

```railroad
Diagram(
  Terminal('INTERVAL'), Terminal('FILL'), Terminal('GAPS'), Terminal('WITH'),
  NonTerminal('source'), Optional(NonTerminal('per-clause')))
```

`<source>` 持有背景区间。

- **区间：**裸的 `ts` 和 `dur`，输入和背景中都是如此。
- **泳道：**每种 `PER` 值的组合各自单独填充。背景要么拥有全部 `PER` 列，要么一个也没有：
  - 拥有时，它指明存在哪些泳道。没有输入的泳道会被整条填充，而背景中没有的泳道里的输入不会得到填充行。
  - 没有时，同一背景作用于输入中的每条泳道。
- **填充行**按名称取背景各列的值，取其所在泳道的 `PER` 值，其余所有列均为 `NULL`。背景的每一列也必须出现在输入中。
- **类型：**一个列在两个输入中只能有一种类型。一个输入中为字符串、另一个中为数字的列会报错。
- **输出：**输入的列。行以任意顺序输出。别名会保留。

区间规则：

- **覆盖：**相互重叠的输入行覆盖它们的并集。点不会分割填充行。
- **`NULL` 边界：**`ts` 或 `dur` 为 `NULL` 的输入行不覆盖任何时间，但仍然会被输出。
- **负边界：**`ts` 或 `dur` 为负会报错 `ts or dur is below zero`。这包括未完成 slice 或 `INTERVALS FROM EVENTS ... KEEPING LAST OPEN` 产生的 `dur = -1`：请先过滤掉这些行，或先用 `CLOSING LAST AT` 闭合它们。
- **溢出：**`ts + dur` 超出 64 位范围会失败并报错 `integer overflow`。
- **背景重叠：**同一泳道内相互重叠的背景行会报错。

示例参见[填充间隙](/docs/analysis/perfetto-sql-pipe-getting-started.md#filling-gaps-interval-fill-gaps)。

### `INTERVAL KEY OVERLAPPING` {#interval-key-overlapping}

为每行给出一个键，标识它所属的那段连续时间：

```railroad
Diagram(
  Terminal('INTERVAL'), Terminal('KEY'), Terminal('OVERLAPPING'),
  Optional(NonTerminal('per-clause')), Terminal('AS'), NonTerminal('key'))
```

- **区间：**裸的 `ts` 和 `dur`，它们必须是整数列。输入不需要预先排序。
- **键：**当两行直接或经由其他行重叠或相接时，它们得到相同的键。任何大小的间隙都会开启一个新键。
- **泳道：**`PER` 值不同的行永远不会共享键。没有 `PER` 时，所有行为一条泳道。`NULL` 值之间视为相等。
- **取值：**键是从 0 开始计数的整数。其取值在查询之间不稳定，因此只能用来比较同一阶段输出中的行。
- **输出：**所有输入列，然后是键。别名会保留，但不包含新增的列。

区间规则：

- `ts` 或 `dur` 为 `NULL` 的行得到 `NULL` 键。
- **负边界**会报错。请先过滤掉 `dur = -1` 的未完成 slice。
- **溢出**会报错。
- 只有当后续阶段读取键时才会检查错误；否则该阶段会被跳过。

要为每段获取一行，请使用
[`INTERVAL MERGE OVERLAPPING`](#interval-merge-overlapping)。

### `INTERVAL MERGE OVERLAPPING` {#interval-merge-overlapping}

把每段连续时间中的行合并为一行：

```railroad
Diagram(
  Terminal('INTERVAL'), Terminal('MERGE'), Terminal('OVERLAPPING'),
  Optional(NonTerminal('per-clause')),
  Terminal('AGGREGATE'), NonTerminal('aggregate-list'))
```

- **合并：**当 [`INTERVAL KEY OVERLAPPING`](#interval-key-overlapping)
  会给两行相同的键时，它们被合并。
- **聚合：**至少一个；参见[聚合](#aggregates)。它们合并每一段中的各行。
- **输出：**覆盖该段的 `ts` 和 `dur`、`PER` 列，然后是聚合列。其余所有列和所有别名都会被丢弃。
- `ts` 或 `dur` 为 `NULL` 的行会被跳过。
- **错误：**与 `INTERVAL KEY OVERLAPPING` 相同。

`PER` 列决定合并什么。使用 `PER utid` 时，下面给出每个线程有任意状态的时间；再加上 `state` 则给出每种状态的连续段：

```
FROM thread_state
|> WHERE dur >= 0
|> INTERVAL MERGE OVERLAPPING PER utid, state AGGREGATE COUNT(*) AS fragments;
```

间隙总会结束一段。要跨间隙合并，请先用
[`INTERVAL FILL GAPS`](#interval-fill-gaps) 填充间隙。

### `INTERVALS FROM EVENTS` {#intervals-from-events}

把每个事件变成直到其泳道中下一个事件的区间：

```railroad
Diagram(
  Terminal('INTERVALS'), Terminal('FROM'), Terminal('EVENTS'),
  Optional(NonTerminal('per-clause')),
  Choice(0,
    Sequence(Terminal('KEEPING'), Terminal('LAST'), Terminal('OPEN')),
    Sequence(Terminal('CLOSING'), Terminal('LAST'), Terminal('AT'),
             Terminal('('), NonTerminal('expr'), Terminal(')'))))
```

```sql
FROM counter
|> INTERVALS FROM EVENTS PER track_id KEEPING LAST OPEN
```

- **事件：**裸的 `ts`，它必须是整数列。输入不需要预先排序。
- **泳道：**每种 `PER` 值的组合各自是一条泳道。没有 `PER` 时，所有行为一条泳道。`NULL` 键归为一组。
- **最后一个事件：**`KEEPING LAST OPEN` 使每条泳道的最后一个事件得到 `dur = -1`，即一个永不结束的区间。其他 interval 阶段会拒绝它，因此请在进入此类阶段前先用 `CLOSING LAST AT` 闭合。`CLOSING LAST AT (<expr>)` 把它结束在 `<expr>` 处，这是一个对每条泳道都相同的常量[表达式](#expressions)。它目前还不能读取列，也不能调用 `trace_end()` 之类的函数。
- **输出：**所有输入行，`dur` 替换输入自己的 `dur`（如果输入有），否则紧随 `ts` 之后。输入中有多于一个裸 `dur` 会报错。别名保留输入的 `dur`。

区间规则：

- **时长：**事件的 `dur` 是其泳道中下一个事件的 `ts` 减去它自己的。同一 `ts` 上的事件不会被合并：除最后一个外，它们都得到 `dur = 0`。哪个排在最后没有规定。连续事件中的相等值也不会被合并：每个事件都是独立的区间。
- **最后一个事件：**闭合时刻早于最后一个事件的 `ts` 时得到 `dur = 0`。`NULL` 的闭合得到 `dur = -1`，其他 interval 阶段会拒绝它。
- **`NULL` 边界：**`ts` 为 `NULL` 的行不是事件，但仍会被输出，其 `dur` 为 `NULL`。
- **负边界：**`ts` 为负会报错 `ts or dur is below zero`。
- **`STOP`** 事件（语法上可以接受）尚不支持。

### `TREE ACCUMULATE` {#tree-accumulate}

沿树向上或向下做聚合：

```railroad
Diagram(
  Terminal('TREE'), Terminal('ACCUMULATE'),
  Choice(0, Terminal('UP'), Terminal('DOWN')),
  NonTerminal('aggregate-list'))
```

- **树：**裸的 `id` 和 `parent_id`。根节点满足 `parent_id IS NULL`。
- **方向：**
  - `UP`：每个节点的聚合覆盖它自身及其所有后代。行按子节点在前的顺序输出。
  - `DOWN`：每个节点的聚合覆盖它自身及其所有祖先。行按父节点在前的顺序输出。
- **聚合：**参见[聚合](#aggregates)。沿 `DOWN` 方向的 `COUNT(*)` 即节点的深度，从 1 开始计。
- **输出：**所有输入列，然后是聚合列。别名会保留，但不包含新增的列。
- **错误：**两行共用一个 `id`、某行是它自己的父节点、`parent_id` 没有对应 `id` 的行。只有当后续阶段读取某个聚合时才会做这些检查；否则该阶段会被跳过。

### `TREE KEY PATHS` {#tree-key-paths}

为每个节点给出一个键，标识由某些列构成的根到节点路径：

```railroad
Diagram(
  Terminal('TREE'), Terminal('KEY'), Terminal('PATHS'), Terminal('BY'),
  OneOrMore(NonTerminal('column'), Terminal(',')),
  Terminal('AS'), Terminal('('), NonTerminal('key'), Terminal(','),
  NonTerminal('parent-key'), Terminal(')'))
```

- **树：**裸的 `id` 和 `parent_id`。根节点满足 `parent_id IS NULL`。
- **键：**当两个节点的父节点有相同的键，且它们在这些列上取值一致时，得到相同的键。根节点仅由这些列决定键。`NULL` 之间视为相等。
- **取值：**键是从 0 开始计数的整数，按路径首次被见到的顺序编号。其取值在查询之间不稳定，因此只能用来比较同一阶段输出中的行。
- **输出：**所有输入列，然后是键和父节点的键（根节点为 `NULL`）。行按父节点在前的顺序输出。别名会保留，但不包含新增的列。
- **错误：**与 `TREE ACCUMULATE` 相同，同样只有当后续阶段读取键时才会检查。此外，列在行之间改变类型也会报错。
- 列之后的 `ORDER BY`（它只会把相邻节点键到一起）尚不支持。

要构建每个不同路径只有一个节点的树，请使用
[`TREE MERGE PATHS`](#tree-merge-paths)。

### `TREE MERGE PATHS` {#tree-merge-paths}

把由某些列构成的根到节点路径相同的节点合并为一个：

```railroad
Diagram(
  Terminal('TREE'), Terminal('MERGE'), Terminal('PATHS'), Terminal('BY'),
  OneOrMore(NonTerminal('column'), Terminal(',')),
  Terminal('AGGREGATE'), NonTerminal('aggregate-list'))
```

- **树：**裸的 `id` 和 `parent_id`。根节点满足 `parent_id IS NULL`。
- **合并：**当 [`TREE KEY PATHS`](#tree-key-paths)
  会给两个节点相同的键时，它们被合并。在这些列上取值一致的兄弟节点会合并，它们的子节点也会随之合并，从而每个不同的路径只有一个节点。在这些列上取值一致的根节点也会合并。
- **聚合：**至少一个；参见[聚合](#aggregates)。它们合并每个合并后节点的各行。
- **输出：**合并后树的 `id` 和 `parent_id`、这些列，然后是聚合列。其余所有列和所有别名都会被丢弃。这些 id 在查询之间不稳定。
- **错误：**与 `TREE KEY PATHS` 相同。
- 与 `TREE KEY PATHS` 一样，列之后的 `ORDER BY` 尚不支持。

例如，调用栈的火焰图：

```
FROM callstacks
|> TREE MERGE PATHS BY name AGGREGATE SUM(self_weight) AS self_weight
|> TREE ACCUMULATE UP SUM(self_weight) AS total_weight;
```

### `AGGREGATE` {#aggregate}

把每一组行折叠为一行：

```railroad
Diagram(
  Terminal('AGGREGATE'), NonTerminal('aggregate-list'),
  Optional(NonTerminal('group-by')))
```

```railroad group-by
Diagram(
  Terminal('GROUP'), Terminal('BY'),
  OneOrMore(
    Sequence(NonTerminal('column'),
      Optional(Sequence(Terminal('AS'), NonTerminal('name')))),
    Terminal(',')))
```

- **分组：**在每个 `GROUP BY` 列上都一致的行构成一组。键可以是任何类型，也可以带限定符。`NULL` 键归为一组。没有 `GROUP BY` 时，所有行为一组，即使没有任何行也会产出一行。
- **聚合：**至少一个；参见[聚合](#aggregates)。
- **输出：**先输出各键，然后是聚合列。键以其 `AS` 名称命名，否则以其不带限定符的列名命名。其余所有列和所有别名都会被丢弃。重复列出的键（即使分别写作 `cpu` 和 `t.cpu`）只分组一次，也只输出一次，以它第一次被列出时的名称命名。
- **顺序：**分组按其第一行到达的顺序输出。

例如，计算每个 slice 的 CPU 时间：

```sql
INCLUDE PERFETTO MODULE slices.with_context;

INTERVAL INTERSECTION OF (
  (SELECT id, ts, dur, utid FROM thread_slice WHERE dur > 0) AS s,
  (SELECT ts, dur, utid FROM sched WHERE dur > 0) AS running
) PER utid
|> AGGREGATE SUM(dur) AS cpu_time GROUP BY s.id
|> ORDER BY id;
```

### `SELECT` {#select}

用列出的各项替换当前行，并清除所有别名：

```railroad
Diagram(Terminal('SELECT'), OneOrMore(NonTerminal('item'), Terminal(',')))
```

每个 `<item>` 是以下之一：

```railroad item
Diagram(Choice(0,
  Sequence(NonTerminal('column'),
    Optional(Sequence(Terminal('AS'), NonTerminal('name')))),
  NonTerminal('star')))
```

- **列。**不带 `AS` 时保留其名称。
- **表达式**（参见[表达式](#expressions)）需带 `AS` 和名称。
- **`<star>`：**

```railroad star
Diagram(
  Optional(Sequence(NonTerminal('alias'), Terminal('.'))), Terminal('*'),
  Optional(NonTerminal('except')), Optional(NonTerminal('replace')))
```

```railroad except
Diagram(
  Terminal('EXCEPT'), Terminal('('),
  OneOrMore(NonTerminal('name'), Terminal(',')), Terminal(')'))
```

```railroad replace
Diagram(
  Terminal('REPLACE'), Terminal('('),
  OneOrMore(
    Sequence(NonTerminal('column'), Terminal('AS'), NonTerminal('target')),
    Terminal(',')),
  Terminal(')'))
```

星号的工作方式如下：

1. `*` 即按裸名称可找到的列。在 `INTERVAL INTERSECTION OF` 之后，这不包括每个源自己的 `ts` 和 `dur`。`<alias>.*` 是该别名被设置时所持有的列。
2. `EXCEPT` 移除与所列名称对应的所有列。每个名称都必须至少匹配一列且只能列出一次，并且必须至少保留一列。
3. `REPLACE (<column> AS <target>)` 把 `<column>` 的值放入 `<target>`，并保持 `<target>` 的名称和位置。`<column>` 在该阶段之前的行中查找；`<target>` 必须是 `EXCEPT` 之后剩下的恰好一列。
4. 星号添加的每一列在后续阶段中都可以按裸名称引用。

### `EXTEND` {#extend}

在行的末尾添加列，保留所有列和别名：

```railroad
Diagram(Terminal('EXTEND'), OneOrMore(NonTerminal('item'), Terminal(',')))
```

- 各项与 `SELECT` 相同，但不允许裸的 `*`。请使用 `<alias>.*` 来添加某个别名的列。
- 各项读取的都是该阶段之前的行，因此某一项不能引用另一项。
- 别名不包含新增的列。

### `DROP` {#drop}

按名称移除列：

```railroad
Diagram(Terminal('DROP'), OneOrMore(NonTerminal('name'), Terminal(',')))
```

- 每个名称都必须匹配一个按裸名称可找到的列，并移除该名称的所有列。
- 每个名称只能列出一次，并且必须至少保留一列。
- 别名保留被删除的列。与被删除列同名的别名会被移除。

### `RENAME` {#rename}

就地重命名列：

```railroad
Diagram(
  Terminal('RENAME'),
  OneOrMore(
    Sequence(NonTerminal('old'), Terminal('AS'), NonTerminal('new')),
    Terminal(',')))
```

- 每个 `<old>` 必须是按裸名称可找到的恰好一列，且只能列出一次。
- 所有重命名同时生效，因此 `|> RENAME x AS y, y AS x` 会交换 `x` 和 `y`。
- 允许重命名为已存在的名称；该名称因此变得有歧义。
- 别名保留旧名称。

### `SET` {#set}

就地替换列的值：

```railroad
Diagram(
  Terminal('SET'),
  OneOrMore(
    Sequence(NonTerminal('target'), Terminal('='), NonTerminal('column')),
    Terminal(',')))
```

- 每个 `<target>` 必须是按裸名称可找到的恰好一列，且只能列出一次。
- 每个 `<column>` 都在该阶段之前的行中查找。因此 `|> SET x = y, y = x` 会交换 `x` 和 `y` 的值。它也可以是一个[表达式](#expressions)。
- 别名保留旧值。与某个目标同名的别名会被移除。

### `AS` {#as}

用一个绑定到当前行的别名替换所有别名：

```railroad
Diagram(Terminal('AS'), NonTerminal('alias'))
```

在 `|> AS u` 之后，先前的别名不复存在，`u.<col>` 和 `u.*` 即此刻按裸名称可找到的列。在 `INTERVAL INTERSECTION OF` 之后，`u.ts` 是区域的 `ts`，各源自己的 `ts` 和 `dur` 无法再被访问。

---

## 名称

- **大小写：**列名和别名的匹配不区分 ASCII 大小写。输出保留它们被定义时的大小写。
- **重复：**某个阶段可以让两列共用一个名称，例如在 `y` 已存在时执行 `|> RENAME x AS y`。只有当后续阶段不加限定符地引用该名称时才会出错。`DROP y` 或 `* EXCEPT (y)` 会移除所有副本。
- **引号：**名称可以用 `"..."`、`` `...` `` 或 `[...]` 括起来。在 `"..."` 和 `` `...` `` 内部，双写的引号表示字面引号。
