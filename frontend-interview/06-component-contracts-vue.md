# 06｜组件契约：从组件库的复用边界，到 Vue 的状态流

## 树干：复用的不是一张界面，而是一份别人可以依赖的约定

一个搜索框在三个页面里长得一样，是否就应该抽成公共组件？把 Vue 2 的项目升级到 Vue 3，是否只要把几个属性重命名？这两道题表面上分别属于架构和语法，实际都在问：**谁拥有状态和规则，调用方可以依赖什么，改变约定时谁承担迁移成本？**

本章的一句话树干是：**稳定组件通过明确的输入、输出和职责边界，把可以共享的行为留在组件内，把业务决策和状态所有权留给合适的调用方。**

先掌握四个前置概念：

- **组件契约**：不只是参数名字，还包括参数类型、默认值、事件载荷、触发时机、可访问性行为和兼容承诺。
- **状态所有者**：负责保存“当前认可的值”的地方。输入控件可以报告用户意图，不代表它拥有整个页面的数据。
- **设计令牌**：给颜色、间距等设计决策起稳定名称。语义令牌表达用途，例如“危险操作”，而不是暴露某个红色色号。
- **受控组件**：用于渲染的主要值来自父级；子级报告变化，父级接受后再把新值传回来。组件仍可以拥有焦点、展开状态等局部状态，不能因此推断所有状态都必须上提。

```text
树干：让调用方能依赖稳定契约
├─ A. 什么值得共享？
│  ├─ 设计规则与业务规则的分界
│  ├─ API、维护责任、隔离与发布
│  └─ 迁移成本与真实采用
├─ B. Vue 怎样表达契约？
│  ├─ prop 向下传值，事件向上报告
│  ├─ Vue 2 与 Vue 3 的 v-model 展开式
│  └─ 命名模型、多模型与修饰符
├─ C. 数据变化后做什么？
│  ├─ computed：从已有状态推导值
│  ├─ 可写 computed：把赋值转成更新请求
│  └─ watch：执行副作用并处理失效
└─ D. 怎样证明迁移正确？
   ├─ 原始场景 → 新契约 → 行为推演
   ├─ 反例、失败模式与兼容边界
   └─ 面试迁移题与自测
```

A 决定边界应画在哪里；B 把边界写成框架能执行的通信规则；C 防止派生状态和副作用混在一起；D 检查“名字改对了”是否真的等于“用户行为没变”。

## 阅读证据与本章边界

查阅日期：2026-12-06。本章是基于公开材料的原创教学说明，不是逐段翻译。

