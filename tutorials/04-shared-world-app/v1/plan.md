# apps/shared-world/V1

- id: apps/shared-world/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K2 的已重放改动
- files: [04-shared-world-app.md, api.md]

## 可观察结果

World 原型可以分配活动和资源。K2 已有独立于 World 的通用执行日志。现在需要让两边对同一次研究使用一致的结果。

在 Shared World 中运行一次研究。写作者同时看到简报依赖和资源让渡，失败时可以看到研究中止。

## 范围和依赖

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。

[本地 V0 设计](../v0/design.md) · [K2](../../03-kernel-recovery/v1/03-kernel-recovery.md)

## 实施目标与接口

`src/workfolk/world.ts`、`src/workfolk/controllers.ts`、`src/workfolk/apps/shared-world.ts`、`tests/test_a0_shared_world_app.mjs`、`tests/test_a0_boundaries.mjs`、`tests/run.mjs`。

新增 `SharedWorldApp(run, instanceId, runtime?)`、`snapshot()` 和 `brief(source)`。`runtime` 可注入 K1 的 Pi Runtime；默认 Fake Runtime 仍用于确定性主流程。World 拒绝 Action 时不调用工具，同一 Activity 至多一个活动 Execution，Kernel Journal 首次写入失败时 World 保持原状态。 [接口](api.md)

## 实施和验收顺序

1. 把资料工具结果送到等待中的写作活动，并核对 Writer 的状态与阻塞原因。运行 `node --experimental-strip-types tests/test_a0_shared_world_app.mjs`，核对输出 `A0 Shared World briefing and handoff passed`。
2. 运行 `node --experimental-strip-types tests/test_a0_boundaries.mjs`，核对输出 `A0 World action guards, Pi handoff and journal failure boundary passed`。

写作先进入 `waiting`。有效资料产生 `tool.succeeded` 和同内容的领域简报，工作台转到 writing，写作状态变为 `ready` 且 Writer 进入 `deciding`。空来源产生失败轨迹，简报仍为空，写作保持等待并标记缺失产物。复用 K1 消息验证 Pi 交接。拒绝启动不调用工具，重复启动不增加预算用量。首写失败可重交；终态写入失败时不能发布或再次启动。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

A1 把 Shared World 注册为 App Package，将私有 World 快照映射成 Host 控制室可读取的投影。 [A1 计划](../../05-app-sdk/plan.md) [实施正文](04-shared-world-app.md)
