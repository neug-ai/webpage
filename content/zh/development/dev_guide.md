# 开发 NeuG

### 从源码构建

从源码编译 NeuG 需要安装特定的依赖和工具。


由于几乎所有依赖都已作为第三方库包含在 NeuG 仓库中，你只需安装几个基础包即可在本地构建 NeuG。

#### 在 Ubuntu 上

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake git python3-dev python3-pip g++ make libssl-dev openssl
```

#### 在 macOS 上

```bash
brew update
brew install cmake git python3 openssl@3

# 无需安装 g++，因为也支持 Apple Clang。
```

#### 在 Windows 上

NeuG 使用 MSVC 在 Windows 上进行原生构建。该工具链使用 Ninja
生成器和 [vcpkg](https://github.com/microsoft/vcpkg)（经典模式）来管理
少数未包含在 `third_party/` 下的依赖项（当前为
OpenSSL）。前置条件：

- **Visual Studio 2022 生成工具**，需安装“使用 C++ 的桌面开发”
  工作负载（提供 `cl`/`link`、CMake 和 Ninja）
- **Python 3.8+**、**Git**

一个辅助脚本会通过 vcpkg 安装依赖项并写入一个环境
文件。请在 *VS 2022 开发人员 PowerShell* 中运行它：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install_deps.ps1
# Load the generated environment (sets VCPKG_ROOT, OPENSSL_ROOT_DIR, etc.)
. $HOME\.neug_env.ps1
```

然后构建核心库和 Python 绑定：

```powershell
scripts\build_windows.bat
```

`build_windows.bat` 会调用 `vcvarsall.bat x64`，使用
Ninja 生成器和 vcpkg 工具链（三元组 `x64-windows-static-md`）配置 CMake，并将
`neug` 和 `neug_py_bind` 目标构建到 `build\` 中。事先设置 `VCPKG_ROOT`
和 `PYTHON_EXE` 以覆盖默认值。对于 ARM64，请使用
`arm64-windows-static-md` 三元组。

> **注意**：下面的 `make python-dev` / `make cpp-build` 流程是 shell
> 目标，在 Windows 上无法原生使用；请改用上述脚本
>（或等效的原生 `cmake` 命令）。

#### 在 CentOS7 上

```bash

