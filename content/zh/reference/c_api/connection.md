# C API 连接

`neug_connection` 用于在已打开的嵌入式数据库上执行 Cypher。通过 `neug_db_connect` 创建连接，通过 `neug_connection_destroy` 释放连接。可调用 `neug_connection_is_closed(conn, &closed, &error)` 查看连接状态。该函数向 `uint8_t` 输出参数写入 `1` 表示已关闭，写入 `0` 表示仍打开。

## 执行查询

```c
neug_status neug_query(neug_connection *connection, neug_string_view query,
                       neug_string_view parameters_json,
                       neug_result **out_result, neug_error **out_error);
```

将 Cypher 和参数作为 UTF-8 字节范围传入。同步调用会复制其输入，并从 Cypher 推断访问模式。成功时，调用方拥有 [result](query_result.md)，包括来自写语句的结果。

| Cypher | 参数 |
| --- | --- |
| `MATCH (p:Person {id: 1}) RETURN p.name` | 零长度视图，例如 `{NULL, 0}`，或 `{}` 的视图 |
| `MATCH (p:Person {id: $id}) RETURN p.name` | `{"id":1}` 的视图 |
| `RETURN CAST($ids, 'INT64[]')` | `{"ids":[1,2,3]}` 的视图 |

在 JSON 对象中传入应用程序提供的值。提供每个被引用的参数，并使用不带 `$` 前缀的名称。额外的键会被忽略。引擎从查询中获取参数类型。当查询需要显式类型时，使用 `CAST($name, 'TYPE')`。

| 预期的 NeuG 类型 | 接受的非空 JSON 值 |
| --- | --- |
| `BOOL` | 布尔值或 `INT32` 整数（`0` 为 false，所有其他值为 true）。 |
| `INT32`、`INT64`、`UINT32`、`UINT64` | 在目标类型的有符号或无符号范围内的整数。 |
| `FLOAT`、`DOUBLE` | JSON 数字。转换可能会舍入该值。 |
| `STRING` | JSON 字符串。 |
| `DATE`、`TIMESTAMP` | 有符号的纪元毫秒整数或日期/时间字符串，例如 `"2026-11-17"` 或 `"2026-11-17 12:00:00"`。 |
| `INTERVAL` | 持续时间字符串，例如 `"1 day"`。 |
| `LIST`、`ARRAY` | JSON 数组。每个元素必须匹配预期的元素类型。固定大小的 `ARRAY` 需要声明的长度。 |

JSON `null` 生成一个带类型的 NULL。不支持绑定非空的 `STRUCT` 或图对象。对于整数参数，请使用完整的 JSON 数字并直接序列化大整数，以便保留所有 64 位。格式错误的 JSON、根节点不是对象以及嵌套深度超过 64 的情况会在执行前被拒绝。

### 设置显式访问模式

```c
neug_status neug_query_with_mode(neug_connection *connection,
                                 neug_string_view query,
                                 neug_string_view access_mode,
                                 neug_string_view parameters_json,
                                 neug_result **out_result,
                                 neug_error **out_error);
```

接受 `read` 或 `r`、`insert` 或 `i`、`update` 或 `u`，以及 `schema` 或 `s`。空模式会让引擎自行推断。引擎会根据查询和活动事务检查请求的模式。此入口点将空查询传递给引擎，并接受字面量 `NaN`、`Infinity` 和 `-Infinity` 作为浮点参数。

## 读取模式

`neug_connection_get_schema(conn, &schema, &error)` 返回一个拥有的 `neug_string`，其中包含以 JSON 格式表示的模式。该模式反映连接的当前事务，包括在该连接上可见的未提交模式变更。将 `schema` 初始化为 `NULL`，使用 `neug_string_data(schema)` 读取其字节，并使用 `neug_string_destroy(&schema)` 释放它。您还可以使用 Cypher 查询元数据，例如 `CALL SHOW_NODE_TABLES() RETURN *`。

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
