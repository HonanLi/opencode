# Chat `hi` Flow

这份文档描述一个最简单但最能代表系统主路径的场景：**用户在 chat 中输入一句 `hi`，系统如何一步一步处理，直到 assistant 完成一整轮回复。**

虽然输入非常简单，但系统仍然会走完整的会话运行链路：

- 接收并持久化用户消息
- 进入 session 主循环
- 决定 agent / model / tools / system prompt
- 发起 LLM 流式请求
- 把流式事件写回 assistant message parts
- 在 step finish 时完成本轮收尾
- 通过事件系统把状态变化回流到前端 UI

## 一轮对话的时序图

```mermaid
%%{init: {"themeCSS": ".relation { stroke: #d12f2f !important; stroke-width: 2.5px !important; } .relationshipLabel { color: #d12f2f !important; }"}}%%
classDiagram
   direction TB

   namespace TUI_Module {
      class UserInput["<a href='../packages/tui/src/routes/session/index.tsx'>User input: hi</a>"] {
         +text hi
      }

      class TUI["<a href='../packages/tui/src/routes/session/index.tsx'>TUI Session View</a>"] {
         +render message parts
         +update UI reactively
      }
   }

   namespace SessionPrompt_Module {
      class Prompt["<a href='../packages/opencode/src/session/prompt.ts#L1105'>SessionPrompt.prompt</a>"] {
         +prompt(input)
         +loop(sessionID)
      }

      class CreateUser["<a href='../packages/opencode/src/session/prompt.ts#L636'>createUserMessage</a>"] {
         +resolve agent
         +persist user message
      }

      class RunLoop["<a href='../packages/opencode/src/session/prompt.ts#L1134'>runLoop</a>"] {
         +load history
         +create assistant shell
         +drive reply cycle
      }
   }

   namespace Session_Module {
      class Store["<a href='../packages/opencode/src/session/session.ts#L461'>Session.Interface</a>"] {
         +get(id)
         +updateMessage(message)
         +updatePart(part)
      }
   }

   namespace Agent_Module {
      class AgentSvc["<a href='../packages/opencode/src/agent/agent.ts#L64'>Agent.Service</a>"] {
         +get(agent)
      }
   }

   namespace Tools_Module {
      class ToolResolver["<a href='../packages/opencode/src/session/tools.ts#L24'>SessionTools.resolve</a>"] {
         +resolve tools
      }
   }

   namespace Processor_Module {
      class Processor["<a href='../packages/opencode/src/session/processor.ts#L110'>SessionProcessor.create</a>"] {
         +handle LLM events
         +write assistant parts
         +finish message
      }
   }

   namespace LLM_Module {
      class LLM["<a href='../packages/opencode/src/session/llm.ts#L54'>LLM.stream</a>"] {
         +prepare request
         +stream events
      }

      class Provider["<a href='../packages/opencode/src/session/llm.ts#L85'>LLM.run</a>"] {
         +provider runtime
      }
   }

   namespace Event_Module {
      class EventBridge["<a href='../packages/opencode/src/event-v2-bridge.ts'>EventV2Bridge</a>"] {
         +publish(event)
      }
   }

   UserInput --> Prompt : <a href='../packages/opencode/src/session/prompt.ts#L1105'>1. send hi</a>
   Prompt --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1108'>2. get(sessionID)</a>
   Prompt --> CreateUser : <a href='../packages/opencode/src/session/prompt.ts#L1110'>3. create user message</a>
   CreateUser --> AgentSvc : <a href='../packages/opencode/src/session/prompt.ts#L638'>4. resolve current agent</a>
   CreateUser --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1029'>5. updateMessage(user)</a>
   CreateUser --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1030'>6. updatePart(text hi)</a>
   CreateUser --> EventBridge : <a href='../packages/opencode/src/session/prompt.ts#L1078'>7. publish prompted event</a>
   CreateUser --> Prompt : <a href='../packages/opencode/src/session/prompt.ts#L1102'>8. user message persisted</a>
   Prompt --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1111'>9. touch(sessionID)</a>
   Prompt --> RunLoop : <a href='../packages/opencode/src/session/prompt.ts#L1123'>10. start reply cycle</a>
   RunLoop --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1145'>11. load history</a>
   RunLoop --> AgentSvc : <a href='../packages/opencode/src/session/prompt.ts#L1223'>12. get(lastUser.agent)</a>
   RunLoop --> Store : <a href='../packages/opencode/src/session/prompt.ts#L1254'>13. create assistant shell</a>
   RunLoop --> Processor : <a href='../packages/opencode/src/session/prompt.ts#L1266'>14. create handle</a>
   RunLoop --> ToolResolver : <a href='../packages/opencode/src/session/prompt.ts#L1279'>15. resolve tools</a>
   RunLoop --> LLM : <a href='../packages/opencode/src/session/prompt.ts#L1336'>16. stream request</a>
   LLM --> Provider : <a href='../packages/opencode/src/session/llm.ts#L106'>17. send prepared request</a>
   Provider --> LLM : <a href='../packages/opencode/src/session/llm.ts#L357'>18. stream events</a>
   LLM --> Processor : <a href='../packages/opencode/src/session/processor.ts#L371'>19. step start / text events / step finish</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L684'>20. write step-start part</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L781'>21. create text part</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L797'>22. append text deltas</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L836'>23. finalize text part</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L719'>24. write step-finish part</a>
   Processor --> Store : <a href='../packages/opencode/src/session/processor.ts#L729'>25. finalize assistant message</a>
   Processor --> EventBridge : <a href='../packages/opencode/src/session/processor.ts#L147'>26. publish step/text events</a>
   EventBridge --> TUI : <a href='../packages/tui/src/routes/session/index.tsx'>27. push updates to UI</a>
   Processor --> RunLoop : <a href='../packages/opencode/src/session/processor.ts#L1030'>28. stop or continue</a>
   RunLoop --> Prompt : <a href='../packages/opencode/src/session/prompt.ts#L1399'>29. final assistant message</a>
   Prompt --> UserInput : <a href='../packages/opencode/src/session/prompt.ts#L1123'>30. assistant reply completed</a>

   classDef sequenceNode fill:#fff7f7,stroke:#d12f2f,stroke-width:1.5px,color:#2b1a1a
   cssClass "UserInput,TUI,Prompt,CreateUser,RunLoop,Store,AgentSvc,ToolResolver,Processor,LLM,Provider,EventBridge" sequenceNode
```

