# Vue 3 Migration - v-model

Vue 官方迁移指南 · [v-model](https://v3-migration.vuejs.org/breaking-changes/v-model.html)

这一页的核心不是“双向绑定怎么写得更短”，而是 **Vue 3 把组件的双向绑定整理成了一套可以命名、可以重复使用的 prop / event 契约**。

prop 是父组件传给子组件的输入；event 是子组件向外发出的事件。`v-model` 把“传值”和“监听更新后给父状态赋值”合写成一条声明，但没有取消父子之间的状态边界。

主线很短：Vue 2 默认契约 → `model` 选项与 `.sync` 两条扩展路线 → Vue 3 统一命名 → 多个模型与修饰符 → 迁移时检查调用方和实现方。

下面的成对代码是为解释契约自写的小例子，不是逐字摘录官方示例。SFC 指单文件组件，即在同一个 `.vue` 文件里组织脚本和模板。示例用于阅读，未做 Vue 编译或浏览器运行；父模板片段假定对应状态与组件已经声明、注册。修饰符细节和状态所有权补充来自现行官方指南，最后单独标明 Vue 3.4+ 的 `defineModel`。

## 先把“双向”拆成两个方向

假设父组件保存一本笔记的名称，初始值为“旅行”。子组件显示文本框；用户改成“旅行清单”后，子组件发出新字符串。父组件收到事件，把自己的名称改掉，再把最新值传给子组件。

顺序是：

```text
父状态 → prop → 子组件显示
用户输入 → 子组件事件 → 父状态赋值 → 最新 prop
```

两个方向使用的是不同机制。子组件不是通过 `v-model` 获得父变量的写权限，而是按照约定发出更新事件。`v-model` 自动提供了常见的监听与赋值表达式。

这也解释了为什么“看起来能输入”不等于契约正确：原生输入框的 DOM 可以先显示输入结果，但如果子组件发错事件，父状态根本没有更新。下一次来自父组件的值仍可能是旧值。

## Vue 2 默认契约：`value` 与 `input`

### 调用方的短写与展开

```vue
<!-- Vue 2：两行代表两种等价写法，不要同时渲染 -->
<NotebookName v-model="notebookName" />

<NotebookName :value="notebookName" @input="notebookName = $event" />
```

这里的 `$event` 是子组件发出的 payload，也就是事件携带的值。对于这个组件，约定它是字符串，不是 DOM 事件对象。

子组件的一种实现：

```vue
<script>
export default {
  props: { value: String },
  methods: {
    sendName(event) {
      this.$emit('input', event.target.value)
    }
  }
}
</script>

<template>
  <input aria-label="笔记名称" :value="value" @input="sendName" />
</template>
```

这里有两个同名的 `input`，不能混为一谈：

- 原生 `<input>` 触发 DOM `input` 事件，处理函数从 `event.target.value` 读取文本。
- `this.$emit('input', 文本)` 发出的是组件事件，父组件收到文本后赋值。

组件事件不是原生事件自动穿过去。中间这一步明确规定了组件对外提供什么值。

## Vue 2 的 `model` 选项：改变默认绑定，但仍然只有一个

固定使用 `value` 有时会与组件原本的含义冲突。例如，某个组件已经用 `value` 表示别的信息，真正要编辑的字段叫 `name`。Vue 2.2 引入的 `model` 选项允许把默认模型映射到另一组 prop 和事件。

下面是一个只展示契约的 Vue 2 选项对象；模板可以通过调用 `rename` 提交新名称：

```js
export default {
  model: { prop: 'name', event: 'rename' },
  props: {
    name: String,
    value: String
  },
  methods: {
    rename(nextName) {
      this.$emit('rename', nextName)
    }
  }
}
```

调用方仍然写无参数的 `v-model`，但展开已经改变：

```vue
<!-- Vue 2：以组件的 model 选项为准 -->
<NotebookName v-model="notebookName" />

<NotebookName :name="notebookName" @rename="notebookName = $event" />
```

`model` 不会自动完成值的显示或事件发送；它只是告诉 Vue，父模板的这条简写应该接到哪两个端点。

迁移指南指出的限制是：这仍然只能定义一个默认 `v-model`。如果组件还要独立编辑另一个字段，就需要别的表达方式。

## `.sync`：另一条其实很相近的更新契约

Vue 2 的 `.sync` 是 `v-bind` 的修饰符。它把某个 prop 的绑定与 `update:属性名` 事件监听合在一起：

```vue
<!-- Vue 2：两种等价写法 -->
<NotebookPanel :expanded.sync="isExpanded" />

<NotebookPanel
  :expanded="isExpanded"
  @update:expanded="isExpanded = $event"
/>
```

子组件要提出关闭请求，应发出 `this.$emit('update:expanded', false)`。只有收到这个事件，父侧的赋值逻辑才会执行；子组件直接写 `this.expanded = false` 不是 `.sync` 的工作机制。

把它与前面的 `model` 对照，就能看见 Vue 2 的复杂性来自哪里：

- 默认 `v-model` 通常对应 `value` / `input`。
- `model` 可以将这一对改成自定义名称。
- 另一个 prop 若也要双向绑定，又可以使用 `.sync` 对应 `update:属性名`。

它们都在处理“输入值与更新请求”，却要记住不同规则。Vue 3 统一的正是这里。

## Vue 3 默认契约：`modelValue` 与 `update:modelValue`

父组件的短写没有变化，展开变化了：

```vue
<!-- Vue 3：两种等价写法 -->
<NotebookName v-model="notebookName" />

<NotebookName
  :modelValue="notebookName"
  @update:modelValue="notebookName = $event"
/>
```

对应的子组件：

```vue
<script>
export default {
  props: { modelValue: String },
  emits: ['update:modelValue'],
  methods: {
    sendName(event) {
      this.$emit('update:modelValue', event.target.value)
    }
  }
}
</script>

<template>
  <input aria-label="笔记名称" :value="modelValue" @input="sendName" />
</template>
```

与 Vue 2 版本逐项比较，变化在组件边界：

- 输入 prop 从 `value` 改为 `modelValue`。
- 对外事件从 `input` 改为 `update:modelValue`。
- `emits` 声明组件会发出的事件，但声明本身不会代替 `$emit`。
- 模板读取的 prop 也要跟着改。

内部原生输入框仍然使用 `value` 和 DOM `input` 事件。**不能全局把所有 `input` 都替换成 `update:modelValue`。**迁移页讲的是自定义组件的契约，不是在改浏览器原生输入事件。

## 命名模型：用参数明确选择要绑定的字段

Vue 3 不再用 `model` 选项改写默认模型，而是在调用处通过 `v-model:名字` 指定模型。

```vue
<!-- Vue 3：两种等价写法 -->
<NotebookName v-model:name="notebookName" />

<NotebookName
  :name="notebookName"
  @update:name="notebookName = $event"
/>
```

规则变得直接：参数叫 `name`，prop 就是 `name`，事件就是 `update:name`。

这与 Vue 2 的 `model: { prop: 'name', event: 'rename' }` 并不完全等价。迁到命名模型之后，子组件必须改为发出 `update:name`，不会继续自动监听 `rename`。

对那个旧组件，有两种明确选择：

- 保留“调用者使用无参数 `v-model`”的习惯：子组件改成 `modelValue` / `update:modelValue`。
- 保留领域含义清楚的 `name` prop：调用方改为 `v-model:name`，子组件事件改成 `update:name`。

这是迁移时要做的接口决定，不能只删除 `model` 选项就认为迁完了。

### 同一规则替代 `.sync`

```vue
<!-- 迁移前：Vue 2 -->
<NotebookPanel :expanded.sync="isExpanded" />

<!-- 迁移后：Vue 3 -->
<NotebookPanel v-model:expanded="isExpanded" />
```

这个例子中，prop 仍是 `expanded`，事件仍是 `update:expanded`。改变的是父侧简写，不是业务上展开与收起的含义。

所以迁移成本并不总相同：原来遵守 `.sync` 契约的组件，可能只需调整调用处并完善 Vue 3 事件声明；原来使用默认 `value` / `input` 或自定义 `model` 的组件，则要认真检查边界两侧。

## 多个模型：一组字段一条更新通道

Vue 3 的模型有了名字，同一个组件就可以同时拥有多条绑定：

```vue
<!-- Vue 3：两种等价写法 -->
<NotebookSettings
  v-model:name="notebookName"
  v-model:expanded="isExpanded"
/>

<NotebookSettings
  :name="notebookName"
  @update:name="notebookName = $event"
  :expanded="isExpanded"
  @update:expanded="isExpanded = $event"
/>
```

子组件需要接收 `name`、`expanded`，并分别发出 `update:name`、`update:expanded`。编辑名称不应顺便要求父组件重设展开状态；两条通道各自表达一个更新。

这里的收益是不用为了多个字段强行创建一个大对象，也不用在组件里配置多个特殊模型选项。

**我的理解：**多个模型也不是自动的事务。假设开始时间和结束时间必须一起满足某个约束，分开发两个更新事件并不会自动保证它们作为整体被提交。这时可以选择一个范围对象作为单个模型，或另设明确的提交事件。应根据状态的业务关系选边界，而不是因为支持多个模型就全部拆开。

## 修饰符：传递转换意图，而不是给属性改名

迁移页用 `.capitalize` 说明 Vue 3 支持自定义 `v-model` 修饰符，但没有展开完整实现。下面依据现行官方组件指南补充它的传递方式。

参数和修饰符是两种不同信息：

- `v-model:name` 里的 `name` 选择模型。
- `v-model:name.capitalize` 里的 `capitalize` 请求这个模型采用某种处理方式。
- 无参数模型的修饰符通过 `modelModifiers` 传入。
- 命名模型则通过“模型名 + `Modifiers`”传入，例如 `nameModifiers`。

以自写的书架代号输入框为例，`.uppercase` 表示把用户提交的代号转换成大写：

```vue
<ShelfCode v-model:code.uppercase="shelfCode" />
```

不使用 `defineModel` 的 Vue 3 实现如下，便于直接看到输入、修饰符与事件：

```vue
<script>
export default {
  props: {
    code: { type: String, required: true },
    codeModifiers: { type: Object, default: () => ({}) }
  },
  emits: ['update:code'],
  methods: {
    sendCode(event) {
      const entered = event.target.value
      const next = this.codeModifiers.uppercase
        ? entered.toUpperCase()
        : entered
      this.$emit('update:code', next)
    }
  }
}
</script>

<template>
  <input aria-label="书架代号" :value="code" @input="sendCode" />
</template>
```

父侧提供的修饰符信息相当于 `{ uppercase: true }`。输入 `ab-7` 时，子组件发出 `AB-7`；没有这个修饰符时，就发出 `ab-7`。空字符串仍然是空字符串。

这个例子处理的是**用户输入后向外发送的值**。如果父组件主动把 `shelfCode` 设成小写，它不会因为子组件有这个事件处理函数就自动变成大写。转换发生在哪里，需要由实现明确决定。

一个组件同时存在多个命名模型时，也各自有对应修饰符对象。例如 `code` 和 `caption` 分别对应 `codeModifiers` 与 `captionModifiers`，不能只读取一个 `modelModifiers` 就期待覆盖两者。

还要注意，自定义 `.uppercase` 不是 Vue 自动提供的大写算法。Vue 传递修饰符标记，组件实现转换。原生输入上的 `.trim`、`.number`、`.lazy` 与自定义修饰符不能简单等同；当前 Vue 也对部分内建修饰符提供框架处理，但不能由此推断任意修饰符、任意自定义组件的更新时机都自动生效。

## 迁移策略：同时核对调用端和实现端

迁移页明确建议检查 `.sync` 用法，以及所有无参数 `v-model` 对应的 prop / event 名称。我把它理解为一次契约对照，而不是字符串替换。

### 先确认原来到底接到了哪里

看到旧代码里的 `<Something v-model="state" />`，还不能确定它使用 `value` / `input`。组件可能存在 `model` 选项。要先读实现，再选择新的默认模型或命名模型。

`.sync` 则要找到具体 prop，以及子组件是否真的发出了对应的 `update:字段` 事件。以前组件若只是通过对象引用间接改值，不能因为表面上“有效”就认定它遵守了事件契约。

### 再把新边界两侧接齐

以默认文本模型为例，四处要一致：父侧绑定、子侧 prop、模板取值、子侧更新事件。如果外面还有包装组件，包装层的输入和转发也属于同一条链路。

比较容易漏掉的是显式监听者。组件原来发 `input`，可能不只有 `v-model` 在监听，还有其他代码执行 `@input` 后的操作。是否继续提供一个独立业务事件，应当明确决定，而不是认为改了 `v-model` 就自动迁了所有消费者。

验证时，最有意义的观察是两个方向都通：

- 父组件改变值后，子组件显示新的值。
- 子组件提交新值后，父状态收到正确的 payload。
- 多个模型只更新对应字段，修饰符只影响其负责的通道。

这些是我从契约推导出的检查重点，不是原文提供了一套测试工具或迁移自动化。

### 兼容构建是过渡，不是新契约

页面列出了 `COMPONENT_V_MODEL` 和 `COMPILER_V_BIND_SYNC` 两个迁移构建标志，分别涉及组件模型和 `.sync` 的兼容行为。这说明旧写法可以借助迁移构建过渡；不能据此认为普通 Vue 3 构建继续支持旧 `model` 选项或 `.sync`。

这里没有展开迁移构建的配置方法，也不把两个标志当成“一开就完成迁移”的保证。长期要依靠的仍是新 prop / event 契约。

## 状态所有权：最容易被“双向绑定”掩盖的部分

以下来自现行 Props 指南，并结合上述契约整理。

### 不要把 prop 当成本地可写状态

子组件直接写 `this.modelValue = ...`，或在 `<script setup>` 中给 `props.modelValue` 赋值，都违背 prop 的只读输入关系。把原生输入的 `v-model` 直接绑到这个只读 prop，也没有解决所有权问题。

合理连接方式是前面展示的 `:value` 加更新事件，或用可写计算属性：getter 读取 prop，setter 发出更新事件。计算属性的“可写”只是给事件通道一个方便入口，不是允许直接改 prop。

### 复制一份 prop，不会自动持续同步

把输入值用作本地 `data` 或 `ref` 的初值，可以建立草稿，但它只表达“以此为起点”。之后父值改变，本地草稿不会因为最初复制过一次就继续跟随。

对于“编辑后点击保存”的对话框，这可能正是需要的；对于应实时跟随父值的普通输入框，则容易造成显示过时。决定采用本地草稿时，还要明确外部刷新、取消和重新打开时怎样处理草稿。

### 对象内部可变，不代表绕过事件是好接口

对象和数组通过引用传递。Vue 不会为普通 prop 做昂贵的深层冻结，因此子组件可能直接改变对象的内部字段，让父侧也看到变化。

这并不是 `update:modelValue` 自动执行了，更不意味着父级收到更新事件。例如把“书架配置”的 `code` 字段直接改掉，可能让界面更新，却绕过父侧事件处理、校验或保存逻辑。

如果组件承诺通过模型更新，应优先发出符合契约的新值，由父侧完成状态更新；只有父子有意紧密耦合时，才应把共享可变对象作为另一种明确设计。两种设计不能靠“看起来都变了”混为一谈。

## 现代补充：Vue 3.4+ 的 `defineModel`

这一节不是原迁移页的旧新版本对照，而是现行官方指南推荐的简写。

`defineModel` 是 `<script setup>` 中由编译器处理的宏。它把模型 prop 与对应更新事件的声明封装起来，返回一个可读写的 ref：

```vue
<script setup>
const notebookName = defineModel('name', {
  type: String,
  required: true
})
</script>

<template>
  <input aria-label="笔记名称" v-model="notebookName" />
</template>
```

父组件对应 `v-model:name`。如果不传模型名，默认契约仍然是 `modelValue` / `update:modelValue`。宏没有另造第三套通信协议。

在脚本里通过 `.value` 读写模型 ref；模板会自动解包。这里能写，是因为模型 ref 封装了更新通道，不是普通 prop 忽然变成可写。

现行指南还支持从 `defineModel` 结果中取得修饰符，以及通过 `get` / `set` 做读取或写入转换。理解这些便利之前，仍需要知道实际对外的 prop 和事件是什么。

一个重要提醒是默认值不同步：如果子模型设有默认值，而父侧绑定值是 `undefined`，子侧可能已经显示默认值，父侧却仍是 `undefined`。子侧默认值并不等于已通知父侧初始化。需要共享同一个初始状态时，应在父侧明确提供它，而不是把默认值误当作已完成的双向同步。

## 留下来的理解

Vue 3 没有消除双向绑定中的两条单向路径，而是让它们更容易命名和组合：

- 默认模型有固定的 prop / event 名称。
- 命名模型按同一规则生成更新事件。
- 多模型是多条独立通道。
- 修饰符携带转换意图，具体行为仍有实现边界。

只记住 `value` 换成 `modelValue`，很容易漏掉自定义 `model`、包装组件和 payload。真正值得记的是：**父状态由谁持有，子组件读什么，发出什么，以及父侧收到事件后怎样更新。**

## 来源与版本范围

- 主文：[Vue 3 Migration Guide — v-model](https://v3-migration.vuejs.org/breaking-changes/v-model.html)。完整阅读 Overview、Introduction、2.x Syntax、3.x Syntax、Migration Strategy 与 Next Steps。
- 补充：[Component v-model](https://vuejs.org/guide/components/v-model.html)。用于解释修饰符传递、可写计算属性、Vue 3.4+ `defineModel` 和默认值不同步。
- 补充：[Props — One-Way Data Flow](https://vuejs.org/guide/components/props.html#one-way-data-flow) 与相邻对象/数组修改章节。用于说明状态所有权；没有把现行指南的新增能力归入最初的迁移契约。
