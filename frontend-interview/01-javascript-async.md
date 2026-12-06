# JavaScript 异步：把“何时完成”与“谁有权更新界面”分开

> 本章是依据 MDN 公开资料编写的原创学习笔记，不是逐段翻译。资料查阅日期：2026-12-06。示例只使用虚构任务列表；不请求真实业务服务。

## 一、先长树干：异步究竟在解决什么问题？

用户在搜索框里输入 `plan`，浏览器开始查询任务；查询还没结束，用户又输入 `planner`。我们希望同时做到三件事：

1. 等待网络期间，输入框、滚动和其他交互仍然可用。
2. 正常结果、网络失败、解析失败各有明确去向。
3. 即使 `plan` 比 `planner` 更晚返回，界面也不能倒退到旧查询。

**一句话树干：异步程序把一次操作拆成现在发起、以后续接的多个阶段，并管理阶段之间的结果、失败和有效性。**

这不是“把所有代码放到后台”。等待网络通常可以交给宿主环境，但恢复执行的数据处理仍可能占用当前 JavaScript 执行线程；而旧结果能否显示，是应用自己的规则，不由 Promise 自动判断。

### 先备概念

- **函数与返回值**：函数返回 Promise，并不等于返回 Promise 将来保存的数据。
- **闭包**：后续回调仍能读取创建它时可访问的变量；捕获共享变量不等于复制变量当时的值。
- **异常**：同步 `throw` 沿当前调用栈传播；异步失败通常沿 Promise 链传播，两条路径不能混为一谈。
- **宿主环境**：浏览器提供 DOM、计时器、网络等能力；Node.js 是另一种宿主。Promise 属于语言机制，`fetch` 和 `AbortController` 是由宿主提供的 API。
- **状态**：界面的 `loading`、结果和错误提示也是共享状态；防止旧结果覆盖时，不能只保护结果数组。

### 本章语义树

```text
树干：把发起与续接分开，同时保住结果、失败和有效性
├─ A. 调度：续接什么时候获得执行机会？
│  ├─ 调用栈与同步代码
│  ├─ 任务、微任务与事件循环
│  └─ 等待 I/O 不等于并行计算
├─ B. 结果：多个阶段怎样连接？
│  ├─ 回调：把续接函数交给别人
│  ├─ Promise：把未来结果交给调用方组合
│  └─ async/await：用顺序写法表达 Promise 依赖
├─ C. 失败：谁接住错误，谁决定恢复？
│  ├─ rejection 与异常传播
│  ├─ HTTP 错误、解析错误、业务错误
│  └─ 并发组合与未处理拒绝
└─ D. 生命周期：结果完成后还应当使用吗？
   ├─ AbortController：通知支持取消的操作停止
   ├─ 代次标识：拒绝过期结果更新状态
   └─ 清理：计时器、监听器、组件离开后的写入
```

A 支撑“什么时候继续”，B 支撑“拿什么继续”，C 支撑“不能继续怎么办”，D 支撑“完成了是否仍应继续”。因此取消不是 Promise 语法旁边的孤立技巧，而是同一条异步生命周期的末端控制。

## 二、指定资料一：MDN Asynchronous JavaScript

原始入口：[Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)。

这是课程入口，而不是一篇包含所有细节的文章。它给出的学习路线是理解异步需求、消费 Promise、包装 Promise API，再了解 worker。本章实际继续读取了前三篇教程，并补充 Promise 使用指南、执行模型与微任务指南；没有声称完成整个课程，也没有运行课程的动画挑战。

### 2.1 回调不是异步的同义词

回调只是作为参数传递、由另一个函数调用的函数。数组 `map` 的回调通常就在当前调用过程中同步执行；计时器回调则在之后执行。决定时机的是 API 契约，不是“传了一个函数”这件事。

回调模式的真正困难在于，调用方必须依赖提供方正确遵守契约：何时调用、调用几次、如何通知失败、能否取消。多阶段依赖一旦嵌套，错误出口和清理责任容易分散。

下面的例子把虚构任务读取包装成“错误优先回调”：第一个参数是错误，第二个参数才是数据。这是一种约定，不是 JavaScript 自动提供的保证。

**示例 A：回调与异步错误边界。可独立运行。**

```js
// example:A
function readTaskLater(id, callback) {
  setTimeout(() => {
    let task;
    try {
      if (!Number.isInteger(id) || id <= 0) {
        throw new TypeError("任务编号必须是正整数");
      }
      task = { id, title: `任务 ${id}` };
    } catch (error) {
      callback(error);
      return;
    }
    callback(null, task);
  }, 0);
}

const events = [];
readTaskLater(-2, (error) => {
  events.push(error instanceof TypeError ? "参数错误" : "意外成功");
  const expected = '["调用已返回","参数错误"]';
  if (JSON.stringify(events) !== expected) throw new Error("顺序不符");
  console.log(events);
});
events.push("调用已返回");
```

