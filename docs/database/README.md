# 🗄️ 数据库知识库

> 关系型与非关系型数据库的学习资源汇总，覆盖 SQL、NoSQL、ORM 等。

---

## 📖 目录

- [关系型数据库](#关系型数据库)
- [NoSQL 数据库](#nosql-数据库)
- [SQL 基础](#sql-基础)
- [数据库设计](#数据库设计)
- [ORM 工具](#orm-工具)
- [缓存技术](#缓存技术)
- [推荐资源](#推荐资源)

---

## 关系型数据库

### SQL Server

- [官方文档](https://learn.microsoft.com/zh-cn/sql/) - 微软关系型数据库
- **核心特性**：
  - T-SQL 扩展语法
  - SSMS (SQL Server Management Studio)
  - 索引优化与查询计划
  - Always On 高可用性
  - 集成服务 (SSIS)、分析服务 (SSAS)、报表服务 (SSRS)

### PostgreSQL

- [官方文档](https://www.postgresql.org/docs/) - 功能最丰富的开源数据库
- **核心特性**：
  - 完整 ACID 支持
  - 丰富的数据类型（JSON、数组、范围、几何）
  - 扩展性（自定义函数、数据类型、索引）
  - 全文搜索
  - 事务、MVCC
  - 表继承、分区表

### MySQL

- [官方文档](https://dev.mysql.com/doc/) - 最流行的开源数据库
- **存储引擎**：
  - **InnoDB** (默认) - 事务支持、行级锁、外键
  - **MyISAM** - 表级锁、全文索引（已少用）
  - **Memory** - 内存表、快速临时数据

### SQLite

- [官方文档](https://www.sqlite.org/docs.html) - 轻量级嵌入式数据库
- **特点**：零配置、单文件、适合移动端和嵌入式

---

## NoSQL 数据库

### MongoDB（文档型）

| 概念 | 关系型类比 | 说明 |
|------|-----------|------|
| Database | Database | 数据库 |
| Collection | Table | 集合（无模式约束） |
| Document | Row | 文档（BSON 格式） |
| Field | Column | 字段 |
| Embedded Document | JOIN | 内嵌文档 |

```javascript
// MongoDB 查询示例
db.users.aggregate([
  { $match: { status: "active" } },
  { $lookup: {
      from: "orders",
      localField: "_id",
      foreignField: "userId",
      as: "orders"
  }},
  { $sort: { createdAt: -1 } }
]);
```

### Redis（键值型）

- [官方文档](https://redis.io/docs/)
- **数据结构**：String、Hash、List、Set、Sorted Set、HyperLogLog、Bitmap
- **核心功能**：缓存、会话管理、消息队列、分布式锁、实时排行榜

常用命令示例：
```bash
# 基本操作
SET user:1001 "John"
GET user:1001

# 过期时间
SETEX session:token 3600 "abc123"

# 队列操作
LPUSH tasks "task1"
RPOP tasks

# 发布订阅
PUBLISH channel "message"
SUBSCRIBE channel
```

### Elasticsearch（搜索引擎）

- [官方文档](https://www.elastic.co/guide/)
- **核心概念**：索引、文档、分片、副本、倒排索引
- **用途**：全文搜索、日志分析、指标监控（ELK Stack）

---

## SQL 基础

### 基本查询

```sql
-- 基本 SELECT
SELECT * FROM users;

-- 条件查询
SELECT name, email FROM users 
WHERE age >= 18 AND status = 'active'
ORDER BY created_at DESC
LIMIT 10;

-- 聚合查询
SELECT 
    department,
    COUNT(*) as employee_count,
    AVG(salary) as avg_salary,
    MAX(salary) as max_salary
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;

-- JOIN 查询
SELECT o.id, u.name, o.total
FROM orders o
INNER JOIN users u ON o.user_id = u.id
WHERE o.status = 'paid';

-- 子查询
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### 索引优化

```sql
-- 创建索引
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- 复合索引（最左前缀原则）
SELECT * FROM orders WHERE user_id = 123;        -- 使用索引
SELECT * FROM orders WHERE status = 'paid';      -- 不使用索引（跳过最左列）
SELECT * FROM orders WHERE user_id = 123 AND status = 'paid'; -- 使用索引
```

---

## 数据库设计

### 规范化

| 范式 | 要求 |
|------|------|
| 1NF | 每列都是不可再分的原子值 |
| 2NF | 满足 1NF，且非主键列完全依赖于主键 |
| 3NF | 满足 2NF，且没有传递依赖 |
| BCNF | 每个决定因素都是候选键 |

### 反范式化

在查询性能要求高的场景，适当反范式化：
- 冗余存储常用关联数据
- 引入汇总字段（如 order_count）
- 使用缓存层

---

## ORM 工具

### .NET 生态

| ORM | 特点 | 文档 |
|-----|------|------|
| Entity Framework Core | 功能完整、自动迁移 | [文档](https://learn.microsoft.com/zh-cn/ef/core/) |
| Dapper | 轻量级、高性能 | [GitHub](https://github.com/DapperLib/Dapper) |
| NHibernate | 成熟的 ORM | [文档](https://nhibernate.info/) |
| ServiceStack.OrmLite | 轻量、高性能 | [文档](https://servicestack.net/ormlite) |

### Node.js / TypeScript 生态

| ORM | 特点 | 文档 |
|-----|------|------|
| Prisma | 类型安全、声明式 Schema | [prisma.io](https://www.prisma.io/) |
| TypeORM | 装饰器风格、支持多数据库 | [typeorm.io](https://typeorm.io/) |
| Sequelize | 成熟稳定、Promise 风格 | [sequelize.org](https://sequelize.org/) |
| Drizzle ORM | 类型安全、SQL-like | [orm.drizzle.team](https://orm.drizzle.team/) |
| Knex.js | SQL 查询构建器 | [knexjs.org](https://knexjs.org/) |

---

## 缓存技术

### 缓存策略

| 策略 | 说明 | 应用场景 |
|------|------|---------|
| Cache Aside | 应用程序同时维护缓存和数据库 | 最常见策略 |
| Read Through | 缓存层透明读取数据库 | 低并发场景 |
| Write Through | 写入缓存即写入数据库 | 数据一致性要求高 |
| Write Behind | 异步写入数据库 | 高并发写入 |

### 缓存使用建议

1. **缓存穿透**：查询不存在的数据 → 布隆过滤器或空值缓存
2. **缓存击穿**：热点 Key 过期 → 互斥锁或永不过期
3. **缓存雪崩**：大量 Key 同时过期 → 随机过期时间、多级缓存
4. **缓存一致性**：先更新数据库，再删除缓存（延时双删）

---

## 推荐资源

### 书籍

| 书名 | 方向 |
|------|------|
| 《SQL 必知必会》 | SQL 入门 |
| 《高性能 MySQL》 | MySQL 优化 |
| 《Redis 设计与实现》 | Redis 原理 |
| 《MongoDB 权威指南》 | MongoDB |
| 《数据密集型应用系统设计》 | 系统设计 |

### 在线资源

- [SQLZoo](https://sqlzoo.net/) - SQL 交互式练习
- [LeetCode Database](https://leetcode.com/problemset/database/) - SQL 刷题
- [DB-Engines Ranking](https://db-engines.com/en/ranking) - 数据库流行度排行

---

[← 返回主目录](../../README.md)
