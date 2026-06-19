# RunLoop 流程详解

这份文档专门分析 `packages/opencode/src/session/prompt.ts` 中的 `runLoop(...)`，它是整个会话回复主循环的核心调度器。

如果说 `prompt(...)` 负责把用户输入落成一条正式的 user message，那么 `runLoop(...)` 就负责：

- 从 session 历史恢复当前上下文
- 判断本轮是不是已经可以退出
- 处理 subtask / compaction 等特殊任务
- 解析 agent / model / tools / system prompt
- 创建 assistant message 外壳
- 调用 `SessionProcessor` 驱动一次 LLM 流式执行
- 根据 step 结果决定继续、压缩，还是停止

和 `Chat-hi-flow.md` 相比，这篇文档不再只是讲“一次简单问候是怎么跑通的”，而是把 **runLoop 作为一个持续迭代的状态机** 来拆开分析。

---

## 1. 入口关系：`prompt -> loop -> runLoop`

`runLoop(...)` 并不是用户输入的第一站。

实际入口链路是：

1. `SessionPrompt.prompt(input)`
2. `createUserMessage(input)` 把用户输入持久化
3. `sessions.touch(sessionID)` 更新 session 时间
4. `loop({ sessionID })`
5. `state.ensureRunning(..., runLoop(sessionID))`
6. 真正进入 `runLoop(sessionID)`

关键位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1105'>SessionPrompt.prompt</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1123'>loop({ sessionID })</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1404'>SessionPrompt.loop</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1134'>SessionPrompt.run / runLoop</a>

这里有一个非常重要的设计点：

> `runLoop` 从来不直接处理“输入框里的文本”，它处理的是 **已经被持久化进 session 的消息历史**。

也就是说，它是 **session-first** 的循环，而不是 request-first 的即时响应函数。

---

## 2. 总体时序图

下面这张图专门聚焦 `runLoop(...)` 的内部主路径。为了更清楚地看出循环语义，图里把“单次 step 执行”放在 loop 框里表达。

```mermaid
sequenceDiagram
    autonumber
    participant Prompt as SessionPrompt.prompt
    participant Run as SessionPrompt.runLoop
    participant Msg as MessageV2
    participant Sess as Session.Service
    participant Agent as Agent.Service
    participant Comp as Compaction
    participant Rem as SessionReminders
    participant Proc as SessionProcessor
    participant Tools as SessionTools
    participant LLM as LLM.stream

    Prompt->>Sess: createUserMessage 后 touch(sessionID)
    Prompt->>Run: 调用 loop(sessionID)

    Note over Run: while (true) 主循环

    Run->>Sess: status.set(busy)
    Run->>Msg: filterCompactedEffect(sessionID)
    Msg-->>Run: msgs
    Run->>Msg: latest(msgs)
    Msg-->>Run: lastUser / lastAssistant / lastFinished / tasks

    alt assistant 已完成 且 无待处理 tool calls
        Run-->>Prompt: break，准备返回最终 assistant
    else 继续执行当前 step
        Run->>Sess: getModel(lastUser.model...)

        alt task.type === subtask
            Run->>Comp: handleSubtask(...)
            Comp-->>Run: 完成后 continue
        else task.type === compaction
            Run->>Comp: compaction.process(...)
            Comp-->>Run: stop 或 continue
        else 普通 assistant step
            alt 上一轮 tokens 已 overflow
                Run->>Comp: compaction.create(...)
                Comp-->>Run: 下一轮消费 compaction task
            else 正常继续
                Run->>Agent: agents.get(lastUser.agent)
                Agent-->>Run: agent
                Run->>Rem: SessionReminders.apply(...)
                Rem-->>Run: msgs'
                Run->>Sess: updateMessage(assistant shell)
                Run->>Proc: processor.create(...)
                Proc-->>Run: handle
                Run->>Tools: SessionTools.resolve(...)
                Tools-->>Run: tools
                Run->>Msg: toModelMessagesEffect(msgs', model)
                Msg-->>Run: modelMsgs
                Run->>Proc: handle.process(system/messages/tools/model)
                Proc->>LLM: llm.stream(streamInput)
                LLM-->>Proc: step/text/reasoning/tool events
                Proc-->>Run: stop / compact / continue

                alt structured output 成功
                    Run->>Sess: updateMessage(handle.message)
                    Run-->>Prompt: break
                else result === stop
                    Run-->>Prompt: break
                else result === compact
                    Run->>Comp: compaction.create(...)
                    Comp-->>Run: continue
                else result === continue
                    Note over Run: 回到 while 顶部，重读消息历史
                end
            end
        end
    end

    Run->>Comp: prune(sessionID)
    Run->>Sess: lastAssistant(sessionID)
    Run-->>Prompt: 返回最终 assistant message
```

---

## 3. `runLoop` 的本质：一个 session 驱动的状态机

`runLoop(...)` 的函数体不大，但语义非常密：

- 外层是一个 `while (true)`
- 每次循环代表一次“assistant step 调度机会”
- 每轮都重新从 session 历史推导当前状态
- 结果不是简单的 success/failure，而是：
  - 退出
  - 继续
  - 先插入 compaction 再继续
  - 先处理 subtask 再继续

换句话说：

> `runLoop` 不是“调用模型一次”的函数，而是“把 session 推进到一个稳定状态”的函数。

所谓稳定状态，通常指：

- assistant 已经正常完成
- 没有待回送模型的 tool calls
- 没有待处理的 subtask / compaction task
- 本轮没有被 overflow、权限阻断、异常等条件要求继续内循环

