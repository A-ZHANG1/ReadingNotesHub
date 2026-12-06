# Asynchronous JavaScript

MDN Web Docs · MDN contributors  
原文：[Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)

异步编程最重要的变化，不是把计算变快，而是把“发起操作”和“处理结果”分开。等待网络或计时器时，调用者不必占住执行线程；真正需要结果的那部分代码，在结果可用后继续。

这份笔记覆盖模块首页及四篇教程：异步入门、使用 Promise、实现 Promise API、Worker 入门。没有完成末尾的动画挑战，也不代表读完 MDN 的 JavaScript 课程。链式调用的细节、微任务和 `finally()` 来自文末注明的官方补充资料。

概念主线：

- 同步与异步：等待什么，谁被阻塞。
- 回调与事件：结果通过另一次函数调用交回来。
- Promise：把一次操作的结果变成可传递、可组合的对象。
- `return`、错误传播、`await`：明确后续代码究竟依赖哪一步。
- 并发组合：全部成功、全部结束、任一成功、最先结束是不同要求。
- Promise API 与 Worker：包装结果和搬走计算不是一回事。

下文 `js` 代码块是可独立运行的小例子；顶层 `await` 需要模块环境。网络过程用明确标出的本地替身说明，不把它当作实际网络验证。

## 同步不等于慢，异步也不等于多线程

同步调用的含义是：函数没有返回，调用它的代码就不能继续。几十次加法通常不成问题，但数百万次复杂运算会让浏览器主线程长时间无法处理输入、运行其他脚本或完成相关渲染工作。

异步 API 则可以先返回一个结果凭据。例如 `fetch()` 返回 Promise，HTTP 响应稍后才能到达。底层等待由运行环境负责，不要求 JavaScript 用循环反复检查。

这里要拆开两个问题：

1. **等待外部结果**：使用浏览器已经提供的异步能力。
2. **执行大量自己的计算**：这段计算仍然需要 CPU。加上 `async` 或包进 Promise，都不会自动把它移到其他线程。

```js
// example: async-01
const events = [];
const result = new Promise((resolve) => {
  events.push("开始计算");
  let sum = 0;
  for (let n = 1; n <= 4; n++) sum += n;
  resolve(sum);
  events.push("计算结束");
});
events.push("构造函数返回");
result.then((sum) => events.push(`取得结果:${sum}`));
events.push("同步代码结束");
await result;
console.log(events.join(" | "));
```

输出是：

`开始计算 | 计算结束 | 构造函数返回 | 同步代码结束 | 取得结果:10`

`new Promise()` 接收的执行器（executor）当场执行；异步安排的是 `.then()` 的处理函数，不是执行器里的循环。把循环换成很大的计算，仍然会阻塞当前线程。`resolve()` 也不是 `return`，所以它后面的“计算结束”仍会执行。

## 回调：把“接下来做什么”交给另一段代码

回调函数（callback）是传给另一个函数、由对方调用的函数。这个定义本身没有“异步”的意思。数组的 `map()` 回调通常同步执行；计时器的回调要等后续调度；点击处理函数由未来的事件触发。

下面的小型读取接口约定：第一个参数表示错误，第二个参数表示结果。这是例子自己的约定，不是所有回调 API 都采用的格式。

```js
// example: async-02
const catalog = new Map([["pear", 6]]);
function readPrice(name, callback) {
  setTimeout(() => {
    if (!catalog.has(name)) {
      callback(new Error("没有这个品种"));
      return;
    }
    callback(null, catalog.get(name));
  }, 0);
}

const completed = new Promise((resolve, reject) => {
  const immediate = readPrice("pear", (error, price) => {
    if (error) {
      reject(error);
      return;
    }
    console.log(`三份总价:${price * 3}`);
    resolve();
    return price;
  });
  console.log(`直接返回:${immediate}`);
});
await completed;
```

输出先是 `直接返回:undefined`，再是 `三份总价:18`。