输入 `-2`，调用先返回，后来计时器验证失败并调用错误回调。注意 `try` 只围住提供方的工作，没有把消费者回调也包进去：否则消费者回调自己抛错时，提供方可能错误地再调用一次 `callback(error)`。

**反例**：只在 `readTaskLater(...)` 外包一层同步 `try/catch`，不能捕获未来计时器里的任意 `throw`，因为计时器执行时，外层调用栈已经结束。也不能以为在 Promise executor 中创建了计时器，就自动捕获了计时器回调内的异常；需要在那个回调中显式 `try/catch` 后 `reject`。

### 2.2 Promise 是结果协议，不是后台线程

Promise 有三种状态：`pending`、`fulfilled`、`rejected`。后两者合称 `settled`，表示结果已经确定。状态一旦确定，后续 `resolve/reject` 不能再修改它；但重复调用之前的其他副作用不会因此被撤销。

`resolved` 不宜简单翻译成“成功”：若 `resolve(另一个仍在等待的 Promise)`，当前 Promise 会跟随它，可能仍然 pending，最终也可能 rejected。面试里把 resolved 与 fulfilled 区分清楚，比只背三个英文词更有用。

`new Promise(executor)` 会立刻调用 executor。它并不会把 executor 里的循环转移到工作线程。Promise 主要规范**结果交付和续接**：

- `.then()` 返回一个新的 Promise，不是原 Promise。
- 处理器返回普通值，后继 Promise 用该值兑现。
- 返回 Promise 或 thenable，后继会采用其结果，而不是把它原样当成普通数据。
- 处理器抛出异常，后继变为拒绝。
- 没有对应处理器时，原来的成功值或拒绝原因向后传播。
- 即使原 Promise 已经兑现，`.then()` 处理器也不会在注册它的那一行同步执行。

最常见的链路错误是漏掉 `return`。例如，在处理器中调用 `response.json()` 却不返回它，外层链会继续，下一步得到 `undefined`；JSON 解析失败也可能脱离原有错误边界。**发起了异步操作，不等于把它纳入了当前操作。**

### 2.3 事件循环：为什么“写在前面”不等于“先执行”？

先使用一个够用但不冒充完整规范的浏览器模型：

1. 执行当前同步代码，形成并清空调用栈。
2. 在微任务检查点，处理已经排入的微任务；这些微任务新增的微任务也会继续被处理。
3. 浏览器在合适时机获得更新渲染的机会，再执行后续任务。

计时器回调通常作为任务执行；Promise 反应和 `await` 的续接使用微任务机制。不同任务来源并不是一个可任意推断全局先后次序的简单队列，渲染也不是“每处理完一个任务就必定发生一次”。这里只推断有明确排队关系的顺序。

**示例 B：同步 executor、微任务与计时器。可独立运行。**

```js
// example:B
const order = [];
order.push("发起");

const ready = new Promise((resolve) => {
  order.push("执行器");
  resolve(2);
});

setTimeout(() => {
  order.push("计时器");
  const expected = ["发起", "执行器", "同步结束", "结果 2", "微任务", "后继"];
  if (JSON.stringify(order.slice(0, -1)) !== JSON.stringify(expected)) {
    throw new Error(`顺序不符：${order}`);
  }
  console.log(order.join(" → "));
}, 0);

ready.then((count) => {
  order.push(`结果 ${count}`);
}).then(() => order.push("后继"));

queueMicrotask(() => order.push("微任务"));
order.push("同步结束");
```

预期：`发起 → 执行器 → 同步结束 → 结果 2 → 微任务 → 后继 → 计时器`。

关键推导不是“Promise 总在 queueMicrotask 前面”。第一个 `.then` 和显式微任务按注册时机排入；后继 `.then` 需要前一个处理器完成后才能继续排入，因此排在已经等待的显式微任务后面。将两处注册顺序对调，输出也会改变。

`setTimeout(fn, 0)` 的意思不是“零毫秒后精准运行”，而是计时条件满足后等待调度；主线程繁忙、计时器限制和宿主调度都可能使它更晚。递归不断增加微任务也可能饿死后续任务。把大循环每次 `await Promise.resolve()`，仍可能让微任务队列持续不空，并不保证用户能看到中间帧。

**计算与等待的分界**：网络等待期间可以让出执行机会；主线程上的大规模排序、解析后的数据变换，仍可能阻塞交互。需要时应分批让出任务执行机会，或把适合的纯计算交给 worker。worker 有通信、数据传输和生命周期成本，不能直接操作页面 DOM，也不是为了每次小查询都创建一个。

### 2.4 async/await：让依赖关系更清楚，不改变线程归属

