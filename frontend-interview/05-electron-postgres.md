# 05｜Electron 权限边界与 PostgreSQL 事务：让一次操作安全、完整地发生

## 先抓住树干

任务列表桌面应用里，一个“导出搜索结果”按钮看似只做一件事，实际会跨过网页、桌面权限、数据库几个边界。需要分别回答：

1. **谁可以要求程序做这件事？** 页面展示数据，不等于页面应拥有读取任意文件、调用任意系统功能的权限。
2. **这件事怎样才算完成？** 扣减导出额度、创建导出任务必须一起成功；两个窗口同时操作，也不能把同一份额度花两遍。

**一句话树干：在权限边界上只放行经过核实的业务动作，在数据边界上把业务不变量保护到提交时刻。**

“业务不变量”指无论失败、并发还是重试都必须成立的规则，例如“额度不能为负”“同一个请求不能扣两次”。Electron 负责的权限隔离与 PostgreSQL 负责的数据一致性不是同一种隔离，不能互相代替。

### 先备概念

- **进程**：操作系统管理的执行单元；不同进程有各自的内存和权限环境。
- **JavaScript 上下文**：一套全局对象和执行环境；同一进程里可以有多个上下文，不等于多个操作系统沙箱。
- **IPC**：进程间通信。页面不能直接操作某项资源时，通过消息请求有权限的一方代办。
- **事务**：数据库把若干操作作为一个提交或回滚单位；不是 JavaScript 的 `async` 函数，也不是 HTTP 请求本身。
- **快照**：某次读取所依据的数据可见性视图；不保证之后的数据仍然相同。
- **幂等**：同一业务请求重复到达，不额外重复产生该业务效果；不是“SQL 没报错”。

### 本章知识树

```text
一次可信的业务操作
├─ A. 权限边界：Electron Security
│  ├─ 谁负责什么：renderer / preload / main
│  ├─ 隔离什么：Node 能力 / JS 上下文 / OS 沙箱
│  ├─ 如何跨界：窄业务 API → IPC → 来源、参数、业务授权
│  └─ 如何控制入口：内容、导航、新窗口、外部链接、依赖版本
├─ B. 数据边界：PostgreSQL Transactions
│  ├─ 完成单位：BEGIN / COMMIT / ROLLBACK
│  ├─ 局部撤销：SAVEPOINT，而不是局部提交
│  ├─ 并发正确：快照、条件更新、锁、隔离级别、约束
│  └─ 重试正确：唯一请求键 + 同一事务内的效果
└─ C. 合起来看
   ├─ 合法 IPC 仍可能重复到达
   ├─ 完整事务仍可能执行未获授权的动作
   └─ 只有提交和授权都成立，才能给 UI 正确的结果
```

这些分支都服务于树干：A 限制“谁能做”，B 限制“结果怎样才有效”，C 处理边界之间的失败。下面的代码和数据均为原创教学示例，**没有启动 Electron、连接 PostgreSQL 或实际执行这些示例**，结果均为机制推演，不是测试报告。

---

## A｜独立来源一：Electron《Security》

指定原文：<https://www.electronjs.org/docs/latest/tutorial/security>

这篇文章的核心不是“背几个安全配置”，而是提醒读者：Electron 应用把浏览器技术和桌面能力放在一起，网页里的错误可能碰到比普通网页更大的权限。因此应先缩小可用能力，再限制消息和内容入口，最后持续更新实际分发的运行时。

本节结合官方 Process Model、Context Isolation、Process Sandboxing 补充概念。安全清单中的概述不能代替与安装版本对应的 API 契约。

### A1. 第一根分支：renderer、preload、main 的分工

设想任务页面展示“整理书单”“复习 SQL”两条记录。合理的分工是：

| 部位 | 负责什么 | 不应默认获得什么 |
|---|---|---|
| renderer，渲染进程中的网页代码 | DOM、搜索框、筛选、加载态、显示结果 | 任意文件读写、任意 IPC 通道、系统命令 |
| preload，页面加载前运行的脚本 | 把少量业务能力通过 `contextBridge` 暴露给网页 | 给网页整包转交 Electron API |
| main，主进程 | 窗口生命周期、受控的桌面能力、执行 IPC 处理逻辑 | 把“来自页面”直接等同于“已经授权” |

**preload 不是第三类独立进程。** 它运行在渲染进程中；启用上下文隔离时，它与网页代码处在不同 JavaScript 世界。它更像一个窄接口适配层，而不是把所有业务搬过去的万能后端。

主进程运行在 Node.js 环境中，能力强，但不应承担所有重计算和不可信内容解析。把事情移到 main 只改变执行位置，不自动让输入可信，还可能让窗口管理被阻塞。

最小权限的设计问题不是“能不能给 renderer 开 Node”，而是：“用户只需要搜索任务，为什么页面需要 `readFile(path)`？”更小的接口是 `searchTasks(query)` 或 `exportVisibleTasks(filter)`，由有权限的一端决定可查询的数据范围和允许的输出位置。

