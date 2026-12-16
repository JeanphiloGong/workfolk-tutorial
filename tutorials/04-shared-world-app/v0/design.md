# A0 Shared World 协作 · V0 设计

研究员和写作者共用一张工作台。写作者要等到简报交付、工作台腾出，才能开始自己的活动。

## 现有代码

复用 `World.dispatch`、`consumerActivity`、`exclusiveResource` 和 `DeterministicSourceTool`。`SharedWorldApp` 是唯一协调 World 和 Kernel 的调用方。

## 数据流与规则

World 拥有工作台、活动前置条件和领域产物。Kernel 拥有本次执行与工具 Artifact。`brief` 在 World 副本上启动 research 活动，再由 Fake 或 Pi Runtime 请求资料工具。首条日志未提交时不改变原 World。开始后，只有成功 Run 的输出与确认的 Artifact 一致才发布简报，否则提交失败状态。最后把工作台让给写作，按资源和产物条件同步 Activity、Writer 和阻塞原因，整体替换快照。

## 验收场景

写作先进入 `waiting`。有效资料产生 `tool.succeeded` 和同内容的领域简报，写作变为 `ready`，Writer 进入 `deciding`。缺少简报时，写作者即使持有工作台也要继续等待。运行中的活动不能通过等待和重新检查获得第二次执行。

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。

## 实施交接

运行仓库 `385e45f` 加上 K2 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/04-shared-world-app.md)
