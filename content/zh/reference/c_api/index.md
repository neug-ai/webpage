# NeuG C API 参考

C API 将 NeuG 嵌入到 C 或 C++ 进程中。其他语言可以通过外部函数接口（FFI）使用相同的共享库。通过 `<neug/c/neug.h>` 打开本地数据库、运行 Cypher、管理事务并读取查询结果。

对于 Rust，[NeuG crate](../rust_api/index.md)
为预构建的 Lite C SDK 提供了安全的嵌入式绑定。

对于 Android 和 iOS 上的 Flutter 应用，请遵循 [Dart SDK 移动端快速入门](../dart_api/index.md)。

| 参考 | 涵盖内容 |
| --- | --- |
| [数据库](database.md) | 打开和配置临时或持久性数据库、创建连接以及关闭数据库。 |
| [连接](connection.md) | 以推断或显式访问模式运行 Cypher、读取图模式以及管理事务。 |
| [查询结果](query_result.md) | 读取行、图值、Bolt 风格输出和执行指标。 |

## 快速开始

在[安装页](../../installation/installation.mdx)下载适合操作系统和 CPU 架构的安装包。NeuG Lite 包含嵌入式引擎、C 头文件和共享库。[安装包 README](https://github.com/alibaba/neug/blob/main/examples/c/README.md)列出了归档校验方法和系统要求。

### 链接 NeuG Lite

将安装包中的 `include/` 目录加入编译器的头文件搜索路径，并在代码中使用 `#include <neug/c/neug.h>`。请使用同一发布版本的头文件和共享库。

| 平台 | 链接库 | 运行时配置 |
| --- | --- | --- |
| Linux | `lib/libneug.so` | 将部署共享库的目录加入可执行文件的运行时搜索路径。如果库与可执行文件在同一目录，使用 `$ORIGIN`。 |
| macOS | `lib/libneug.dylib` | 将部署目录加入 `@rpath/libneug.dylib` 的运行时搜索路径。如果库与可执行文件在同一目录，使用 `@loader_path`。 |
| Windows | `lib/neug.lib`（MSVC 导入库） | 将 `bin/neug.dll` 放在可执行文件旁。 |

### 运行查询

将以下代码保存为 `app.c`。它会在临时数据库中执行一条参数化查询，并输出 `42`。

```c
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include <neug/c/neug.h>

static neug_string_view text(const char *s) {
    neug_string_view view = {s, strlen(s)};
    return view;
}

static int check(neug_status status, neug_error **error) {
    if (status == NEUG_OK) {
        return 1;
    }
    fprintf(stderr, "NeuG error %" PRId32, status);
    if (*error) {
        neug_string_view message = neug_error_message(*error);
        fputs(": ", stderr);
        fwrite(message.data, 1, message.size, stderr);
    }
    fputc('\n', stderr);
    neug_error_destroy(error);
    return 0;
}

int main(void) {
    neug_db_options options;
    neug_database *db = NULL;
    neug_connection *conn = NULL;
    neug_result *result = NULL;
    neug_error *error = NULL;
    neug_value_view value = {0};
    int64_t answer = 0;
    int exit_code = EXIT_FAILURE;

    neug_db_options_init(&options);  /* Empty path opens a temporary database. */
    if (check(neug_db_open(&options, &db, &error), &error)
        && check(neug_db_connect(db, &conn, &error), &error)
        && check(neug_query(conn, text("RETURN CAST($n, 'INT64') AS answer"),
                            text("{\"n\":42}"), &result, &error), &error)
        && check(neug_result_get_value(result, 0, 0, &value, &error), &error)
        && check(neug_value_get_int64(&value, &answer, &error), &error)) {
        printf("%" PRId64 "\n", answer);
        exit_code = EXIT_SUCCESS;
    }

    neug_result_destroy(&result);
    if (conn && !check(neug_connection_destroy(&conn, &error), &error)) {
        exit_code = EXIT_FAILURE;
    }
    if (db) {
        uint8_t closed = 0;
        if (!check(neug_db_close(db, &error), &error)) {
            exit_code = EXIT_FAILURE;
        }
        if (!check(neug_db_is_closed(db, &closed, &error), &error)
            || !closed || !check(neug_db_destroy(&db, &error), &error)) {
            exit_code = EXIT_FAILURE;
        }
    }
    return exit_code;
}
```

若要使用安装包自带的 CMake 项目构建此示例，请将解压目录中的 `examples/basic.c` 替换为 `app.c`，再从解压目录执行以下命令。

```sh
cmake -S examples -B example-build -DCMAKE_PREFIX_PATH="$PWD"
cmake --build example-build --config Release
./example-build/neug_c_example
```

在 Windows 上，请在 Visual Studio 开发者 PowerShell 中运行 CMake。使用 Visual Studio 生成器时，ARM64 包传入 `-A ARM64`，x86_64 包传入 `-A x64`。构建后运行 `.\example-build\Release\neug_c_example.exe`。

安装包中原有的 [C 示例](https://github.com/alibaba/neug/blob/main/examples/c/basic.c)会创建节点表、提交显式事务，并按字节长度读取字符串结果。它会输出 `1 | O'Connor`。

## 状态码与所有权

- 每个可能失败的调用都会返回一个 `neug_status`。在使用任何输出之前，请检查是否为 `NEUG_OK`。
- 要获取错误详情，请传递一个当前值为 `NULL` 的 `neug_error **`。错误状态可以在没有错误对象的情况下返回。`neug_error_message` 会借用错误中的字节，因此在调用 `neug_error_destroy` 之前读取或复制这些字节。将 `NULL` 作为错误参数传递以仅请求状态。
- 在将数据库、连接、结果和自有字符串指针的地址作为输出传递之前，请将它们初始化为 `NULL`。在重用其输出变量之前，释放任何现有的句柄。对每个自有句柄使用相应的 NeuG 销毁函数。
- `neug_string_view` 是一个 UTF-8 指针和一个字节计数。在读取返回的字符串时使用该长度，如果需要在拥有对象之外保留这些字节，请复制它们。`neug_value_view` 从其结果中借用数据。
- 自有的 `neug_string` 的生命周期可以长于生成它的连接或结果。使用 `neug_string_data(string)` 读取其字节，并使用 `neug_string_destroy(&string)` 释放句柄。在销毁字符串之前，读取或复制其视图。

## 日志记录

在打开数据库之前调用 `neug_init_logging(verbose, &error)` 以配置进程范围的日志记录。传递 `1` 以在标准错误输出上启用信息级日志，或传递 `0` 以使用错误级日志记录。除非宿主已经初始化了日志记录，否则首次成功初始化将应用这些设置。

## 版本与 ABI

`neug_version()` 以 NUL 终止字符串的形式返回已加载库的产品版本。头文件中的 `NEUG_C_API_VERSION` 标识 C ABI。在同一个 ABI 版本内，现有的函数签名、常量和公共结构体布局保持稳定。新增的函数仍然需要发布一个导出该函数的库版本。对于 FFI 绑定，请使用与库同一发行版中 [公共头文件](https://github.com/alibaba/neug/blob/main/include/neug/c/neug.h) 里的类型和布局。

如需配置、日志、显式访问模式、图模式查询、结果元数据、格式化和 `PROFILE` 指标，请使用 v0.4.1 或更新版本的 SDK。v0.4.0 的库未提供这些扩展函数。