## 1. 用户输入先变成 session message

入口在：

- <a href='../packages/opencode/src/session/prompt.ts#L1105'>SessionPrompt.prompt</a>

当用户输入 `hi` 后，系统并不会直接把这句文本发给模型，而是先把它转成当前 session 中的一条正式 user message。

### 关键步骤

1. 读取当前 session：
   - <a href='../packages/opencode/src/session/prompt.ts#L1108'>sessions.get(sessionID)</a>
2. 调用创建用户消息逻辑：
   - <a href='../packages/opencode/src/session/prompt.ts#L1110'>createUserMessage(input)</a>
3. 在 `createUserMessage(...)` 内：
   - 决定当前 agent
   - 决定当前 model
   - 构造 `SessionV1.User`
   - 构造 text part（内容就是 `hi`）
   - 持久化消息和 part

对应关键位置：

- <a href='../packages/opencode/src/session/prompt.ts#L636'>createUserMessage</a>
- <a href='../packages/opencode/src/session/prompt.ts#L663'>user message construction</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1029'>sessions.updateMessage(info)</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1030'>sessions.updatePart(part)</a>

### 这里的重要含义

这一步之后：

- `hi` 已经不只是前端输入框里的文本
- 它已经成为 session 持久化历史的一部分
- 后续所有推理都建立在这条 user message 之上

---

## 2. TUI 输入捕获与前端状态

从另一个角度看，这轮流程的真正起点其实是 TUI 输入层。

### 前端入口

用户通常是在 TUI 的 session 界面中输入 `hi`：

