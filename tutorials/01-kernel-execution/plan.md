# K0 Kernel 执行核心

- id: kernel/execution-core
- kind: leaf
- mode: backend

同一内存 Kernel 能用确定性 Runtime 跑完一次任务，返回 Run，并按顺序读到开始和终态事件。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| kernel/execution-core/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| kernel/execution-core/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/01-kernel-execution.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f`。原型 `src/workfolk/model.ts` 定义 JSON 值，`world.ts` 展示如何让一次操作产生确认事件，`tests/run.mjs` 是现有回归入口。

平台对象归属见 [P0](../00-platform-model/v0/platform-model.md)。

K1 沿用 Run 和 Session，在 Runtime 上下文中增加受控工具调用。 [K1 计划](../02-kernel-runtime/plan.md)