# 由于 CentOS 7 的主镜像已不再可用，更新 yum 仓库以使用 vault.centos.org
sed -i "s/mirror.centos.org/vault.centos.org/g" /etc/yum.repos.d/*.repo && \
    sed -i "s/^#.*baseurl=http/baseurl=http/g" /etc/yum.repos.d/*.repo && \
    sed -i "s/^mirrorlist=http/#mirrorlist=http/g" /etc/yum.repos.d/*.repo
sudo yum -y install centos-release-scl
sed -i "s/mirror.centos.org/vault.centos.org/g" /etc/yum.repos.d/*.repo && \
    sed -i "s/^#.*baseurl=http/baseurl=http/g" /etc/yum.repos.d/*.repo && \
    sed -i "s/^mirrorlist=http/#mirrorlist=http/g" /etc/yum.repos.d/*.repo
sudo yum -y install epel-release
sudo yum -y groupinstall "Development Tools"
sudo yum -y install git python3 python3-pip make cmake3 openssl openssl-devel
sudo ln -sf /usr/bin/cmake3 /usr/local/bin/cmake

# 通过 devtoolset-10 安装较新版本的 gcc/g++
sudo yum -y install devtoolset-10
scl enable devtoolset-10 bash
```

#### 在 CentOS 8/CentOS Stream 8 上

```bash
sudo dnf -y install epel-release dnf-plugins-core

# 启用 PowerTools（在 CentOS 8 中称为 PowerTools；在 Stream 8 中通常为 powertools）
sudo dnf config-manager --set-enabled powertools || sudo dnf config-manager --set-enabled PowerTools
sudo dnf -y groupinstall "Development Tools"
sudo dnf -y install git python3 python3-pip cmake gcc-c++ make
```

### 使用 Python 构建 NeuG

环境准备就绪后，您可以继续使用 Python 构建 NeuG 并使用 Python 客户端。

**构建模型**：NeuG 在 `<repo>/build/` 处使用单一的根构建树。核心引擎被编译为一个共享库 `libneug.{dylib,so}`，每种语言绑定（目前为 Python；未来支持 Node/Rust）会构建自己的 `.so`，并动态链接到同一个核心库。核心部分没有针对每种绑定的单独构建。

NeuG 特定的版本、协议、分配器和测试定义的作用域限定于核心及其使用者，而不包含捆绑的第三方库。更改这些定义可以重新构建 NeuG，而不会使无关的第三方对象失效。为了进行增量构建，请保持编译器、构建类型和依赖选项稳定：更改这些选项可能仍需要重新构建依赖项。CMake 使用者应链接 `neug::neug`，以继承 NeuG 公共头文件所需的分配器和测试定义。

```
<repo>/build/
├── src/libneug.{dylib,so}             # core, built once
└── tools/python_bind/neug_py_bind*.so # binding, links to core
```

#### 用于开发目的

要一次性配置根构建并编译 Python 绑定：

```bash
make python-dev
```

这会引导根构建（`cmake -S . -B build -DBUILD_PYTHON=ON`），
编译核心，并构建 `neug_py_bind` 目标。后续运行只会
重新构建发生更改的部分。然后你可以直接导入 `neug`：

```bash
cd tools/python_bind
python3
>>> import neug
```

加载器会自动在 `<repo>/build/tools/python_bind/` 中发现 `neug_py_bind*.so`
——无需修改 `sys.path`。可以通过 `NEUG_BUILD_DIR=/path/to/build` 指向其他构建目录。

为了获得最高效的增量开发循环，可以直接从
`tools/python_bind/` 运行 `make dev`。如果缺少根构建或未使用 `-DBUILD_PYTHON=ON` 进行配置，它会自动引导，因此你也可以在全新检出的代码中直接使用它。

#### 构建 Wheel 包

```bash
make python-wheel
```

生成的 wheel 包会输出到 `tools/python_bind/dist/`。它将 `neug_py_bind*.so` 和 `libneug.{dylib,so}` 都打包在 `neug` 包内，在运行时通过 `@loader_path` (macOS) / `$ORIGIN` (Linux) RPATH 相互定位，因此该 wheel 包是完全自包含的。

`setup.py` 会使用根目录的构建产物。在 CI 环境中（即没有预存构建目录树的 cibuildwheel 容器），它会回退到在容器内运行 cmake configure 和 `--target neug_py_bind`。

#### 仅构建 C++ 库和可执行文件

若要仅构建 C++ 库和可执行文件（不构建 Python 绑定），请执行：

```bash
make cpp-build   # 使用 -DBUILD_PYTHON=OFF 进行配置，然后构建
```

上述两个目标均支持 `BUILD_TYPE`（默认为 `Release`）和 `EXTRA_CMAKE_FLAGS` 参数：

```bash
BUILD_TYPE=Debug make cpp-build
EXTRA_CMAKE_FLAGS="-DBUILD_HTTP_SERVER=ON -DWITH_MIMALLOC=ON" make cpp-build
```

等效的原始 cmake 命令形式如下：

```bash
cmake -S . -B build -DBUILD_PYTHON=OFF
cmake --build build -j$(nproc)
cmake --install build   # 可选：安装到系统
```

更多 CMake 选项请参阅 `CMakeLists.txt` 文件。

在配置应用时，将 `CMAKE_PREFIX_PATH` 设为 NeuG 的安装前缀。在应用的 `CMakeLists.txt` 中使用 NeuG 导出的构建目标。

```cmake
find_package(neug REQUIRED)
target_link_libraries(my_app PRIVATE neug::neug)
```

#### 构建选项

您可以通过指定以下环境变量来设置不同选项，从而自定义构建过程：

```bash
export BUILD_EXECUTABLES=ON/OFF # Toggle building utility executables
export BUILD_HTTP_SERVER=ON/OFF # Enable or disable HTTP server support in NeuG
export WITH_MIMALLOC=ON/OFF # Decide whether to use mimalloc instead of the default malloc from glibc
export ENABLE_BACKTRACES=ON/OFF # Link NeuG libraries with cpptrace for detailed stack trace on exceptions
export BUILD_TYPE=DEBUG/RELEASE # Set the CMake build type
export BUILD_TEST=ON/OFF # Toggle the building of test suites
```

Python wheel、npm tarball 和发布镜像等可分发构件是使用 `NEUG_PACKAGE_BUILD=ON` 和 `NEUG_NATIVE_ARCH=OFF` 构建的。请勿在包构建中启用原生 CPU 调优。

仅针对本地源码构建，使用以下命令启用主机特定的 CPU 调优：

```bash
NEUG_NATIVE_ARCH=ON make cpp-build
NEUG_PACKAGE_BUILD=OFF NEUG_NATIVE_ARCH=ON make -C tools/python_bind build
NEUG_NATIVE_ARCH=ON make node-dev NEUG_NODEJS_SOURCE_DIR=../neug-nodejs
```

##### 轻量版构建

启用轻量模式（默认：`OFF`）：

```bash
EXTRA_CMAKE_FLAGS="-DNEUG_LITE=ON" make cpp-build
```

轻量版构建最大限度地减少了 NeuG 的外部依赖，使其更易于在不同环境（包括移动平台）中使用。它移除了核心对 OpenSSL 的依赖，并禁用了 HTTP 服务器支持和动态扩展加载。

要恢复完整构建，请设置 `NEUG_LITE=OFF`，并在需要时重新启用 `BUILD_HTTP_SERVER=ON`。

##### 构建独立的 Lite C API 安装包

当 `BUILD_COMPILER=ON` 时，标准版和 Lite 版的源码构建都包含 C API。安装后，独立示例位于 `<prefix>/share/neug/examples/c`。配置示例时，将 `CMAKE_PREFIX_PATH` 设为 NeuG 的安装前缀。

从仓库根目录执行以下命令，可以生成与预构建 Lite C API 发布包布局相同的安装包。脚本面向当前平台构建，并将通过验证的归档及其校验文件写入 `build/c-api-dist/`。

```sh
python3 scripts/package_c_api.py build --build-dir build/c-api-lite --jobs 2
```

请使用 Python 3、CMake 和本机工具链。Linux 使用 GCC 和 binutils，macOS 使用 Xcode Command Line Tools，Windows 使用带 Ninja 的 MSVC 开发者终端。验证归档时，将其 `.tar.gz.sha256` 文件放在同一目录，再运行以下命令。验证过程会构建和运行自带的 C 和 C++ 示例，检查事务和跨进程持久化。

```sh
python3 scripts/package_c_api.py verify /path/to/package.tar.gz
```

#### 调试

默认情况下，C++ 日志处于禁用状态。如需启用，请使用：

```bash
export DEBUG=ON
```

如需更详细的日志，可通过以下方式调整 glog 的 verbosity 级别：

```bash
export GLOG_v=10 # 全局设置
GLOG_v=10 python3 ... # 针对单条命令设置
```

如需进一步排查段错误等复杂问题，建议使用 gdb/lldb：

```bash
GLOG_v=10 gdb --args python3 -m pytest -sv tests/test_db_query.py
GLOG_v=10 lldb -- python3 -m pytest -sv tests/test_db_query.py
```

如需了解更多调试技巧，请分别参考 gdb 和 lldb 的文档。

### 本地 Pre-Commit 检查

在将代码推送到 GitHub 之前，请运行本地检查以尽早发现问题并节省 CI 资源：

> **提示**：检查需要 Python 环境。
> 可通过 `python3 -m venv .venv && source .venv/bin/activate` 或 `conda create -n neug python=3.13 && conda activate neug` 进行设置。

```bash

# 仅进行格式检查（速度快，建议在 commit 前执行）
make format-check

# 包含构建和测试的完整检查（建议在创建 PR 前执行）
make full-check
```

`format-check` 用于验证 C++（clang-format）和 Python（isort、black、flake8）的代码格式。所有可自动修复的问题（clang-format、isort、black）将就地修正；仅 flake8 的问题需要手动修复。
`full-check` 还会编译代码并运行单元测试。

更多选项请参见 `./scripts/pre_commit_check.sh --help`。

### 使用 Node.js 构建 NeuG

[Node.js SDK](https://github.com/neug-ai/neug-nodejs) 在单独的仓库中维护。它可以链接到已安装的 C SDK，或者与 Python 绑定共享核心构建树。

> **注意**：Node.js 绑定仅支持 **AP 模式**。直接从 Node.js 进程暴露原始 HTTP 端口以运行 TP 模式被视为一种危险的做法——它绕过了生产服务器在适当的反向代理或网关后应具备的典型安全层（身份验证、TLS 终止、速率限制等）。因此，`serve()` / `Session` API 已从 Node.js 绑定中有意移除。
如果您确实需要 TP 模式，请使用 **C++** 或 **Python** 绑定部署专用的 NeuG 服务器，然后通过标准 HTTP 客户端从 Node.js 连接到该服务器。

#### 源码构建

从 NeuG core 检出目录中，获取 core 所锁定的 Node.js SDK 版本。

```bash
git clone https://github.com/neug-ai/neug-nodejs.git ../neug-nodejs
git -C ../neug-nodejs checkout --detach "$(cat .github/nodejs-sdk-revision)"
make node-dev NEUG_NODEJS_SOURCE_DIR=../neug-nodejs
```

`make node-dev` 会安装 npm 依赖项，在 core 构建树中进行构建，并将插件暂存到 SDK 检出目录中。要创建 npm 平台 tarball，请运行 `make node-pack NEUG_NODEJS_SOURCE_DIR=../neug-nodejs`。

有关使用预构建 C SDK 进行构建的说明，请参阅 [SDK 构建指南](https://github.com/neug-ai/neug-nodejs#building)。

### 常见问题

#### `ImportError: cannot import 'neug_py_bind'`

加载器找不到 `neug_py_bind*.so`。请按以下顺序检查：

1. 是否确实构建了目标？运行 `cd tools/python_bind && make dev` ——
   `.so` 文件应生成在 `<repo>/build/tools/python_bind/` 目录下。
2. 是否指向了正确的构建目录？如果维护了多个构建目录，请设置
   `NEUG_BUILD_DIR=/path/to/build` 以覆盖默认的 `<repo>/build`。
3. 检查加载器实际查找的路径：
   `python3 -c "from neug import __init__; print(__init__._find_neug_py_bind_dir())"`

#### `Library not loaded: @rpath/libneug.dylib` 或传递性第三方库

`neug_py_bind*.so` 已使用 `BUILD_RPATH=@loader_path/../../src` 进行配置，因此它会在根构建树中自动找到同级的 `libneug.dylib`。
如果您看到此错误：

- **对于 `libneug` 本身**：您的构建树不完整，或者您移动了文件。
  请重新运行 `cmake --build build --target neug_py_bind`。
- **对于第三方依赖项**（openssl、protobuf 等）：未找到 `libneug.dylib` 的
  传递性依赖项。将 `DYLD_LIBRARY_PATH=/opt/neug/lib`（macOS）
  或 `LD_LIBRARY_PATH=/opt/neug/lib:/opt/neug/lib64`（Linux）设置为它们的
  安装位置，或者重新构建并静态链接这些依赖项。

要检查 `.so` 正在请求什么：
```bash
otool -L build/tools/python_bind/neug_py_bind*.so   # macOS
ldd     build/tools/python_bind/neug_py_bind*.so    # Linux
```