### A2. 第二根分支：三个开关保护不同层

```text
nodeIntegration: false
    → 网页不直接拥有完整 Node.js 环境
contextIsolation: true
    → 网页与 preload/Electron 内部逻辑不共用那套 JS 全局对象
sandbox: true
    → 操作系统层限制渲染进程直接接触系统资源
```

#### 为什么上下文隔离不是沙箱？

上下文隔离解决“网页能否影响 preload 使用的全局对象、原型和内部能力”。例如两边的 `window` 不是同一个对象；在 preload 中给 `window.foo` 赋值，不会自动变成网页里的 `window.foo`。需要刻意使用 `contextBridge` 建立接口。

沙箱解决“这个渲染进程能直接做哪些系统操作”。它依靠 Chromium 和操作系统的限制，不只是把一个 JavaScript 变量藏起来。需要高权限的操作通过受控消息交给其他进程执行。

两者可以协作，但不能互相替代：

- 开着上下文隔离，却暴露 `invoke(channel, payload)`，页面仍可利用你主动交出的业务能力。
- 没有给网页 Node.js，也不等于 IPC 处理函数有正确授权。
- 沙箱不是防止所有资源消耗或所有逻辑错误的开关，更不表示 main 也被同样限制。

#### 当前默认值必须带版本理解

本次读取的官方页面注明：`nodeIntegration: false` 自 Electron 5 起成为默认行为；`contextIsolation: true` 自 Electron 12 起默认启用；渲染进程沙箱自 Electron 20 起默认启用。**这不是对所有历史版本、所有窗口及所有启动参数的保证。**

启用 `nodeIntegration` 会关闭对应渲染进程的沙箱；安全文档还提醒关闭上下文隔离会影响沙箱。不要把几个选项当作彼此毫无关系的布尔值，也不要为解决打包问题直接使用 `--no-sandbox`。

本次读取的沙箱专页明确说明：沙箱内 preload 仅有受限环境，`require` 只能载入列出的 Electron 模块，不能任意载入 Node.js 内置模块或本地 CommonJS 文件。因此，安全页和进程概览中“preload 可访问 Node.js”的概括，**不能解读为现代沙箱 preload 拥有完整 Node.js**。旧教程列出的可用模块也不能不经核实直接沿用。

`latest` 是移动入口。迁移时应核对应用锁定的 Electron 版本、对应文档、窗口配置、preload 打包方式和启动参数，而不是只检查教程里有没有写 `true`。

### A3. 第三根分支：把 IPC 当成有权限的业务入口

一个可解释的跨界流程是：

```text
网页调用固定业务方法
→ preload 转发到固定通道
→ main 核实发件窗口和 frame
→ main 校验参数
→ main 根据可信会话确认业务权限
→ 执行受限操作
→ 只返回必要的数据
```

这里有三种不同的检查：

1. **来源检查**：消息是否来自应用预期的窗口、顶层 frame 和可信 origin？
2. **输入检查**：参数是否满足类型、长度、枚举值及结构要求？
3. **业务授权**：当前用户能否看这个工作区的任务？来源正确并不代表任意资源都可访问。

不能只做其中一项。TypeScript 类型不会在运行时自动拦截不合格消息；preload 的校验也不能替代 main 接收处的校验。

#### 原创示例：只开放“搜索当前工作区任务”

以下是接口设计片段，不是完整可运行应用。假设应用只加载自己控制的 `https://tasks.example.test` 页面；主进程已把窗口与经过确认的工作区绑定。示例域名仅作占位，没有访问该站点。

preload：

```js
const { contextBridge, ipcRenderer } = require('electron');

contextBridge.exposeInMainWorld('taskAPI', {
  searchTasks: (query) => ipcRenderer.invoke('tasks:search', query)
});
```

main 中在创建窗口后安装的处理器：

```js
function installTaskSearch(mainWindow, authorizedTaskService) {
  const expectedContents = mainWindow.webContents;
  const expectedOrigin = 'https://tasks.example.test';

  ipcMain.handle('tasks:search', async (event, query) => {
    const frame = event.senderFrame;
    if (
      event.sender !== expectedContents ||
      !frame ||
      frame !== expectedContents.mainFrame ||
      frame.origin !== expectedOrigin
    ) {
      throw new Error('REQUEST_NOT_ALLOWED');
    }

    if (typeof query !== 'string' || query.length > 80) {
      throw new Error('INVALID_QUERY');
    }

    const normalized = query.trim();
    if (normalized.length === 0) return [];

    return authorizedTaskService.search({
      query: normalized,
      limit: 20
    });
  });
}
```

这个片段省略 `ipcMain` 的导入、应用启动与处理器卸载。**每个通道应只注册一次**；窗口重建时应清理或重新绑定，不要不断重复注册。`authorizedTaskService` 是接口约定：它在可信端确定当前身份和工作区，做数据访问授权，采用参数化查询，只返回 `{id, title}` 等必要字段；这些并未在示例中实现。

