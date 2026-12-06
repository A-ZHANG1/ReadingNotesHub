# Observability concepts

LangChain / LangSmith 官方文档：[Observability concepts](https://docs.langchain.com/langsmith/observability-concepts)。

这篇文章的主线是：**先把一次 AI 应用执行记录成有关系的数据，再选择合适的视角阅读它。** 单独知道“回答用了两秒”不够；还需要知道执行了哪些步骤、步骤如何嵌套、哪些请求属于同一段对话，以及这些执行是否产生了有用的结果。

我的概念地图：

```text
存放在哪里：organization → workspace → agent → environment
记录了什么：run → trace → thread
怎样阅读对话：thread 中的消息 → trajectory
怎样补充含义：tags / metadata / feedback / user_id
怎样采集与保存：integrations / manual instrumentation / retention
```

范围是原文的数据模型、组织方式、附加信息、采集入口和保留机制。下面的书店助手、时间线、JSON 和费用数字均为自拟示意，不是 SDK 请求格式、产品实测或官方价格。

## 一个步骤、一次操作、一段会话

### Run：执行中的一个工作单元

运行记录（run）表示 agent 执行的一项工作，例如调用语言模型、格式化提示词、检索资料或调用工具。原文用 OpenTelemetry 的 span 帮助理解：两者都把一个工作单元变成可观察的记录；这不是说两套产品的字段和 API 完全相同。

假设书店助手收到“帮我找一本适合第一次露营的书”。应用可能先整理问题，再检索目录，最后让模型根据候选书组织回答。把它们分成 run，才能区分“检索没有结果”和“模型没有采用已有结果”。只记录最终答案，会丢掉中间的分界。

Run 不等于一次模型调用。一个普通函数也可以成为 run；外层编排同样可以用 run 包住内部步骤。因此 run 可以有子 run，而不只是平铺的事件列表。

### Trace：一次操作的运行树

追踪（trace）把单次操作中的 runs 收集起来，用唯一的 trace ID 关联。单次用户请求触发的模型、工具和后续模型调用，可以属于同一个 trace。

```text
trace T-A：处理“第一次露营适合读什么？”
└─ root run：recommend-book
   ├─ run：prepare-question
   ├─ run：retrieve-catalogue
   └─ run：compose-answer
```

这里的 trace 是集合与关联关系，不应再把它算成树上的一个额外执行步骤；树根本身已经是一个 run。根 run 和子 run 都属于 T-A。

树形结构保留“谁调用了谁”。例如检索 run 下面还可以有两个数据源调用。它们不是两次独立用户请求，而是一次操作中的不同分支。原文对 trace 的比较也强调：它包含各个 run 的完整输入、输出，适合定位一次操作为何失败或耗时。

原文当前给出的容量边界是**每条 trace 最多 25,000 个 runs**，超过后该 trace 的新增 runs 会被拒绝。不能把“应用继续执行”误认为“后面的步骤一定继续被记录”。

### Thread：把多轮 trace 串起来

会话线程（thread）是一段多轮交互中的 trace 序列。原文对一轮（turn）的定义是：用户的一条消息，以及 agent 为回应它所做的全部工作。每轮单独记录成 trace。

```text
thread conversation-demo
├─ trace T-A：用户问入门露营读物 → 检索 → 推荐
└─ trace T-B：用户追问“有没有更轻便的版本？” → 再检索 → 回答
```

把 `thread_id` 作为 metadata 的键传入，并让同一会话的 traces 使用相同的唯一会话值，就能建立这种关联。它表达“这些操作属于同一段会话”，不表达子函数调用关系。

这几个 ID 的职责不能混用：

- run ID 指向某个具体步骤，例如第一轮中的目录检索。
- trace ID 指向一次操作中的整组 runs。
- `thread_id` 跨 trace 关联一段多轮会话。

例如第二轮忽略了第一轮的“第一次露营”，只看 T-B 的最终输出可能很难判断上下文在哪里丢失；沿 thread 查看前后轮输入、输出，才有比较对象。

### Trajectory：同一段会话的消息投影

轨迹（trajectory）不是 thread 之上的又一个容器，也不是“另一种 trace ID”。它是对 thread 中 traces 的**投影**：保留 human、AI、tool 消息，移除 run 的嵌套，按首次出现顺序形成去重后的平面列表。

```text
保留执行结构的 thread                 只看消息往来的 trajectory
T-A                                 1. human：找一本入门露营书
  模型 → 工具 → 模型                 2. AI：发起目录检索
T-B                                 3. tool：返回候选书
  模型 → 工具 → 模型                 4. AI：给出推荐
                                    5. human：有没有轻便版本？
                                    6. AI：发起补充检索
                                    7. tool：返回版本信息
                                    8. AI：比较两个版本
```

这些是概念性的消息摘要，不是产品的原始 message schema。

第二轮模型的输入经常再次带上第一轮历史。如果机械拼接各次输入，旧消息会重复很多次。Trajectory 的意义在于让已经出现过的消息只出现一次，阅读实际交互路径，而不是反复阅读上下文副本。

原文没有在这里规定“怎样判定两个消息是同一条”的算法，因此不能自行把去重解释成按字符串内容去重。用户在不同轮真的重复同一句话，与历史消息被重新携带，不是同一个问题。

### 三种观察视角的分工

| 想知道什么 | 更直接的视角 | 保留的关键信息 |
| --- | --- | --- |
| 这次推荐为何慢？ | Trace | 单次操作中的运行树、输入输出和步骤关系 |
| 第二轮是否接上了第一轮？ | Thread | 多轮 trace 的顺序，同时保留各轮内部结构和时间信息 |
| agent 到底说了什么、调用工具得到了什么？ | Trajectory | 去重、有序的消息交换，不保留运行树细节 |

这是信息取舍，不是三个质量等级。Trajectory 比较好读，但不能因此拿它代替完整 trace 来计算每个子步骤的耗时。原文还提到可用 LangSmith Chat 分析 traces、runs 和 threads；本文只记录这个入口，不展开未读的 Chat 使用文档。

## Trace 放在哪里：组织、工作区、agent 和环境

原文当前的容器层级是：

```text
Organization
└─ Workspace
   └─ Agent：book-helper（工作区内的稳定标识）
      ├─ Production
      ├─ Staging
      ├─ Development
      └─ Local
```

四种 environment 是原文列出的固定集合。每条 trace 落入**一个 agent 的一个环境**。这样，查看生产行为时不必每次通过排除测试标签来猜哪些是生产请求。

Agent 的标识解决“是谁产生的 traces”；environment 解决“在哪个执行环境中产生”。某个 run 上的 `environment` metadata 可以补充上下文，但不能把一个任意字符串当作已经完成了容器级环境路由。

兼容旧 API 时还会遇到 tracing project。原文说明：**每个 agent environment 背后都有自己的 tracing project 存储**；部分 API 或集成仍通过 `project_name`、`session_id` 等字段引用它的名字或 UUID。

所以旧字段中的 `session_id` 不能只凭名称就解释成多轮 thread 的 ID，也不表示必须额外再创建一个 agent。这里讲的是环境背后的存储引用；多轮关联在本文对应的是 metadata 中的 `thread_id`。

同理，trace 是 runs 的 collection，thread 是 traces 的序列，tracing project 是存储容器。三个“收集起来”的含义不同，不能都称作“会话”后再混用。

## 为执行记录补充含义

### Tags：便于分类的字符串

标签（tags）是附加到 runs 的字符串，适合在界面里分类、筛选和分组。

例如为书店推荐请求标记 `recommendation`、`catalogue-search`，便于取出“所有涉及目录搜索的 runs”。标签表达某类归属，不必承担结构化数据的职责。

### Metadata：带字段名的上下文

元数据（metadata）是 runs 上的键值对。原文举出的用途包括 agent 版本、环境及其他上下文，也支持筛选和分组。

把“版本”保存成 `agent_version: "v3"`，比把所有信息拼成一个长标签更容易准确分组。下面只是说明信息归属的概念 JSON：

```json
{
  "name": "recommend-book",
  "tags": ["recommendation", "catalogue-search"],
  "metadata": {
    "thread_id": "conversation-demo",
    "user_id": "reader-demo",
    "agent_version": "v3",
    "catalogue_snapshot": "sample-17"
  }
}
```

读法是：这是一次推荐步骤；它属于特定会话，由某个版本使用某份目录快照处理。这个 JSON 没有给出真实 run ID、时间戳或完整 SDK 字段，不能直接当成发送 trace 的请求体。

### Feedback：评价某个 run，而不只是给它贴标签

反馈（feedback）用于按某个标准给**单个 run**评分，通过唯一 run ID 绑定。原文把每条反馈概括为一个 tag 和一个 score；评分可以是连续的，也可以是离散、类别式的，反馈 tag 可以在组织内跨 runs 复用。

这里的 tag 是评价标准的标签，不等于前面的 run tags 自动产生了评分：

- `catalogue-search` 这个 run tag 说明执行属于什么类别。
- `answer_relevance` 这样的反馈标签说明正在评价哪一方面。
- 其对应 score 才给出该方面的评价结果。

例如对最终回答 run 记录“相关性高”，对检索 run 记录“候选资料不足”，两者并不矛盾：模型可能碰巧给出了合理答案，但检索过程仍存在问题。反过来，“没有异常、耗时短”也不能代替“回答真的有用”这类评价。

这篇概念页没有展开评分 API 的字段、枚举和来源结构；不要据此把自然语言中的 tag 直接写成某个未经核对的 API 参数。

### Users：应用用户，不是 LangSmith 登录账号

原文指定在 trace 的**根 run**上设置 `user_id` metadata。LangSmith 据此显示用户 ID、按用户过滤 traces、按用户分组图表，并在 Monitoring 的 Users 页查看用户活动。

`user_id` 指应用服务的终端用户，不是 LangSmith 账号。它也不是 `thread_id`：同一个用户可以发起多段会话；把这两个值强行合并，会失去“用户”和“某段对话”的区分。

在自拟示例中使用 `reader-demo` 这样的替代标识就足够说明关联，不需要把姓名、邮箱或消息全文塞进分类字段。

## 顺着 run 边界理解延迟和费用

这一节是依据运行树结构推导的原创例子，不是原文规定的性能公式，也不声称代表 LangSmith 某张图表的精确聚合口径。

### 延迟：嵌套、并行会改变加法

假设根 run 覆盖 0–1200 ms，两个检索并行，等它们都结束才调用模型：

```text
root                 0 ───────────────────────────────── 1200 ms
  检索书名              40 ─── 240
  检索简介              40 ────── 340
  模型生成                              360 ───────── 1160
```

根 run 的经过时间是 1200 ms。三个子 run 的时长相加却是：

```text
200 + 300 + 800 = 1300 ms
```

不是记录错了，而是两个检索有 200 ms 的时间重叠。按此例的依赖关系，根 run 的时间可以分解成：

```text
开始准备 40
+ 并行检索的较长分支 max(200, 300)
+ 两阶段之间 20
+ 模型生成 800
+ 结束整理 40
= 1200 ms
```

把树上所有 run 时长直接相加，还会把父 run 已经覆盖的子 run 时间重复累计。这里真正关心的是：沿着决定结束时间的依赖路径，哪些步骤必须等待。

边界也很重要：这个 1200 ms 只覆盖根 run 的起止；若浏览器发送前排队、网络传输或页面呈现发生在它之外，用户感知的等待就不等于 1200 ms。时间线没有记录到的阶段不能凭空归因给模型。

### 费用：先明确计数对象和价格假设

假设本例只有一次计费模型调用，输入 1200 tokens，输出 300 tokens；虚构单价为每百万输入 tokens 2 美元、每百万输出 tokens 8 美元：

```text
输入：1200 / 1,000,000 × 2 = 0.0024 美元
输出： 300 / 1,000,000 × 8 = 0.0024 美元
合计：                         0.0048 美元
```

这个数字不是“整段会话总费用”，也不是“应用所有成本”。它不包含另一轮 trace、检索服务费用、缓存折扣或其他计费项目。

如果还发生一次确实被计费的模型重试，使用 800 输入 tokens、100 输出 tokens，则按同一假设另加 0.0024 美元，总计 0.0072 美元。最终只给用户显示一次答案，不代表只产生了一次调用成本。

计数时应追到独立计费调用，不能把子模型 run 的费用和已经汇总这些子 run 的父级费用重复相加。至于供应商实际 token 用量、缓存、特殊模型计费和产品费用展示如何处理，概念页没有提供完整规则，不能用这个算术例子推定。

## 怎样把 traces 送进去

原文给出两条路线：

- **集成（integrations）**：为受支持的模型提供商或框架自动采集输入、输出、metadata，属于自动插桩。原文列举 LangChain、LangGraph、OpenAI、Anthropic、CrewAI 等；具体接入仍应以对应集成文档为准。
- **手动插桩（manual instrumentation）**：当代码不在支持范围内，或希望精确控制记录边界时，主动增加 tracing。

手动插桩又有三个粒度：

| 入口 | 它让什么成为可观察边界 |
| --- | --- |
| `@traceable` / `traceable` | 一个函数 |
| Python 的 `trace` context manager | 一段代码块 |
| `RunTree` API | 显式构造、控制运行结构 |

例如目录清洗是一个自定义函数，仅有模型自动集成未必能解释它做了什么；给这个函数增加 tracing，才有机会在模型调用之前看到清洗步骤。这里的重点不是“每行都记录”，而是使想分析的工作单元具有可识别的边界。

本文不展开凭据配置、SDK 调用或上传策略，避免把概念页改写成另一个安装教程。

## 保存多久，也是数据模型的一部分

Trace 按 base 或 extended 层级对应的保留期保存，到期后永久删除，只保留有限的使用统计 metadata。原文把具体时长交给按托管方式区分的 Usage and billing 页面，因此不能从概念页推导一个适用于所有部署的天数。

原文给出的长期保存办法是把需要的数据加入 dataset；dataset 可在来源 trace 删除后继续持久保存。这里应区分“挑选出来的数据样本被保留”和“原 trace 的整棵执行树必然永久可查”，不能把前者扩写成后者。

所以，thread 的关联、feedback 的评分和漂亮的可视化，都不等于无限期保存原始执行资料。

## 参考与范围

- 主来源：[LangSmith — Observability concepts](https://docs.langchain.com/langsmith/observability-concepts)，阅读版本为 2026-12-06 可获取页面。
- 本文没有读取并展开原文链接的 SDK、计费、Chat、dataset 操作指南；其中的具体配置与价格不在本笔记的结论范围内。
- Agent/environment 容器层级与 25,000 runs 限制属于本次页面所述产品行为，不宜脱离版本长期当作不变常量。
