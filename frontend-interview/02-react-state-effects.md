# React 状态与 Effect：让界面、用户意图和外部系统各归其位

## 树干：先确定事实，再解释变化，最后同步外部世界

做一个任务搜索页并不难，难的是回答这些问题：搜索框已经变了，列表为什么还没变？连续添加两项，为什么少了一项？切换分类后，为什么旧请求把新结果覆盖了？为什么开发环境出现两次订阅？

**一句话树干：用最少的状态保存必须记住的事实，每次渲染从事实计算界面，用事件表达用户操作，用 Effect 维护当前界面与外部系统之间的同步关系。**

这不是四条互不相干的编码规范。冗余状态会让界面产生多个“事实版本”；误解快照会让事件使用错误的旧值；没有清理的 Effect 则让已经过时的界面继续影响现在。

### 阅读前需要知道什么

- **组件**是描述界面的函数；JSX 是描述，不是立即执行的 DOM 操作指令。
- **props** 是父组件传入的参数；**state** 是 React 为组件保存的记忆。父组件的 state 可以成为子组件的 props。
- **渲染 render** 是调用组件并计算界面；**提交 commit** 是把选中的结果应用到 DOM。不要把“函数调用了一次”当成“页面出现了一次”。
- **闭包**让函数保留对创建它时所在作用域的访问。旧回调不会因为组件又执行了一遍，就自动改用新一遍的局部变量。
- Promise 的完成顺序不一定等于发起顺序。一个请求晚返回，不代表它更符合用户现在的意图。

### 知识树

```text
让当前界面忠实表达当前事实
├─ 结构：事实归谁所有？
│  ├─ 按职责拆组件，而不是按每个标签拆
│  ├─ 最小但完整的 state
│  └─ props 向下传，事件意图经回调交给所有者
├─ 时间：某个回调看到哪一次事实？
│  ├─ 每次渲染是一份快照
│  ├─ setter 请求未来更新，不修改当前快照
│  └─ 函数式更新组合排队中的变化
└─ 外部同步：旧关系何时失效？
   ├─ render / event / Effect 三种逻辑的位置
   ├─ 依赖决定何时重新同步
   ├─ cleanup 结束旧关系
   └─ Strict Mode 检查、过期请求和错误处理
```

结构分支减少需要协调的事实；时间分支解释事实如何跨事件变化；外部同步分支解决 React 无法仅靠 JSX 管理的资源。这三个分支共同解释同一个页面，而不是三套独立技巧。

> 本章是基于官方资料的原创讲解，不是逐段翻译。所有示例使用虚构任务数据。代码和预期结果均为机制推演，未运行 React、浏览器或真实接口；练习答案不等于已执行测试。

---

## 分支一：Thinking in React——组件边界与最小状态

