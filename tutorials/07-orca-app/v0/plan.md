# apps/orca/V0

- id: apps/orca/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A2 的已重放改动
- files: [design.md]

## 目标与现状

A2 展示交付证据如何触发评审。涉及文件系统时，执行和清理分别需要明确批准，还要核对清理对象仍对应已审查的结果。

完成 Goal、Coordinator、WorkerTask、Worktree diff、审查和清理。从两条工具调用记录看到各自的批准和产物。

## 边界与前置

本章用 Git 自建仓库与 detached worktree，固定写入 `guide.md`。手动演练结束前在页面完成工作树清理。真实项目接入还需要仓库写入、分支和产物保留策略。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [A2](../../06-multica-app/v1/06-multica-app.md)

## 设计验收与交接

未批准建立工作树时临时根目录保持空。实际工作树只有 Worker 的手册改动，主目录内容保留。未审查、缺审批和审查后另有改动都拒绝清理。获准的清理保留 diff 和输入关系。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