`async` 函数总返回 Promise。遇到 `await` 时，先求值右侧表达式，再暂停当前函数后续部分；调用方可以继续工作。被等待的 Promise 兑现后恢复并取得值，拒绝后在 `await` 位置表现为抛出异常。

这里有两个重要边界：

- `await expensiveSyncFunction()` 仍会先同步执行耗时函数，不能让这段计算变得不阻塞。
- 即使 `await` 的是普通值或已兑现 Promise，后面的代码仍需异步续接；不能假定中间共享状态不会变化。

连续写 `await first(); await second();`，其中第二次调用在第一次完成后才发生。若两项互不依赖，可以先发起并组合等待；但“并发”指等待区间重叠，不保证 JavaScript 计算在多个核心上同时执行。

### 2.5 拒绝不是一句 catch 就解决了

错误处理首先要决定语义：失败要继续传播，还是在这里恢复？

**示例 C：恢复、继续传播与 finally 的边界。可独立运行。**

```js
// example:C
(async () => {
  const recovered = await Promise.reject(new Error("搜索暂不可用"))
    .catch(() => ["本地草稿"]);
  if (recovered[0] !== "本地草稿") throw new Error("恢复失败");

  const steps = [];
  const result = await Promise.resolve(3)
    .then(() => { throw new Error("变换失败"); })
    .catch((error) => {
      steps.push(error.message);
      throw error;
    })
    .finally(() => { steps.push("释放资源"); })
    .catch(() => "显示错误");
  if (result !== "显示错误" || steps.join("|") !== "变换失败|释放资源") {
    throw new Error("错误传播不符");
  }

  const replaced = await Promise.resolve("原结果")
    .finally(() => { throw new Error("清理失败"); })
    .catch((error) => error.message);
  if (replaced !== "清理失败") throw new Error("finally 语义不符");
  console.log("C：恢复、再抛出、清理覆盖，共 3 项通过");
})().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

此示例的最外层失败处理使用 Node.js 的 `process.exitCode`，让自动检查失败时返回非零退出码。浏览器中可改为自己的顶层错误展示；不要因此认为 Promise 依赖 Node.js。

第一个 `catch` 返回备用值，所以链已经恢复成功。若产品没有允许降级到本地草稿，悄悄返回 `[]` 会把故障伪装成“搜索没有结果”。第二个 `catch` 再抛出，表示记录后仍交由上层处理。`finally` 通常保留上游结果，但其自身抛错或返回拒绝 Promise，会替换最终结果；因此清理代码不能随意抛错。

还有几类容易遗漏的边界：

- `p.then(onSuccess, onFailure)` 中的 `onFailure` 处理的是 `p` 的拒绝，不会捕获同一次 `then` 中 `onSuccess` 自己抛出的错误；在其返回的 Promise 后接 `catch` 才能覆盖。
- `try { startAsync(); } catch { ... }` 没有等待返回的 Promise，不能接住其将来的拒绝。使用 `await` 或显式返回/连接该 Promise。
- `void startAsync()` 只表达“不使用返回值”，不会自动处理拒绝。后台任务仍要有明确失败出口。
- `items.forEach(async item => ...)` 不会收集和等待回调返回的 Promise。需要串行就用 `for...of` 配合 `await`，需要并发就用 `map` 形成 Promise 数组再组合。
- 全局 `unhandledrejection` 适合兜底观测，不是业务错误处理方案；Node.js 的事件名称和退出行为还受运行配置影响，不能照搬浏览器策略。
- 在 `try/finally` 中 `return somePromise`，`finally` 可能在该 Promise 完成前执行。若资源必须保留到异步操作结束，应考虑 `return await somePromise`，让本层确实等待。并非所有 `return await` 都是多余的。

### 2.6 网络读取至少有三层成功

`fetch()` 返回 `Response`，说明已经有可处理的响应；不代表 HTTP 状态可接受，也不代表响应体已经读完。

对于任务列表，可以依次检查：

1. **传输/API 层**：请求本身是否拒绝，如网络异常或取消。
2. **HTTP 层**：`response.ok` 是否为真；404、500 通常不会直接使 fetch Promise 拒绝。
3. **内容层**：`response.json()` 能否解析，解析后的对象是否符合列表约定。

**示例 D：把业务读取与传输解耦。可独立在现代 Node.js 运行，不发网络请求。**

```js
// example:D
async function readTasks(url, { signal, fetchImpl = fetch } = {}) {
  const response = await fetchImpl(url, { signal });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  const data = await response.json();
  if (!Array.isArray(data) || data.some((task) =>
    task === null || typeof task !== "object" ||
    !Number.isInteger(task.id) || typeof task.title !== "string"
  )) {
    throw new TypeError("任务列表格式错误");
  }
  return data;
}

