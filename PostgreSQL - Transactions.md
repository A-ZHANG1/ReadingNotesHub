# 3.4. Transactions — PostgreSQL

来源：[PostgreSQL 官方教程：Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)。

事务（transaction）把若干数据库步骤组成一次完整操作：**其他事务不应看见这次操作只做了一半；失败或取消时，也不应留下已经执行的那半段。** 本节的主线是这一保证如何通过 `BEGIN`、`COMMIT`、`ROLLBACK` 和保存点表达，而不是一套完整的业务系统设计。

概念顺序：为什么需要原子性 → 提交与持久化 → 并发可见性 → 显式事务块与隐式事务 → 整体回滚与失败状态 → 保存点中的局部撤销。最后单独补充隔离级别、约束和幂等性，避免把它们混同于本节承诺。

下面用原创的植物园苗盘分配数据说明，SQL 按章节顺序执行；两连接示例会标明执行方。结果是按 PostgreSQL 语义推导的预期值，未连接数据库实跑。

## 1. 原子性：多条语句表达一个不可拆开的事实

假设植物园有两个展区，表中记录各区当前持有的苗盘数量。从东区移出三盘并交给西区，是一个动作，却需要修改两行。

先在空的演示数据库中准备普通表。这里不使用临时表，因为后面的另一个连接也需要看到它：

```sql
CREATE TABLE garden_trays (
    zone text PRIMARY KEY,
    tray_count integer NOT NULL CHECK (tray_count >= 0)
);

INSERT INTO garden_trays (zone, tray_count)
VALUES ('east', 12), ('west', 5), ('north', 2);

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

初始结果：

| zone | tray_count |
|---|---:|
| east | 12 |
| north | 2 |
| west | 5 |

如果先单独提交“东区减少三盘”，再执行“西区增加三盘”，两条语句之间发生故障，就会留下总数减少的状态。数据库并不知道这两条独立提交的语句原本是一个整体。

事务块（transaction block）明确给出这个整体：

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count - 3
WHERE zone = 'east';

UPDATE garden_trays
SET tray_count = tray_count + 3
WHERE zone = 'west';

COMMIT;

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

预期 east 为 9、north 为 2、west 为 8，总数仍为 19。

原子性（atomicity）不是说数据库在同一个 CPU 指令里改完全部数据，而是说这组修改具有统一的提交或撤销结果。执行过程中确实存在先后步骤；事务约束的是这些步骤最终怎样生效、对其他事务怎样可见。

这里假定被更新的区域已经存在。SQL 语句成功并不意味着一定匹配到行：区域名写错可能得到 `UPDATE 0` 而不是错误。事务只负责一起提交执行结果，不会替应用判断“实际移动了三盘”是否成立。

## 2. 持久化：成功答复不只表示内存里算完

原文紧接着强调持久性（durability）：数据库确认事务完成后，结果应能够在随后发生的崩溃中保留。

其关键机制是，在报告事务完成前，把恢复这些更新所需的日志记录写入持久存储。不能理解成“每个被修改的数据页都必须在 `COMMIT` 返回前改写到最终位置”；日志使数据库有恢复已提交结果的依据。

苗盘从东区转到西区后，应用收到提交成功，下一次启动不应又显示旧分配。与之相反，事务尚未成功提交就中断，不能拿本连接曾经查询到的中间值当作已经保存的结果。

这是教程说明的正常持久化保证，不是在讨论关闭持久化相关配置或底层存储失信后的保证。也不要把“客户端没有收到回复”直接等同于“数据库必定没提交”，后者是通信结果不确定的问题，和原子性不是一回事。

## 3. 可见性：自己能看到过程，别人不应看到半成品

事务的全有或全无，不只针对最终数据，还针对其他并发事务的观察。

在刚才的已提交状态 `east=9, north=2, west=8` 上，再移动一盘。使用两个独立数据库连接 A、B；B 使用默认的 Read Committed，并逐次执行普通查询，不开启长期持有旧快照的事务。

### 第一步：A 开始修改，但不提交

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count - 1
WHERE zone = 'east';

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

A 自己看到 `east=8, north=2, west=8`。总数暂时是 18，这是事务内部的工作状态，并不要求每一步都已经表达完整业务结果。

### 第二步：B 在此时查询

```sql
SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

