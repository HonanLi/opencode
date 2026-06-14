# OpenCode Architecture

这张图聚焦这个工程里最主要的服务边界与类型关系。与之前版本相比，这里特别修正一个重点：在 `packages/core` 里，**更靠近中心的不是 `AgentV2.Info` 这种单个 schema class，而是 `AgentV2.Interface` / `AgentV2.Service` 这类 stateful service boundary**。`Info` 仍然重要，但它更像被服务管理的数据项，而不是 core architecture 的中心。

```mermaid
classDiagram
    direction TB

    namespace packages_core {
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

        class AgentV2Info["<a href='../packages/core/src/agent.ts#L20'>AgentV2.Info</a>"] {
            +id
            +request
            +mode
            +permissions
        }

        class SessionV2Service["<a href='../packages/core/src/session.ts#L162'>SessionV2.Service</a>"] {
            +create(location)
            +get(sessionID)
            +list(input)
            +prompt(input)
            +events(input)
        }

        class ProjectV2Service["<a href='../packages/core/src/project.ts#L52'>ProjectV2.Service</a>"] {
            +resolve(directory)
            +directories(input)
            +commit(store, id)
        }

        class SkillV2Info["<a href='../packages/core/src/skill.ts#L49'>SkillV2.Info</a>"] {
            +name
            +description
            +slash
            +location
            +content
        }

        class ProviderV2Info["<a href='../packages/core/src/provider.ts#L48'>ProviderV2.Info</a>"] {
            +id
            +name
            +enabled
            +api
            +request
        }

        class ProjectResolved["<a href='../packages/core/src/project.ts#L30'>ProjectV2.Resolved</a>"] {
            +id
            +directory
            +vcs
        }
    }

    namespace packages_opencode {
        class OpencodeAgent["<a href='../packages/opencode/src/agent/agent.ts#L64'>Agent.Service</a>"] {
            +get(agent)
            +list()
            +defaultAgent()
            +generate(description)
        }

        class OpencodeSession["<a href='../packages/opencode/src/session/session.ts#L461'>Session.Interface</a>"] {
            +create()
            +fork(sessionID)
            +get(id)
            +messages(sessionID)
            +setWorkspace(sessionID)
        }

        class ToolRegistry["<a href='../packages/opencode/src/tool/registry.ts#L70'>ToolRegistry.Interface</a>"] {
            +ids()
            +all()
            +tools(model)
        }

        class SkillService["<a href='../packages/opencode/src/skill/index.ts#L97'>Skill.Interface</a>"] {
            +get(name)
            +require(name)
            +all()
            +available(agent)
        }

        class SkillTool["<a href='../packages/opencode/src/tool/skill.ts#L13'>SkillTool</a>"] {
            +execute(name)
        }

        class ToolDef["<a href='../packages/opencode/src/tool/tool.ts#L55'>Tool.Def</a>"] {
            +id
            +description
            +parameters
            +execute(args, ctx)
        }
    }

    namespace packages_llm {
        class LLMRequest["<a href='../packages/llm/src/llm.ts#L53'>LLM.request()</a>"] {
            +system
            +messages
            +tools
            +toolChoice
        }

        class ProviderDefinition["<a href='../packages/llm/src/provider.ts#L19'>Provider.Definition</a>"] {
            +id
            +model()
            +apis
        }
    }

    namespace workspace {
        class WorkspaceService["<a href='../packages/opencode/src/control-plane/workspace.ts#L147'>Workspace.Interface</a>"] {
            +create(input)
            +sessionWarp(input)
            +list(project)
            +syncList(project)
            +waitForSync(workspaceID)
        }

        class WorkspaceInfo["<a href='../packages/opencode/src/control-plane/types.ts#L7'>WorkspaceInfo</a>"] {
            +id
            +type
            +name
            +branch
            +projectID
        }

        class WorkspaceAdapter["<a href='../packages/opencode/src/control-plane/types.ts#L46'>WorkspaceAdapter</a>"] {
            +configure(info)
            +create(info, env)
            +list()
            +remove(info)
            +target(info)
        }
    }

    AgentV2Service --> AgentV2Interface : <a href='../packages/core/src/agent.ts#L74'>Service</a>
    AgentV2Interface --> AgentV2Info : <a href='../packages/core/src/agent.ts#L67'>get</a>

    OpencodeAgent --> AgentV2Interface : <a href='../packages/opencode/src/agent/agent.ts#L96'>locations</a>
    OpencodeAgent --> SkillService : <a href='../packages/opencode/src/agent/agent.ts#L94'>skill</a>
    OpencodeAgent --> ProviderV2Info : <a href='../packages/opencode/src/agent/agent.ts#L95'>provider</a>

    OpencodeSession --> SessionV2Service : <a href='../packages/opencode/src/session/session.ts#L971'>SessionV2.defaultLayer</a>
    OpencodeSession --> ProjectV2Service : <a href='../packages/opencode/src/session/session.ts#L236'>project</a>
    OpencodeSession --> WorkspaceInfo : <a href='../packages/opencode/src/session/session.ts#L217'>workspaceID</a>

    ToolRegistry o-- ToolDef : <a href='../packages/opencode/src/tool/registry.ts#L217'>builtin</a>
    ToolRegistry o-- SkillTool : <a href='../packages/opencode/src/tool/registry.ts#L232'>tool.skill</a>
    ToolRegistry --> OpencodeAgent : <a href='../packages/opencode/src/tool/registry.ts#L108'>agent</a>

    SkillService *-- SkillV2Info : <a href='../packages/opencode/src/skill/index.ts#L133'>state.skills</a>
    SkillTool --> SkillService : <a href='../packages/opencode/src/tool/skill.ts#L24'>skill.require</a>

    WorkspaceService *-- WorkspaceInfo : <a href='../packages/opencode/src/control-plane/workspace.ts#L65'>fromRow</a>
    WorkspaceService --> WorkspaceAdapter : <a href='../packages/opencode/src/control-plane/workspace.ts#L510'>getAdapter</a>
    WorkspaceService --> OpencodeSession : <a href='../packages/opencode/src/control-plane/workspace.ts#L173'>session</a>
    WorkspaceInfo --> ProjectV2Service : <a href='../packages/opencode/src/control-plane/types.ts#L14'>projectID</a>

    SessionV2Service --> AgentV2Info : <a href='../packages/core/src/session.ts#L75'>agent</a>
    SessionV2Service --> ProjectResolved : <a href='../packages/core/src/session.ts#L204'>projects.resolve</a>

    LLMRequest --> ProviderDefinition : <a href='../packages/llm/src/llm.ts#L45'>LLMClient.generate</a>
    OpencodeAgent --> LLMRequest : <a href='../packages/opencode/src/agent/agent.ts#L433'>generateObject</a>
```