为什么没有让页面传 `workspaceId`、SQL、磁盘路径或 `limit`？因为这里的目标只是搜索当前工作区，越少自由参数，越少需要证明安全的状态空间。若业务确实需要选择工作区，应在可信端验证用户对目标工作区的权限，而不是删除该功能或相信页面传来的 ID。

当前安全文档建议用 `senderFrame.origin` 判断发件来源，不能仅以 `frame.url` 推断实际控制者；`about:blank`、`blob:` 和沙箱文档的 URL 不一定代表其来源。frame 还可能已被销毁而为 `null`。本示例同时限定顶层 frame 和具体 `webContents`，所以“来源域名相同”不是唯一判断条件。使用旧版 Electron 时必须核对相应 frame API，不能盲目复制最新属性。

#### 输入、步骤与预期

| 输入或情形 | 处理步骤 | 预期结果 |
|---|---|---|
| 指定窗口顶层页调用 `"  书单 "` | 来源通过 → 长度通过 → 去空格 → 搜索授权范围 | 返回最多 20 条必要字段 |
| 同一页面调用 `""` | 来源通过 → 得到空搜索词 | 返回空数组，不发起全库搜索 |
| 调用 `{query: "书单"}` | 来源通过 → 字符串检查失败 | `INVALID_QUERY`，不访问任务服务 |
| 非预期窗口、子 frame 或已失效 frame | 来源检查失败 | `REQUEST_NOT_ALLOWED` |
| 输入超过 80 个 UTF-16 代码单元 | 长度检查失败 | 拒绝；这里不是按“汉字数”计数 |

**反例一**：只把原始 `ipcRenderer.invoke` 包进 `contextBridge`，不限制 channel。虽然看起来“用了桥”，却把通道选择权交给了网页。

**反例二**：主进程确认来源正确，就读取用户指定的任意路径。来源检查不等于文件授权；业务接口仍过宽。

**反例三**：认为受信任 origin 内的脚本一定无害。该 origin 内若发生脚本注入，它仍能调用合法公开接口。因此还需要限制接口权限、操作频率和返回内容，并防范网页自身的注入问题。

如需向 renderer 推送事件，preload 应只传业务数据，不把 `IpcRendererEvent` 原样交给网页回调；该事件可能带出底层 IPC 能力。订阅还需要相应的取消订阅方式，避免页面重复挂载后处理多次。

### A4. 第四根分支：导航、新窗口与 `openExternal` 是不同入口

不能把“禁止新窗口”误当成“禁止所有导航”，也不能把“交给默认浏览器打开”误当成“任何字符串都可打开”。

- **导航**改变现有窗口里的内容。无须导航的页面可以阻止 `will-navigate`；需要导航时，应把允许范围收紧到业务所需。
- **新窗口**通过 `setWindowOpenHandler` 决定是否允许；默认拒绝比允许任意弹窗更容易推理。
- **外部打开**通过操作系统处理 URI，某些协议会唤起本机程序，`shell.openExternal` 不是只会打开 HTTPS 网页的函数。

#### 原创场景：帮助菜单只打开两个固定目的地

相比暴露 `openExternal(url)`，可以暴露 `openHelp(topic)`，可信端保存：

```js
const HELP_URLS = new Map([
  ['electron-security', 'https://www.electronjs.org/docs/latest/tutorial/security'],
  ['postgres-transactions', 'https://www.postgresql.org/docs/current/tutorial-transactions.html']
]);
```

流程是：核实 IPC 来源 → topic 必须是字符串且位于映射中 → 从映射取固定 URL → 调用 `shell.openExternal` → 处理 Promise 拒绝。网页不能自行提供 URL，也不能通过自定义协议要求系统打开其他程序。实际产品还应决定是否需要明确用户手势、确认以及频率限制。

如果产品确实允许动态 URL，使用 URL 解析器检查协议、完整主机/端口、凭据以及必要的路径范围；解析失败就拒绝。对 `https://docs.example.test` 做字符串前缀比较，会错误接受 `https://docs.example.test.other.test`。即便初始 URL 合格，后续重定向也不自动因此可信。

导航事件不是对主进程所有 `loadURL` 调用的统一授权层。应用主动加载、新 frame、重定向、嵌入内容等路径应按对应 API 分别控制。没有业务需求就不引入 `<webview>`；确需使用时核实创建参数、preload 来源和权限，不能因父窗口配置正确就假设所有嵌入内容正确。

### A5. 配置之外的收尾：内容、权限与维护

安全清单还应连成因果链，而不是孤立记忆：