(async () => {
  const assert = require("node:assert/strict");
  const transport = (body, status = 200) => async () =>
    new Response(body, { status });

  const rows = await readTasks("/tasks", {
    fetchImpl: transport('[{"id":7,"title":"整理周计划"}]'),
  });
  assert.equal(rows[0].title, "整理周计划");
  await assert.rejects(readTasks("/tasks", {
    fetchImpl: transport("not-found", 404),
  }), /HTTP 404/);
  await assert.rejects(readTasks("/tasks", {
    fetchImpl: transport("{"),
  }), SyntaxError);
  await assert.rejects(readTasks("/tasks", {
    fetchImpl: transport('[{"id":"7","title":"整理周计划"}]'),
  }), /格式错误/);
  console.log("D：正常、HTTP、JSON、结构，共 4 项通过");
})().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

这里 `/tasks` 只是传给内存替身的标识，不需要服务器。真实浏览器可用同源相对地址；Node.js 真实 fetch 通常需要完整 URL。这个小校验器只声明 `id` 是整数、`title` 是字符串，没有证明权限正确、编号唯一或业务数据完整，不应冒充完整服务契约。

### 2.7 并发组合：先选失败语义，再选 API

| API | 完成条件 | 适合的任务列表场景 | 重要边界 |
| --- | --- | --- | --- |
| `Promise.all` | 全部兑现；任一个拒绝时组合拒绝 | 列表与必需权限信息都齐了才能展示 | 结果按输入顺序，不按完成顺序；失败不会取消其余操作 |
| `Promise.allSettled` | 全部已确定结果 | 多个独立卡片，各自显示成功或失败 | 需要逐项检查 `status`，不能把 rejected 当正常数据 |
| `Promise.any` | 首个兑现；全部拒绝则拒绝 | 多个等价只读数据源，任一成功即可 | HTTP 500 若未转成拒绝，仍可能成为“成功者” |
| `Promise.race` | 首个确定结果，无论成功失败 | 竞争一个结果或截止信号 | 输掉的操作仍可能继续；不是取消工具 |

`Promise.all` 不是任务启动器：通常是执行 `loadList()` 等函数时启动工作，组合器接收这些调用产生的 Promise。把函数本身放进 `Promise.all([loadList, loadMeta])`，不会自动调用它们。

独立请求也不等于应无限并发。一次加载五十个详情时，要考虑连接数、服务限流、失败重试和内存压力；小规模可直接组合，规模上来再引入明确的并发上限。空输入也有区别：`all([])` 和 `allSettled([])` 可以成功得到空数组，`any([])` 拒绝，`race([])` 会一直 pending。业务上先定义“零项工作”是什么状态，比死记行为更实用。

## 三、指定资料二：MDN AbortController

原始资料：[AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)。配套详解：[AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)。

Controller 是发出取消请求的一端，Signal 是交给消费者观察的一端。将 signal 而不是 controller 交给底层 API，能减少底层意外取消同一生命周期其他工作的权限。

### 3.1 取消、过期与回滚是三回事

| 概念 | 回答的问题 | 机制 | 不能保证什么 |
| --- | --- | --- | --- |
| 取消操作 | 能否少做已经不需要的工作？ | `abort()` 通知支持 signal 的消费者 | 不能强制中止任意 JavaScript 或不支持 signal 的库 |
| 逻辑过期 | 这个结果还有资格更新当前界面吗？ | 比较请求代次、当前实体或生命周期标识 | 不一定节省网络或 CPU |
| 服务端回滚 | 已写入的数据能否恢复？ | 服务端事务、补偿、幂等或专门撤销接口 | 不是取消浏览器 fetch 就能做到的 |

`abort()` 不接收理由时通常采用名为 `AbortError` 的 DOMException；也可以传自定义 `reason`，因此不能假设所有取消原因都是 `Error`，更不能只用一条 `error.name === "AbortError"` 适配所有约定。

同一个 signal 可以同时控制一组操作，但一旦 aborted 就不能“复活”。新一轮请求通常建立新的 controller。取消 fetch 也可能影响尚未读取完成的响应体；已经拿到 `Response` 不意味着之后的 `json()` 一定成功。

最重要的反例：旧请求可能已完成下载，正在执行另一个不支持 signal 的变换；或者测试替身/第三方库根本忽略 signal。即使调用了 `abort()`，旧逻辑仍可能走到写入界面那一步。**取消用于尽量停止工作；代次校验才是保护最新界面状态的明确规则。**

对于修改任务状态、提交订单等写操作，更不能直接套“后发请求胜出”。请求可能已经被服务端执行，客户端取消只是不再等待或接收结果。此类场景需要服务端版本检查、幂等键、串行化或冲突处理。

### 3.2 写一个可取消的小型异步 API

下面的等待函数模拟“稍后刷新任务列表前的短等待”。它既要处理调用前已经取消，也要处理等待中取消；结束后不能继续保留计时器和监听器。

**示例 E：定义 `waitForRefresh`。与后面的测试合并运行。**

