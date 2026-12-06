# Thinking in React

React 官方文档 · [原文](https://react.dev/learn/thinking-in-react)

这篇文章讲的是怎样从一张界面草图走到一个可交互的 React 页面，而不是怎样记住一组 API。核心思路是：**先确定界面由哪些部分组成，再确定哪些信息必须记住，最后把数据与用户操作接起来。**

文章的推进顺序很重要：

```text
草图与数据
  → 组件层级：谁负责显示哪一部分
  → 静态界面：只用输入数据描述画面
  → 最小状态：哪些变化不能靠计算还原
  → 状态归属：谁保存这些信息
  → 反向数据流：子组件怎样通知拥有者更新
```

下面用“周末工作坊目录”串起这五步。例子与说明为独立整理；JSX 是放进已有 React 项目的示例，未在浏览器中运行，纯 JavaScript 数据处理可以独立执行。

## 从草图与数据开始

假设页面上方有一个名称搜索框和“只看可报名”开关，下方按星期显示工作坊，每项列出名称、时长和报名情况。没有符合条件的项目时，显示一条空结果说明。

先把数据形状定清楚：

```js
const SESSIONS = [
  { id: 'w1', day: '周六', title: '植物拓印', minutes: 90, accepting: true },
  { id: 'w2', day: '周日', title: '声音采集', minutes: 120, accepting: true },
  { id: 'w3', day: '周六', title: '植物标本装裱', minutes: 60, accepting: false },
  { id: 'w4', day: '周日', title: '木刻入门', minutes: 150, accepting: false }
];

function selectGroups(sessions, query, acceptingOnly) {
  const term = query.trim().toLowerCase();
  const groups = new Map();

  for (const session of sessions) {
    const matchesName = session.title.toLowerCase().includes(term);
    const matchesAvailability = !acceptingOnly || session.accepting;
    if (!matchesName || !matchesAvailability) continue;

    if (!groups.has(session.day)) groups.set(session.day, []);
    groups.get(session.day).push(session);
  }

  return Array.from(groups, ([day, items]) => ({ day, items }));
}
```

这份数据有两个不同层次：一项工作坊的字段，以及按星期组织的显示方式。接口不必恰好返回组件树，但数据中的稳定概念经常能帮助识别组件边界。

这里的分组按首次出现的星期排列，不负责日历排序。即使同一天的数据不相邻，也会合并到同一组。筛选发生在分组之前，因此不会留下只有标题、没有项目的空分组。

例如搜索“植物”会留下两项周六工作坊；再打开“只看可报名”，只剩“植物拓印”。这个结果完全由三个输入决定：原始目录、搜索文字、开关值。后面判断状态时，这一点很关键。

## 第一步：拆出组件层级

组件（component）是负责某一块界面描述的函数。拆分不是把每个 HTML 标签都包装成函数，而是找出有清晰职责、独立含义或可复用结构的部分。

这个页面可以分成：

```text
WorkshopDirectory
├─ WorkshopFilters
└─ WorkshopList
   └─ DaySection
      └─ WorkshopCard
```

- `WorkshopDirectory` 组织整页，让输入区与结果区协作。
- `WorkshopFilters` 显示搜索和开关，接收用户输入。
- `WorkshopList` 根据条件选择工作坊，显示结果数量或空结果。
- `DaySection` 提供一个星期标题和该组的列表结构。
- `WorkshopCard` 显示单项工作坊的信息。

层级表达的是包含关系，不是调用先后顺序。一个 `DaySection` 下可以出现多个 `WorkshopCard`；一个组件函数可以在树的多个位置被使用。

原文给出的拆分视角可以互相校正：

- 从程序职责看，筛选条件、分组结构、单项内容是不同的问题。
- 从设计看，搜索区域、日期区域、卡片通常也有明确边界。
- 从样式看，独立样式块能提供线索，但“有一个 CSS 类”不等于“必须有一个组件”。

例如，卡片里的时长文字暂时只有一行，没有必要单独拆成 `DurationLabel`。如果后来时长包含时区、跨日或多种显示规则，再拆出来才有实际价值。组件边界不是一次决定后永远不变。

这里也能看出“一个组件只关心一件事”不是“一行 JSX 一个组件”。`WorkshopCard` 同时显示名称、时长和报名情况，仍然只负责描述一项工作坊。

## 第二步：先让静态界面正确

静态版本是“数据进入，界面出来”，不是把内容硬编码在 HTML 里。父组件通过属性（props）把数据传给子组件，子组件根据这些输入返回 JSX，也就是描述界面的 JavaScript 语法。

此时不需要状态（state）。先确认列表层级、字段显示、分组和空结果的表达，再处理用户怎样改变它们，可以避免把展示问题与交互问题混在一起。

例如，先给结果区固定条件：

```jsx
function StaticDirectory({ sessions }) {
  return (
    <section>
      <h1>周末工作坊</h1>
      <div>
        <label>
          工作坊名称
          <input value="" disabled />
        </label>
        <label>
          <input type="checkbox" checked={false} disabled />
          只看可报名
        </label>
      </div>
      <WorkshopList
        sessions={sessions}
        query=""
        acceptingOnly={false}
      />
    </section>
  );
}
```

这里的 `WorkshopList` 使用后文相同的展示实现；输入控件暂时禁用，只用于摆出静态界面。把固定 `query` 改成“植物”，就应显示相应的两项结果。**能通过不同 props 得到不同画面，并不意味着组件已经需要自己的 state。**

搭建可以从外向内，也可以从内向外。小页面从 `WorkshopDirectory` 开始容易看清整体；已有复杂卡片规范时，先把 `WorkshopCard` 做清楚，再组合成列表，也很自然。两种顺序都应先建立可预测的输入输出关系。

这时数据路径只有一个方向：

```text
目录数据 → 页面 → 列表 → 星期分组 → 卡片
```

这就是单向数据流（one-way data flow）：上层把值作为 props 向下传。子组件不应该为了方便显示而修改收到的数据。

## 第三步：找出最小但完整的状态

“最小”不是变量越少越好，而是不存可以可靠推导出的重复信息。“完整”则要求保留下来的数据足以还原所有需要展示的交互状态。

把页面涉及的数据逐项摊开：

| 数据 | 在这个页面中是否需要 state | 原因 |
|---|---|---|
| 原始工作坊目录 | 不需要 | 已经由父组件作为 props 提供 |
| 搜索文字 `query` | 需要 | 必须记住用户输入，不能从目录推导 |
| 仅可报名 `acceptingOnly` | 需要 | 必须记住用户选择，不能从搜索文字推导 |
| 筛选后的工作坊 | 不需要 | 由目录与两个条件算出 |
| 各星期分组 | 不需要 | 由筛选结果算出 |
| 结果总数 | 不需要 | 对分组中的项目数量求和即可 |

这里的判断有作用域：目录是这个组件的 props，不代表目录在整个应用中永远不能成为 state。获取远程数据的上层组件可能保存并更新它。同一个值在父组件中是 state，传到子组件后就是 props；这两个术语描述的是组件与数据之间的关系，不是数据的永久类别。

原文的排除思路可以理解为三个问题：它在这里是否固定？是否已经由上层提供？是否能从现有 props 或 state 计算？能排除的就不额外保存。

假如同时保存 `query` 和 `filteredSessions`，输入搜索词时就必须更新两份数据。以后目录刷新、开关变化、搜索被清空，都要记得同步筛选结果。任何一路漏掉，就可能出现输入框显示“植物”、列表却仍是全部工作坊的矛盾。

相反，每次渲染直接调用：

```js
const exampleGroups = selectGroups(SESSIONS, '植物', true);
const exampleCount = exampleGroups.reduce(
  (total, group) => total + group.items.length,
  0
);

console.log(exampleCount); // 1
```

就只有一套事实。结果来自当前条件，不需要再安排一次更新把它们“同步起来”。计算量很小时，这也是最容易维护的形式；是否缓存计算属于后续性能问题，不是增加一份业务状态的理由。

## 第四步：决定谁拥有状态

确定了两个状态后，下一个问题不是“哪个组件里最方便写 `useState`”，而是“哪些组件需要根据它显示内容”。

- `WorkshopFilters` 需要 `query` 显示输入框内容，需要 `acceptingOnly` 显示勾选状态。
- `WorkshopList` 需要这两个值决定显示哪些工作坊。

它们最近的共同父组件是 `WorkshopDirectory`。把状态放在这里，两边就能读到同一份数据。

```jsx
const [query, setQuery] = useState('');
const [acceptingOnly, setAcceptingOnly] = useState(false);
```

`useState` 是 React 的 Hook：组件可以借它保留跨渲染的记忆。这两行应在 `WorkshopDirectory` 函数顶层调用，初始值对应“没有搜索限制、不过滤报名状态”。

如果把搜索文字放在 `WorkshopFilters` 内部，兄弟组件 `WorkshopList` 就无法直接拿到它；再让两个组件各存一份，只会重新制造同步问题。把状态提升到共同父组件，解决的是共享事实的归属，而不只是减少重复代码。

共同父组件也不是机械的唯一答案。更高层如果还要显示搜索条件摘要，可以让更高层拥有状态。若现有层级里没有合适的拥有者，也可以增加一个协调组件。但没必要因为两个兄弟组件要共享，就把状态直接放进整个应用的根节点或全局容器。

值传下去以后，输入框和结果列表已经可以反映同一份状态。但输入框只有 `value={query}`、没有更新回调时，用户仍不能正常编辑它。这个阶段只是完成了“状态怎样决定界面”，还没有完成“操作怎样改变状态”。

## 第五步：接上反向数据流

反向数据流（inverse data flow）指子组件把用户的操作意图通知上层，而不是把 props 变成可任意写入的共享变量。

父组件把回调函数作为 props 传下去。子组件在事件发生时调用回调，并带上新值。状态拥有者据此更新 state，新的值再沿组件树向下传。

下面把前面的 `SESSIONS`、`selectGroups` 与这一段放在同一个模块中，就是完整示例：

```jsx
import { useState } from 'react';

function WorkshopFilters({
  query,
  acceptingOnly,
  onQueryChange,
  onAcceptingOnlyChange
}) {
  return (
    <div>
      <label>
        工作坊名称
        <input
          value={query}
          onChange={event => onQueryChange(event.target.value)}
        />
      </label>
      <label>
        <input
          type="checkbox"
          checked={acceptingOnly}
          onChange={event => onAcceptingOnlyChange(event.target.checked)}
        />
        只看可报名
      </label>
    </div>
  );
}

function WorkshopCard({ session }) {
  return (
    <li>
      <h3>{session.title}</h3>
      <p>{session.minutes} 分钟 · {session.accepting ? '可报名' : '已满额'}</p>
    </li>
  );
}

function DaySection({ day, items }) {
  return (
    <section>
      <h2>{day}</h2>
      <ul>
        {items.map(session => (
          <WorkshopCard key={session.id} session={session} />
        ))}
      </ul>
    </section>
  );
}

function WorkshopList({ sessions, query, acceptingOnly }) {
  const groups = selectGroups(sessions, query, acceptingOnly);
  const count = groups.reduce((total, group) => total + group.items.length, 0);

  return (
    <div>
      <p>找到 {count} 项工作坊</p>
      {count === 0 ? (
        <p>没有符合条件的工作坊。</p>
      ) : (
        groups.map(group => (
          <DaySection key={group.day} day={group.day} items={group.items} />
        ))
      )}
    </div>
  );
}

function WorkshopDirectory({ sessions }) {
  const [query, setQuery] = useState('');
  const [acceptingOnly, setAcceptingOnly] = useState(false);

  return (
    <section>
      <h1>周末工作坊</h1>
      <WorkshopFilters
        query={query}
        acceptingOnly={acceptingOnly}
        onQueryChange={setQuery}
        onAcceptingOnlyChange={setAcceptingOnly}
      />
      <WorkshopList
        sessions={sessions}
        query={query}
        acceptingOnly={acceptingOnly}
      />
    </section>
  );
}

export default function App() {
  return <WorkshopDirectory sessions={SESSIONS} />;
}
```

输入“植物”时，实际发生的是：

1. 输入框的 `onChange` 取得当前文字。
2. `WorkshopFilters` 调用 `onQueryChange`；这里传入的函数就是父组件的 `setQuery`。
3. React 为状态更新安排重新渲染。
4. 父组件这次读到新的 `query`，把它同时传给输入区和结果区。
5. 输入框显示新文字，列表使用新条件重新计算，两者保持一致。

对于复选框，所需的是布尔值 `event.target.checked`，不是通常表示字符串的 `event.target.value`。这是控件语义的差别，不能把所有 `onChange` 都写成读取 `value`。

这样的输入叫受控输入（controlled input）：React state 决定控件显示的值，事件回调负责把用户编辑送回状态拥有者。只提供 `value` 却不更新对应 state，等于告诉 React 一直使用旧值，而不是实现了自动双向绑定。

“只有父组件能改变自己的状态”更准确地说是：更新权由状态拥有者定义和提供。子组件当然可以调用父组件传来的 setter；它不能擅自改写 props，也不应该另建一份影子状态。把回调命名为 `onQueryChange`，还让子组件只关心“报告输入变化”，不依赖上层具体怎样存储它。

## 五步合起来看

拆组件是在安排展示职责；选择 state 是在确定必须保留的事实；选择拥有者是在确定谁负责这些事实；回调则把操作接回负责的位置。

整个工作坊页面只保存搜索文字和开关值，却能显示输入状态、报名筛选、星期分组、结果数量与空结果。这不是少做功能，而是让更多界面信息从同一套事实派生，减少互相矛盾的可能。

原文的五步适合说明组件与局部交互的建立过程，不包含远程请求、错误重试、路由或大型状态管理方案。这里假设目录已经以有效数据传入，名称搜索采用简单字符串包含匹配。

## 来源

- React 官方文档：[Thinking in React](https://react.dev/learn/thinking-in-react)。覆盖从草图、五步构建到结尾延伸入口；本文使用独立的工作坊目录示例，不复写原文商品表代码。