1. **HTTPS 和资源来源控制**保护传输与来源，但不保证网站业务逻辑没有错误。
2. **CSP，即内容安全策略**限制页面能加载的脚本等资源，是防注入的附加层；它不能替代安全 DOM 使用方式和 IPC 授权。
3. **保持 `webSecurity` 等保护**，不要为修复跨域开发问题在生产中放宽同源限制或允许混合内容。
4. **对相关 session 显式制定权限策略**，只允许必要的站点和能力。安全页提醒缺省权限请求处理并非默认拒绝；不要照搬普通浏览器会弹确认框的预期。权限处理还应保证每次请求只完成一次。
5. **限制本地内容暴露**。官方建议优先自定义协议而不是直接依赖 `file://`；自定义协议处理器本身仍必须限制到允许的资源，不能把任意请求路径映射到整个磁盘。
6. **更新实际交付的 Electron、Chromium、Node.js 和依赖**。用户装的是应用携带的运行时，系统浏览器更新不自动更新你的应用。Fuses 可以进一步收紧不需要的运行能力，但要与打包方式一起验证。

边界：本节是公共文档的防御性学习笔记，不是对任何现有应用的安全审计，也不证明某套配置“绝对安全”。

---

## B｜独立来源二：PostgreSQL《Transactions》

指定原文：<https://www.postgresql.org/docs/current/tutorial-transactions.html>

这篇教程的中心是：**把若干相关数据变更合并成一个全部生效或全部取消的单位。** 它介绍事务块、回滚与保存点，是入门主干；完整并发设计需要继续看 Transaction Isolation、Constraints 和 Explicit Locking，不能从入门例子直接推出金融级的正确性结论。

### B1. 第一根分支：为什么需要 `BEGIN`、`COMMIT` 和 `ROLLBACK`

假设用户把任务“复习 SQL”标记完成，数据库需要同时修改任务状态并写入活动记录。若第一条 SQL 自动提交，第二条失败，界面与活动历史就不一致。

```sql
BEGIN;

UPDATE tasks
SET status = 'done'
WHERE id = 42 AND status = 'open';

INSERT INTO task_activity (task_id, action)
VALUES (42, 'completed');

COMMIT;
```

这是解释事务边界的片段，假设任务 42 确实存在且原状态是 `open`。完整实现必须检查 `UPDATE` 返回的行数：**影响 0 行不是 SQL 错误**，数据库不会自动知道“这次不应写活动记录”。发现未更新时应按业务语义回滚或返回“已经完成”，而不是继续制造一条完成历史。

- `BEGIN` 开启显式事务块。
- `COMMIT` 请求提交整个事务；成功后才能把这次操作当作已完成。
- `ROLLBACK` 放弃当前事务的可回滚数据变更。

如果不写 `BEGIN`，PostgreSQL 仍会让每条语句在事务中执行，通常是每条成功语句单独提交。这只能保证单条语句的原子性，不能自动把连续发出的两条语句捆在一起。驱动、ORM 可能代发事务命令，必须查清实际行为。

**同一事务必须使用同一数据库连接。** 从连接池分别取连接发出 `BEGIN`、`UPDATE`、`COMMIT`，不会神奇地成为同一事务。应用应获取一个 client，在 `try/catch/finally` 中提交或回滚后释放；无法确认连接状态时不能把故障连接当作干净连接继续复用。

#### 原子性、隔离性、持久性不要混成一件事

| 属性 | 回答的问题 | 不自动保证什么 |
|---|---|---|
| 原子性 Atomicity | 这组可回滚变更是否一起提交或取消？ | 业务算法本身正确、请求只执行一次 |
| 隔离性 Isolation | 并发事务之间能看见什么、怎样相互影响？ | 调用者有权限、所有读取永远最新 |
| 持久性 Durability | 确认完成后的结果能否在故障后保留？ | 数据备份、外部系统也完成、所有配置都同等可靠 |
| 一致性 Consistency | 业务规则与数据库约束能否保持成立？ | 数据库自动理解未写出的业务规则 |

教程解释的是通常事务保证。具体持久性还依赖数据库持久化配置和存储保障，不能把关闭同步持久化等配置下的表现与默认语义混为一谈。事务也不是撤销所有副作用的机器：已经发送的邮件、写出的外部文件不会因数据库回滚自行消失。序列计数也具有特殊事务行为，事务回滚后编号可以留下空洞。

### B2. 第二根分支：保存点是局部撤销，不是小型提交

原创例子：创建一条任务，同时尝试添加一个可选标签。两张表的简化结构为：

```sql
CREATE TABLE tasks (
  id integer PRIMARY KEY,
  title text NOT NULL,
  status text NOT NULL CHECK (status IN ('open', 'done'))
);

CREATE TABLE task_tags (
  task_id integer REFERENCES tasks(id),
  tag text NOT NULL CHECK (char_length(tag) BETWEEN 1 AND 16),
  PRIMARY KEY (task_id, tag)
);
```

输入：任务 73，标题“整理阅读清单”；用户第一次选择标签 `weekly`，随后决定使用 `study`。

