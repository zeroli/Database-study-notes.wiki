## DuckDB 项目源码分析

根据对源码的分析，这是 **DuckDB** —— 一个被称为"分析型查询的 SQLite"的嵌入式分析型数据库管理系统。以下是详细分析：

### 📊 **项目概述**

DuckDB 是一个用 C++11 实现的嵌入式OLAP（联机分析处理）数据库，定位类似于 SQLite 在 OLTP 领域的角色。

### 🏗️ **核心架构**

项目采用典型的数据库系统分层架构：

#### 1. **Parser（解析器）** - parser
- 使用 PostgreSQL 的解析器（libpg_query）
- 将 SQL 查询转换为自定义的解析树
- 包含 `SQLStatements`、`Expressions` 和 `TableRefs`

#### 2. **Planner（计划器）** - planner
- 将解析树转换为逻辑查询计划（Logical Query Plan）
- 使用 `LogicalOperator` 节点树表示

#### 3. **Optimizer（优化器）** - optimizer
- 采用基于成本和基于规则的混合优化
- 实现谓词下推、表达式重写、连接排序等优化
- 参考论文：动态规划、查询反嵌套等技术

#### 4. **Execution（执行引擎）** - execution
- **向量化执行引擎**（受 MonetDB/X100 论文启发）
- 采用拉取式（pull-based）执行模型
- 通过 `GetChunk()` 方法递归获取数据块
- 关键组件：
  - `aggregate_hashtable.cpp` - 聚合哈希表
  - `join_hashtable.cpp` - 连接哈希表
  - `physical_operator.cpp` - 物理算子

#### 5. **Storage（存储层）** - storage
- 使用 DataBlocks 进行持久化存储（混合 OLTP/OLAP）
- 支持压缩存储和向量化
- 关键文件：
  - `data_table.cpp` - 数据表管理
  - `checkpoint_manager.cpp` - 检查点机制
  - `write_ahead_log.cpp` - WAL 日志
  - `storage_manager.cpp` - 存储管理器

#### 6. **Catalog（元数据目录）** - catalog
- 管理表、模式、函数等元数据
- 在规划阶段解析符号

#### 7. **Transaction（事务管理）** - transaction
- 实现 MVCC（多版本并发控制）
- 参考 Fast Serializable MVCC 论文
- 处理 COMMIT/ROLLBACK 命令

### 🎯 **核心数据结构**

#### **Vector** - vector.hpp
```cpp
class Vector {
    TypeId type;           // 元素类型
    index_t count;         // 元素数量
    data_ptr_t data;       // 数据指针
    sel_t *sel_vector;     // 选择向量（用于过滤和排序）
    nullmask_t nullmask;   // NULL 掩码
}
```
- 执行引擎的最小数据单元
- 支持向量化操作
- 使用选择向量避免数据移动

#### **DataChunk** - data_chunk.hpp
```cpp
class DataChunk {
    index_t column_count;          // 列数
    unique_ptr<Vector[]> data;     // 向量数组
    sel_t *sel_vector;            // 选择向量
    StringHeap heap;              // 字符串堆
}
```
- 代表关系的子集
- 包含多个相同长度的向量

#### **Database & Connection**
- `DuckDB` 类：数据库主对象，持有 catalog、storage、transaction manager
- `Connection` 类：客户端连接，支持查询执行和事务管理

### 🛠️ **技术特点**

1. **向量化执行**：批量处理数据，提高 CPU 缓存效率
2. **混合存储**：同时支持 OLTP 和 OLAP 工作负载
3. **嵌入式**：无需独立服务器进程，可直接嵌入应用程序
4. **窗口函数**：使用 Segment Tree Aggregation 优化
5. **正则表达式**：集成 Google RE2 引擎

### 📦 **第三方依赖** - third_party
- libpg_query（PostgreSQL 解析器）
- Catch2（测试框架）
- SQLsmith（查询模糊测试）
- RE2（正则表达式）
- miniz（压缩）

### 🔧 **构建系统**
- 使用 CMake 构建
- 支持 Debug/Release 配置
- 提供 make unit 和 make allunit 测试命令
- 生成共享库和静态库

### 📈 **基准测试** - benchmark
- TPC-H 和 TPC-DS 基准测试
- 微基准测试（micro benchmarks）
- 持续集成基准测试

### 💡 **设计亮点**

1. **学术背景**：大量参考顶级数据库研究论文
2. **模块化设计**：各组件职责清晰，易于维护
3. **性能优化**：向量化 + 编译优化 + 智能查询优化
4. **兼容性**：使用 PostgreSQL 语法，易于迁移

这是一个设计优秀、架构清晰的现代分析型数据库系统，特别适合需要在应用中嵌入分析能力的场景。