回调里的 `return price` 只返回给调用回调的那段代码，不能跨越时间，把已经返回的 `readPrice()` 重新变成“返回价格”的函数。结果应在回调里使用，或者由包装层交给 Promise。

回调嵌套难读，根本原因不只是缩进。假如“读价格 → 检查库存 → 创建订单”逐步依赖前一步，每一层都要同时表达成功路径和失败路径；错误处理很容易散落、重复或遗漏。Promise 保留“将来调用函数”的机制，但给完成状态和组合规则建立了统一接口。

事件与 Promise 也不能完全互换：点击或进度事件可以发生多次；一个 Promise 只描述一次最终结果，不适合作为无限事件流。

## Promise 保存的是结果状态，不是结果本身已经到手

Promise 有三个状态：

- `pending`：尚未有最终结果。
- `fulfilled`：成功，携带一个值。
- `rejected`：失败，携带一个原因。

后两者合称已落定（settled），状态不能再变回等待，也不能从成功改成失败。拒绝原因可以是任意 JavaScript 值；实践中使用 `Error` 更便于携带消息和堆栈。

`resolved` 与 `fulfilled` 不完全等价。用另一个仍在等待的 Promise 去 `resolve()`，表示已经决定跟随它，但本 Promise 的最终结果可能仍未确定。因此，“已调用 resolve”不一定等于“已经成功取得数据”。

同一个 Promise 可以被多个消费者观察。成功以后再添加 `.then()`，处理函数仍会执行，而且不会同步插进当前调用栈。这与“一旦错过就不再补发”的普通事件不同。

## 链式调用：每个 `then()` 都创建下一步的 Promise

设 `q = p.then(handler)`。`q` 不只是 `p` 的别名，它代表“`p` 成功后，`handler` 这一步的结果”。

| `handler` 的行为 | `q` 如何继续 |
| --- | --- |
| 返回普通值 | 以这个值成功 |
| 没有返回值 | 以 `undefined` 成功 |
| 返回 Promise | 跟随返回对象的最终结果 |
| 抛出异常 | 以这个异常失败 |

这是链能够展开的原因。下面用本地 `Response` 对象模拟接收响应，不发送网络请求：

```js
// example: async-03
function readReceipt(status = 200) {
  return Promise.resolve(
    new Response('{"quantity":3,"unitPrice":8}', { status }),
  );
}

const total = await readReceipt()
  .then((response) => {
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  })
  .then(({ quantity, unitPrice }) => quantity * unitPrice);
console.log(`小计:${total}`);

try {
  await readReceipt(503).then((response) => {
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return response.json();
  });
} catch (error) {
  console.log(error.message);
}
```

输出 `小计:24` 和 `HTTP 503`。第一步收到响应对象，第二步读取并解析正文，第三步才使用业务数据。`response.json()` 自己也返回 Promise，必须让外层链跟随它。

真正的 `fetch()` 在收到 404、503 这样的 HTTP 响应时，通常仍会兑现为 `Response`；网络层成功收到响应，不代表业务请求成功。`response.ok` 检查解决 HTTP 状态问题，`json()` 的拒绝解决正文读取或解析问题，解析后的字段检查又是另一层业务校验。

### 少一个 `return`，少的是依赖关系

```js
// example: async-04
const facts = [];
let finishSave;
const saved = new Promise((resolve) => { finishSave = resolve; });
const startSave = () => saved;

const detached = Promise.resolve().then(() => {
  startSave();
});
const chained = Promise.resolve().then(() => {
  return startSave();
});
chained.then((value) => facts.push(`完整链:${value}`));

facts.push(`脱离链:${await detached}`);
finishSave("保存完成");
await chained;
console.log(facts.join(" | "));
```

输出 `脱离链:undefined | 完整链:保存完成`。

两条路径都调用了 `startSave()`，但第一条在处理函数返回时就结束，保存过程不再属于那条链。后续代码可能过早提示成功；如果独立出来的 Promise 失败，外层 `.catch()` 也捕获不到它。

