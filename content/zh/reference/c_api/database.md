# C API 数据库

`neug_database` 表示一个已打开的嵌入式数据库。设置字段前，请使用 `neug_db_options_init` 初始化 `neug_db_options` 结构体。`neug_db_open` 会在调用期间复制路径。

| 选项 | 含义 |
| --- | --- |
| `struct_size` | 由 `neug_db_options_init` 设置，保留初始化后的值。 |
| `path` | 指向数据库目录的 UTF-8 `neug_string_view`。空视图、`:memory` 或 `:memory:` 表示使用临时数据库。 |
| `read_only` | `0`（默认值）以读写模式打开数据库。`1` 以只读模式打开现有数据库。 |

例如，在 C 中设置 `options.path = (neug_string_view){"graph-db", sizeof("graph-db") - 1};`，即可使用名为 `graph-db` 的持久化数据库目录。通过 C API 打开的可写数据库在关闭时创建检查点。C API 使用一个执行槽，读写数据库同一时间只允许一个连接。对数据库及其连接的操作应与打开、关闭和其他生命周期操作串行执行。

| 函数 | 行为 |
| --- | --- |
| `neug_db_options_init(&options)` | 按已安装库的 ABI 初始化默认选项。 |
| `neug_db_open(&options, &db, &error)` | 创建或打开数据库，并返回由调用方持有的句柄。 |
| `neug_db_connect(db, &conn, &error)` | 返回由调用方持有的[连接](connection.md)，用于执行查询。 |
| `neug_db_close(db, &error)` | 关闭数据库及其连接，并回滚未完成的事务。创建检查点时可能失败。 |
| `neug_db_is_closed(db, &closed, &error)` | 数据库已关闭时写入 `1`，仍打开时写入 `0`。输出参数使用 `uint8_t`。 |
| `neug_db_destroy(&db, &error)` | 释放已关闭的数据库句柄，并将调用方的指针置空。 |

正常退出时，先销毁各个连接，再关闭数据库并销毁数据库句柄。如果 `neug_db_close` 失败，请报告错误并调用 `neug_db_is_closed`。若数据库仍打开，请保留句柄，解决问题后重试关闭。若已关闭，则销毁句柄。即使数据库已经关闭了连接，调用方仍需释放自己持有的连接句柄。重试关闭数据库时，已关闭的连接保持关闭状态。
