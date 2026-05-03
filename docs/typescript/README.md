# 📘 TypeScript 技术栈知识库

> 全面的 TypeScript 开发学习资源汇总，覆盖类型系统、配置、工程化、框架集成等。

---

## 📖 目录

- [TypeScript 简介](#typescript-简介)
- [基础类型系统](#基础类型系统)
- [高级类型](#高级类型)
- [泛型编程](#泛型编程)
- [类型工具](#类型工具)
- [模块与命名空间](#模块与命名空间)
- [工程配置](#工程配置)
- [框架集成](#框架集成)
- [推荐资源](#推荐资源)

---

## TypeScript 简介

TypeScript 是 JavaScript 的超集，增加了**静态类型检查**和许多现代语言特性。

### 核心优势

| 优势 | 说明 |
|------|------|
| 类型安全 | 编译时发现类型错误，减少运行时 bug |
| 更好的 IDE 支持 | 智能提示、自动补全、重构支持 |
| 更强的代码可读性 | 类型即文档，提升代码可维护性 |
| 渐进式采用 | 可逐步在 JS 项目中引入 TS |

---

## 基础类型系统

```typescript
// 基础类型
let isDone: boolean = false;
let age: number = 25;
let name: string = 'TypeScript';
let list: number[] = [1, 2, 3];
let tuple: [string, number] = ['hello', 42];

// 枚举
enum Direction {
  Up,    // 0
  Down,  // 1
  Left,  // 2
  Right  // 3
}

// 联合类型
let id: string | number = 'abc123';

// 交叉类型
type A = { a: number };
type B = { b: string };
type C = A & B; // { a: number; b: string }

// 字面量类型
type Status = 'success' | 'error' | 'loading';
```

---

## 高级类型

### 类型守卫

```typescript
interface Fish { swim(): void; }
interface Bird { fly(): void; }

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

function move(pet: Fish | Bird) {
  if (isFish(pet)) {
    pet.swim(); // 类型收窄为 Fish
  } else {
    pet.fly(); // 类型收窄为 Bird
  }
}
```

### 可辨识联合

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'square':
      return shape.side ** 2;
    case 'triangle':
      return (shape.base * shape.height) / 2;
  }
}
```

### 条件类型

```typescript
type IsString<T> = T extends string ? true : false;
type A = IsString<'hello'>; // true
type B = IsString<42>;      // false

// infer 关键字
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
```

### 模板字面量类型

```typescript
type EventName<T extends string> = `on${Capitalize<T>}`;
type ClickEvent = EventName<'click'>; // 'onClick'
type ChangeEvent = EventName<'change'>; // 'onChange'
```

---

## 泛型编程

```typescript
// 泛型函数
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

// 泛型约束
interface HasLength {
  length: number;
}
function logLength<T extends HasLength>(arg: T): T {
  console.log(arg.length);
  return arg;
}

// 泛型类
class Stack<T> {
  private items: T[] = [];
  
  push(item: T): void {
    this.items.push(item);
  }
  
  pop(): T | undefined {
    return this.items.pop();
  }
}
```

---

## 类型工具

### 内置工具类型

| 工具类型 | 说明 |
|---------|------|
| `Partial<T>` | 所有属性变为可选 |
| `Required<T>` | 所有属性变为必选 |
| `Readonly<T>` | 所有属性变为只读 |
| `Pick<T, K>` | 从 T 中选取部分属性 |
| `Omit<T, K>` | 从 T 中排除部分属性 |
| `Record<K, T>` | 构造一个 key-value 类型 |
| `Exclude<T, U>` | 从联合类型中排除类型 |
| `Extract<T, U>` | 从联合类型中提取类型 |
| `NonNullable<T>` | 排除 null 和 undefined |
| `Parameters<T>` | 函数参数类型元组 |
| `ReturnType<T>` | 函数返回类型 |

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
}

// 使用示例
type PartialUser = Partial<User>;
type UserPreview = Pick<User, 'id' | 'name'>;
type UserWithoutEmail = Omit<User, 'email'>;
type NameRecord = Record<'zhang' | 'li', User>;
```

### 自定义工具类型

```typescript
// 深度可选
type DeepPartial<T> = T extends object
  ? { [P in keyof T]?: DeepPartial<T[P]> }
  : T;

// 非空数组
type NonEmptyArray<T> = [T, ...T[]];

// 函数柯里化类型
type Curry<F extends (...args: any[]) => any> = 
  F extends (...args: [infer A, ...infer R]) => infer Ret
    ? (arg: A) => R extends [] ? Ret : Curry<(...args: R) => Ret>
    : never;
```

---

## 模块与命名空间

### ES Module 风格 (推荐)

```typescript
// utils.ts
export function greet(name: string): string {
  return `Hello, ${name}!`;
}

export interface Config {
  apiUrl: string;
  timeout: number;
}

// app.ts
import { greet, Config } from './utils';
```

### 声明文件

```typescript
// types.d.ts - 第三方库类型声明
declare module 'some-library' {
  export function doSomething(): void;
  export const VERSION: string;
}
```

---

## 工程配置

### tsconfig.json 推荐配置

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### 关键配置项

| 选项 | 说明 |
|------|------|
| `strict: true` | 启用所有严格类型检查（推荐） |
| `noUncheckedIndexedAccess` | 索引访问结果包含 `undefined` |
| `exactOptionalPropertyTypes` | 可选属性精确语义 |
| `noUnusedLocals` | 未使用局部变量报错 |
| `noUnusedParameters` | 未使用参数报错 |

---

## 框架集成

### React + TypeScript

```typescript
interface Props {
  items: string[];
  onSelect: (item: string) => void;
}

function List({ items, onSelect }: Props) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item} onClick={() => onSelect(item)}>
          {item}
        </li>
      ))}
    </ul>
  );
}
```

### Node.js + TypeScript

```typescript
import express, { Request, Response, NextFunction } from 'express';

const app = express();

interface UserRequest extends Request {
  user?: { id: number; name: string };
}

app.get('/api/user', (req: UserRequest, res: Response) => {
  res.json(req.user);
});
```

### Vue + TypeScript

```typescript
<script setup lang="ts">
interface Props {
  title: string;
  count?: number;
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
});

const emit = defineEmits<{
  update: [value: number];
}>();
</script>
```

---

## 推荐资源

### 学习路径
1. [TypeScript 官方手册](https://www.typescriptlang.org/zh/docs/) - 入门必读
2. [TypeScript 入门教程](https://ts.xcatliu.com/) - 中文入门
3. [Type Challenges](https://github.com/type-challenges/type-challenges) - 类型体操
4. [TypeScript 深潜](https://basarat.gitbook.io/typescript/) - 深入理解

### 工具

| 工具 | 说明 |
|------|------|
| [ts-node](https://typestrong.org/ts-node/) | TypeScript 直接运行 |
| [tsx](https://github.com/privatenumber/tsx) | 更快的 TS 执行器 |
| [tsup](https://tsup.egoist.dev/) | TypeScript 打包工具 |
| [ts-reset](https://github.com/total-typescript/ts-reset) | 改进 TS 类型 |
| [Zod](https://zod.dev/) | 运行时类型验证 |

### 博主与社区
- [TypeScript Weekly](https://typescript-weekly.com/) - 周刊
- [Matt Pocock](https://www.totaltypescript.com/) - TS 教学
- [type-challenges 社区](https://github.com/type-challenges/type-challenges) - 类型挑战

---

[← 返回主目录](../../README.md)