```js
// example:E
function waitForRefresh(ms, { signal } = {}) {
  return new Promise((resolve, reject) => {
    if (!Number.isFinite(ms) || ms < 0 || ms > 2_147_483_647) {
      reject(new RangeError("等待时间超出支持范围"));
      return;
    }
    if (signal?.aborted) {
      reject(signal.reason);
      return;
    }

    let timer;
    const cleanup = () => {
      clearTimeout(timer);
      signal?.removeEventListener("abort", onAbort);
    };
    const onAbort = () => {
      cleanup();
      reject(signal.reason);
    };

    timer = setTimeout(() => {
      cleanup();
      resolve("可以刷新");
    }, ms);
    signal?.addEventListener("abort", onAbort, { once: true });
  });
}
```

输入必须是有限的非负数，并限制在常见计时器可表达范围内；这不是精确定时承诺。`signal` 约定为原生 AbortSignal 或省略，不尝试兼容任意伪造对象。

逐步推演：

1. 参数不合法，拒绝且不创建计时器。
2. signal 已取消，直接使用 `reason` 拒绝；不能只注册监听器等待已经发生过的事件。
3. 否则创建计时器并注册取消监听器。
4. 正常结束移除监听器；取消时清掉计时器并移除监听器。
5. 无论哪条路径先发生，结果一旦确定就不再改写。

为什么 `{ once: true }` 仍不足够？它只在 abort 事件真正触发后移除监听器。正常成功但永不取消时，长期存活的 signal 仍可能保留闭包。清理责任属于添加监听器的一方，不能寄希望于 fetch 替你清理自定义监听器。

“检查 aborted”和“注册监听器”之间这里没有 `await`，使用原生 signal 时，同一执行线程上的另一个异步任务不能插入这段同步代码。若中间改成等待操作，就需要重新思考竞态，而不是机械照抄这一顺序。

### 3.3 最新请求胜出：把状态的写权限绑定到代次

需求不是“最后返回的请求胜出”，而是**最后被接受的查询意图胜出**。若最新查询失败，应显示它的错误，而不是让更旧的成功结果偷偷覆盖它。

一次搜索至少有这些写入点：

- 开始时清除旧错误并打开 loading；
- 成功时替换结果；
- 失败时展示错误；
- 结束时关闭 loading；
- 清空搜索框或离开页面时，使所有在途结果失效。

只保护成功分支是不完整的：旧请求的 `catch` 可以覆盖新结果的提示，旧请求的 `finally` 可以提前关掉新请求的 loading。

**示例 F：与 UI 框架无关的最小搜索模型。**

```js
// example:F
function createLatestSearch(load) {
  let generation = 0;
  let current = null;
  let disposed = false;
  let state = { query: "", items: [], error: null, loading: false };

  return {
    snapshot() {
      return { ...state, items: [...state.items] };
    },

    async search(input) {
      if (disposed) throw new Error("搜索模型已释放");
      if (typeof input !== "string") throw new TypeError("查询必须是字符串");

      const query = input.trim();
      const mine = ++generation;
      current?.abort();
      current = null;
      state = { query, items: [], error: null, loading: false };
      if (query === "") return "empty";

      const controller = new AbortController();
      current = controller;
      state.loading = true;
      const isCurrent = () => !disposed && mine === generation;

      try {
        const items = await load(query, { signal: controller.signal });
        if (!isCurrent()) return "obsolete";
        if (!Array.isArray(items)) throw new TypeError("搜索结果必须是数组");
        state.items = [...items];
        return "applied";
      } catch (error) {
        if (!isCurrent()) return "obsolete";
        state.error = error instanceof Error ? error.message : String(error);
        return "failed";
      } finally {
        if (isCurrent()) {
          state.loading = false;
          current = null;
        }
      }
    },

    dispose() {
      if (disposed) return;
      disposed = true;
      generation += 1;
      current?.abort();
      current = null;
      state.loading = false;
    },
  };
}
```

这里的 state 是教学用数据状态，没有 DOM 或框架渲染。`load` 契约是返回数组或兑现为数组的 Promise，可以同步抛错；它不应同步重入本模型的 `search/dispose`。`snapshot()` 只复制外层对象和数组，不深拷贝数组元素；示例测试使用字符串，若产品返回可变对象，需要额外明确不可变性约定。

一个时间线足以解释机制：

| 时刻 | 操作 | 代次 | 允许的写入 |
| --- | --- | --- | --- |
| t0 | 搜索 `plan` | 1 | 第 1 代打开自己的 loading |
| t1 | 搜索 `planner` | 2 | 第 1 代被取消；第 2 代成为当前 |
| t2 | `plan` 忽略取消并返回 | 旧结果为 1，当前为 2 | 不准写结果、错误或 loading |
| t3 | `planner` 返回 | 2 | 写新结果，关闭当前 loading |