- <a href='../packages/tui/src/routes/session/index.tsx'>packages/tui/src/routes/session/index.tsx</a>

这里的 session 页面持有输入组件，并通过前端状态系统监听输入变化和提交动作。用户按下回车后，前端会把这条输入组织成一次“发送消息”请求。

### 前端同步机制

TUI 侧不是手动刷新整个页面，而是依赖同步上下文和响应式 store：

- 会话数据变化到达前端后
- store 更新
- UI 自动重渲染

所以用户后面看到 assistant 文本逐字流出，并不是因为某个 blocking 请求返回了完整字符串，而是因为后端事件持续推送、前端状态持续更新。

---

## 3. 系统进入会话主循环

如果这次不是 `noReply` 模式，那么 `prompt(...)` 会继续调用：

- <a href='../packages/opencode/src/session/prompt.ts#L1123'>loop({ sessionID })</a>

而 `loop(...)` 最终进入：

- <a href='../packages/opencode/src/session/prompt.ts#L1134'>runLoop(sessionID)</a>

### `runLoop(...)` 的职责

它是这一轮 assistant 回复的总调度器。即使用户只输入了一个 `hi`，系统仍然会在这里统一处理：

- 当前历史消息
- 当前 agent
- 当前 model
- subtask / compaction 检查
- assistant message 创建
- tool 解析
- LLM 请求
- 回复结束判定

对于 `hi` 这种简单输入，通常只会跑一轮 loop，但机制上它支持多轮内部迭代。

---

## 4. 从历史中确定本轮上下文

`runLoop(...)` 开始后，会先加载消息历史：

- <a href='../packages/opencode/src/session/prompt.ts#L1145'>MessageV2.filterCompactedEffect(sessionID)</a>

然后取出最新上下文：

- 最近一条 user message
- 最近 assistant message
- 最近已完成 step
- 是否有待处理任务

对应代码：

- <a href='../packages/opencode/src/session/prompt.ts#L1149'>MessageV2.latest(msgs)</a>

在 `hi` 场景里，这里拿到的 `lastUser` 就是刚刚那条文本内容为 `hi` 的 user message。

---

## 5. 解析 agent 和 model

接下来系统会明确本轮到底由谁来回答。

### agent

- <a href='../packages/opencode/src/session/prompt.ts#L1223'>agents.get(lastUser.agent)</a>

这里通过 `agents.get(lastUser.agent)` 找到当前 agent。

### model

- <a href='../packages/opencode/src/session/prompt.ts#L1194'>getModel(...)</a>

这里通过 `getModel(...)` 取到完整的 provider/model 实现。

### 为什么这一步重要？

即使用户只说了 `hi`，系统也不会裸调用一个默认模型，而是始终先经过：

- 当前 session 绑定的 agent
- agent 对 model 的选择/覆盖
- provider 层的完整模型解析

也就是说，这一轮回复的身份首先是某个 agent 的一次输出，其次才是某个模型生成的文本。

---

## 6. 先创建 assistant message 外壳

在真正调模型前，系统会先创建 assistant message：

- <a href='../packages/opencode/src/session/prompt.ts#L1239'>assistant message creation</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1254'>sessions.updateMessage(msg)</a>

这里创建的是一个空壳 assistant message，其中记录：

- `role: assistant`
- `agent`
- `modelID`
- `providerID`
- `time.created`
- `parentID = lastUser.id`

### 设计意义

这说明 assistant 回复不是最后一次性生成出来的，而是：

1. 先创建 assistant message
2. 再把后续流式输出不断写成 parts

所以系统天然支持流式增量输出。

---

## 7. 解析这一轮允许使用的 tools

即使用户只是发了一个 `hi`，系统仍然会预先准备工具集。

位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1279'>SessionTools.resolve call site</a>
- <a href='../packages/opencode/src/session/tools.ts#L24'>SessionTools.resolve</a>

`SessionTools.resolve(...)` 会：

1. 从 `ToolRegistry` 中拿到当前 agent / model 下可用的工具
2. 用统一的上下文包装工具执行逻辑
3. 注入：
   - sessionID
   - assistant messageID
   - callID
   - 权限检查
   - plugin before/after hooks
