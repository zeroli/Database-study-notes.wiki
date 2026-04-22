下面以一个具体的 SQL 为例，完整分析 DuckDB 中 INSERT 语句的执行流程：

```sql
INSERT INTO students (name, age) VALUES ('Alice', 20), ('Bob', 22);
```

---

## 完整执行流程（6 大阶段）

```
用户 C++ 代码                 DuckDB 内部流水线
─────────────                ──────────────────
con.Query(sql)               
  │
  ▼
┌─────────────┐   ┌────────┐   ┌────────┐   ┌──────────────┐   ┌───────────┐   ┌──────────┐
│ 1.API入口    │──▶│2.Parser│──▶│3.Binder│──▶│4.LogicalPlan │──▶│5.Physical │──▶│6.Storage │
│ Connection  │   │        │   │        │   │  Generator   │   │  Executor │   │  Append  │
└─────────────┘   └────────┘   └────────┘   └──────────────┘   └───────────┘   └──────────┘
```

---

### 阶段 1：用户 API 入口

用户 C++ 代码:
```cpp
DuckDB db("my.db");
Connection con(db);
con.Query("INSERT INTO students (name, age) VALUES ('Alice', 20), ('Bob', 22)");
```

connection.cpp 中 `Connection::Query()` 将调用转发给 `ClientContext::Query()`：

```cpp
unique_ptr<MaterializedQueryResult> Connection::Query(string query) {
    auto result = context->Query(query, false);
    return unique_ptr_cast<QueryResult, MaterializedQueryResult>(move(result));
}
```

client_context.cpp 中 `ClientContext::Query()` 负责加锁、清理状态、调用 Parser，然后进入语句执行循环：

```cpp
unique_ptr<QueryResult> ClientContext::Query(string query, bool allow_stream_result) {
    lock_guard<mutex> client_guard(context_lock);
    CleanupInternal();
    
    Parser parser(*this);
    parser.ParseQuery(query.c_str());      // ← 阶段 2
    
    return ExecuteStatementsInternal(query, parser.statements, allow_stream_result);
}
```

---

### 阶段 2：Parser（SQL 解析）

DuckDB 使用 PostgreSQL 兼容解析器（`libpg_query`）将 SQL 字符串解析为 AST 节点。对于 INSERT 语句，核心转换在 transform_insert.cpp：

```cpp
unique_ptr<InsertStatement> Transformer::TransformInsert(Node *node) {
    InsertStmt *stmt = reinterpret_cast<InsertStmt *>(node);
    auto result = make_unique<InsertStatement>();

    // 1) 解析列名列表：(name, age)
    if (stmt->cols) {
        for (ListCell *c = stmt->cols->head; c != NULL; c = lnext(c)) {
            ResTarget *target = (ResTarget *)(c->data.ptr_value);
            result->columns.push_back(string(target->name));  // "name", "age"
        }
    }

    // 2) 解析 VALUES 子句
    auto select_stmt = reinterpret_cast<SelectStmt *>(stmt->selectStmt);
    if (!select_stmt->valuesLists) {
        result->select_statement = TransformSelect(stmt->selectStmt); // INSERT...SELECT
    } else {
        TransformValuesList(select_stmt->valuesLists, result->values); // VALUES 常量
    }

    // 3) 解析目标表名
    auto ref = TransformRangeVar(stmt->relation);
    auto &table = *reinterpret_cast<BaseTableRef *>(ref.get());
    result->table = table.table_name;   // "students"
    result->schema = table.schema_name; // "main"
    return result;
}
```

产出 `InsertStatement` 对象（insert_statement.hpp），结构如下：

| 字段 | 值 |
|------|----|
| `table` | `"students"` |
| `schema` | `"main"` |
| `columns` | `["name", "age"]` |
| `values` | `[['Alice', 20], ['Bob', 22]]`（表达式列表） |

---

### 阶段 3：Binder（语义绑定）

在 client_context.cpp 中，`Planner::CreatePlan()` 首先调用 Binder：

```cpp
Planner planner(*this);
planner.CreatePlan(move(statement));  // 内部先 Bind，再生成逻辑计划
```

