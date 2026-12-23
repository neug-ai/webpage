# 数据类型

本文档全面介绍 NeuG 支持的所有数据类型。

## 数据类型汇总表

下表展示了 NeuG 支持的所有数据类型及其与 Neo4j 的差异。`System Default Value` 列表示在用户未在模式中显式定义默认值，且原始数据中未提供对应数据字段（或提供的值为 `Null`）时，系统在数据导入期间自动分配的值。此机制可防止出现 `Null` 值，确保数据一致性，并为后续查询和计算提供稳定的默认值。

| 类别 | 类型 | 系统默认值 | NeuG 示例 | Neo4j 示例 |
|----------|------|---------------------|--------------|---------------|
| 基本类型 | INT32 | `0` | `RETURN CAST(42, 'INT32')` | `RETURN 42` |
| 基本类型 | UINT32 | `0` | `RETURN CAST(42, 'UINT32')` | 不支持 |
| 基本类型 | INT64 | `0` | `RETURN 9223372036854775807` | `RETURN 9223372036854775807` |
| 基本类型 | UINT64 | `0` | `RETURN CAST(9223372036854775807, 'UINT64')` | 不支持 |
| 基本类型 | FLOAT | `0.0` | `RETURN CAST(3.14, 'FLOAT')` | `RETURN 3.14f` |
| 基本类型 | DOUBLE | `0.0` | `RETURN 3.14159265359` | `RETURN 3.14159265359d` |
| 基本类型 | BOOL | `false` | `RETURN true` | `RETURN true` |
| 基本类型 | NULL | — | `RETURN null` | `RETURN null` |
| 字符串 | VARCHAR | `''`（空字符串） | `RETURN 'Hello World'` | `RETURN 'Hello World'` |
| 时间类型 | DATE | `1970-01-01` | `RETURN date('2022-06-06')` | `RETURN date('2022-06-06')` |
| 时间类型 | DATETIME | `1970-01-01 00:00:00` | `RETURN datetime('2022-06-06 12:00:00')` | `RETURN datetime('2022-06-06T12:00:00')` |
| 时间类型 | INTERVAL | `0 year 0 month 0 day`（零间隔） | `RETURN interval('1 year 2 month 3 day')` | `RETURN duration('P1Y2M3D')` |
| 复合类型 | LIST | `[]`（空列表） | `RETURN [1, 2, 3]` | `RETURN [1, 2, 3]` |
| 复合类型 | ARRAY | 固定大小的子元素默认值，例如 `[0, 0, 0]` 对应 `INT32[3]` | 模式中的 `readings INT32[3]` | 不作为独立的固定大小类型支持 |
| 复合类型 | STRUCT | 按字段的默认值 | 模式中的 `address STRUCT(city STRING, zip INT64)` | `MAP`（可变；参见 [STRUCT](#struct)） |
| 模式类型 | NODE | — | `{_ID: 0, _LABEL: Person, id: 1, name: marko, age: 29}` | `(:Person {name: 'Alice', age: 30})` |
| 模式类型 | REL | — | `{_ID: 2, _LABEL: KNOWS, _SRC_LABEL: Person, _DST_LABEL: Person, _SRC_ID: 0, _DST_ID: 2, weight: 1.0}` | `[:KNOWS {weight: 1.0}]` |
| 模式类型 | PATH | — | `{_ID: 0, _LABEL: Person}, {_ID: 4294967298, _LABEL: CREATED, _SRC_LABEL: Person, _DST_LABEL: Person, _SRC_ID: 0, _DST_ID: 2}, {_ID: 2, _LABEL: Person}, {_ID: 4297064449, _LABEL: CREATED, _SRC_LABEL: Person, _DST_LABEL: Software, _SRC_ID: 2, _DST_ID: 72057594037927937}, {_ID: 72057594037927937, _LABEL: Software}` | `(:Person {name: "Kiefer", id: 4, age: 1992})-[:FOLLOWS]->(:Person {name: "Jack", id: 3, age: 1979})-[:FOLLOWS]->(:Person {name: "Kevin", id: 5, age: 1997})` |

## 详细介绍

### 基础类型

#### INT32
- **描述**：32 位有符号整数类型
- **范围**：[-2,147,483,648, 2,147,483,647]
- **查询示例**：`RETURN CAST(42, 'INT32') AS int32_value;`

#### UINT32
- **描述**：32 位无符号整数类型
- **范围**：[0, 4,294,967,295]
- **查询示例**：`RETURN CAST(42, 'UINT32') AS uint32_value;`

#### INT64
- **描述**：64 位有符号整数类型。当整数字面量在其范围内时，使用 INT64
- **范围**：[-9,223,372,036,854,775,808, 9,223,372,036,854,775,807]
- **查询示例**：`RETURN 9223372036854775807 AS int64_value;`

#### UINT64
- **描述**：64 位无符号整数类型
- **范围**：[0, 18,446,744,073,709,551,615]
- 大于 INT64_MAX 的正整数字面量会使用 UINT64，直至 UINT64_MAX。更大的正数字面量以及小于 INT64_MIN 的负数字面量将被拒绝
- **查询示例**：`RETURN CAST(18446744073709551615, 'UINT64') AS uint64_value;`

#### FLOAT
- **描述**：单精度浮点数
- **精度**：约 7 位小数
- **查询示例**：`RETURN CAST(3.14, 'FLOAT') AS float_value;`

#### DOUBLE
- **描述**：双精度浮点数，浮点值的默认类型
- **精度**：约 15-17 位小数
- **查询示例**：`RETURN 3.14159265359 AS double_value;`

#### BOOL
- **描述**：布尔类型，表示 true 或 false 值
- **取值**：`true`、`false`
- **查询示例**：`RETURN true AS bool_value;`

#### NULL
- **描述**：表示缺失或未定义的值
- **查询示例**：`RETURN null AS null_value;`

### 字符串类型

使用 `VARCHAR(max_length)` 声明一个最大字节长度在 1 到 65535 之间的字符串属性。`STRING` 等同于 `VARCHAR(256)`。该宽度适用于存储的属性。

#### VARCHAR
- **描述**：采用 UTF-8 编码的可变长度字符串
- **查询示例**：`RETURN 'Hello World' AS string_value;`
- **长度**：可变。字符串属性默认最大长度为 256 字节

### 时间类型

#### DATE
- **描述**：用于存储日历日期的日期类型
- **格式**：YYYY-MM-DD
- **转换**：将 `DATETIME` 转换为 `DATE` 会丢弃一天中的时间部分，并保留 UTC 日历日期。
- **查询示例**：`RETURN date('2022-06-06') AS date_value;`

#### DATETIME
- **描述**：日期和时间类型的组合
- **格式**：`YYYY-MM-DD HH:MM:SS`，可选带小数秒，以毫秒精度存储
- **模式类型**：`DATETIME`；`TIMESTAMP` 和 `TIMESTAMP_MS` 是兼容的类型名称
- **查询示例**：`RETURN datetime('2022-06-06 12:00:00') AS datetime_value;`

在模式和类型转换中使用 `DATETIME`，并使用 `datetime(...)` 从字符串构造值。`timestamp(...)` 仍然可用。这些名称在内部使用相同的毫秒时间戳表示形式。显式 UTC 偏移量（如 `+08:00`）会被规范化为 UTC；原始时区不会被存储。尾部非空白文本将被拒绝。选择 `DATETIME` 不会改变时间戳精度。

接受更高精度的小数输入并向下取整到毫秒，包括 Unix 纪元之前的值。列表、数组和结构体中的标量值和 DATETIME 字段遵循相同的解析和精度规则。

```cypher
CREATE NODE TABLE Event(id INT64 PRIMARY KEY, at DATETIME);
RETURN CAST('2022-06-06 12:00:00.123', 'DATETIME');
```

#### INTERVAL
- **描述**：INTERVAL 类型表示持续时间或时间间隔，由以下字段组成：`year`、`month`、`day`、`hour`、`minute`、`second`、`millisecond` 和 `microsecond`。INTERVAL 类型支持两种主要格式来指定值：
    - 基于日期的分量（年、月、日）：使用自然语言格式指定。示例：`1 year 2 month 3 day`。
    - 基于时间的分量（小时、分钟、秒、毫秒、微秒）：使用自然语言格式指定。示例：`12 hour 12 minute 2 second` - 表示 12 小时、12 分钟和 2 秒。
- **查询示例**：`RETURN interval('1 year 2 month 3 day 12 hour 12 minute 2 second') AS interval_value;`

NeuG 在比较 `INTERVAL` 值时使用固定基数归一化：

- 1 年 = 12 个月
- 1 个月 = 30 天
- 1 天 = 24 小时
- 1 小时 = 60 分钟
- 1 分钟 = 60 秒
- 1 秒 = 1,000 毫秒
- 1 毫秒 = 1,000 微秒

例如，1 年 = 12 * 30 * 24 小时：

```cypher
RETURN interval('1 year') = interval('8640 hours') AS same_interval;
// true
```

固定归一化确保 `INTERVAL` 类型内的计算保持一致，
但涉及 `DATE` 和 `INTERVAL` 的计算可能会为原本等效的间隔产生不同的
结果：

```cypher
RETURN date('2024-02-01') + interval('1 month'),
       date('2024-02-01') + interval('30 days');
// 2024-03-01, 2024-03-02
```

### 复合类型

#### LIST
- **描述**：有序、可变长度的集合，其元素共享相同的子类型
- **查询示例**：`RETURN [1, 2, 3] AS list_value;`

以下是 LIST 元素类型的示例。

| 类别 | 类型 | 示例 |
|----------|------|---------|
| 数值型 | INT32, INT64, UINT32, UINT64, DOUBLE, FLOAT | `RETURN [1, 2, 3.0];` |
| 字符串型 | VARCHAR | `RETURN ['marko', 'josh'];` |
| 时间型 | DATE, DATETIME, INTERVAL | `RETURN [datetime('2011-01-25 11:20:33'), datetime('2011-01-26 11:20:33')];` |
| 布尔型 | BOOL | `RETURN [true, false];` |
| 复合类型 | LIST, ARRAY, STRUCT | `RETURN [[1, 2], [4, 5]];` |

**关于 LIST 组件类型的重要说明**： 

持久化的列表属性最多可包含 65,535 个元素。在将列表字面量作为属性值写入时，请使用显式转换，例如 `CAST([1, 2, 3], 'INT64[]')`。

包含兼容数值类型的方括号字面量会自动将其元素转换为共同的数值类型。例如，`RETURN [1, 2.5]` 返回 `[1.0, 2.5]`。数值字面量中的 NULL 元素会继承该共同类型，因此 `RETURN [1.0, NULL]` 会保留 NULL 而无需显式转换。

当元素没有共同类型时，方括号表达式会生成一个元组。元组的每个位置都有其自己的类型。

在单个列表中混合不同的原始类型：
```cypher
RETURN ['marko', 2];
```

在列表中组合来自节点的不同属性类型：
```cypher
MATCH (n:Person) RETURN [n.name, n.age];
```

支持嵌套列表结构：
```cypher
MATCH (n:Person) RETURN [["name", n.name], ["age", n.age]];
```

**关键技术细节：**
- 兼容的数值元素使用共同的数值类型；其他异构元素使用内部元组数据类型支持
- 在可能的情况下自动处理类型转换，包括根据同一字面量中的数值元素对 NULL 元素进行类型推断
- 完全支持用于复杂数据结构的嵌套列表
- 系统在允许列表组成灵活性的同时保持类型安全

#### 数组
- **描述**：固定大小的有序集合，其元素共享声明的子类型
- **语法**：使用 `T[N]`，其中 `T` 是子类型，`N` 是正整数固定长度
- **查询示例**：`CREATE NODE TABLE Sensor(id INT64, readings INT64[3], PRIMARY KEY(id));`

`ARRAY` 是 NeuG 中对应于 `LIST` 的固定大小版本。`T[]` 声明一个可变长度列表，而 `T[N]` 声明一个恰好包含 `N` 个元素的数组。数组字面量使用与列表相同的方括号语法；声明的模式或其他类型化上下文决定该值是存储为 `LIST` 还是 `ARRAY`。当元素兼容时，显式的 `CAST` 可以在两者之间进行转换。

```cypher
CREATE NODE TABLE Sensor(
    id INT64,
    readings INT32[3],
    PRIMARY KEY(id)
);

CREATE (s:Sensor {id: 1, readings: [10, 20, 30]});
MATCH (s:Sensor) RETURN s.readings;
```

数组也可用于关系属性：

```cypher
CREATE REL TABLE Knows(
    FROM Person TO Person,
    weights DOUBLE[2]
);
```

多维数组通过链式指定固定长度来编写。`INT32[2][3]` 表示一个包含 3 个元素的外部数组，其中每个元素都是一个 `INT32[2]` 数组：

```cypher
CREATE NODE TABLE Matrix(
    id INT64,
    grid INT32[2][3],
    PRIMARY KEY(id)
);

CREATE (m:Matrix {id: 1, grid: [[1, 2], [3, 4], [5, 6]]});
```

**关键技术细节：**
- 数组值必须在每个固定大小维度上匹配声明的长度
- 在 `CREATE` 期间缺失或为 `NULL` 的数组属性会对每个元素使用子类型的默认值
- 支持在 DDL 中使用显式数组默认字面量，例如 `prop INT32[3] DEFAULT [1, 2, 3]`
- `RETURN`、相等性过滤、从零开始的索引、`SET`、`MERGE`、`collect()` 和 `UNWIND` 支持数组值属性
- 显式转换为 `T[N]` 需要恰好 `N` 个元素
- 尚不支持将现有数组属性设置为 `NULL`

#### STRUCT
- **描述**：一组固定且名称唯一的字段，每个字段都有其声明的类型
- **语法**：`STRUCT(field_name FIELD_TYPE, ...)`
- **查询示例**：`CREATE NODE TABLE Person(id INT64, address STRUCT(city STRING, zip INT64), PRIMARY KEY(id));`

**与 Neo4j 的 `MAP` 比较**：NeuG 的 `STRUCT` 是一种*固定*复合类型：字段名称、顺序以及每个字段的类型均在模式中声明，并且对于每个值都相同。Neo4j 的 `MAP` 是*可变*的：每个映射值可以携带任意的一组键和异构值，且无需模式声明。NeuG 不支持用于属性的可变映射类型；当您需要命名记录时，请使用 `STRUCT`，但需注意字段集由模式固定这一权衡。

结构体字面量使用 `{field: value}` 语法。其字段名称和顺序必须与声明的类型匹配。兼容的子值会被转换为声明的字段类型。

```cypher
CREATE NODE TABLE Person(
    id INT64,
    address STRUCT(city STRING, zip INT32),
    PRIMARY KEY(id)
);

CREATE (p:Person {id: 1, address: {city: 'Hangzhou', zip: 310000}});
MATCH (p:Person) RETURN p.address.city;
```

当字段名称和顺序相同时，`CAST` 可以在兼容的结构体类型之间进行转换：

```cypher
MATCH (p:Person)
RETURN CAST(p.address, 'STRUCT(city STRING, zip INT64)');
```

结构体字段名称必须唯一。类似 `STRUCT(value INT64, value STRING)` 这样的声明将被拒绝。

### 图类型

#### 节点
- **描述**：表示图中的节点
- **内部结构**（顺序无关紧要）：`_ID`（内部标识符）、`_LABEL`（节点类型指示）以及属性字段
- **查询示例**：`MATCH (n:Person) RETURN n AS node_value;`
- **NeuG 格式**：`{_ID: 0, _LABEL: Person, id: 1, name: marko, age: 29}`

#### REL（边）
- **描述**：表示图中的边
- **内部结构**（顺序无关紧要）：`_ID`（边内部标识符），`_LABEL`（边类型指示），`_SRC_ID`（源节点内部标识符），`_SRC_LABEL`（源节点标签），`_DST_ID`（目标节点内部标识符），`_DST_LABEL`（目标节点标签）以及属性字段
- **查询示例**：`MATCH ()-[r:KNOWS]->() RETURN r AS rel_value;`
- **NeuG 格式**：`{_ID: 2, _LABEL: KNOWS, _SRC_ID: 0, _SRC_LABEL: Person, _DST_ID: 2, _DST_LABEL: Person, weight: 1.0}`

#### 路径
- **描述**：表示由节点和边交替组成的图路径。
- **内部结构**：沿路径的节点和边的**有序序列**，包括起始和终止节点。
- **查询示例**：`MATCH (a:Person)-[p*1..2]->(c) RETURN p AS path_value;`
- **NeuG 格式**：`{_ID: 0, _LABEL: Person}, {_ID: 4294967298, _LABEL: CREATED, _SRC_LABEL: Person, _DST_LABEL: Person, _SRC_ID: 0, _DST_ID: 2}, {_ID: 2, _LABEL: Person}, {_ID: 4297064449, _LABEL: CREATED, _SRC_LABEL: Person, _DST_LABEL: Software, _SRC_ID: 2, _DST_ID: 72057594037927937}, {_ID: 72057594037927937, _LABEL: Software}`
