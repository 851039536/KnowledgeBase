# 📚 学习路线

> 各技术方向从入门到精通的学习路径。

---

## 📖 目录

- [C# 开发学习路线](#c-开发学习路线)
- [前端开发学习路线](#前端开发学习路线)
- [全栈开发学习路线](#全栈开发学习路线)
- [AI 编程学习路线](#ai-编程学习路线)
- [更多路线图资源](#更多路线图资源)

---

## C# 开发学习路线

### 第一阶段：入门基础 (1-2 个月)

**学习目标**：掌握 C# 基础语法，能够编写控制台程序

| 知识点 | 参考资源 |
|--------|---------|
| 变量与数据类型 | [C# 类型系统](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/types/) |
| 运算符与表达式 | [C# 运算符](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/operators/) |
| 流程控制 (if/switch/for/while) | [语句](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/statements/) |
| 数组与集合 | [集合](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/collections) |
| 方法 (函数) | [方法](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/classes-and-structs/methods) |

### 第二阶段：面向对象编程 (1-2 个月)

| 知识点 | 参考资源 |
|--------|---------|
| 类与对象 | [类](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/object-oriented/) |
| 封装、继承、多态 | OOP 概念 |
| 接口与抽象类 | [接口](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/interface) |
| 泛型 | [泛型](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/types/generics) |
| 委托与事件 | [委托](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/delegates/) |
| LINQ | [LINQ](https://learn.microsoft.com/zh-cn/dotnet/csharp/linq/) |
| 异常处理 | [异常](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/exceptions/) |

### 第三阶段：.NET 深入学习 (1-2 个月)

| 知识点 | 参考资源 |
|--------|---------|
| .NET 运行时与 BCL | [.NET 架构](https://learn.microsoft.com/zh-cn/dotnet/fundamentals/) |
| 异步编程 (async/await) | [异步编程](https://learn.microsoft.com/zh-cn/dotnet/csharp/asynchronous-programming/) |
| 文件 I/O 与序列化 | [文件 I/O](https://learn.microsoft.com/zh-cn/dotnet/standard/io/) |
| 反射与特性 | [反射](https://learn.microsoft.com/zh-cn/dotnet/framework/reflection-and-codedom/reflection) |
| 内存管理 (GC) | [垃圾回收](https://learn.microsoft.com/zh-cn/dotnet/standard/garbage-collection/) |

### 第四阶段：框架应用 (2-3 个月)

| 方向 | 学习内容 | 参考资源 |
|------|---------|---------|
| ASP.NET Core | Web API、MVC、中间件 | [ASP.NET Core 文档](https://learn.microsoft.com/zh-cn/aspnet/core/) |
| Entity Framework Core | ORM、迁移、查询 | [EF Core 文档](https://learn.microsoft.com/zh-cn/ef/core/) |
| 依赖注入 | DI 容器、生命周期 | [DI 文档](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/dependency-injection) |

### 学习建议
1. ✅ 动手写代码比看教程更重要
2. ✅ 完成一个完整项目（如博客系统、Todo API）
3. ✅ 阅读优秀的开源项目代码
4. ✅ 参加技术社区，关注.NET 技术动态

---

## 前端开发学习路线

### 第一阶段：基础 (1-2 个月)

```
HTML → CSS → JavaScript 基础 → DOM 操作
```

| 知识点 | 参考 |
|--------|------|
| HTML5 语义化标签、表单 | [MDN HTML](https://developer.mozilla.org/zh-CN/docs/Web/HTML) |
| CSS3 Flexbox、Grid、动画 | [MDN CSS](https://developer.mozilla.org/zh-CN/docs/Web/CSS) |
| JavaScript ES6+ | [ES6 入门](https://es6.ruanyifeng.com/) |
| DOM 与事件处理 | [MDN DOM](https://developer.mozilla.org/zh-CN/docs/Web/API/Document_Object_Model) |

### 第二阶段：进阶 (1-2 个月)

```
TypeScript → 工程化 (Vite/Webpack) → 包管理 (npm/pnpm)
```

### 第三阶段：框架学习 (2-3 个月)

推荐从 React 或 Vue 中选择一个深入学习：

- **React**: Hooks → 状态管理 → 路由 → Next.js
- **Vue**: Composition API → Pinia → 路由 → Nuxt.js

---

## 全栈开发学习路线

```
前端框架 → 后端框架 → 数据库 → 认证授权 → 部署
```

| 阶段 | 技术栈 |
|------|--------|
| 前端 | React/Vue + TypeScript |
| 后端 | ASP.NET Core / Node.js (Express/NestJS) |
| 数据库 | PostgreSQL + Redis |
| API | RESTful API + OpenAPI |
| 部署 | Docker + 云平台 |

---

## AI 编程学习路线

### 第一阶段：基础 (1 个月)

```
Python 基础 → 数据处理 (NumPy/Pandas) → 机器学习基础
```

### 第二阶段：LLM 入门 (1-2 个月)

- 掌握 Prompt Engineering
- 学习 LLM API 调用 (OpenAI / Claude / 通义千问)
- 理解 Token、Temperature、Embedding 等核心概念

### 第三阶段：AI 应用开发 (2-3 个月)

- **LangChain 框架**：Chains、Agents、Memory、Retrieval
- **RAG 应用**：向量数据库、文档分块、检索优化
- **Semantic Kernel**：.NET 生态 AI 编排
- **AI Agent**：工具调用、自主规划

---

## 更多路线图资源

- [roadmap.sh](https://roadmap.sh/) - 开发者成长路线图系列
  - [Frontend Roadmap](https://roadmap.sh/frontend)
  - [Backend Roadmap](https://roadmap.sh/backend)
  - [React Roadmap](https://roadmap.sh/react)
  - [Python Roadmap](https://roadmap.sh/python)
  - [AI Engineer Roadmap](https://roadmap.sh/ai-engineer)
  - [Full Stack Roadmap](https://roadmap.sh/full-stack)

- [Microsoft Learn](https://learn.microsoft.com/zh-cn/training/) - 微软官方免费学习平台
- [FreeCodeCamp](https://www.freecodecamp.org/) - 免费编程课程

---

[← 返回主目录](../../README.md)