```sql
BEGIN;
INSERT INTO tasks VALUES (73, '整理阅读清单', 'open');

SAVEPOINT optional_tag;
INSERT INTO task_tags VALUES (73, 'weekly');

ROLLBACK TO SAVEPOINT optional_tag;
INSERT INTO task_tags VALUES (73, 'study');
RELEASE SAVEPOINT optional_tag;

COMMIT;
```

推演步骤：

1. 创建任务后设置保存点；此时没有提交。
2. 插入 `weekly`。
3. 回到保存点，撤销 `weekly`，保留保存点之前的任务插入。
4. 加入 `study`，释放保存点，再提交外层事务。
5. 最终结果：任务 73 存在，只有 `study` 标签。

如果最后改成 `ROLLBACK`，任务和标签都会消失。`RELEASE SAVEPOINT` 只是释放局部回滚标记，并不会把此前变更单独变成永久结果。

**错误分支**：如果在保存点之后插入空标签，`CHECK` 会报错。事务进入失败状态，不能捕获异常后直接继续普通查询；可以回滚到已有保存点恢复，或回滚整个事务。直接在失败事务上发 `COMMIT` 不会把失败前的内容强行保存。客户端是否遇错后自动停止脚本取决于其设置，不能把这一交互示例当作所有驱动都会原样继续执行的脚本。

保存点适合“可选标签失败，但核心任务仍可创建”的业务。若两个步骤本来必须同时成功，就不能用保存点把必需步骤失败悄悄吞掉。

### B3. 第三根分支：原子事务为什么仍可能有并发错误

#### 情形一：事务完整，但判断依据过时

两个窗口同时读取导出额度，都是 10。各自计划消耗 7，然后都把额度设置成计算出的 3，并各创建一个任务。即使每个窗口的两条写入都包在事务里，若采用“读出旧值，在应用计算，再写回固定值”的方式，也可能出现两个任务共消耗 14、余额却仍为 3 的丢失更新。

问题不是某个事务只执行一半，而是两个事务的判断彼此没有协调。**原子性保护一个事务的完整性，不保证多个事务的组合符合业务规则。**

#### 情形二：默认隔离级别不是整段事务同一张照片

PostgreSQL 默认是 `Read Committed`。普通查询以语句开始时的已提交数据为基础；同一事务的两次查询之间，其他事务可能提交，因此读到不同结果。

| 时刻 | 事务甲 | 事务乙 |
|---|---|---|
| 1 | 查询任务 42，看到 `open` | |
| 2 | | 改为 `done` 并提交 |
| 3 | 再查询任务 42，看到 `done` | |

甲没有读到未提交数据，但两次结果不同。这不是原子性失效。相反，在 PostgreSQL 的 `Repeatable Read` 下，普通查询使用首个非事务控制语句建立的事务快照，再读不会看见乙后来提交的修改；它仍可能发生序列化异常，并非业务规则的万能保护。

隔离级别选择要围绕规则：

- **Read Committed + 条件更新**：适合把某一个确定行的检查与修改合并；简单、锁竞争范围明确。
- **显式行锁**：适合读完同一行后还需分步决定如何修改；读时用 `FOR UPDATE`，所有相关写路径要遵守协议。
- **Serializable**：适合复杂跨行读写规则，需要让成功提交的效果等价于某个串行顺序；应用必须处理序列化失败并重试整个事务。

`Serializable` 不意味着数据库完全停止并发，也不意味着一次请求必然成功。它通过检测不合法的并发关系让某些事务失败；增加了检测和重试成本。它不替代幂等键，因为先后执行两次相同请求本身也可能是合法的串行顺序。

补充两个容易误背的 PostgreSQL 特点：`Read Uncommitted` 实际按 `Read Committed` 工作；其 `Repeatable Read` 不允许幻读，但仍可能出现序列化异常。不要只背其他数据库或 SQL 标准的最低保证表。

### B4. 第四根分支：约束、锁和重试如何各司其职

**约束负责挡住不允许存下来的状态。**

- `NOT NULL`：额度必须存在。
- `CHECK (remaining >= 0)`：不能保存负额度。
- `PRIMARY KEY` / `UNIQUE`：不能保存重复业务键。
- `FOREIGN KEY`：任务必须引用存在的工作区。

`CHECK` 表达式算出 `NULL` 时并不视为违反，所以只写 `CHECK (remaining >= 0)` 不能代替 `NOT NULL`。涉及其他行的规则也不应塞进普通 `CHECK`，例如“该工作区所有任务费用之和不能超限”；它不是每次相关行变化都重新评估全局规则的机制。

**锁负责协调同时修改同一资源的事务。** `SELECT ... FOR UPDATE` 会锁住实际返回的行，通常阻止其他事务修改或以冲突方式锁定这些行，直到事务结束；它不会把普通查询都挡住，也不会凭空锁住一条不存在的行。防止“两个事务同时插入同一个请求键”应使用唯一约束，不能靠先查不存在就宣布自己拥有该键。

