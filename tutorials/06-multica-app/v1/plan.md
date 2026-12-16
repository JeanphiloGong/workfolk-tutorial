# apps/multica/V1

- id: apps/multica/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A1 的已重放改动
- files: [06-multica-app.md, api.md]

## 可观察结果

A1 已经让 App 声明命令和投影。交付 App 需要一条单独的状态机，区分 Agent 完成运行与维护者接受交付。

创建 Issue、分配执行者、生成可评审成果，并通过 Review Gate 完成交付。浏览器可执行完整流程。

## 范围和依赖

本章使用本地项目、一条 Issue 和固定的演示角色。交付工具返回可核对的文本 Artifact，Host 中的角色由本机操作者扮演。

[本地 V0 设计](../v0/design.md) · [A1](../../05-app-sdk/v1/05-app-sdk.md)

## 实施目标与接口

`src/workfolk/apps/multica.ts`、`tests/test_a2_issue_delivery.mjs`、`tests/run.mjs`、`src/workfolk/host/start.ts`、`src/workfolk/host/local.ts`、`control-room/index.html`、`control-room/room.css`、`control-room/app-client.js`、`control-room/issue.html`、`control-room/issue.js`。

新增 `multicaPackage` 的 `create`、`assign`、`deliver`、`review` 和 `/issues`。 [接口](api.md)

## 实施和验收顺序

1. 用 Issue 规则包住一次 Agent 交付。运行 `node --experimental-strip-types tests/test_a2_issue_delivery.mjs`，核对输出 `A2 assignment, delivery artifact and review gate passed`。
2. 在控制室接入 Issue 页面。运行 `npm run build`，核对 Issue App 的注册与所有 TypeScript 入口一起编译。

评审必须在有效交付后发生，非维护者被拒绝。一次要求修改后的新交付生成独立 Artifact，最终评审进入 `done`；旧帧保留第一次交付。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

A3 使用同一个 App SDK，将执行门槛换成 Worktree 的创建、审查与清理。 [A3 计划](../../07-orca-app/plan.md) [实施正文](06-multica-app.md)
