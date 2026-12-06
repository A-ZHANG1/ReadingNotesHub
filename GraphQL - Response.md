# Response

GraphQL 官方学习文档：[Response](https://graphql.org/learn/response/)。

这篇文章最值得记住的不是“GraphQL 返回 JSON”，而是：**响应既表达得到的数据，也表达执行停在什么阶段、哪些字段没有得到结果。** HTTP 请求完成、GraphQL 操作开始执行、每个字段都成功，是三个不同判断。

概念主线：

```text
data：操作执行后的结果形状
errors
  ├─ request errors：执行前就无法继续
  ├─ field errors：执行中的某个位置失败
  └─ network errors：通信未能完整完成，不一定有 GraphQL 响应
extensions：实现自行附加的信息
```

下面用原创的图书目录示例解释响应。JSON 是响应示意，GraphQL schema 与操作用于说明机制，没有连接真实服务。`path`、非空传播的严格细节补自 GraphQL September 2025 规范；HTTP 状态码单独按补充资料讨论，不归到原文没有规定的内容里。

## Data：返回的是选择结果，不是数据库原样输出

客户端在选择集（selection set）里写出需要的字段，服务端的结果在 `data` 下反映这份选择的结构。字段解析器（resolver）负责为一个字段取得值；GraphQL 执行过程再把各字段结果组成响应。

假设服务暴露的相关 schema 是：

```graphql
type Query {
  book(id: ID!): Book
  catalogue: Catalogue
}

type Catalogue {
  items: [Book]
}

type Book {
  id: ID!
  title: String!
  subtitle: String
}
```

`!` 表示非空（Non-Null）；没有 `!` 的位置允许为 `null`。`[Book]` 表示列表，并且列表本身、每个元素都可以为空，后面会看到这个区别的作用。

请求一个字段时可以给它起响应别名（alias）：

```graphql
query ShelfCard {
  featured: book(id: "bk-17") {
    title
    subtitle
  }
}
```

成功结果：

```json
{
  "data": {
    "featured": {
      "title": "山野观察手记",
      "subtitle": "从身边的植物开始"
    }
  }
}
```

逐层看：`data` 是执行结果；`featured` 来自客户端的别名，不是 schema 字段的新名字；里面只有请求的 `title`、`subtitle`，没有因为对象里存在 `id` 就自动返回它。

原文也提醒，GraphQL 核心规范并不强制 JSON 序列化，也不强制 HTTP 传输。JSON、HTTP 对 query 和 mutation 很常见；subscription 则经常配合 WebSocket 或服务端发送事件。不能把一种常见部署方式反过来当成 GraphQL 语言本身的定义。

## Errors：先分清失败发生在哪一阶段

```text
收到请求
  ↓
解析文档、验证、准备执行
  ├─ 无法继续 → errors，省略 data
  ↓
字段执行
  ├─ 全部完成 → data
  └─ 某处失败 → data + errors；data 可能是部分结果，也可能为 null

通信层在上述过程前、中、后都可能中断；
客户端未必收到以上任一种完整响应。
```

**补充规范细节：**`errors` 是非空错误数组，不是单个错误对象。没有错误时应省略这个键，而不是用 `errors: []` 来表示成功。一次普通执行结果包含 `data`；执行前失败的 request error result 不包含 `data`。

### Request errors：还没有开始执行字段

原文列出的典型情况包括语法错误、请求 schema 中不存在的字段，以及变量声明类型与字段参数类型不匹配。

比如下面的操作在语法上成立，但 `Book` 没有 `shelfCode`：

```graphql
query BookCard {
  book(id: "bk-17") {
    title
    shelfCode
  }
}
```

一个可能的错误响应是：

```json
{
  "errors": [
    {
      "message": "Cannot query field \"shelfCode\" on type \"Book\".",
      "locations": [{ "line": 4, "column": 5 }]
    }
  ]
}
```

这一失败发生在验证阶段，因此不是“先读出了 title，再发现 shelfCode 失败”。整个操作还没有进入字段执行，没有 `data`，也没有局部 `title` 结果。

`locations` 指向请求文档的位置，不是 JSON 响应中的位置；此例第 4 行第 5 列就是 `shelfCode` 的起点。错误文案由实现决定，示例不是要求所有服务逐字输出同一句英文。

还要区分两种“变量有问题”：

- 文档声明 `$id: Boolean!`，却传给要求 `ID!` 的参数，属于文档验证问题。
- 文档声明 `$id: ID!` 并正确使用，但传入的变量 JSON 是 `{"id": null}`，属于执行前的变量值强制转换（coercion）失败。**这是规范补充**，不是把运行时变量值和文档的静态类型验证混为一谈。

这两种都可能导致 request error、没有 `data`。September 2025 规范还包括无法确定执行哪个 operation 等执行前失败原因。

### Field errors：某个结果位置不能正常完成

原文的另一类错误发生在执行期间，例如 resolver 抛出异常，或者给非空输出位置返回 `null`。这时执行器会尝试继续其他字段，并把能完成的部分与错误信息一起返回。

仍使用 `ShelfCard` 操作。假设 `title` 正常，但取 `subtitle` 的服务失败：

```json
{
  "data": {
    "featured": {
      "title": "山野观察手记",
      "subtitle": null
    }
  },
  "errors": [
    {
      "message": "Subtitle service is unavailable.",
      "locations": [{ "line": 4, "column": 5 }],
      "path": ["featured", "subtitle"]
    }
  ]
}
```

这里既不能说“完全成功”，也不能说“没有任何数据”。`title` 已返回；失败的 `subtitle` 允许为空，因此用 `null` 表示该位置没有成功结果。

**术语补充：**学习页仍称 field errors；September 2025 规范使用 execution errors，并明确说明这是旧称 field errors 对应的新术语。执行错误还涵盖字段参数或结果强制转换等失败，不只限于 resolver 显式抛异常。

## Null、path 和非空传播：结果消失在哪里，错误发生在哪里

本节主要补自 September 2025 规范的 Response、Handling Execution Errors。原文介绍了部分响应与非空字段错误，规范进一步解释其结构规则。

### Null 本身并不等于错误

如果一本书本来就没有副标题，合法结果可以是：

```json
{
  "data": {
    "featured": {
      "title": "山野观察手记",
      "subtitle": null
    }
  }
}
```

它与上一例的 `data` 完全相同，但没有 `errors`。因此仅用 `subtitle === null` 无法判断这是“没有副标题”，还是“取副标题失败”；必须结合错误信息。

也别把下列状态混成一个：

- 没有 `data` 键：request error，没有进入操作执行。
- 有 `data`，其中某个字段为 `null`：可能是正常空值，也可能是字段失败。
- `data: null` 且有 `errors`：执行开始过，但非空传播等执行错误使整个结果无法保留。

### Path 是响应路径，因此使用 alias

一个错误必须有描述性 `message`；能关联请求文档位置时应提供 `locations`；能关联结果字段时必须有 `path`。

`path` 从 `data` 所代表的结果根开始，不包含字符串 `"data"`。字段段使用响应名，列表下标从 0 开始。

例如目录请求：

```graphql
query Shelf {
  catalogue {
    picks: items {
      id
      title
    }
  }
}
```

第二本书的 `title` 出错，对应：

```text
["catalogue", "picks", 1, "title"]
             ↑ alias  ↑ 第二个元素
```

不能写成 `["catalogue", "items", 1, "title"]`，因为响应中这个列表叫 `picks`。也不能把 `locations` 的行号当成列表下标：前者定位请求文字，后者定位执行结果。

### Non-Null 让错误向上移动，但不改写错误起点

在前面的 schema 中，`title: String!` 不允许为 null。假设第二本书的 title resolver 失败：

1. 失败位置本应产生 null。
2. 但 title 非空，不能在 Book 对象里留下 `title: null`。
3. 于是该 Book 结果整体变为 null。
4. `items: [Book]` 允许元素为空，传播在第二个列表元素处停止。

结果是：

```json
{
  "data": {
    "catalogue": {
      "picks": [
        { "id": "bk-17", "title": "山野观察手记" },
        null
      ]
    }
  },
  "errors": [
    {
      "message": "The selected title could not be loaded.",
      "locations": [{ "line": 5, "column": 7 }],
      "path": ["catalogue", "picks", 1, "title"]
    }
  ]
}
```

虽然响应里已不存在第二本书的 `title` 属性，`path` 仍指向最初失败的位置。它不是“最后变成 null 的位置”。同一错误向上传播，也不意味着每经过一个父级就再添加一条相同错误。

### 列表的两个非空标记，约束的不是同一件事

下面只改变 `items` 类型，继续假设第二本书的非空 `title` 失败，并保持 `Query.catalogue: Catalogue` 可空：

| `items` 类型 | 列表能否为空 | 元素能否为空 | 此例传播到哪里 |
| --- | --- | --- | --- |
| `[Book]` | 能 | 能 | 第二个元素变 null，保留其他元素 |
| `[Book]!` | 不能 | 能 | 仍只让第二个元素变 null；列表本身还在 |
| `[Book!]` | 能 | 不能 | 整个 `picks` 列表变 null |
| `[Book!]!` | 不能 | 不能 | `catalogue` 对象变 null |

最后一行的响应为：

```json
{
  "data": { "catalogue": null },
  "errors": [
    {
      "message": "The selected title could not be loaded.",
      "locations": [{ "line": 5, "column": 7 }],
      "path": ["catalogue", "picks", 1, "title"]
    }
  ]
}
```

若进一步把 `Query.catalogue` 改成 `Catalogue!`，从错误源到结果根都没有可空边界，则变成：

```json
{
  "data": null,
  "errors": [
    {
      "message": "The selected title could not be loaded.",
      "locations": [{ "line": 5, "column": 7 }],
      "path": ["catalogue", "picks", 1, "title"]
    }
  ]
}
```

这解释了为什么“field error 一定保留部分可用数据”不够准确。执行器会尝试保留数据，但能保留到哪一层受非空类型约束。`!` 是结果保证，也是失败传播边界的选择，不是无代价的更严格标注。

## Network errors：没有收到结果，不代表没有执行

原文把 SSL 错误、连接超时等归为网络错误：它们不是 GraphQL 独有，会阻断完整通信，也不保证返回一个包含 `errors` 的 GraphQL JSON。

一个自拟场景是：客户端提交“预留一本书”，服务端已经完成预留，但响应返回途中连接断开。客户端观察到超时，却不能由此推断“预留没有发生”。这是通信结果与业务执行结果不同步的可能性，不是原文给出的服务行为保证。

所以原文提到某些库支持重试，不等于所有失败操作都可以安全重发。查询和有副作用的 mutation 应分别考虑；后者是否支持重复提交，需要应用自己的幂等约定，而不是由 `errors` 数组代替保证。

另一个容易混淆的情况是代理返回 HTML 错误页。它可能有 HTTP 状态码和响应体，却没有合法 GraphQL 响应。不能把 JSON 解析失败、GraphQL 字段失败、网络中断都压成一种错误。

## Extensions：标准留出的扩展位置，不是统一业务协议

原文把 `extensions` 作为第三个顶层键。若存在，它必须是对象，但内部内容由实现决定，例如遥测、限流额度等；这些信息是否开放、在什么环境开放，也取决于服务实现。

一个自拟成功响应：

```json
{
  "data": {
    "featured": {
      "title": "山野观察手记",
      "subtitle": null
    }
  },
  "extensions": {
    "requestId": "demo-request-42",
    "quota": { "remaining": 18 }
  }
}
```

`requestId` 和 `quota.remaining` 都是本例自定义字段，不是 GraphQL 保证每个服务都提供的属性。客户端不能仅因为另一个服务支持它们，就认为新服务也遵循同一格式。

**规范补充：**每条错误也可以有自己的 `extensions`：

```json
{
  "data": {
    "featured": {
      "title": "山野观察手记",
      "subtitle": null
    }
  },
  "errors": [
    {
      "message": "Subtitle service is unavailable.",
      "path": ["featured", "subtitle"],
      "extensions": { "code": "SUBTITLE_UNAVAILABLE" }
    }
  ],
  "extensions": { "requestId": "demo-request-43" }
}
```

这两层含义不同：顶层扩展描述整份响应，错误扩展描述这一条错误。`SUBTITLE_UNAVAILABLE` 是服务定义的错误码，不是规范中的通用枚举。

按规范，执行结果和请求错误结果的顶层只能使用 `data`、`errors`、`extensions`；实现扩展应放在专用位置，而不是另加一个顶层 `debugInfo`。

## HTTP 状态码：补充资料与版本边界

主文明确将 HTTP 细则交给另一份 GraphQL over HTTP 草案。核心 GraphQL 规范决定结果形状，不决定“所有 GraphQL 请求都必须返回 200”。

阅读时需要分开三件事：

- `Content-Type` 说明收到的内容用什么媒体类型表达；普通 `application/json` 本身不保证这是 GraphQL 结果。
- HTTP 状态码表达传输端点的处理情况，中间代理也可能产生响应。
- `data`、`errors` 表达 GraphQL 请求是否进入执行、执行产生了什么。

**2026-12-06 获取到的 HTTP working draft 存在需要保留的差异：**其 Status Codes 主段建议同时有 `data` 和 `errors` 时用自定义 `294`；但同页的 “Field errors encountered during execution” 示例仍建议 `200`。Partial success 一节又明确 `294` 尚不是正式批准的 HTTP 状态码，建议仅配合 `application/graphql-response+json` 使用。

因此这里不把这个移动中的草案整理成一张假装稳定、没有矛盾的状态码对照表，也不把 294 写成生产服务的通行规则。该版本主段还规定：有非 null 的 `data` 时必须是 2xx；没有 `data` 的 request error result 则使用适当的 4xx 或 5xx。实际服务是否实现该版本、如何兼容旧客户端，需要单独确认。

对阅读响应而言，比较稳固的结论是：

1. 200 不能证明所有字段都成功。
2. 非 200 也不意味着响应体必定无法包含有意义的 GraphQL 错误。
3. 先结合实际媒体类型判断如何解析，再检查 `data`、`errors` 的存在与内容；不能只看一个状态码就推断全部业务结果。

## 参考与范围

- 主来源：[GraphQL Learn — Response](https://graphql.org/learn/response/)，涵盖 Data、Request errors、Field errors、Network errors、Extensions。
- 补充：[GraphQL September 2025 — Response](https://spec.graphql.org/September2025/#sec-Response)，用于错误结构、路径、alias、扩展字段及执行结果定义。
- 补充：[Handling Execution Errors](https://spec.graphql.org/September2025/#sec-Handling-Execution-Errors)，用于非空传播、列表元素和整份 data 的边界。
- 补充：[GraphQL over HTTP working draft](https://graphql.github.io/graphql-over-http/draft/)，只用于明确传输层与结果层的分工，并保留本次读取时的状态码表述差异。

本笔记围绕普通操作结果展开；不扩展为订阅流、增量交付或某个客户端缓存库的完整教程。示例错误文案、自定义扩展和数据都不是官方约定。