| 来源 | 实际读到的内容 | 能支持什么；不能支持什么 |
|---|---|---|
| [Ramp：Bootstrapping a UI component library](https://engineering.ramp.com/post/bootstrapping-a-ui-component-library) | 两次抓取覆盖正文开头至 Closing，包括 Isolation、Consumption、Architecture、Synergy、Adoption。文本提取中部分 JSX 丢失标签，图片和动图未检查 | 支持作者对 Ryu 隔离、语义接口、重做与采用的经验论述；不能据此还原完整示例源码、断言无障碍达标、证明效率提升幅度或描述 Ramp 当前架构 |
| [Vue 3 迁移指南：v-model](https://v3-migration.vuejs.org/breaking-changes/v-model.html) | 完整读取页面文本，包括 2.x、3.x、参数、多模型、修饰符和迁移建议 | 支持组件 `v-model` 的破坏性变化；它不是完整 Vue 迁移清单，也没有介绍后来出现的 `defineModel` |
| Vue 官方补充文档 | 读取 Component v-model、Props、Computed Properties、Watchers 页面文本；Props 续读至结尾 | 用于补充状态单向流、computed/watch、较新宏的版本边界。未观看链接视频，未运行 Playground |

下文标有“本文推导”或“原创示例”的内容，不应倒过来当作 Ramp 原文的规定。

## A｜来源一：Ramp 的组件库经验，重点是边界和采用

### A1. 组件库解决的是重复决策，不只是重复 CSS

Ramp 文中把组件库定位为设计与功能开发之间的桥梁。设计已经形成的颜色、尺寸、字体、断点等，不应在每个功能里重新解释。基础输入、按钮、菜单等统一实现后，功能开发者可以把注意力放在业务逻辑和边界条件上。

这里有两个层次。第一层是视觉语言一致：同一类操作不因页面而出现不同颜色和尺寸。第二层是协作机制一致：新设计究竟是已有组件的合法变体，还是需要修改核心组件，团队要有共同判断。原文讨论了 Design、Engineering、Product 的协作，而不是把设计系统交给某一个人“写完”。

**本文推导：样式一致不等于契约一致。** 假设两个搜索框外观完全相同：

- 甲在每次输入时发出新字符串；
- 乙在按 Enter 时才发出整份搜索请求；
- 丙自己调用接口并修改地址栏。

它们不应仅因为 CSS 相似，就被强行合并成一个带十几个开关的组件。必须先分辨相同的是视觉、输入行为，还是业务流程。合理的公共层可能只是一个报告文本变化的 `SearchField`；提交、请求和路由仍由页面组织。

### A2. 复用资格：先找稳定共性，再计算总成本

下面是本文从契约出发归纳的判断方法，**不是 Ramp 提供的评分表或硬性门槛**。

1. **语义是否相同？** 两个控件都叫“状态”，一个是任务完成状态，另一个是服务器健康状态，不一定共享同一个业务组件。
2. **变化原因是否相同？** 如果修改输入框焦点表现应该影响所有页面，这一规则适合共享；如果只是某个业务流程变了，通常不该修改基础库。
3. **能否不依赖业务上下文？** 公共按钮可以接收 `disabled` 和动作回调，不应偷偷读取某个页面的权限仓库或请求地址。
4. **接口是否能被少量规则解释？** 当 `compact`、`dense`、`small` 都能造成几乎相同的效果时，调用者必须猜测，维护者必须支持组合爆炸。
5. **是否有人维护完整生命周期？** 文档、变更记录、回归测试和迁移说明不是发布后的附加工作，而是别人敢使用的条件。
6. **收益是否覆盖抽象成本？** 不只计算删除了多少代码，还要计算包装层、升级协调、例外处理和旧版共存的成本。

不要把“出现三次就抽象”当自然定律。两个场景也可能已经共享稳定标准；十个看似相似的场景也可能在业务含义上不同。反证方式是列出具体调用方：如果为了支持它们必须增加大量互斥参数，原来的抽象边界很可能不对。

### A3. API 和所有权，比仓库位置更重要

Ramp 作者明确主张把库放进独立仓库：阻止功能开发顺手修改底层组件，促进独立使用和文档化，避免应用业务污染公共层。这是该案例的明确取舍。

但从这个案例不能推出“所有组件库必须独立仓库”。**本文比较**：

| 方案 | 获得的约束 | 必须支付的成本 | 适用前提 |
|---|---|---|---|
| 同应用目录 | 起步快、修改和验证直接 | 容易绕过公共接口、耦合应用 | 单一消费者、规则仍在快速探索 |
| 单仓库内独立包 | 可做依赖边界，也便于原子修改调用方 | 若无权限和导入规则，隔离仍可能形同虚设 | 团队已有包边界和代码所有权机制 |
| 独立仓库与版本包 | 发布节奏清晰、业务耦合较难渗透 | 跨仓库修改、版本升级和协调更慢 | 有多个消费者和稳定维护责任 |

关键不是目录有多远，而是：谁可以改变公开接口？谁负责判断需求应放在公共层还是业务层？旧调用方何时迁移？一个独立仓库如果接受每个页面的特殊开关，同样会变成杂物箱。

原文强调应保护接口、不必立即支持每种用法，暂时没有好方案时可以保留旧组件。这里“暂不支持”需要诚实记录，不是把用户已依赖的行为悄悄删掉。

### A4. 语义接口：限制自由，是为了减少重复决策

Ramp 举出的方向是给颜色赋予用途，让消费者表达“危险操作”等含义，不必知道具体色值。修改色调或支持主题时，调用方不需要逐一修改。

**原创例子**：任务列表的删除按钮使用 `intent="danger"`，而不是 `textColor="#..."`、`hoverColor="#..."`、`borderColor="#..."` 三个参数。前者把“危险动作该如何显示”的决定交给设计系统；后者把内部实现泄漏给每个页面。

代价也很具体：某个页面想要一个略有区别的颜色时，不能随意覆盖。团队需要判断它是新语义、现有变体，还是不值得支持的局部偏好。过度限制会迫使调用方绕过库；完全开放又会失去一致性。合理扩展点应保留真正的组合需求，而不是让任意 CSS 重新接管所有行为。

原文的 Synergy 用按钮、菜单、文件上传等兼容接口说明组合收益，也谈到受 TypeScript 约束的 `as` 用法。由于本次提取的 JSX 不完整，本章只采用其**接口可组合**的思路，不还原原文实现。将此思路移植到其他框架，还必须重新验证键盘、焦点和语义角色；外观能组合不代表交互自动正确。

### A5. 抽取还是重做？最终看调用方能否迁移

原文区分了两条路：

- **直接搬迁已有组件**：快、调用方调整较少，但旧接口和业务耦合可能一起搬过去。
- **迁移时重新设计**：可以获得一致接口和更好的组合能力，但速度慢，消费者需要真正改代码。

两者都不是免费午餐。本文建议先选一条低风险使用链路验证新接口：例如列表页的文本筛选，不要一开始重写所有复杂表单。验证应覆盖清空、禁用、父级重置、键盘输入等，而不只是截图看起来一样。

Ramp 还强调版本发布、变更记录和文档，提出新代码优先使用新库，迁移可以按组件或按应用区域推进。文章更看重初期真实采用，而非组件数量。

**本文推导的采用检查**：统计新旧组件剩余使用点、阻塞迁移的具体用法、升级失败原因，而不是只展示“新库有多少组件”。同时避免把采用率当成强迫迁移的唯一指标：如果迁移后丢失了已有输入行为，数量增长反而掩盖了退步。本文没有 Ramp 的量化结果，不能声称上述方法已在 Ramp 产生某个比例的收益。

## B｜来源二：Vue v-model 迁移，本质是通信协议变化

### B1. 先拆开“看起来双向”的写法

`v-model` 让调用方书写方便，但父子状态关系仍可以拆成两条单向通道：

```text
父级持有 query
  └─ prop 传入子组件 → 子组件渲染输入框
用户输入
  └─ 子组件发出事件和新值 → 父级监听器写入 query
      └─ 新 query 再通过 prop 传下去
```

事件不是一条秘密引用：子级发出事件，并不等于它直接获得了修改父级变量的权力。默认 `v-model` 生成的父级监听器会赋值；如果需要审核、转换或拒绝更新，可以展开成显式监听器。

“拒绝更新”也不能草率理解成“浏览器输入框在每个瞬间都自动恢复旧值”。原生输入首先会改变 DOM；若父级拒绝了值，展示恢复和错误反馈仍需明确设计。这类强校验场景往往更适合维护草稿，提交时验证，而不是每敲一个键就拒绝一次。

### B2. Vue 2 与 Vue 3：对应关系必须成对迁移

以下例子针对**自定义组件**。原生文本框、复选框、选择框各有适配规则，不能把这张表机械套到所有 DOM 控件。

| 场景 | 调用方写法 | 子级接收 | 子级发出 |
|---|---|---|---|
| Vue 2 默认模型 | `<SearchField v-model="query" />` | `value` | `input`，载荷为新值 |
| Vue 2.2+ 自定义模型 | 同上；子级声明 `model` 选项 | `model.prop` 指定的属性 | `model.event` 指定的事件 |
| Vue 2 `.sync` | `<SearchField :query.sync="query" />` | `query` | `update:query` |
| Vue 3 默认模型 | `<SearchField v-model="query" />` | `modelValue` | `update:modelValue` |
| Vue 3 命名模型 | `<SearchField v-model:query="query" />` | `query` | `update:query` |

Vue 2 默认展开：

```vue
<SearchField :value="query" @input="query = $event" />
```

Vue 3 默认展开：

```vue
<SearchField
  :modelValue="query"
  @update:modelValue="query = $event"
/>
```

这里 `$event` 指组件事件的载荷。组件若发出字符串，它就是字符串；若错误地转发整个原生 Event，父级就可能把 Event 当成搜索词保存。事件名字改对了，载荷仍可能错。

Vue 3 去掉组件 `model` 选项以及 `.sync` 语法，改用模型参数。假设 Vue 2 子级通过 `model: { prop: 'query', event: 'commit' }` 自定义了协议，不能只把父级改成 `v-model:query`：新协议期待的是 `update:query`，子级也必须调整，或者在兼容层里转换。

### B3. 多模型：多条独立通道，不是自动事务

```vue
<TaskFilters
  v-model:query="query"
  v-model:status="status"
/>
```

对应四个接口成员：`query`、`update:query`、`status`、`update:status`。组件没有获得读写父级所有状态的权限。

这适合可以独立调整的筛选条件。如果业务要求“开始时间与结束时间必须同时有效”，把它们拆成两个模型并不自动提供原子性。父级同步处理器等观察者仍可能看到某次单独更新后的状态。可以选择用一个范围对象作为模型，或者用局部草稿加一次 `apply` 事件提交整组值。此处是契约设计推导，不是说 Vue 的批量更新完全无效；批量渲染与业务事务不是一回事。

### B4. 修饰符也是契约的一部分

迁移指南说明 Vue 3 支持自定义模型修饰符；官方补充文档说明其传递方式：

- 默认模型的修饰符通过 `modelModifiers` 传入；
- 命名模型 `v-model:query.normalize` 对应 `queryModifiers`；
- 自定义 `.normalize` 的实际转换逻辑仍要由组件实现。

不能仅看到调用方写了一个自定义后缀，就假设字符串已经转换。需要约定什么时候转换，以及是否改变光标体验。例如任务搜索可以在父级的派生查询中忽略首尾空格，保留输入框中的原始文本；这样不会在用户每次键入空格时立刻改写显示。对于 `.trim`、`.number`、`.lazy` 等内置语义，还应区分原生控件绑定与组件绑定的实际实现，不能通过盲目转发所有修饰符来保证一致行为。

### B5. prop 只读，不等于对象深层被冻结

官方 Props 文档解释：子组件不应给 prop 重新赋值，但对象和数组的嵌套属性仍可能被修改，因为双方共享对象引用。

反例：

```js
// 假设 modelValue 是父级传入的筛选对象：这会绕过更新事件。
this.modelValue.query = 'review'
```

表面上页面可能刷新了，实际上父级失去了明确处理更新的入口。更清楚的协议是：

```js
this.$emit('update:modelValue', {
  ...this.modelValue,
  query: 'review'
})
```

这只是替换浅层字段；嵌套对象还需要按实际修改路径创建新对象。复制对象也不是所有问题的解法：如果两个事件都基于同一份旧快照构造完整对象，父级直接替换就可能覆盖前一次字段更新。独立字段用命名模型，整组提交用草稿，或让父级按明确 patch 协议合并，应根据更新语义选择。

## C｜原创迁移例子：一个文本条件，加一个“只看未完成”

### C1. 输入、目标与约束

构造三个虚拟任务，不依赖网络：

```js
[
  { id: 1, title: 'Review search labels', done: false },
  { id: 2, title: 'Review empty states', done: true },
  { id: 3, title: 'Write keyboard notes', done: false }
]
```

原组件 `TaskSearch` 有两个状态：搜索文本和是否只显示未完成。目标是从 Vue 2 迁到 Vue 3，保持以下行为：

1. 文本可即时编辑，空字符串表示不过滤标题。
2. 复选框传出 Boolean，不传字符串 `"on"`。
3. 父级重置时，两个控件都回到父级的新值。
4. 过滤任务属于页面业务，不放进输入组件。

为看清协议，下面用 Options API；Vue 3 示例不依赖 `defineModel` 或 `<script setup>`。代码是教学示例，未在 Vue 编译器或浏览器运行。

### C2. Vue 2：默认模型配合 `.sync`

父级已有 `query` 和 `openOnly` 两个 data 字段：

```vue
<TaskSearch v-model="query" :open-only.sync="openOnly" />
```

子组件：

```vue
<template>
  <div>
    <label>
      搜索任务
      <input type="text" v-model="textBridge">
    </label>
    <label>
      <input type="checkbox" v-model="openBridge">
      只看未完成
    </label>
  </div>
</template>

<script>
export default {
  props: {
    value: { type: String, required: true },
    openOnly: { type: Boolean, required: true }
  },
  computed: {
    textBridge: {
      get() { return this.value },
      set(next) { this.$emit('input', next) }
    },
    openBridge: {
      get() { return this.openOnly },
      set(next) { this.$emit('update:openOnly', next) }
    }
  }
}
</script>
```

两个可写 computed 没有存储第二份真实值：getter 读取父级传入值，setter 只报告更新。内部使用原生 `v-model`，避免把文本框和复选框都手工当成同一种 DOM 事件处理。

### C3. Vue 3：默认模型配合命名模型

新的 `TaskSearch.vue` 保留同一份模板，脚本改为：

```vue
<script>
export default {
  props: {
    modelValue: { type: String, required: true },
    openOnly: { type: Boolean, required: true }
  },
  emits: ['update:modelValue', 'update:openOnly'],
  computed: {
    textBridge: {
      get() { return this.modelValue },
      set(next) { this.$emit('update:modelValue', next) }
    },
    openBridge: {
      get() { return this.openOnly },
      set(next) { this.$emit('update:openOnly', next) }
    }
  }
}
</script>
```

父级完整教学片段：

```vue
<template>
  <section>
    <TaskSearch v-model="query" v-model:open-only="openOnly" />
    <button type="button" @click="resetFilters">重置筛选</button>
    <p>匹配 {{ visibleTasks.length }} 项</p>
    <ul>
      <li v-for="task in visibleTasks" :key="task.id">
        {{ task.title }}
      </li>
    </ul>
  </section>
</template>

<script>
import TaskSearch from './TaskSearch.vue'

export default {
  components: { TaskSearch },
  data() {
    return {
      query: '',
      openOnly: false,
      tasks: [
        { id: 1, title: 'Review search labels', done: false },
        { id: 2, title: 'Review empty states', done: true },
        { id: 3, title: 'Write keyboard notes', done: false }
      ]
    }
  },
  computed: {
    visibleTasks() {
      const needle = this.query.trim().toLowerCase()
      return this.tasks.filter(task =>
        (!this.openOnly || !task.done) &&
        task.title.toLowerCase().includes(needle)
      )
    }
  },
  methods: {
    resetFilters() {
      this.query = ''
      this.openOnly = false
    }
  }
}
</script>
```

模板使用 kebab-case 的 `open-only`；脚本声明 camelCase 的 `openOnly`，事件使用 `update:openOnly`。不要把属性名 `openOnly` 和父级变量名混为一谈：父级完全可以写 `v-model:open-only="hideCompleted"`，子级协议仍不变。

### C4. 一步步推演，而不是只比对新旧代码

| 动作 | 子级报告或父级动作 | 父级认可的状态 | 预期列表 |
|---|---|---|---|
| 初始挂载 | 无更新事件 | `query=''`，`openOnly=false` | 1、2、3 |
| 输入 `review` | `update:modelValue`，载荷字符串 | `query='review'` | 1、2 |
| 勾选复选框 | `update:openOnly`，载荷 `true` | `openOnly=true` | 1 |
| 清空文本 | `update:modelValue`，载荷 `''` | `query=''`，`openOnly=true` | 1、3 |
| 点击父级重置 | 父级直接写两个字段 | `query=''`，`openOnly=false` | 1、2、3 |
| 输入 `  REVIEW  ` | 保存原始文本 | 派生查询为 `review` | 1、2；输入框保留原始空格 |

这些是根据代码推演出的预期，不是已经执行的测试结果。正式迁移还应在真实组件测试中验证事件次数、父级驱动更新，以及浏览器里的中文输入法、焦点和键盘行为。

对照一个容易漏掉的反例：父级已升级到 Vue 3 `v-model`，子级仍发出 `input`。用户可以在原生输入框中看到文字变化，但父级 `query` 没变，筛选结果不动。这解释了为什么“看起来能打字”不能作为迁移验收。

### C5. 兼容层能做什么，不能做什么

如果库必须逐步升级，适配器可以把旧调用方的 `value/input` 外部契约，映射到新组件的 `modelValue/update:modelValue`。适配层应明确支持的运行环境、转换规则和删除条件。

但**事件名兼容不等于 Vue 2 编译产物能直接在普通 Vue 3 运行时使用**。还需要检查编译器、运行时和库构建产物。迁移指南列出的兼容构建标志只是迁移工具的一部分，不能在没有检查其他破坏性变化的情况下宣称整个项目兼容。默认同时发新旧两种事件也有风险：监听两边的调用方可能重复提交或记录两次操作。

## D｜补充分支：computed、watch 和状态副本的边界

### D1. computed 负责“这个值是什么”

上例的 `visibleTasks` 完全由任务列表与筛选状态决定，没有请求、计时器或 DOM 操作，适合 computed。依赖未改变时，缓存避免重复计算；但缓存不是“只计算一次”，也不是把输入数组所有可能值永久记住。

要警惕两个误解：

- `computed(() => Date.now())` 不会变成时钟，因为时间流逝本身不是被追踪的响应式依赖。
- 在 getter 内更新原状态、请求接口或发出模型更新，会把读取变成写入。谁读了一次值，谁就意外触发操作，行为难以预测。

可写 computed 的 setter 则是另一回事：给 `textBridge` 赋值时，setter 可以发出契约规定的事件；getter 依然只返回 prop。它是读写接口的桥接，不是复制状态。

### D2. watch 负责“值变了，要做什么”

如果搜索从本地过滤改为远程请求，副作用应放在页面层或专门的组合逻辑里，不应偷偷塞进公共文本输入框。watch 可以监听查询条件并发请求，但需要处理：

1. **初始加载**：是否需要 `immediate: true`。
2. **请求频率**：是否防抖，防抖只减少请求，不解决乱序响应。
3. **失效清理**：新查询到达或组件卸载时，使旧工作失效。
4. **结果归属**：旧请求晚到时不得覆盖新查询的结果、错误或 loading。

原创时间线：输入 `r` 的请求 A 耗时 400ms，随后输入 `review` 的请求 B 耗时 80ms。若 A 最后写入页面，用户看到的就不是当前搜索结果。可以组合取消请求和当前请求标识检查；错误处理和 `finally` 也要做归属判断，否则 A 可能提前把 B 的 loading 清掉。

官方 Watchers 文档提供回调第三参数 `onCleanup`。较新的独立 API `onWatcherCleanup` 只适用于 **Vue 3.5+**，并且要在同步阶段注册，不能等 `await` 之后才调用。本文未给出或执行完整请求实现，不能把这段机制说明当成已经验证的网络恢复方案。

另外，`watch(() => props.query, handler)` 传入的是可重新读取的来源；`watch(props.query, handler)` 对字符串 prop 传入的只是当前值。deep watch 会遍历深层属性，代价较高；深层对象原地变化时，新旧值还可能指向同一个对象，并不自动保存一份历史快照。

### D3. 什么时候值得维护本地草稿？

`ref(props.modelValue)` 或在 data 中复制 prop，通常只取初始值，并不自动追随父级后续更新。这是很多“父级重置不生效”的原因。

但副本并非永远错误。例如编辑任务标题，只有点击“保存”才提交，按“取消”应恢复：此时草稿就有独立语义。要明确父级在编辑中改变数据时如何处理：覆盖草稿、保留草稿并提示冲突，还是禁止同时编辑。不能靠两个互相 watch 的复制链来回同步，以为这样就自动拥有正确冲突规则。

### D4. Vue 3.4+ 的 defineModel：简化表达，不改变责任

本节来自当前 [Component v-model 文档](https://vuejs.org/guide/components/v-model.html)，不是旧迁移页面本身。`defineModel` 是 Vue **3.4+** 在 `<script setup>` 中推荐的编译宏。

上例的两个桥接可以表达为：

```vue
<script setup>
const query = defineModel({ type: String, required: true })
const openOnly = defineModel('openOnly', {
  type: Boolean,
  required: true
})
</script>

<template>
  <div>
    <label>搜索任务 <input type="text" v-model="query"></label>
    <label>
      <input type="checkbox" v-model="openOnly">
      只看未完成
    </label>
  </div>
</template>
```

第一个模型仍对应 `modelValue/update:modelValue`，第二个仍对应 `openOnly/update:openOnly`。它不是在所有 Vue 3 版本中都可直接使用的普通运行时函数；项目编译工具也必须支持该宏。

官方文档特别提醒默认值失配：父级传入的 ref 是 `undefined`，子级模型默认值却是某个字符串时，两边初始值可能不同。上例要求父级初始化并传入两个值，避免把“子级显示默认值”误认为“父级状态已完成初始化”。`required` 本身不是自动赋值或强制业务验证。

## E｜失败模式：从现象反查契约断在哪一段

| 现象 | 可能断点 | 最小检查与修复方向 |
|---|---|---|
| 输入框能编辑，列表不筛选 | 仍发 `input`，父级在等 `update:modelValue` | 同时检查 prop 和事件，不只搜父级语法 |
| 父级搜索词变成对象 | 把原生 Event 当载荷传出 | 断言事件载荷是 String；不要只断言事件发生 |
| 复选框筛选表现反常 | 使用 DOM `value` 得到 `"on"` | 使用正确的原生模型绑定或 `checked` Boolean |
| 重置后输入框没恢复 | 子级只在初始化复制 prop | 即时受控场景读取 prop；草稿场景定义同步规则 |
| 没发事件父级也变化了 | 改了对象 prop 的嵌套字段 | 检查引用共享，使用明确更新协议 |
| 多个字段更新时数据丢失 | 整对象事件基于旧快照覆盖 | 选字段通道、patch 合并或整组事务之一 |
| 查询越新，结果反而越旧 | 请求响应乱序 | 取消旧请求并验证结果归属，不只防抖 |
| 页面改一次公共库，多处样式意外变化 | 契约外覆盖内部结构 | 限定扩展点，补跨调用方回归，而非继续加特殊 CSS |
| 新库很完整但没人用 | 文档、迁移成本、缺失用法未解决 | 选择真实区域迁移，记录具体阻塞，而非继续堆组件 |

排查顺序应从输入值、发出事件、父级接收、父级赋值、prop 回传一路追踪，再看派生结果。不要一开始就用 deep watch 或强制刷新掩盖协议错误。

## F｜面试迁移题：让答案包含机制、代价与验证

### 1. “组件库和把组件放进 shared 文件夹，有什么本质区别？”

答题线索：先说稳定契约和维护责任，再说设计语义、发布/文档/兼容策略。仓库分离可以加强边界，但不保证边界正确。结合 Ramp 的独立仓库主张解释其约束收益，同时承认单仓库独立包也是可能方案。验证标准是调用方能否不读内部实现就正确使用并升级，而不是目录名。

### 2. “Vue 的双向绑定是否破坏单向数据流？”

答题线索：先展开 `v-model`；prop 向下，事件报告新值，父级监听器赋值。说明默认协议在 Vue 2 与 Vue 3 中的差异。再补充对象 prop 的嵌套修改确实可能绕过约定，因此语法上的单向不等于对象深层不可变。

### 3. “什么情况下多个 v-model 比一个对象好？”

答题线索：字段独立时命名模型让 API 更清楚，避免调用方处理整对象；字段需要一起校验或保存时，完整对象或草稿提交更合理。不能说“多模型性能总更好”，也不能说“批量渲染保证业务事务”。

### 4. “computed 和 watch 都能筛选列表，为什么选 computed？”

答题线索：筛选结果是派生值，computed 直接表达依赖，减少需要同步的可变状态。watch 更适合请求等副作用。若用 watch 保存一份列表，就要维护初始化、多来源变化和同步时机，增加出错路径。缓存是收益之一，清楚表达所有权更根本。

### 5. “怎样证明升级没有损坏组件行为？”

答题线索：不止编译成功；验证父传子、子传父、外部重置、空值、Boolean 类型、模型隔离和事件次数。对中文输入、焦点、屏幕阅读器名称等使用真实浏览器检查。把编译、单元测试、浏览器结果分别记录，不能用文档示例推演代替运行证据。

## G｜小练习与答案

这些练习和答案均为原创。下面给出预期推演，未执行框架测试。

### 练习 1：拆掉语法糖

将 `<TaskFilters v-model:query="text" v-model:status="state" />` 展开。

**答案**：

```vue
<TaskFilters
  :query="text"
  @update:query="text = $event"
  :status="state"
  @update:status="state = $event"
/>
```

关键不是记住四行代码，而是分清 `query/status` 属于子级协议，`text/state` 属于父级变量。

### 练习 2：迁移为什么一半有效？

子级已把 prop 改为 `modelValue`，事件仍是 `$emit('input', next)`。父级初始值正确显示，但编辑不改变父级。原因是什么？

**答案**：向下通道正确，向上通道仍使用 Vue 2 默认事件。改为 `update:modelValue`，并声明 emits。补测新值载荷，而不是只测初始显示。

### 练习 3：预测搜索结果

使用 C 节任务，父级 `query='  REVIEW  '`、`openOnly=true`，应显示哪些任务？输入框显示什么？

**答案**：只显示 id 1；输入框仍保留首尾空格与大写。`trim/toLowerCase` 只用于派生筛选，没有改写原始状态。若界面也被改写，应检查是否在 setter/watch 中额外转换了输入。

### 练习 4：应该把接口地址放进公共输入框吗？

三个页面都需要搜索，但各自接口、错误提示和路由行为不同。

**答案**：先共享文本输入及必要交互契约，把请求留在业务层；如果请求流程本身稳定，再考虑业务组合逻辑。不能因为三个页面都调用 fetch，就把 URL、鉴权、缓存、路由全部塞进基础组件。

### 练习 5：找出“只读 prop”的漏洞

为什么 `props.filter.done = true` 可能成功，而给 `props.filter` 重新赋值被禁止？

**答案**：prop 绑定的只读约束不等于递归冻结对象。嵌套对象引用仍共享。使用事件让父级更新，并根据是否要原子提交决定载荷结构。

### 练习 6：写出最小迁移测试清单

**参考答案**：

1. 挂载时两个输入值来自父级，不凭空发更新事件。
2. 文本输入发出正确的新事件和 String 载荷。
3. 复选框只更新 Boolean 模型，不覆盖文本。
4. 父级改变或重置模型后，子级同步显示。
5. 空字符串和大小写/空白过滤符合约定。
6. 网络版另外测试旧响应不能覆盖新结果；真实浏览器另外检查输入法与焦点。

前五项验证本例的通信与派生行为；第六项有新增运行环境要求，不应在只做静态阅读时标成通过。

## 推荐阅读顺序与完整来源

1. 先读本章树干和 B1，建立“状态所有者 + 双通道”的模型。
2. 阅读 [Vue 3 迁移指南：v-model](https://v3-migration.vuejs.org/breaking-changes/v-model.html)，手写默认、命名、多模型的展开式，再完成 C 节迁移推演。
3. 阅读 [Ramp：Bootstrapping a UI component library](https://engineering.ramp.com/post/bootstrapping-a-ui-component-library)，带着“什么属于公共契约、谁承担迁移成本”理解其隔离和采用取舍，不把案例当普遍定律。
4. 补充 [Vue：Props](https://vuejs.org/guide/components/props.html)，重点读 One-Way Data Flow 与对象/数组修改边界。
5. 补充 [Vue：Computed Properties](https://vuejs.org/guide/essentials/computed.html) 和 [Vue：Watchers](https://vuejs.org/guide/essentials/watchers.html)，区分派生值、可写桥接和副作用。
6. 最后看 [Vue：Component v-model](https://vuejs.org/guide/components/v-model.html)，了解修饰符和 Vue 3.4+ `defineModel`；不要用新版宏掩盖底层 prop/event 协议。

**学习完成标准**：能独立设计一个不过度承诺的组件接口，解释状态的归属，迁移一条完整父子通信链，并提出能发现“看着能用、实际状态没更新”的测试。本文完成了来源阅读、原创讲解和静态推演；没有声称已构建组件库或执行 Vue/浏览器验收。
