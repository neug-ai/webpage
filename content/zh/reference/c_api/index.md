# NeuG C API

在您的应用程序中运行 NeuG，无需数据库服务器：

```text
C / Rust / Dart / Swift
          |
       C API              include <neug/c/neug.h>
          |
    NeuG shared library   link against neug
```

- **API 参考：** [neug.h](https://github.com/alibaba/neug/blob/main/include/neug/c/neug.h)
- **完整示例：** [basic.c](https://github.com/alibaba/neug/blob/main/examples/c/basic.c)（查询、事务和清理）

## 使用二进制包

从 [GitHub Releases](https://github.com/alibaba/neug/releases) 下载匹配的 `neug-c-api-<version>-lite-<platform>.tar.gz` 及其 `.sha256` 文件。支持的平台包括 Linux x86_64、Linux ARM64、macOS ARM64、Windows x86_64 和 Windows ARM64。这些是桌面端软件包，而非 Android 或 iOS 库。

例如，要下载带有 `curl` 的 0.4.0 版本软件包（发布标签为 `v0.4.0`；文件名包含不带前导 `v` 的版本号）：

```sh
# Linux x86_64
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-linux-x86_64.tar.gz
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-linux-x86_64.tar.gz.sha256

# Linux ARM64
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-linux-arm64.tar.gz
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-linux-arm64.tar.gz.sha256

# macOS ARM64
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-osx-arm64.tar.gz
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-osx-arm64.tar.gz.sha256

# Windows x86_64
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-windows-x86_64.tar.gz
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-windows-x86_64.tar.gz.sha256

# Windows ARM64
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-windows-arm64.tar.gz
curl -LO https://github.com/alibaba/neug/releases/download/v0.4.0/neug-c-api-0.4.0-lite-windows-arm64.tar.gz.sha256
```

对于最新可用版本，请查看 [Releases page](https://github.com/alibaba/neug/releases)，然后在 URL 中替换 `0.4.0` / `v0.4.0`，并仅选择与您的机器匹配的平台。

该软件包包含一个自包含的 `include/neug/c/neug.h`、一个共享库以及 C/C++ 示例。第三方代码（包括 protobuf）已构建到库中；无需单独安装 protobuf。但仍需要操作系统提供的库。Windows 版本还包括用于与 MSVC 链接的 `neug.lib`。

按照软件包 README 中的说明检查 SHA256，解压归档文件，然后在已安装 CMake 和 C 编译器的情况下，从解压后的目录中运行：

```sh
cmake -S examples -B example-build -DCMAKE_PREFIX_PATH="$PWD"

cmake --build example-build --config Release

./example-build/neug_c_example
```

在 Windows 上，使用 Visual Studio 开发者 PowerShell 并运行 `.\example-build\Release\neug_c_example.exe`。CMake 会将 `neug.dll` 复制到可执行文件旁边。该示例会打印 `1 | O'Connor`。

对于您的应用程序，请将 `include` 添加到头文件搜索路径，并在 `lib` 中链接 `neug`。部署应用程序时请附带共享库，并确保头文件和库来自同一发布版本。有关运行时搜索路径，请参阅软件包 README；有关系统依赖项以及最低 glibc/macOS 设置，请参阅 `manifest.json`。C++ 应用程序可以使用相同的 C 头文件和库。

## 构建与试用

准备好 NeuG 源码构建环境后，从仓库根目录运行：

```sh
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_COMPILER=ON \
  -DBUILD_PYTHON=OFF -DBUILD_NODEJS=OFF -DBUILD_HTTP_SERVER=OFF \
  -DBUILD_TEST=OFF -DBUILD_EXAMPLES=ON

cmake --build build --config Release --parallel 2

./build/examples/c/neug_c_example

cmake --install build --config Release --prefix "$PWD/build/c-api-install"
```

该示例使用临时数据库并打印 `1 | O'Connor`。对于多配置生成器，可执行文件位于 `Release/` 下。在 Windows 上，跳过树内示例命令：核心构建会禁用树内示例。安装完成后，使用 MSVC 开发者 shell 并将 `-DCMAKE_PREFIX_PATH` 指向安装目录，从 `build/c-api-install/share/neug/examples/c` 构建示例。

- **Lite：** 添加 `-DNEUG_LITE=ON`。它保留嵌入式查询引擎、存储、事务和 C API，并排除 HTTP 服务器及核心 OpenSSL 链接。Python/Node 绑定和可选扩展具有独立的构建选项；扩展可能会增加依赖项。
- **C API：** 只要 `BUILD_COMPILER=ON`，就会包含在内，标准构建和 Lite 构建均如此。Lite 不会自行选择目标操作系统或执行交叉编译。
- **源码安装：** 独立示例位于 `<prefix>/share/neug/examples/c`；二进制归档将其放在 `examples`。源码构建可能会保留 Lite 打包脚本所移除的依赖项。

### 构建 Lite 二进制包

使用 CMake、Python 3 和原生 C/C++ 工具链：Linux 上的 GCC 和 binutils，macOS 上的 Xcode Command Line Tools，或 Windows 上带有 Ninja 的 MSVC 开发者 shell：

```sh
python3 scripts/package_c_api.py build --jobs 2
```

这会为 Lite Release 重新配置共享 `build/` 目录，禁用语言绑定和可选依赖项，构建库，并在将归档文件和 SHA256 文件放入 `build/c-api-dist/` 之前验证提取的包。该包包含一个公共头文件、一个库、示例、README、许可证和清单。仅允许操作系统动态依赖项。Windows 还包括用于链接的 MSVC 导入库（`neug.lib`）。构建和验证日志保留在同一输出目录下。

要独立检查现有归档文件：

```sh
python3 scripts/package_c_api.py verify /path/to/package.tar.gz
```

保留其相邻的 `.tar.gz.sha256` 文件。验证过程会构建打包的 C 示例，并分别以 C 和 C++ 运行事务/持久性示例。此条目针对当前机器进行构建；不进行交叉编译或发布版本。Linux CI 使用 Ubuntu 22.04 并记录二进制文件的最小 glibc 版本。Windows 包静态链接 C/C++ 运行时。

对于 CI 试用，请在你的分支上运行启用了 **c_api_only** 的 **package** GitHub Actions 工作流。选择 `linux-x86_64`、`osx-arm64`、`windows-x86_64` 或 `all`。每个选定的包都会在单独的 runner 上下载并验证；常规包运行也包含这些 C API 构件。从运行的 **Artifacts** 部分下载 `c-api-<platform>-<run_id>`；它包含 `.tar.gz` 和 `.sha256` 文件。构建和验证日志是单独的构件，保留七天。这些是 CI 构件，而非已发布的 GitHub Release 资产。

## 调用顺序

| 步骤 | API | 目的 |
| --- | --- | --- |
| 1. 打开 | `neug_db_options_init`, `neug_db_open` | 设置数据库目录，或设置为空路径以使用临时数据库。 |
| 2. 连接 | `neug_db_connect` | 创建用于查询的连接。 |
| 3. 查询 | `neug_query` | 传入 Cypher 文本和可选的 JSON 参数。 |
| 4. 读取 | `neug_result_*`, `neug_value_*` | 读取列和单元格；在读取值之前检查是否为 NULL。 |
| 5. 释放 | `neug_result_destroy` | 释放每个结果集，包括写查询的结果。从步骤 3 开始重复。 |
| 6. 关闭 | `neug_connection_destroy`, `neug_db_close`, `neug_db_destroy` | 释放连接，保存并关闭数据库，然后销毁其句柄。 |

### 查询输入

C API 支持两种查询方式：

1. **仅查询：**传递完整的 Cypher 查询，值直接写在查询文本中。
2. **带参数的查询：**传递包含 `$name` 占位符的 Cypher 查询，以及一个包含其值的独立 JSON 对象。

两者都使用相同的 `neug_query` 函数，如下所示：

| 形式 | 查询 | 参数 |
| --- | --- | --- |
| 仅查询 | `MATCH (p:Person {id:1}) RETURN p.name;` | 空视图 `{NULL, 0}`，或 JSON `{}` |
| 带参数的查询 | `MATCH (p:Person {id:$id}) RETURN p.name;` | JSON `{"id":1}` |

将查询文本和参数作为 `neug_string_view` 值传递：UTF-8 指针加上字节长度。在调用返回之前，请保持输入有效。

对于参数化查询，请在 JSON 对象中提供每个 `$parameter`，其键中不包含 `$`。对于应用程序提供的值，优先使用参数，以避免在查询文本中进行插入和转义。

查询决定每个参数的类型。必要时使用显式转换：

| 查询 | JSON 参数 |
| --- | --- |
| `RETURN CAST($id, 'UINT64');` | `{"id":18446744073709551615}` |
| `RETURN CAST($ts, 'TIMESTAMP');` | `{"ts":"2026-11-17 12:00:00"}` |
| `RETURN CAST($ids, 'INT64[]');` | `{"ids":[1,2,3]}` |

| 预期类型 | 接受的 JSON 值 |
| --- | --- |
| `BOOL` | 布尔值；也可以是 INT32 整数（`0` 为 false，任何其他值为 true） |
| `INT32`、`INT64` | `[-2^31, 2^31-1]` 或 `[-2^63, 2^63-1]` 中的整数 |
| `UINT32`、`UINT64` | `[0, 2^32-1]` 或 `[0, 2^64-1]` 中的整数 |
| `FLOAT`、`DOUBLE` | JSON 数字；转换可能会丢失精度 |
| `STRING` | JSON 字符串 |
| `DATE`、`TIMESTAMP` | 有符号的纪元毫秒整数，或日期/时间字符串，例如 `"2026-11-17"` / `"2026-11-17 12:00:00"` |
| `INTERVAL` | 持续时间字符串，例如 `"1 day"` |
| `LIST`、`ARRAY` | 元素类型接受的值数组；固定大小的 `ARRAY` 需要恰好为其声明的长度 |
| `STRUCT`、图对象 | 不支持非空参数绑定 |

JSON `null` 变为类型化的 NULL；省略必需参数会导致错误。未使用的键会被忽略。整数参数不接受分数或数字字符串。在构造 JSON 时保留大整数：不要通过浮点值传递它们。无效 JSON（包括 `NaN`/`Infinity`）、非对象根以及嵌套深度超过 64 的情况会在引擎执行前被拒绝。

### 结果处理

查询成功后，请按照以下步骤检查每次读取的状态：

```text
Get row and column counts
    |
    v
For each cell you need:
    Get cell -> Check for NULL -> If non-NULL, read -> Use or copy
    |
    v
Finish processing all needed cells
    |
    v
Release the entire result (neug_result_destroy)
```

释放结果会使其观点失效；应用程序拥有的副本仍然可用。对于不需要输出的写入查询，请跳过读取并直接释放结果。

- **字符串：** 读取 `size` 字节，而不是直到零字节。复制字节，而不仅仅是视图。
- **清理：** 调用者释放每个结果，包括写入查询结果。包装器可以为应用程序执行此操作。切勿在库对象上使用 `free`。
- **输出：** 将结果和错误指针初始化为 `NULL`；在重用之前释放旧对象。

使用 `neug_value_type` 选择读取器；[标头的结果读取器指南](https://github.com/alibaba/neug/blob/main/include/neug/c/neug.h) 列出了每种类型。特别是，将 `INTERVAL` 作为字符串读取，并使用整数获取器读取 64 位整数。即使获取器成功，将大整数转换为 `double` 也可能会丢失精度。

### 事务

默认情况下，每个成功的查询都会自动提交。后续的查询失败不会撤销之前的提交。若要一起保存或撤销多个查询：

```text
begin -> query -> query -> ... -> commit
           |                       |
      query fails             commit fails
           |                       |
           +------> rollback <-----+
                        |
                  reuse connection
```

检查每个状态，包括提交和回滚。如果回滚失败，请报告该错误并销毁连接，而不是重用连接。完整的 C 示例在失败时会销毁连接，这也会回滚未完成的事务。

- **引擎查询失败或写入提交失败：** 事务变为仅可回滚。在回滚之前，查询、新的开始事务以及另一次提交都会被阻塞。`neug_connection_has_transaction` 保持为 true；这并不意味着事务仍可运行查询。
- **在引擎执行前被拒绝：** 格式错误的 JSON、非对象类型的参数根或无效的输入视图不会改变事务状态。缺少参数和参数类型错误会在引擎内部进行检查，并使显式事务变为仅可回滚。包装器可以通过在任何查询失败时执行回滚来简化恢复过程。

## 基本规则

- **错误：** 仅 `NEUG_OK` 表示成功。即使未返回错误对象，也要检查状态。使用 `neug_error_message` 读取可选的详细信息，然后调用 `neug_error_destroy`。
- **关闭失败：** 检查 `neug_db_is_closed`。如果仍处于打开状态，请保留句柄并在修复原因后重试；如果已关闭，则销毁它。始终报告关闭错误，即使数据库已关闭。
- **线程：** 调用是同步的。对数据库及其连接的执行操作和生命周期变更进行串行化。读写数据库只允许一个连接。

请参阅公共头文件，了解各个函数的契约、支持的值类型以及 ABI 兼容性规则。
