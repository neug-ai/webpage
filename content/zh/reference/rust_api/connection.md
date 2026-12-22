# 连接

调用 `Database::connect()` 以打开一个连接。该连接借用其 [数据库](database.md)，并在创建它的线程上同步运行查询。可写数据库只允许一个活动连接。使用完毕后，请释放该连接或调用 `Connection::close()`。

## 查询与事务

- `query` 推断访问模式。`query_with` 还接受 `Params` 映射。插入 `id` 等键，并在 Cypher 中将其引用为 `$id`。
- `query_with_mode` 接受 `AccessMode::Read`、`Insert`、`Update` 或 `Schema`，以及可选参数。它接受 `NaN` 和无穷大作为浮点参数。推断模式的方法要求使用有限浮点参数。
- `execute` 和 `execute_with` 丢弃查询结果。
- `schema_json` 返回一个拥有的 JSON 字符串。在事务内，它包含对该事务可见的未提交模式变更。

`Connection::transaction` 会提交成功的回调，并在回调或提交失败时尝试回滚。如需手动控制，请调用 `begin`，然后在返回的事务上调用 `commit` 或 `rollback`。显式事务中的原生查询错误需要回滚。丢弃未完成的事务会尝试回滚。

```rust
use neug::{AccessMode, Database, DatabaseConfig, Params, Result, TransactionMode};

fn main() -> Result<()> {
    let config = DatabaseConfig {
        max_threads: 2,
        ..DatabaseConfig::default()
    };
    let mut db = Database::temporary_with_config(&config)?;
    {
        let mut conn = db.connect()?;
        conn.query_with_mode(
            "CREATE NODE TABLE Person(id INT64, name STRING, PRIMARY KEY(id))",
            AccessMode::Schema,
            None,
        )?;

        conn.transaction(TransactionMode::ReadWrite, |tx| {
            let mut params = Params::new();
            params.insert("id", 1_i64);
            params.insert("name", "Alice");
            tx.execute_with("CREATE (:Person {id:$id, name:$name})", &params)
        })?;

        let result = conn.query("MATCH (p:Person) RETURN p.name")?;
        assert_eq!(result.row(0)?.get::<&str>(0)?, "Alice");
    }
    db.close()
}
```

## 命名图投影

`project_graph` 定义了一个命名的 Cypher 命名空间。使用 `NodeProjection` 来选择具有针对 `n` 的可选谓词的节点标签，并使用 `RelationshipProjection` 来选择具有针对 `r` 的可选谓词的有向源标签、关系标签、目标标签三元组。空的节点谓词会选择该标签下的所有节点。空的关系谓词会选择三元组中端点可见的所有关系。对于参数化谓词，请使用 `project_graph_with`，并在查询命名空间时再次传递这些参数。

```rust
use neug::{Database, NodeProjection, Result};

fn main() -> Result<()> {
    let db = Database::temporary()?;
    let mut conn = db.connect()?;
    conn.execute("CREATE NODE TABLE Person(id INT64, name STRING, PRIMARY KEY(id))")?;
    conn.execute("CREATE (:Person {id:1, name:'Alice'}), (:Person {id:2, name:'Bob'})")?;
    conn.project_graph(
        "selected_people",
        &[NodeProjection {
            label: "Person",
            predicate: "n.id = 1",
        }],
        &[],
    )?;

    let result = conn.query("USE NAMESPACE selected_people MATCH (p) RETURN p.name")?;
    assert_eq!(result.row_count()?, 1);
    assert_eq!(result.row(0)?.get::<&str>(0)?, "Alice");
    conn.drop_projected_graph("selected_people")
}
```

使用 `projected_graph_names` 列出命名空间，并使用 `projected_graph_info` 检查命名空间的标签和谓词。删除命名空间会移除其定义并保留底层数据。对于命名投影操作，请在进程中保持一个数据库处于活动状态，因为打开另一个数据库可能会替换这些操作所使用的目录。

请参阅 [Cypher 命名空间指南](../../cypher_manual/namespace.md) 以了解支持的查询和谓词语法。