---

## 4. 初始化阶段：上下文、structured、step、session

在真正进入 `while (true)` 之前，`runLoop(...)` 先做四件事：

```ts
const ctx = yield* InstanceState.context
let structured: unknown
let step = 0
const session = yield* sessions.get(sessionID).pipe(Effect.orDie)
```

关键位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1136'>InstanceState.context</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1137'>structured</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1138'>step</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1139'>sessions.get(sessionID)</a>

### 4.1 `ctx`

`ctx` 来自 `InstanceState.context`，后面构造 assistant message 时会用到：

- `ctx.directory`
- `ctx.worktree`

这说明 assistant message 会记录执行时的路径上下文，不只是对话内容。

### 4.2 `structured`

这是 runLoop 级别的临时变量，用来承接 structured output tool 成功后的结果。它不是 processor 内部状态，而是 **loop 级控制变量**。

也就是说：

- LLM / tools 负责产生 structured output
- processor 负责写消息与 parts
- `runLoop` 最终决定 structured output 成功后是否提前 break

### 4.3 `step`

`step` 是 runLoop 内部迭代计数器，不等于 message 数量，也不等于 tool call 次数。

它更像：

- 当前 assistant 主循环已经跑到第几轮
- 是否首轮（触发 title/summarize 等后台任务）
- 是否达到 agent 的 `maxSteps`

### 4.4 `session`

这里拿到的是整个 session 对象。注意它只在 loop 开头取一次，而不是每轮重取。这意味着：

- 某些信息被视为本次运行期间稳定上下文
- 真正会动态变化的，还是通过消息流 `msgs`、tasks、status 来体现

---

## 5. 每轮循环开头：先把 session 置为 busy

每轮 `while (true)` 的起点是：

```ts
yield* status.set(sessionID, { type: "busy" })
yield* Effect.logInfo("loop", { "session.id": sessionID, step })
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1142'>status.set busy</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1143'>loop log</a>

这说明 `busy` 不是只在整次会话开始时设置一次，而是 **每个 step 都重新确认运行中状态**。

设计含义是：

- loop 可以经历多轮 continue
- 中间可能发生 retry / compact / error / stop
- 所以状态管理必须以“当前 step 是否正在推进”为准，而不是一次性布尔值

---

## 6. 先读消息历史，而不是依赖内存缓存推断

每轮都会重新读取：

```ts
let msgs = yield* MessageV2.filterCompactedEffect(sessionID)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1145'>MessageV2.filterCompactedEffect</a>

这一点非常关键。

它说明 `runLoop` 的推进依据不是某个局部变量里缓存的 conversation state，而是 **从持久化后的 session message stream 重新归纳当前状态**。

### 为什么要这样做？

因为在这个系统里，会有很多东西异步改写消息流：

- 用户新输入被持久化
- processor 持续写 assistant parts
- tool result 被写回
- compaction 可能插入压缩消息
- subtask 可能生成新的用户/系统性消息
- 插件可能变换消息内容

所以最可靠的 source of truth 是消息流本身。

### `filterCompactedEffect(...)` 的含义

它不是简单 `messages(sessionID)`，而是先过滤 compacted 视图。这表示 runLoop 消费的是 **逻辑上的当前有效历史**，而不是原始无限增长日志。

---

## 7. 用 `MessageV2.latest(msgs)` 提炼本轮控制点

接着会立即做：

```ts
const { user: lastUser, assistant: lastAssistant, finished: lastFinished, tasks } = MessageV2.latest(msgs)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1149'>MessageV2.latest(msgs)</a>

这是 runLoop 的第一层“状态归约”。

从整条消息流里，runLoop 最关心四个锚点：

- `lastUser`: 最近的用户驱动输入
- `lastAssistant`: 最近一条 assistant message
- `lastFinished`: 最近一条已经完成的 assistant step
- `tasks`: 从消息/parts 中解析出的待处理任务

可以把它理解为：

> `runLoop` 并不逐条线性重放所有历史，而是先把历史压缩成“当前调度决策所需的最小状态集合”。

### 7.1 `lastUser` 是绝对前提

代码里立刻断言：

```ts
if (!lastUser) throw new Error("No user message found in stream. This should never happen.")
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1151'>lastUser invariant</a>

这非常能说明系统设计：

- assistant loop 必须挂靠某个 user message
- 没有 user，就不存在合法的一轮 reply cycle
- 即使是 tool 回送、summary、subtask，本质上仍然挂在某个 user 驱动链路上

---

## 8. 为什么要额外检查 `hasToolCalls`

代码接着做了一段很关键的分支：

