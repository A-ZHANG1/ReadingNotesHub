# AbortController

MDN Web Docs · MDN contributors  
原文：[AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)

`AbortController` 提供的不是“把任何 Promise 强制杀掉”的能力，而是一套合作取消协议：持有控制器的一方发出取消，正在工作的 API 读取信号并停止自己能停止的部分。

主页面很短，列出构造器、`signal` 和 `abort()`。这份笔记以它为入口，结合页面直接关联的 `AbortSignal`、`abort()`、`any()`、`timeout()` 参考页解释具体行为。取消与过期结果的区别是基于这些机制的应用推导，不冒充主页面已经给出的完整应用方案。

概念主线：

- controller 发命令，signal 传递状态。
- 一次性生命周期、取消原因与错误处理。
- `fetch()` 的请求和响应正文是不同阶段。
- 自定义 API 必须自己接收信号、停止工作并清理资源。
- 多个取消来源可以合并；取消不等于超时竞争，也不等于解决结果竞态。

下文 `js` 小例子可独立运行，顶层 `await` 使用模块环境；标为“浏览器示意”的代码需要实际端点，不算已运行的网络示例。

## 控制权与观察权分开

```text
操作所有者 ── controller.abort(reason)
                        │
                        ▼
                   controller.signal
                        │
               传给一个或多个操作
                        ▼
               API 处理取消并停止工作
```

创建 `new AbortController()` 时，同时得到关联信号。`controller.signal` 是只读属性，但信号自身的状态会从未取消变为已取消。

- `signal.aborted`：是否已经取消。
- `signal.reason`：取消原因；尚未取消时是 `undefined`。
- `abort` 事件：让已订阅的代码响应这次状态变化。
- `signal.throwIfAborted()`：已取消就抛出原因，否则什么也不做。

把 signal 而不是 controller 交给底层函数，可以让调用者掌握取消权。底层函数知道“这次操作已不再需要”，但不能顺手取消所有共享这只控制器的其他工作。

```js
// example: abort-01
const controller = new AbortController();
const signal = controller.signal;
const order = [];
signal.addEventListener("abort", () => {
  order.push(`事件:${signal.aborted}`);
});

order.push(`初始:${signal.aborted}/${signal.reason}`);
const firstReason = new Error("读者关闭了预览");
controller.abort(firstReason);
order.push("abort返回");
controller.abort(new Error("第二个原因"));

try {
  signal.throwIfAborted();
} catch (error) {
  order.push(`保留首个原因:${error === firstReason}`);
}
console.log(order.join(" | "));
```

输出：

`初始:false/undefined | 事件:true | abort返回 | 保留首个原因:true`

信号状态更新和这里的事件处理发生在 `abort()` 返回之前；Promise 拒绝处理函数则仍按 Promise 的异步规则运行。不要把“信号已经取消”和“所有 `.catch()` 已经执行”看成同一个时刻。

## 生命周期是单向的，不是开关

取消之后不能把同一个信号重置成未取消。重复 `abort()` 不产生新的取消周期，也不会替换第一次原因。

“信号只能使用一次”更准确地说，是**只能经历一次从未取消到已取消的转换**，而不是“只能传给一个请求”。在取消之前，可以把同一个 signal 传给一组相关操作，以便一起取消；已经取消后再传给支持它的 API，新的操作应直接失败，而不是等下一次事件。

常见生命周期应该是：

1. 创建一次逻辑操作对应的 controller。
2. 将 signal 传给这个操作的各个可取消阶段。
3. 操作成功、失败，或者所有者调用 `abort()`。
4. 移除自己添加的监听器，清理自己拥有的计时器等资源。
5. 新一轮独立操作创建新 controller。

某个操作已经成功，稍后再取消 signal，并不能把已成功的 Promise 改成拒绝。其他仍然使用该 signal 的未完成操作，却仍可能受到影响。因此把一个全局 controller 随意共享给不相关操作，会让一次取消影响过大。

## 取消原因：默认错误只是其中一种情况

无参数的 `abort()` 默认使用名为 `AbortError` 的 `DOMException`。传入原因时，可以是 `Error`、对象、字符串，甚至 `null`；不能假定捕获到的值总有 `.name` 或 `.message`。

