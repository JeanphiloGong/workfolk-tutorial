# A2 Multica-style Issue 交付 · V0 设计

Handbook 项目有一项上手说明需要补齐。维护者把 Issue 交给 Writer，收到执行证据后决定接受或要求修改。

## 现有代码

从 A1 的 `AppPackage`、`ScopedRun`、`AppHost.submit` 和 `localServer` 接入，Kernel 保持通用。项目与 Issue 保存在 App 实例中。

## 数据流与规则

`create` 建立 Issue，`assign` 绑定 Writer。`deliver` 启动一次 Task 并调用声明过的 `prepare-note`，成功后保留工具 Artifact 和 Agent 身份。Review Gate 要求状态为待评审且存在证据，维护者选择接受或待修改。待修改可以再交付，新的 Task 和 Artifact 与旧帧同时保留。

## 验收场景

评审必须在有效交付后发生，非维护者被拒绝。一次要求修改后的新交付生成独立 Artifact，最终评审进入 `done`；旧帧保留第一次交付。

本章使用本地项目、一条 Issue 和固定的演示角色。交付工具返回可核对的文本 Artifact，Host 中的角色由本机操作者扮演。

## 实施交接

运行仓库 `385e45f` 加上 A1 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/06-multica-app.md)
