# C# 基础面试题

> 常见 C# 基础面试题与答案解析。

---

## Q1: 值类型和引用类型的区别

| 对比项 | 值类型 (Value Type) | 引用类型 (Reference Type) |
|--------|-------------------|------------------------|
| 存储位置 | 栈上存储实际值 | 堆上存储数据，栈上存引用地址 |
| 基类 | System.ValueType | System.Object |
| 赋值行为 | 复制整个值 | 复制引用地址 |
| 默认值 | 0 (或等效零值) | null |
| 示例 | int, float, bool, struct, enum | class, string, array, delegate, interface |

```csharp
struct Point { public int X; public int Y; }
class Person { public string Name; }

var p1 = new Point { X = 1, Y = 2 };
var p2 = p1;     // 复制值
p2.X = 100;      // p1.X 仍为 1

var person1 = new Person { Name = "Alice" };
var person2 = person1;  // 复制引用
person2.Name = "Bob";   // person1.Name 也变为 "Bob"
```

## Q2: 装箱和拆箱

```csharp
int value = 123;
object obj = value;      // 装箱：值类型 → object
int result = (int)obj;   // 拆箱：object → 值类型
```

**性能影响**：
- 装箱在堆上分配内存，产生 GC 压力
- 应避免在循环或高频路径中装箱

**避免装箱的技巧**：
- 使用泛型集合而非 `ArrayList`
- 使用 `Nullable<T>` 代替 `object`
- 使用 `string.Concat` 的重载

## Q3: String 和 StringBuilder

| | string | StringBuilder |
|--|--------|---------------|
| 可变性 | 不可变 | 可变 |
| 性能 | 拼接产生大量临时对象 | 修改在同一对象上 |
| 适用 | 少量拼接 | 大量拼接或循环中 |

```csharp
// 不推荐：产生多个临时字符串
string s = "";
for (int i = 0; i < 1000; i++)
    s += i.ToString();

// 推荐：高效拼接
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++)
    sb.Append(i);
string result = sb.ToString();
```

## Q4: 抽象类和接口的区别

| | 抽象类 (abstract class) | 接口 (interface) |
|--|------------------------|-----------------|
| 实现 | 可包含默认实现 | 不能包含实现 (C# 8+ 可以有默认实现) |
| 字段 | 可以有字段 | 不能有实例字段 |
| 构造函数 | 可以有 | 不能有 |
| 多继承 | 单继承 | 多实现 |
| 访问修饰符 | 可定义任何访问级别 | 默认 public |

**使用场景**：
- 抽象类：有共享实现的类层次结构（如 `Animal` → `Dog`/`Cat`）
- 接口：定义能力契约（如 `IDisposable`、`IComparable`）

## Q5: 委托和事件

```csharp
// 委托定义
public delegate void LogHandler(string message);

// 事件定义
public class Logger
{
    public event LogHandler OnLog;
    
    public void Log(string message)
    {
        Console.WriteLine(message);
        OnLog?.Invoke(message);
    }
}
```

| | 委托 | 事件 |
|--|------|------|
| 调用 | 可在外部调用 | 只能在定义类中调用 |
| 赋值 | 可使用 = 直接赋值 | 只能使用 += / -= |
| 封装性 | 公开暴露 | 更安全的封装 |

## Q6: 什么是 is 和 as 运算符？

```csharp
object obj = "Hello";

// is：类型检查
if (obj is string str)
{
    Console.WriteLine(str.Length); // 模式匹配
}

// as：安全转换，失败返回 null
string text = obj as string;
if (text != null)
{
    Console.WriteLine(text);
}
```

## Q7: 可空值类型 (Nullable)

```csharp
int? nullableInt = null;  // Nullable<int>
int normalInt = nullableInt ?? 0; // 空合并

// 检查
if (nullableInt.HasValue)
{
    Console.WriteLine(nullableInt.Value);
}

// 空条件运算符
int? length = text?.Length;
```

---

[← 返回面试宝典](../README.md)