```js
// example: abort-02
const ordinary = new AbortController();
ordinary.abort();
console.log(ordinary.signal.reason.name);

const specified = new AbortController();
const reason = { kind: "superseded", next: "新版预览" };
specified.abort(reason);
try {
  specified.signal.throwIfAborted();
} catch (error) {
  console.log(`同一个原因对象:${error === reason}`);
  console.log(error.kind);
}

const explicitNull = new AbortController();
explicitNull.abort(null);
console.log(`允许null原因:${explicitNull.signal.reason === null}`);
```

输出 `AbortError`、`同一个原因对象:true`、`superseded`、`允许null原因:true`。

对于自己控制的 API，可以约定用 `signal.reason` 原样拒绝，调用者再结合 signal 状态及原因对象判断。这比把任何名为 `AbortError` 的错误都解释成“用户点击了取消”更准确：取消也可能来自页面销毁、替换请求或上层操作终止。

还要避免另一种误判：只要 `signal.aborted` 就吞掉所有错误。如果请求先发生网络错误，随后信号才取消，那么“catch 执行时信号已取消”并不能证明原来的错误由取消导致。需要保留具体错误、API 的拒绝约定和操作上下文。

## `fetch()`：收到响应不代表正文已经消费完

最小连接方式是 `fetch(url, { signal: controller.signal })`。真正参与取消的是接收这个选项的 Fetch API，Promise 本身没有 `cancel()`。

把过程拆开看：

```text
请求发出 → 收到响应状态和头部 → 读取正文 → 解析/业务加工 → 提交结果
          fetch Promise完成       response.json()等
```

在请求未完成时取消，`fetch()` 的等待可以拒绝。即使 `fetch()` 已兑现，正文还在读取或尚未读取时，取消仍可能使正文消费失败。已经交到手里的对象不会被“收回”；已经完成的服务端写入也不会因为客户端取消自动回滚。

浏览器示意：传入应用自己的 JSON 端点和外部 signal。这里额外管理一个可主动清理的超时计时器。

```javascript
async function readDocument(url, userSignal) {
  const deadline = new AbortController();
  const timeout = setTimeout(() => {
    deadline.abort(new DOMException("读取时间过长", "TimeoutError"));
  }, 3000);
  const signal = AbortSignal.any([userSignal, deadline.signal]);

  try {
    const response = await fetch(url, { signal });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();
    signal.throwIfAborted();
    return data;
  } finally {
    clearTimeout(timeout);
  }
}
```

超时覆盖请求和正文读取，而不只覆盖响应头。成功或失败都会清除自建计时器；`throwIfAborted()` 是交出结果前的检查点，不是回滚机制。同步 `JSON` 解析、CPU 循环等正在运行时，主线程上的取消事件不能凭空插入当前执行过程。

客户端停止等待也无法确认服务器停止执行。像付款、创建订单这样的操作，重试安全和状态确认仍要由服务端协议解决，不能把取消请求当成撤销业务。

## 自定义可取消 API：拒绝 Promise 之外，还要停止工作

参考页要求基于 Promise 的 API 对取消作出响应：若信号已经取消，立即拒绝；若操作进行中收到取消，以取消原因拒绝尚未落定的 Promise。

下面的原创例子是“延后执行一个小动作”。它同时处理四件事：输入检查、开始前取消、过程中取消、正常结束时清理。`action` 约定为短小同步函数，不是长时间 CPU 任务或另一个异步过程。

