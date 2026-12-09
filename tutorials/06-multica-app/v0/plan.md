# apps/multica/V0

- id: apps/multica/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A1 的已重放改动
- files: [design.md]

## 目标与现状

A1 已经让 App 声明命令和投影。交付 App 需要一条单独的状态机，区分 Agent 完成运行与维护者接受交付。

创建 Issue、分配执行者、生成可评审成果，并通过 Review Gate 完成交付。浏览器可执行完整流程。

## 边界与前置

本章使用本地项目、一条 Issue 和固定的演示角色。交付工具返回可核对的文本 Artifact，Host 中的角色由本机操作者扮演。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [A1](../../05-app-sdk/v1/05-app-sdk.md)

## 设计验收与交接

评审必须在有效交付后发生，非维护者被拒绝。一次要求修改后的新交付生成独立 Artifact，最终评审进入 `done`；旧帧保留第一次交付。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
