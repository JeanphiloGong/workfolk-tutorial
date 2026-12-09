# kernel/execution-core/V0

- id: kernel/execution-core/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f`
- files: [design.md]

## 目标与现状

原型把执行记录绑定在 World 的 Activity 上。不同 App 还缺一条共用的执行入口。

同一内存 Kernel 能用确定性 Runtime 跑完一次任务，返回 Run，并按顺序读到开始和终态事件。

## 边界与前置

本章范围是单进程执行、内存状态和 Fake Runtime。工具与授权由 K1 接入，事件落盘和重试由 K2 完成。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [P0](../../00-platform-model/v0/platform-model.md)

## 设计验收与交接

对同一个内存 Kernel 提交 `brief-1` 和 `failure`，读到序号 1–4 的开始与终态。以相同 ID 再提交 `brief-1` 会被拒绝，原 Run 保留。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
