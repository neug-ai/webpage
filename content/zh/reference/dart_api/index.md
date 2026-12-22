# 适用于 Android 和 iOS 的 Dart SDK

Dart SDK 将 NeuG Lite 嵌入到 Flutter 应用程序中。在可写的应用目录中打开数据库，并在 Android 和 iOS 上使用相同的 Dart API。移动构建版本包含全文搜索（FTS）和图数据科学（GDS）扩展。

## 使用预构建的 SDK

对于提供移动支持的版本，请从 [GitHub Releases](https://github.com/alibaba/neug/releases) 下载 `neug-dart-sdk-<version>-mobile.tar.gz`
以及相邻的 `.sha256` 文件。
其中一个归档文件包含 Dart 包和所有四个原生库。请按照
附带的 README 验证校验和、解压 SDK，并从
解压后的目录中使用 `bash example/create_mobile_demo.sh ../neug_mobile_demo` 创建 Flutter
示例。运行 `cd ../neug_mobile_demo`，然后继续在下方 **在您的计算机上启动一部虚拟手机** 部分进行操作。

## 从源代码构建原生库

安装 CMake、C/C++ 工具链、Make 和 Python 3。在 NeuG 仓库根目录下使用 `git submodule update --init --recursive` 初始化依赖项。该示例已在 Flutter 3.47.2 上测试通过。

[Dart SDK](https://github.com/neug-ai/neug-dart) 是独立维护的。对于 Flutter 开发，请像集成测试那样，从 NeuG 根目录克隆其主分支。即使没有检出 Dart，原生构建脚本也可以运行。

```sh
git clone https://github.com/neug-ai/neug-dart.git dart-sdk
```

对于 Android，请安装 Android SDK 和 NDK r28c。为了构建 Flutter 应用，还需确保 Gradle 可以使用 JDK。该示例已在 Android SDK Platform 36 和 JDK 21 上测试通过。从 NeuG 仓库根目录运行原生构建命令。对于 x86-64 模拟器，请设置 `ANDROID_ABI=x86_64`。

```sh
ANDROID_NDK_HOME=/absolute/path/to/ndk/28.2.13676358 bash scripts/build_android.sh
```

对于 iOS，请使用安装了 Xcode 和 iOS 模拟器运行时的 Apple Silicon Mac。从 NeuG 仓库根目录运行这些命令。

```sh
bash scripts/build_ios.sh simulator
bash scripts/build_ios.sh device
```

iOS 模拟器和 iPhone 使用独立的 ARM64 库。在存在 Dart 检出的情况下，构建脚本会将每个库暂存到 `dart-sdk/native/` 下。Android 目标为 API 24 或更高版本，iOS 库目标为 iOS 15 或更高版本。

## 运行移动端示例

此示例在一个事务中存储两条照片描述和一个关系。它会创建一个中文全文索引，关闭数据库，然后重新打开。接着搜索 `灯塔` 并运行广度优先搜索（BFS）以测量从第一张照片到第二张照片的距离。

从 NeuG 仓库根目录，在检出目录旁生成一个自包含的 Flutter 应用程序。该命令会添加本地 Dart SDK 依赖项，设置移动端部署目标，并复制示例。它使用仓库中定义的两个示例标题。

```sh
bash dart-sdk/example/create_mobile_demo.sh ../neug_mobile_demo
cd ../neug_mobile_demo
```

### 在计算机上启动一部虚拟手机

虚拟手机是在计算机窗口中运行移动操作系统的设备。你可以使用 Android Studio 或 Xcode 启动它。如果你已经配置过一部虚拟手机，请重用它。选择与你上面构建 NeuG 库时对应的平台。

- **Android。** 打开 Android Studio。在欢迎屏幕中，选择 **More Actions → Virtual Device Manager**。如果已打开项目，请选择 **View → Tool Windows → Device Manager**。点击虚拟手机旁边的 **▶**，等待出现 Android 主屏幕。如果列表为空，请点击 **Create Virtual Device**，选择一款手机（例如 Pixel），然后选择一个 API 级别为 24 或更高的系统镜像。确保镜像的 CPU 架构与你的 NeuG 构建匹配：默认构建使用 `arm64-v8a`，如果你构建了该变体则使用 `x86_64`。[Android 虚拟设备指南](https://developer.android.com/studio/run/managing-avds)
- **iPhone。** 在安装了 iOS 模拟器运行时的 Apple Silicon Mac 上，请使用通过 `bash scripts/build_ios.sh simulator` 构建的库。在 Mac 终端中使用 `open -a DeviceHub`（Xcode 27）或 `open -a Simulator`（Xcode 26 或更早版本）打开模拟器。启动一部运行 iOS 15 或更高版本的 iPhone，并等待其主屏幕出现。[Flutter iOS 设置](https://docs.flutter.dev/platform-integration/ios/setup)

### 找到手机并运行应用

返回到你运行 `cd ../neug_mobile_demo` 的**计算机**上的终端。该目录包含示例应用的 `pubspec.yaml`。运行：

```sh
flutter devices
```

Flutter 会列出它可以运行应用的设备。每一行显示一个设备名称和一个 **ID**，即 Flutter 用于标识该目标的值。例如，Android 模拟器的一行可能如下所示（缩写）：

```text
sdk gphone64 arm64 (mobile) • emulator-5554 • android-arm64 • …
```

此处的 ID 为 `emulator-5554`。要在**那台**手机上安装并启动示例，请在同一终端中将 ID 传递给 `-d`：

```sh
flutter run -d emulator-5554
```

请使用你自身输出中的 ID。对于 iPhone 模拟器，请复制包含你的 iPhone 名称的那一行的长 ID。如果 Flutter 仅列出桌面或浏览器目标，请检查虚拟手机是否已完成启动，然后再次运行 `flutter devices`。

Flutter 会构建应用，捆绑匹配的 NeuG 库，并在所选手机上安装和启动应用。启动时，应用会写入两条示例描述，重新打开数据库，并自动运行两个查询。请在**虚拟手机的窗口内**查找这两行内容。

```text
灯塔: 海边有一座红色灯塔
BFS: 0, 1
```

第一行表明在重新打开数据库后，文本索引仍然可搜索。第二行显示从照片 1 到其自身的距离为零，从照片 1 到照片 2 的距离为一。该示例在每次运行时都使用一个新的临时目录。在你的应用中，请将一个稳定的路径（位于应用的存储目录内）传递给 `NeugDatabase.open`，并在完成后调用 `close()`。