**重试负责处理允许发生的失败。** 锁可能等待，多个对象按相反顺序上锁可能死锁。统一锁定顺序、缩短事务、不要在持锁期间等待用户输入或网络请求，可以减少风险。死锁或序列化失败应回滚后，按有界策略重试整个业务事务，而不是只重试末尾一条 SQL。重试必须重新读取必要状态；保留旧判断就失去了重试意义。

### B5. 原创综合例：导出额度“不双花”与重复请求

下面只用**虚拟任务导出额度**解释数据库并发，不涉及真实货币，也不是生产金融系统方案或财务建议。实际金融系统还涉及账本、精度、审计、监管、对账等本章不覆盖的要求。

#### 先写出成立条件

我们要保证：

1. 额度不足时不创建导出任务。
2. 创建任务与扣额度在同一事务提交。
3. 相同工作区、相同请求键的成功请求最多扣一次。
4. 相同请求键若换了搜索条件或费用，应报冲突，而不是悄悄重用。

假设：费用由可信业务服务计算；访问工作区的权限已经确认；所有创建任务和额度变更遵守同一协议；演示期间不删除任务记录、不修改其请求键、费用或搜索条件；使用 `Read Committed`；一次事务使用同一连接。

```sql
CREATE TABLE export_quotas (
  workspace_id integer PRIMARY KEY,
  remaining integer NOT NULL CHECK (remaining >= 0)
);

CREATE TABLE export_jobs (
  workspace_id integer NOT NULL REFERENCES export_quotas(workspace_id),
  request_key text NOT NULL CHECK (char_length(request_key) BETWEEN 1 AND 80),
  cost integer NOT NULL CHECK (cost BETWEEN 1 AND 1000),
  query_text text NOT NULL,
  PRIMARY KEY (workspace_id, request_key)
);
```

这里 `(workspace_id, request_key)` 同时标识导出任务和已接受的请求，不再另建去重表。它只表达“数据库接受了这次任务”，不表达“导出文件已经完成”。

#### 事务算法：分支是必需部分

以下是应用控制流程，不是一份可以把所有行直接连发的 SQL 脚本。`$1...$4` 是参数化查询占位符，依次代表工作区、请求键、可信端确定的费用、规范化搜索条件。

**第一步：争取创建唯一任务。**

```sql
BEGIN;

INSERT INTO export_jobs (workspace_id, request_key, cost, query_text)
VALUES ($1, $2, $3, $4)
ON CONFLICT (workspace_id, request_key) DO NOTHING
RETURNING workspace_id, request_key;
```

- 返回 **1 行**：本次确实插入了新任务，继续扣额度。
- 返回 **0 行**：已有相同键，**不要继续扣额度**。使用下一条独立查询读取已有记录：

```sql
SELECT cost, query_text
FROM export_jobs
WHERE workspace_id = $1 AND request_key = $2;
```

比较已有记录的费用和规范化条件：完全相同则结束只读分支并返回已有任务标识；不同则回滚并返回“请求键与已有内容冲突”。意外读不到记录时不要猜测成功，应回滚并按明确策略重试或报冲突。本例不删除记录的假设使该分支更容易推理。

为什么强调“下一条独立查询”？在 `Read Committed` 下，`ON CONFLICT DO NOTHING` 可能因另一事务的冲突而不插入，但那条冲突记录不一定对本条语句的初始快照可见。下一条语句会取新快照。把插入和回查随意合成同一语句的 CTE，不一定保留上述可见性。

**第二步：只有新插入成功者才做条件扣减。**

```sql
UPDATE export_quotas
SET remaining = remaining - $3
WHERE workspace_id = $1
  AND remaining >= $3
  AND $3 BETWEEN 1 AND 1000
RETURNING remaining;
```

- 返回 **1 行**：额度足够，提交事务，返回刚创建的任务标识。
- 返回 **0 行**：额度不足或目标不满足条件，`ROLLBACK`；第一步插入的任务也被撤销。
- 任意语句报错：回滚，不把“插入过任务”报告为成功。

此处的重要机制是：检查 `remaining >= cost` 和扣减位于同一条 `UPDATE`。当另一个事务正在更新同一额度行时，后来的更新会等待；在 `Read Committed` 下，前一个提交后，条件会针对更新后的行版本重新检查，不是继续使用网页早先看见的 10。

#### 并发推演一：不同请求争用同一份额度

初始工作区 8 的额度为 10。请求甲键 `export-A`、请求乙键 `export-B`，都需要 7。

| 步骤 | 请求甲 | 请求乙 | 已提交状态 |
|---|---|---|---|
| 1 | 插入自己的任务记录 | 插入自己的任务记录 | 两条记录都未提交 |
| 2 | 更新额度为 3，持有行锁 | 条件扣减等待甲 | 外部仍按各自快照读取已提交值 |
| 3 | 提交 | 被唤醒，重新判断 `3 >= 7`，不成立 | 甲的任务与额度 3 一起生效 |
| 4 | | 更新返回 0 行，回滚自己的任务 | 只有一个任务，额度 3 |

