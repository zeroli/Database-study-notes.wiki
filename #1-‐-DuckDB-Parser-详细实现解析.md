## 📖 DuckDB Parser 详细实现解析

根据源码分析，DuckDB 的 Parser 采用了**两阶段解析架构**：首先使用 PostgreSQL 解析器生成 AST，然后转换为 DuckDB 内部表示。

---

### 🏗️ **整体架构**

#### **核心类**

1. **Parser** - parser.cpp
   - 入口类，协调整个解析过程
   - 处理 PRAGMA 特殊语句
   - 调用 PostgreSQL 解析器

2. **PostgresParser** - postgres_parser.cpp
   - 封装 libpg_query 库
   - 调用 C 语言的 `pg_parser_parse()`
   - 返回 Postgres AST

3. **Transformer** - transformer.cpp
   - 将 Postgres AST 转换为 DuckDB 对象
   - 采用访问者模式处理不同节点类型

---

### 🔄 **解析流程**

#### **阶段 1: 查询解析入口**

```cpp
void Parser::ParseQuery(string query) {
    // 1. 尝试解析 PRAGMA 语句
    if (ParsePragma(query)) {
        return;  // PRAGMA 语句直接处理
    }

    // 2. 使用 PostgreSQL 解析器
    PostgresParser parser;
    parser.Parse(query);

    // 3. 错误处理
    if (!parser.success) {
        throw ParserException(parser.error_message + 
                            "[" + to_string(parser.error_location) + "]");
    }

    // 4. 转换 Postgres 解析树
    Transformer transformer;
    transformer.TransformParseTree(parser.parse_tree, statements);
}
```

#### **阶段 2: PostgreSQL 解析器调用**

```cpp
void PostgresParser::Parse(string query) {
    pg_parser_init();
    parse_result res;
    
    // 调用 libpg_query 的 C 接口
    pg_parser_parse(query.c_str(), &res);
    
    success = res.success;
    if (success) {
        parse_tree = res.parse_tree;  // List<Node*>
    } else {
        error_message = string(res.error_message);
        error_location = res.error_location;
    }
}
```

---

### 🔀 **Statement 转换**

#### **转换入口**

```cpp
bool Transformer::TransformParseTree(List *tree, 
                                    vector<unique_ptr<SQLStatement>> &statements) {
    // 遍历 Postgres 的 List 结构
    for (auto entry = tree->head; entry != nullptr; entry = entry->next) {
        auto stmt = TransformStatement((Node *)entry->data.ptr_value);
        if (!stmt) {
            statements.clear();
            return false;
        }
        statements.push_back(move(stmt));
    }
    return true;
}
```

#### **节点类型分发**

```cpp
unique_ptr<SQLStatement> Transformer::TransformStatement(Node *stmt) {
    switch (stmt->type) {
        case T_RawStmt:
            return TransformStatement(((RawStmt *)stmt)->stmt);
        case T_SelectStmt:
            return TransformSelect(stmt);
        case T_CreateStmt:
            return TransformCreateTable(stmt);
        case T_InsertStmt:
            return TransformInsert(stmt);
        case T_UpdateStmt:
            return TransformUpdate(stmt);
        case T_DeleteStmt:
            return TransformDelete(stmt);
        case T_DropStmt:
            return TransformDrop(stmt);
        case T_IndexStmt:
            return TransformCreateIndex(stmt);
        case T_AlterTableStmt:
            return TransformAlter(stmt);
        // ... 更多类型
        default:
            throw NotImplementedException(NodetypeToString(stmt->type));
    }
}
```

---

### 📝 **核心数据结构**

#### **1. SQLStatement 基类**

```cpp
class SQLStatement {
public:
    SQLStatement(StatementType type) : type(type){};
    virtual ~SQLStatement() {}
    
    StatementType type;  // SELECT, INSERT, UPDATE, DELETE, etc.
};
```

#### **2. ParsedExpression 表达式树**