`x => process(x)` 有隐式返回；`x => { process(x); }` 没有。加花括号后忘记补 `return`，不是格式变化，而是控制流变化。主动后台执行也应有独立错误处理，不能靠“不返回”假装它不会失败。

## 失败传播：捕获既能处理错误，也能改变后续含义

链里的普通成功处理函数会跳过拒绝，直到遇到拒绝处理函数。`catch()` 正常返回则表示已经恢复；再抛出错误才表示继续失败。

```js
// example: async-05
const fallback = await Promise.reject(new Error("报价服务不可用"))
  .catch(() => ({ price: 10, source: "缓存" }));
console.log(`${fallback.source}:${fallback.price}`);

const swallowed = await Promise.reject(new Error("读失败"))
  .catch(() => {});
console.log(`吞掉错误后的值:${swallowed}`);

try {
  await Promise.resolve("原结果")
    .finally(() => { throw new Error("清理失败"); });
} catch (error) {
  console.log(error.message);
}

const preserved = await Promise.resolve(12).finally(() => 99);
console.log(`保留结果:${preserved}`);
```

输出：

```text
缓存:10
吞掉错误后的值:undefined
清理失败
保留结果:12
```

“记录错误然后不返回任何东西”会把失败变成成功的 `undefined`。只有调用者确实能继续时，才应该在这里恢复。否则应重新抛出，或者返回一个明确区分成功与失败的数据结构。

补充资料中的 `finally()` 用于释放资源、关闭加载提示等不依赖结果的动作。它通常保留原来的值或错误，普通返回值会被忽略；但自己抛错或返回拒绝的 Promise，会用新的失败覆盖原结果。清理不是一个天然不会失败的区域。

`p.then(success, failure)` 的 `failure` 处理的是 `p` 的拒绝，不会捕获同一次 `then()` 里 `success` 抛出的异常。要覆盖后者，应在新产生的 Promise 上继续 `.catch()`。

外层同步 `try...catch` 也不会跨时间捕获稍后计时器回调的异常。Promise 能接住的是它所管理的执行器或处理函数中的异常，不是进程里所有未来发生的异常。

## `async` / `await`：让依赖顺序变得可读

`async` 函数总返回 Promise。返回普通值，会成为这个 Promise 的成功值；未捕获的异常，会成为它的拒绝原因。

`await expression` 先计算右侧表达式，再暂停当前异步函数的后续执行。成功时取得值，失败时在这里抛出原因；暂停的是这个函数，不是整个浏览器。异步函数开始到第一个暂停点之前的代码，仍然同步运行。

```js
// example: async-06
const trace = [];

async function calculate() {
  trace.push("函数开始");
  const amount = await Promise.resolve(7);
  trace.push("函数恢复");
  return amount * 2;
}

const pending = calculate();
trace.push(`调用者拿到Promise:${pending instanceof Promise}`);
const answer = await pending;
trace.push(`最终值:${answer}`);
console.log(trace.join(" | "));

async function catchHere() {
  try {
    return await Promise.reject(new Error("需要在这里处理"));
  } catch (error) {
    return `已处理:${error.message}`;
  }
}
console.log(await catchHere());
```

第一行输出：

`函数开始 | 调用者拿到Promise:true | 函数恢复 | 最终值:14`

第二个函数说明一个容易忽略的区别：`return promise` 可以把结果交给调用者，但若要用当前函数的 `try...catch` 捕获那个 Promise 稍后的拒绝，就需要在 `try` 里面 `await`。同样，在 `try...finally` 中直接返回一个未完成的 Promise，会立即进入 `finally`；`return await` 才能让清理等到该异步操作结束。

`await` 非 Promise 的值也会形成恢复执行的异步边界；它不是“只有网络慢时才暂停”。连续 `await loadA(); await loadB();` 会让第二次调用等到第一次完成才发生。是否需要这样做，应由数据依赖决定，而不是由代码看起来顺眼决定。

