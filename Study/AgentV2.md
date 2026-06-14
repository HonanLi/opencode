# AgentV2

## 结构图

```mermaid
classDiagram
    direction TB

    class AgentV2Interface["<a href='../packages/core/src/agent.ts#L64'>AgentV2.Interface</a>"] {
        +transform
        +update
        +get(id)
        +default()
        +resolve(id)
        +select(id)
        +all()
    }

    class AgentV2Service["<a href='../packages/core/src/agent.ts#L74'>AgentV2.Service</a>"] {
        +Context.Service~Interface~
    }

    class AgentStateInterface["<a href='../packages/core/src/state.ts#L31'>State.Interface《Data, Editor》</a>"] {
        +transform
        +update
    }

    class AgentData["<a href='../packages/core/src/agent.ts#L51'>AgentV2.Data</a>"] {
        +Map~ID, Info~ agents
        +ID? default
    }

    class AgentEditor["<a href='../packages/core/src/agent.ts#L56'>AgentV2.Editor</a>"] {
        +list()
        +get(id)
        +default(id)
        +update(id, fn)
        +remove(id)
    }

    class AgentV2Info["<a href='../packages/core/src/agent.ts#L20'>AgentV2.Info</a>"] {
        +ID id
        +ModelV2.Ref? model
        +ProviderV2.Request request
        +string? system
        +string? description
        +"subagent|primary|all" mode
        +boolean hidden
        +Color? color
        +PositiveInt? steps
        +PermissionSchema.Ruleset permissions
    }

    class AgentSelection["<a href='../packages/core/src/agent.ts#L46'>AgentV2.Selection</a>"] {
        +ID id
        +Info? info
    }

    class ModelV2Ref["<a href='../packages/core/src/model.ts#L37'>ModelV2.Ref</a>"] {
        +ModelV2.ID id
        +ProviderV2.ID providerID
        +VariantID? variant
    }

    class ProviderV2Request["<a href='../packages/core/src/provider.ts#L42'>ProviderV2.Request</a>"] {
        +headers
        +body
    }

    class PermissionRuleset["<a href='../packages/core/src/permission/schema.ts#L15'>PermissionSchema.Ruleset</a>"] {
        +Rule[]
    }

    class StateCreate["<a href='../packages/core/src/state.ts#L55'>State.create(...)</a>"] {
        +initial()
        +editor(draft)
        +transform()
        +update()
        +mutate()
    }

    class PermissionService["<a href='../packages/core/src/permission.ts#L127'>PermissionV2.Service</a>"] {
        +configured(sessionID, agentID)
        +assert(input)
    }

    class LocationServiceMap["<a href='../packages/core/src/location-layer.ts#L51'>LocationServiceMap</a>"] {
        +lookup(ref)
    }

    AgentV2Interface --> AgentStateInterface : <a href='../packages/core/src/agent.ts#L65'>transform</a>
    AgentV2Interface --> AgentData : <a href='../packages/core/src/agent.ts#L65'>state</a>
    AgentV2Interface --> AgentEditor : <a href='../packages/core/src/agent.ts#L65'>editor</a>
    AgentV2Interface --> AgentV2Info : <a href='../packages/core/src/agent.ts#L67'>get</a>
    AgentV2Interface --> AgentSelection : <a href='../packages/core/src/agent.ts#L70'>select</a>

    AgentV2Service --> AgentV2Interface : <a href='../packages/core/src/agent.ts#L74'>Service</a>
    StateCreate --> AgentData : <a href='../packages/core/src/agent.ts#L81'>initial</a>
    StateCreate --> AgentEditor : <a href='../packages/core/src/agent.ts#L83'>editor</a>

    AgentData "1" *-- "0..*" AgentV2Info : <a href='../packages/core/src/agent.ts#L52'>agents</a>
    AgentEditor --> AgentV2Info : <a href='../packages/core/src/agent.ts#L60'>update</a>

    AgentV2Info --> ModelV2Ref : <a href='../packages/core/src/agent.ts#L22'>model</a>
    AgentV2Info --> ProviderV2Request : <a href='../packages/core/src/agent.ts#L23'>request</a>
    AgentV2Info --> PermissionRuleset : <a href='../packages/core/src/agent.ts#L30'>permissions</a>

    PermissionService --> AgentV2Interface : <a href='../packages/core/src/permission.ts#L169'>agents.resolve</a>
    LocationServiceMap --> AgentV2Service : <a href='../packages/core/src/location-layer.ts#L67'>AgentV2.locationLayer</a>
```