```js
// example: abort-03
function afterDelay(action, milliseconds, { signal } = {}) {
  return new Promise((resolve, reject) => {
    if (!Number.isFinite(milliseconds) || milliseconds < 0) {
      reject(new RangeError("等待时间必须是有限非负数"));
      return;
    }
    if (typeof action !== "function") {
      reject(new TypeError("action必须是函数"));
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
    signal?.addEventListener("abort", onAbort, { once: true });
    timer = setTimeout(() => {
      try {
        resolve(action());
      } catch (error) {
        reject(error);
      } finally {
        cleanup();
      }
    }, milliseconds);
  });
}

let executions = 0;
const cancelled = new AbortController();
const reason = new Error("不再生成摘要");
const outcome = afterDelay(() => ++executions, 20, {
  signal: cancelled.signal,
}).catch((error) => error === reason);
cancelled.abort(reason);
console.log(`保留原因:${await outcome}`);
console.log(`取消后执行次数:${executions}`);

const already = AbortSignal.abort(reason);
console.log(`开始前取消:${await afterDelay(() => ++executions, 0, {
  signal: already,
}).catch((error) => error === reason)}`);

console.log(`正常结果:${await afterDelay(() => "摘要就绪", 0)}`);
console.log(`动作异常:${await afterDelay(() => {
  throw new Error("无法生成摘要");
}, 0).catch((error) => error.message)}`);
console.log(`非法参数:${await afterDelay(() => 1, -1)
  .catch((error) => error.name)}`);
```

输出：

```text
保留原因:true
取消后执行次数:0
开始前取消:true
正常结果:摘要就绪
动作异常:无法生成摘要
非法参数:RangeError
```

为什么先检查 `aborted`，还要监听事件？事件不会为后来订阅的人重放；只订阅会漏掉调用前的取消。为什么 `once: true` 还不够？它只在事件真的发生后移除监听器；操作正常结束却从未取消时，监听器仍在。因此成功路径也需要清理。

`clearTimeout()` 是实际停止这里的底层工作，`reject()` 是把取消结果告知调用者。只写后者，计时器到时仍会执行动作，可能继续占资源或产生副作用。

这是合作式取消：短同步动作一旦开始，这段接口不能把它从中间抢占。若动作变成长计算，应分块并在可调度的边界检查取消，或采用 Worker 等不同执行方案；不能靠一个 signal 就声称实现了可中断计算。

## 合并取消来源：`AbortSignal.any()` 与 `timeout()`

两种常见来源是用户主动取消与等待时间超限。`AbortSignal.timeout(ms)` 生成会自动取消的 signal，原因是名为 `TimeoutError` 的 `DOMException`；`AbortSignal.any(signals)` 则让任意来源的取消传递到组合信号。

组合信号采用先触发的原因。构造时已有来源取消，就直接生成已取消信号；若多个输入早已取消，取输入迭代顺序中第一个已取消信号的原因。

```js
// example: abort-04
const user = new AbortController();
const deadline = new AbortController();
const combined = AbortSignal.any([user.signal, deadline.signal]);
const timeoutReason = new DOMException("超过等待上限", "TimeoutError");
deadline.abort(timeoutReason);
user.abort(new Error("后来才关闭"));
console.log(combined.reason.name);
console.log(`原因保留:${combined.reason === timeoutReason}`);

const first = AbortSignal.abort(new Error("第一个输入"));
const second = AbortSignal.abort(new Error("第二个输入"));
console.log(AbortSignal.any([first, second]).reason.message);

const automatic = AbortSignal.timeout(5);
await new Promise((resolve) => setTimeout(resolve, 20));
console.log(`自动超时:${automatic.aborted}/${automatic.reason.name}`);
```

输出 `TimeoutError`、`原因保留:true`、`第一个输入`、`自动超时:true/TimeoutError`。

这里保留原因的规则以专门的 `any()` 参考页为准。`AbortSignal` 总览中有一处提示把合并后的超时来源说得过于绝对；不能据此理解成原因一定丢失。原因对象可用于区分已约定的取消类型，但 API 不提供完整的“所有来源及发生时间”记录。多个来源若故意使用相同原因，也无法凭结果倒推出唯一来源。

两个资源细节值得单独记：

- 组合信号取消，不会反向取消其他输入信号，也不会清掉 `timeout()` 的计时。
- `AbortSignal.timeout()` 没有对应的清除方法。若需要操作结束就主动清掉超时，可像前面的示意那样自己持有 `setTimeout()` 句柄。

官方 `timeout()` 文档说浏览器按活跃时间计算，文档进入往返缓存（bfcache）或 Worker 暂停时可能暂停计时。因此它不是严格的现实世界截止时间，更不是服务端的截止时间保证。

