# 简介

**NeuG** 是一款高性能、图原生的事务型数据库，可作为嵌入式模式运行于您的应用程序中，也可通过服务模式部署。它提供持久化存储、显式事务、原生 Cypher 查询以及原位图分析能力。

在同一张图中，你可以遍历关系、筛选属性、查找相似向量，并按相关性对文本匹配结果排序。近期更新见[发布说明](releases.md)，如需社区支持，请访问 [NeuG 仓库](https://github.com/alibaba/neug)。

## 核心能力

- **原生图数据管理** — 以持久化存储方式保存实体、关系及属性，并支持显式事务、检查点（checkpoints）和预写日志（write-ahead logging）。
- **统一检索** — 将图遍历与属性索引过滤、向量相似性搜索和全文检索排序结合使用。
- **Cypher 查询与图分析** — 使用 Cypher 进行图遍历与过滤，并直接运行 PageRank、Leiden、最短路径等算法，无需将图导出至其他系统。
- **嵌入式或服务化部署** — 可在进程中运行 NeuG，适用于低开销的本地工作流；也可将同一数据库作为服务对外暴露，供多个应用并发访问。参见 [双模式基准测试](../../tutorials/benchmark-neug-dual-mode) 获取可复现的性能结果。
- **可扩展且可互操作** — 通过扩展机制添加新功能，并可通过 Apache Arrow、Parquet、S3、OSS 等格式与系统进行数据交换。

## 一份数据，多种索引方式

NeuG 为同一张图提供互补的访问路径：

| | 索引内容 | 支持的功能 |
|---|---|---|
| **结构** | 实体、关系及拓扑结构 | Cypher 遍历、模式匹配，以及使用 PageRank、Leiden、最短路径和社区发现等算法进行结构分析 |
| **范围** | 节点的数值、字符串和时间属性 | `RANGE` 加速等值、集合成员、范围和字符串前缀查询 |
| **字面文本** | 节点的字符串属性 | `TEXT` 使用 Unicode n-gram 加速子串、后缀和前缀匹配 |
| **语义** | 稠密向量属性 | 基于 HNSW 的相似性检索，支持余弦距离、L2 距离和内积距离 |
| **关键词** | 自然语言文本 | 基于 BM25 排序的全文检索，支持短语查询、前缀查询及布尔运算符 |

NeuG 直接存储图结构。内置的 RANGE、TEXT 索引和扩展提供的 HNSW、FTS 索引遵循相同的[索引生命周期](../storage_index/index.md)。

插入、更新和删除操作会原子地维护属性及其索引。恢复时，NeuG 通过检查点和预写日志一并恢复图数据和已提交的索引变更。

> **路线图** — NeuG 的统一索引层将持续扩展，以支持更多数据类型与访问模式，且全部构建于同一份事务数据之上。

## 快速示例

以下示例按语义和关键词对相同的 `Runbook` 数据进行索引，同时保持其图结构可直接查询：

```cypher
LOAD vector_search;
LOAD fts;

CREATE INDEX runbook_vec ON Runbook
USING HNSW (embedding) WITH (metric = 'l2');

CREATE INDEX runbook_text ON Runbook
USING FTS (content);

// Structure: follow relationships
MATCH (:Service {name: 'PaymentService'})-[:HAS_RUNBOOK]->(r:Runbook)
RETURN r.title;

// Semantics: find similar meaning
MATCH (r:Runbook)
RETURN r.title,
       vector_distance_l2(r.embedding, [0.1, 0.2, 0.3, 0.4]) AS distance
ORDER BY distance ASC LIMIT 5;

// Keywords: rank exact terms
MATCH (r:Runbook)
RETURN r.title, bm25(r.content, 'retry timeout') AS score
ORDER BY score ASC LIMIT 5;
```

有关设置、索引选项和完整示例，请参阅[向量搜索](../../extensions/vector_search)和[全文搜索](../../extensions/fts_search)。

## 开始探索

- **[安装](../../installation/installation)** — 为 Python、Node.js、Rust、C、C++、Java 或 Flutter 安装 NeuG
- **[快速入门](../../getting_started/getting_started)** — 创建数据库并运行您的首个查询
- **[向量搜索](../../extensions/vector_search)** — 存储向量并构建 HNSW 索引
- **[全文搜索](../../extensions/fts_search)** — 构建全文索引并执行 BM25 排序的查询
- **[图算法](../../extensions/load_gds)** — 投影图结构并运行图算法
- **[事务管理](../../transaction/transaction)** — 理解 NeuG 的事务与隔离模型