若 t2、t3 对调，规则也成立。关键不是猜延迟，而是在每次异步续接后检查“我还是当前所有者吗”。

`finally` 里的局部资源清理与 UI 写入要分开思考。某次请求自己的计时器/监听器，不论是否过期都应清理；但共享的 `loading` 只允许当前请求关闭。本例底层资源由 `load` 负责，模型只管理 controller 与共享状态。

清空输入也增加代次，所以“旧结果稍后把清空的列表填回来”被禁止。`dispose()` 同样让所有后续续接失效，并同步关闭 loading；它重复调用安全，但不会尝试强杀忽略取消且永不完成的底层 Promise。

### 3.4 为什么保留两道防线，而不是二选一？

只用代次：能够保护界面正确性，但旧网络请求、下载或等待仍会继续消耗资源。只用 abort：对配合取消的网络请求很有效，却无法证明所有后续业务步骤都被停止。组合它们的增加成本很小，而且各有清晰责任。

这也解释了防抖的边界。防抖是减少用户连续输入时的发起频率，不解决已发出请求的乱序。若产品要求“文本一变化，旧结果立即失效”，必须在输入变化时就更新有效性，而不是等防抖计时器触发网络请求后才换代；否则防抖等待窗口仍可能显示旧查询的结果。

超时也分两层。用 `Promise.race` 和一个计时 Promise，只让上层更早得到截止结果，不会停止底层网络。`AbortSignal.timeout()` 可以给支持 signal 的 API 发送取消；`AbortSignal.any()` 可以组合多个取消源。它们的兼容性应单独核查，不能从 AbortController 的兼容性直接推出。需要区分用户取消、超时、离开页面和新查询替代时，最好设计明确的原因/操作元数据，不要依赖一条统一错误字符串猜测。

## 四、可执行验证：故意让旧请求不听取消

“点几次页面没出错”很难证明竞态消失。下面使用可手动兑现的 Promise，主动指定完成顺序；底层故意忽略 signal，以验证代次校验，而不是偶然验证网络层取消成功。

**示例 G：Node.js 内置测试，无第三方依赖。先放入 E、F 定义，再接本段运行。**

