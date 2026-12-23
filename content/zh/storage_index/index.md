# 存储索引

存储索引在保持与 NeuG 图存储及事务模型集成的同时，加速查询执行。索引类型由核心引擎或扩展提供，因此本节描述所有存储索引共有的生命周期和行为。

## 支持的索引类型

NeuG 目前支持：

| 索引类型 | 使用场景 | 文档 |
| ---------- | -------- | ------------- |
| `HNSW` | 对向量属性进行近似最近邻搜索 | [向量搜索](../extensions/vector_search.md) |
| `FTS` | 对字符串属性进行 BM25 排序的全文搜索 | [全文搜索](../extensions/fts_search.md) |
| `RANGE` | 对单个节点属性进行等值、集合成员、范围和字符串前缀查询 | [范围索引](#范围索引) |
| `TEXT` | 对单个字符串属性进行子串、后缀、前缀、等值和集合成员查询 | [文本索引](#文本索引) |

请参阅各索引类型的文档，了解支持的属性、选项和查询表达式。

## 创建索引

使用 `CREATE INDEX` 在节点属性上构建索引：

```cypher
CREATE INDEX <index_name> [IF NOT EXISTS]
ON <node_table>
USING <index_type> (<property>)
[WITH (
    <option> = <value>
    [, ...]
)];
```

- `index_name` 在数据库内唯一标识该索引。
- `IF NOT EXISTS` 可确保当同名索引已存在时，该语句仍能成功执行。
- `node_table` 和 `property` 共同标识被索引的属性。
- `index_type` 用于选择索引的具体实现方式。
- `WITH` 子句用于传入与具体实现相关的构建选项。

索引创建时，现有数据值将被自动纳入索引；后续的插入、更新和删除操作会同步维护索引及其底层图数据。

## 范围索引

`RANGE` 是用于单个数值、字符串或日期/时间节点属性（`INT32`、`INT64`、`UINT32`、`UINT64`、`FLOAT`、`DOUBLE`、`STRING`、`DATE` 或 `DATETIME`）的内置 ART 索引。`TIMESTAMP` 和 `TIMESTAMP_MS` 是 `DATETIME` 的别名，具有毫秒精度。可选的 `scan_threshold` 设置在执行回退到正常的全表扫描之前的最大候选行数（默认值：10000）。

```cypher
CREATE INDEX person_age IF NOT EXISTS ON Person USING RANGE (age);
// Or configure the candidate budget when creating the index:
CREATE INDEX person_age_limited ON Person USING RANGE (age) WITH (scan_threshold = 1000);

MATCH (person:Person) WHERE person.age = 20 RETURN person;
MATCH (person:Person) WHERE person.age IN [20, 25, 30] RETURN person;
MATCH (person:Person) WHERE person.age >= 20 AND person.age < 30 RETURN person;

CREATE INDEX doc_uri ON Doc USING RANGE (uri);
MATCH (n:Doc) WHERE n.uri = '/path/sub1/sub2/file' RETURN n;
MATCH (n:Doc) WHERE n.uri >= '/path/a/' AND n.uri < '/path/b/' RETURN n;
MATCH (n:Doc) WHERE n.uri STARTS WITH '/path/a/' RETURN n;

CREATE INDEX event_time ON Event USING RANGE (at);
MATCH (e:Event) WHERE e.at >= DATETIME('2024-01-01 00:00:00')
  AND e.at < DATETIME('2024-02-01 00:00:00') RETURN e;
```

对于单标签扫描，NeuG 优先使用带索引的 `=` 或 `IN` 谓词，而非不等式。否则，它会将针对一个已索引属性的多个不等式合并为一个范围。字符串比较区分大小写且为字面量匹配。NeuG 会在执行时为字面量和参数（如 `STARTS WITH $prefix`）计算前缀边界。例如，`uri STARTS WITH 'abc'` 使用 `uri >= 'abc' AND uri < 'abd'` 并保留原始谓词作为过滤器。空前缀和超过 `scan_threshold` 的候选集将回退到扫描。RANGE 索引查找时，NULL 前缀不匹配任何行。v0.4.1 的[节点扫描](../cypher_manual/query_clauses/where_clause.md)在处理 NULL 参数时存在已知限制，请避免绑定 NULL 前缀。对于 `ENDS WITH` 和 `CONTAINS`，请添加 [TEXT 索引](#文本索引)。仅使用 RANGE 时，这些谓词仍可以过滤由另一个已索引谓词选出的候选项。`OR` 表达式不会拆分为单独的索引搜索，但可以过滤使用另一个 `AND` 子句选择的搜索结果。

范围索引最适合相等性、`IN` 以及高选择性的范围查询。执行会在最多遍历 `scan_threshold + 1` 个候选项后停止 ART 遍历，并在运行带有完整谓词的原始扫描之前丢弃部分结果。恰好 `scan_threshold` 个候选项仍然可以使用索引。该预算适用于相等性和范围查询，并在不同的 `IN` 键之间共享。候选项在可见性和剩余过滤之前进行计数，因此过时的索引条目可能导致更早的保守回退。`0` 的阈值会强制对非空搜索执行全表扫描。它是一个小于 `SIZE_MAX` 的无符号整数行数，与索引一起持久化存储；要更改它，需删除并重新创建索引。回退仍然需要付出有界索引探测的代价；这是一个候选项预算，而非成本估算。

缺失的数值属性使用 NeuG 的默认值零，并作为零进行索引。例如，`person.age = 0` 也匹配创建时未包含 `age` 值的节点。

缺失的字符串属性使用空字符串，因此它们匹配 `uri = ''` 和 `uri STARTS WITH ''`。

## 文本索引

使用内置的 `TEXT` 索引，在单个 `STRING` 或 `VARCHAR` 节点属性中进行区分大小写的精确匹配。它适用于普通的 Cypher 谓词，无需任何扩展。对于词语查询和 BM25 相关性排序，请参阅 [全文搜索](../extensions/fts_search.md)。

### 搜索字符串属性

以下示例通过路径的一部分来查找页面。

```cypher
CREATE NODE TABLE Page(id INT64, path STRING, PRIMARY KEY(id));
CREATE (:Page {id: 1, path: '/docs/abcd.pdf'}),
       (:Page {id: 2, path: '/docs/abcXbcd.pdf'}),
       (:Page {id: 3, path: '/docs/图数据库.html'});
CREATE INDEX page_text ON Page USING TEXT (path);

MATCH (p:Page) WHERE p.path CONTAINS 'abcd' RETURN p.id;
MATCH (p:Page) WHERE p.path ENDS WITH '.pdf' RETURN p.id ORDER BY p.id;
MATCH (p:Page) WHERE p.path CONTAINS '图数据库' RETURN p.id;
```

查询首先返回 `1`，然后返回 `1` 和 `2`，最后返回 `3`。使用默认的三字符令牌时，两个 PDF 路径都包含 `abc` 和 `bcd`。NeuG 会检查原始属性，并将第 2 页从第一个结果中排除，因为额外的 `X` 破坏了子串 `abcd`。

### 配置令牌长度和扫描回退

这两个选项都是可选的。为了支持示例中的双字符模式，请使用更小的令牌长度重新创建 TEXT 索引。

```cypher
DROP INDEX page_text;
CREATE INDEX page_text ON Page USING TEXT (path)
WITH (ngram_size = 2, scan_threshold = 10000);
MATCH (p:Page) WHERE p.path CONTAINS '数据' RETURN p.id;
CALL show_indexes('text') RETURN *;
```

- `ngram_size` 默认为 `3`，且必须为正整数。NeuG 统计 Unicode 码点。例如，`数据` 包含两个码点和六个 UTF-8 字节。无论采用哪种设置，查询都会返回第 3 页。默认设置需要对此模式进行扫描，而 `ngram_size = 2` 允许使用 TEXT 查找。
- `scan_threshold` 默认为 `10000`。它限制在一次查找中跨所有令牌和不同 `IN` 值读取的发布 ID 数量。同一个节点在不同令牌中可能被多次计数。如果查找超出预算，NeuG 将丢弃部分结果并使用原始谓词进行扫描。

对于 `STARTS WITH`、`ENDS WITH` 和 `CONTAINS`，除非 RANGE 能够处理非空前缀，否则短于 `ngram_size` 的模式需要进行扫描。空模式匹配每个非 NULL 字符串。由于索引完整存储这些值，等值比较和 `IN` 仍可对短值使用 TEXT。

NeuG 在每次执行时都会检查绑定模式，包括针对 `p.path CONTAINS $keyword` 等参数的情况。因此，显示 `TextIndexScanOpr` 的执行计划可能在运行时回退到扫描。

## 索引优先级

同一属性上的多个索引可以加速相同的谓词。
当有多个索引符合条件时，NeuG 使用固定的优先级顺序，
优先选择对该谓词通常更高效的索引。

例如，`RANGE` 和 `TEXT` 都可以加速字符串属性上的 `=`、`IN` 和
`STARTS WITH`。NeuG 对这三者都优先选择 `RANGE`，
因为它可以直接查找精确值或扫描前缀范围，
从而避免执行 n-gram 倒排列表交集的开销。对于 `ENDS WITH` 和
`CONTAINS`，NeuG 在符合条件时使用 `TEXT`。

该表显示了单个节点标签上单一谓词的默认选择。

| 谓词 | 仅 TEXT | 仅 RANGE | 两者均有 |
| --- | --- | --- | --- |
| `=`, `IN` | TEXT | RANGE | RANGE |
| `STARTS WITH` | TEXT | RANGE | RANGE |
| `ENDS WITH`, `CONTAINS` | TEXT | 扫描 | TEXT |
| `<`, `<=`, `>`, `>=` | 扫描 | RANGE | RANGE |

例如，在 `Asset.path` 上创建这两个索引。前三个查询
使用 RANGE。最后两个使用 TEXT。

```cypher
CREATE NODE TABLE Asset(id INT64, path STRING, PRIMARY KEY(id));
CREATE (:Asset {id: 1, path: '/docs/guide.pdf'}),
       (:Asset {id: 2, path: '/images/guide.png'});
CREATE INDEX asset_range ON Asset USING RANGE (path);
CREATE INDEX asset_text ON Asset USING TEXT (path);

MATCH (a:Asset) WHERE a.path = '/docs/guide.pdf' RETURN a.id;
MATCH (a:Asset) WHERE a.path IN ['/docs/guide.pdf', '/images/guide.png'] RETURN a.id;
MATCH (a:Asset) WHERE a.path STARTS WITH '/docs/' RETURN a.id;
MATCH (a:Asset) WHERE a.path ENDS WITH '.pdf' RETURN a.id;
MATCH (a:Asset) WHERE a.path CONTAINS 'guide' RETURN a.id;
```

## 删除索引

通过其唯一名称删除索引：

```cypher
DROP INDEX <index_name> [IF EXISTS];
```

使用 `IF EXISTS` 可确保当指定索引不存在时，该语句仍能成功执行。
此外，当被索引的属性或拥有该索引的节点表被删除时，该索引也会一并被删除。

## 检查索引

使用只读过程 `show_indexes` 来检查所有索引类型的索引元数据、激活状态和缓冲数据计数：

```cypher
// List all indexes.
CALL show_indexes() RETURN *;

// List all HNSW indexes.
CALL show_indexes('hnsw') RETURN *;

// Select an index by name.
CALL show_indexes(name := 'entity_embedding_hnsw') RETURN *;

// Select by both type and name.
CALL show_indexes(type := 'hnsw', name := 'entity_embedding_hnsw') RETURN *;
```

两个参数均为可选字符串：

| 参数 | 位置 | 含义 |
| --- | --- | --- |
| `type` | 1 | 索引类型，例如 `'hnsw'` 或 `'fts'`；不区分大小写。 |
| `name` | 2 | 确切的索引名称。 |

命名参数使用 `:=`，而非 `=`。参数也支持查询参数，例如 `CALL show_indexes($type, $name) RETURN *;`。省略这两个参数将列出所有索引。未匹配的过滤器不返回任何行，结果按索引名称排序。

示例输出：

| name | type | label | property | options | state | buffered_count |
| --- | --- | --- | --- | --- | --- | ---: |
| entity_embedding_hnsw | hnsw | Entity | embedding | `{"metric":"cosine"}` | active | 6000 |
| entity_text_fts | fts | Entity | text | `{}` | active | 0 |

| 列 | 含义 |
| --- | --- |
| `name` | 索引名称。 |
| `type` | 索引类型。 |
| `label` | 包含被索引属性的节点表。 |
| `property` | 被索引的属性名称；多个属性表示为类似 `["title","body"]` 的字符串。 |
| `options` | 以 JSON 字符串形式表示的索引选项，选项值以字符串形式表示。 |
| `state` | 当索引实现已加载时为 `active`；当索引因其提供程序扩展未加载而未激活时为 `pending`。 |
| `buffered_count` | 索引的 LocalBuffer 中缓冲的数据槽数量。确切计数规则取决于索引实现。对于没有 LocalBuffer 的活动索引返回 0，对于待处理索引返回 `NULL`。 |

仅检查缓冲区大小：

```cypher
CALL show_indexes() RETURN name, type, buffered_count;
```

## 优化索引

使用 `optimize_indexes` 显式对选定索引执行维护。
每种索引类型都实现其自身的维护逻辑，例如将缓冲数据合并到其主索引结构中。该过程适用于所有索引类型。

例如，HNSW 将 LocalBuffer 数据合并到其图中。这些数据在优化之前已经可搜索，因此应用程序无需更改其查询。

该过程接受与 `show_indexes` 相同的可选字符串参数 `type` 和 `name`，具有相同的位置顺序，并支持命名参数和查询参数：

```cypher
// Optimize one HNSW index.
CALL optimize_indexes(type := 'hnsw', name := 'entity_embedding_hnsw');

// Equivalent positional arguments.
CALL optimize_indexes('hnsw', 'entity_embedding_hnsw');

// Select by name without specifying a type.
CALL optimize_indexes(name := 'entity_embedding_hnsw');

// Optimize all HNSW indexes.
CALL optimize_indexes('hnsw');
```

省略这两个参数将选择所有索引。每个索引使用其自身的维护实现；没有维护工作的索引返回零计数。没有匹配索引的类型不返回任何行。显式指定的未知名称或名称/类型不匹配会导致错误。如果任何选定的索引处于挂起状态，调用会在优化任何索引之前失败。请先加载其提供程序扩展，或仅选择活动索引。

调用会等待维护完成，并为每个选定的索引返回一行，按索引名称排序。示例输出（计数和持续时间仅为示意）：

| type | index_name | indexed_count | skipped_count | duration_ms |
| --- | --- | ---: | ---: | ---: |
| hnsw | entity_embedding_hnsw | 5800 | 200 | 1250.0 |

| 列 | 含义 |
| --- | --- |
| `type` | 索引类型。 |
| `index_name` | 索引名称。 |
| `indexed_count` | 由此调用并入索引的条目数，由其维护实现报告。 |
| `skipped_count` | 维护期间跳过的条目数。原因取决于索引实现；HNSW 会跳过已删除或替换的条目、分配间隙以及在早期尝试中已添加的条目。 |
| `duration_ms` | 优化此索引所花费的时间（毫秒）。 |

优化使用写事务。所有选定的索引一起发布其维护更改；失败会中止操作，而不是返回部分成功。在显式写事务内部，更改在该事务提交时提交。只读事务可以检查索引，但不能优化它们。

有关何时优化 HNSW 索引的建议，请参阅 [Local Buffer 指南](../extensions/vector_search.md#何时以及如何优化)。

## 索引加速查询

索引的使用已集成到标准的 Cypher 查询中。根据索引类型，在查询中使用 `MATCH`、过滤或排序表达式以及 `LIMIT`。当存在符合条件的活动索引时，优化器会将匹配的扫描或 Top-K 操作重写为索引扫描。查询无需单独的索引搜索过程。

[RANGE](#范围索引) 和 [TEXT](#文本索引) 可加速支持的 `WHERE` 谓词。[HNSW](../extensions/vector_search.md#向量相似性搜索) 能够识别 `ORDER BY` 中的向量距离表达式。有关使用 `bm25` 进行排名文本搜索的信息，请参阅 [全文搜索](../extensions/fts_search.md)。

## 事务

索引生命周期操作和索引数据变更与图数据变更参与同一事务：

- `CREATE INDEX` 和 `DROP INDEX` 操作在提交时原子性地对外可见。
- 插入、更新和删除操作会原子性地修改图属性及其对应的索引条目。
- 被中止的事务既不会发布图数据变更，也不会发布其对应的索引变更。

因此，读取者无法观察到已提交的图数据与过期的索引数据并存的情形，也无法观察到索引生命周期变更与其关联事务不一致的情形。有关通用 ACID 特性和隔离模型的详细信息，请参阅[事务管理](../transaction/transaction.mdx)。

### 带索引的并发插入

在服务模式下，多个会话可以在带有 HNSW 或 FTS 索引的表中并发创建节点。对于仅追加新数据的查询，请设置 `access_mode="insert"`。NeuG 会自动维护索引，已提交的数据可供后续搜索使用。

为每个写入者使用单独的 `Session` 和不同的主键。例如，给定一个在 `embedding` 上具有活跃 HNSW 索引的 `Entity(id INT64 PRIMARY KEY, embedding FLOAT[3])` 表，以下示例使用了四个并发写入者：

```python
from concurrent.futures import ThreadPoolExecutor
from neug import Session

def append_vectors(worker_id):
    session = Session.open("http://localhost:10000")
    try:
        for i in range(100):
            session.execute(
                "CREATE (:Entity {id: $id, "
                "embedding: CAST($embedding, 'FLOAT[3]')})",
                parameters={
                    "id": worker_id * 100 + i,
                    "embedding": [float(worker_id), float(i), 1.0],
                },
                access_mode="insert",
            )
    finally:
        session.close()

with ThreadPoolExecutor(max_workers=4) as pool:
    list(pool.map(append_vectors, range(4)))
```

该示例假设 ID 0–399 未被使用。每个 `CREATE` 独立提交；无需显式事务。相同的会话模式也适用于将文本属性插入到具有 FTS 索引的表中。

## 持久化与恢复

索引的元数据和数据均随数据库检查点（checkpoint）一同存储。已提交的索引生命周期管理及维护操作也会被记录在预写日志（WAL）中。当数据库重新打开时，NeuG 会恢复该检查点，并重放其后的 WAL 记录，从而使已提交的索引随图数据一同恢复。

对于由扩展（extension）支持的索引，恢复过程最初可能将其显示为 `pending` 状态，这是因为扩展及其函数的生命周期与其所属数据库一致。需在重新打开的数据库中加载对应的提供者扩展（provider extension），方可激活已恢复的索引；详见 [扩展（Extensions）](../extensions/index.md)。
