# 🎯 C# / .NET 技术栈知识库

> 全面的 C#/.NET 开发学习资源汇总，覆盖基础语法、高级特性、框架应用、最佳实践。

---

## 📖 目录

- [语言基础](#语言基础)
- [面向对象编程](#面向对象编程)
- [高级特性](#高级特性)
- [.NET 运行时](#net-运行时)
- [框架与库](#框架与库)
- [异步编程](#异步编程)
- [性能优化](#性能优化)
- [测试与调试](#测试与调试)
- [最佳实践](#最佳实践)
- [推荐资源](#推荐资源)

---

## 语言基础

### 核心概念

| 主题 | 说明 | 文档 |
|------|------|------|
| 值类型与引用类型 | `struct` vs `class`，栈与堆 | [官方文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/builtin-types/value-types) |
| 装箱与拆箱 | 值类型到引用类型的转换 | [详解](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/types/boxing-and-unboxing) |
| 字符串处理 | `string`、`StringBuilder`、字符串驻留 | [指南](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/strings/) |
| 数组与集合 | `Array`、`List<T>`、`Dictionary<TKey,TValue>` | [集合文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/collections) |
| 泛型 | 泛型类、方法、约束、协变与逆变 | [泛型文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/fundamentals/types/generics) |

### 语言版本新特性

| 版本 | 主要特性 |
|------|---------|
| C# 9.0 | Records、Init-only setters、Top-level statements |
| C# 10.0 | Global usings、File-scoped namespaces、Record structs |
| C# 11.0 | Raw string literals、Required members、List patterns |
| C# 12.0 | Primary constructors、Collection expressions、Alias any type |
| C# 13.0 | Params collections、New lock type、ref struct 增强 |

---

## 面向对象编程

- **封装** - 访问修饰符、属性、索引器
- **继承** - 基类与派生类、sealed 关键字
- **多态** - 虚方法、抽象类、接口
- **接口与抽象类** - 区别与使用场景
- **SOLID 原则** - 面向对象设计五大原则
  - S - 单一职责原则
  - O - 开闭原则
  - L - 里氏替换原则
  - I - 接口隔离原则
  - D - 依赖倒置原则

---

## 高级特性

### LINQ (Language Integrated Query)

```csharp
// LINQ 查询示例
var result = products
    .Where(p => p.Price > 100)
    .OrderByDescending(p => p.CreatedAt)
    .Select(p => new { p.Name, p.Price })
    .ToList();
```

- [LINQ 官方文档](https://learn.microsoft.com/zh-cn/dotnet/csharp/linq/)
- LINQ 方法语法 vs 查询语法
- 延迟执行与立即执行
- 自定义 LINQ 扩展方法

### 委托与事件

| 概念 | 说明 |
|------|------|
| `delegate` | 类型安全的函数指针 |
| `Func<T, TResult>` | 有返回值的泛型委托 |
| `Action<T>` | 无返回值的泛型委托 |
| `Predicate<T>` | 返回 bool 的委托 |
| `event` | 基于委托的事件机制 |

### 反射与动态编程

- [反射 (Reflection)](https://learn.microsoft.com/zh-cn/dotnet/framework/reflection-and-codedom/reflection) - 运行时类型检查与元数据访问
- `System.Reflection` 命名空间
- 自定义特性 (Attributes)
- 表达式树 (Expression Trees)
- `dynamic` 关键字

---

## .NET 运行时

### 垃圾回收 (GC)

- [GC 基础](https://learn.microsoft.com/zh-cn/dotnet/standard/garbage-collection/) - 代龄回收、标记-压缩
- 工作站模式 vs 服务器模式
- 大对象堆 (LOH)
- 内存泄漏诊断

### 异常处理

```csharp
try
{
    // 可能抛出异常的代码
}
catch (SpecificException ex) when (ex.ErrorCode > 1000)
{
    // 带条件捕获
    Log.Error(ex);
    throw; // 保留堆栈信息
}
finally
{
    // 清理资源
}
```

---

## 框架与库

### ASP.NET Core

- [官方文档](https://learn.microsoft.com/zh-cn/aspnet/core/)
- **中间件管道** - 请求处理管道配置
- **依赖注入** - 内置 IoC 容器，三种生命周期（Singleton、Scoped、Transient）
- **认证与授权** - JWT、Cookie 认证、策略授权
- **Minimal API** - 简洁的 API 定义方式
- **gRPC** - 高性能 RPC 框架

### Entity Framework Core

- [官方文档](https://learn.microsoft.com/zh-cn/ef/core/)
- **Code First / Database First** - 两种开发模式
- **迁移** - `dotnet ef migrations add`
- **关系配置** - Fluent API vs Data Annotations
- **性能优化** - 懒加载、贪婪加载、显式加载

### Blazor

- [Blazor 文档](https://learn.microsoft.com/zh-cn/aspnet/core/blazor/)
- Blazor Server vs Blazor WebAssembly
- 组件生命周期
- JavaScript 互操作

---

## 异步编程

### async/await

```csharp
public async Task<User> GetUserAsync(int id)
{
    var response = await _httpClient.GetAsync($"/api/users/{id}");
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadFromJsonAsync<User>();
}
```

- [异步编程官方指南](https://learn.microsoft.com/zh-cn/dotnet/csharp/asynchronous-programming/)
- Task 与 Task<T> 基础
- 取消令牌 (CancellationToken)
- 异步编程最佳实践
- ConfigureAwait(false)

### Task Parallel Library (TPL)

- `Parallel.For` / `Parallel.ForEach`
- `Task.WhenAll` / `Task.WhenAny`
- 数据流 (Dataflow) - `System.Threading.Tasks.Dataflow`
- Channel - `System.Threading.Channels`

---

## 性能优化

- [.NET 性能优化指南](https://learn.microsoft.com/zh-cn/dotnet/fundamentals/code-analysis/performance-rules)
- 内存管理 - 对象池、ArrayPool
- Span<T> 与 Memory<T> - 零分配内存操作
- 值类型优化 - ref struct、readonly ref
- 基准测试 - BenchmarkDotNet
- 代码分析 - .NET Analyzers

---

## 测试与调试

### 单元测试

| 框架 | 说明 |
|------|------|
| xUnit | 最流行的 .NET 测试框架 |
| NUnit | 老牌 .NET 测试框架 |
| MSTest | 微软官方测试框架 |

### 模拟框架

- [Moq](https://github.com/moq/moq4) - 流行的模拟框架
- [NSubstitute](https://nsubstitute.github.io/) - 简洁的模拟框架
- [FakeItEasy](https://fakeiteasy.github.io/) - 易用的模拟框架

### 诊断工具

- [dotnet-counters](https://learn.microsoft.com/zh-cn/dotnet/core/diagnostics/dotnet-counters) - 性能计数器
- [dotnet-dump](https://learn.microsoft.com/zh-cn/dotnet/core/diagnostics/dotnet-dump) - 内存转储分析
- [dotnet-trace](https://learn.microsoft.com/zh-cn/dotnet/core/diagnostics/dotnet-trace) - 性能追踪
- [JetBrains dotMemory](https://www.jetbrains.com/dotmemory/) - .NET 内存分析器
- [BenchmarkDotNet](https://benchmarkdotnet.org/) - 基准测试库

---

## 最佳实践

- **命名规范** - PascalCase 方法名，camelCase 参数名，`_camelCase` 私有字段
- **异步最佳实践** - async all the way，避免 async void（除事件处理）
- **依赖注入** - 面向接口编程，合理选择生命周期
- **配置管理** - Options 模式，强类型配置
- **日志** - ILogger<T>，结构化日志
- **错误处理** - 全局异常中间件，Problem Details 规范

---

## 推荐资源

### 书籍

| 书名 | 作者 | 适合阶段 |
|------|------|---------|
| 《C# 8.0 核心技术指南》 | Joseph Albahari | 进阶 |
| 《C# 高级编程》 | Christian Nagel | 中高级 |
| 《CLR via C#》 | Jeffrey Richter | 高级 |

### 博主

| 博主 | 平台 | 方向 |
|------|------|------|
| [老张的哲学](https://www.cnblogs.com/laozhang-is-phi/) | 博客园 | .NET 全栈 |
| [一线码农](https://www.cnblogs.com/huangxincheng/) | 博客园 | .NET 底层 |
| [Kudvenkat](https://www.youtube.com/user/kudvenkat) | YouTube | C#/.NET 教程 |

### GitHub 项目

- [DotNetGuide](https://github.com/YSGStudyHards/DotNetGuide) - .NET 学习指南
- [awesome-dotnet](https://github.com/quozd/awesome-dotnet) - .NET 资源合集
- [Awesome .NET Core](https://github.com/thangchung/awesome-dotnet-core) - .NET Core 资源

---

[← 返回主目录](../../README.md)
