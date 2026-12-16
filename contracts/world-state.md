# World State Contract

> 这是旧 Shared World 原型的状态合同，归入 A0 的参考素材。Kernel 的通用状态与执行边界以 [Kernel Boundary Contract](kernel-boundary.md) 为准。

`WorldState` is the shared, observable state of a Workfolk world. Agents read a
snapshot before choosing an activity. Only the environment applies accepted
actions and publishes the resulting state and events.

## Shared Fields

| Field | Meaning |
| --- | --- |
| `world_id` | Stable identifier for one world |
| `revision` | Monotonic version of the shared state |
| `goals` | Desired outcomes and acceptance conditions |
| `agents` | Stable units, capabilities, current activity, and visible status |
| `activities` | Proposed, running, waiting, completed, or failed work |
| `executions` | Actual runs attached to activities |
| `resources` | Shared resources and current reservations |
| `artifacts` | Versioned outputs with producer and input references |
| `messages` | Communication facts and consumption status |
| `events` | Confirmed changes since the requested observation point |

## Agent Visibility

The shared snapshot may contain an Agent's visible intent, current Activity,
resource reservations, recent result, and failure. It does not contain private
model reasoning, credentials, or an unverified claim that work has completed.

## State Rules

- A state revision changes through an accepted operation or a recorded
  `action_rejected` Event. A rejected operation leaves business collections
  unchanged.
- A resource has at most one active reservation for a conflicting capability.
- An Artifact is immutable after publication. Editing creates a new version.
- An Activity can have multiple historical Executions, with at most one active
  Execution for a given Activity.
- An Event describes a confirmed fact. A requested action is not itself a fact.
- A Goal can remain open while independent Activities continue.

## A0 教程补充

`wait` 只接受就绪且无运行中 Execution 的活动。`reconcile` 只检查等待中的活动，不会重新打开运行中或已结束的活动。拒绝启动不得扣减预算、创建 Execution 或调用工具。`PiActivityRunner` 检查提案、启动、发布和完成各步的 Transition。

写作依赖简报并需要实际持有工作台。获得预约后若简报尚未发布，`blockedReason` 应指出缺少产物；两者齐备时，活动为 `ready`，当前负责这项活动的 Writer 为 `deciding`。A0 在临时 World 上预检启动。首次日志提交失败丢弃副本，已开始但无法确认的研究留下失败状态，不发布简报。 [A0 接口](../tutorials/04-shared-world-app/v1/api.md)
