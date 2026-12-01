<a id="neug.database"></a>

# 模块 neug.database

Neug 数据库模块。

<a id="neug.database.time"></a>

## 数据库对象

```python
class Database(object)
```

Neug 数据库的入口。

此类用于打开数据库连接并管理数据库。用户应使用此类打开数据库连接，然后使用 `connect` 方法获取 `Connection` 对象以与数据库交互。

通过将空字符串作为数据库路径传递，数据库将以内存模式打开。

数据库可以以不同的模式（只读或读写）和不同的规划器打开。

当数据库以只读模式打开时，其他数据库可以在同一进程内或不同进程中以只读模式打开相同的数据库目录。
当数据库以读写模式打开时，其他数据库无法在同一进程内或不同进程中以只读或读写模式打开相同的数据库目录。

请注意，以只读模式打开数据库仍然需要可写的数据目录：如果缺少锁文件，则会按需创建；只读进程会在其自身的 `runtime/open-<epoch>/` 目录中创建临时工作文件。只读模式不能在只读文件系统或挂载点上使用。

当数据库关闭时，所有到该数据库的连接将自动关闭。

```python

    >>> from neug import Database
    >>> db = Database("/tmp/test.db", mode="w")
    >>> conn = db.connect()

    >>> # Use the connection to interact with the database
    >>> conn.execute('CREATE NODE TABLE Person(id INT64, name STRING);')
    >>> conn.execute('CREATE REL TABLE KNOWS(FROM Person TO Person, weight DOUBLE);')

    >>> # Import data from csv file.
    >>> conn.execute('COPY Person FROM "person.csv"')
    >>> conn.execute('COPY KNOWS FROM "knows.csv" (from="Person", to="Person");')

    >>> res = conn.execute('MATCH(n) RETURN n.id')
    >>> for record in res:
    >>>     print(record)

```

<a id="neug.database.Database.__init__"></a>

### \_\_init\_\_

```python
def __init__(db_path: str = None,
             mode: str = "read-write",
             max_thread_num: int = 0,
             checkpoint_on_close: bool = True,
             buffer_strategy: str = "M_FULL",
             auto_load_extension: bool = False,
             wal_sync_mode: str = "STANDARD")
```

打开数据库。

