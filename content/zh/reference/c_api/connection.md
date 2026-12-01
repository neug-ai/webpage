# C API 连接

`neug_connection` 用于在已打开的嵌入式数据库上执行 Cypher。通过 `neug_db_connect` 创建连接，通过 `neug_connection_destroy` 释放连接。可调用 `neug_connection_is_closed(conn, &closed, &error)` 查看连接状态。该函数向 `uint8_t` 输出参数写入 `1` 表示已关闭，写入 `0` 表示仍打开。

## 执行查询

```c
neug_status neug_query(neug_connection *connection, neug_string_view query,
                       neug_string_view parameters_json,
                       neug_result **out_result, neug_error **out_error);
```

将 Cypher 和参数作为 UTF-8 字节范围传入。同步调用会复制输入内容，并从 Cypher 推断访问模式。调用成功后，调用方持有[查询结果](query_result.md)，包括写入语句产生的结果。要查看数据库模式，可执行 `CALL SHOW_NODE_TABLES() RETURN *` 等 Cypher 查询。

| Cypher | 参数 |
| --- | --- |
| `MATCH (p:Person {id: 1}) RETURN p.name` | 长度为零的视图，例如 `{NULL, 0}`，或指向 `{}` 的视图 |
| `MATCH (p:Person {id: $id}) RETURN p.name` | 指向 `{"id":1}` 的视图 |
| `RETURN CAST($ids, 'INT64[]')` | 指向 `{"ids":[1,2,3]}` 的视图 |

在 JSON 对象中传入应用提供的参数值。为查询中引用的每个参数提供值，参数名省略 `$` 前缀。多余的键会被忽略。引擎从查询中推断参数类型。需要显式类型时，使用 `CAST($name, 'TYPE')`。

| 预期的 NeuG 类型 | 接受的非空 JSON 值 |
| --- | --- |
| `BOOL` | 布尔值或 `INT32` 整数。`0` 表示假，其他整数表示真。 |
| `INT32`、`INT64`、`UINT32`、`UINT64` | 处于目标有符号或无符号类型取值范围内的整数。 |
| `FLOAT`、`DOUBLE` | JSON 数字。转换可能发生舍入。 |
| `STRING` | JSON 字符串。 |
| `DATE`、`TIMESTAMP` | 以 Unix 纪元毫秒计的有符号整数，或日期时间字符串，例如 `"2026-11-17"` 或 `"2026-11-17 12:00:00"`。 |
| `INTERVAL` | 表示时长的字符串，例如 `"1 day"`。 |
| `LIST`、`ARRAY` | JSON 数组。每个元素必须符合预期类型。定长 `ARRAY` 的元素个数必须等于声明值。 |

JSON `null` 会生成带类型的 NULL。`STRUCT` 和图对象仅支持绑定空值。对于整数参数，请使用 JSON 整数，直接序列化大整数以保留全部 64 位精度。格式错误、根节点并非对象，或嵌套层数超过 64 的 JSON 会在执行查询前被拒绝。

## 管理事务

查询默认在自动提交模式下运行。若要将多项操作一起提交或回滚，请开启显式事务。

| 函数 | 行为 |
| --- | --- |
| `neug_connection_begin(conn, read_only, &error)` | `0` 开启读写事务，`1` 开启只读事务。不支持事务嵌套，也不支持将只读事务升级为读写事务。 |
| `neug_connection_commit(conn, &error)` | 提交当前事务。成功后恢复自动提交模式。 |
| `neug_connection_rollback(conn, &error)` | 回滚当前事务或只能回滚的事务。成功后恢复自动提交模式。 |
| `neug_connection_has_transaction(conn, &active, &error)` | 当前事务处于活动状态或只能回滚时，将 `active` 设为 `1`。自动提交模式下写入 `0`。输出参数使用 `uint8_t`。 |
| `neug_connection_destroy(&conn, &error)` | 关闭连接并回滚未完成的事务。成功后将调用方的指针置空。 |

请检查每次查询、提交和回滚的状态。引擎查询错误（包括缺少参数或参数类型不匹配）和写事务提交失败都会使事务进入只能回滚的状态。必须先回滚，再执行查询、开启新事务或提交事务。格式错误的 JSON 等在 C API 输入校验阶段发现的问题不会改变事务状态。应用可在有活动事务时，通过回滚统一处理查询错误。若回滚失败，请报告错误并销毁该连接，再通过其他连接继续操作。
