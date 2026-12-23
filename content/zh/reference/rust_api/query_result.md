# 查询结果

`QueryResult` 拥有其原生数据，其生命周期可能长于连接和数据库。行、列名、`ValueRef` 值以及借用字符串在结果的整个生命周期内均有效。

使用 `row_count()` 和 `column_count()` 获取结果维度。即使没有匹配的行，`columns()` 也会返回列名和类型。行和列均采用从零开始的索引。使用 `rows()` 进行迭代，使用 `row(index)` 进行随机访问，或使用 `value(row, column)` 获取借用的单元格。

## 解码值

`Row::get::<T>()` 和 `ValueRef::get::<T>()` 解码兼容的本机类型。使用 `Option<T>` 来表示 Cypher `NULL`。

| Cypher 值 | Rust 读取器 |
| --- | --- |
| `BOOL` | `bool` |
| `INT32`, `INT64` | `i32`（用于 `INT32`），或 `i64`（两者皆可） |
| `UINT32`, `UINT64` | `u32`（用于 `UINT32`），或 `u64`（两者皆可） |
| `FLOAT`, `DOUBLE` | `f32`（用于 `FLOAT`），或 `f64`（两者皆可） |
| `STRING` | 借用的 `&str` 或拥有的 `String` |
| `DATE`, `TIMESTAMP` | `Date` 或 `Timestamp`，带符号的纪元毫秒数 |
| `INTERVAL` | `Interval<'_>`，借用 NeuG 的字符串表示形式 |
| 列表和元组 | `child` 或 `children` |
| 结构体和图对象 | `field` 或 `fields` |

使用 `ValueRef::data_type()` 动态检查单元格。调用 `to_owned()` 将单元格复制到 `Value` 中，以便在丢弃结果后仍可保留。

```rust
use neug::{Database, Date, Result};

fn main() -> Result<()> {
    let db = Database::temporary()?;
    let mut conn = db.connect()?;
    let result = conn.query("RETURN CAST(NULL, 'INT64') AS missing, date('1970-01-02') AS day")?;
    let row = result.row(0)?;

    assert_eq!(result.column(0)?.name, "missing");
    assert_eq!(row.get::<Option<i64>>(0)?, None);
    assert_eq!(row.get::<Date>(1)?, Date(86_400_000));
    assert_eq!(row.value(1)?.format_date()?, "1970-01-02");
    Ok(())
}
```

## 导出和检查结果

| 方法 | 输出 |
| --- | --- |
| `QueryResult::from_bytes(&bytes)` | 从序列化的 NeuG `QueryResponse` protobuf 解码的结果。二进制输入可能包含零字节。 |
| `result.bolt_response_json()` | 自有的 Bolt 风格 JSON，包含图数据和表格行。 |
| `result.profile_metrics_json()` | 自有的 JSON，包含 `PROFILE` 查询后的耗时、输出行数和算子指标。其他结果返回 `{}`。 |
| `value.graph_json()` | 从非空的 `NODE`、`RELATIONSHIP` 或 `PATH` 单元格借用的原始 JSON。 |
| `value.format_date()` | `DATE` 单元格的自有日历日期文本。 |

格式错误的查询响应字节和 Bolt JSON 中的非有限数会返回 `StatusCode::BAD_ENCODING`。类型化浮点读取器仍可读取非有限的结果值。

## 处理错误

操作返回 `neug::Result<T>`。在可用时，使用 `Error::status_code()` 获取原生状态，并使用错误的显示文本来提供上下文。Rust 端的错误（如类型不匹配、意外的 `NULL` 或行越界）具有单独的变体。如果操作及其后续清理均失败，`Error::Cleanup` 将保留这两个错误。