```js
// example:G
const assert = require("node:assert/strict");
const { test } = require("node:test");
const { getEventListeners } = require("node:events");

function deferred() {
  let resolve;
  let reject;
  const promise = new Promise((yes, no) => { resolve = yes; reject = no; });
  return { promise, resolve, reject };
}

function fixture() {
  const jobs = [];
  const model = createLatestSearch((query, { signal }) => {
    const job = { query, signal, ...deferred() };
    jobs.push(job);
    return job.promise;
  });
  return { model, jobs };
}

test("等待正常结束后移除监听器", async () => {
  const controller = new AbortController();
  const pending = waitForRefresh(0, { signal: controller.signal });
  assert.equal(getEventListeners(controller.signal, "abort").length, 1);
  assert.equal(await pending, "可以刷新");
  assert.equal(getEventListeners(controller.signal, "abort").length, 0);
});

test("调用前取消，原样传递自定义原因且不挂监听器", async () => {
  const controller = new AbortController();
  const reason = { kind: "new-query" };
  controller.abort(reason);
  await assert.rejects(waitForRefresh(5, { signal: controller.signal }),
    (error) => error === reason);
  assert.equal(getEventListeners(controller.signal, "abort").length, 0);
});

test("等待中取消会拒绝并移除监听器", async () => {
  const controller = new AbortController();
  const pending = waitForRefresh(100, { signal: controller.signal });
  const rejection = assert.rejects(pending, { name: "AbortError" });
  controller.abort();
  await rejection;
  assert.equal(getEventListeners(controller.signal, "abort").length, 0);
});

test("非法等待时间不能被悄悄转换成计时器", async () => {
  for (const ms of [-1, NaN, Infinity, "5", 2_147_483_648]) {
    await assert.rejects(waitForRefresh(ms), RangeError);
  }
});

test("新请求先完成，旧成功不能覆盖", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  const recent = model.search("planner");
  assert.equal(jobs[0].signal.aborted, true);
  jobs[1].resolve(["planner"]);
  assert.equal(await recent, "applied");
  jobs[0].resolve(["plan"]);
  assert.equal(await old, "obsolete");
  assert.deepEqual(model.snapshot().items, ["planner"]);
});

test("旧请求先完成，不能提前关掉新请求 loading", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  const recent = model.search("planner");
  jobs[0].resolve(["旧结果"]);
  await old;
  assert.equal(model.snapshot().loading, true);
  jobs[1].resolve(["新结果"]);
  await recent;
  assert.equal(model.snapshot().loading, false);
});

test("旧拒绝不能覆盖新成功或制造未处理拒绝", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  const recent = model.search("planner");
  jobs[1].resolve(["新结果"]);
  await recent;
  jobs[0].reject(new Error("旧网络错误"));
  assert.equal(await old, "obsolete");
  assert.equal(model.snapshot().error, null);
});

test("最新请求失败，旧成功不得伪装成恢复", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  const recent = model.search("planner");
  jobs[1].reject(new Error("当前网络错误"));
  assert.equal(await recent, "failed");
  jobs[0].resolve(["旧结果"]);
  await old;
  assert.equal(model.snapshot().error, "当前网络错误");
  assert.deepEqual(model.snapshot().items, []);
  assert.equal(model.snapshot().loading, false);
});

test("清空输入使旧结果失效且不发新请求", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  assert.equal(await model.search("  "), "empty");
  assert.equal(jobs.length, 1);
  jobs[0].resolve(["不应回来"]);
  await old;
  assert.deepEqual(model.snapshot(), {
    query: "", items: [], error: null, loading: false,
  });
});

test("dispose 幂等且阻止迟到成功和新搜索", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  model.dispose();
  model.dispose();
  const frozen = model.snapshot();
  jobs[0].resolve(["迟到"]);
  assert.equal(await old, "obsolete");
  assert.deepEqual(model.snapshot(), frozen);
  await assert.rejects(model.search("next"), /已释放/);
});

test("dispose 后迟到拒绝仍被消费", async () => {
  const { model, jobs } = fixture();
  const old = model.search("plan");
  model.dispose();
  const frozen = model.snapshot();
  jobs[0].reject(new Error("迟到错误"));
  assert.equal(await old, "obsolete");
  assert.deepEqual(model.snapshot(), frozen);
});

test("底层同步抛错也进入当前错误状态", async () => {
  const model = createLatestSearch(() => { throw new Error("同步失败"); });
  assert.equal(await model.search("plan"), "failed");
  assert.equal(model.snapshot().error, "同步失败");
  assert.equal(model.snapshot().loading, false);
});

test("非数组结果拒绝进入成功状态", async () => {
  const model = createLatestSearch(async () => null);
  assert.equal(await model.search("plan"), "failed");
  assert.match(model.snapshot().error, /数组/);
});

test("非法查询不取消已有合法查询", async () => {
  const { model, jobs } = fixture();
  const valid = model.search("plan");
  await assert.rejects(model.search(null), TypeError);
  assert.equal(jobs[0].signal.aborted, false);
  jobs[0].resolve(["合法结果"]);
  assert.equal(await valid, "applied");
});

test("下一次搜索获得全新且未取消的 signal", async () => {
  const { model, jobs } = fixture();
  const first = model.search("first");
  const second = model.search("second");
  assert.notEqual(jobs[0].signal, jobs[1].signal);
  assert.equal(jobs[0].signal.aborted, true);
  assert.equal(jobs[1].signal.aborted, false);
  jobs[0].resolve([]);
  jobs[1].resolve([]);
  await Promise.all([first, second]);
});
```

### 实际验证与未验证边界

本章代码用 Node.js v26.13.0 实际执行：A、B 检查各自输出顺序；C 检查 3 条错误传播路径；D 检查 4 条响应处理路径；E、F、G 合并运行 15 个内置测试。验证命令启用 `--unhandled-rejections=strict`，以免把遗漏的拒绝当成成功运行。

这些是内存状态和语言/API 行为检查，不是浏览器 UI 验收。未验证真实 HTTP 中断、服务端是否停止处理、浏览器渲染时机、跨浏览器兼容性、worker 和真实组件卸载。等待测试检查了监听器移除，但没有用堆快照证明不存在所有内存保留，也没有对宿主内部计时器进行独立计数。测试不能替代这些边界的专项验证。

## 五、从知识迁移到面试回答

### 问题 1：JavaScript 单线程，为什么还能同时处理多个请求？

先限定“单线程”：一个执行代理通常一次运行一段 JavaScript，不代表整个浏览器只有一个线程。浏览器网络等宿主设施可以管理多个在途操作，完成后再安排 JavaScript 续接。Promise 组织结果，不产生计算线程。进一步区分请求等待重叠与 CPU 并行，并用大循环依然阻塞输入作为反例。

### 问题 2：Promise 比回调好在哪里？

不能只答“避免回调地狱”。应说明它统一了单次结果确定、处理器异步调度、返回值采用、异常传播和组合方式。回调仍然存在于 `.then()` 中；改进的是协议和组合能力。补充 Promise 不自动处理取消，也不适合直接表示无限次的点击事件流。

### 问题 3：为什么 await 后的数据可能已经过期？

`await` 暂停当前函数，却允许其他事件改变查询、选中任务或页面生命周期。续接拿到的是某次操作的结果，不是当前界面仍需要它的证明。要保存请求代次或实体身份，在写入状态前比较；仅靠比较搜索文本还可能被 `A → B → A` 的历史重复迷惑，因此独立代次更清晰。

