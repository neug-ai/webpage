# WHERE 子句

WHERE 子句用于根据谓词或子查询进一步过滤先前查询操作产生的结果。过滤主要基于逻辑表达式，我们将在 [表达式章节](../../expression) 中详细介绍。它只输出符合指定条件的数据。

## 按属性筛选

NeuG 可以使用 [RANGE 和 TEXT 索引](../../storage_index/index.md)缩小搜索范围。扫描节点时，引擎可以直接计算 `n.age >= $min` 这样的简单比较和 `n.name STARTS WITH $prefix` 这样的字符串谓词。此优化仅适用于部分组合表达式。

> **在 v0.4.1 中给筛选条件传入 `NULL`** — 假设 `n.cost` 是 `DOUBLE` 类型。如果把 `$min` 设为 `NULL`，`WHERE n.cost >= $min` 的比较结果就是 `NULL`，因此应该没有任何记录通过筛选。但在某些优化过的节点扫描中，NeuG 可能错误地返回记录。同样，在 `WHERE n.name STARTS WITH $prefix` 中给 `$prefix` 传入 `NULL` 也可能导致报错。
>
> 如果用户没有填写最低价格，请在应用中先判断该怎么处理。如果希望没有匹配结果，直接返回空结果即可，无需执行查询。如果希望显示所有价格，则去掉价格筛选条件。

在上一章中，我们介绍了如何通过 `(a:Person {name: 'marko'})` 这样的表达式来限制节点和关系的属性键值对。在此，我们进一步补充说明如何通过 WHERE 子句来实现相同的效果。

### 按节点属性过滤
```cypher
MATCH (a:Person) 
WHERE a.name = 'marko' OR a.age > 27
RETURN a.name, a.age;
```

输出：
```
+-------------+------------+
| _0_a.name   |   _0_a.age |
+=============+============+
| marko       |         29 |
+-------------+------------+
| josh        |         32 |
+-------------+------------+
| peter       |         35 |
+-------------+------------+
```

### 按节点/关系属性过滤
```cypher
MATCH (a:Person)-[b:KNOWS]->(c:Person) 
WHERE a.name = 'marko' AND b.weight = 1.0
RETURN a.name, b.weight;
```

输出：
```
+-------------+---------------+
| _0_a.name   |   _4_b.weight |
+=============+===============+
| marko       |             1 |
+-------------+---------------+
```

### 按关联属性过滤
```cypher
MATCH (a:Person)-[b:KNOWS]->(c:Person) 
WHERE a.name <> c.name AND a.age > c.age 
RETURN a.name, a.age, c.name, c.age;
```

输出：
```
+-------------+------------+-------------+------------+
| _0_a.name   |   _0_a.age | _2_c.name   |   _2_c.age |
+=============+============+=============+============+
| marko       |         29 | vadas       |         27 |
+-------------+------------+-------------+------------+
```

## 使用 NULL 过滤

NULL 值在图数据存储和计算过程中不可避免。为了保留或删除这些 NULL 值，我们可以在 WHERE 子句中使用 `IS NULL` 或 `IS NOT NULL`。

### 过滤带有 NULL 的属性数据
```cypher
MATCH (a)
WHERE a.age IS NULL
RETURN a.name;
```

```
+-------------+
| _0_a.name   |
+=============+
| lop         |
+-------------+
| ripple      |
+-------------+
```

### 使用 NULL 过滤可选数据
```cypher
MATCH (a) 
OPTIONAL MATCH (a)-[:KNOWS]->(b) 
WHERE b IS NULL 
RETURN a.name;
```

<!-- 待办：当前 pip 包中未包含 optional match -->

### 使用 IS NOT NULL 过滤可选数据
```cypher
MATCH (a) 
OPTIONAL MATCH (a)-[:KNOWS]->(b) 
WHERE b IS NOT NULL 
RETURN a.name;
```

## WHERE 与子查询

WHERE 子句也可以与子查询一起使用，执行更复杂的过滤操作。

