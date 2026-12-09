# A0 Shared World 协作 · V0 设计

研究员和写作者共用一张工作台。写作者要等到简报交付、工作台腾出，才能开始自己的活动。

## 现有代码

复用 `World.dispatch`、`consumerActivity`、`exclusiveResource` 和 `DeterministicSourceTool`。`SharedWorldApp` 是唯一协调 World 和 Kernel 的调用方。

## 数据流与规则

World 拥有工作台、活动前置条件和领域产物。Kernel 拥有本次执行与工具 Artifact。`brief` 启动 research 活动，接着用 Task 和 Tool 运行资料读取。成功后提交领域简报，再结束 research 并让渡工作台。`reserve_resource` 同时读取活动的资源与产物条件，因此研究失败时，工作台即使空出也无法让写作就绪。

## 验收场景

写作先进入 `waiting`。有效资料产生 `tool.succeeded` 和同内容的领域简报，工作台转到 writing，写作状态变为 `ready`。空来源产生失败轨迹，简报仍为空，写作保持等待。

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。

## 实施交接

运行仓库 `385e45f` 加上 K2 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/04-shared-world-app.md)
