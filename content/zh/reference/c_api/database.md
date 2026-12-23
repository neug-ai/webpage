# C 数据库

`neug_database` 表示一个已打开的嵌入式数据库。在设置任何选项之前，请使用 `neug_db_options_init` 初始化 `neug_db_options` 结构体。`neug_db_open` 会在调用期间复制路径。

| 选项 | 含义 |
| --- | --- |
| `struct_size` | 由 `neug_db_options_init` 设置。保持其初始值不变。 |
| `path` | 一个 UTF-8 `neug_string_view`，用于命名数据库目录。空视图、`:memory` 或 `:memory:` 将选择临时数据库。 |
| `read_only` | `0`（默认）以读写方式打开数据库。`1` 以只读模式打开现有数据库。 |

例如，在 C 中设置 `options.path = (neug_string_view){"graph-db", sizeof("graph-db") - 1};` 以使用名为 `graph-db` 的持久化数据库目录。此基本配置使用一个执行槽位，并为可写数据库启用关闭时检查点。读写数据库一次只允许一个连接。通过打开、关闭和其他生命周期变更，对数据库及其连接上的操作进行串行化。

## 配置数据库

使用 `neug_db_config_init(&config)` 和 `neug_db_open_with_config(&config, &db, &error)` 来配置嵌入式引擎。在 ABI 版本 1 中，配置具有固定的布局。所有布尔字段接受 `0` 或 `1`，调用会复制这两个字符串视图。

| 字段 | 默认值 | 含义 |
| --- | --- | --- |
| `struct_size` | 由初始化器设置 | 保持为初始化后的值。 |
| `path` | 空 | 与 `neug_db_options.path` 相同的数据库路径。 |
| `planner` | 空 | 选择引擎的默认规划器，即 `gopt`。 |
| `max_thread_num` | `1` | 执行槽位限制。使用 `0` 来选择硬件并发数。 |
| `read_only` | `0` | 使用 `1` 以只读方式打开。 |
| `checkpoint_on_close` | `1` | 在关闭期间对可写的持久化数据库执行检查点。 |
| `auto_load_extension` | `0` | 自动加载链接构建所支持的已安装扩展。 |
| `wal_sync_full` | `0` | 默认使用标准 WAL 同步。设置为 `1` 以实现完全同步。 |
| `buffer_strategy` | `NEUG_BUFFER_IN_MEMORY` | 也接受 `NEUG_BUFFER_SYNC_TO_FILE` 和 `NEUG_BUFFER_HUGE_PAGE_PREFERRED`。 |

## 管理数据库句柄

| 函数 | 约定 |
| --- | --- |
| `neug_db_options_init(&options)` | 为已安装的 ABI 初始化默认值。 |
| `neug_db_open(&options, &db, &error)` | 创建或打开数据库并返回一个自有句柄。 |
| `neug_db_config_init(&config)` | 初始化扩展配置。 |
| `neug_db_open_with_config(&config, &db, &error)` | 使用扩展配置打开数据库并返回同类型的自有句柄。 |
| `neug_db_connect(db, &conn, &error)` | 返回一个用于执行查询的自有[连接](connection.md)。 |
| `neug_db_close(db, &error)` | 关闭数据库及其连接，回滚未完成的事务。在检查点过程中可能会失败。 |
| `neug_db_is_closed(db, &closed, &error)` | 对于已关闭的数据库写入 `1`，对于已打开的数据库写入 `0`。使用 `uint8_t` 输出。 |
| `neug_db_destroy(&db, &error)` | 释放已关闭的数据库句柄并清除调用者的指针。 |

对于正常关闭，销毁每个连接，关闭数据库，然后销毁数据库句柄。如果 `neug_db_close` 失败，报告错误并调用 `neug_db_is_closed`。如果数据库仍处于打开状态，保留其句柄并在解决原因后重试关闭。如果已关闭，则销毁句柄。即使数据库已经关闭了连接，也要释放你仍拥有的任何连接句柄。当重试关闭数据库时，先前已关闭的连接保持关闭状态。