## 架构解读


- `Info` 单个 agent 的描述对象
- `Data` agent 子系统的内存状态
- `Editor` 状态变更入口
- `Interface` 对外暴露的稳定 API
- `Service`/`layer` 被其他核心模块依赖和注入的边界


## 1. `Data` 是状态核心

`Data` 定义在 `@packages/core/src/agent.ts#L51`：

- `agents: Map<ID, Info>`
- `default?: ID`

agent子系统的状态中心是一个：

- 以 `ID` 为键的 agent 配置表
- 再加一个默认 agent 指针

## 2. `Editor` 定义“怎么改”

`Editor` 定义在 `@packages/core/src/agent.ts#L56`，暴露：

- `list()`
- `get(id)`
- `default(id)`
- `update(id, fn)`
- `remove(id)`

这个设计很重要：`AgentV2` 没有把状态操作散落成自由函数，而是通过 editor 包装 draft state。也就是说：

- 状态变更是受控的
- 写路径被抽象成 domain-specific editor
- 调用者不直接操作底层 `Map`

这和 `@packages/core/src/state.ts#L55` 的 `State.create(...)` 正好对应：`State` 提供通用 replayable state machinery，`AgentV2.Editor` 提供 agent 领域专属编辑语义。

## 3. `Interface` 是外部契约

`Interface` 定义在 `@packages/core/src/agent.ts#L64`，它把两类能力组合到一起：

### 状态管理能力

来自 `State.Interface<Data, Editor>`：

- `transform`
- `update`

这说明 `AgentV2` 并不只是一个只读 registry，它支持**可重放的状态变换**。

### 领域查询能力

`AgentV2` 自己补充了：

- `get(id)`
- `default()`
- `resolve(id)`
- `select(id)`
- `all()`

这些方法是其他模块真正消费 agent 子系统的方式。

因此AgentV2设计的中心是：

> 一个基于 `State.create(...)` 构建出来的、可查询可更新的 `AgentV2.Interface` 服务。

## 4. `Info` 是被服务管理的配置单元

- 单个 agent 的配置 schema
- `Data.agents` map 的 value
- `get/default/resolve/select/all` 这些接口返回的数据载体

包括：

- 身份：`id`
- 模型覆写：`model`
- provider 请求覆写：`request`
- 提示和说明：`system` / `description`
- 暴露方式：`mode` / `hidden`
- UI 标识：`color`
- 执行限制：`steps`
- 行为边界：`permissions`

## 5. 其他核心模块依赖 `AgentV2.Service`

`PermissionV2` 的<a href='../packages/core/src/permission.ts#L140'>agents</a>
依赖AgentV2.Service，再在<a href='../packages/core/src/permission.ts#L163'>configured(...)</a>里调用<a href='../packages/core/src/permission.ts#L169'>agents.resolve(...)</a>


## 6. `ConfigAgent.Info` 是输入镜像

<a href='../packages/core/src/config/agent.ts#L13'>ConfigAgent.Info</a>基本镜像了 agent 的配置字段。



# LocationServiceMap

LocationServiceMap把<a href='../packages/core/src/location-layer.ts#L67'>AgentV2.locationLayer</a>作为 location-scoped services 的组成部分加载进去。也就是说，在整个 core location runtime 里，**AgentV2 这套 service layer**被装配进依赖图。

LocationServiceMap 是 OpenCode V2 会话核心中的一个位置到服务的映射表，用于解决"一个会话应该由哪个服务来执行"这个问题。

它的核心作用可以概括为：

会话放置（Session Placement）：每个会话都有一个**session.location**属性，LocationServiceMap 通过 LocationServiceMap.get(session.location) 来查找该位置对应的服务实例。只有在会话需要排空（drain）时，系统才会通过这个映射来发现执行位置。