### 问题 4：已经用了 AbortController，为什么还要请求编号？

先给反例：旧请求进入一个忽略 signal 的转换步骤，取消网络无法撤销这个步骤的完成回调。再分责任：abort 尽量节省资源，编号检查保护状态正确。成功、失败、finally、清空输入、卸载都必须遵守同一所有权规则。不要把这种客户端规则用于证明服务端写入回滚。

### 问题 5：并发三项任务，其中一项失败，会发生什么？

先问业务需要“全有或全无”还是“部分结果”。`all` 组合拒绝但其他任务继续；`allSettled` 记录所有结局；`any` 忽略先到的拒绝直到有成功或全部失败；`race` 接受第一个结局。若希望取消剩余操作，要另行传 signal 并触发取消，还要保持错误消费。若任务有写副作用，失败后的补偿是另一个问题。

### 问题 6：怎样证明一个搜索竞态修复有效？

不要只提高旧请求延迟“试一试”。构造可控 Promise，遍历旧/新完成顺序、旧成功/旧失败、新失败、清空输入、释放模型，并检查结果、错误和 loading。让替身忽略取消，才能独立证明代次规则；再用支持 signal 的传输验证取消确实发生。最后才补真实 UI 和网络层验证。

## 六、小自测：先作答，再看解释

1. 已兑现 Promise 上注册 `.then`，紧接着写一条同步日志，谁先输出？
2. `catch(() => [])` 后的 Promise 是成功还是失败？什么时候这是错误设计？
3. `fetch` 得到 404，会自动进入 `catch` 吗？
4. 旧请求的成功分支已经检查编号，为什么 loading 还会错误消失？
5. 只传 `{ once: true }`，为何仍可能长期保留 abort 监听器？
6. `Promise.race` 超时后，底层请求是否已经停止？
7. 一个 signal 取消后能否继续用于下一次新的 fetch？
8. `async` 函数中第一行执行十亿次循环，然后才 `await`，输入框能否因此保持响应？

**答案**

1. 同步日志先输出，`.then` 等当前同步执行结束后获得续接机会。
2. 通常恢复为成功并得到空数组。如果没有真实的降级语义，它会把网络故障冒充“无结果”。
3. 通常不会。需要主动检查 `response.ok/status`；JSON 解析又是独立的失败点。
4. 旧请求的 `finally` 没有检查所有权，提前将新请求共享的 loading 设成 false。
5. `once` 在事件触发后才移除。正常完成且信号从不取消时，需要主动移除。
6. 不一定。race 决定组合结果，不取消失败方或慢方。
7. 不能将它重置为未取消；使用它的新 fetch 会拒绝，应为新生命周期创建新 controller。
8. 不能。`async` 不把循环移到后台，CPU 同步工作仍占用执行线程。

这些问答属于纸面自测；只有上一节列出的代码检查实际执行过，没有把读者练习记作已完成实验。

## 七、推荐阅读顺序与完整来源

第一遍先顺着“响应性 → 结果组合 → 错误 → 生命周期”读，不必从复杂事件循环术语开始。第二遍再用调度规则解释示例 B，用取消规则解释示例 E，再故意删除 F 的一次代次检查，预测 G 中哪项测试会失败。删除检查属于建议练习，本次没有把修改版作为实际验证记录。

1. **指定资料：课程入口** — [Asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS)。确认学习树和先备知识；入口不能替代子页面。
2. **需求与回调** — [Introducing asynchronous JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Introducing)。理解同步阻塞、宿主异步能力和回调组织问题。
3. **Promise 与 await 主线** — [How to use promises](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Promises)。理解 fetch 两段读取、链式组合、错误与 async/await。
4. **生产 Promise** — [How to implement a promise-based API](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Async_JS/Implementing_a_promise-based_API)。掌握 executor、resolve/reject 与旧 API 包装；不必给已经返回 Promise 的 API 再包一层。
5. **组合与错误细节** — [Using promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)。关注漏 return、错误恢复、组合器、取消与调度保证。
6. **调度补课** — [JavaScript execution model](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model) 与 [Using microtasks](https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide)。理解引擎/宿主、执行栈、任务和微任务；本章不深入共享内存模型。
7. **指定资料：取消入口** — [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)。确认 controller、signal 与可取消操作的边界。
8. **取消协议与清理** — [AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)。重点看预先取消、reason、响应体取消、自定义可取消 API 和监听器清理。

以上九个公开页面正文均通过文本抓取阅读；长文的截断部分进行了续读。网页中的交互示例、兼容性表动态细节、外链仓库、整套课程和标准全文不在本次完整阅读或运行范围内。最新请求胜出的状态模型、合成任务示例和测试是本章根据这些机制做的原创推导，不是声称 MDN 给出了同一份实现。