B 仍看到上一次已提交的 `east=9, north=2, west=8`，不是 A 正在构造的中间状态。

### 第三步：A 完成另一半并提交

```sql
UPDATE garden_trays
SET tray_count = tray_count + 1
WHERE zone = 'west';

COMMIT;
```

### 第四步：B 再发起一次查询

```sql
SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

此时预期 `east=8, north=2, west=9`。

关键区别是：B 不能读到“东区已减少、西区还没增加”的未提交状态。**这不等于 B 在任何隔离级别下都立刻刷新已有快照。** 本例特意使用提交后的新查询；具体什么时候取得新快照属于隔离级别的细化规则。

教程中的“transaction block”指一组事务语句，不是说 `BEGIN` 就把整张表锁住、阻塞全部读者。上面的普通读取，与另一个事务争用同一行的更新，是不同问题。

## 4. `ROLLBACK`：取消整个尚未提交的操作

现在已提交状态为 `east=8, north=2, west=9`。假设打算给北区加两盘，修改后又发现安排不应执行：

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count - 2
WHERE zone = 'east';

UPDATE garden_trays
SET tray_count = tray_count + 2
WHERE zone = 'north';

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;

ROLLBACK;

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;
```

第一个查询在本事务内看到 `east=6, north=4, west=9`；第二个查询恢复到 `east=8, north=2, west=9`。不是只撤回最后一条 `UPDATE`，而是撤回这个事务块内的全部修改。

`ROLLBACK` 的对象是还没提交的事务。已经提交的迁移不能靠下一条 `ROLLBACK` 撤销；若想改回去，那是一个新的数据库操作，也要重新判断当前数据是否仍符合原先假设。

## 5. 没有写 `BEGIN`，也不是没有事务

PostgreSQL 把每条 SQL 语句都放在事务中执行。如果没有显式开启事务块，在通常的自动提交模式下，一条独立语句成功后就隐式提交。

因此：

- 一条 `UPDATE` 修改了多行，不等于每一行独立提交。
- 依次发送两条独立 `UPDATE`，不等于它们自动组成同一个业务事务。
- 给两条语句加上 `BEGIN` / `COMMIT`，才明确要求这一组一起生效。

原文提醒，有些客户端库会自动发出事务控制命令。应用代码表面上没有 `BEGIN`，仍可能已经位于事务块里；反过来，两个看起来相邻的数据库调用，也不一定处在同一个事务中。实际边界要结合驱动和连接的行为判断。

### 出错后的事务不是“跳过坏语句继续”

在现有状态上，第一条更新合法，第二条故意违反非负约束：

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count + 1
WHERE zone = 'north';

UPDATE garden_trays
SET tray_count = -1
WHERE zone = 'east';

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;

ROLLBACK;
```

第二条 `UPDATE` 预期报约束错误。此后事务进入 aborted state，即失败但尚未结束的状态；后面的普通 `SELECT` 也会被拒绝，而不是显示“忽略错误后的剩余结果”。

`ROLLBACK` 结束失败事务，并撤回先前北区加一的修改。之后重新查询，仍应是 `east=8, north=2, west=9`。

当前教程还明确说明：失败状态下发 `COMMIT` 也会回滚并结束失败事务，不能把前面成功的语句强行提交。正常可继续执行的事务与已失败的事务，收到同一个 `COMMIT` 命令不具有相同结局。

`COMMIT AND CHAIN`、`ROLLBACK AND CHAIN` 会在结束当前事务后立即开始新事务。这只是事务边界的衔接，不会把已撤回的修改带到下一个事务里。

## 6. 保存点：保留前半段，撤回后半段

保存点（savepoint）是在事务内部标记一个可以退回的位置。它不是一次小型提交，而是给尚未提交的工作增加一个局部撤销边界。

现在想从西区拿出两盘，起初记到了东区，随后确认应送去北区。当前起点仍为 `east=8, north=2, west=9`：

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count - 2
WHERE zone = 'west';

SAVEPOINT choose_destination;

UPDATE garden_trays
SET tray_count = tray_count + 2
WHERE zone = 'east';

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;

ROLLBACK TO SAVEPOINT choose_destination;

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;

UPDATE garden_trays
SET tray_count = tray_count + 2
WHERE zone = 'north';

RELEASE SAVEPOINT choose_destination;
COMMIT;
```

