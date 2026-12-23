# NeuG Rust API

`neug` crate 可在你的 Rust 进程中针对嵌入式 NeuG 数据库运行 Cypher。它链接到预构建的 NeuG Lite C SDK，并要求 Rust 1.85 或更高版本。

## 安装

在您的应用程序的 Cargo 项目中，添加 crate 并构建。

```sh
cargo add neug
cargo build
```

首次构建会从与已解析的 crate 版本和 Cargo 目标匹配的 [GitHub 发布版](https://github.com/alibaba/neug/releases) 下载预构建的 Lite C SDK。它在将 SDK 缓存到 Cargo 的构建输出之前，会验证归档文件的 SHA-256、SDK 清单以及所需文件。共享同一输出目录的构建会复用已验证的缓存。Cargo 会链接 SDK 库，而无需编译 NeuG 引擎。`cargo run` 和 `cargo test` 会自动定位下载的库。

| Rust 目标 | 归档平台 | 运行时库 |
| --- | --- | --- |
| `x86_64-unknown-linux-gnu` | `linux-x86_64` | `lib/libneug.so` |
| `aarch64-unknown-linux-gnu` | `linux-arm64` | `lib/libneug.so` |
| `aarch64-apple-darwin` | `osx-arm64` | `lib/libneug.dylib` |
| `x86_64-pc-windows-msvc` | `windows-x86_64` | `bin/neug.dll` |
| `aarch64-pc-windows-msvc` | `windows-arm64` | `bin/neug.dll` |

### 使用本地 SDK

若要准备离线构建或使用现有 SDK，请从与 crate 匹配的发布版本中下载 `neug-c-api-VERSION-lite-PLATFORM.tar.gz` 及其 `.sha256` 文件。在解压之前检查归档文件的哈希值。在 Linux 上，使用 `sha256sum -c ARCHIVE.sha256`。在 macOS 上，使用 `shasum -a 256 -c ARCHIVE.sha256`。在 PowerShell 中，将 `(Get-FileHash ARCHIVE -Algorithm SHA256).Hash` 与校验和文件中的哈希值进行比较。[Lite 包指南](https://github.com/alibaba/neug/blob/main/examples/c/README.md) 介绍了平台要求和 SDK 布局。

将 `NEUG_C_API_DIR` 设置为包含 `manifest.json`、`include/` 和 `lib/` 的解压目录。此设置优先于自动下载。配置你的 shell，以便在运行时从该目录加载库。

#### Linux

```sh
export NEUG_C_API_DIR="/absolute/path/to/extracted-sdk"
export LD_LIBRARY_PATH="$NEUG_C_API_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

#### macOS

```sh
export NEUG_C_API_DIR="/absolute/path/to/extracted-sdk"
export DYLD_LIBRARY_PATH="$NEUG_C_API_DIR/lib${DYLD_LIBRARY_PATH:+:$DYLD_LIBRARY_PATH}"
```

#### Windows

针对你的架构使用 MSVC Rust 目标平台和 Visual Studio C++ 生成工具。Cargo 会链接 `lib/neug.lib`，而你的程序会加载 `bin/neug.dll`。

```powershell
$env:NEUG_C_API_DIR = "C:\sdk\extracted-sdk"
$env:PATH = "$env:NEUG_C_API_DIR\bin;$env:PATH"
```

使用 `CARGO_NET_OFFLINE=true cargo build --offline` 进行离线构建，配合缓存的 Rust 依赖项以及已验证的 SDK 缓存或本地 SDK。设置 `NEUG_DOWNLOAD_LIB=0` 以仅禁用 SDK 下载。若要省略本地 SDK 的下载依赖项，请使用你的 SDK 版本声明 `neug = { version = "X.Y.Z", default-features = false }`。

### 部署应用程序

将匹配的共享库与可执行文件一起分发，并配置加载器以找到它。在 Windows 上，将 `neug.dll` 放在可执行文件旁边。对于自动下载，请在 crate 的 Cargo 构建输出目录下的 `neug-sdk/` 中找到 SDK。

## 运行查询

将此示例保存为 `src/main.rs`，并在同一 shell 中运行 `cargo run`。它会打开一个临时数据库并打印 `42`。

```rust
use neug::{Database, Params, Result};

fn main() -> Result<()> {
    let mut db = Database::temporary()?;
    let result = {
        let mut conn = db.connect()?;
        let mut params = Params::new();
        params.insert("number", 42_i64);
        conn.query_with("RETURN CAST($number, 'INT64') AS answer", &params)?
    };
    db.close()?;

    println!("{}", result.row(0)?.get::<i64>(0)?);
    Ok(())
}
```

结果拥有其数据，因此示例可以在关闭数据库后读取它。

## 排查安装问题

| 症状 | 检查项 |
| --- | --- |
| Cargo 无法下载 SDK | 确认已发布且可访问与 crate 版本和目标匹配的 Lite SDK，或使用本地 SDK。 |
| Cargo 找不到 SDK 头文件或清单 | 将 `NEUG_C_API_DIR` 指向解压后的 SDK 根目录。 |
| Cargo 拒绝 SDK 版本或 C API | 使用与已解析的 crate 版本相同的发行版，并将归档文件中的头文件和库放在一起。 |
| 可执行文件报告缺少 NeuG 共享库 | 检查运行时搜索路径，或在 Windows 上检查可执行文件旁边的 DLL。 |

`neug::version()` 返回已加载库报告的版本。如果在匹配的 SDK 发布之前检出仓库，请参阅 [crate 开发说明](https://github.com/neug-ai/neug-rust#development)。

## API 参考

| 参考 | 涵盖内容 |
| --- | --- |
| [Database](database.md) | 打开、配置和关闭嵌入式数据库。 |
| [Connection](connection.md) | 参数化查询、事务以及命名的 Cypher 投影。 |
| [Query results](query_result.md) | 类型化和可空值、借用数据、结果格式化以及错误。 |

[crate API 文档](https://docs.rs/neug)列出了已发布版本的公共类型和方法签名。
