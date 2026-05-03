# JavaScript 面试题

> 常见 JavaScript 面试题与答案解析。

---

## Q1: 解释闭包 (Closure)

**定义**：闭包是函数与其词法作用域的组合，使得函数可以访问外部函数中的变量，即使外部函数已经返回。

```javascript
function createCounter() {
  let count = 0;
  return {
    increment() { return ++count; },
    decrement() { return --count; },
    getCount() { return count; }
  };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount());  // 2
```

**应用场景**：
- 数据私有化（模块模式）
- 函数工厂
- 事件绑定中保存状态
- 防抖/节流

## Q2: 事件循环 (Event Loop)

```javascript
console.log('1');           // 同步

setTimeout(() => {
  console.log('2');         // 宏任务
}, 0);

Promise.resolve().then(() => {
  console.log('3');         // 微任务
});

console.log('4');           // 同步

// 输出顺序：1, 4, 3, 2
```

**执行顺序**：
1. 同步代码（执行栈）
2. 微任务队列（Promise、MutationObserver、queueMicrotask）
3. 宏任务队列（setTimeout、setInterval、I/O）

## Q3: 原型链与继承

```javascript
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() {
  console.log(`${this.name} makes a sound.`);
};

function Dog(name, breed) {
  Animal.call(this, name);  // 调用父构造函数
  this.breed = breed;
}

// 设置原型链
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

// ES6 class 语法
class Cat extends Animal {
  speak() {
    console.log(`${this.name} meows.`);
  }
}
```

## Q4: this 的指向

```javascript
// 1. 默认绑定：全局对象（非严格模式）
function foo() { console.log(this); }
foo(); // window (浏览器) / global (Node)

// 2. 隐式绑定：调用者
const obj = { name: 'obj', foo };
obj.foo(); // obj

// 3. 显式绑定：call/apply/bind
foo.call(obj); // obj

// 4. new 绑定
new foo(); // foo 的实例

// 5. 箭头函数：定义时的外层 this
const arrow = () => console.log(this);
```

## Q5: Promise 和 async/await

```javascript
// Promise
function fetchData(id) {
  return fetch(`/api/data/${id}`)
    .then(res => res.json())
    .catch(err => console.error(err));
}

// async/await
async function fetchDataAsync(id) {
  try {
    const res = await fetch(`/api/data/${id}`);
    return await res.json();
  } catch (err) {
    console.error(err);
  }
}

// Promise 并行
const [user, posts] = await Promise.all([
  fetchUser(id),
  fetchPosts(id)
]);
```

## Q6: 防抖 (Debounce) 和节流 (Throttle)

```javascript
// 防抖：最后执行一次
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// 节流：固定频率执行
function throttle(fn, interval) {
  let lastTime = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```

| | 防抖 | 节流 |
|--|------|------|
| 行为 | 停止触发后执行 | 固定间隔执行 |
| 适用场景 | 搜索框输入、窗口 resize | 滚动、拖拽、点击 |

## Q7: 深拷贝与浅拷贝

```javascript
// 浅拷贝
const shallow = { ...original };
const shallow2 = Object.assign({}, original);

// 深拷贝
const deep = JSON.parse(JSON.stringify(original));
// 注意：丢失函数、undefined、Symbol、循环引用

// 现代深拷贝
const deep2 = structuredClone(original);

// 递归深拷贝（简易版）
function deepClone(obj, map = new WeakMap()) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (map.has(obj)) return map.get(obj);
  
  const clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);
  
  for (const key of Object.keys(obj)) {
    clone[key] = deepClone(obj[key], map);
  }
  return clone;
}
```

## Q8: Map vs Object、Set vs Array

| | Map | Object |
|--|-----|--------|
| 键类型 | 任意类型 | String 或 Symbol |
| 迭代顺序 | 插入顺序 | 整数键排序，其余按插入 |
| 大小 | size 属性 | 手动计算 |
| 性能 | 频繁增删改查更快 | Object 更快 |

| | Set | Array |
|--|-----|-------|
| 唯一性 | 自动去重 | 允许重复 |
| 查找 | has() O(1) | includes() O(n) |
| 增删 | add/delete | push/pop/splice |

---

[← 返回面试宝典](../README.md)
