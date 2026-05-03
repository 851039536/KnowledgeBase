# 🏗️ 设计模式知识库

> 经典设计模式的学习资源汇总，覆盖创建型、结构型、行为型三大类别。

---

## 📖 目录

- [设计模式概述](#设计模式概述)
- [创建型模式](#创建型模式)
- [结构型模式](#结构型模式)
- [行为型模式](#行为型模式)
- [推荐资源](#推荐资源)

---

## 设计模式概述

设计模式是软件设计中常见问题的**可复用解决方案**。它们不是代码库，而是解决特定问题的**最佳实践模板**。

### 六大原则 (SOLID)

| 原则 | 名称 | 说明 |
|------|------|------|
| **S**RP | 单一职责原则 | 一个类只负责一个职责 |
| **O**CP | 开闭原则 | 对扩展开放，对修改关闭 |
| **L**SP | 里氏替换原则 | 子类可以替换父类 |
| **I**SP | 接口隔离原则 | 接口要小而专 |
| **D**IP | 依赖倒置原则 | 依赖抽象而非具体实现 |

### 其他重要原则

- **DRY** (Don't Repeat Yourself) - 不要重复自己
- **KISS** (Keep It Simple, Stupid) - 保持简单
- **YAGNI** (You Aren't Gonna Need It) - 不需要的功能就别加
- **组合优于继承** - 优先使用组合而非继承

---

## 创建型模式

### 单例模式 (Singleton)

```csharp
public sealed class Singleton
{
    private static readonly Lazy<Singleton> _instance =
        new Lazy<Singleton>(() => new Singleton());

    private Singleton() { }

    public static Singleton Instance => _instance.Value;
}
```

**适用场景**: 数据库连接池、日志记录器、配置管理器

### 工厂方法 (Factory Method)

```typescript
interface Logger {
  log(message: string): void;
}

class FileLogger implements Logger {
  log(message: string) {
    console.log(`File: ${message}`);
  }
}

class ConsoleLogger implements Logger {
  log(message: string) {
    console.log(`Console: ${message}`);
  }
}

abstract class LoggerFactory {
  abstract createLogger(): Logger;
}
```

### 建造者模式 (Builder)

```csharp
public class PizzaBuilder
{
    private Pizza _pizza = new Pizza();

    public PizzaBuilder SetSize(string size)
    {
        _pizza.Size = size;
        return this;
    }

    public PizzaBuilder AddCheese()
    {
        _pizza.HasCheese = true;
        return this;
    }

    public PizzaBuilder AddPepperoni()
    {
        _pizza.HasPepperoni = true;
        return this;
    }

    public Pizza Build() => _pizza;
}

// 使用
var pizza = new PizzaBuilder()
    .SetSize("Large")
    .AddCheese()
    .AddPepperoni()
    .Build();
```

---

## 结构型模式

### 适配器模式 (Adapter)

```typescript
// 已有接口
interface OldSystem {
  getData(): string;
}

// 新系统期望的接口
interface NewSystem {
  fetchData(): Promise<object>;
}

// 适配器
class Adapter implements NewSystem {
  constructor(private oldSystem: OldSystem) {}

  async fetchData(): Promise<object> {
    const data = this.oldSystem.getData();
    return JSON.parse(data);
  }
}
```

### 装饰器模式 (Decorator)

```typescript
interface Coffee {
  cost(): number;
  description(): string;
}

class SimpleCoffee implements Coffee {
  cost() { return 10; }
  description() { return 'Simple Coffee'; }
}

class MilkDecorator implements Coffee {
  constructor(private coffee: Coffee) {}

  cost() { return this.coffee.cost() + 2; }
  description() { return this.coffee.description() + ' + Milk'; }
}
```

### 代理模式 (Proxy)

```csharp
public interface IImage
{
    void Display();
}

public class RealImage : IImage
{
    private string _filename;

    public RealImage(string filename)
    {
        _filename = filename;
        LoadFromDisk();
    }

    private void LoadFromDisk()
    {
        Console.WriteLine($"Loading {_filename}");
    }

    public void Display()
    {
        Console.WriteLine($"Displaying {_filename}");
    }
}

public class ProxyImage : IImage
{
    private RealImage _realImage;
    private string _filename;

    public ProxyImage(string filename) => _filename = filename;

    public void Display()
    {
        if (_realImage == null)
            _realImage = new RealImage(_filename);
        _realImage.Display();
    }
}
```

---

## 行为型模式

### 观察者模式 (Observer)

```typescript
interface Observer {
  update(data: any): void;
}

class Subject {
  private observers: Observer[] = [];

  attach(observer: Observer): void {
    this.observers.push(observer);
  }

  detach(observer: Observer): void {
    this.observers = this.observers.filter(o => o !== observer);
  }

  notify(data: any): void {
    this.observers.forEach(o => o.update(data));
  }
}

// 现代替代方案: EventEmitter / RxJS Observable
```

### 策略模式 (Strategy)

```csharp
public interface ISortStrategy
{
    void Sort(int[] data);
}

public class QuickSort : ISortStrategy
{
    public void Sort(int[] data)
    {
        Console.WriteLine("Quick sorting...");
        // 快排实现
    }
}

public class MergeSort : ISortStrategy
{
    public void Sort(int[] data)
    {
        Console.WriteLine("Merge sorting...");
        // 归并实现
    }
}

public class Sorter
{
    private ISortStrategy _strategy;

    public Sorter(ISortStrategy strategy)
    {
        _strategy = strategy;
    }

    public void SetStrategy(ISortStrategy strategy)
    {
        _strategy = strategy;
    }

    public void Sort(int[] data) => _strategy.Sort(data);
}
```

### 责任链模式 (Chain of Responsibility)

```typescript
abstract class Handler {
  private next: Handler | null = null;

  setNext(handler: Handler): Handler {
    this.next = handler;
    return handler;
  }

  handle(request: string): string | null {
    if (this.next) {
      return this.next.handle(request);
    }
    return null;
  }
}
```

---

## 推荐资源

### 书籍
- 《设计模式：可复用面向对象软件的基础》- GoF 四人帮经典
- 《Head First 设计模式》- 入门最佳读物
- 《重构：改善既有代码的设计》- 模式在重构中的应用
- 《领域驱动设计》- 高级设计模式

### GitHub 项目
- [design-patterns-for-humans](https://github.com/kamranahmedse/design-patterns-for-humans) - 通俗易懂的设计模式
- [DesignPatternsCSharp](https://github.com/RefactoringGuru/design-patterns-csharp) - C# 设计模式示例
- [typescript-design-patterns](https://github.com/torokmark/design_patterns_in_typescript) - TypeScript 设计模式

### 在线资源
- [Refactoring Guru](https://refactoringguru.cn/design-patterns) - 设计模式图解
- [SourceMaking](https://sourcemaking.com/design_patterns) - 设计模式教程

---

[← 返回主目录](../../README.md)
