# Java API 参考

NeuG Java API 为连接到 NeuG 服务器、执行 Cypher 查询和读取类型化查询结果提供了原生的 Java 驱动程序。

## 概述

Java 驱动程序专为应用程序集成和服务端使用而设计：

- **创建驱动程序** 以通过 HTTP 连接到 NeuG 服务器
- **打开会话** 以执行 Cypher 查询
- **读取结果** 通过类型化的 `ResultSet` API
- **检查元数据** 使用原生 NeuG `Types`

## 部署模型

当前的 Java SDK 仅支持**通过 HTTP 进行远程访问**，即
入门指南中描述的[**服务模式**](../../getting_started/getting_started.md)。

- **支持**：连接到运行中的 NeuG 服务器，使用 `GraphDatabase.driver("http://host:port")`
- **不支持**：从 Java 进行嵌入式/进程内数据库访问

如果您需要嵌入式访问，请使用 C++ 或 Python API。Java SDK 应被视为已运行的 NeuG 服务的客户端。

## 使用方法

### 在另一个 Maven 项目中添加依赖

```xml
<dependency>
	<groupId>com.alibaba.neug</groupId>
	<artifactId>neug-java-driver</artifactId>
	<version>${neug.version}</version>
</dependency>
```

## 核心接口

- **[Driver](driver.md)** - 配置连接并创建会话
- **[Session](session.md)** - 执行语句并管理显式事务
- **[ResultSet](result_set.md)** - 读取行、类型化值和结果元数据

## 快速开始

```java
import com.alibaba.neug.driver.Driver;
import com.alibaba.neug.driver.GraphDatabase;
import com.alibaba.neug.driver.ResultSet;
import com.alibaba.neug.driver.Session;

public class Example {
	public static void main(String[] args) {
		try (Driver driver = GraphDatabase.driver("http://localhost:10000")) {
			driver.verifyConnectivity();

			try (Session session = driver.session()) {
				try (ResultSet rs = session.run("RETURN 1 AS value")) {
					while (rs.next()) {
						System.out.println(rs.getInt("value"));
					}
				}
			}
		}
	}
}
```

## 启动 NeuG 服务器

在使用 Java SDK 之前，启动一个暴露查询端点的 NeuG HTTP 服务器。
你可以使用 C++ 二进制文件或 Python API 来启动服务器。

### 选项 A：从 Python 启动

如果已安装 `neug` Python 包，您可以直接从 Python 启动服务器：

```python
from neug import Database

db = Database("/path/to/graph", mode="rw")
# Blocks until the process is killed (Ctrl+C or SIGTERM)
db.serve(port=10000, host="0.0.0.0", blocking=True, thread_num=0)
```

要以非阻塞方式运行（例如在较大的脚本中）：

```python
import time
from neug import Database

db = Database("/path/to/graph", mode="rw")
uri = db.serve(port=10000, host="0.0.0.0", blocking=False, thread_num=0)
print("Server started at:", uri)

try:
    while True:
        time.sleep(60)
except KeyboardInterrupt:
    db.stop_serving()
```

`thread_num` 设置并发执行的服务查询的最大数量。
默认值 `0` 遵循数据库 `max_thread_num`。如果显式设置，它
必须小于或等于
数据库 `max_thread_num`。使用默认数据库线程设置时，
`max_thread_num` 根据硬件并发数确定，如果
运行时无法检测到该值，则回退到 `1`。
每个并发执行的 TP 查询占用一个服务执行槽位。

### 选项 B：使用 C++ 二进制文件启动

#### 1. 构建服务器二进制文件

在仓库根目录下：

```bash
cmake -S . -B build -DBUILD_EXECUTABLES=ON -DBUILD_HTTP_SERVER=ON

# macOS
cmake --build build --target rt_server -j$(sysctl -n hw.ncpu)

# Linux
cmake --build build --target rt_server -j$(nproc)
```

#### 2. 启动服务器

```bash
./build/bin/rt_server --data-path /path/to/graph --http-port 10000 --host 0.0.0.0 --thread-num 0 --auto-load-extension=false --wal-sync-mode STANDARD
```

常用选项：

- `--auto-load-extension`：控制在打开图/索引之前自动加载已安装的扩展，默认为 `false`。设置为 `true` 以在服务器上启用该功能。
  请参阅 [auto_load_extension 配置](../python_api/database.md)
  了解目录解析、失败处理以及数据库模式行为。
- `--wal-sync-mode`：设置服务器数据库针对 Java 写入的预写日志/WAL 同步策略。
  接受 `STANDARD`（默认）或 `FULL`，不区分大小写。
  请参阅 [WAL 同步策略](../../transaction/checkpoint.md#wal-synchronization-policy)。
- `--data-path`：NeuG 数据目录的路径
- `--http-port`：Java 客户端的 HTTP 端口，默认为 `10000`
- `--host`：绑定地址，默认为 `127.0.0.1`
- `--thread-num`：数据库 `max_thread_num` 和服务 `thread_num`。
  默认为 `0`：NeuG 首先解析数据库线程数，然后根据所得的数据库 `max_thread_num` 解析服务并发度。
  使用默认数据库线程设置时，数据库线程数根据硬件并发度解析，如果运行时无法检测到硬件并发度，则回退到 `1`。
  每个并发执行的 TP 查询占用一个服务执行槽位。

> **注意：** 在调用 `db.serve()` 之前，请确保所有本地连接均已关闭。
> 服务器运行后，在调用 `db.stop_serving()` 之前不允许建立新的本地连接。

### 从 Java 连接

通过任一选项启动服务器后：

```java
Driver driver = GraphDatabase.driver("http://localhost:10000");
```

## 参数化查询

```java
import java.util.HashMap;
import java.util.Map;

Map<String, Object> parameters = new HashMap<>();
parameters.put("name", "Alice");
parameters.put("age", 30);

try (Session session = driver.session()) {
	String query = "CREATE (p:Person {name: $name, age: $age}) RETURN p";
	try (ResultSet rs = session.run(query, parameters)) {
		if (rs.next()) {
			System.out.println(rs.getObject("p"));
		}
	}
}
```

## 依赖项

Java 驱动程序依赖于以下库：

- OkHttp - HTTP 客户端
- Protocol Buffers - 响应序列化
- Jackson - JSON 处理
- SLF4J - 日志门面

这些依赖项由 Maven 自动管理。

## API 文档

按照以下说明可在本地构建生成的 Javadoc。

## 在本地构建 Javadoc

```bash
cd tools/java_driver
mvn -DskipTests javadoc:javadoc
```

生成的 Javadoc 写入到 `tools/java_driver/target/site/apidocs`。