## 补充：执行顺序要分清同步代码、微任务和普通任务

根据 MDN《Using promises》的 Timing 部分：

- 当前 JavaScript 调用栈先执行到结束。
- Promise 反应函数排入微任务（microtask）；`await` 后面的恢复也使用 Promise 的调度机制。
- 计时器回调属于后续任务（task）。零毫秒是允许尽早调度，不是马上打断当前代码。

```js
// example: async-07
const order = [];
const timerDone = new Promise((resolve) => {
  setTimeout(() => {
    order.push("计时器");
    resolve();
  }, 0);
});

Promise.resolve().then(() => {
  order.push("Promise回调");
  queueMicrotask(() => order.push("回调中新加的微任务"));
});

async function observe() {
  order.push("await之前");
  await 0;
  order.push("await之后");
}
const observed = observe();
order.push("同步末尾");
await Promise.all([timerDone, observed]);
console.log(order.join(" | "));
```

输出：

`await之前 | 同步末尾 | Promise回调 | await之后 | 回调中新加的微任务 | 计时器`

关键不在背顺序，而在识别入队时机。第一个 Promise 回调先入队，`await` 的恢复随后入队；前者执行时新增的微任务排在已有恢复任务之后。当前微任务检查点会继续处理新增微任务，因此不断追加微任务也可能推迟其他任务。`await Promise.resolve()` 不是保证浏览器马上绘制的“刷新按钮”。

这个例子不推断不同网络请求的完成先后，也不把 Node 的所有事件循环阶段等同于浏览器。

## 组合：先决定要等什么，再选方法

教程重点介绍 `all()` 和 `any()`；`allSettled()`、`race()` 是《Using promises》的补充。

| 方法 | 成功条件 | 失败条件 | 适用含义 |
| --- | --- | --- | --- |
| `Promise.all()` | 所有输入成功 | 任一输入拒绝 | 拼成一个完整结果 |
| `Promise.allSettled()` | 所有输入都结束后给出状态记录 | 输入中的拒绝不会让组合拒绝 | 每项都要有交代 |
| `Promise.any()` | 任一输入成功 | 全部拒绝，给出 `AggregateError` | 有一个可用来源就行 |
| `Promise.race()` | 最先落定的输入成功 | 最先落定的输入失败 | 只关心第一个结果或错误 |

这些方法组合的是传入的结果对象，不是线程池，也不会自动限制并发数量。`loadA()`、`loadB()` 在求值时就可能启动操作；并不是 `all()` 神奇地启动了它们。`Promise.all([loadA, loadB])` 传入函数本身，则不会调用这些函数。

```js
// example: async-08
let completeA;
let completeB;
const a = new Promise((resolve) => { completeA = resolve; });
const b = new Promise((resolve) => { completeB = resolve; });
const both = Promise.all([a, b]);
completeB("B");
completeA("A");
console.log((await both).join(","));

const bad = Promise.reject(new Error("站点离线"));
const good = Promise.resolve("备用站点");
const settled = await Promise.allSettled([bad, good]);
console.log(settled.map((item) => item.status).join(","));
console.log(await Promise.any([bad, good]));
try {
  await Promise.race([bad, good]);
} catch (error) {
  console.log(`最先落定:${error.message}`);
}
try {
  await Promise.any([Promise.reject("甲"), Promise.reject("乙")]);
} catch (error) {
  console.log(`${error.name}:${error.errors.join(",")}`);
}
```

输出依次是 `A,B`、`rejected,fulfilled`、`备用站点`、`最先落定:站点离线`、`AggregateError:甲,乙`。

第一段让 B 先完成，结果数组仍按输入顺序排列。后半段故意使用已经落定的 Promise：处理函数按注册顺序排队，所以 `race()` 在这里先看到失败；这不是对真实网络速度的预测。

边界也有含义：空输入的 `all()` 和 `allSettled()` 成功得到空数组；`any()` 拒绝为 `AggregateError`；`race()` 永远等待。组合里的某项失败，不会自动取消其他已经开始的操作。超时竞争“赢了”，也不代表底层请求停止；取消需要相应 API 支持，例如另一篇笔记的 `AbortController`。