按执行位置观察：

| 位置 | east | north | west | 含义 |
|---|---:|---:|---:|---|
| 事务开始前 | 8 | 2 | 9 | 已提交起点 |
| 西区减二、设置保存点 | 8 | 2 | 7 | 保存点之前的修改 |
| 误加给东区后的查询 | 10 | 2 | 7 | 保存点之后的修改 |
| `ROLLBACK TO` 后的查询 | 8 | 2 | 7 | 仅撤销误加，西区减二保留 |
| 改加北区后提交 | 8 | 4 | 7 | 最终作为一个整体提交 |

其他连接不会观察到东区曾经临时变成 10；被撤销的动作从未作为已提交结果出现。`ROLLBACK TO` 之后总数暂时为 17 也不是问题，因为事务还没结束，后续语句补齐了完整操作。

### 保存点的生命周期

原文包含三个容易混淆的细节：

1. `ROLLBACK TO` 后，目标保存点仍然存在，可以再次回到同一位置。
2. `RELEASE SAVEPOINT` 释放保存点，但不提交修改；外层事务仍可整体回滚。
3. 回到或释放某个保存点，会释放在它之后创建的保存点。因此不能假定后面的命名标记仍然有效。

“保留保存点之前的修改”也只表示它们继续留在当前事务中，不表示这些修改已经对其他连接可见。

### 保存点还能从错误中恢复

现在起点为 `east=8, north=4, west=7`。保留北区一次合法增加，同时放弃后面的错误修改：

```sql
BEGIN;

UPDATE garden_trays
SET tray_count = tray_count + 1
WHERE zone = 'north';

SAVEPOINT optional_change;

UPDATE garden_trays
SET tray_count = -3
WHERE zone = 'west';

ROLLBACK TO SAVEPOINT optional_change;

SELECT zone, tray_count
FROM garden_trays
ORDER BY zone;

RELEASE SAVEPOINT optional_change;
COMMIT;
```

负数更新预期报错，但错误发生前已有保存点，因此可以 `ROLLBACK TO` 撤销保存点之后的工作，让同一个事务恢复可用。后面的查询与最终提交结果都是 `east=8, north=5, west=7`。

如果没有适用的先前保存点，就不能在错误之后补建一个来挽救之前的工作，只能结束失败事务再开始。客户端若遇错立即停止脚本，也需要由调用方明确执行恢复命令，而不是假设文本中的下一行必然自动运行。

## 7. 补充：哪些问题不由本节的事务边界单独回答

以下内容用于划清概念，来自额外官方章节或由前面机制直接推导，不是把 Transactions 教程扩写成完整的并发与业务设计指南。

### 隔离级别决定并发观察的细节

补充来源：[Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)。

- **Read Committed，读已提交**：默认级别。普通查询读取该语句开始时的已提交快照，也能看到本事务此前的修改。相邻两次查询之间若别人提交了，第二次可以看到新数据。
- **Repeatable Read，可重复读**：使用事务内第一条非事务控制语句开始时取得的快照。后续普通查询不因别人提交而换成新快照，但仍能看见自己的修改。PostgreSQL 的这一实现也防止幻读，却并不保证所有结果都等价于串行执行。
- **Serializable，可串行化**：成功提交的事务集合应等价于某种逐个执行顺序；并发依赖可能使事务失败，需要重新执行整个事务，而不只是重试最后一个 SQL。