- **参数：**
  - `db_path` (str)
    数据库文件路径。必填。如果设置为空字符串，数据库将以内存模式打开。
    请注意，在内存模式下，数据库不会持久化到磁盘，程序退出时所有数据都将丢失。在这种情况下，db_path 不应包含任何非法字符。
  - `mode` (str)
    打开数据库的模式。只读：'r'、'read'、'read-only'、'read_only'。
    读写：'w'、'rw'、'write'、'readwrite'、'read-write'、'read_write'。默认为 'read-write'。
  - `max_thread_num` (int)
    数据库查询容量；0 表示选择硬件并发度（回退为 1），而更高的输入值会发出警告并钳制到该值。

    嵌入式（AP）查询当前是单线程的；使用此设置实现查询内并行是未来的工作。

    在 TP 模式下，它是默认的服务执行槽容量。显式设置较小的
    ``serve(thread_num=...)`` 会减少服务本地池的大小。
  - `checkpoint_on_close` (bool)
    是否在关闭数据库时自动创建检查点。默认为 True。
    如果为 False，则关闭数据库时不会自动创建检查点。
  - `wal_sync_mode` (str)
    STANDARD（默认）或 FULL，不区分大小写。设置此数据库的 WAL 同步
    策略，包括服务写入。每次打开时指定。
    参见 [WAL 同步策略](../../transaction/checkpoint.md#wal-synchronization-policy)。
  - `buffer_strategy` (str)
    数据库使用的缓冲策略，可以是 'InMemory'（或 'M_FULL'）、'SyncToFile'（或 'M_LAZY'）
    或 'HugePagePreferred'（或 'M_HUGE'）。默认为 'M_FULL'。此设置控制图数据如何
    加载到内存中；它不影响持久性。
    - 'InMemory' / 'M_FULL'：完全在内存中打开数据库。
    - 'SyncToFile' / 'M_LAZY'：按需加载数据库页面，适用于不适合放入内存的数据库。
    - 'HugePagePreferred' / 'M_HUGE'：与 'InMemory' 类似，但在可用时优先使用大页。

  - `auto_load_extension` (bool)
    默认为 False。
    控制在打开图/索引之前是否加载已安装的扩展。
    例如，`Database("/data/graph", auto_load_extension=False)` 保持自动
    加载禁用；将选项设置为 `True` 以启用它。

    启用后，NeuG 会扫描 `<extension home>/extension` 的直接子目录以查找 `<name>/lib<name>.neug_extension`，
    而不安装或下载包。

    缺少目录或加载失败会记录 ERROR 而不会中断数据库
    打开，并且仍会尝试其他扩展。空目录无操作。
    普通的数据库/索引打开错误保留其行为。该选项支持
    只读、读写和内存数据库。只读数据库仍然拒绝
    手动 `LOAD` 请求，因此当其索引需要扩展时，请在打开时启用此选项。
    每次打开时传递；它不会持久化在检查点中。
    使用 `False` 时，此数据库不会启动扩展加载。

- **抛出：**
  - **TypeError**
    如果 auto_load_extension 不是 bool 类型。
  - **RuntimeError**
    如果数据库文件不存在或模式无效。
  - **ValueError**
    如果模式不是 'r'、'read'、'w'、'rw'、'write' 之一。
    如果规划器不是 'gopt'。

<a id="neug.database.Database.version"></a>

### version

```python
@property
def version()
```

获取数据库的版本。

<a id="neug.database.Database.mode"></a>

### mode

```python
@property
def mode() -> str
```

获取数据库的模式。

- **返回:**
  - **str**
    数据库的模式，可以是 'r'、'read'、'w'、'rw'、'write'、'readwrite'。

<a id="neug.database.Database.connect"></a>

### connect

```python
def connect() -> Connection
```

连接到数据库。

- **返回:**
  - **Connection**
    用于与数据库交互的 Connection 对象。
- **抛出:**
  - **RuntimeError**
    如果数据库已关闭或未打开。

<a id="neug.database.Database.serve"></a>

### serve

```python
def serve(port: int = 10000,
          host: str = "localhost",
          blocking: bool = True,
          thread_num: int = 0,
          auto_compaction: bool = True,
          explicit_transaction_timeout_ms: int = 60000)
```

启动数据库服务器以处理远程连接（TP 模式）。
此方法用于启动数据库服务器以处理远程连接。
在 db.serve() 将数据库切换到 TP 模式之前，必须关闭所有本地连接。切换后，不允许建立新的本地连接。
它将启动一个监听特定端口的服务器，客户端可以连接到该服务器以与数据库交互。用户可以使用 Session 连接到服务器。详细用法请参阅 Session 的文档。

- **参数：**
  - `port` (int)
    监听的端口。默认为 10000。
  - `host` (str)
    监听的主机。默认为 'localhost'。
  - `blocking` (bool)
    启动数据库服务器后是否阻塞进程。
  - `thread_num` (int)
    并发执行的服务查询的最大数量。0 表示遵循
    max_thread_num；显式值会被限制在该范围内。

    每个并发执行的 TP 查询占用一个服务执行槽位。
  - `auto_compaction` (bool)
    在服务期间启用后台自动压缩。默认为 `True`。
  - `explicit_transaction_timeout_ms` (int)
    显式事务的绝对生命周期（毫秒）。
    默认为 `60000`。

- **返回：**
  - `uri` (str)
    服务器的 URI，格式为 'http://host:port'。

- **异常：**
  - **ValueError**
    如果 `thread_num` 为负数或 `explicit_transaction_timeout_ms` 不为
    正数。若 `thread_num` 超过 `max_thread_num` 或 CPU 核心数，
    则会发出警告并将其限制在有效范围内，而不会拒绝。
  - **RuntimeError**
    如果存在到本地数据库的打开连接。
    如果数据库已经在提供服务。

- **注意：**
  - **在启动服务器之前，请务必关闭所有连接。**
  - **启动服务器后，将不允许建立到本地数据库的新连接。**
  - **`thread_num` 限制服务器端的并发查询执行；客户端的**
  - **`Session(num_threads=...)` 则决定其 HTTP 连接池的大小。**

<a id="neug.database.Database.stop_serving"></a>

### stop\_serving

```python
def stop_serving()
```

停止数据库服务器。
此方法用于停止由 `serve` 方法启动的数据库服务器。
调用此方法后，数据库将切换回本地模式，并且将再次允许连接到本地数据库的新连接。

- **抛出:**
  - **RuntimeError**
    如果数据库未在服务状态。

<a id="neug.database.Database.async_connect"></a>

### async\_connect

```python
def async_connect() -> AsyncConnection
```

异步连接到数据库。

- **返回:**
  - **AsyncConnection**
    一个 AsyncConnection 对象，用于异步与数据库交互。
- **抛出:**
  - **RuntimeError**
    如果数据库已关闭或未打开。

<a id="neug.database.Database.close"></a>

### close

```python
def close(log=True)
```

关闭数据库及其所有连接。

对于启用了 `checkpoint_on_close=True` 的读写数据库，此方法在释放数据库资源之前会创建一个检查点。该方法在成功关闭后是幂等的。如果在破坏性转储之前检查点失败，则会抛出异常并保持数据库打开状态，以便调用者可以纠正问题并重试。如果在破坏性转储完成后失败，则会完成拆解过程，然后抛出异常。

<a id="neug.database.Database.load_builtin_dataset"></a>

### load\_builtin\_dataset

```python
def load_builtin_dataset(dataset_name: str) -> None
```

将内置数据集加载到此数据库中。如果数据库处于只读模式，此方法将引发错误。
如果数据集的模式与数据库的现有模式冲突，此方法将引发错误。

- **参数:**
  - `dataset_name` (str)
    要加载的内置数据集名称

- **抛出:**
  - **RuntimeError**
    如果数据库已关闭或处于只读模式
  - **ValueError**
    如果数据集不存在

<a id="neug.database.Database.from_builtin_dataset"></a>

### from\_builtin\_dataset

```python
@staticmethod
def from_builtin_dataset(dataset_name: str,
                         database_path: str = None,
                         mode: str = "read-write")
```

从内置数据集创建一个数据库实例。

- **参数：**
  - `dataset_name` (str)
    要使用的内置数据集的名称。
  - `database_path` (str)
    数据库文件的路径。如果为 None，则数据库将以内存模式打开。
  - `mode` (str)
    打开数据库的模式，可以是 'r'、'read'、'w'、'rw'、'write'、'readwrite'。
    默认为 'read-write'。

- **返回：**
  - **Database**
    一个已加载内置数据集的数据库实例。