bind_insert.cpp 执行语义分析：

```cpp
unique_ptr<BoundSQLStatement> Binder::Bind(InsertStatement &stmt) {
    auto result = make_unique<BoundInsertStatement>();
    
    // 1) 从 Catalog 查找目标表，验证表存在
    auto table = context.catalog.GetTable(context.ActiveTransaction(), stmt.schema, stmt.table);
    result->table = table;

    // 2) 建立列名 → 列索引映射  (name→0, age→1)
    //    对于用户未指定的列 → INVALID_INDEX（使用默认值）
    for (index_t i = 0; i < stmt.columns.size(); i++) {
        auto entry = table->name_map.find(stmt.columns[i]);
        if (entry == table->name_map.end())
            throw BinderException("Column %s not found in table %s", ...);
        result->expected_types.push_back(table->columns[entry->second].type);
        named_column_map.push_back(entry->second);
    }

    // 3) 验证列数匹配
    if (result_columns != expected_columns)
        throw BinderException("Column name/value mismatch for insert ...");

    // 4) 绑定 VALUES 表达式，进行类型检查和隐式转换
    InsertBinder binder(*this, context);
    for (auto &expression_list : stmt.values) {
        // 为每个值绑定类型，如 'Alice'→VARCHAR, 20→INTEGER
    }
    
    return result;
}
```

产出 `BoundInsertStatement`（bound_insert_statement.hpp），包含：
- `table` → 指向 Catalog 中 `students` 的 `TableCatalogEntry*`
- `column_index_map` → 列索引映射
- `values` → 绑定后的表达式
- `expected_types` → `[VARCHAR, INTEGER]`
- `bound_defaults` → 未指定列的默认值表达式

---

### 阶段 4：逻辑计划生成

plan_insert.cpp 将 `BoundInsertStatement` 转换为 `LogicalInsert` 算子：

```cpp
unique_ptr<LogicalOperator> LogicalPlanGenerator::CreatePlan(BoundInsertStatement &stmt) {
    auto insert = make_unique<LogicalInsert>(table, move(stmt.bound_defaults));
    insert->column_index_map = stmt.column_index_map;
    
    // 对于 VALUES 子句：直接存入常量值
    insert->insert_values = move(stmt.values);
    
    // 对于 INSERT...SELECT：子计划作为 child 节点
    // insert->AddChild(move(root));
    
    return move(insert);
}
```

逻辑计划结构:
```
LogicalInsert (table=students)
  ├── insert_values: [['Alice', 20], ['Bob', 22]]
  ├── column_index_map: [0→name, 1→age]
  └── bound_defaults: [default_expr_for_other_cols...]
```

然后经过 **Optimizer** 优化（对 INSERT VALUES 没有太多可优化的）。

---

### 阶段 5：物理计划生成与执行

plan_insert.cpp 将逻辑计划转换为 `PhysicalInsert`：

```cpp
unique_ptr<PhysicalOperator> PhysicalPlanGenerator::CreatePlan(LogicalInsert &op) {
    auto insert = make_unique<PhysicalInsert>(op, op.table, move(op.insert_values),
                                              op.column_index_map, move(op.bound_defaults));
    return move(insert);
}
```

执行时 physical_insert.cpp 的 `GetChunkInternal()` 被调用。对 VALUES 常量插入的核心逻辑：

