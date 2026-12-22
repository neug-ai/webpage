# C 查询结果

`neug_result` 拥有一个成功的查询结果。它提供从零开始的行和列访问。请使用 `neug_result_destroy(&result)` 释放每个结果，包括您未读取的写入结果。

## 查看行与列

| 函数 | 输出 |
| --- | --- |
| `neug_result_row_count(result, &count, &error)` | 行数（`uint64_t`）。 |
| `neug_result_column_count(result, &count, &error)` | 列数（`uint64_t`）。 |
| `neug_result_column_name(result, column, &name, &error)` | 包含列名的借用视图 `neug_string_view`。 |
| `neug_result_column_type(result, column, &type, &error)` | 列的 `neug_type`。结果没有行时也可以获取。 |
| `neug_result_get_value(result, row, column, &value, &error)` | 指向单元格的借用视图 `neug_value_view`。 |

## 解码单元格

取得单元格后，调用 `neug_value_is_null(&value, &is_null, &error)` 判断是否为 NULL，输出参数使用 `uint8_t`。值存在时，通过 `neug_value_type(&value, &type, &error)` 选择读取函数。

| `neug_type`（省略 `NEUG_TYPE_` 前缀） | 读取函数 | 输出 |
| --- | --- | --- |
| `BOOL` | `neug_value_get_bool` | `uint8_t`（`0` 或 `1`） |
| `INT32`、`INT64` | `neug_value_get_int64` | `int64_t` |
| `UINT32`、`UINT64` | `neug_value_get_uint64` | `uint64_t` |
| `FLOAT`、`DOUBLE` | `neug_value_get_double` | `double` |
| `STRING`、`INTERVAL` | `neug_value_get_string` | 借用的 UTF-8 `neug_string_view` |
| `DATE`、`TIMESTAMP` | `neug_value_get_int64` | 以 Unix 纪元毫秒计的有符号整数 |
| `LIST`、`TUPLE` | `neug_value_size`、`neug_value_child` | 有序的子值序列 |
| `STRUCT`、`OBJECT`、`NODE`、`RELATIONSHIP`、`PATH` | `neug_value_size`、`neug_value_field_name`、`neug_value_child` | 字段名和子值 |
| `NULL`、`UNKNOWN` | `neug_value_is_null` | 检查是否为 NULL。`UNKNOWN` 没有通用解码规则。 |

读取整数时请使用整数读取函数，以保留完整精度。`neug_value_get_double` 也接受整数，但较大的值可能发生舍入。读取函数与值类型不匹配，或读取的值为 NULL 时，返回 `NEUG_ERROR_TYPE`。整数超出读取函数的取值范围时，返回 `NEUG_ERROR_OVERFLOW`。索引越界时，返回 `NEUG_ERROR_INDEX`。

## 解码嵌套值与图值

调用 `neug_value_size` 取得子值数量，再按从零开始的索引调用 `neug_value_child`。分别解码并检查每个子值是否为 NULL。定长数组以 `LIST` 形式返回。使用 `neug_value_field_name` 读取字段名。对元组字段，该函数返回空视图。该函数不接受列表。

| 图值 | 字段 |
| --- | --- |
| `NODE` | `_ID`、`_LABEL`，以及节点属性。 |
| `RELATIONSHIP` | `_ID`、`_LABEL`、`_SRC_ID`、`_DST_ID`，以及关系属性。 |
| `PATH` | 列表 `nodes` 和 `rels`，以及整数 `length`。列表元素为 `OBJECT` 类型，包含对应的节点或关系字段。 |

请使用应用层的键作为持久标识。图属性遵循引擎的 JSON 表示，例如图对象中的日期时间属性以字符串形式返回。

## 格式化并反序列化结果

| 函数 | 输出 |
| --- | --- |
| `neug_value_get_graph_json(&value, &json, &error)` | 对非空 `NODE`、`RELATIONSHIP` 或 `PATH` 单元格的原始 JSON 字节的借用 UTF-8 视图。 |
| `neug_value_format_date(&value, &date, &error)` | 拥有的 `neug_string`，其中日历日期格式化为年、月和日。单元格必须具有类型 `DATE`。 |
| `neug_result_get_bolt_response(result, &json, &error)` | 拥有的 `neug_string`，包含 Bolt 风格的 JSON 表示形式，包括 `nodes`、`edges`、`raw` 和 `table`。 |
| `neug_result_get_profile_metrics(result, &json, &error)` | 拥有的 `neug_string`，以 JSON 形式提供查询指标。没有性能分析数据的结果返回 `{}`。 |
| `neug_result_from_bytes(bytes, &result, &error)` | 从序列化的 NeuG `QueryResponse` protobuf 消息解码的拥有结果。传递确切的字节数，包括任何嵌入的零字节。格式错误的结果返回 `NEUG_ERROR_BAD_ENCODING`。 |

性能分析指标包含 `total_elapsed_ms`、`total_output_rows` 和一个 `operators` 数组。每个运算符包含 `operator_id`、`parent_id`、`operator_name`、`elapsed_ms`、`output_rows` 和 `child_ids`。如果需要精确的计数或标识符，请使用保留 64 位整数的 JSON 解析器。

Bolt JSON 以 UTC 时间渲染时间戳，包括 1970-01-01 之前的值。如果某个值无法编码为 JSON（例如 `NaN` 或任意无穷大），`neug_result_get_bolt_response` 将返回 `NEUG_ERROR_BAD_ENCODING` 并使输出指针 `NULL` 保持不变。该结果仍可供类型化读取器使用。

将拥有的字符串输出初始化为 `NULL`。使用 `neug_string_data` 读取其视图，并使用 `neug_string_destroy` 释放它们。当您需要数值结果的精确表示时，请使用类型化读取器。

## 读取期间保留结果

单元格、子值、列名和字符串视图均借用查询结果。后续读取或关闭连接后，视图仍然有效，直到调用 `neug_result_destroy`。复制视图不会延长其有效期。若需要保留字节内容，请按返回的 `size` 复制，因为视图所指向的数据可能没有结尾的 NUL 字符。结果有效期间，可并发进行相互独立的读取。