```cpp
class ParsedExpression : public BaseExpression {
public:
    ParsedExpression(ExpressionType type, ExpressionClass expression_class);
    
    // 表达式特性检查
    bool IsAggregate() const;
    bool IsWindow() const;
    bool HasSubquery() const;
    bool IsScalar() const;
    
    virtual unique_ptr<ParsedExpression> Copy() const = 0;
};
```

**表达式类型包括：**
- `ColumnRefExpression` - 列引用 (e.g., `table.column`)
- `ConstantExpression` - 常量值
- `FunctionExpression` - 函数调用
- `OperatorExpression` - 操作符 (+, -, *, /)
- `ComparisonExpression` - 比较 (=, <, >, !=)
- `ConjunctionExpression` - 逻辑连接 (AND, OR)
- `CaseExpression` - CASE WHEN 表达式
- `CastExpression` - 类型转换
- `SubqueryExpression` - 子查询
- `AggregateExpression` - 聚合函数
- `WindowExpression` - 窗口函数

#### **3. TableRef 表引用**

```cpp
class TableRef {
public:
    TableRef(TableReferenceType type) : type(type) {}
    
    TableReferenceType type;  // BASE_TABLE, JOIN, SUBQUERY, etc.
    string alias;
    
    virtual unique_ptr<TableRef> Copy() = 0;
};
```

**表引用类型：**
- `BaseTableRef` - 基础表
- `JoinRef` - JOIN 连接
- `SubqueryRef` - 子查询
- `CrossProductRef` - 交叉连接
- `TableFunction` - 表值函数

#### **4. SelectNode 查询节点**

```cpp
class SelectNode : public QueryNode {
public:
    // SELECT 列表
    vector<unique_ptr<ParsedExpression>> select_list;
    
    // FROM 子句
    unique_ptr<TableRef> from_table;
    
    // WHERE 条件
    unique_ptr<ParsedExpression> where_clause;
    
    // GROUP BY
    vector<unique_ptr<ParsedExpression>> groups;
    
    // HAVING
    unique_ptr<ParsedExpression> having;
    
    // DISTINCT ON
    vector<unique_ptr<ParsedExpression>> distinct_on_targets;
    
    // VALUES 列表
    vector<vector<unique_ptr<ParsedExpression>>> values;
};
```

---

### 🎯 **具体转换示例**

#### **示例 1: SELECT 语句转换**

```cpp
unique_ptr<SelectStatement> Transformer::TransformSelect(Node *node) {
    SelectStmt *stmt = reinterpret_cast<SelectStmt *>(node);
    auto result = make_unique<SelectStatement>();

    // 1. 处理 WINDOW 子句
    if (stmt->windowClause) {
        for (auto window_ele = stmt->windowClause->head; 
             window_ele != NULL; 
             window_ele = window_ele->next) {
            auto window_def = reinterpret_cast<WindowDef *>(
                window_ele->data.ptr_value);
            auto window_name = StringUtil::Lower(string(window_def->name));
            window_clauses[window_name] = window_def;
        }
    }

    // 2. 处理 CTE (WITH 子句)
    if (stmt->withClause) {
        TransformCTE(reinterpret_cast<WithClause *>(stmt->withClause), 
                    *result);
    }

    // 3. 转换查询节点
    result->node = TransformSelectNode(stmt);
    return result;
}
```

#### **示例 2: 列引用转换**

```cpp
unique_ptr<ParsedExpression> Transformer::TransformColumnRef(ColumnRef *root) {
    List *fields = root->fields;
    
    switch ((reinterpret_cast<Node *>(fields->head->data.ptr_value))->type) {
        case T_String: {
            string column_name, table_name;
            
            if (fields->length == 1) {
                // 只有列名: column_name
                column_name = string(
                    reinterpret_cast<postgres::Value *>(
                        fields->head->data.ptr_value)->val.str);
            } else {
                // 表名.列名: table.column
                table_name = string(
                    reinterpret_cast<postgres::Value *>(
                        fields->head->data.ptr_value)->val.str);
                column_name = string(
                    reinterpret_cast<postgres::Value *>(
                        fields->head->next->data.ptr_value)->val.str);
            }
            
            return make_unique<ColumnRefExpression>(column_name, table_name);
        }
        case T_A_Star: {
            // SELECT * 
            return make_unique<StarExpression>();
        }
        default:
            throw NotImplementedException("ColumnRef not implemented!");
    }
}
```