## 架构解读

- **`packages/core` 是稳定内核，但中心更偏 service 而不是单个 schema**
  - `AgentV2.Interface` / `AgentV2.Service`、`SessionV2.Service`、`ProjectV2.Service` 这些对象更接近 core 的中心。
  - `AgentV2.Info`、`SkillV2.Info`、`ProviderV2.Info`  也很重要，但更像这些服务管理和返回的数据模型。
  - core 的设计重心是 **stateful service boundary + typed data model**，而不只是类型定义本身。

- **`packages/opencode` 是运行时编排层**
  - `Agent.Service` 把配置、权限、provider、skills 组装成真正可运行的 agent。
  - `Session.Interface` 在旧/新 session 模型之间做桥接，同时管理消息、fork、workspace 绑定等运行时行为。
  - `ToolRegistry.Interface` 把 builtin tools、plugin tools、skill tool 暴露给模型调用，是 agent 与执行环境之间的关键接缝。
  - `Skill.Interface` 负责从 `.claude`、`.agents`、配置目录等位置发现并加载 skills。

- **`packages/llm` 是模型抽象层**
  - `LLM.request()` 代表统一的请求结构。
  - `Provider.Definition` 抽象不同模型供应商的 `model()` / `apis`，让上层 runtime 用统一方式调用不同实现。

- **`workspace` 是分布式/多环境扩展点**
  - `Workspace.Interface` 与 `WorkspaceAdapter` 共同构成控制平面：既支持 local workspace，也支持 remote target。
  - 这层负责 session warp、同步事件回放、连接状态与跨 workspace 会话迁移，是整体架构中最偏 control plane 的部分。

## 可以怎样理解整个系统

如果从职责链路看，这个项目大致可以理解为：

1. **core 定义 typed state services 与稳定数据模型**
2. **opencode 把 agent / session / tools / skills / workspace 编排成可运行产品**
3. **llm 提供统一模型调用抽象**
4. **workspace / plugin / skill 机制把系统扩展到多环境与可定制场景**

所以这不是一个单纯的 CLI 工具仓库，而是一个以 **agent runtime** 为中心、同时覆盖 **session state、tool calling、skill discovery、workspace control plane、LLM provider abstraction** 的完整平台。
