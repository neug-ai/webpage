# 数据库

## 打开和关闭数据库

| 方法 | 用途 |
| --- | --- |
| `Database::temporary()` | 在由 NeuG 管理的临时目录中打开数据库。 |
| `Database::open(path)` | 在 UTF-8 目录路径下打开或创建可写数据库。 |
| `Database::open_read_only(path)` | 打开现有的数据库检查点以供读取。 |
| `Database::open_with_config(path, &config)` | 使用显式选项打开持久化数据库。 |
| `Database::temporary_with_config(&config)` | 将相同选项应用于临时数据库。 |

使用 `DatabaseConfig::default()` 作为配置的起点。根据需要更改 `planner`、`max_threads`、`read_only`、`checkpoint_on_close`、`auto_load_extension`、`wal_sync_full` 或 `buffer_strategy`。默认配置使用单个线程，并在关闭时执行检查点。将 `max_threads` 设置为零以选择硬件并发度。`BufferStrategy` 提供 `InMemory`、`SyncToFile` 和 `HugePagePreferred`。

在打开数据库之前调用 `neug::init_logging(true)`，以在标准错误输出上启用信息性日志。除非宿主环境已配置日志记录，否则首次初始化将应用于整个进程。

保持数据库句柄在其创建线程上使用。在调用 `Database::close()` 之前，释放或关闭所有 [连接](connection.md)。如果显式关闭返回错误，请调用 `is_closed()` 以确定数据库是否仍处于打开状态以及是否可以重试关闭操作。
