# A3 Orca-style Goal 与 Worktree · V0 设计

一个 Goal 要求补齐操作手册。Coordinator 给 Worker 一项任务，操作者批准创建临时工作树，在页面核对 diff 后再批准清理。

## 现有代码

沿用 A1 的 `AppHost` 与 `ScopedRun`、A2 的表单客户端和 K1 的审批。`orcaPackage(tempParent)` 将 Git 和文件系统调用限制在这次工具自行创建的临时目录。

## 数据流与规则

`plan` 通过 Coordinator Run 生成 WorkerTask。`execute` 将用户确认映射为 `worktree.create` Approval，工具在临时仓库完成提交并记录 diff。`review` 接受当前 Artifact。`cleanup` 需要新的 `worktree.cleanup` Approval，核对工作树 HEAD 和状态后执行 Git 的工作树移除并删除这次临时仓库。清理结果携带已审查 Artifact ID。

## 验收场景

未批准建立工作树时临时根目录保持空。实际工作树只有 Worker 的手册改动，主目录内容保留。未审查、缺审批和审查后另有改动都拒绝清理。获准的清理保留 diff 和输入关系。

本章用 Git 自建仓库与 detached worktree，固定写入 `guide.md`。手动演练结束前在页面完成工作树清理。真实项目接入还需要仓库写入、分支和产物保留策略。

## 实施交接

运行仓库 `385e45f` 加上 A2 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/07-orca-app.md)