## `Promise.race()` 只选择结果，不发取消命令

下面不用毫秒竞速，而是手动控制完成顺序，把区别固定下来：

```js
// example: abort-05
let finishWork;
let markDeadline;
let effects = 0;
const work = new Promise((resolve) => { finishWork = resolve; })
  .then(() => {
    effects++;
    return "真正完成";
  });
const deadline = new Promise((_, reject) => { markDeadline = reject; });
const observed = Promise.race([work, deadline])
  .catch((error) => error.message);

markDeadline(new Error("等待超时"));
console.log(await observed);
console.log(`超时时副作用:${effects}`);
finishWork();
console.log(await work);
console.log(`之后的副作用:${effects}`);
```

输出 `等待超时`、`超时时副作用:0`、`真正完成`、`之后的副作用:1`。

组合 Promise 已经失败，底层工作却继续完成。这对读取操作可能意味着浪费资源，对写操作可能意味着使用者以为“没做成”，实际却已经发生。若目标是停止支持取消的操作，超时分支必须向它传递取消，而不仅是提供另一个拒绝的 Promise。

`Promise.all()` 中某一项失败也同样不会取消其他项。要整组停止，需要调用者明确决定取消整组，并让成员共享或接收相应 signal；这个策略不是 `all()` 自带的行为。

## 取消与竞态：省掉工作，不等于保证只有最新结果生效

竞态（race condition）是结果受不可靠完成顺序影响。比如先查询“旧地址”，紧接着查询“新地址”，新结果先到，旧结果后到；直接把每次结果都写入界面，最后就会显示旧地址。

取消旧请求很有用，但仍应单独保护结果的提交。原因包括旧工作可能已经完成、某些后处理不支持取消，以及某个依赖根本不理会 signal。

以下例子故意使用不支持取消的加载器，验证序号检查本身。它不是在模拟 `fetch()` 会无视 signal。

```js
// example: abort-06
const pending = new Map();
function loadIgnoringCancellation(key) {
  return new Promise((resolve) => pending.set(key, resolve));
}

let version = 0;
let active;
let displayed;

async function select(key) {
  const mine = ++version;
  active?.abort(new Error("选择已变化"));
  const controller = new AbortController();
  active = controller;
  try {
    const value = await loadIgnoringCancellation(key);
    if (mine !== version || controller.signal.aborted) return;
    displayed = value;
  } finally {
    if (mine === version) active = undefined;
  }
}

const older = select("旧地址");
const newer = select("新地址");
pending.get("新地址")("当前目的地");
await newer;
pending.get("旧地址")("过期目的地");
await older;
console.log(displayed);
```

输出仍是 `当前目的地`。

这里分工明确：

- controller 表达旧操作不再需要；真正支持取消的加载器应接收其 signal。
- `mine !== version` 判断这个结果是否仍拥有提交资格。
- 局部 controller 绑定本次操作，避免检查到下一次操作的 signal。
- `finally` 同样检查版本，防止旧操作的清理把新操作的状态清掉。

生产代码的错误展示、加载提示也应遵循同样的归属规则，不能只保护成功数据。这个例子是机制说明，不包含完整的 UI 错误策略、组件卸载处理或真实网络行为。

## 留下的理解

Promise 回答“结果如何继续”；AbortSignal 回答“这个操作是否还应该继续”。前者负责结果组合，后者需要底层 API 配合。超时是取消的一种来源，取消是停止工作的意图，版本检查是结果提交的资格判断，三者不能互相替代。

### 来源与范围

- 主来源：[AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)。
- 直接关联参考：[abort()](https://developer.mozilla.org/en-US/docs/Web/API/AbortController/abort)、[AbortSignal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal)、[AbortSignal.any()](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static)、[AbortSignal.timeout()](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static)。
- Promise 对照补充：[Using promises — Cancellation / Composition](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)。
- 主接口的广泛支持不代表所有静态方法在旧浏览器都可用。真实 Fetch 取消、响应正文中断、浏览器暂停计时和 DOM 生命周期未在这些独立例子中验证；使用前仍需核对目标环境。