4. 转成模型可见的 tool schema

### 对 `hi` 场景意味着什么？

- tools 通常会被准备好
- 但模型大概率不会实际调用它们
- 因为这个问题通常只需要直接输出文本

所以这里体现的是：**工具能力是预装配的，是否使用由模型决定。**

---

## 8. Agent 系统如何构造这一轮请求

在概念上，这一步可以理解成：当前 agent 把这轮对话整理成一个 `StreamInput`，交给 LLM 层处理。

这个输入包含的核心内容包括：

- 当前 user message
- `sessionID`
- 选中的 model
- 当前 agent
- system prompt 数组
- 历史消息（转换为 model messages）
- tools 映射

虽然具体结构由多层函数共同构造，但最终会汇总到：

- <a href='../packages/opencode/src/session/prompt.ts#L1336'>handle.process(...)</a>
- <a href='../packages/opencode/src/session/llm.ts#L35'>LLM.StreamInput</a>

这一步说明：系统不是把裸文本 `hi` 丢给模型，而是把它嵌入到一份完整的 agent execution context 中。

---

## 9. 组装 system prompt / instructions / skills / messages

在发请求前，系统会组装完整上下文：

- <a href='../packages/opencode/src/session/prompt.ts#L1327'>system/instruction/message assembly</a>

主要包括：

- `sys.skills(agent)`：当前 agent 可见的 skills 提示
- `sys.environment(model)`：环境相关系统提示
- `instruction.system()`：额外指令上下文
- `MessageV2.toModelMessagesEffect(...)`：把 session 历史消息转成模型输入消息

然后组合成：

- `system`
- `messages`
- `tools`
- `model`

也就是说，对模型来说，它看到的不是单独一个 `hi`，而是：

- 当前 agent 的系统提示
- 当前环境信息
- 可见 skill 信息
- 历史消息上下文
- 当前用户消息
- 可用工具定义

---

## 10. `LLM.stream(...)` 真正向 provider 发请求

位置：

- <a href='../packages/opencode/src/session/llm.ts#L54'>LLM.stream</a>

在内部会先调用：

- <a href='../packages/opencode/src/session/llm.ts#L106'>LLMRequestPrep.prepare(...)</a>

准备好：

- provider request headers
- provider options
- 最终 system prompt
- messages
- tools
- tool choice
- sampling 参数

另外，这一层还会做：

- provider 选择
- auth 信息获取
- native runtime / AI SDK runtime 选择

对应位置：

- <a href='../packages/opencode/src/session/llm.ts#L95'>load provider/auth/runtime inputs</a>
- <a href='../packages/opencode/src/session/llm.ts#L226'>native runtime branch</a>
- <a href='../packages/opencode/src/session/llm.ts#L280'>streamText(...)</a>

### 到这里，真正的模型调用才开始发生

也就是说，前面很多步骤都还只是：

- session orchestration
- context assembly
- tool surface building
- state prep

真正把 `hi` 发给模型，是到了这一层才发生的。

---

## 11. 上下文压缩与溢出检查

虽然 `hi` 本身很短，但系统在这一轮里仍然保留了上下文长度控制机制。

相关逻辑散落在：

- <a href='../packages/opencode/src/session/prompt.ts#L1215'>overflow check before next step</a>
- <a href='../packages/opencode/src/session/processor.ts#L751'>overflow check after step-finish</a>
- <a href='../packages/opencode/src/session/llm.ts#L106'>LLM request preparation</a>

如果历史对话太长，系统可能不会直接继续回答，而是：

- 创建 compaction task
- 先做摘要/压缩
- 再继续 loop

对简单的 `hi` 场景通常不会触发，但这是同一条主干路径上的标准机制。

---

## 12. 模型流式返回事件，而不是一次性返回整段文本

`LLM.stream(...)` 最终向上游暴露的是统一的 `LLMEvent` 流。

对 `hi` 这种简单输入，一般会出现这些事件：

