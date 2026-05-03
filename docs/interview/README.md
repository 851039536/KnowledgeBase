# 📋 面试宝典

> 编程面试准备资源汇总，覆盖 C#、JavaScript、TypeScript、系统设计等常见面试题。

---

## 📖 目录

- [C# 面试题](#c-面试题)
- [JavaScript 面试题](#javascript-面试题)
- [TypeScript 面试题](#typescript-面试题)
- [ASP.NET Core 面试题](#aspnet-core-面试题)
- [React 面试题](#react-面试题)
- [数据库面试题](#数据库面试题)
- [系统设计面试题](#系统设计面试题)
- [通用面试准备](#通用面试准备)

---

## C# 面试题

### 基础篇

**Q1: 值类型和引用类型有什么区别？**

| | 值类型 (Value Type) | 引用类型 (Reference Type) |
|---|---|---|
| 存储 | 栈上存储实际值 | 堆上存储数据，栈存储引用地址 |
| 派生 | 继承 System.ValueType | 继承 System.Object |
| 示例 | int, float, struct, enum | class, string, array, delegate |
| 默认值 | 0 (零值) | null |
| 赋值 | 复制整个值 | 复制引用地址 |
| GC 参与 | 不参与 | 参与垃圾回收 |

**Q2: 解释装箱和拆箱**

```csharp
int value = 123;
object boxed = value;   // 装箱：值类型 → 引用类型
int unboxed = (int)boxed; // 拆箱：引用类型 → 值类型
```

- 装箱会在堆上分配对象，有性能开销
- 应避免在循环等高频操作中发生装箱

**Q3: 什么是委托？委托和接口有什么区别？**

**Q4: 什么是事件？事件和委托的关系是什么？**

**Q5: String 和 StringBuilder 的区别？**

- `string` 不可变，每次修改创建新对象
- `StringBuilder` 可变，修改在同一个对象上进行
- 频繁拼接字符串时使用 `StringBuilder`

### 进阶篇

**Q6: 解释 async/await 的工作原理**

```csharp
public async Task<string> GetDataAsync()
{
    using var httpClient = new HttpClient();
    var result = await httpClient.GetStringAsync("https://api.example.com/data");
    return result;
}
```

- `async` 标记方法为异步方法
- `await` 暂停方法执行，直到 Task 完成
- 编译器将 async 方法转换为状态机
- `await` 不会阻塞当前线程

**Q7: 什么是 LINQ？延迟执行和立即执行的区别？**

**Q8: 解释 C# 中的协变和逆变**

**Q9: .NET GC 的工作原理**

- **第 0 代**：最新分配的对象（经常回收）
- **第 1 代**：从 0 代幸存的对象
- **第 2 代**：长期存活的大对象
- GC 触发条件：第 0 代内存满、系统内存不足、手动调用 GC.Collect()

**Q10: 什么是依赖注入？生命周期有哪些？**

| 生命周期 | 说明 | 适用场景 |
|---------|------|---------|
| Singleton | 应用全局单例 | 配置服务、日志服务 |
| Scoped | 每个请求范围 | DbContext |
| Transient | 每次注入新建 | 轻量级服务 |

---

## JavaScript 面试题

**Q1: 解释闭包 (Closure)**

```javascript
function createCounter() {
  let count = 0;
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count
  };
}
```

闭包是函数与其词法作用域的绑定，允许函数访问外部函数的变量。

**Q2: Promise、async/await 和回调的区别？**

**Q3: 事件循环 (Event Loop) 的工作原理**

```
执行栈 → 微任务队列 (Promise/MutationObserver) → 宏任务队列 (setTimeout/I/O)
```

**Q4: 解释 this 的指向规则**

**Q5: 深拷贝和浅拷贝的区别？如何实现深拷贝？**

```javascript
// 简易深拷贝
const deepClone = (obj) => {
  if (obj === null || typeof obj !== 'object') return obj;
  return JSON.parse(JSON.stringify(obj));
  // 注意：会丢失函数、undefined、Symbol、循环引用
};

// 更好的实现：structuredClone
const clone = structuredClone(original);
```

**Q6: 防抖 (debounce) 和节流 (throttle) 的区别？**

**Q7: Map 和 Object 的区别？Set 和 Array 的区别？**

---

## TypeScript 面试题

**Q1: interface 和 type 的区别？**

| | interface | type |
|---|---|---|
| 声明合并 | 支持同名合并 | 不支持 |
| 扩展方式 | extends | & (交叉类型) |
| 类型别名 | 否 | 是 |
| 映射类型 | 否 | 是 |
| 联合类型 | 否 | 是 |

**Q2: 什么是泛型约束？如何实现？**

**Q3: 解释 keyof 和 typeof 操作符**

**Q4: 什么是类型守卫 (Type Guard)？**

```typescript
function isString(value: unknown): value is string {
  return typeof value === 'string';
}
```

**Q5: 解释工具类型 Partial、Required、Pick、Omit 的实现原理？**

```typescript
// Partial 的实现原理
type MyPartial<T> = {
  [P in keyof T]?: T[P];
};

// Pick 的实现原理
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

**Q6: 什么是映射类型 (Mapped Type)？**

**Q7: 什么是条件类型 (Conditional Type)？**

---

## ASP.NET Core 面试题

**Q1: 中间件 (Middleware) 的工作原理**

```
请求 → 中间件1 → 中间件2 → ... → 最终处理 → 中间件2 → 中间件1 → 响应
```

**Q2: 认证与授权的区别**

- **认证**：确认用户身份 (你是谁？)
- **授权**：确定用户权限 (你能做什么？)

**Q3: 什么是 Startup 类？Configure 和 ConfigureServices 方法的作用？**

**Q4: 解释过滤器 (Filter) 的执行顺序**

```
Authorization Filter → Resource Filter → Action Filter → Exception Filter → Result Filter → Resource Filter
```

**Q5: 什么是 Minimal API？与传统 Controller 的区别？**

---

## React 面试题

**Q1: 什么是虚拟 DOM (Virtual DOM)？它的工作原理？**

**Q2: React Hooks 的规则**

- 只在最顶层使用 Hooks
- 只在 React 函数组件或自定义 Hook 中调用

**Q3: useEffect 和 useLayoutEffect 的区别？**

**Q4: 状态管理方案对比**

| 方案 | 特点 | 适用规模 |
|------|------|---------|
| useState | 内置，简单 | 小组件级 |
| useReducer | 复杂状态逻辑 | 中大型组件 |
| Context API | 内置，跨组件 | 中规模应用 |
| Zustand | 轻量、简洁 | 中小型 |
| Redux Toolkit | 功能完整 | 大型 |

---

## 数据库面试题

**Q1: 事务的 ACID 特性**

| 特性 | 说明 |
|------|------|
| Atomicity (原子性) | 事务要么全部成功，要么全部回滚 |
| Consistency (一致性) | 事务前后数据保持一致性约束 |
| Isolation (隔离性) | 并发事务互不干扰 |
| Durability (持久性) | 事务提交后数据永久保存 |

**Q2: 事务隔离级别**

| 级别 | 脏读 | 不可重复读 | 幻读 |
|------|------|-----------|------|
| READ UNCOMMITTED | ✅ | ✅ | ✅ |
| READ COMMITTED | ❌ | ✅ | ✅ |
| REPEATABLE READ | ❌ | ❌ | ✅ |
| SERIALIZABLE | ❌ | ❌ | ❌ |

**Q3: 索引的类型和优化策略**

---

## 系统设计面试题

### 经典题目

1. **设计 URL 短链服务** (如 TinyURL)
   - 核心功能：长链转短链、重定向
   - 考虑：哈希算法、分布式 ID、数据库选型、缓存

2. **设计聊天系统**
   - 核心功能：单聊、群聊、消息存储
   - 考虑：WebSocket、消息队列、离线消息

3. **设计限流器**
   - 核心功能：限制 API 调用频率
   - 算法：令牌桶、漏桶、滑动窗口、计数器

4. **设计分布式缓存**
   - 考虑：缓存策略、一致哈希、缓存穿透/击穿/雪崩

### 系统设计四步法

1. **明确需求**：功能需求和扩展性需求
2. **概要设计**：系统架构、核心组件
3. **详细设计**：数据库设计、API 设计
4. **扩展讨论**：性能优化、容灾方案、监控

---

## 通用面试准备

### 简历编写技巧

- **STAR 法则**：Situation-Task-Action-Result (情境-任务-行动-结果)
- **突出量化成果**：用数字说明成就
- **技术栈明确**：精确到版本和技术细节
- **项目经验**：按重要性排列，说明个人贡献

### 面试流程

| 阶段 | 内容 | 准备建议 |
|------|------|---------|
| 电话初筛 | 基本背景、技术栈概览 | 准备 1-2 分钟自我介绍 |
| 技术笔试 | 在线 coding | 刷 LeetCode、掌握基础算法 |
| 技术面 | 项目深挖、技术深问 | 准备项目亮点和技术细节 |
| 系统设计 | 架构设计题 | 练习经典系统设计题目 |
| HR 面 | 职业规划、薪资 | 了解市场行情、明确诉求 |

### LeetCode 刷题策略

1. **按类型刷题**：数组、字符串、链表、树、动态规划
2. **质量 > 数量**：理解每种题型，举一反三
3. **复习为主**：定期复习已做题目
4. **手写代码**：在白板上练习，注意边界条件

---

[← 返回主目录](../../README.md)
