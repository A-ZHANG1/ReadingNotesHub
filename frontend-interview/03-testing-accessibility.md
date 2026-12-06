# 测试与可访问性：沿着用户完成任务的路径建立信心

## 先抓住主干

一个任务搜索框可能通过了全部单元测试，却仍然不能使用：鼠标点击有反应，键盘无法选建议；请求成功了，页面仍显示旧结果；视觉上高亮第二项，读屏软件却还在报告第一项。

**本章主干：从用户怎样找到控件、执行动作、理解状态并完成任务出发，把这些可观察行为写成可重复验证的契约。**

“可观察”不仅是看见文字。它也包括键盘焦点在哪里、辅助技术能获得什么名称和状态、错误后能否继续操作。测试与可访问性因此不是两条互不相干的检查线：前者验证行为，后者要求这些行为也向不同输入方式和感知方式开放。

### 必要的前置概念

- **DOM** 是浏览器中的页面节点结构。组件的内部变量不等于用户得到的页面。
- **可访问性语义** 描述控件是什么、叫什么、有什么状态。例如按钮的角色是 `button`，名称是“搜索任务”，状态可能是禁用。
- **断言** 是对结果的明确要求，例如“结果恰好有两项，且顺序正确”，不是“执行到这里没有异常”。
- **异步** 表示动作与结果不是同一时刻发生。点击后可能要经过请求、响应处理和下一次渲染。
- **焦点** 是当前接收键盘操作的位置；**选中** 是某个选项的状态；**确认值** 是产品最终接受的值。三者不能混为一谈。

```text
主干：用户能够可靠地完成任务
├─ 分支一：测试什么——Testing Library Guiding Principles
│  ├─ 面向 DOM 和用户行为，不锁死组件内部结构
│  └─ 用结果证明行为，而非用调用次数代替结果
├─ 分支二：怎样可靠地验证——Playwright Best Practices
│  ├─ 有语义的定位、受控数据、独立场景
│  └─ 等条件成立，不猜机器需要睡多久
└─ 分支三：怎样让更多用户完成——APG Combobox Pattern
   ├─ 原生控件与自定义组合框的取舍
   ├─ 输入、候选项、焦点、选中和确认值的状态关系
   └─ 键盘与辅助技术的交互契约
```

第一条分支决定测试观察什么；第二条决定证据是否可靠；第三条把“用户”扩展到键盘和辅助技术用户。它们共享主干，但不能互相代替：定位器能找到组合框，不等于组合框的键盘行为正确。

### 本章材料与执行边界

阅读日期：2026-12-06。三个指定页面均已读取；APG 页面分两段读取到正文末尾。另读取两个官方补充页面，分别用于异步 API 和自动可访问性检测边界。没有继续读取这些页面链接的全部示例、规范或课程。

以下代码、任务名称、接口和步骤均为原创教学示例。**没有安装依赖，没有运行组件测试、Playwright、axe 或真实屏幕阅读器，也没有打开浏览器 UI。** 带预期结果的步骤是推演，不是实际通过记录。示例依赖假设的应用组件和测试配置，不能把复制代码等同于得到完整可运行项目。

## 分支一：Testing Library——先决定什么值得测试

