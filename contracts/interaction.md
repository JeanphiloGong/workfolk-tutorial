# Interaction Contract

> 这是旧 Shared World 原型的动作与事件合同，归入 A0 与 K2 的参考素材。平台级通用执行边界以 [Kernel Boundary Contract](kernel-boundary.md) 为准。

Workfolk uses explicit operations and confirmed events. An operation may start
an asynchronous Execution. The result is published only after the operation
boundary verifies what happened.

## Action Families

| Action | Effect |
| --- | --- |
| `propose_activity` | Adds an Activity proposal for a Goal |
| `reserve_resource` | Requests an exclusive or shared reservation |
| `start_execution` | Starts one execution for an Activity |
| `publish_artifact` | Publishes a new immutable Artifact version |
| `send_message` | Adds a message addressed to an Agent or supervisor |
| `release_resource` | Ends a reservation owned by the caller |
| `pause_activity` | Requests a pause at a supported execution boundary |
| `complete_activity` | Requests completion after its acceptance conditions hold |

The environment checks the caller, capability, Activity state, resource
availability, and required inputs before applying an action. A Pi tool call is
an input to this boundary, not a direct write to the world.

## Events

Events are facts such as:

```text
activity_proposed
resource_reserved
execution_started
artifact_published
message_sent
execution_failed
activity_completed
resource_released
```

An event contains the world revision, actor, affected object, input versions,
and the minimum result data needed by another Agent. It does not contain a
model's unverified statement as proof of completion.

## Long-Running Work

`start_execution` creates a running Execution and returns control to the world.
The Agent can continue working while other Activities progress. A later
`execution_succeeded`, `execution_failed`, `execution_cancelled`, or
`execution_needs_inspection` result closes that execution and emits the next
event. This lets agents work independently without forcing a synchronous Tick
for every tool call.

## Failure Rules

- A denied action leaves business collections unchanged, advances the World
  revision, and records an `action_rejected` Event with the reason.
- A lost external result is `needs_inspection` until evidence resolves it.
- A failed Activity may be revised or replaced while its history remains
  available.
- A player or supervisor instruction changes future decisions only after the
  world records its acceptance and effective revision.