```ts
const lastAssistantMsg = msgs.findLast(...)
const hasToolCalls = lastAssistantMsg?.parts.some(
  (part) => part.type === "tool" && !part.metadata?.providerExecuted && !isOrphanedInterruptedTool(part),
) ?? false
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1153'>lastAssistantMsg</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1159'>hasToolCalls</a>

### 这里在防什么问题？

有些 provider 可能在 assistant message 含有 tool calls 的情况下，finish reason 仍然给出类似 `stop`。如果只看 `finish === stop`，系统会误以为已经结束。

但实际上：

- assistant 已经提出 tool call
- tool 还没执行完或结果还没送回模型
- loop 绝对不能退出

因此 runLoop 这里不是只检查 `finish`，而是把“还有没有待消费 tool call parts”也纳入退出条件。

### 为什么要排除 `providerExecuted` 和 orphaned interrupted tool

- `providerExecuted`: 有些 provider/runtime 已经代执行了工具，这种就不需要 opencode 再走一次回送闭环
- `isOrphanedInterruptedTool(...)`: 清理阶段标记的中断孤儿工具，不应再阻止 loop 收尾

这一段代码体现的是：

> runLoop 的退出条件不是“provider 说结束了”，而是“系统级观察下，这轮交互闭环真的结束了”。

---

## 9. 退出条件：什么时候直接 break

真正的退出判断是：

```ts
if (
  lastAssistant?.finish &&
  !["tool-calls"].includes(lastAssistant.finish) &&
  !hasToolCalls &&
  lastUser.id < lastAssistant.id
) {
  ...
  break
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1164'>loop exit condition</a>

这四个条件缺一不可：

### 9.1 `lastAssistant?.finish`

最近 assistant 必须已经有 finish reason。没 finish，就说明本轮仍在生成中或异常中间态。

### 9.2 `finish !== "tool-calls"`

如果 finish reason 本身就是 `tool-calls`，那就代表下一步本来就该继续。

### 9.3 `!hasToolCalls`

即使 provider 没给 `tool-calls`，只要 parts 里仍有待处理工具，也不能停。

### 9.4 `lastUser.id < lastAssistant.id`

这确保最近 assistant 确实是对最近 user 的后继回复，而不是旧消息。

也就是说，loop 不会因为历史里曾经有一条已完成 assistant 就错误退出。

### 9.5 orphaned interrupted tool 的警告日志

在 break 前，它还会额外查找 orphaned interrupted tool 并打 warning log。

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1170'>orphaned interrupted tool check</a>

这不是阻止退出，而是帮助诊断：

- loop 虽然可安全退出
- 但历史里存在一次被中断、被清理掉的工具调用痕迹

---

## 10. `step++`：每次真正进入执行分支才递增

如果没有提前 break，接着就是：

```ts
step++
if (step === 1) yield* title(...).pipe(...forkIn(scope))
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1185'>step increment</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1186'>title generation</a>

### 为什么 title 只在第一步生成？

因为标题通常代表“这一轮用户发起的任务主题”，不应该每次内部 continue 都重新生成。

所以这里可以看出 step 的真实含义：

- 不是 provider chunk 序号
- 不是 processor 内部 event 序号
- 而是 runLoop 的第几次主循环推进

---

## 11. 模型解析发生在 task 分流之前

接下来：

```ts
const model = yield* getModel(lastUser.model.providerID, lastUser.model.modelID, sessionID)
const task = tasks.pop()
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1194'>getModel</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1195'>tasks.pop()</a>

注意这里的顺序：

- 先解析 model
- 再取 task

这意味着即便是 subtask / compaction 分支，也可能需要模型信息作为统一上下文的一部分。尤其 subtask 通常仍可能是一次 agent/model 驱动行为。

### 为什么 `tasks.pop()` 值得注意

这里表现出 `tasks` 更像一个待处理栈，而不是 FIFO 队列。

这说明最新发现的任务，往往优先被处理。它有利于：

- 就近处理刚产生的 compaction/subtask
- 让 loop 对最新执行结果快速收敛

---

## 12. 分支一：`subtask`

```ts
if (task?.type === "subtask") {
  yield* handleSubtask({ task, model, lastUser, sessionID, session, msgs })
  continue
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1197'>subtask branch</a>

### 这说明什么？

一旦历史里存在待处理 subtask，runLoop 当前轮不会直接进入普通 assistant 文本回复，而是优先处理 subtask。

这里的优先级表达很明确：

1. subtask
2. compaction
3. overflow-triggered compaction creation
4. 普通 assistant step

### 语义上怎么理解 subtask？

可以把它理解为：

- 主 assistant step 生成了一个待继续执行的任务
- 这个任务已经被编码进消息流/parts
- runLoop 下一轮读取历史时识别出它
- 然后先执行该任务，再回到主循环

也就是说，task 并不是额外隐藏状态，而是 **被消息历史显式驱动的调度指令**。

---

## 13. 分支二：`compaction`

```ts
if (task?.type === "compaction") {
  const result = yield* compaction.process(...)
  if (result === "stop") break
  continue
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1202'>compaction branch</a>

### 为什么 compaction 是 loop 内一等公民？

因为上下文压缩不是请求前的外围优化，而是 session runtime 内部的标准步骤。

在这个系统中，压缩和回答不是两条完全独立的流水线，而是同一个 runLoop 状态机中的两个状态。

### `stop` vs `continue`

`compaction.process(...)` 可以返回：

- `stop`: 压缩后当前 loop 可以收尾
- 否则继续：压缩完成后重新读取历史、重新调度下一步

这意味着 compaction 自身也会改写消息历史，因此必须回到 while 顶部重新归约状态，而不是在当前上下文上“就地继续”。

---

## 14. 普通 step 之前的溢出检查

在没有显式 task 时，runLoop 还会做一次 overflow 判定：

```ts
if (
  lastFinished &&
  lastFinished.summary !== true &&
  (yield* compaction.isOverflow({ tokens: lastFinished.tokens, model }))
) {
  yield* compaction.create({ sessionID, agent: lastUser.agent, model: lastUser.model, auto: true })
  continue
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1214'>overflow pre-check</a>

### 为什么看 `lastFinished`

这里不是根据当前 user message 长度判定，而是根据上一次完成 step 的 token usage 判定。

这说明 overflow 管理是围绕“最近完整一步执行后的上下文体积”展开的。

### 为什么排除 `summary === true`

summary 本身是压缩/摘要内部产物，不能再被当成普通 assistant step 来触发下一次压缩，否则会形成错误的自递归 compaction。

### 设计意义

这一步把压缩触发时机放在 **下一轮普通执行之前**。也就是：

- 先观察上一轮有没有把上下文撑爆
- 如果爆了，不要硬着头皮继续调模型
- 先创建 compaction task
- 下一轮再由 task 分支消费它

这是一种很稳的两阶段设计：

1. 发现 overflow
2. 创建压缩任务
3. 回到 loop 顶部重读历史并执行该任务

而不是在当前执行栈里直接混入 compaction 副作用。

---

## 15. 解析 agent：为什么 runLoop 到这里才取 agent

```ts
const agent = yield* agents.get(lastUser.agent)
if (!agent) { ...throw error }
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1223'>agents.get(lastUser.agent)</a>

这里不是在 `prompt(...)` 时固定 agent，然后整个 runLoop 都盲信那个对象，而是根据 `lastUser.agent` 重新解析。

这意味着：

- 当前轮真正回答身份取决于最近 user message 记录的 agent
- 历史消息本身就携带 agent 选择结果
- runLoop 是按消息驱动，而不是按瞬时 UI 状态驱动

### agent 不存在时为什么直接抛错

因为这是不可恢复的配置错误：

- 历史 user message 指向了一个 agent
- 当前运行时却无法解析它
- 这时继续 loop 会导致整个 session 语义不一致

因此系统会：

1. 列出可用 agents 作为 hint
2. 发布 `Session.Event.Error`
3. 抛出异常终止本轮

---

## 16. `maxSteps` 与 `isLastStep`

```ts
const maxSteps = agent.steps ?? Infinity
const isLastStep = step >= maxSteps
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1231'>maxSteps</a>

这说明 agent 可以配置一个最大内循环步数。

### 这不是简单的 retry limit

它限制的是 assistant 在同一轮 runLoop 中继续推进的次数，比如：

- 连续工具调用再回模型
- 模型多轮内部计划执行
- 复杂任务的多步推理/执行

当达到最后一步时，后面会往 messages 里额外塞一个 `MAX_STEPS` assistant message，提醒模型必须收束。

这是一种“软着陆”式终止，不是粗暴中断 provider。

---

## 17. `SessionReminders.apply(...)`：loop 中的上下文修饰器

```ts
msgs = yield* SessionReminders.apply({ messages: msgs, agent, session })
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1233'>SessionReminders.apply</a>

这一步非常重要，但容易被忽略。

它说明 runLoop 在把历史送进模型前，还有一层“提醒系统”对消息进行增强。

也就是说，进入模型的上下文并不是原始 `msgs`，而是：

1. 过滤 compacted 后的逻辑历史
2. 再经过 reminders 注入
3. 才进入 model message 转换

### 为什么这层应该放在 runLoop，而不是 prompt 时一次性写死？

因为 reminders 依赖当前：

- agent
- session
- 当前运行状态

它们是 **执行期上下文增强**，不是简单的用户输入预处理。

---

## 18. 先创建 assistant message 外壳，再创建 processor

接着 runLoop 会创建一条空 assistant message：

```ts
const msg: SessionV1.Assistant = {
  id: MessageID.ascending(),
  parentID: lastUser.id,
  role: "assistant",
  mode: agent.name,
  agent: agent.name,
  ...
  time: { created: Date.now() },
  sessionID,
}
yield* sessions.updateMessage(msg)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1239'>assistant shell construction</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1254'>sessions.updateMessage(msg)</a>

### 为什么这里一定要先落库/持久化？

因为后续所有流式 parts 都要挂在这条 assistant message 下：

- step-start
- text
- reasoning
- tool
- step-finish
- patch

因此 assistant message 必须先有一个稳定 ID，processor 才能安全地增量写 parts。

### 这说明系统的输出模型是：

- 先有 message 容器
- 再不断附加 parts
- 最后在 `step-finish` 或 cleanup 时封口

而不是“模型先吐完整字符串，最后一次性保存”。

---

## 19. `finalizeInterruptedAssistant`：中断兜底

runLoop 紧接着定义：

```ts
const finalizeInterruptedAssistant = Effect.gen(function* () {
  if (msg.time.completed) return
  msg.error ??= MessageV2.fromError(new DOMException("Aborted", "AbortError"), ...)
  msg.time.completed = Date.now()
  yield* sessions.updateMessage(msg)
})
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1256'>finalizeInterruptedAssistant</a>

这是一层 runLoop 自己的保护，而不是只依赖 processor cleanup。

含义是：

- 如果本轮在 processor 创建后或外层 effect 被 interrupt
- 至少要把 assistant message 标为已完成 / aborted
- 不能留下一个永远未完成的 message shell

这说明系统对“消息闭合性”非常敏感：

> 哪怕是异常和中断，也尽量把 message settle 到可解释状态。

---

## 20. `processor.create(...)`：把 assistant shell 绑定成一次 step handle

```ts
const handle = yield* processor.create({
  assistantMessage: msg,
  sessionID,
  model,
}).pipe(Effect.onInterrupt(() => finalizeInterruptedAssistant))
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1266'>processor.create</a>

processor handle 是这一轮 step 的真正执行器。它至少暴露：

- `message`
- `updateToolCall`
- `completeToolCall`
- `process(...)`

对应位置：

- <a href='../packages/opencode/src/session/processor.ts#L1036'>Handle shape</a>

### 为什么 processor 在 loop 里每轮都重新创建？

因为它封装的是 **当前 assistant message 的流式生命周期状态**，例如：

- 当前 text part
- reasoningMap
- toolcalls
- snapshot
- 是否需要 compaction
- blocked / error / currentTextID

这些都是单条 assistant message 级别的状态，不适合跨 step 复用。

---

## 21. `outcome` 内层 Effect：runLoop 的核心执行块

后面的逻辑被包进：

```ts
const outcome: "break" | "continue" = yield* Effect.gen(function* () { ... })
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1274'>outcome block</a>

这层 block 的职责就是：

- 为当前 assistant shell 完成一次完整 step 执行
- 最终把结果归约成最小控制信号：`break | continue`

注意，这里故意没有返回复杂对象，而是让复杂状态留在消息流和 handle.message 里，控制流只关心下一步要不要继续。

这是一个非常清晰的分层：

- **状态数据** 存 message / parts
- **执行细节** 存 processor ctx
- **循环控制** 只保留 `break/continue`

---

## 22. `bypassAgentCheck` 与 promptOps

```ts
const lastUserMsg = msgs.findLast((m) => m.info.role === "user")
const bypassAgentCheck = lastUserMsg?.parts.some((p) => p.type === "agent") ?? false
const promptOps = yield* ops()
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1275'>bypassAgentCheck</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1277'>promptOps</a>

### `bypassAgentCheck`

如果最近 user message 带了 `agent` part，说明用户显式调用/附带了某个 agent，这时后续工具执行上下文可以绕过某些 agent 检查。

这与 `createUserMessage(...)` 中对 `agent` part 的处理是呼应的：

- 用户消息可携带 agent attachment
- 该 attachment 会变成后续 loop 决策的一部分

### `promptOps`

这是任务/提示相关操作上下文，后面会注入到 tool context 中，说明工具执行并不只看静态 schema，还能感知 prompt/runtime 操作能力。

---

## 23. `SessionTools.resolve(...)`：把工具表装配成“当前这轮可调用工具面”

```ts
const tools = yield* SessionTools.resolve({
  agent,
  session,
  model,
  processor: handle,
  bypassAgentCheck,
  messages: msgs,
  promptOps,
})
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1279'>SessionTools.resolve callsite</a>
- <a href='../packages/opencode/src/session/tools.ts#L24'>SessionTools.resolve</a>

### 这一步做了什么？

它不是简单拿一份全局工具注册表，而是按 **当前 step 上下文** 重新构建工具执行面：

- 根据 `agent + model` 选择工具可见性
- 注入 `sessionID / messageID / callID`
- 注入权限 `ask(...)`
- 注入 plugin before/after hooks
- 注入消息历史与 promptOps
- 包装 builtin tools 与 MCP tools

### 为什么 `processor` 要传进去？

因为工具执行过程中需要：

- 更新 tool call state
- 直接完成某个 tool call
- 把附件/输出挂回当前 assistant message

也就是说，工具并不是 session 外部的黑盒 RPC，而是 **当前 assistant step 生命周期的一部分**。

---

## 24. `StructuredOutput` 是在 runLoop 里动态注入的

```ts
if (lastUser.format?.type === "json_schema") {
  tools["StructuredOutput"] = createStructuredOutputTool({
    schema: lastUser.format.schema,
    onSuccess(output) {
      structured = output
    },
  })
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1295'>structured output tool injection</a>

这说明 structured output 在这个架构里并不是 provider 特例，而是被标准化成一个工具。

### 设计意义非常大

它把“输出要满足 schema”这个需求，统一收敛到 tool calling 机制里：

- 模型若要给结构化结果，就调用 `StructuredOutput`
- 成功后通过 `onSuccess` 把结果写回外层 `structured`
- runLoop 再依据这个信号决定 break

所以 structured output 其实是 runLoop 的一个 **特殊闭环终止条件**。

---

## 25. 首轮 summarize 触发

```ts
if (step === 1)
  yield* summary.summarize({ sessionID, messageID: lastUser.id }).pipe(Effect.ignore, Effect.forkIn(scope))
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1304'>step-1 summarize</a>

这和前面的 title 一样，都是只在首轮触发的后台任务。

说明首轮 user message 是很多派生能力的锚点：

- 标题生成
- 摘要生成
- 后续 assistant parentID 绑定

而不是每次 continue 都重新派生这些元数据。

---

## 26. 多轮 loop 时，后续用户消息会被包装成 system-reminder

如果 `step > 1 && lastFinished`：

```ts
for (const m of msgs) {
  if (m.info.role !== "user" || m.info.id <= lastFinished.id) continue
  for (const p of m.parts) {
    if (p.type !== "text" || p.ignored || p.synthetic) continue
    if (!p.text.trim()) continue
    p.text = [
      "<system-reminder>",
      "The user sent the following message:",
      p.text,
      "",
      "Please address this message and continue with your tasks.",
      "</system-reminder>",
    ].join("\n")
  }
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1307'>late user reminder rewrite</a>

这是 runLoop 最有意思的细节之一。

### 它在解决什么问题？

当 loop 已经跑了一轮以上时，期间用户可能又插入了新的消息。如果只是把这些消息当普通历史继续喂给模型，模型未必能明确意识到：

- 这是“运行中新增”的用户指令
- 需要优先打断当前任务并响应

于是 runLoop 直接把这些新增用户文本提升成 system-reminder 风格，等于在上下文中高亮：

> 用户刚刚发来了新消息，请先处理它，并继续当前任务。

### 这体现的架构哲学是：

- runLoop 支持人机协同中的“中途插话”
- 新用户输入不是简单排队，而是被显式抬升优先级
- session 历史不仅是存档，还会在执行前被语义重写以适配当前 step

---

## 27. plugin 消息变换钩子

```ts
yield* plugin.trigger("experimental.chat.messages.transform", {}, { messages: msgs })
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1325'>messages transform plugin hook</a>

这意味着在真正组装 LLM 输入之前，插件还有最后一次机会批量改写消息。

放在 runLoop 这一层的好处是：

- 插件看到的是已经过 reminders、late-user-reminder rewrite 的消息视图
- 修改结果会直接影响当前 step 的模型输入

所以插件 hook 不是 UI 侧预处理，而是 **会话执行期的 prompt transformation seam**。

---

## 28. 组装 `system` 和 `modelMsgs`

关键代码：

```ts
const [skills, env, instructions, modelMsgs] = yield* Effect.all([
  sys.skills(agent),
  sys.environment(model),
  instruction.system().pipe(Effect.orDie),
  MessageV2.toModelMessagesEffect(msgs, model),
])
const system = [...env, ...instructions, ...(skills ? [skills] : [])]
const format = lastUser.format ?? { type: "text" as const }
if (format.type === "json_schema") system.push(STRUCTURED_OUTPUT_SYSTEM_PROMPT)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1327'>system assembly</a>
- <a href='../packages/opencode/src/session/message-v2.ts#L142'>toModelMessagesEffect</a>

### 四类输入

#### 28.1 `skills`

当前 agent 可见的 skill 提示。

#### 28.2 `env`

环境类 system prompt，例如当前运行环境、约束、上下文。

#### 28.3 `instructions`

运行期动态 instruction 系统提示。

#### 28.4 `modelMsgs`

把 session messages/parts 变换成 provider-neutral 的 `ModelMessage[]`。

`MessageV2.toModelMessagesEffect(...)` 很关键，因为它负责：

- user / assistant message 转换
- tool output 转换
- 文件/媒体转换
- 某些 provider 不支持的 media/tool-result 兼容处理
- compaction/subtask 特殊 part 转文字语义

因此 runLoop 到这里才真正得到“可送给模型的历史”。

### 组装顺序的含义

`system = [...env, ...instructions, ...(skills ? [skills] : [])]`

说明：

- 环境提示优先
- 动态 instructions 次之
- skills 最后追加

而 structured output 还会再补一条 system prompt，保证模型明确知道当前轮必须产出 schema 化结果。

---

## 29. 达到 `maxSteps` 时，会人为插入一个 assistant 消息

调用 `handle.process(...)` 时：

```ts
messages: [...modelMsgs, ...(isLastStep ? [{ role: "assistant" as const, content: MAX_STEPS }] : [])]
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1343'>MAX_STEPS injection</a>

这个设计很巧妙：

- 不是在外层硬 stop
- 而是给模型一个明确的 assistant 上下文提示，告诉它已经到最大步数
- 希望模型主动收束，输出总结或最终答复

这比简单截断更符合 agent 系统的语义，因为它保留了模型最后一次“优雅结束”的机会。

---

## 30. `handle.process(...)`：runLoop 把控制权交给 processor

```ts
const result = yield* handle.process({
  user: lastUser,
  agent,
  permission: session.permission,
  sessionID,
  parentSessionID: session.parentID,
  system,
  messages: ...,
  tools,
  model,
  toolChoice: format.type === "json_schema" ? "required" : undefined,
})
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1336'>handle.process</a>
- <a href='../packages/opencode/src/session/processor.ts#L960'>SessionProcessor.process</a>

这里是 runLoop 和 processor 的边界线。

### runLoop 负责什么？

- 历史归约
- task 调度
- agent/model/tool/system 组装
- assistant shell 创建
- 结果判定和下一轮控制

### processor 负责什么？

- 调用 `llm.stream(streamInput)`
- 消费事件流
- 生成/更新 text、reasoning、tool、step-finish parts
- 错误处理、cleanup、retry、compaction 信号

这两层拆分得非常清楚：

> `runLoop` 是 orchestrator，`processor` 是 step executor。

---

## 31. `SessionProcessor.process(...)` 内部发生了什么

虽然本文聚焦 runLoop，但为了理解它为什么返回 `continue/compact/stop`，必须看一下 processor 的内部主线。

### 31.1 `llm.stream(streamInput)`

位置：

- <a href='../packages/opencode/src/session/processor.ts#L974'>llm.stream(streamInput)</a>
- <a href='../packages/opencode/src/session/llm.ts#L357'>LLM.stream</a>

### 31.2 LLM 层会先做 request preparation

- <a href='../packages/opencode/src/session/llm.ts#L106'>LLMRequestPrep.prepare</a>

准备内容包括：

- provider/auth/runtime
- prepared system/messages/tools
- sampling 参数
- headers / provider options
- native runtime 或 AI SDK runtime 选择

### 31.3 processor 消费统一 `LLMEvent` 流

主要事件处理位于：

- <a href='../packages/opencode/src/session/processor.ts#L371'>handleEvent</a>

其中包括：

- `step-start`
- `text-start / text-delta / text-end`
- `reasoning-*`
- `tool-input-*`
- `tool-call`
- `tool-result`
- `tool-error`
- `step-finish`

### 31.4 processor 最终如何归约结果

处理完成后：

```ts
if (ctx.needsCompaction) return "compact"
if (ctx.blocked || ctx.assistantMessage.error) return "stop"
return "continue"
```

位置：

- <a href='../packages/opencode/src/session/processor.ts#L1030'>processor result reduction</a>

这正是 runLoop 外层控制流所依赖的最小信号。

---

## 32. processor 如何把流写回 assistant message

这是 runLoop 之所以先创建 assistant shell 的直接原因。

### 32.1 `step-start`

- 写入 `step-start` part
- 启动 snapshot tracking

位置：

- <a href='../packages/opencode/src/session/processor.ts#L676'>step-start</a>

### 32.2 `text-start / delta / end`

- 创建 text part
- 逐段追加 delta
- text-end 时补全时间和 plugin text.complete 处理

位置：

- <a href='../packages/opencode/src/session/processor.ts#L759'>text-start</a>
- <a href='../packages/opencode/src/session/processor.ts#L784'>text-delta</a>
- <a href='../packages/opencode/src/session/processor.ts#L806'>text-end</a>

### 32.3 `tool-call / tool-result`

- 创建或更新 tool part
- 记录 input / output / metadata
- 权限检查和 doom-loop 防护

位置：

- <a href='../packages/opencode/src/session/processor.ts#L468'>tool-call</a>
- <a href='../packages/opencode/src/session/processor.ts#L549'>tool-result</a>

### 32.4 `step-finish`

- 计算 usage / cost
- 写 `step-finish` part
- 更新 assistant message finish/cost/tokens
- 记录 patch
- 触发 summary
- 检查是否需要 compaction

位置：

- <a href='../packages/opencode/src/session/processor.ts#L693'>step-finish</a>

所以 runLoop 最终看到的 `handle.message.finish`、error、tokens 等，并不是直接从 provider 返回，而是经过 processor 标准化沉淀后的 session state。

---

## 33. structured output 成功后的特殊 break

回到 runLoop，在 `handle.process(...)` 返回后，第一件事不是看 `result`，而是先看：

```ts
if (structured !== undefined) {
  handle.message.structured = structured
  handle.message.finish = handle.message.finish ?? "stop"
  yield* sessions.updateMessage(handle.message)
  return "break"
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1349'>structured success branch</a>

### 为什么 structured 优先级高于 result？

因为 structured output 一旦成功，目标已经达成：

- schema 化结果已拿到
- 再继续 loop 反而可能产生多余文本或额外工具调用

所以这里强制把当前消息 settle 为完成，并 break。

这再次证明 structured output 在 runLoop 中是一个高优先级终止信号。

---

## 34. 正常完成但存在特殊 finish 的后处理

接下来：

```ts
const finished = handle.message.finish && !["tool-calls", "unknown"].includes(handle.message.finish)
if (finished && !handle.message.error) {
  if (handle.message.finish === "content-filter") { ... return "break" }
  if (format.type === "json_schema") { ... return "break" }
}
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1356'>finished branch</a>

### 34.1 `content-filter`

即使 provider technically finish 了，但如果原因是内容过滤，则不能当成成功完成。

系统会：

- 把它转成 `ContentFilterError`
- 更新 message
- 发布错误事件
- 立即 break

这避免了“assistant 没输出任何可见内容，却悄悄 idle”的坏体验。

### 34.2 `json_schema` 但没产生 structured output

如果要求结构化输出，但模型 finish 后并没有实际触发 `StructuredOutput` 工具，那么这并不是成功，而是 `StructuredOutputError`。

所以 runLoop 会：

- 明确把消息标成错误
- 立即 break

这里可以看到：

> 对 structured output，系统要求的是 **真实结构化闭环成功**，而不是 provider 看起来结束就算完成。

---

## 35. 根据 `result` 决定 break / compact / continue

最后才处理 `handle.process(...)` 的返回值：

```ts
if (result === "stop") return "break"
if (result === "compact") {
  yield* compaction.create({ ... })
}
return "continue"
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1380'>result reduction</a>

### 35.1 `stop`

表示 processor 观察到：

- blocked
- assistantMessage.error
- 或其他应停止条件

于是 runLoop 当前轮直接 break。

### 35.2 `compact`

注意这里不是立即执行 compaction，而是：

1. 创建 compaction task
2. return `continue`
3. 下一轮 while 顶部重新读历史
4. 由 task 分支执行 compaction

这种做法和前面的 overflow pre-check 一样，都是“先把压缩请求显式写进历史/任务，再回到循环入口统一消费”。

这是一个非常一致的架构风格。

### 35.3 默认 `continue`

如果既没 stop，也没 structured break，也没 compact stop，那么就继续下一轮，重新基于最新消息流推导状态。

---

## 36. `instruction.clear(handle.message.id)` 与 interrupt cleanup

`outcome` 外面包了：

```ts
.pipe(
  Effect.ensuring(instruction.clear(handle.message.id)),
  Effect.onInterrupt(() => finalizeInterruptedAssistant),
)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1391'>ensuring / onInterrupt</a>

说明每一条 assistant message 级别的 instruction 状态都会在本轮执行后清理掉。

这避免了：

- 某轮 step 的动态指令泄漏到下一轮 assistant message
- 中断时留下脏状态

这和前面的 message shell finalize 一样，都是“每轮必须闭环清理”的思想。

---

## 37. while 尾部：根据 `outcome` 决定是否退出主循环

```ts
if (outcome === "break") break
continue
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1395'>loop break/continue</a>

看起来简单，但它意味着前面几十步复杂逻辑最终都被压缩成了一个极稳定的状态机接口：

- `break`: session 已达到稳定可返回状态
- `continue`: 再跑一轮，由消息流重新决定下一步

这是 runLoop 架构最漂亮的地方之一：

> 上层 while 几乎不理解底层复杂性，它只接受一个简单的控制信号。

---

## 38. 循环结束后的收尾：`compaction.prune` 与 `lastAssistant`

跳出 while 后：

```ts
yield* compaction.prune({ sessionID }).pipe(Effect.ignore, Effect.forkIn(scope))
return yield* lastAssistant(sessionID)
```

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1399'>prune + lastAssistant</a>

### 38.1 `compaction.prune`

这是退出后的异步清理，不阻塞最终返回。

说明 compaction 系统不只负责“需要时压缩”，还负责“结束后做裁剪维护”。

### 38.2 `lastAssistant(sessionID)`

最终返回值不是某个局部变量 `msg`，而是重新从 session 中拿 `lastAssistant`。

这很有意义：

- 最终结果以持久化状态为准
- 不依赖局部内存对象是不是最新
- 即使 processor/cleanup/plugin 在末尾做了额外更新，也能返回最终 settle 后的 assistant

也就是说，runLoop 的返回原则仍然是：

> 从 session source of truth 里读最终结果，而不是信任临时执行上下文。

---

## 39. 把整个 runLoop 抽象成 8 个阶段

如果把实现细节再抽象一层，`runLoop(...)` 可以看成下面 8 个阶段：

### 阶段 1：恢复当前会话状态

- 读取 compacted 历史
- 提炼 `lastUser / lastAssistant / lastFinished / tasks`

### 阶段 2：判定是否已经稳定完成

- 检查 finish reason
- 检查是否仍有待处理 tool calls
- 决定是否可立即 break

### 阶段 3：处理高优先级运行任务

- subtask
- compaction
- overflow 触发的 compaction task 创建

### 阶段 4：解析本轮执行身份

- model
- agent
- step/maxSteps
- reminders

### 阶段 5：创建本轮 assistant shell

- 持久化 assistant message
- 构造 processor handle

### 阶段 6：组装模型请求上下文

- tools
- structured output tool
- system/env/instructions/skills
- model messages
- MAX_STEPS 提示

### 阶段 7：执行单轮 processor step

- LLM.stream
- 消费事件
- 写回 parts
- 产生 stop/compact/continue 信号

### 阶段 8：收敛与清理

- structured output break
- content-filter / schema error 特殊处理
- compaction task 创建
- prune
- 返回最终 assistant

---

## 40. 为什么这个设计非常稳

`runLoop` 之所以值得单独分析，是因为它把一个 agent runtime 中最容易失控的部分——多轮执行、工具调用、压缩、用户插话、异常中断——收敛成了非常稳的结构。

我认为它稳在下面几点：

### 40.1 一切以消息流为 source of truth

不是用一堆内存状态拼装 conversation，而是每轮重读 session history。

### 40.2 task 不隐藏，显式编码到历史/parts

subtask、compaction 都不是神秘内部标志，而是下一轮可被消息流识别的任务。

### 40.3 assistant 先落壳，再增量填充

天然支持 streaming、patch、tool、reasoning，也更容易做恢复与诊断。

### 40.4 processor 与 orchestrator 分层清晰

- runLoop 管调度
- processor 管执行
- LLM 管 provider/runtime

边界很清楚。

### 40.5 退出条件是系统级闭环完成，而不是 provider 单点信号

不仅看 `finish`，还看 tool calls 是否真正结清。

### 40.6 compaction 通过“创建任务 -> 下一轮消费”解耦

避免把压缩逻辑硬塞进当前 step 执行栈里，降低复杂度。

### 40.7 对中断和异常有强 settle 意识

即使 abort，也尽量补齐 message completion/error，避免 session 落在难解释的半成品状态。

---

## 41. 可以怎样理解 `runLoop` 在整个架构里的位置

如果把整个 chat runtime 分层理解：

1. `prompt(...)` 负责把用户输入落成 session message
2. `runLoop(...)` 负责把 session 推进到一个新的稳定状态
3. `processor.process(...)` 负责完成其中一个 assistant step
4. `llm.stream(...)` 负责把 step 请求变成 provider event stream
5. `SessionTools.resolve(...)` 负责把工具能力装配进当前 step
6. `MessageV2` 负责消息历史与模型消息之间的变换

因此：

> `runLoop` 正处于“会话状态机”和“单步模型执行器”之间，是整个系统最关键的 orchestration seam。

它既不只是 prompt builder，也不只是 event processor，而是把：

- session persistence
- task scheduling
- tool runtime
- compaction lifecycle
- model invocation
- final settlement

全部串成一个统一执行闭环的调度核心。

---

## 42. 一句话总结

`runLoop(...)` 的本质可以概括为：

> 它是一个以 session 消息历史为真相来源的多轮状态机：每轮先从消息流归约出当前控制状态，再优先处理 subtask / compaction 等内部任务，然后解析 agent、model、tools 与 system context，创建新的 assistant message 外壳并交给 `SessionProcessor` 执行单轮流式 step；之后根据 structured output、finish reason、tool call 结清状态与 compaction 信号决定 break 还是 continue，直到整个会话到达一个稳定、可返回的 assistant 完成态。