---

### 🔧 **PRAGMA 特殊处理**

DuckDB 支持 PostgreSQL 风格的 PRAGMA 语句用于数据库配置：

```cpp
bool Parser::ParsePragma(string &query) {
    // 检查是否以 "PRAGMA" 开头
    if (query.compare(pos, pragma_string.size(), "PRAGMA") != 0) {
        return false;
    }
    
    // 解析 PRAGMA 类型
    PragmaType type;
    if (query_cstr[pos] == '=') {
        type = PragmaType::ASSIGNMENT;  // PRAGMA key=value
    } else if (query_cstr[pos] == '(') {
        type = PragmaType::CALL;       // PRAGMA func(args)
    } else {
        type = PragmaType::NOTHING;    // PRAGMA key
    }
    
    // 处理特定 PRAGMA
    if (keyword == "enable_profiling") {
        context.profiler.Enable();
    } else if (keyword == "table_info") {
        ParseQuery("SELECT * FROM pragma_" + query.substr(keyword_start));
    }
    // ... 更多 PRAGMA
}
```

**支持的 PRAGMA：**
- `PRAGMA table_info(table_name)` - 查看表结构
- `PRAGMA enable_profiling` - 启用性能分析
- `PRAGMA disable_profiling` - 禁用性能分析
- `PRAGMA profiling_output = 'path'` - 设置性能分析输出路径

---

### ✨ **设计特点**

#### **1. 复用成熟解析器**
- 使用 PostgreSQL 的 libpg_query 库
- 避免重新实现复杂的 SQL 语法解析
- 兼容 PostgreSQL SQL 语法

#### **2. 清晰的分层架构**
```
SQL String → PostgreSQL Parser → Postgres AST → Transformer → DuckDB AST
```

#### **3. 类型安全的表示**
- 每种 Statement 和 Expression 都有独立类
- 使用 `unique_ptr` 管理内存
- 强类型枚举区分节点类型

#### **4. 可扩展性**
- 新增语句类型只需添加 Transform 方法
- 访问者模式便于添加新操作
- PRAGMA 机制提供扩展点

#### **5. 错误处理**
- 捕获解析错误并报告位置
- `NotImplementedException` 标记未实现特性
- 异常传播保证错误可见

---

### 📊 **转换对应关系**

| Postgres Node | DuckDB Statement/Expression |
|--------------|----------------------------|
| T_SelectStmt | SelectStatement |
| T_CreateStmt | CreateTableStatement |
| T_InsertStmt | InsertStatement |
| T_UpdateStmt | UpdateStatement |
| T_DeleteStmt | DeleteStatement |
| ColumnRef | ColumnRefExpression |
| A_Const | ConstantExpression |
| FuncCall | FunctionExpression |
| A_Expr | OperatorExpression / ComparisonExpression |
| BoolExpr | ConjunctionExpression |
| CaseExpr | CaseExpression |
| SubLink | SubqueryExpression |

---

### 🎓 **总结**

DuckDB 的 Parser 实现展示了优秀的软件工程实践：

1. **复用而非重造** - 利用 PostgreSQL 成熟的解析器
2. **分离关注点** - 解析和转换分离
3. **类型安全** - 强类型的 AST 表示
4. **可维护性** - 清晰的代码组织和命名
5. **扩展性** - 易于添加新语法特性

这种设计使得 DuckDB 能够快速支持复杂的 SQL 语法，同时保持代码的可读性和可维护性。