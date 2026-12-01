# NeuG C API 参考

通过 C API，可以在 C 或 C++ 应用进程中嵌入 NeuG。其他语言也可以通过外部函数接口（FFI）调用同一个共享库。使用 `<neug/c/neug.h>` 打开本地数据库、执行 Cypher 查询、管理事务并读取查询结果。

| 参考页面 | 内容 |
| --- | --- |
| [数据库](database.md) | 打开临时或持久化数据库，建立连接并关闭数据库。 |
| [连接](connection.md) | 执行 Cypher、绑定 JSON 参数并管理显式事务。 |
| [查询结果](query_result.md) | 读取列元数据、标量和嵌套图值。 |

## 快速开始

在[安装页](https://neug.io/zh/docs/installation/installation/)下载适合操作系统和 CPU 架构的安装包。NeuG Lite 包含嵌入式引擎、C 头文件和共享库。[安装包 README](https://github.com/alibaba/neug/blob/main/examples/c/README.md)列出了归档校验方法和系统要求。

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

## 状态码与资源所有权

- 可能失败的调用返回 `neug_status`。确认状态是 `NEUG_OK` 后再使用输出。
- 若需错误详情，请传入一个指向当前值为 `NULL` 的错误指针的 `neug_error **`。错误状态可能没有对应的错误对象。`neug_error_message` 返回借用的字节视图，请先读取或复制内容，再调用 `neug_error_destroy`。只需状态码时，可将错误参数传为 `NULL`。
- 将数据库、连接和结果指针初始化为 `NULL`，然后将它们的地址作为输出参数。重用输出变量前先释放已有句柄。调用对应的 NeuG 销毁函数释放每个由调用方持有的句柄。
- `neug_string_view` 由 UTF-8 指针和字节数构成。读取返回的字符串时请使用该长度。如果要在所属对象释放后继续使用字符串，请先复制字节。`neug_value_view` 借用查询结果中的数据。

## 版本与 ABI

`neug_version()` 返回当前加载库的产品版本，字符串以 NUL 结尾。头文件中的 `NEUG_C_API_VERSION` 标识 C ABI。同一 ABI 版本内，现有函数签名、常量和公开结构体的布局保持稳定。新增函数仍需要使用导出该函数的库版本。编写 FFI 绑定时，请使用与共享库同一发布版本的[公开头文件](https://github.com/alibaba/neug/blob/main/include/neug/c/neug.h)中的类型和布局。