来源：[Thinking in React](https://react.dev/learn/thinking-in-react)。

这篇文章的中心不是“怎样把大文件拆小”，而是先把界面转换成组件和数据模型，再确定最小状态以及它的所有者，最后接入交互。先做静态界面很有价值：可以先检验数据是否足以描述页面，避免一开始就用大量 state 弥补模型不清晰。

### 1.1 组件边界：围绕责任，而不是围绕标签数量

假设页面包含搜索框、“只看未完成”选项、匹配条数和任务列表：

```text
TaskExplorer
├─ TaskFilters：展示筛选条件，报告用户修改
├─ 匹配条数：简单文本，暂不单独拆组件
└─ TaskList：展示匹配任务和空结果
   └─ TaskRow：展示一条任务
```

`TaskFilters` 的职责是输入，`TaskList` 的职责是结果呈现。二者都依赖筛选条件，因此条件适合由共同父组件 `TaskExplorer` 拥有。

匹配条数只有一行文本时，没有必要为了“组件化率”单独建文件。以后它出现复杂统计、独立交互或复用需求，再拆也不迟。反过来，一个组件同时处理搜索、编辑、订阅和权限，即使只有几十行，也可能已经承担太多责任。

**权衡：**拆得过细会增加参数传递和跳转阅读成本；完全不拆会让业务变化相互牵连。好的边界让你能说清“这个组件接受什么、负责什么、不负责什么”。

### 1.2 最小状态不是“变量最少”，而是“不重复保存同一个事实”

给定以下输入：

```js
const tasks = [
  { id: 'a1', title: '整理 React 笔记', done: false },
  { id: 'a2', title: '补充 React 练习', done: true },
  { id: 'a3', title: '检查 CSS 布局', done: false },
];
```

先列数据，再判断是否需要由当前组件记忆：

| 数据 | 当前组件是否需要 state | 理由 |
|---|---|---|
| `tasks` | 不需要重复保存 | 本例由父组件作为 props 提供 |
| `query` | 需要 | 用户输入，无法从任务列表推导 |
| `onlyOpen` | 需要 | 用户选择，无法从其他数据推导 |
| `visibleTasks` | 不需要 | 可以用前三者过滤得到 |
| `visibleCount` | 不需要 | 等于 `visibleTasks.length` |

这里的“props 不是 state”是**相对于当前组件的所有权**而言。父组件完全可以把任务列表存在自己的 state 中。不要误解成“从服务器得到的数据永远不能成为 state”。

另一个边界：编辑表单的草稿可以故意不同于服务器已保存的值，因此草稿可能是独立状态。它不是为了展示而复制一份 props，而是在表达“尚未提交的修改”。此时必须进一步定义取消、保存和切换记录时的行为。

### 1.3 原创例子：筛选页的数据流

下面是一份完整的组件示意，假定调用方传入上述合法任务数组：

```jsx
import { useState } from 'react';

function TaskFilters({ query, onlyOpen, onQueryChange, onOnlyOpenChange }) {
  return (
    <section aria-label="任务筛选">
      <label>
        搜索任务
        <input
          value={query}
          onChange={event => onQueryChange(event.target.value)}
        />
      </label>
      <label>
        <input
          type="checkbox"
          checked={onlyOpen}
          onChange={event => onOnlyOpenChange(event.target.checked)}
        />
        只看未完成
      </label>
    </section>
  );
}

function TaskRow({ task }) {
  return <li>{task.title}（{task.done ? '已完成' : '未完成'}）</li>;
}

function TaskList({ tasks }) {
  if (tasks.length === 0) return <p>没有匹配任务</p>;
  return <ul>{tasks.map(task => <TaskRow key={task.id} task={task} />)}</ul>;
}

export default function TaskExplorer({ tasks }) {
  const [query, setQuery] = useState('');
  const [onlyOpen, setOnlyOpen] = useState(false);
  const normalizedQuery = query.trim().toLowerCase();
  const visibleTasks = tasks.filter(task =>
    task.title.toLowerCase().includes(normalizedQuery) &&
    (!onlyOpen || !task.done)
  );

  return (
    <main>
      <TaskFilters
        query={query}
        onlyOpen={onlyOpen}
        onQueryChange={setQuery}
        onOnlyOpenChange={setOnlyOpen}
      />
      <p>匹配 {visibleTasks.length} 项</p>
      <TaskList tasks={visibleTasks} />
    </main>
  );
}
```

**逐步推演：**

1. 初始 `query=''`、`onlyOpen=false`，空字符串匹配所有标题，显示三项。
2. 输入 `react`，输入事件把新文本交给父组件 setter。
3. 下一次渲染用 `query='react'` 计算列表，显示 `a1`、`a2`，条数为二。
4. 勾选“只看未完成”，下一次渲染只保留 `a1`，条数为一。
5. 父组件传入更新后的列表，假设 `a1.done=true`，筛选结果自然变成零，不需要另写“修正条数”的 Effect。

这就是“单向数据流”与“子组件能发起修改”并不矛盾的原因：子组件不直接改 props，而是调用父组件提供的回调；状态所有者决定新事实，再向下传递。

### 1.4 反例：用 Effect 维护派生列表

```jsx
const [visibleTasks, setVisibleTasks] = useState([]);
useEffect(() => {
  setVisibleTasks(tasks.filter(task => task.title.includes(query)));
}, [tasks, query]);
```

问题不只是多写了几行代码。新 `query` 已参与一次渲染，但 `visibleTasks` 还是旧值；Effect 随后再设置列表，触发额外渲染。依赖漏掉 `tasks` 时，父组件的新数据也不会被反映。原本一个纯计算，被改造成需要维护一致性的两份状态。

正确起点是渲染中直接计算。若过滤确实昂贵，再基于测量考虑缓存；`useMemo` 是计算优化工具，不是为派生数据制造另一个所有者，也不应该成为正确性的前提。

---

## 分支二：State as a Snapshot——事件看到的是哪一帧

来源：[State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)。

这篇文章解决一个常见错觉：`setState` 看起来像给变量赋值，实际上它是在请求 React 为未来的渲染准备状态。组件这一次调用已经取得的值不会被原地替换。

### 2.1 不要只背“异步更新”，要能画出时间线

假设当前渲染编号为 R0：

```text
R0：query = "React"，创建 handlePreview
用户触发 R0 的 handlePreview
  ├─ setQuery("CSS")：请求未来状态
  └─ 读取 query：仍是 R0 的 "React"
R1：query = "CSS"，创建新的 handlePreview
```

旧处理函数与新处理函数来自两次不同调用。即使把读取操作放到 `await` 后或定时器里，旧闭包也不会自动变成新闭包。

“快照”不意味着 React 深拷贝并冻结了所有对象。若直接修改 state 对象的属性，旧引用也可能看到被污染的数据，这恰恰破坏了快照模型。应创建新对象或新数组，而不是原地修改已有 state。

### 2.2 原创例子：延迟预览的是点击时的搜索

以下是组件内部片段，`query`、`setQuery` 来自 `useState`：

```jsx
function handlePreview() {
  const requestedQuery = query;
  setQuery('');
  setTimeout(() => {
    console.log(`预览点击时的条件：${requestedQuery}`);
  }, 800);
}
```

输入为 `query='React'`。点击后输入框会在后续渲染中清空；即使用户马上输入 `CSS`，这个定时回调仍会输出 `React`。

这是合理行为：按钮的语义是预览**本次点击提交的条件**，不是预览八百毫秒后碰巧存在的条件。局部常量只是让意图更清楚；直接闭包读取该次渲染的 `query` 也会保留旧值。

**反例与边界：**如果产品要求“等待停止输入八百毫秒后搜索当前条件”，这就不是一次点击的快照，而是随 `query` 变化取消旧计划、建立新计划的同步需求。可在依赖 `query` 的 Effect 中建立定时器，并在 cleanup 中取消它。上述事件示例也没有实现取消预览；若要求离开页面时取消，还需专门管理这个生命周期。

### 2.3 为什么连续两次追加会丢一项

设当前任务列表为 `[A]`，`first`、`second` 是两个不同的新任务：

```jsx
setTasks([...tasks, first]);
setTasks([...tasks, second]);
```

两次读取都使用同一个渲染中的 `[A]`，因此排队的是“替换成 `[A, first]`”和“替换成 `[A, second]`”。最终不是三项，而是 `[A, second]`。

这里没有哪次调用“神秘失败”；第二个完整替换覆盖了第一个结果。

### 2.4 函数式更新：排队的是变化规则，而不是旧快照算出的值

补充来源：[Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)。快照文章引出更新函数，但队列的组合机制由这篇补充资料具体解释。

```jsx
setTasks(current => [...current, first]);
setTasks(current => [...current, second]);
```

队列推演：

| 步骤 | 更新函数接收的列表 | 返回值 |
|---|---|---|
| 第一次追加 | `[A]` | `[A, first]` |
| 第二次追加 | `[A, first]` | `[A, first, second]` |

`current` 是 React 处理这条更新时，传入的待更新状态。它不是对外暴露的“随时读取所有最新状态”的接口；它也不会改变同一事件处理函数中原来的 `tasks` 变量。

**使用判断：**

- “把文本设为本次输入值”——直接 `setQuery(nextText)` 很清楚。
- “在已有集合上追加一项”——函数式更新更能表达组合关系。
- “从当前数字减一”“反转当前布尔值”——函数式更新避免依赖旧快照。
- “计算依赖多个相关状态的事务”——不能以为每个 setter 的参数都能读到其他 state 的最新值；必要时把紧密关联的数据和转换组织在一起。

更新函数必须是纯计算。不要在里面发送请求、修改原数组或生成每次执行都不同的业务身份。开发 Strict Mode 可能额外调用更新函数检查纯度；纯函数即使被检查性调用，也不应新增外部操作。

```jsx
function addTask(title) {
  const newTask = { id: crypto.randomUUID(), title, done: false };
  setTasks(current => [...current, newTask]);
}
```

这里在事件中创建业务对象，更新函数只返回新数组。示例假定环境支持 `crypto.randomUUID()`，并未执行或验证该浏览器能力。

### 2.5 混合替换与更新，要按顺序计算

若当前批量选择数 `selectedCount=4`：

```jsx
setSelectedCount(selectedCount + 2);
setSelectedCount(count => count * 2);
setSelectedCount(3);
```

队列先替换为六，再乘二得到十二，最后替换为三。结果是三，不是十二，也不是所有调用都简单相加。删掉最后一行，结果才是十二。

React 在适合的情况下批处理更新，避免每个 setter 都单独提交界面。但不能由此推断“用户任何两个独立点击都会合并”。理解快照与队列，比记住某个笼统的“同步/异步”标签更可靠。

---

## 分支三：Synchronizing with Effects——保持当前同步，结束过去同步

来源：[Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)。

这篇文章的主线是外部同步，不是“所有 render 之后要做的事情都放进 Effect”。Effect 的任务通常是：当前组件已经提交了某种状态，外部资源也应该与之对应；当状态或组件身份改变，旧同步应停止。

### 3.1 先分三类，再决定是否需要 Effect

| 逻辑 | 归属 | 判断理由 |
|---|---|---|
| 从任务和条件计算匹配列表 | 渲染中的纯计算 | 输入已知，直接得到输出 |
| 用户点“归档任务”后提交请求 | 事件处理函数 | 操作由这一次明确点击触发 |
| 当前分类变化后订阅该分类的任务通知 | Effect | 无论什么交互导致当前分类出现，都应保持订阅 |

不要把“有网络请求”与“需要 Effect”画等号。查询可以是对页面参数的同步；删除、提交等命令通常表达具体事件。把归档请求写进 `useEffect(..., [])`，会让“重新进入页面”意外变成“再归档一次”。

同样，把命令移到事件处理函数，并不自动解决双击或网络重试导致的重复执行；有业务副作用的服务接口仍可能需要幂等保护。这是业务协议问题，不是 Strict Mode 能替你保证的事情。

### 3.2 Effect 的位置：提交之后，而不是渲染计算之中

渲染中不要打开连接、启动定时器或操作 DOM。一次渲染计算不一定成为最终提交结果；若计算阶段就产生外部操作，就可能出现“界面没出现，连接已建立”的情况。

`useEffect` 用于提交后的同步。这里的“提交后”不要扩展成“浏览器一定已把像素绘制完”这一绝对时序保证。需要严格测量布局或控制绘制前视觉行为时，必须再研究相应 API，而不是靠普通 Effect 的经验顺序猜测。

### 3.3 依赖数组是输入声明，不是想运行几次的开关

```jsx
useEffect(() => {
  const unsubscribe = taskFeed.subscribe(categoryId);
  return () => unsubscribe();
}, [taskFeed, categoryId]);
```

这是概念性接口：假设 `taskFeed.subscribe(id)` 建立该分类的通知订阅，返回停止订阅的函数；`taskFeed` 和 `categoryId` 来自 props。没有真实服务实现。

- 首次提交：为当前分类建立订阅。
- 依赖都不变：跳过重新建立订阅。
- 任一依赖变化：先清理上一次实际建立的订阅，再建立新订阅。
- 卸载：清理最后一份订阅。

依赖逐项使用 `Object.is` 比较，不是深度比较。父组件每次创建一个内容相同的新 `taskFeed` 对象，它的引用仍然不同，Effect 可能反复重跑。应检查对象为何不稳定，而不是删除依赖来隐藏变化。

| 写法 | 含义 |
|---|---|
| 省略第二个参数 | 每次相关提交后都执行同步 |
| `[]` | 这段 Effect 不依赖会变化的组件内响应式值；普通重渲染不触发它 |
| `[categoryId]` | 初始建立，并在该依赖变化时重新同步 |

`[]` 不是“应用一生只运行一次”。卸载后重新挂载仍会建立新的 Effect；适用的开发 Strict Mode 检查也会额外执行建立和清理。

声明 Effect 时读取的 props、state 和组件内定义的响应式值，不应随意漏报。React 提供的 setter 身份稳定，本组件 `useRef` 返回的对象身份也稳定，lint 能确认时通常可以省略；父组件传来的对象或函数不能直接套用这个结论。

减少依赖的正确办法是改变代码真正读取的数据。例如仅在 Effect 内需要的选项对象可以在 Effect 内创建，而不是每次渲染创建后再把新对象作为依赖。目标是消除无意义的不稳定输入，而非向 React 谎报输入。

### 3.4 cleanup：清理的是旧闭包创建的资源

把上一例的分类从 `inbox` 改成 `archive`，正确时间线是：

```text
建立 inbox 订阅
同分类的普通重渲染：不重建
分类变成 archive：清理 inbox，然后建立 archive
组件卸载：清理 archive
```

清理函数闭包持有的是当时返回的 `unsubscribe`，所以它能关闭旧资源，不会误把新分类当成旧分类去清理。

清理不限于卸载。它还负责每一次重新同步前的交接：

- 监听器：移除那次注册的监听函数。
- 定时器：取消那次创建的计时任务。
- 订阅或连接：关闭那次获得的资源。
- 请求：尝试取消，并阻止过期结果再影响界面。

也不是每个 Effect 都必须返回 cleanup。若只是把一个外部控件的显示选项设为指定值，重复设置相同值没有额外资源需要释放，可能不需要清理；但控件本身的创建和销毁仍要由明确的所有者负责。

### 3.5 开发 Strict Mode：看有效资源，不只数日志

在启用相应 Strict Mode 检查的开发环境中，初始 Effect 会经历额外的压力检查，典型序列为：

```text
setup → cleanup → setup
```

以订阅为例，正确结果是建立、清理、重新建立之后只剩一个有效订阅。开发日志出现两次“建立”并不直接证明线上会同时存在两份订阅。

如果省略 cleanup，则可能剩下两个有效订阅。问题的本质是资源泄漏；Strict Mode 只是让它更容易被发现。生产中虽然没有这次开发检查，真正的离开、返回或重新挂载仍可能暴露同类错误。

常见错误补丁：

```jsx
const didRun = useRef(false);
useEffect(() => {
  if (didRun.current) return;
  didRun.current = true;
  taskFeed.subscribe(categoryId);
}, []);
```

它既漏了依赖，又没有释放订阅。日志少了，不代表资源正确了。即使补了清理，继续用“已运行”标记跳过重新建立，也可能导致开发检查之后没有有效订阅。

不要把这类检查理解为“React 自动模拟用户点击两次”；事件处理函数不是因为 Strict Mode 就被当成两次真实点击执行。也不要把所有重复请求都归因于 Strict Mode：重复挂载、依赖变化和多个组件请求同一资源都需要分别调查。

### 3.6 原创例子：旧搜索结果为什么会覆盖新搜索

设用户先搜 `re`，随后改成 `react`：

| 时间 | 行为 |
|---|---|
| 0 ms | 发出请求 A：`re`，假定耗时 600 ms |
| 80 ms | 发出请求 B：`react`，假定耗时 120 ms |
| 200 ms | B 完成，显示更精确的结果 |
| 600 ms | A 完成，若无保护就把 B 的结果覆盖 |

请求 A 的闭包正确记得 `re`；问题不是它忘了输入，而是**这个过去的输入已不再拥有更新当前结果的资格**。

下面用一个自定义 Hook 展示完整的关键路径。假设示例接口返回合法任务数组，且每项有唯一 `id` 和字符串 `title`；接口、服务器和数据校验并未实现。

```jsx
import { useEffect, useState } from 'react';

function useRemoteTasks(query) {
  const [result, setResult] = useState({
    query: null, status: 'loading', tasks: [], error: null,
  });

  useEffect(() => {
    let ignore = false;
    const controller = new AbortController();
    setResult({ query, status: 'loading', tasks: [], error: null });

    async function load() {
      try {
        const response = await fetch(
          `/api/tasks?q=${encodeURIComponent(query)}`,
          { signal: controller.signal }
        );
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const tasks = await response.json();
        if (!ignore) {
          setResult({ query, status: 'success', tasks, error: null });
        }
      } catch (error) {
        if (!ignore) {
          setResult({
            query, status: 'error', tasks: [], error: '任务加载失败，请重试',
          });
        }
      }
    }

    load();
    return () => {
      ignore = true;
      controller.abort();
    };
  }, [query]);

  return result.query === query
    ? result
    : { query, status: 'loading', tasks: [], error: null };
}
```

**逐行解释设计：**

1. 远端结果不能从本地 `query` 算出来，因此它是需要保存的异步数据，不是前面本地过滤的派生列表。
2. 每次 setup 有自己的 `ignore`。B 开始同步前，A 的 cleanup 将 A 的标记改为 `true`，但不影响 B 的标记。
3. A 之后成功或失败，都不能再写入当前状态；否则“旧错误覆盖新成功”也是一种竞态。
4. `AbortController` 尽力取消无用请求；`ignore` 负责结果资格。取消不等于撤销服务器已经做过的事情，也不能保证所有后续异步步骤都停止，因此二者目的不同。
5. 保存 `query` 是给结果标明所属条件。新 props 已经渲染、旧 Effect 尚未清理的交接阶段，也不应把旧查询结果标成新查询结果；返回值的条件检查先显示 loading。这里采用的是“不同条件不显示旧数据”的策略。
6. `query` 是缓存键式的条件身份，不是请求次数身份。若 `A → B → A` 时产品要求连同一次条件的历史结果也绝不暂时展示，应再设计请求代次或使用明确提供相应策略的数据层；不要声称仅比较文本就解决了所有新鲜度要求。
7. Effect 本身没有声明成 `async`。它必须返回清理函数或不返回内容，而不是返回 Promise；异步函数放在内部调用。

此处的 `setResult(loading)` 表达一次远端加载过程，和“用 Effect 同步本地可计算列表”不是同一种需求。但它仍会产生额外状态更新；在真实应用中，应优先了解框架的数据加载或查询缓存机制，而不是机械复制手写请求 Hook。

**边界与取舍：**该例没有防抖、缓存、重试按钮、分页、请求去重或服务端预取。忽略旧结果解决的是正确性，不解决请求过多。客户端 Effect 不在服务端执行，直接用它加载数据可能导致首屏只包含 loading，也可能形成父组件加载完才轮到子组件请求的网络瀑布。这些是选择框架加载机制或查询缓存的重要理由。

---

## 把三个分支合起来：一套排错顺序

遇到“页面不对”，先不要补一个 Effect。按下面顺序问：

1. **事实是否重复？**同时保存了 `tasks`、`filteredTasks` 和 `count` 吗？如果后两者可推导，先删除重复事实。
2. **所有者是否明确？**搜索框和列表是否各自保存了看似相同的筛选条件？需要共享时提升到合适的共同父组件。
3. **读的是哪次快照？**把事件中的变量替换成那次渲染的具体值，逐行算一遍。
4. **更新是替换还是组合？**依赖前一个待更新值时，考虑纯函数式更新。
5. **副作用由什么触发？**具体点击的命令放事件；随当前页面保持的关系才考虑 Effect。
6. **旧工作是否失效？**检查依赖、清理、请求乱序、卸载和失败路径，不只看成功路径。

这套顺序的意义在于从最简单的事实模型开始排查，而不是给一个数据所有权问题加上越来越复杂的异步补丁。

## 高频误区与反例速查

| 误区 | 更准确的说法 |
|---|---|
| 组件越多，设计越好 | 组件边界应对应职责与变化，不是 DOM 标签数量 |
| props 变化了，所以复制进 state | 展示直接读 props；独立草稿才有另存的理由和重置协议 |
| setter 后等一会儿，闭包就读到新值 | 时间经过不改变闭包所属的渲染 |
| 用函数式更新就不会有任何旧值问题 | 它只解决对应 state 的排队转换，不刷新其他闭包变量 |
| `[]` 能强制所有逻辑只做一次 | 它描述依赖，不保证跨重新挂载的全局唯一执行 |
| cleanup 只在卸载时执行 | 重新同步前也清理上一次实际建立的关系 |
| 依赖写多了才重跑，删掉就好了 | 先检验读取需求与引用稳定性，不能隐瞒真实依赖 |
| 关掉 Strict Mode 就修好了重复请求 | 只是移除了检查，可能仍有泄漏或竞态 |
| abort 成功就能撤销副作用 | 它不是服务器事务回滚，也不替代过期结果保护 |

## 面试迁移：怎样从背术语变成解释机制

### 问题一：给你搜索设计稿，你怎样确定 state？

**回答提纲：**先列页面需要表达的数据，找出外部输入、用户必须记住的选择和可推导结果。用“是否能从现有 props/state 计算”排除冗余状态。再列每个状态的消费者，把共享状态放到合适的共同父组件。举例说明 `query` 是状态，`visibleCount` 不是。最后补充编辑草稿这个合理例外，避免把规则说成绝对禁令。

### 问题二：为什么 setter 之后打印出来还是旧值？

**回答提纲：**组件调用得到一次状态快照；setter 入队请求未来状态，不会重写当前闭包中的绑定。画出 R0 事件与 R1 渲染，而不是只说“异步”。如果要用前一个待更新值计算下一个值，传入更新函数；如果只想使用已知的下一值，可以先算局部变量，但它不代表已完成 React 提交。

### 问题三：什么时候不用 Effect？

**回答提纲：**纯派生计算直接在渲染中做；明确用户操作的命令放事件。只有需要在当前界面状态与 React 外部资源之间保持关系时才考虑 Effect。举例对比“过滤已有任务”“点击归档”“订阅当前任务分类”，说明有网络调用不等于必须用 Effect。

### 问题四：开发环境请求两次，你怎样定位？

**回答提纲：**先确认 Strict Mode、挂载次数、依赖变化和消费者数量，不能只凭次数归因。检查 setup/cleanup 是否成对、最终有效资源数是否正确；对读取请求验证旧结果无资格更新界面。再区分请求去重和缓存的性能目标。生产不运行开发检查，也不意味着真实重新挂载不会再请求。

### 问题五：加了依赖为什么仍出现错误搜索结果？

**回答提纲：**依赖只决定何时启动新的同步，不保证网络返回顺序。用先慢后快的 A/B 时间线复现，清理时使 A 失效，同时保护成功、失败和 loading 等写状态路径。若要求不显示旧条件的数据，还要给结果标明条件身份；若要求严格新鲜度，再讨论请求代次和缓存策略。

## 自测与练习（含推演答案）

### 练习一：删除三个多余状态

已知 `tasks` 来自 props，页面只需按 `query` 搜索并切换 `onlyOpen`。有人保存了 `query`、`onlyOpen`、`visibleTasks`、`visibleCount`、`hasMatches` 五个 state。保留哪些？空结果怎么表示？

**答案：**保留前两个；其余依次由过滤、长度、`length > 0` 计算。空结果直接渲染对应提示，不需要再维护独立布尔值。如果“用户是否曾发起过搜索”也是产品需求，它不能简单用 `hasMatches` 替代，应另行建模。

### 练习二：按队列算最终值

初始 `count=5`，同一事件执行：

```jsx
setCount(count + 4);
setCount(value => value - 2);
setCount(value => value * 3);
console.log(count);
```

**答案：**日志为五；下一状态为二十一：先替换成九，再减二得到七，再乘三。若最后追加 `setCount(count)`，那是把 R0 的五排队写回，最终为五。

### 练习三：找到错误的“只执行一次”

一个依赖 `categoryId` 的订阅 Effect 用 `[]`，没有 cleanup。开发时发现订阅日志出现两次，于是加 ref 阻止第二次执行。指出至少三个问题，并给出修复方向。

**答案：**分类改变时不重新订阅；原订阅没有释放；ref 隐藏检查却没有修复生命周期。应声明真实依赖，保存订阅返回的释放函数，在 cleanup 调用。用“切换分类、卸载、重新挂载之后有效订阅数量正确”验证，而不是只看日志从二变一。

### 练习四：保护错误路径

请求 A 对旧搜索条件最终失败；请求 B 对新条件已成功。代码只在成功分支判断 `ignore`，失败分支直接 `setError(...)`。会发生什么？

**答案：**旧失败可能覆盖新成功界面，尽管列表数据没被覆盖。所有属于该请求的状态更新都要考虑资格，包括 `catch`，以及使用 `finally` 时的 loading 更新。不能仅给成功分支加保护。

### 练习五：选择事件还是 Effect

需求分别为：输入时更新关键词；计算匹配任务；点击“导出”生成本次条件的文件；页面显示期间订阅当前分类；离开页面停止订阅。

**答案：**关键词在输入事件更新；匹配任务在渲染计算；导出放明确的点击事件，并捕获本次条件；订阅放依赖分类的 Effect；停止订阅在 cleanup。不要因为导出有延迟，就把它变成随页面渲染发生的 Effect。

### 建议的实际验证清单

若以后把这些示例放进真实 React 项目，至少验证：空条件、零匹配、父数据变化、一次事件追加两项、快速切换条件、旧请求后成功和后失败、卸载后完成、开发 Strict Mode 下有效资源数量。这是一份**待执行建议**，本章没有声称已跑过这些场景。

## 推荐阅读顺序与来源

1. [Thinking in React](https://react.dev/learn/thinking-in-react)：先学会确定组件、最小状态与所有权。
2. [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)：再理解渲染和回调的时间关系。
3. [Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)：补充阅读，掌握函数式更新与替换的组合。
4. [Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)：最后学习依赖、清理、开发检查和异步竞态。

阅读记录：2026-12-06，已读取上述页面返回的完整文本；较长页面分段续读至结尾。未运行官方交互沙盒，未观察页面插图或演示的实际交互。本章的因果时间线与代码结果是原创推演，不是浏览器测试报告。
