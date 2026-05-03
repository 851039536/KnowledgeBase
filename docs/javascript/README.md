# 🌐 JavaScript 技术栈知识库

> 全面的 JavaScript 开发学习资源汇总，覆盖 ECMAScript、运行时、框架、工程化等。

---

## 📖 目录

- [语言核心](#语言核心)
- [ECMAScript 特性](#ecmascript-特性)
- [DOM 与浏览器 API](#dom-与浏览器-api)
- [Node.js 运行时](#nodejs-运行时)
- [前端框架](#前端框架)
- [工程化与工具链](#工程化与工具链)
- [测试与调试](#测试与调试)
- [推荐资源](#推荐资源)

---

## 语言核心

### 数据类型

| 类型 | typeof 结果 | 说明 |
|------|-------------|------|
| `undefined` | `"undefined"` | 未定义 |
| `null` | `"object"` | 空值（历史遗留） |
| `boolean` | `"boolean"` | 布尔值 |
| `number` | `"number"` | 数字（双精度浮点） |
| `string` | `"string"` | 字符串 |
| `symbol` | `"symbol"` | 唯一标识符 |
| `bigint` | `"bigint"` | 大整数 |
| `object` | `"object"` | 对象（含数组、函数） |

### 作用域与闭包

```javascript
// 闭包示例
function createCounter() {
  let count = 0;
  return function() {
    return ++count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

- **词法作用域** - 函数定义时决定的作用域
- **闭包** - 函数可以访问外部函数作用域中的变量
- **IIFE** - 立即执行函数表达式
- **变量提升** - `var`、`let`、`const` 的差异

### this 指向

| 调用方式 | this 指向 |
|---------|-----------|
| 普通函数调用 | 全局对象 (window/global) |
| 对象方法调用 | 该对象 |
| 构造函数调用 | 新创建的实例 |
| call/apply/bind | 指定的第一个参数 |
| 箭头函数 | 定义时的外层 this |

### 原型链与继承

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(`${this.name} makes a sound.`);
  }
}

class Dog extends Animal {
  speak() {
    console.log(`${this.name} barks.`);
  }
}
```

---

## ECMAScript 特性

| 版本 | 主要特性 |
|------|---------|
| ES6/ES2015 | `let`/`const`、箭头函数、模板字符串、解构赋值、模块、Class、Promise、Symbol |
| ES2016 | `Array.prototype.includes`、指数运算符 `**` |
| ES2017 | `async/await`、`Object.values/entries` |
| ES2018 | Rest/Spread、异步迭代器、Promise.finally |
| ES2019 | `flat/flatMap`、`Object.fromEntries` |
| ES2020 | 可选链 `?.`、空值合并 `??`、动态 `import`、BigInt |
| ES2021 | String.replaceAll、逻辑赋值运算符、Promise.any |
| ES2022 | 类字段、数组 `.at()`、Top-level await |
| ES2023 | Array find from last、Hashbang |

---

## DOM 与浏览器 API

### DOM 操作

```javascript
// 选择元素
const element = document.querySelector('.container');
const elements = document.querySelectorAll('li');

// 操作内容
element.textContent = 'Hello';
element.innerHTML = '<span>World</span>';

// 事件处理
element.addEventListener('click', (e) => {
  console.log(e.target);
});
```

### 关键浏览器 API

| API | 说明 |
|-----|------|
| `Fetch API` | 网络请求 |
| `Web Storage` | localStorage / sessionStorage |
| `IndexedDB` | 客户端数据库 |
| `WebSocket` | 全双工通信 |
| `Service Worker` | 离线缓存、后台同步 |
| `Intersection Observer` | 元素可见性检测 |
| `Resize Observer` | 元素尺寸变化检测 |
| `Canvas API` | 2D 图形绘制 |

---

## Node.js 运行时

### 核心模块

| 模块 | 说明 |
|------|------|
| `fs` | 文件系统操作 |
| `path` | 路径处理 |
| `http`/`https` | HTTP 服务器与客户端 |
| `stream` | 流式数据处理 |
| `events` | 事件驱动 |
| `child_process` | 子进程管理 |
| `crypto` | 加密工具 |

### 流行框架

| 框架 | 说明 | 文档 |
|------|------|------|
| Express.js | 最流行的 Web 框架 | [expressjs.com](https://expressjs.com/) |
| Koa | 下一代 Web 框架 | [koajs.com](https://koajs.com/) |
| Fastify | 高性能 Web 框架 | [fastify.dev](https://fastify.dev/) |
| NestJS | 企业级 Node 框架 | [nestjs.com](https://nestjs.com/) |
| Socket.IO | 实时通信 | [socket.io](https://socket.io/) |

---

## 前端框架

### React

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}
```

- [官方文档](https://react.dev/)
- **Hooks** - useState、useEffect、useContext、useRef、useMemo、useCallback
- **状态管理** - Context API、Zustand、Redux Toolkit、Jotai
- **路由** - React Router
- **服务端组件** - RSC、Next.js App Router

### Vue

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <button @click="count++">Count is {{ count }}</button>
</template>
```

- [官方文档](https://vuejs.org/)
- Composition API vs Options API
- Pinia 状态管理
- Vue Router
- Nuxt.js 框架

---

## 工程化与工具链

| 工具 | 类别 | 说明 |
|------|------|------|
| Vite | 构建工具 | 极速开发服务器与打包 |
| Webpack | 模块打包器 | 功能丰富的打包工具 |
| ESLint | 代码检查 | JS/TS 代码规范检查 |
| Prettier | 代码格式化 | 统一的代码风格 |
| Babel | 转译器 | 将现代 JS 转译为兼容版本 |
| SWC | 转译/打包 | Rust 编写的超快 JS 工具 |

---

## 测试与调试

| 工具 | 类型 | 说明 |
|------|------|------|
| Jest | 测试框架 | 全功能测试框架 |
| Vitest | 测试框架 | Vite 原生测试 |
| Cypress | E2E 测试 | 端到端测试工具 |
| Playwright | E2E 测试 | 微软出品浏览器自动化 |
| Testing Library | 组件测试 | 以用户视角测试 |

---

## 推荐资源

### 书籍
- 《JavaScript 高级程序设计》（红宝书）
- 《你不知道的 JavaScript》系列
- 《JavaScript 忍者秘籍》

### 博主与社区
- [MDN Web Docs](https://developer.mozilla.org/zh-CN/) - 权威文档
- [JavaScript Weekly](https://javascriptweekly.com/) - 周刊
- [Frontend Focus](https://frontendfocus.dev/) - 前端周刊

### GitHub 项目
- [javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) - 算法实现
- [30-Days-Of-JavaScript](https://github.com/Asabeneh/30-Days-Of-JavaScript) - 30 天学习
- [You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS) - 深度解析

---

[← 返回主目录](../../README.md)
