# 发布说明

## NeuG v0.4.1

发布于 2026 年 12 月 22 日 · [安装指南](../installation/installation.mdx) · [发布产物](https://github.com/alibaba/neug/releases/tag/v0.4.1) · [自 v0.4.0 以来的全部变更](https://github.com/alibaba/neug/compare/v0.4.0...v0.4.1)

### 如何选择索引

NeuG 新增两种内置[存储索引](../storage_index/index.md)，用于加速 Cypher 对节点属性的筛选。

| 查询需求 | 推荐索引 | 示例 |
| --- | --- | --- |
| 匹配指定值、范围或字符串前缀 | `RANGE`（自适应基数树） | `n.created >= $start` 或 `n.path STARTS WITH $prefix` |
| 匹配字面子串或后缀 | `TEXT`（Unicode n-gram） | `n.title CONTAINS '数据库'` 或 `n.path ENDS WITH '.pdf'` |

`RANGE` 支持数值、字符串、日期和日期时间类型。引擎在执行时计算前缀边界，减少不必要的候选集物化。两种索引都使用 `scan_threshold` 限制单次查找的工作量。超过预算时，NeuG 会回退到扫描，并使用原始条件筛选数据。

### 查询与导入

- 节点扫描可直接计算简单比较和字符串谓词。**请在绑定前检查参数。** 在这条优化路径上，`NULL` 参数可能导致错误匹配或异常。部分组合表达式仍使用通用求值方式。详见 [WHERE 子句](../cypher_manual/query_clauses/where_clause.md)。
- 在 `WITH ... WHERE` 中，可以使用投影后的属性，并通过 `AND EXISTS` 或 `AND NOT EXISTS` 将子查询与其他条件组合。
- 将 `DATETIME` 转换为 [`DATE`](../cypher_manual/data_types.md) 时，结果取 UTC 日历日期。该规则也适用于 1970 年之前的时间。
- 对持久化数据库执行 `COPY` 时，如果边的压缩稀疏行（CSR）数据无需清理或排序，NeuG 会跳过多余的压缩步骤。
- 调用 `fork()` 后，各子进程会重新设置 UUID 生成器的随机种子，避免并发读取时使用同一个运行目录。

### SDK 与兼容性

- [C API](../reference/c_api/index.md) 新增配置、显式访问模式、结果元数据、格式化和 `PROFILE` 指标。请使用同一版本的头文件和库。
- 独立的 [Node.js](../reference/nodejs_api/index.md) 和 [Rust](../reference/rust_api/index.md) SDK 都使用 C API。[Dart SDK](../reference/dart_api/index.md) 提供 Android 和 iOS 版 NeuG Lite，并附带在两个平台上都经过验证的 Flutter 示例。
- 运行 [`CALL DB_VERSION() RETURN *;`](../cypher_manual/schema_introspection.md) 可查看引擎版本及其支持的最高检查点格式版本。
- 如果服务器提供了事务过期时间，[Java](../reference/java_api/session.md) 的 `txn.getExpiresAt()` 会返回该时间。此时间仅供参考，事务是否过期由服务器判定。

### 打包与验证

本版修复了 Windows 路径转义、npm 缓存权限以及 macOS 和 Windows 上的 SDK 打包问题。发布流程增加了对独立 SDK 和已发布产物的验证，支持在部分 Python wheel 上传成功后恢复发布，并改进了移动端构建缓存。构建镜像现在独立管理版本号。