“谁先获得锁”不固定，因此不能保证一定甲赢，但应保证最多一个成功。若第一个事务回滚，等待者可基于恢复后的额度继续。

#### 并发推演二：同一请求重复到达

甲、乙都使用 `export-A`，输入完全相同：

1. 唯一键让其中一个请求先插入；另一个可能等待其事务结果。
2. 若先行事务成功提交，后来者不插入，读取已有任务并返回同一标识，不扣第二次。
3. 若先行事务回滚，后来者可插入并按正常新请求流程执行。

如果客户端在 `COMMIT` 附近断网，**没有收到成功响应不等于数据库没有提交**。重连后用同一请求键查询或重试，而不是生成新键重新扣减。客户端按钮置灰只能减少误点，挡不住网络重试、多窗口和多个服务实例。

#### 反例和边界

- **每次重试生成新键**：对数据库来说是新任务，幂等保护自然失效。
- **只建唯一键，但冲突后仍扣额度**：任务没有重复，额度仍可能重复扣，说明唯一约束不是整个流程的替代品。
- **先扣额度提交，再插任务**：第二步失败会留下已扣额度，破坏原子性。
- **只靠 `CHECK (remaining >= 0)`**：可能挡住负数，却挡不住把同一个旧值 3 写回两次以及创建两个任务的逻辑错误。
- **改用 Serializable 就删除请求键**：重复请求串行执行两次也可能合法，隔离级别不等于幂等。
- **在事务里生成文件或调用外部导出服务**：数据库回滚不会撤销外部效果。可让已提交任务成为后续工作来源，但后台执行仍需自己的去重和完成状态协议；本例没有实现后台执行。
- **余额不足后再次尝试**：本例回滚掉任务记录，因此并不永久记忆失败；之后额度增加，同一键可以成功。这是明确的业务语义，不是“所有请求永远只返回第一次结果”。
- **清理旧任务记录**：会缩短去重保证的时间范围；若要长期幂等，需要另外保存合适的请求凭据。不能删了记录还声称永久防重。

---

## C｜把两篇阅读接起来：一条按钮操作的完整因果链

```text
用户在 renderer 点击“导出”
→ preload 的固定业务方法发起 IPC
→ main 核实窗口/frame/origin、参数、当前用户权限
→ 可信服务计算费用，规范化搜索条件
→ 同一连接 BEGIN
→ 唯一请求键决定新请求还是已有请求
→ 条件扣额度，并检查影响行数
→ COMMIT 成功
→ UI 显示“任务已接受”，而不是“文件已完成”
```

如果是集中式多用户系统，业务授权和事务应由可信服务端执行，不能把共享数据库凭据塞进桌面客户端就视为安全。本地 main 是桌面权限边界，不是对抗本机用户时的远程服务安全边界。

这条链的每个位置都可能失败：合法窗口传来过长参数、额度不够、唯一键冲突、等待锁超时、提交成功但响应丢失。正确 UI 要区分“输入错误”“权限不足”“未接受”“状态待确认”“任务已接受”。不要把所有异常统一显示成“失败，请重新创建一个请求”，因为最后一种做法可能制造重复业务效果。

---

## 面试迁移：从名词回答到机制回答

### 1. 为什么 `nodeIntegration: false` 还不够？

答题顺序：先说它只去掉网页直接使用 Node.js 的入口；再说上下文隔离保护 preload 的 JS 世界、沙箱限制进程系统能力；最后指出 IPC 仍是主动开放的权限入口，需要来源、输入、业务授权三层检查。举例：`readFile(anyPath)` 即使通过桥暴露，也仍然过宽。

### 2. preload 到底是什么？为什么不用它承载所有业务？

它是渲染进程里提前执行的脚本，不是独立主进程。在沙箱下只具有限定能力，适合少量接口适配。把业务和系统能力都塞进去，会扩大接口和维护负担，也可能依赖其不具备的 Node 能力。将特权操作留在适当可信端，但也不能把任意复杂工作同步塞进 main。

### 3. IPC 已校验域名，为什么还检查 sender 和参数？

origin 回答来源，具体 `webContents` 和 frame 回答是哪一个调用位置，参数校验回答请求是否有效，业务授权回答能访问哪些资源。不同问题没有包含关系。同一可信 origin 内的错误脚本仍可能调用合法接口，所以要限制接口能力和数据范围。

### 4. 为什么“转账用了事务”不能直接证明没有并发超支？

先说明原子性只保证一组步骤整体提交；再构造两个事务同时读旧余额的时序；然后根据数据模型选择条件更新、行锁或 Serializable，并检查影响行数、约束和重试。最后补上幂等和外部系统边界，而不是宣称一条 SQL 已构成生产资金系统。

### 5. 乐观重试、显式锁、Serializable 怎么选？

