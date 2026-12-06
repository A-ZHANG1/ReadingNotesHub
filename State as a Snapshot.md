# State as a Snapshot

React 官方文档 · [原文](https://react.dev/learn/state-as-a-snapshot)

React 的状态（state）不是调用 setter 后就会在当前代码里改写的普通变量。**一次渲染拿到一份状态值；这次渲染产生的界面、局部计算和事件处理函数，都基于这份值。更新状态是在请求后续渲染使用新值，不是在修改已经执行中的那次函数调用。**

文章先解释设置状态怎样触发渲染，再解释每次渲染的快照，最后把同一个规则放到定时器与延迟操作中。理解顺序可以记成：

```text
setter 请求更新
  → 组件函数重新执行
  → 新状态参与计算，新事件处理函数产生
  → React 把结果提交到界面

旧处理函数如果仍被定时器等保存
  → 它仍然关联旧渲染中的值
```

本文沿这个顺序整理。渲染与提交的细分、更新队列和对象修改限制分别标为补充，来自另三篇官方文档。JSX 是说明机制的组件示例，未在浏览器中运行；普通 JavaScript 示例可独立执行。

## 设置状态，触发的是一次新的计算

先看一个只记录“是否收藏”的界面：

```jsx
import { useState } from 'react';

export default function SavePanel() {
  const [saved, setSaved] = useState(false);

  if (saved) {
    return <p>已加入收藏。</p>;
  }

  return (
    <button type="button" onClick={() => setSaved(true)}>
      加入收藏
    </button>
  );
}
```

第一次调用 `SavePanel` 时，`saved` 是 `false`，返回按钮。点击按钮后，处理函数调用 `setSaved(true)`。React 接下来再次调用组件，这次 `saved` 是 `true`，所以返回提示文字。

不是 setter 找到按钮并把按钮变成段落；setter 提交的是状态更新，组件函数才负责描述新状态下应该显示什么。这里也没有远程保存：`saved` 只代表本地 UI 状态，不能把这条提示理解成服务器已经确认成功。

这与普通局部变量的差异在于“记忆放在哪里”。组件里的 `let saved = false` 会在每次函数执行时重新建立，仅仅改它不会通知 React。`useState` 让 React 为该组件保留状态，并在每次渲染时把那次应使用的值交给函数。

### 补充：render、commit 与浏览器绘制不是同一件事

根据官方 *Render and Commit*，一次界面更新可以分成：

1. **触发（trigger）**：初次显示，或状态更新等原因，让 React 开始新的渲染工作。
2. **渲染（render）**：调用组件函数，计算 JSX，以及哪些内容与之前不同。
3. **提交（commit）**：把需要的变化应用到 DOM，也就是浏览器维护的页面节点结构。
4. 随后浏览器绘制（paint），用户才看到更新后的像素。

因此，“组件重新渲染了”不等于“整个 DOM 被拆掉重建”。如果结果里只有一段文字不同，React 可以只更新相应的 DOM 内容。如果计算结果相同，也可能没有需要修改的 DOM。

渲染阶段应该是纯计算：同样输入产生同样的界面描述，不修改之前就存在的对象，也不在组件函数体里发送业务请求。需要响应点击的动作放在事件处理函数里，不能因为渲染函数碰巧执行了就重复触发。

## 渲染取得的是一份当时的快照

快照（snapshot）不只是屏幕截图，还包含这次 JSX 中的事件处理函数。按钮显示什么，以及按下按钮会调用什么逻辑，来自同一次渲染。

例如一段音量调整代码：

```jsx
function VolumeControl() {
  const [volume, setVolume] = useState(20);

  function handleClick() {
    setVolume(volume + 2);
    setVolume(volume + 2);
  }

  return (
    <button type="button" onClick={handleClick}>
      当前音量：{volume}
    </button>
  );
}
```

这段组件片段沿用前面的 `useState` 导入。首次渲染时 `volume` 是 `20`，所以这次 `handleClick` 中的两次调用都相当于：

```js
const volumeAtClick = 20;
const firstRequestedValue = volumeAtClick + 2;
const secondRequestedValue = volumeAtClick + 2;

console.log(firstRequestedValue, secondRequestedValue); // 22 22
```

两次调用都请求把状态设为 `22`，并不是先加到 `22`，再以 `22` 为基础加到 `24`。事件处理结束后，新渲染拿到 `22`，显示也变成 `22`。

下一次点击使用新渲染产生的处理函数。它读到的是 `22`，两次请求都会得到 `24`。这是“每次渲染的值固定”，不是“一个组件永远只能读到初始值”。

这也不是 React 把两次加法丢掉了。加法在 JavaScript 执行 setter 调用之前就已经算完；React 实际收到的是两个相同的结果值。

### 局部变量、状态存储与闭包

闭包（closure）是 JavaScript 函数能够继续访问创建它时所在作用域的机制。组件每调用一次，就建立一次新的局部作用域；其中定义的事件处理函数关联那次作用域。

```js
function makeVolumeReporter(volume) {
  const description = `音量 ${volume}`;
  return () => description;
}

const reportFromEarlierRender = makeVolumeReporter(20);
const reportFromLaterRender = makeVolumeReporter(22);

console.log(reportFromEarlierRender()); // 音量 20
console.log(reportFromLaterRender()); // 音量 22
```

后一次函数调用不会把前一次的参数 `volume` 改成 `22`。React 重新调用组件时，也不会跑回旧处理函数的作用域，把其中的状态绑定替换成新值。

这里不要把闭包理解成“自动复制一份所有数据”。闭包保留的是词法作用域中的绑定；对 React 的这类状态值而言，每次渲染得到不同的绑定，所以旧函数仍读旧值。若捕获的是可变对象，其属性仍可能被别处修改，后文会单独说明这个限制。

状态由 React 保留，不依赖某一次函数调用一直留在栈上；局部变量和处理函数则每次重新建立。旧函数如果还被一个定时器引用，它仍可继续执行。这与“新界面已经使用新处理函数”并不矛盾。

## 时间过去了，不会自动换成新快照

setter 之后立即读取状态，读到的还是当前渲染中的值：

```jsx
function handleIncrease() {
  setVolume(volume + 2);
  alert(`这次点击开始时的音量：${volume}`);
}
```

如果当前 `volume` 是 `20`，提示就是 `20`，不管 setter 写在提示之前还是之后。这个片段应放在拥有 `volume` 状态的组件内。

把提示放进定时器，规则也不会改变：

```jsx
function handleDelayedReport() {
  setVolume(volume + 2);
  setTimeout(() => {
    alert(`安排提示时的音量：${volume}`);
  }, 1000);
}
```

一秒后界面可能早已显示 `22`，甚至因为后续操作显示了其他值；这个回调仍报告安排它的那次渲染中的 `20`。定时器推迟的是执行时间，没有改变函数关联的作用域。

“状态更新有延迟”因此不是充分的解释。即便新界面已经提交，旧回调也不会突然读到新快照。把延迟从一秒增加到十秒，不会修复所谓的“旧值问题”。

### 异步处理函数也属于某一次渲染

`await` 暂停执行，不会重新创建函数，也不会替换它读取的 state。

下面用纯 JavaScript 演示一个“生成路线预览”的异步动作。`Promise` 表示尚未完成的操作；示例手动释放它，便于把前后顺序写清楚：

```js
async function demonstrateRouteSnapshot() {
  let release;
  const ready = new Promise(resolve => {
    release = resolve;
  });

  function createHandler(routeName) {
    return async function handlePreview() {
      await ready;
      return `预览路线：${routeName}`;
    };
  }

  const oldHandler = createHandler('河岸线');
  const oldRequest = oldHandler();
  const newHandler = createHandler('山间线');

  release();
  const earlierResult = await oldRequest;
  const laterResult = await newHandler();
  return [earlierResult, laterResult];
}

demonstrateRouteSnapshot().then(console.log);
// ['预览路线：河岸线', '预览路线：山间线']
```

对应到 React：点击时选中“河岸线”，接着等待预览资源；等待过程中用户把选择改成“山间线”，页面发生新渲染。之前启动的动作仍属于“河岸线”，不会自动变成预览“山间线”。

这经常是正确行为。一次操作的参数应该对应用户发起它时看到的内容，而不是被后续编辑悄悄改变。若业务要求“只显示最新选择的请求结果”，那是另一层请求协调问题，需要明确处理失效结果或取消；状态快照本身不会保证异步完成顺序。

如果要同时显示当前值与即将请求的值，可以先把下一值算出来：

```jsx
function handleIncreaseWithNotice() {
  const nextVolume = volume + 2;
  setVolume(nextVolume);
  alert(`从 ${volume} 调到 ${nextVolume}`);
}
```

这里提示中的两个值都有明确来源，不需要假设 setter 会同步改写 `volume`。原文末尾的状态切换例子也是同一条规则：可以用当前状态判断下一状态，setter 与提示的先后顺序不会改变当前快照。

## 补充：setter 队列怎样表达“接着上一次更新”

本节来自 *Queueing a Series of State Updates*，不是原文章已展开的内容。它回答快照机制之后的自然问题：确实需要连续更新同一个状态时，怎样表达？

setter 可以接收下一值，也可以接收更新函数（updater function）。

```jsx
setVolume(volume + 2);
setVolume(volume + 2);
```

传入的是已经算出的值，两项请求都是“替换成当前快照加二”。若希望连续增加两次，应改成：

```jsx
setVolume(previous => previous + 2);
setVolume(previous => previous + 2);
```

这时传入的是规则。React 处理更新队列时，把前一项得到的状态传给后一项。基数为 `20` 时，计算路径是 `20 → 22 → 24`。`previous` 是 React 交给这项更新的队列中间值，不是从外层捕获的 `volume`。

替换与更新函数混用时，要按顺序理解：

| 基数为 20 时的队列 | 处理过程 | 结果 |
|---|---|---|
| 替换为 22，再替换为 22 | 20 → 22 → 22 | 22 |
| 加 2，再加 2 | 20 → 22 → 24 | 24 |
| 替换为 30，再减 4 | 20 → 30 → 26 | 26 |
| 先加 2，最后替换为 10 | 20 → 22 → 10 | 10 |

“最后一次更新获胜”只能描述最后一项恰好是替换值等特定情况，不能概括整个机制。更新函数需要前面的结果，不能一概只看最后一项。

批处理（batching）则是另一件事：React 会把同一个事件处理期间的多项更新合起来处理，减少中间界面的反复提交。快照解释“处理函数读到什么”，队列解释“更新怎样组合”，批处理解释“为什么不必每调用一次 setter 就立即提交一次界面”。

不要把这个模型扩大成“所有异步代码永远只渲染一次”。不同的主动点击是分别处理的；`await` 之后的执行也不能被当作一个无限长的同步事件。理解当前例子不需要依赖精确的渲染次数。

### 异步累加需要新基数，不等于所有变量都要最新

假设每完成一次路线预览，就给“已生成次数”加一。若在异步处理函数中写 `setGenerated(generated + 1)`，使用的是发起动作时捕获的计数；多个请求完成后，可能反复提交同一个数字。

这种意图应写成 `setGenerated(previous => previous + 1)`：把本次完成贡献的一次增量，加到处理更新时的基数上。而路线名称仍可以保留发起时的快照。这是两种不同的数据需求，不能简单说“闭包旧值都应该消灭”。

更新函数不是读取所有最新状态的万能入口。例如 `setGenerated(previous => previous + bonus)` 中，只有 `previous` 由队列提供；`bonus` 如果来自外层渲染，仍然是那个渲染的值。

更新函数应保持纯净，只计算并返回下一值。不要把网络请求、提示或其他副作用塞进它；开发环境的 Strict Mode 可能重复调用它来帮助发现不纯的逻辑。setter 也不返回等待提交的 Promise，`await setVolume(...)` 不是读取新快照的方法。

## 补充：对象快照不是自动深拷贝

本节来自 *Updating Objects in State*。快照模型要求把 state 当作不可变数据使用，但 React 不会为了这个模型自动深拷贝或冻结每个对象。

数字、字符串、布尔值本身不可变；对象的属性却可以被原地修改（mutation）。`const` 只限制重新给变量赋值，不保护对象内部。

```js
const route = {
  name: '河岸线',
  options: { distanceKm: 6 }
};
const readOldDistance = () => route.options.distanceKm;

const shallowCopy = { ...route };
shallowCopy.options.distanceKm = 9;

console.log(readOldDistance()); // 9
console.log(route.options === shallowCopy.options); // true
```

虽然复制了外层对象，`options` 仍指向同一个对象。旧函数没有切换到新的渲染，却仍然看见了被修改的属性。这不是 React 快照机制失效，而是代码破坏了“旧状态保持不变”的前提。

在组件里直接写 `route.options.distanceKm = 9` 不会通知 React 安排更新。以后若其他操作碰巧引起渲染，改动又可能突然出现，使界面看起来时好时坏。

正确方向是沿修改路径创建新对象：

```js
const earlierRoute = {
  name: '河岸线',
  options: { distanceKm: 6, surface: '碎石' }
};
const laterRoute = {
  ...earlierRoute,
  options: {
    ...earlierRoute.options,
    distanceKm: 9
  }
};

console.log(earlierRoute.options.distanceKm); // 6
console.log(laterRoute.options.distanceKm); // 9
console.log(laterRoute.options.surface); // 碎石
```

对应的 React 更新可以写成：

```jsx
setRoute(previous => ({
  ...previous,
  options: {
    ...previous.options,
    distanceKm: 9
  }
}));
```

`useState` 的对象更新是替换整个值，不会自动合并缺少的字段。所以既要为变化的那层建立新对象，也要保留仍需要的字段。

这不等于每次都要深拷贝整棵数据。只需复制被修改的节点及其向上的路径；没有改动的分支可以继续共享。也不等于 JavaScript 中所有 `push` 或属性赋值都错误：构造一个尚未共享的新对象或新数组时，可以做局部修改。真正需要保护的是已经进入 state、props 或过去快照的数据。

## 把几种“旧值”分清楚

- setter 后立即读到旧数字：当前渲染的绑定没变，这是预期行为。
- 定时器或 `await` 后读到旧选择：旧处理函数保留了发起时的上下文，是否合适取决于操作语义。
- 连续累加覆盖了别的更新：用固定替换值表达增量，应该改为更新函数。
- 旧函数读到“意外变新的”对象属性：可能是共享对象被原地修改，不能靠快照一词保证安全。

最有用的心智模型不是“state 很慢”，而是：**我正在执行哪一次渲染产生的函数？这里需要发起时的值，还是基于队列当前值的增量？我有没有修改过去也在引用的对象？**

## 来源与边界

- 主文：[State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)，包括触发渲染、渲染快照、随时间保留状态，以及末尾状态切换示例的机制。
- 补充：[Render and Commit](https://react.dev/learn/render-and-commit)，用于区分函数计算、DOM 提交与浏览器绘制。
- 补充：[Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)，用于解释替换值、更新函数与批处理。
- 补充：[Updating Objects in State](https://react.dev/learn/updating-objects-in-state)，用于说明共享引用、浅复制与不可变更新。

这些是 React 函数组件的状态模型说明，不展开调度器内部实现，也不把某次开发模式下的调用次数当作生产环境承诺。