1. `step-start`
2. `text-start`
3. 若干 `text-delta`
4. `text-end`
5. `step-finish`

如果是复杂问题，还可能出现：

- `reasoning-start` / `reasoning-delta` / `reasoning-end`
- `tool-input-start`
- `tool-call`
- `tool-result`

但 `hi` 通常不会触发 tools。

---

## 13. Processor 把流式事件写回 assistant parts

处理逻辑在：

- <a href='../packages/opencode/src/session/processor.ts#L371'>handleEvent(...)</a>

这是最关键的一步之一。

### 13.1 `step-start`

- 记录 step-start part
- 必要时记录 snapshot
- 发布 step started 事件

关键代码：

- <a href='../packages/opencode/src/session/processor.ts#L676'>step-start handling</a>

### 13.2 `text-start`

系统创建一个 text part，初始文本为空：

- <a href='../packages/opencode/src/session/processor.ts#L759'>text-start handling</a>
- <a href='../packages/opencode/src/session/processor.ts#L781'>session.updatePart(currentText)</a>

### 13.3 `text-delta`

每来一段文本增量，就追加到当前 text part：

- <a href='../packages/opencode/src/session/processor.ts#L784'>text-delta handling</a>
- <a href='../packages/opencode/src/session/processor.ts#L797'>session.updatePartDelta(...)</a>

这就是前端能实时看到 assistant 一点一点打字的原因。

### 13.4 `text-end`

文本结束时：

- 做必要的 plugin 完成处理
- 补全结束时间
- 最终 updatePart

关键代码：

- <a href='../packages/opencode/src/session/processor.ts#L806'>text-end handling</a>

### 13.5 `step-finish`

这一轮生成结束时：

- 计算 usage / tokens / cost
- 更新 assistant message 的 finish 状态
- 写入 step-finish part
- 必要时记录 patch
- 启动 summary / compaction 后台逻辑

关键代码：

- <a href='../packages/opencode/src/session/processor.ts#L693'>step-finish handling</a>
- <a href='../packages/opencode/src/session/processor.ts#L719'>write step-finish part</a>
- <a href='../packages/opencode/src/session/processor.ts#L729'>update assistant message</a>

---

## 14. 工具调用与权限检查（在 `hi` 场景里通常不会触发）

对于简单的 `hi`，模型通常只会直接回复文本，不会调工具。但系统仍然已经准备好了完整的工具调用闭环。

相关位置：

- <a href='../packages/opencode/src/session/tools.ts#L24'>SessionTools.resolve</a>
- <a href='../packages/opencode/src/session/processor.ts#L427'>tool-input-start handling</a>
- <a href='../packages/opencode/src/session/processor.ts#L468'>tool-call handling</a>
- <a href='../packages/opencode/src/session/processor.ts#L549'>tool-result handling</a>

如果模型决定调工具，则会发生：

1. 创建 `ToolPart`
2. 执行对应工具
3. 根据权限规则决定是否直接允许或请求用户确认
4. 把结果写回 message parts
5. 再把 tool result 继续送回模型

权限判断相关位置：

- <a href='../packages/opencode/src/session/tools.ts#L63'>context.ask(...)</a>
- <a href='../packages/core/src/permission.ts#L216'>PermissionV2.ask</a>

所以你可以把 `hi` 理解成“走了完整流水线，但在工具分支上提前短路”。

---

## 15. 事件回流到前端 UI

整个过程中，后端的状态变化不是静默完成的，而是持续通过事件系统回流到前端。

核心组件：

- <a href='../packages/opencode/src/event-v2-bridge.ts'>EventV2Bridge</a>

在 message 创建、text delta、step finish 等节点，系统都会发布事件。前端监听到这些变化后，会更新自己的响应式 store，并驱动界面重渲染。

从体验上看，用户会看到：

- user message 立即出现
- assistant message 先出现一个壳
- 然后文本逐字流出
- 最终消息完成

这就是流式 UI 的来源。

---

## 16. 系统判断这一轮是否结束

`handle.process(...)` 返回后，`runLoop(...)` 会根据结果判断：