先给不变量，再给最简单能保护它的机制。单行余额适合条件更新；长读改写流程可考虑行锁；跨行读写不变量可能适合 Serializable 或明确的锁定协议。比较锁等待、死锁、序列化重试、实现复杂度；无论选哪个，事务应短，重试要有界，所有写路径要遵守规则。

### 6. 保存点能不能解决“发送邮件成功、数据库失败”？

不能。保存点撤销的是事务内可回滚的数据库变更，不会撤回邮件。应重新划分业务完成单位，例如先提交一条待发送记录再异步处理，并为发送端设计去重、失败处理和状态确认。这里是设计方向，不是宣称普通事务实现了跨系统原子提交。

---

## 自测：先判断，再看答案

1. 页面调用桥接口时，主进程发现 `senderFrame === null`。应该因为“可能是正常页面关闭”而继续执行吗？
2. `contextIsolation: true` 是否表示 preload 已经独立成一个进程？
3. 两次 `SELECT` 在同一 `Read Committed` 事务中读到不同状态，一定是数据库故障吗？
4. `ROLLBACK TO SAVEPOINT s` 后又执行外层 `ROLLBACK`，保存点之前的数据能保留吗？
5. 条件扣减返回 0 行，但没有抛出异常，可以提交刚插入的导出任务吗？
6. 相同请求键第一次查询词为“SQL”，第二次为“CSS”，直接返回第一次的任务算正确幂等吗？
7. 请求发出后网络断开，客户端该换新键重试吗？
8. `CHECK (remaining >= 0)` 能禁止 `NULL` 吗？

### 答案与理由

1. 不应继续。无法确认来源就不能授权该敏感动作；合法页面关闭也不意味着应继续执行未核实的请求。
2. 不是。它隔离 JavaScript 上下文；preload 仍在对应渲染进程里。
3. 不一定。默认隔离级别按语句建立可见性，期间其他事务可能提交。
4. 不能。保存点没有局部提交能力，外层回滚仍撤销整个事务。
5. 不能。本例的不变量要求任务与成功扣减一起存在，0 行要进入失败回滚分支。
6. 不正确。相同键配不同业务内容应明确冲突，否则隐藏调用错误。
7. 不应自动换键。提交结果可能未知，应以同一键确认或重试，避免第二份业务效果。
8. 不能。还需 `NOT NULL`，因为 `CHECK` 的未知值并不构成违反。

### 建议自行验证的练习，而非已完成测试

- 在测试 Electron 应用中，分别让指定窗口、非指定窗口、子 frame 发送请求，确认拒绝路径没有调用业务服务。
- 在两个独立 PostgreSQL 会话中按 B5 的交错步骤执行，观察锁等待、最终额度和任务数量。
- 在提交前故意触发约束错误，确认任务与额度同时回滚；再模拟客户端拿不到提交响应，确认同键重试只返回已有任务。
- 用相同键但不同输入验证冲突分支；用两个不同键验证额度竞争。

这些练习需要专门测试环境。本章只给步骤和预期，不把纸面推演记作通过。

---

## 推荐阅读顺序与来源边界

### 第一轮：建立两棵树

1. [Electron Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model)：先定位 main、renderer 和 preload；本次读取页面正文，未跟进其中全部链接。
2. [Electron Security](https://www.electronjs.org/docs/latest/tutorial/security)：**指定来源一**；分两次读取正文至清单末尾，将建议映射到权限边界，不机械复制示例。
3. [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)：**指定来源二**；读取正文，先理解事务块和保存点，原文的简化例子不代表完整业务实现。

### 第二轮：补齐易混机制

4. [Electron Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation)：读取正文；重点是两个 JS 世界与窄桥接口。
5. [Electron Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)：读取正文；重点是 OS 边界、受限 preload 和配置相互影响。
6. [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)：分段读至页末；重点是 Read Committed 的更新重检、Repeatable Read 与 Serializable 的差异和重试。
7. [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)：分段读至页末；本章重点使用 CHECK、NOT NULL、主键和外键，不展开排斥约束。
8. [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)：本次读取前 20,000 字符，覆盖行锁和死锁章节，后面的 advisory locks 部分未完整读取。
9. [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html)：本次读取前 16,000 字符，覆盖 RETURNING 与 ON CONFLICT 的相关说明；未完整读取其余参数和例子。

读取日期：2026-12-06。`latest` / `current` 页面会变化；本次 PostgreSQL 页面自标 PostgreSQL 19，Electron 安全页的版本化仓库链接出现 v45.6.1。这只是本次页面观测，**不是独立核验的发行状态，也不是示例的实测运行版本**。实际实现应选择与项目锁定版本对应的文档。本章没有要求使用页面中新出现的 SQL 语法。

**最后记住**：Electron 的“隔离”是限制能力和信任范围；数据库的“隔离”是定义并发数据行为。前者不能替后者防重复扣减，后者也不能替前者证明调用者有权扣减。