```cpp
void PhysicalInsert::GetChunkInternal(ClientContext &context, DataChunk &chunk, PhysicalOperatorState *state) {
    int64_t insert_count = 0;
    
    // 创建与目标表列类型匹配的 DataChunk
    DataChunk insert_chunk, temp_chunk;
    insert_chunk.Initialize(types);   // types = [VARCHAR, INTEGER, ...]
    
    // 遍历每一行 VALUES
    for (auto &list : insert_values) {
        for (index_t i = 0; i < list.size(); i++) {
            auto &expr = list[i];
            if (expr->type == ExpressionType::VALUE_DEFAULT) {
                executor.ExecuteExpression(*bound_defaults[i], temp_chunk.data[i]);
            } else {
                executor.ExecuteExpression(*expr, temp_chunk.data[i]); // 求值 'Alice', 20 等
            }
            insert_chunk.data[i].Append(temp_chunk.data[i]);
        }
        
        // 攒满一个 STANDARD_VECTOR_SIZE (1024/2048) 就写入存储
        if (insert_chunk.size() == STANDARD_VECTOR_SIZE) {
            table->storage->Append(*table, context, insert_chunk);
            insert_count += insert_chunk.size();
            insert_chunk.Reset();
        }
    }
    // 剩余的也写入
    table->storage->Append(*table, context, insert_chunk);
    insert_count += insert_chunk.size();
    
    // 返回插入行数: 2
    chunk.data[0].SetValue(0, Value::BIGINT(insert_count));
    state->finished = true;
}
```

---

### 阶段 6：存储层写入

data_table.cpp 的 `DataTable::Append()` 负责持久化：

```cpp
void DataTable::Append(TableCatalogEntry &table, ClientContext &context, DataChunk &chunk) {
    // 1) 验证约束（NOT NULL, UNIQUE, CHECK 等）
    VerifyAppendConstraints(table, chunk);

    // 2) 字符串数据移入堆
    chunk.MoveStringsToHeap(heap);

    // 3) 加锁，获取最后一个 StorageChunk
    lock_guard<mutex> tree_lock(storage_tree.node_lock);
    auto last_chunk = (StorageChunk *)storage_tree.nodes.back().node;
    auto lock = last_chunk->lock.GetExclusiveLock();
    row_start = last_chunk->start + last_chunk->count;

    // 4) 先追加到索引（可能因 UNIQUE 冲突而失败）
    AppendToIndexes(chunk, row_start);

    // 5) 更新统计信息
    for (index_t i = 0; i < types.size(); i++)
        statistics[i].Update(chunk.data[i]);

    // 6) 写入 MVCC 版本链（事务undo信息）
    Transaction &transaction = context.ActiveTransaction();
    transaction.PushDeletedEntries(last_chunk->count, to_copy, last_chunk, ...);

    // 7) 将数据逐列写入列存储段
    for (index_t i = 0; i < chunk.column_count; i++)
        AppendVector(i, chunk.data[i], offset, to_copy);

    // 8) 设置脏标记，增加计数
    last_chunk->SetDirtyFlag(last_chunk->count, to_copy, true);
    last_chunk->count += to_copy;
}
```

---

### 事务管理

整个过程被事务包裹（client_context.cpp）：

```cpp
if (transaction.IsAutoCommit()) {
    transaction.BeginTransaction();   // 自动开始事务
}
// ... 执行 INSERT ...
FinalizeQuery(true);  // 自动提交事务
```

---

### 总结流程图

```
con.Query("INSERT INTO students (name,age) VALUES ('Alice',20),('Bob',22)")
  │
  ├─► Parser (libpg_query)
  │     SQL字符串 → InsertStatement{table="students", columns=["name","age"], values=[...]}
  │
  ├─► Binder
  │     查找Catalog表 → 验证列存在 → 类型检查 → BoundInsertStatement
  │
  ├─► LogicalPlanGenerator
  │     BoundInsertStatement → LogicalInsert 节点
  │
  ├─► Optimizer (对VALUES插入基本透传)
  │
  ├─► PhysicalPlanGenerator
  │     LogicalInsert → PhysicalInsert
  │
  ├─► Executor (PhysicalInsert::GetChunkInternal)
  │     求值每个VALUES表达式 → 组装DataChunk → 调用storage->Append()
  │
  └─► Storage (DataTable::Append)
        验证约束 → 更新索引 → 写MVCC版本链 → 列存追加 → 更新统计
        
  返回: MaterializedQueryResult { count = 2 }
```

每个阶段职责分明：**Parser** 只做语法分析，**Binder** 做语义验证和类型推导，**LogicalPlan** 构建关系代数树，**PhysicalPlan** 生成可执行算子，**Executor** 以向量化方式（DataChunk）驱动执行，**Storage** 以列存 + MVCC 方式持久化。