PostgreSQL 的 Read Uncommitted 实际按 Read Committed 工作。不能用别的数据库对隔离级别的印象替代 PostgreSQL 的具体规则。

前面的可见性例子中，若 B 改用 Repeatable Read，并在 A 提交前已经取得快照，A 提交后 B 再查仍可能看到旧分配。这不违反原子性：B 看到的是完整旧结果，不是半个新结果。

并发更新也可能等待。两个事务都想改 west 那一行时，后到的更新可能等待先到的事务结束。在 Read Committed 下，先到者提交后，后到者还会对更新后的行重新检查 `WHERE` 条件。**看不见未提交数据，不等于写入之间互不影响。**

该补充章节还指出序列的特殊规则：序列计数的推进不随事务回滚。因此，不能把“表中这组修改全有或全无”泛化为“所有编号生成和外部副作用都能回到原样”。

### 约束表达“什么数据合法”，事务表达“哪些修改一起生效”

补充来源：[Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) 的 CHECK、NOT NULL、UNIQUE、PRIMARY KEY 部分。

示例中的三个约束各管一件事：

- `PRIMARY KEY`：区域名唯一且不为空。
- `NOT NULL`：数量不能缺失。
- `CHECK (tray_count >= 0)`：数量不能为负。

`CHECK` 表达式为真或空值时都可满足检查，所以只有非负检查而没有 `NOT NULL`，不能保证数量一定存在。

这些约束没有表达“转出和转入数量必须相等”，也没有保证某条 `UPDATE` 一定找到目标区域。事务与约束应配合使用，不能互相代替。尤其不能拿跨多行总和塞进普通行级 `CHECK`，假定后续其他行变化也会自动重新验证这个总和。

### 幂等性是重试语义，不是 `BEGIN` 的别名

这是由事务边界推导出的应用层区别。幂等（idempotency）是指同一个操作重复提出时，不会重复产生原本只应发生一次的效果。

如果某次“西区增加一盘”已经提交，而客户端因为丢失响应又把同一个事务执行一次，两次提交都可以完全满足原子性，西区仍会多加两盘。事务不会自动识别第二次请求是重试。

可以用稳定的操作标识和唯一约束辅助去重，但它们必须与相应修改一起受控，还要定义重复请求返回什么。仅创建一个唯一字段，并不能自动让所有业务操作具备幂等性。这里不展开外部消息、任务调度或分布式提交，避免偏离原文主题。

## 8. 回到本节最重要的区分

| 命令或机制 | 改变什么 | 不意味着什么 |
|---|---|---|
| `BEGIN` | 开启显式事务块 | 所有读者都被阻塞 |
| `COMMIT` | 正常事务整体生效；失败事务则结束并回滚 | 每条语句的业务判断都正确 |
| `ROLLBACK` | 取消当前事务全部未提交修改 | 撤销以前已提交的事务 |
| `SAVEPOINT` | 建立局部撤销位置 | 保存一次可被别人看见的结果 |
| `ROLLBACK TO` | 撤回保存点后的修改，继续当前事务 | 自动补齐应用需要的剩余步骤 |
| `RELEASE SAVEPOINT` | 释放保存点及之后的保存点 | 提交外层事务 |

事务首先解决的是**一组数据库修改的统一生效和统一撤销**。它让多步操作不必把中间状态当成事实交给其他事务；保存点则让应用能够在同一个尚未提交的整体里，重新选择后半段的执行路径。

## 来源与范围

- 主文：[3.4. Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)，覆盖原子性、持久化、可见性、事务块、回滚、失败状态、保存点及客户端自动事务提示。
- 补充：[13.2. Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)。
- 补充节选：[5.5. Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)，本文只采用前四类约束相关说明。

`current` 会随官方版本更新。本次页面标识为 PostgreSQL 19；本文不是完整并发控制手册，也未把某个客户端的自动提交设置当作 PostgreSQL 对所有客户端的统一行为。
