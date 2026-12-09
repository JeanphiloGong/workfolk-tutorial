# K1 Runtime 与副作用边界

- id: kernel/runtime-boundary
- kind: leaf
- mode: backend

授权调用产生请求、结果和带来源的 Artifact。拒绝保存在同一个 Run 的事件轨迹中。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| kernel/runtime-boundary/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| kernel/runtime-boundary/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/02-kernel-runtime.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 K0 的已重放改动。原型 `pi-controller.ts` 通过 `Agent` 和 `streamFn` 读取结构化回复，`tools.ts` 提供确定性本地工具。K1 用锁定的 Pi 1.4.0 运行注册工具，并让工具经 Kernel 执行。

前置章节 [K0](../01-kernel-execution/v1/01-kernel-execution.md)。

K2 持久化工具请求和结果，在重启时据此判断能否安全继续。 [K2 计划](../03-kernel-recovery/plan.md)