## 自己实现 Promise API：只在边界包装一次

MDN 的实现教程从计时器这种旧式回调 API 出发。重点不是“每个函数都写 `new Promise`”，而是在没有 Promise 的边界建立一次适配，后续都用正常的链或 `await` 组合。

下面把“稍后解析一个数字”包装为 Promise。与同步执行器中的异常不同，计时器回调运行时执行器早已结束，所以回调内部的解析失败必须显式转成拒绝。

```js
// example: async-09
function parseNumberLater(text) {
  return new Promise((resolve, reject) => {
    if (typeof text !== "string") {
      reject(new TypeError("输入必须是字符串"));
      return;
    }
    setTimeout(() => {
      try {
        const value = Number(text);
        if (text.trim() === "" || !Number.isFinite(value)) {
          throw new Error("不是有限数字");
        }
        resolve(value);
      } catch (error) {
        reject(error);
      }
    }, 0);
  });
}

console.log(await parseNumberLater(" 12.5 "));
for (const input of [" ", "twelve", 12]) {
  try {
    await parseNumberLater(input);
  } catch (error) {
    console.log(error.message);
  }
}
```

输出 `12.5`、两次 `不是有限数字`、`输入必须是字符串`。

这里的 `reject(...); return;` 既给出失败结果，也阻止继续启动计时器。只调用 `reject()` 不会停止函数，更不会撤回已经开始的外部操作。

已经返回 Promise 的 API 通常不需要再套一层构造器。多包一层会增加忘记转发拒绝、忘记返回结果的机会。执行器也不宜写成 `async`：构造器不使用执行器返回的 Promise，那条异步失败路径可能与外层脱节。

## Worker：将计算移出主线程，而不是仅推迟计算

Worker 入门教程补上了开头留下的问题：网络等待可以用异步 API，大量自定义计算怎么办？

专用 Worker（dedicated worker）有独立的执行环境。主线程通过 `postMessage()` 发送数据，Worker 的 `message` 处理函数计算，再发消息返回。Worker 不能直接操作页面 DOM，也不能直接读取主线程局部变量。

一个原创的数据流例子：页面要统计 `[4, 4, 7]` 的频数。

```text
主线程：发送 { id: 31, values: [4, 4, 7] }
Worker：建立计数，得到 [[4, 2], [7, 1]]
Worker：返回 { id: 31, counts: [[4, 2], [7, 1]] }
主线程：收到 message 后更新页面
```

`id` 用来对应请求与结果；发送后立即读某个“结果变量”，仍然拿不到尚未到达的消息。把计算移走解决主线程被占用的问题，Promise 若用来包装消息，只解决调用接口的组合问题。两者可以一起使用，但不是同一层能力。

小数组没必要专门启动 Worker；启动、通信和传输数据都有成本。教程另外区分了可被多个脚本共享的 shared worker，以及偏向网络代理、缓存和离线能力的 service worker。这不是把所有后台工作都叫作 service worker 的理由。

## 留下的理解

异步程序仍然有严格的顺序，只是顺序不再等于文件从上到下。真正需要保留下来的，是“哪个结果依赖哪个结果”“错误归哪一层处理”“某个操作结束后谁继续”。`return` 连上依赖，`await` 展开依赖，组合方法合并依赖，Worker 改变计算发生的位置。

### 来源与范围

- 主来源：[模块首页](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)、[Introducing asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Introducing)、[How to use promises](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Promises)、[How to implement a promise-based API](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Implementing_a_promise-based_API)、[Introducing workers](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Introducing_workers)。
- 官方补充：[Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)、[Promise.prototype.finally()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/finally)。
- 示例为原创说明，不是原文案例的翻译。未运行浏览器 Worker、DOM 交互、真实 HTTP 请求或动画挑战；不据此作浏览器兼容性结论。
