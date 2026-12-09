# K2 事件、检查点与恢复

- id: kernel/recovery
- kind: leaf
- mode: backend

持久化有完整性标记的事件，第二个进程可还原 Run，安全的失败或过期任务可以创建新尝试。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| kernel/recovery/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| kernel/recovery/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/03-kernel-recovery.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 K1 的已重放改动。原型 `journal.ts` 和 `replay.ts` 展示按顺序校验状态的思路，其输入是 World Action。新 Kernel 的回放使用 K1 确认的执行事件。

前置章节 [K1](../02-kernel-runtime/v1/02-kernel-runtime.md)。

A0 把活动规则留在 World，使用本章的 Kernel 执行工具并引用确认事件。 [A0 计划](../04-shared-world-app/plan.md)