- 是继续下一步
- 还是进入 compaction
- 还是停止

关键判断位置：

- <a href='../packages/opencode/src/session/prompt.ts#L1380'>stop / compact decision</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1395'>loop break/continue</a>

对于一个简单 `hi`：

- 没有工具调用
- 没有 compaction
- 没有 subtask
- assistant 已正常输出文本并 finish

所以通常这一轮会直接停下。

---

## 17. 收尾：usage、session 更新、摘要检查

在一轮 assistant 完成后，系统还会做一些收尾工作：

- 记录 token usage
- 计算 cost
- 更新 session 的 `time.updated`
- 在需要时触发 summary / prune / compaction

相关位置包括：

- <a href='../packages/opencode/src/session/processor.ts#L696'>Session.getUsage(...)</a>
- <a href='../packages/opencode/src/session/prompt.ts#L1399'>compaction.prune(...)</a>
- <a href='../packages/opencode/src/session/session.ts#L791'>Session.touch</a>

对于 `hi` 这种简单请求，这些动作都很轻量，但仍然属于完整的一轮对话收尾过程。

---

## 18. 返回最终 assistant message

`runLoop(...)` 最终返回：

- <a href='../packages/opencode/src/session/prompt.ts#L1399'>lastAssistant(sessionID)</a>

这意味着本轮最终产物是一条**已经完成的 assistant message**，它内部可能包含：

- 一个 `text` part
- 一个 `step-start` part
- 一个 `step-finish` part
- 如果有 reasoning/tool/patch，也会一并挂在这条 assistant message 下

然后这条 assistant message 会被上层返回给 chat UI，用户就看到 assistant 回复完成了。

---

## 用一句话总结整个过程

当用户输入一句 `hi` 时，系统的真实执行路径是：

> 先把 `hi` 持久化成 session user message，再进入 session loop，解析 agent、model、history、tools 和 system prompt，向 LLM 发起流式请求，并由 `SessionProcessor` 把返回的事件流不断写回 assistant message parts；整个过程中事件系统会把状态变化回流到前端，最后在 `step-finish` 时完成 usage、cost 和状态收尾，并把最终 assistant message 作为本轮对话结果返回。

---

## 关键模块职责速记

### <a href='../packages/tui/src/routes/session/index.tsx'>TUI Session View</a>
负责：

- 捕获用户输入
- 展示消息与 parts
- 根据同步状态自动重渲染

### <a href='../packages/opencode/src/session/prompt.ts'>SessionPrompt</a>
负责：

- 接收用户输入
- 创建 user message
- 驱动整个 loop

### <a href='../packages/opencode/src/session/tools.ts'>SessionTools</a>
负责：

- 为当前 agent、model、session 解析可用工具
- 包装工具执行上下文

### <a href='../packages/opencode/src/session/llm.ts'>LLM</a>
负责：

- 准备 provider request
- 调用模型
- 统一输出事件流

### <a href='../packages/opencode/src/session/processor.ts'>SessionProcessor</a>
负责：

- 消费 LLM 事件流
- 生成 assistant parts
- 处理 tool、result、reasoning、text、step-finish
- 更新 session message 状态

### <a href='../packages/opencode/src/event-v2-bridge.ts'>EventV2Bridge</a>
负责：

- 广播运行期事件
- 把后端状态变化传播给订阅方

### <a href='../packages/opencode/src/session/session.ts#L461'>Session.Interface</a>
负责：

- 持久化消息和 parts
- 读写 session 状态
- 返回最终 assistant 消息

## 最后一句

这个例子虽然只是一个 `hi`，但它已经完整展现了这个系统的设计哲学：

- **session-first**，不是单请求 first
- **streaming + persistence**，不是一次性返回
- **agent-driven orchestration**，不是直接裸调 model
- **统一 processor 处理文本、tool、reasoning、step 生命周期**
- **事件驱动前后端同步**，不是一次性拉取结果

也正因为这样，简单问候和复杂 agent 任务，本质上走的是同一条主干执行路径。
