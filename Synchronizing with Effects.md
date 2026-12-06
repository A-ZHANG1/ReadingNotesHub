# Synchronizing with Effects

React 官方文档 · [原文](https://react.dev/learn/synchronizing-with-effects)

这篇文章最重要的不是“怎样让一段代码在渲染后执行”，而是：**当组件所表达的状态改变时，怎样让 React 之外的系统跟上，并让已经过期的同步停止生效。** Effect 是这个边界上的工具，不是所有业务逻辑的收纳盒。

文章的主线很清楚：先区分渲染、事件与 Effect，再按“声明 → 依赖 → 清理”建立同步，接着用开发环境的重复执行检验清理，最后通过定时器和请求解释每次渲染各自保留的数据。下面围绕这条线整理；文末练习里的焦点、计时器、请求问题也归入相应概念，不另设练习部分。

示例约定：代码为独立的小片段；JSX 假设运行在支持 Hooks 的浏览器端 React 环境，框架片段未实际挂载执行。自定义服务接口在使用处说明；它们不是 React 内置 API。

## 三种逻辑，区别在于“为什么发生”

**渲染（rendering）**根据 props 和 state 计算 JSX。它应该是纯计算：同样的输入得到同样的描述，不顺手连接服务器、操作 DOM 或发订单。一次组件函数调用不应被当成一次业务动作。

**事件处理函数（event handler）**响应某个具体交互。例如用户按下“发送”，才发送这条消息。即使事件里面会改状态、发请求，这些副作用的原因仍是那次操作。

**Effect**描述组件出现或某些值变化后，外部系统应该处于什么状态。假如一个实时温度面板通过链接、菜单或返回键进入，都需要开始订阅当前设备；订阅不属于某一个按钮，它属于“这个面板现在正在显示该设备”。

| 同一个温度面板里的逻辑 | 放置位置 | 理由 |
| --- | --- | --- |
| 把摄氏度换算成华氏度 | 渲染 | 输入值已经足够计算结果 |
| 点击按钮给设备发送校准指令 | 事件处理函数 | 用户明确下达一次命令 |
| 面板显示期间订阅设备读数 | Effect | 组件需要持续与外部数据源同步 |

这里的“外部”不只是另一台服务器。浏览器 DOM API、计时器、非 React 图表库、网络连接都在范围内。反过来，“有异步代码”不等于“必须使用 Effect”：点击后上传文件也是异步，但它由事件触发。

### 派生值不需要绕一圈

下面的标签直接由现有数据得出：

```jsx
function TemperatureLabel({ celsius }) {
  const fahrenheit = celsius * 9 / 5 + 32;
  return <p>{fahrenheit.toFixed(1)} °F</p>;
}
```

数据流只有一条：`celsius → 换算 → JSX`。如果另存一个 `fahrenheit` state，再用 Effect 修改它，就变成“先带着旧值渲染 → Effect 更新 → 再渲染”，还要维护两份本来不独立的数据。

原文也用不断更新计数的 Effect 说明循环：渲染触发 Effect，Effect 改状态，状态再触发渲染；如果每次都产生新值且没有停止条件，就永远没有稳定点。问题不是 Effect 里绝对不能调用 setter，而是有没有真实的外部输入，是否把本该直接计算的值做成了反馈回路。

## 第一步：声明 Effect，把同步移出渲染计算

`useEffect` 在组件顶层调用，传入要执行的函数。原文把时机解释为：React 提交（commit）界面更新之后，再运行 Effect。**提交**是把本次计算结果应用到界面的阶段，不等于仅仅调用组件函数。

原文用媒体播放 API 说明这个边界：组件的布尔值不能自行调用浏览器的播放能力；需要取得 DOM 节点，再调用命令。直接在组件函数里操作，一方面破坏纯渲染，另一方面首次渲染时节点还没创建。

换成一个小水位图，同样能看清过程：

```jsx
import { useEffect, useRef } from 'react';

function WaterLevel({ level }) {
  const canvasRef = useRef(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    const context = canvas.getContext('2d');
    if (!context) return;

    context.fillStyle = '#eeeeee';
    context.fillRect(0, 0, canvas.width, canvas.height);
    context.fillStyle = '#2673c9';
    context.fillRect(
      0,
      canvas.height * (1 - level),
      canvas.width,
      canvas.height * level
    );
  }, [level]);

  return (
    <canvas
      ref={canvasRef}
      width={120}
      height={80}
      role="img"
      aria-label={`水位 ${Math.round(level * 100)}%`}
    />
  );
}
```

这里假定 `level` 是 `0` 到 `1` 的数。React 管理 canvas 元素及其文字说明；Canvas 2D API 管理元素内部的像素。

当 `level` 从 `0.25` 变成 `0.75`：

1. 渲染算出新的文字说明。
2. 提交后，`canvasRef.current` 指向已经存在的画布。
3. Effect 先覆盖整张背景，再按本次 `level` 绘制水位。

这个同步没有创建持续运行的资源；重复绘制相同水位也不会叠加一层订阅，因此不需要为它编造 cleanup。不能由此推导“DOM 操作都不需要清理”：开启弹窗、启动动画、挂监听器，是另外几种资源语义。

这个例子也不是精确绘制时序的教程。本文关心的是将外部操作放到提交之后，而不是保证 Effect 必定在某一帧像素绘制之前或之后运行。

## 第二步：依赖声明的是读取关系，不是执行愿望

没有依赖数组时，Effect 默认会在每次提交后重新执行。即使只是父组件里另一个输入框变化，也可能让子组件重新渲染。重画相同水位或许只是多做工作，重建连接或重播入场动画却会影响使用。

三种写法要分开记：

| 第二个参数 | 通常何时重新建立同步 |
| --- | --- |
| 省略 | 每次提交之后 |
| `[]` | 挂载时；没有随渲染变化的依赖 |
| `[level]` | 挂载时，以及 `level` 与上次不同的时候 |

这里的挂载（mount）指组件加入界面，卸载（unmount）指组件离开界面。`[]` 不是“应用从启动到关闭永远只执行一次”：真实的重新挂载会再次执行，开发环境还会进行额外检查。

### React 怎样判断“不同”

React 对数组中对应位置的值逐个使用 `Object.is` 比较。**全部相同才跳过；有一个不同就需要重新同步。** 比较的是依赖项，不是依赖数组自身是不是一个新数组。

```js
const previous = { level: 0.6 };
const next = { level: 0.6 };

console.log(Object.is(0.6, 0.6));       // true
console.log(Object.is(previous, next)); // false
console.log(Object.is(previous, previous)); // true
console.log(Object.is(NaN, NaN));        // true
console.log(Object.is(0, -0));           // false
```

由这个比较规则可以推出一个实际区别：两个对象字段相等，不代表它们是同一个依赖值。若每次渲染都新建 `{ level }` 并将它作为依赖，无关渲染也可能触发同步。另一方面，直接修改同一个对象的字段不会自动让其引用变成新值，更不会使 Effect 获得“监听任意对象内部变化”的能力。

原文更强调的是：**不能为了少执行，就把实际读取的 props 或 state 从依赖数组删掉。** 例如水位绘制读取 `level`，却写 `[]`，首次绘制可能正常，之后数值变化时图像却保持旧样子。依赖缺失的 lint 提示是在指出数据流断开，不是在替程序添加一个可有可无的优化建议。

若不想让某个值导致同步，应调整 Effect 的实际逻辑，使它确实不再需要这个值；不能靠隐瞒依赖达到目的。

### 为什么有些值可以不写

组件内部同一次 `useRef` 调用返回的 ref 对象，跨渲染保持稳定身份。`useState` 返回的 setter 也具有稳定身份。静态检查能够确认这些关系时，允许省略；写上稳定 ref 也不会使同步凭空增加。

但来自父组件的 ref 是另一个问题：父组件可能传入不同对象，不能因为它也叫 `ref` 就假定稳定。上面的 `canvasRef` 是本组件创建的；如果改为接收外部 ref，就应按实际读取关系声明依赖。

这还说明了两个层次的区别：ref **对象身份稳定**，并不表示 `ref.current` 永远不变。

## 第三步：cleanup 结束的是“这一轮同步”

清理函数（cleanup）是 Effect 返回的函数。它不只是页面关闭时的扫尾：

- 下一次需要执行同一个 Effect 时，先清理上一次实际执行留下的同步。
- 组件卸载时，清理最后一轮同步。

用一个设备订阅说明资源归属。假设模块中的 `openTemperatureFeed(id, onValue)` 建立连接，返回带 `close()` 的对象；`close()` 停止连接和后续回调：

```jsx
import { useEffect, useState } from 'react';
import { openTemperatureFeed } from './temperature-feed.js';

function TemperaturePanel({ sensorId }) {
  const [reading, setReading] = useState(null);

  useEffect(() => {
    const feed = openTemperatureFeed(sensorId, value => {
      setReading({ sensorId, value });
    });
    return () => feed.close();
  }, [sensorId]);

  const text = reading?.sensorId === sensorId
    ? `${reading.value} °C`
    : '等待读数';

  return <p>{text}</p>;
}
```

`reading` 带上设备 ID，使切换设备后的界面不会把上一台设备的读数误标成当前设备。Effect 只读取 `sensorId` 和稳定的 setter；读数回来触发渲染，却不会重新连接，因为 `sensorId` 没变。

忽略开发检查，依次显示 `north → north → south → 卸载`：

| 阶段 | 外部同步发生什么 |
| --- | --- |
| 第一次显示 `north` | 建立 north 连接 |
| 再次渲染，仍是 `north` | 依赖相同，跳过；不先关闭再打开 |
| 改为 `south` | 关闭原来的 north 连接，再建立 south 连接 |
| 卸载 | 关闭 south 连接 |

特别容易漏掉的是第二行：**重新渲染并不必然清理。** 如果该轮 Effect 被跳过，清理目标仍是前面真正运行过的那一轮。

另一个细节是 cleanup 关闭它自己创建的 `feed`，而不是到某个共享变量里找“最新连接”。这让获取资源和释放资源天然配对，也解释了为什么每轮 Effect 的闭包很重要。

## 开发环境 Strict Mode：检查可重建性，不追求日志只有一行

原文用严格模式（Strict Mode）解释开发时多出来的一轮：

`setup → cleanup → setup`

它在首次挂载后检验 Effect 能否安全重建，保留状态和 DOM。这不是要求应用真的同时维护两个连接，也不是生产环境每次挂载都执行两遍。开发时保存文件还可能使 Effect 重新运行，因此数日志行数不是业务正确性的标准。

对于温度面板，正确结果是“连接、关闭、连接”，最终只有一个有效订阅。若只有两次连接，没有关闭，严格模式只是提早暴露资源泄漏；用户正常离开页面再返回，也会遇到相同的问题。

有一种看似有效的处理是用 `didRun.current` 阻止第二次执行。它只能压掉开发日志，不能回答旧连接何时被关闭；真实卸载后再次挂载时，新组件也会再次创建资源。**修复目标是资源生命周期正确，不是绕过检查。**

文章给出的判断很实用：对于这类同步，用户应感受不到“建立一次”和“建立、撤销、重新建立”的区别。这个判断约束的是最终可观察行为，不是声称两条路径的网络调用数、日志数完全相同。

## 不同外部系统，需要不同的收尾方式

### 非 React 控件：区分“设为某值”和“启动某件事”

假设一个已有的仪表盘实例提供 `setValue(42)`。如果重复设置相同值只会让指针留在同一位置，那么单纯同步这个属性通常不需要撤销。这里的前提是实例本身已经由别处管理；不代表创建实例时附带的全局监听器也可以放任不管。

如果 API 是“打开”“连接”“开始播放”，就要查看它自己的生命周期。原文用原生对话框的打开/关闭说明这类配对：cleanup 关闭自己打开的界面，使下一次 setup 可以重新建立状态。关键不是记住某个 API 第二次调用一定会怎样，而是不能假设所有命令都像赋值一样可重复。

原文媒体例子还有明确限制：播放可能失败，用户也可能通过浏览器自带控件改变播放状态。因此“React 值 → 外部命令”只是最小同步路径，不是已经解决了命令失败和双向交互的完整播放器。

### 事件订阅：取消的是同一次注册的处理函数

以浏览器事件为例，一轮 setup 创建处理函数，再用 `addEventListener` 注册；对应 cleanup 用 `removeEventListener` 解除同一函数的注册，并匹配事件类型与相关选项。不能在解除时临时写一个长得一样的新箭头函数，因为函数对象不同。

原文强调的不是“开发时只调用一次注册 API”，而是注册、解除、再注册之后，**活动订阅仍然只有一份**。设备示例中的 `feed.close()` 是这个配对关系的服务级版本。

### 动画：停止旧动画，恢复可重新开始的状态

原文建议将动画重置到初始值；第三方动画时间线也需要相应复位。用浏览器动画 API 可以表达类似的生命周期：

```jsx
useEffect(() => {
  const node = markerRef.current;
  const animation = node.animate(
    [
      { transform: 'translateY(6px)' },
      { transform: 'translateY(0)' }
    ],
    { duration: 180, fill: 'none' }
  );
  return () => animation.cancel();
}, []);
```

这里假设 `markerRef` 是组件内部创建的 ref，元素始终存在，基础样式对应最终位置且没有其他代码同时控制它。动画对象只属于本轮 Effect；清理取消它，显示回到基础样式，下一次 setup 再创建自己的动画。这是对原文清理原则的一个原创应用，不是完整动画组件。

### 定时器：清除排期，而不是抹掉已经发生的事

一次性的 `setTimeout` 与持续的 `setInterval` 都把工作交给 React 外部的调度系统。前者用 `clearTimeout` 取消尚未触发的回调，后者用 `clearInterval` 停止以后继续触发。已经执行完的回调不可能靠清理“倒放”。

原文计数器问题的根因是创建 interval 后没有释放；开发检查建立两次，就容易出现每秒更新两次。`[]` 只限定依赖，不代替 `clearInterval`。

如果 interval 只需基于上一状态累加，可以采用 `setSeconds(previous => previous + 1)`。这个更新函数由 React 根据待更新状态求值，不需要让 Effect 读取某次渲染捕获的 `seconds`；但它也不会自动释放计时器，这仍然是 cleanup 的职责。

## 每次渲染都有自己的 Effect，也有自己的数据快照

原文最后的延迟日志很适合解释闭包（closure）：一个函数保留它创建时所在作用域中的绑定。React 每次渲染会有自己的 props、state 值和相应函数，不是所有旧回调都去读取一个不断变化的“最新状态槽”。

下面让字幕预览在停止输入半秒后更新：

```jsx
import { useEffect, useState } from 'react';

function CaptionPreview({ draft }) {
  const [caption, setCaption] = useState('');

  useEffect(() => {
    const timer = setTimeout(() => {
      setCaption(draft);
    }, 500);
    return () => clearTimeout(timer);
  }, [draft]);

  return <p aria-live="polite">{caption}</p>;
}
```

假设依次输入“海”“海边”“海边见”，两次输入间隔都小于半秒：

- 第一轮排期，回调记住“海”。
- 下一轮清理第一轮计时器，排新的计时器，回调记住“海边”。
- 再下一轮清理第二轮计时器，只留下“海边见”。
- 最后半秒没有新输入，最后的回调把字幕设为“海边见”。

如果移除 cleanup，这些回调不会都自动变成“海边见”，而会各自发布当时的文本。这里追求的是取消已过期的发布，不是让旧回调神奇地变新。组件在半秒内卸载，也会取消最后一个仍未触发的计时器。

这与前面的连接清理是同一个机制：旧 cleanup 记住旧资源，旧回调记住旧输入，新渲染不会改写它们。

原文末尾的焦点例子又补充了一个边界：让输入框出现时获得焦点，不意味着每次输入、每次旁边的复选框更新后都抢回焦点。若“是否请求焦点”由 prop 决定，应在 Effect 内判断并声明该 prop；不能按条件调用 Hook。某次判断为 false 只是“不发起聚焦命令”，不自动代表要把已有焦点移走。

## 请求：清理不一定撤回请求，但必须阻止过期结果生效

网络响应不保证按发起顺序返回。假设先选择一本旧版书，再立即选择新版：

1. 发起旧版目录请求，较慢。
2. 发起新版目录请求，较快。
3. 新版先返回，界面显示正确目录。
4. 旧版晚返回，如果仍允许写状态，就把当前页面覆盖成旧版内容。

这叫竞态（race condition）：结果取决于异步完成顺序，而不是用户最后选择了什么。

下面假设模块函数 `loadEdition(id)` 返回 Promise，成功得到带 `title` 的对象，失败时拒绝：

```jsx
import { useEffect, useState } from 'react';
import { loadEdition } from './edition-api.js';

function EditionSummary({ editionId }) {
  const [result, setResult] = useState(null);

  useEffect(() => {
    let active = true;
    setResult({ editionId, status: 'loading' });

    async function load() {
      try {
        const edition = await loadEdition(editionId);
        if (active) {
          setResult({ editionId, status: 'ready', edition });
        }
      } catch {
        if (active) {
          setResult({ editionId, status: 'error' });
        }
      }
    }

    load();
    return () => {
      active = false;
    };
  }, [editionId]);

  if (result?.editionId !== editionId || result.status === 'loading') {
    return <p>正在读取版本资料</p>;
  }
  if (result.status === 'error') {
    return <p role="alert">暂时无法读取版本资料</p>;
  }
  return <h2>{result.edition.title}</h2>;
}
```

数据流是 `editionId → 本轮请求 → 本轮 active 检查 → 带版本 ID 的结果 → 界面`。切换版本后，旧一轮的 `active` 被设为 false；新一轮有独立的 true。迟到的旧成功响应和旧失败响应都不能覆盖新结果。界面同时核对结果里的版本 ID，避免新 Effect 开始前短暂把旧结果当成新版展示。

Effect 回调本身没有写成 `async`：它需要立即返回清理函数，而不是返回 Promise；异步工作放在内部函数中。

这里的 flag **没有取消传输，也没有减少服务器已经处理的工作**。`AbortController` 可以尝试中止不再需要的请求，但原文末尾还提醒：fetch 后面可能继续接其他异步步骤，只中止 fetch 不足以替所有步骤处理竞态。最终结果发布前的有效性检查仍有价值。

开发检查可能发起两个请求；第一轮随即被清理，其结果失效。生产环境没有这次检查带来的额外请求，但正常的依赖变化、重新挂载仍可能发请求。不能把“没有开发探测”理解为“接口全局只会调用一次”。

### 正确处理竞态，不等于已经有好的取数架构

原文专门列出直接在 Effect 中取数的限制：

- **服务端渲染（SSR）**：Effect 不在服务器执行。如果数据只从客户端 Effect 获取，服务器输出的往往只是加载占位；下载 JavaScript、运行客户端渲染后才开始取数。
- **网络瀑布**：父组件先取数据，拿到后才渲染子组件，子组件再发自己的请求。彼此本可并行的等待被组件出现的顺序串起来。
- **没有天然缓存或预加载**：离开再回来通常重新请求。相同数据被多个组件需要时，也不会因为使用了 Effect 就自动合并请求。
- **手写成本**：加载状态、错误、乱序响应等逻辑容易反复出现，也容易漏边界。

所以文章的推荐顺序不是“所有请求都搬到 Effect”：有框架就优先使用框架的取数机制；否则考虑客户端缓存方案，并处理请求去重、缓存、预加载或把取数需求提升到路由层。原文列举 TanStack Query、SWR、React Router，但这里不展开它们的 API。

缓存解决的是重复获取和复用数据，cleanup 解决的是当前同步失效后的后果，两者不能互相替代。直接取数仍然可以是小场景里的合理选择，只是不应把最小演示误认为完整数据层。

## 不是所有不能撤销的动作，都该用 cleanup 补救

### 页面访问记录与用户命令

原文把访问统计放在 Effect，因为记录的原因是页面正在显示。开发环境的额外执行可能多记一次，因此正式统计通常应排除开发流量；需要调试可在生产模式的测试环境观察。更精细的“真的被看见多久”，还需要实际可见性信息，不能把组件挂载一概等同于用户看到了内容。

但点击“确认借阅”才发送的借阅指令，属于事件。把它放进 `[]` Effect，用户返回该页也可能再次发出命令；cleanup 不能撤销服务器已经接受的借阅。

因此不能简单用 GET/POST 划分：访问统计也可能使用 POST。决定放在哪里的是**动作的原因**，以及重新进入页面是否本就应该再次发生这件事。将命令放回事件处理函数，解决的是错误触发来源；并不自动解决双击、网络重试等所有业务重复问题。

### 应用启动与组件出现不是同一件事

原文还把某些浏览器启动初始化放在组件之外，并用 `typeof window !== 'undefined'` 区分客户端。含义是：如果需求属于应用入口初始化，就不必依赖某个页面组件是否挂载。

这不是要求把任意请求移到模块顶层。真正需要随 props/state 改变的同步仍属于对应的数据流；服务端没有浏览器对象的限制也不会因此消失。

## 收束：把 Effect 看成有边界的一轮同步

我更容易记住的是这条链，而不是“挂载时做什么”的清单：

`本次渲染的输入 → 提交 → 比较依赖 → 必要时清理旧同步 → 建立新同步`

没有外部系统的派生值，停留在渲染计算；具体点击导致的命令，留在事件里。真正需要 Effect 时，依赖说明它跟随哪些值，cleanup 说明这一轮何时失效。严格模式让这些关系更早接受一次“拆掉再装回去”的检查。

## 来源与范围

- React 官方文档：[Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)。笔记依据正文、展开说明、总结及文末四个示例问题的解释整理；没有把其链接的其他文章或第三方库文档视为已读。
- 本文讨论 `useEffect` 的同步心智模型，不覆盖 React 完整调度细节、完整媒体控件或生产级数据缓存实现。开发期重复执行的结论以原文所述 Strict Mode 场景为前提。
