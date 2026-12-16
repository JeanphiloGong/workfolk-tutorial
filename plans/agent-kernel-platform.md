# Workfolk Platform 方案

Workfolk Platform 的目标是承载可安装、可扩展的 Agent App。目标架构包括 Host、Agent Kernel、App SDK、Workflow Runtime、事件与状态 API、Capability、Approval、Checkpoint 和 Replay。

`New World` 是第一个面向用户的游戏和世界模拟 App。Multica-style App、Orca-style App 和 Social Content App 是同一平台上的其他 App。它们共享 Kernel 的执行服务，各自拥有业务模型、Workflow、Command、Projection、UI 和 Policy。

外部的 Multica、Orca、T3 Code、Lody 和 Raft 只作为领域和边界参照。参照结果进入需求、Capability 和 App 设计，内部实现遵循 Workfolk Platform 的契约。

当前教程用本地 TypeScript 包、可选的单写入者 Kernel Journal 和浏览器控制室验证各层责任。`workflowId` 只是任务所属流程的标识，步骤顺序由各 App 决定。工程 K1 要求的通用 Workflow Runtime 仍需用同一个调度器验证串行、并行与故障恢复。 [教程路线图](../tutorials/README.md) · [工程验收对照](../plan.md#工程验收对照)

## 1. 平台分层

```text
Host Shell
  → App Registry / App Lifecycle
  → App Runtime / UI Host
       → Workflow Runtime
       → Command Dispatcher
       → Projection Manager
  → App SDK
  → Agent Kernel
       → Task / Run / Session
       → Agent / Runtime Adapter
       → ToolCall / ToolResult
       → Event / Checkpoint / Replay
       → Capability / Approval / Lease
       → Artifact
  → App Packages
       ├─ New World
       ├─ Multica-style App
       ├─ Orca-style App
       └─ Social Content App
```

### 1.1 Platform

Platform 组合 Host、Kernel、SDK、App Package 和生命周期。它负责安装、启用、升级、回滚和卸载 App。

### 1.2 Host

Host 提供 App 入口、统一会话、通知、权限提示、基础对话和控制室。Host 通过公开 Projection 读取 App 状态，不读取 App 私有状态表。

### 1.3 Kernel

Kernel 固定跨 App 的执行语义。它负责 Task、Run、Session、Agent、Runtime、ToolCall、ToolResult、Event、Checkpoint、Lease、Retry、Approval、Capability 和 Artifact。Kernel 不读取 App 的业务对象，也不根据 App 名称增加条件分支。

### 1.4 App SDK

SDK 让 App 声明 Manifest、Workflow、Command、Projection、Policy、UI、Storage 和 Capability。App 通过 SDK 请求 Kernel 执行，不能直接修改 Kernel 状态。

### 1.5 App

App 负责自己的产品语义。

- New World 拥有 Scenario、World、Institution、Role、Actor、Decision 和 World Projection。
- Multica-style App 拥有 Project、Issue、Assignment 和 ReviewGate。
- Orca-style App 拥有 Goal、Coordinator、WorkerTask、WorktreeReview 和 CleanupDecision。
- Social Content App 拥有 Brief、Research、Draft 和 Review。

这些 App 都可以产生统一的 Task、Run、ToolCall、ToolResult、Event、Checkpoint 和 Approval 记录。

## 2. New World App

New World 通过角色驱动的世界模拟承载国家治理、经济、政治、军事、外交和危机管理场景。

```text
Scenario
  → World initial state
  → Role definitions
  → Actor instances
  → Human / model / scripted Agent
  → Decision Command
  → Kernel Task / Run / Session
  → World rule resolution
  → Event / Projection
  → next decision cycle
```

`Role` 定义权力、责任、信息范围和可用行动。`Actor` 是 Role 在具体 World 中的实例。`Agent` 是驱动 Actor 的用户、模型或脚本控制器。Kernel 保存 Agent 和 Session 的通用执行事实，New World 保存 Role、Actor 和领域规则。

首个教学场景是阿尔维亚共和国的民用能源季度。玩家扮演总统，脚本扮演财政部长。预算限制决定可执行的政策，季度结算以 Kernel Event 和 App Projection 返回。完整产品可以继续发展议会、劳动团体和外交等机构与角色。 [NW 实施](../tutorials/09-new-world-app/v1/09-new-world-app.md)

## 3. Kernel 与 App 的数据流

```text
App Command
  → App Policy
  → Kernel Task
  → Run / Session
  → Runtime Adapter
  → ToolCall
  → ToolResult
  → Kernel Event
  → App Projection
  → UI / next Workflow
```

App 负责解析业务输入和状态条件。Kernel 负责执行身份、Capability、Approval、Lease、幂等键、事件顺序和恢复边界。失败、取消、重试和迟到结果都必须进入同一条可观察轨迹。

## 4. App Package

通用执行边界见 [Kernel Boundary Contract](../contracts/kernel-boundary.md)，App Package 的安装、Workflow、Command、Projection 和生命周期见 [App Package Contract](../contracts/app-package.md)。

分发型 App Package 可以按以下责任组织目录。

```text
app/
  manifest.json
  workflows/
  commands/
  projections/
  policies/
  ui/
  skills/
  migrations/
  tests/
```

分发型包需要校验版本兼容与入口。教程中的本地包以 TypeScript 对象表达 Manifest、命令与投影。E0 用速记的状态导出和重新挂载测试迁移与回滚，Kernel Journal 保留历史执行事实。 [App Package 契约](../contracts/app-package.md)

## 5. 版本路线

### P0：平台心智模型

冻结 Platform、Host、Kernel、SDK、App、Reference 和 Tutorial 的边界。确认 New World 是第一个游戏 App，其他产品通过 App Package 接入。

验收是读者可以从总统决策场景追踪 Command、Task、Run、Event 和 Projection，并能判断一个对象属于 Kernel 还是 App。

### K0：Kernel 执行核心

冻结 Task、Run、Session、Agent、Runtime 和 Event 的最小对象，提供一个 Fake Runtime。K0 先验证一次没有外部副作用的执行链路，避免把 App 业务规则提前塞入 Kernel。

验收是一次 Task 可以创建 Run，启动 Fake Runtime，记录完成或失败 Event，并返回可供上层读取的执行结果。

### K1：Kernel Runtime 边界

在 K0 的执行核心上接入 ToolCall、ToolResult、Runtime Adapter、Capability、Approval 和 Artifact。Pi 是第一个 Runtime Adapter，外部工具必须经过 Kernel 边界。

验收是一个受控工具调用可以产生 ToolCall 和 ToolResult，未声明或未批准的 Capability 停止在 Kernel 边界。

### K2：Kernel 观察与恢复

在 K0 和 K1 之上加入 Event Store、Checkpoint、Replay、Lease、Retry、取消和恢复。Replay 只使用已记录的输入和结果。

验收是第二个进程可以从已提交日志重建 Run，已失败或过期的执行可在满足重试条件时生成新尝试，迟到结果被拒绝。

### A0：Shared World App

把现有 World、Goal、Activity、Resource 和领域 Artifact 组织成一个 App。它通过 Kernel 执行 Task 和 Run，保留共享世界的状态规则。

验收是 Pi 或 Fake Runtime 经授权工具交付简报，两个 Agent 可以争用工作台。只有确认的简报和有效预约同时存在时写作才就绪；拒绝启动不调用工具，日志首写失败不改变 World。

### A1：Host、Projection 与控制室

提供 App Projection、Command 反馈和回放入口。控制室通过公开 HTTP API 读取已提交的 Frame。

验收是浏览器提交命令后可以查看新状态或拒绝原因，也可以回看旧帧和该次命令的 Kernel 事件。

### A2：Multica-style App

实现 Project、Issue、Assignment、Run、Tool Event、ReviewGate 和 Issue Projection。

验收是 Issue → Assignment → Run → Tool Event → Review 完成，Kernel 不需要 Issue 条件分支。

### A3：Orca-style App

实现 Goal、Coordinator、WorkerTask、WorktreeReview 和 CleanupDecision。

验收是 Goal → Coordinator → Worker → Worktree → Review/Cleanup 完成，复用同一 Kernel。

### A4：Social Content App

实现 Brief、Research、Draft 和 Review 的内容场景。研究成果作为通用 Artifact 进入写作 Workflow，发布权限仍由社交应用自身负责。

验收是 Brief → Research → Draft 完成，草稿保留研究输入关系和完整事件轨迹。

### NW · New World 首个季度

财政部长提出建议，总统在预算内选择民用能源政策。Host 接口用错误角色验证 403。浏览器表单固定角色，核对超支拒绝、下一季度以及原建议所属的季度。

### E0 · 多 App 与版本生命周期

Shared World、New World、Multica-style、Orca-style、Social Content、速记和 App Builder 共同运行。用获准的速记标签变更验证升级、回滚、卸载、旧实例失效与升级结果核对。Host 默认使用内存，显式设置 `WORKFOLK_JOURNAL` 后重开 Kernel 可读取执行事件，但不能重建 App 的业务状态。

## 6. 参照产品的使用方式

| 参照 | 进入内部设计的内容 |
| --- | --- |
| Multica | Issue-centric 交付、Review Gate、Project 和 Agent Assignment |
| Orca | Goal-centric Coordinator、Worker Task、Worktree 和 Cleanup |
| T3 Code | Agent 工具调用、Runtime Adapter 和权限边界 |
| Lody | Host、App 入口和交互式 Agent 工作流 |
| Raft | 多 Agent 编排、任务分派、隔离执行和结果汇总 |

参照产品提供需求观察和边界问题。每一项能力进入 Kernel 还是 App，都需要通过 Kernel Boundary 和 App Package 契约判断。

## 7. 当前决策

本次重排确定了以下产品边界。

- Workfolk Platform 是内部底座。
- New World 是第一个游戏和世界模拟 App。
- Multica-style、Orca-style 和 Social Content 是基于同一底座的 App。
- Kernel 拥有通用执行、事件、恢复、权限和回放语义。
- App 拥有业务对象、Workflow、Command、Projection、UI 和 Policy。
- 外部产品只作为需求与边界参照。

生产化演进涉及多写入者存储、持久 App 数据、跨操作者授权、App 包分发和更多 New World 场景。当前已复验的教学范围见总计划。 [总计划](../plan.md)