解耦会话与执行层：SessionExecution 是进程全局的、基于 Session ID 的。它的本地实现拥有进程本地的会话协调器，但并不直接知道会话该在哪儿跑——它通过 SessionStore 加上 LocationServiceMap 来发现放置位置。这意味着没有哪一层可以直接拿一个 Session ID 就去执行，必须先经过位置解析。

为分布式预留设计：Location 有一个 workspaceID 字段。省略 workspaceID 表示隐式本地放置（implicit-local placement），而显式的 workspace 身份是为未来的集群放置语义预留的。换句话说，当前 LocationServiceMap 主要服务于单进程场景，但架构上已经为多节点分发做好了准备。

简单类比：如果把会话比作一件快递，location 就是收件地址，LocationServiceMap 就是快递分拣中心的地址簿——系统靠它把快递送到正确的处理站点。

# AgentV2.Interface
## transform / update

这两个继承自 State.Interface，是内部状态管理，不直接暴露给用户。它们负责在配置变更或动态生成 Agent 时更新 Agent 状态。比如用户修改了 opencode.json 中的 agents 配置，系统通过 update 刷新 Agent 列表。

## get(id: ID)

按 ID 精确查找一个 Agent。用于系统已知 Agent ID、需要获取完整信息的场景——比如会话恢复时，session 记录了上次使用的 agent ID，系统用 get 拿到对应的 Info。

## default()

获取默认 Agent（即 build）。用于用户未指定 Agent 的场景：新建会话、直接发消息，系统自动走 default() 拿到 build agent。

## resolve(id?: ID | string)

灵活解析 Agent——接受 ID 或字符串名称，模糊匹配到具体 Agent。这是用户操作的核心入口：

用户按 Tab 切换模式（build ↔ plan）
用户输入 /plan 命令
配置中写了 agents.build.model: "openai/gpt-4.1" 这种字符串引用
resolve 把各种输入统一解析成 Info，省略参数时回退到默认 Agent。

## select(id?: ID | string)

选择并激活 Agent，返回 Selection（包含解析后的 Agent 信息 + 对应的 Model/Provider）。和 resolve 的区别是：resolve 只查信息，select 是真正切换当前会话的活跃 Agent。典型用户操作：

Tab 键切换 build/plan 模式
对话框中选择 Agent
## all()

列出所有可用 Agent。用于需要展示 Agent 列表的 UI 场景：

Agent 选择对话框
命令面板中的 Agent 选项
/models 等命令展示当前可用配置

# Data和Editor
Data 和 Editor 是 State.Interface<Data, Editor> 中的一对泛型参数，代表了数据与变更的分离——一种 CQRS 风格的状态管理模式。

Data — "是什么"

Data 是状态的只读快照类型，描述某一时刻 Agent 领域的完整数据结构。对 AgentV2 而言，Data 大致就是 Record<string, Info>——所有已注册 Agent 的映射表。它是查询侧：all()、get()、default() 这些方法都从 Data 中读取。

Editor — "怎么改"

Editor 是变更操作集的类型，定义了可以对 Data 执行哪些修改动作。比如：配置热更新后需要重建 Agent 列表、动态生成了新 Agent 需要注册、用户权限变更需要合并等。Editor 不关心数据长什么样，只关心"如何改变它"。

transform / update — 桥梁

readonly transform: State.Interface<Data, Editor>["transform"]
readonly update: State.Interface<Data, Editor>["update"]
这两个方法是将 Editor 的意图施加到 Data 上的通道：

transform：纯函数式的转换——接收当前 Data，应用某种 Editor 操作，产生新的 Data。不触发副作用，用于计算"如果这样改，状态会变成什么"。
update：实际的变更提交——将 Editor 操作应用到当前状态，触发缓存失效、重新初始化等副作用（对应 
instance-state.ts 中的 ScopedCache.invalidate 机制）。
一句话总结

Data 是"存了什么"，Editor 是"能改什么"，transform/update 是"怎么改"。三者共同构成了一个读写分离的状态管理契约：读取走 Data，变更走 Editor，中间通过 transform/update 桥接。这种设计让 Agent 的状态变更可以被追踪、组合和测试，而不是散落在各处的直接赋值。