# apps/orca/V1

- id: apps/orca/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A2 的已重放改动
- files: [07-orca-app.md, api.md]

## 可观察结果

A2 展示交付证据如何触发评审。涉及文件系统时，执行和清理分别需要明确批准，还要核对清理对象仍对应已审查的结果。

完成 Goal、Coordinator、WorkerTask、Worktree diff、审查和清理。从两条工具调用记录看到各自的批准和产物。

## 范围和依赖

本章用 Git 自建仓库与 detached worktree，固定写入 `guide.md`。手动演练结束前在页面完成工作树清理。真实项目接入还需要仓库写入、分支和产物保留策略。

[本地 V0 设计](../v0/design.md) · [A2](../../06-multica-app/v1/06-multica-app.md)

## 实施目标与接口

`src/workfolk/apps/orca.ts`、`tests/test_a3_worktree.mjs`、`tests/run.mjs`、`src/workfolk/host/start.ts`、`src/workfolk/host/local.ts`、`control-room/index.html`、`control-room/room.css`、`control-room/worktree.html`、`control-room/worktree.js`。

新增 `orcaPackage(tempParent)` 和 `plan`、`execute`、`review`、`cleanup` 命令，页面路径 `/worktrees`。 [接口](api.md)

## 实施和验收顺序

1. 运行受批准的临时工作树并审查差异。运行 `node --experimental-strip-types tests/test_a3_worktree.mjs`，核对输出 `A3 temporary worktree approval, diff review and cleanup passed`。
2. 从 Goal 页面审批两次文件系统动作。运行 `npm run build`，核对工作树 App 的注册和静态资源路由通过构建。

未批准建立工作树时临时根目录保持空。实际工作树只有 Worker 的手册改动，主目录内容保留。未审查、缺审批或清理范围内有额外改动都拒绝删除。分别向 Worker、主仓库、Git 元数据目录和临时根目录加入文件，核对原文件仍在，移除测试文件后才能成功清理。获准的清理保留 diff 和输入关系。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

A4 用 Kernel Artifact 的输入关系串起研究与草稿。 [A4 计划](../../08-social-content-app/plan.md) [实施正文](07-orca-app.md)