### 存在模式
```cypher
MATCH (a) 
WHERE (a)-[:KNOWS]->(b) 
RETURN a.name;
```
此查询返回所有具有 `knows` 关系的 `a.name` 值。

### 不存在模式
```cypher
MATCH (a) 
WHERE NOT (a)-[:KNOWS]->(b) 
RETURN a.name;
```
此查询返回所有不存在 `knows` 关系的 `a.name` 值，等同于 SQL 中的 ANTI_JOIN 语义。

### EXISTS 和 NOT EXISTS 子查询

当子查询找到至少一行匹配时，`WHERE EXISTS { MATCH ... }` 会保留外部行。当子查询未找到任何匹配时，`WHERE NOT EXISTS { MATCH ... }` 会保留该行。多个内部匹配不会导致外部行重复。

相关子查询引用来自外部查询的变量或属性。NeuG 支持属性相等相关性，包括通过 `AND` 连接的多个相等条件，以及通过与通过 `WITH` 投影的属性进行相等比较。

以下示例使用这个小数据集：

```cypher
CREATE NODE TABLE Note(id INT64 PRIMARY KEY, text STRING);
CREATE NODE TABLE Tag(id INT64 PRIMARY KEY, note_id INT64, text STRING);
CREATE (:Note {id: 0, text: 'a'}), (:Note {id: 1, text: 'b'}),
       (:Note {id: 2, text: 'c'});
CREATE (:Tag {id: 0, note_id: 0, text: 'a'}),
       (:Tag {id: 1, note_id: 0, text: 'a'});
```

即使有两个标签匹配，此查询也仅返回 `0`：

```cypher
MATCH (m:Note)
WHERE EXISTS {
    MATCH (t:Tag) WHERE t.note_id = m.id AND t.text = m.text
}
RETURN m.id ORDER BY m.id;
```

取反的查询返回 `1` 和 `2`：

```cypher
MATCH (m:Note)
WHERE NOT EXISTS { MATCH (t:Tag) WHERE t.note_id = m.id }
RETURN m.id ORDER BY m.id;
```

投影的属性也可以作为相关键。此查询返回 `0`：

```cypher
MATCH (m:Note) WITH m.id AS mid
WHERE EXISTS { MATCH (t:Tag) WHERE t.note_id = mid }
RETURN mid ORDER BY mid;
```

`WITH ... WHERE` 过滤器还可以像 `MATCH ... WHERE` 一样，使用 `AND` 将外部谓词与 `EXISTS` 或 `NOT EXISTS` 组合。此查询返回 `1` 和 `2`：

```cypher
MATCH (m:Note) WITH m.id AS mid
WHERE mid > 0 AND NOT EXISTS { MATCH (t:Tag) WHERE t.note_id = mid }
RETURN mid ORDER BY mid;
```

### 当前子查询限制

上述支持的相等形式并不意味着支持所有 Cypher 子查询。以下形式目前会返回编译错误。在内部谓词示例中，`m` 是外部 `Note`，而 `t` 是内部 `Tag`。

| 不支持的形式 | 示例 |
| --- | --- |
| 非相等关联 | 内部 `WHERE t.note_id < m.id` |
| 通过算术表达式进行关联 | 内部 `WHERE t.note_id = m.id + 1` |
| 通过字符串谓词进行关联 | 内部 `WHERE t.text STARTS WITH m.text` |
| 与 `OR` 组合的关联谓词 | 内部 `WHERE t.note_id = m.id OR t.id = 13` |
| 包含子查询的外部 `OR` | 外部 `WHERE m.id = 0 OR EXISTS { MATCH (t:Tag) WHERE t.note_id = m.id }` |

外部 `OR` 形式需要布尔子查询结果（在规划器中称为 MARK 连接），目前尚不支持执行。这些限制也适用于相应的 `NOT EXISTS` 形式。`AND` 过滤器会在 `MATCH` 或 `WITH` 之后拆分为单独的谓词；它不会为上述不支持的关联表达式提供支持。

这些是嵌入式模式和服务模式下的查询支持限制；更改客户端或模式不会启用不支持的形式。