指定来源：[Guiding Principles](https://testing-library.com/docs/guiding-principles/)。

### 1.1 这篇短文真正约束的是什么

这不是完整的测试教程，而是工具设计原则。页面强调：与渲染有关的操作应面向 DOM 节点，而不是组件实例；工具应鼓励接近用户实际使用的测试；API 应保持简单、灵活。它同时承认模拟浏览器与真人使用之间存在取舍。

把这个原则转成工程判断：如果组件从 `useState` 改成 reducer，而输入框、按钮、状态提示和搜索结果完全相同，用户行为测试通常不应失败。相反，如果内部 `search()` 已被调用，但结果从来没有显示，测试应该失败。

这不是说内部逻辑不能测。排序函数、权限判断或复杂状态机仍可以有直接的单元测试。区别在于证据的对象：纯函数测试证明函数映射；组件行为测试证明用户动作经组件接线后产生的页面结果。用前者替代后者，会漏掉“算法正确但按钮没有接上”的错误。

### 1.2 原创场景：搜索任务

假设 `TaskSearch` 的公开契约如下：

1. 输入框由可见标签“搜索任务”命名，按钮名称为“搜索”。
2. 输入“整理”并提交后，显示“正在搜索…”。
3. `search(query)` 成功返回任务数组；页面显示具有名称“任务列表”的列表及状态“找到 2 项任务”。
4. 失败时显示 `role="alert"` 的“搜索失败，请重试”，保留用户输入，恢复提交能力。
5. 没有提交时不调用搜索接口。此处只讨论普通搜索，不加入组合框建议功能。

示例输入：

```js
[
  { id: 'task-a', title: '整理测试笔记' },
  { id: 'task-b', title: '整理键盘笔记' }
]
```

预期不是“数组长度是 2”，而是用户在任务列表中得到这两个名称，顺序正确，同时知道搜索已经结束。

### 1.3 从输入到结果的一段组件测试

以下使用 React Testing Library、user-event、Vitest 和 jest-dom 的常见组合。`TaskSearch` 是上述契约对应的假设组件，不在本文中提供实现；项目还需要 JSX、DOM 测试环境及正确的依赖配置。`userEvent` 示例是教学用法，不是指定 Guiding Principles 页面直接列出的 API。

```tsx
import { act, render, screen, within } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, test, vi } from 'vitest';
import '@testing-library/jest-dom/vitest';
import { TaskSearch } from './TaskSearch';

type Task = { id: string; title: string };

test('搜索期间给出反馈，完成后展示精确结果', async () => {
  let complete!: (tasks: Task[]) => void;
  const pending = new Promise<Task[]>(resolve => {
    complete = resolve;
  });
  const search = vi.fn((_query: string) => pending);
  const user = userEvent.setup();

  render(<TaskSearch search={search} />);
  await user.type(screen.getByRole('textbox', { name: '搜索任务' }), '整理');
  await user.click(screen.getByRole('button', { name: '搜索', exact: true }));

  expect(search).toHaveBeenCalledWith('整理');
  expect(await screen.findByText('正在搜索…')).toBeVisible();

  await act(async () => {
    complete([
      { id: 'task-a', title: '整理测试笔记' },
      { id: 'task-b', title: '整理键盘笔记' }
    ]);
    await pending;
  });

  const list = await screen.findByRole('list', { name: '任务列表' });
  const items = within(list).getAllByRole('listitem');
  expect(items).toHaveLength(2);
  expect(items[0]).toHaveTextContent(/^整理测试笔记$/);
  expect(items[1]).toHaveTextContent(/^整理键盘笔记$/);
  expect(await screen.findByText('找到 2 项任务')).toBeVisible();
  expect(screen.queryByText('正在搜索…')).not.toBeInTheDocument();
});
```

逐步推演：

1. 测试建立一个暂不完成的 Promise。这样“正在搜索”不会因机器太快而一闪而过，测试可以明确观察中间状态。
2. 通过标签对应的角色名称输入，通过按钮名称提交。没有直接调用组件内部的提交处理函数。
3. 验证接口收到“整理”，这证明接线的一部分；它仍不是用户结果，所以继续检查 DOM。
4. 在 `act` 中完成受控 Promise，让 React 处理由这次完成引起的更新，再等待结果。
5. 检查完整列表，而不是只检查“整理测试笔记”出现在页面某处。否则旧列表中残留了该文字也可能让测试误过。

**反例：** 删除第二条结果的渲染代码，但保留请求逻辑。只断言 `search` 调用过一次的测试仍会通过；上面的长度和文本断言应失败。再把列表套上一层新的布局容器，上面的测试则不应仅因为 DOM 层级变化而失败。

这就是“对错误敏感，对无关重构不敏感”的目标。它不是永远不改测试：产品明确将按钮改名，或者有意改变结果顺序，公开契约变化后测试也应更新。

### 1.4 `getBy`、`findBy`、`queryBy`：等待取决于预期时机

异步细节来自补充官方页面 [Async Methods](https://testing-library.com/docs/dom-testing-library/api-async/)，不能把这些细节都归给那篇原则短文。

| 意图 | 合适方式 | 为什么 |
|---|---|---|
| 控件现在就必须存在 | `getByRole(...)` | 缺失时立即报错，不掩盖页面初始结构问题 |
| 用户操作后应当出现 | `await findByRole(...)` | 在有限超时内重试查询 |
| 确认当前不存在 | `queryByText(...)` 配合否定断言 | 未找到时返回 `null`，适合检查不存在 |
| 等待已有元素离开 DOM | `waitForElementToBeRemoved(...)` | 必须在元素尚存在时开始等待 |
| 等待其他可断言条件 | `await waitFor(() => expect(...))` | 条件未满足时由断言抛错，触发重试 |

`queryBy` 本身不等待。如果点击之后立即断言“错误不存在”，异步失败还没发生也会通过。应该先等这一次操作完成的正面证据，再检查最终状态；如果要验证错误确实出现，就正向等待错误。

`waitFor(() => false)` 不会按你期望的方式持续重试，因为重试需要回调抛错。另一个危险写法是：

```tsx
await waitFor(async () => {
  await user.click(searchButton);
  expect(screen.getByText('找到 2 项任务')).toBeVisible();
});
```

一旦重试，点击也会重复，可能发出多次请求。应先执行一次动作，再让等待回调只观察结果。工具的重试机制不应该改变被测行为。

### 1.5 等条件不是“换一种睡眠”

固定等待 `500ms` 的隐含假设是所有环境都在这个时间内完成。现实中它有两种坏结果：快机器白等，慢机器偶发失败。把它改为 `5000ms` 只是移动失败阈值。

条件等待的逻辑不同：**结果成立就继续，超过有界时间仍不成立就带证据失败。** 它也不是万能确定性：如果后端数据随机变化、多个测试改同一条记录，再好的等待仍会得到不同答案。因此可靠异步测试至少要控制输入、控制外部响应，并等正确的用户结果。

如果验证的是“输入停顿 300ms 才发请求”的防抖规则，时间本身就是产品契约，可以在合适的单元测试中使用测试运行器的可控时钟，并按所用 user-event 版本配置计时器推进。若验证的是“请求完成后显示列表”，时间不是契约，应该控制请求完成而非睡眠。可控时钟不会自动完成真实网络请求。

## 分支二：Playwright——让浏览器层面的证据可靠

指定来源：[Best Practices](https://playwright.dev/docs/best-practices)。

### 2.1 它和组件测试的不同职责

这篇文档把面向用户的行为、测试隔离、定位器、等待和诊断串成一套实践。Playwright 在真实浏览器引擎中验证页面，可以发现组件测试环境不擅长覆盖的焦点行为、导航、实际浏览器交互等问题；代价是运行和诊断成本通常更高。

合理组合是：纯逻辑测试覆盖大量算法边界；组件测试覆盖输入、加载、成功和失败状态；浏览器测试覆盖关键跨层旅程与真实交互。不要为了“更真实”把每个排序分支都搬到端到端测试，也不要因为组件测试很多就省掉关键键盘流程。

### 2.2 定位器是在声明“我在找什么”

优先使用角色和可访问名称，例如：

```ts
const searchBox = page.getByRole('textbox', { name: '搜索任务' });
const searchButton = page.getByRole('button', { name: '搜索', exact: true });
```

这同时约束控件的角色与名称。`div:nth-child(3) > span.action` 约束的是布局；只要插入一行说明，目标就可能改变。

遇到多个“删除”按钮，不要立即用 `.first()` 消除报错。先找到“整理测试笔记”所属的任务项，再在它里面找按钮：

```ts
const task = page.getByRole('listitem').filter({
  has: page.getByRole('heading', { name: '整理测试笔记', exact: true })
});
await task.getByRole('button', { name: '删除', exact: true }).click();
await expect(task).toHaveCount(0);
```

这段示例假设任务卡片用标题元素呈现名称，与后文只有纯文本的搜索结果列表是两个不同的 UI 示例。定位前必须确认实际语义，不能凭测试需要给页面添加虚假的标题或角色。

测试 ID 也不是禁用品：没有自然语义、但确有稳定定位需求的图形区域，可以用显式测试契约。CSS 也可以用于结构专项检查。关键是不要为了让脆弱测试通过而跳过真正的名称缺失或重复目标问题。

另外，定位成功只说明查询条件匹配，不证明名称对用户有意义。“按钮 1”可以被定位，却很难帮助用户理解操作。

### 2.3 原创浏览器测试：明确成功与失败的页面结果

假设项目已有 Playwright 配置和受控测试站点，`baseURL` 指向该站点；`/tasks` 页面实现前述搜索契约，提交后请求 `GET /api/tasks?q=整理`，响应体为 `{ tasks: [...] }`。页面中只有一个名为“搜索状态”的 `role="status"`，结果列表项只包含任务标题。此例不提供站点实现和配置。

```ts
import { test, expect } from '@playwright/test';

test('搜索只展示本次响应中的任务', async ({ page }) => {
  await page.route('**/api/tasks?*', async route => {
    const url = new URL(route.request().url());
    const tasks = url.searchParams.get('q') === '整理'
      ? [
          { id: 'task-a', title: '整理测试笔记' },
          { id: 'task-b', title: '整理键盘笔记' }
        ]
      : [];
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify({ tasks })
    });
  });

  await page.goto('/tasks');
  await page.getByRole('textbox', { name: '搜索任务' }).fill('整理');
  await page.getByRole('button', { name: '搜索', exact: true }).click();

  const results = page.getByRole('list', { name: '任务列表' });
  await expect(results).toBeVisible();
  await expect(results.getByRole('listitem')).toHaveText([
    '整理测试笔记',
    '整理键盘笔记'
  ]);
  await expect(page.getByRole('status', { name: '搜索状态' }))
    .toHaveText('找到 2 项任务');
});

test('搜索失败后保留输入并恢复重试能力', async ({ page }) => {
  await page.route('**/api/tasks?*', route => route.fulfill({
    status: 503,
    contentType: 'application/json',
    body: JSON.stringify({ error: '暂时不可用' })
  }));

  await page.goto('/tasks');
  const input = page.getByRole('textbox', { name: '搜索任务' });
  const submit = page.getByRole('button', { name: '搜索', exact: true });
  await input.fill('整理');
  await submit.click();

  await expect(page.getByRole('alert')).toHaveText('搜索失败，请重试');
  await expect(input).toHaveValue('整理');
  await expect(submit).toBeEnabled();
  await expect(page.getByRole('status', { name: '搜索状态' }))
    .not.toHaveText('正在搜索…');
});
```

推演重点：

- 拦截在导航前注册，避免页面先请求、测试后准备数据。
- 成功用例的响应取决于 `q`。如果应用把输入错误地发成 `q=undefined`，结果断言应失败，不会被“所有请求都返回相同数据”的过度宽松 mock 掩盖。
- `toHaveText([...])` 同时约束匹配元素的数量、文本和顺序，能发现多余的旧结果，不只是发现某条任务存在。
- 失败用例等待失败提示后才断言保留输入和可重试状态，不在请求仍未结束时抢跑。
- 第二个测试证明按钮恢复可用，**尚未证明第二次请求真的能成功**。若需求是完整恢复旅程，应增加“第一次返回 503、第二次返回 200，点击重试并检查列表”的场景。不要把可点击说成已恢复。

这里验证的是浏览器前端在受控响应下的行为，不证明真实服务的认证、数据库、响应格式或可用性。少量针对受控后端的集成测试可以补这条证据链。不要把所有 mock 测试都命名为“真实端到端已通过”。

### 2.4 自动等待有边界

Playwright 的动作会做相应的可操作性检查。例如普通点击会等待必要的可见性、稳定性、接收事件和启用状态。**按钮能点击，不等于搜索业务已完成。**

下面两个断言看起来接近，但意义不同：

```ts
// 只取得此刻的布尔结果；外层断言没有重试页面查询。
expect(await results.isVisible()).toBe(true);

// 在断言的超时范围内重新检查页面条件。
await expect(results).toBeVisible();
```

也不要把任意网络响应成功当成用户成功：响应到达后还可能解析失败或渲染失败。确实需要观察响应时，应在触发动作前建立响应等待，并在响应之后继续断言页面结果，避免漏掉很快完成的响应。不要用“网络安静了”替代“这一轮查询显示了正确结果”；长连接、后台轮询和错误渲染都会破坏这种对应。

`force: true` 不应是解决点击失败的通用办法。它可能绕过部分用户本来必须满足的可操作条件，掩盖遮罩挡住按钮的问题。应先查看失败时控件为何不能操作。

### 2.5 隔离不只是“清除浏览器缓存”

文档要求测试互不依赖。使用 Playwright Test 默认的 `page` fixture 时，各测试拥有隔离的浏览器 context；但如果自行复用 context，这个前提就变了。

浏览器隔离也不会自动隔离服务器数据库。两个测试即使用不同 cookie，同时修改数据库中的 `task-a`，仍会互相影响。做真实集成测试时，应给每个测试准备自己的数据命名空间或记录，并有可靠清理策略。不要在共享环境中清空整个数据库来图方便。

独立性可以这样检查：

1. 单独运行失败测试，是否仍能复现？
2. 改变执行顺序，是否还成立？
3. 并行运行时，有没有共享用户、任务记录或全局变量？
4. 重试是否从干净的初始条件开始，而不是消费上一次留下的结果？

`beforeEach` 适合复用准备步骤，不是让测试 B 依赖测试 A 完成登录。复用认证状态可以减少成本，但并不自动授权并行修改同一账号下的业务数据。

### 2.6 有意义的断言与失败诊断

| 弱证据 | 漏掉的问题 | 更贴近目标的证据 |
|---|---|---|
| 点击未抛异常 | 事件处理函数根本没更新结果 | 列表内容、状态及错误反馈 |
| 页面包含“整理” | 可能只是输入框或旧结果文字 | 将查询限定到结果区域，检查精确条目 |
| HTTP 为 200 | 前端仍可能显示失败或旧数据 | 页面呈现本次响应对应的结果 |
| 按钮启用 | 再试一次仍可能失败 | 执行重试并验证成功结果 |
| axe 没有 violation | 可能键盘无法选择任何选项 | 状态扫描加键盘行为和人工评估 |

当测试失败，先分辨它是产品缺陷、数据污染、定位歧义还是环境问题。官方文档推荐使用 trace 查看动作时间线、DOM 快照和请求。截图说明某一刻的外观，通常不能独自解释谁先发生。重试用于提供诊断和发现偶发性，不应将“第二次绿了”解释成没有缺陷。

多浏览器测试、固定视觉测试环境、类型检查以及缺失 `await` 的 lint 规则有助于提高证据质量。它们仍有范围边界：三个浏览器引擎通过，不等于所有设备、辅助技术组合和网络条件都已经验收。

## 分支三：APG Combobox——把“能选一个值”拆成正确状态

指定来源：[Combobox Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)。

### 3.1 为什么一个下拉框会这么复杂

组合框由显示或输入值的控件和关联弹层组成。弹层不一定是列表，也可以是 grid、tree 或 dialog。用户需要同时理解：这里输入什么、当前值是什么、建议是否展开、现在浏览哪一项、怎样确认或取消。

APG 给出交互模式及可选行为，不是把所有键盘规则自动附加到 DOM 的库，也不是一份“照抄属性即可保证所有用户可用”的证书。本文主要深入 **listbox 弹层**，最后明确其他弹层的差别；没有逐个运行 APG 示例。

### 3.2 先选原生语义，再决定是否需要自定义

只有“待处理、进行中、已完成”三种固定状态，而且无需输入过滤时，优先考虑原生 `<select>`：

```html
<label for="task-status">任务状态</label>
<select id="task-status" name="status">
  <option value="todo">待处理</option>
  <option value="doing">进行中</option>
  <option value="done">已完成</option>
</select>
```

浏览器负责大量语义和键盘交互。无需为了“加强可访问性”给每个原生元素重复添加 role，也不应强行把自定义 listbox 的键盘假设套给原生选择器；不同平台的原生交互可能不同。

当需求确实是输入任务关键词并实时提供建议，普通固定选项 `<select>` 不再匹配需求，这时才考虑可编辑组合框。收益是灵活的筛选与展示；成本是自行维护展开、活动项、输入编辑、确认、取消、滚动可见性以及辅助技术支持。

相似外观不等于相同语义。菜单按钮主要打开操作菜单，不适合只为了样式就冒充一个需要表示当前值的表单组合框。普通 `<div>` 加 `role="combobox"` 也不会自动变得可聚焦、可输入或能处理方向键。

### 3.3 可编辑与仅选择不是同一种产品

| 维度 | 可编辑 editable | 仅选择 select-only |
|---|---|---|
| 能否编辑字符串 | 能，通常基于文本输入元素 | 不能直接编辑值 |
| 字符键的用途 | 输入和修改文字 | 可以做按前缀查找候选项，不是输入自由文本 |
| 值的范围 | 可以允许任意字符串，也可以只接受预定义值 | 从候选集合选择 |
| 必须保护的交互 | 光标移动、文本选择、删除、平台编辑快捷键 | 选择导航、确认、取消及合理的快捷查找 |
| 示例 | 输入“整理”查找任务建议 | 在固定任务状态中选择“进行中” |

“允许输入”不等于“允许任意值提交”。如果可编辑组合框只接受现有任务，用户输入了不存在的名字，必须有明确校验与反馈；如果是自由搜索框，无建议不等于输入非法。这是产品契约，不能由一个 `aria-autocomplete` 属性替你决定。

### 3.4 自动完成模式会改变失焦和确认行为

APG 区分的几个模式有实际差异：

- **无自动完成：** 输入不改变弹层建议集合，例如始终显示最近使用的任务。
- **列表、手动选择：** 建议与输入对应，但不自动替用户接受第一项；没有选择时可以保留输入字符串。
- **列表、自动选择：** 第一项自动成为候选选中项，失焦时通常按模式接受它，除非用户改选或改变输入。
- **列表加行内补全：** 在自动选择的基础上，把未输入的补全部分展示在输入框中，并使其处于文本选中状态。

`aria-autocomplete="list"` 本身不能区分“手动选择”和“自动选择”的完整行为，必须实现并测试具体交互。不要看到属性相同就认为 Tab 离开时的结果必定相同。

例如输入“整”后有“整理测试笔记”。手动选择模式允许用户暂时保留“整”；自动选择模式可能在失焦后得到完整任务名。测试如果只检查弹层中有这条建议，会错过这个产品差异。

### 3.5 DOM 焦点、活动项、选中项和确认值

这是最容易混淆的部分。以可编辑、手动选择、listbox 弹层为例：

1. **DOM 焦点** 留在输入框，键盘编辑仍以它为入口。
2. **活动项** 是当前在建议列表中导航到的项，由输入框的 `aria-activedescendant` 指向。
3. **弹层选中项** 在该模式的 listbox 中跟随活动焦点，用 `aria-selected="true"` 表示，最多一个。
4. **产品已确认值** 是用户接受后的结果，例如 Enter 后写入输入框的完整任务名。它不是一个叫作 `aria-committed` 的属性，也不必随每次方向键导航立即改变。

因此，“列表里第二项已选中”可以与“输入框仍显示用户原来输入的‘整’”同时成立。不要错误地教成 listbox 活动项永远不能选中；也不要把 `aria-selected=true` 自动理解为表单已经提交。

下面是**按一次方向键后展开状态的静态快照**，不是完整可交互组件：

```html
<label for="task-query">任务建议</label>
<input
  id="task-query"
  type="text"
  role="combobox"
  aria-autocomplete="list"
  aria-expanded="true"
  aria-controls="task-suggestions"
  aria-activedescendant="suggestion-a"
  value="整"
>
<ul id="task-suggestions" role="listbox" aria-label="任务建议列表">
  <li id="suggestion-a" role="option" aria-selected="true">整理测试笔记</li>
  <li id="suggestion-b" role="option" aria-selected="false">整理键盘笔记</li>
</ul>
```

逐项理解：

- `label` 提供名称“任务建议”；`value` 是“整”。名称说明字段用途，值说明当前内容，不能混成同一件事。
- `aria-controls` 指向弹层元素。APG 说明弹层可见时需要这个关系，引用已存在但隐藏的弹层也可以。
- `aria-expanded` 必须与实际可见状态同步。只把它设为 `true` 不会自动显示弹层。
- listbox 是 combobox 的隐含弹层类型；若弹层改为 grid、tree 或 dialog，需设置匹配的 `aria-haspopup`。不要随手写 `aria-haspopup="true"` 来表示“某种下拉列表”，该值表示 menu 语义。
- `aria-activedescendant` 的值必须解析到有效活动元素 ID；不能指向筛选后已卸载的节点。应用还需要让活动项滚动到可见范围并呈现视觉焦点，属性不会替你完成这些行为。
- 关闭弹层或移除活动项时，应更新或移除活动项引用。复制这个快照而不写事件和状态处理，键盘仍然不会工作。

### 3.6 明确一种行为，再写键盘状态表

以下是本章自定义示例选择的契约，而非宣称所有组合框必须完全如此：

- 可编辑、列表手动选择，允许任意搜索文本。
- 输入“整”后出现两条建议，但最初没有活动项。
- 下方向键逐项浏览；末尾再按保持在末项，不循环。
- Enter 接受活动建议并关闭弹层；没有活动建议时不在本示例中自动提交搜索。
- Escape 关闭弹层，保留输入中的草稿，不接受正在浏览的建议。
- Tab 正常离开控件并关闭弹层，不把候选项逐个加入页面 Tab 顺序。
- 不实现可选的 Alt 组合键；不拦截普通文本编辑键。

| 操作 | 输入内容 | 活动项 / 弹层选中项 | 弹层与焦点 |
|---|---|---|---|
| 输入“整” | 整 | 无 | 展开，DOM 焦点在输入框 |
| ArrowDown | 整 | 整理测试笔记 | 展开，DOM 焦点不移动 |
| 再按 ArrowDown | 整 | 整理键盘笔记 | 第二项应可见且 `aria-selected=true` |
| Enter | 整理键盘笔记 | 清除关闭状态下的活动引用 | 关闭，输入框保留焦点 |
| 重新输入“整”并浏览后按 Escape | 整 | 无 | 关闭，不擅自接受建议 |

这里 Escape 保留的是正在编辑的草稿。对于仅选择组合框，更常见的需求是：原已确认“待处理”，打开后浏览到“已完成”，按 Escape 仍保留“待处理”。两种情况都体现“浏览候选不等于确认更改”，但不能不分模式地要求 Escape 永远清空，或者永远恢复某一个字符串。APG 还标出了部分可选清空行为，团队要把选择写进契约。

APG 的 Down Arrow 规则也考虑自动选择模式：若第一条建议已经自动选中，按下方向键会进入其后的建议，不是再次机械地选第一条。

### 3.7 键盘细节与错误实现

对可编辑组合框，应保留浏览器提供的文本编辑能力。把每个 `keydown` 都 `preventDefault()` 会破坏光标移动、选中文本、删除及平台快捷键。中文等输入法的组合输入也需要实际测试，不能只用英文 `fill()` 的通过记录替代输入法验证。

APG 中上方向键打开并到最后一项、部分 Home/End 行为、Alt 加方向键等存在可选设计。不能把某个示例支持的全部可选键变成所有产品的强制清单；但选定的行为要一致、可发现、可验证。

默认列表弹层中的建议不应各自成为 Tab 停靠点。否则一个搜索框有两百条建议，键盘用户就可能需要按两百次 Tab 才能离开。

**其他弹层不能套用全部 listbox 规则：**

- grid 有二维导航，选中单位可能是一个格子或整行。
- tree 有展开折叠和层级导航；分类节点可能不可选，此时焦点与选中可以分离。
- dialog 弹层需要真正把 DOM 焦点移入对话框，遵循对话框交互，不能继续把输入框的 `aria-activedescendant` 当作对话框焦点管理。

### 3.8 原创键盘测试与逐步讲解

假设 `/task-suggestions-demo` 是一个确定性教学页面，固定建议为前述两项，实现 3.6 的手动选择契约。下例与普通搜索页不是同一组件，不访问真实搜索服务。应用及配置仍需另行提供。

```ts
import { test, expect } from '@playwright/test';

test('只浏览不改输入，Enter 才接受候选', async ({ page }) => {
  await page.goto('/task-suggestions-demo');
  const combo = page.getByRole('combobox', { name: '任务建议' });
  const popup = page.getByRole('listbox', { name: '任务建议列表' });
  const first = popup.getByRole('option', {
    name: '整理测试笔记', exact: true
  });
  const second = popup.getByRole('option', {
    name: '整理键盘笔记', exact: true
  });

  await combo.fill('整');
  await expect(combo).toHaveAttribute('aria-expanded', 'true');
  await expect(popup).toBeVisible();
  await expect(first).toHaveAttribute('id', /\S+/);
  await expect(second).toHaveAttribute('id', /\S+/);

  await combo.press('ArrowDown');
  await expect(combo).toBeFocused();
  await expect(combo).toHaveAttribute(
    'aria-activedescendant', (await first.getAttribute('id'))!
  );
  await expect(first).toHaveAttribute('aria-selected', 'true');
  await expect(combo).toHaveValue('整');

  await combo.press('ArrowDown');
  await expect(combo).toBeFocused();
  await expect(combo).toHaveAttribute(
    'aria-activedescendant', (await second.getAttribute('id'))!
  );
  await expect(second).toHaveAttribute('aria-selected', 'true');
  await expect(popup.getByRole('option', { selected: true })).toHaveCount(1);
  await expect(combo).toHaveValue('整');

  await combo.press('Enter');
  await expect(combo).toHaveValue('整理键盘笔记');
  await expect(combo).toHaveAttribute('aria-expanded', 'false');
  await expect(popup).toBeHidden();
  await expect(combo).toBeFocused();
});
```

这段测试刻意检查了 `aria-*`，并不违背“避免实现细节”：此时这些属性是暴露给辅助技术的行为契约，不是组件内部私有状态。读取实际选项 ID 再比对关系，可以避免把某个自动生成 ID 字符串写死。

它会发现这些错误：方向键改了样式却没改活动项引用；DOM 焦点被移到了选项；第一项和第二项同时选中；浏览过程中错误地覆盖用户输入；Enter 只关闭却没写入接受值。

它尚未证明：ID 在整个页面唯一、远处的活动项确实滚动可见、Tab 不陷入列表、Escape 正确取消、真实屏幕阅读器正确播报。它从 `fill()` 开始，也不是页面自然 Tab 顺序测试。应针对这些风险分别补充，而不是把一个测试命名为“组合框完全可访问”。

### 3.9 异步建议：旧响应可能击穿正确的键盘模型

考虑两次搜索：

1. 输入“整”，发出请求 A。
2. 继续输入“整理键”，发出请求 B。
3. B 先返回，只包含“整理键盘笔记”。
4. A 后返回两条旧建议。

如果 A 覆盖 B，文字输入、建议集合和活动项引用就不再属于同一轮查询。用户可能按 Enter 接受自己没有打算选择的值。

最小设计原则是只接受当前查询对应的响应。可用请求序号或查询标识判断；取消旧请求可以节约资源，但取消操作本身不保证旧回调一定不会执行，因此仍需检查响应归属。结果刷新后还要修正不再存在的活动项 ID。

测试应使用两个可独立完成的 Promise 或受控响应门闩，先释放 B、再释放 A，观察最终建议仍对应“整理键”。不要用“一次延迟 200ms，另一次 500ms”来假装保证顺序；资源压力可以改变时序。上面的顺序是测试设计推演，本章没有实际执行。

## 汇合：自动检测能证明什么，不能证明什么

补充来源：[Playwright Accessibility testing](https://playwright.dev/docs/accessibility-testing)。

自动扫描擅长发现部分缺失名称、无效属性、某些对比度或语义问题。它扫描的是调用时的页面状态；关闭状态下的扫描不能代表展开后的列表，没有进入的错误状态也不在已验证范围内。

完整的证据应按问题分层：

| 层次 | 能提供的证据 | 不能据此宣称 |
|---|---|---|
| 语义定位和静态规则扫描 | 当前状态的部分名称、角色、关系与规则检查 | 全部 WCAG 条款已满足 |
| 键盘行为自动测试 | 指定路径的焦点、输入、选中、确认和退出状态 | 所有键盘路径、输入法或辅助技术均可用 |
| 浏览器及屏幕阅读器人工检查 | 指定组合下实际播报、导航与理解情况 | 所有平台结果相同 |
| 包容性用户测试 | 实际任务完成中的困难和误解 | 取代技术规范检查或覆盖所有用户 |

例如名称是“任务建议”，展开状态和活动项 ID 都正确，但每按一次方向键都重复播报整页内容，用户体验仍可能很差。又如错误文字存在，但没有被及时感知，结构检查也不能替代实际操作判断。

扫描结果为空应表述为“这些页面状态、这些规则下没有检测到违规”，不是“无障碍认证通过”。结果中的不确定项也要看，不能只看 `violations.length`。如果排除了一个节点，往往连它的后代和其他规则也一起排除了，不能把排除当修复。

一个可执行的人工验收脚本可以是：不碰鼠标，从前一个控件 Tab 到输入框；确认名称和值；输入查询并听取状态；用方向键浏览；确认和取消分别测试；Tab 离开；再在无结果与失败状态重复。记录浏览器、操作系统、辅助技术版本和测试状态。**此处是建议脚本，未进行人工验收。**

## 面试迁移：从背 API 到解释证据

### 问题一：为什么用户行为测试更耐重构？是否意味着完全不能 mock？

回答提纲：耐重构来自观察契约而非组件内部结构，不是来自某个库名。把 `useState` 改成 reducer 不应改变测试结果，把按钮误接到另一项任务应该失败。mock 可以稳定不可控依赖，但应保留自己负责的交互路径；mock 掉整个被测组件当然无法证明它的行为。受控前端测试和真实后端集成测试各自证明不同范围。

### 问题二：为什么 `await click()` 后仍要等待断言？是否应该统一加 sleep？

回答提纲：点击完成说明动作已执行及相关动作条件满足，不说明业务异步链结束。等待正确结果，例如本次查询的精确任务列表；不是等待任意 HTTP 成功或任意文字出现。固定 sleep 把环境速度当契约，既慢又不稳定。对于时间本身的产品规则使用可控时钟，对于响应顺序使用受控 Promise，并保持有界超时。

### 问题三：方向键移动时，组合框焦点究竟在哪里？

回答提纲：先说明弹层类型。listbox 模式中 DOM 焦点保持在组合框，`aria-activedescendant` 表达弹层活动项，单选状态随活动焦点移动，但接受值可以等 Enter 才改变。dialog 例外，DOM 焦点进入对话框。不能用“焦点永远留输入框”覆盖所有组合框。

### 问题四：如何证明选择器可访问？

回答提纲：不能一次性笼统证明。先选适当原生控件或明确自定义模式；定义输入、展开、导航、确认、取消和错误契约；检查角色、名称、关系；用自动测试验证关键状态转换；再用实际键盘、浏览器和辅助技术检查播报和任务完成。报告必须说明场景、环境、工具及未覆盖部分。

### 问题五：测试变慢又偶发失败，你会先做什么？

回答提纲：先分类失败而不是增加全部超时。看 trace 确认定位是否歧义、等待是否匹配目标、请求是否受控、数据是否共享。将第三方依赖从前端确定性测试中隔离；把与业务时间无关的 sleep 改为结果等待；保留少量集成证据。只有定位瓶颈后才讨论并行和分片，否则只是并行制造同一份数据竞争。

## 小自测：先作答，再看解析

### 题目

1. `await waitFor(() => screen.queryByText('完成'))` 在文本尚未出现时一定会继续重试吗？
2. 同一测试文件中，A 创建任务，B 删除 A 的任务。两个测试均通过，是否已经做到隔离？
3. 组合框第一个选项 `aria-selected="true"`，输入仍是“整”。这一定是错误吗？
4. 可编辑框与仅选择框都允许按字母跳到候选，所以两者等价，对吗？
5. 下拉框没有打开时，axe 扫描零违规，是否证明弹层键盘可用？
6. 网络响应成功后仍显示上次结果，应修改接口断言还是增加页面结果断言？
7. 一个 dialog 弹层的 combobox 一直让 DOM 焦点留在输入框，用 `aria-activedescendant` 指向对话框按钮，是否可直接套用 listbox 模型？

### 答案与推理

1. **不一定，通常这是错误写法。** 查询返回 `null` 不会抛错，因此 `waitFor` 可以认为回调已完成。改用 `findByText`，或在回调里用会失败的断言。回调只观察，不重复触发动作。
2. **没有。** B 依赖 A 的副作用，单独或逆序运行就可能失败。B 应建立自己的初始记录；真实后端还需处理并行数据隔离。
3. **不一定。** 在本文手动接受的 listbox 模式中，弹层选中项跟随活动焦点，输入草稿在确认前可以不变。还需检查焦点、模式和确认行为，不能只看一个属性。
4. **不对。** 仅选择的字母导航寻找现有选项，不是在编辑自由文本；可编辑框要维护光标、文本选择、输入法和输入合法性。
5. **不能。** 扫描状态没有覆盖已展开弹层，更没有执行键盘路径；规则扫描也无法覆盖全部可访问性问题。
6. **需要页面结果断言。** HTTP 成功与渲染成功是两件事。还要确保断言绑定本次查询，避免旧结果恰好包含同名文字。
7. **不能。** APG 明确区分 dialog，DOM 焦点应进入对话框并按对话框规则管理，关闭后再正确返回。

## 推荐阅读顺序与来源

1. **先读原则，决定观察对象。** [Testing Library — Guiding Principles](https://testing-library.com/docs/guiding-principles/)。篇幅很短，不应被当作完整 API 教程。
2. **再读执行机制。** [Playwright — Best Practices](https://playwright.dev/docs/best-practices)。重点把定位、独立数据、等待和诊断联系到一条实际旅程。
3. **然后深读一个复杂控件模式。** [WAI-ARIA APG — Combobox Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/)。先理解 editable/select-only 和自动完成模式，再读 listbox 键盘交互及属性，最后比较其他弹层。不要一开始就背所有可选按键。
4. **按需补异步 API。** [Testing Library — Async Methods](https://testing-library.com/docs/dom-testing-library/api-async/)。重点是抛错触发重试、元素移除的前置条件和 Promise 等待。
5. **最后校准结论的边界。** [Playwright — Accessibility testing](https://playwright.dev/docs/accessibility-testing)。理解状态扫描、排除范围、不确定结果和人工评估的必要性。

回到主干：最有说服力的测试不是“用了多少工具”，而是能准确说明哪类用户、在什么状态下、通过什么动作、得到什么结果；同时清楚承认哪些路径还没有被验证。
