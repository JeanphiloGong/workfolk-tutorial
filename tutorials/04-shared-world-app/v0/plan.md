# apps/shared-world/V0

- id: apps/shared-world/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K2 的已重放改动
- files: [design.md]

## 目标与现状

World 原型可以分配活动和资源。K2 已有独立于 World 的通用执行日志。现在需要让两边对同一次研究使用一致的结果。

在 Shared World 中运行一次研究。写作者同时看到简报依赖和资源让渡，失败时可以看到研究中止。

## 边界与前置

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [K2](../../03-kernel-recovery/v1/03-kernel-recovery.md)

## 设计验收与交接

缺少简报时写作等待，交接成功后活动就绪且 Writer 进入 `deciding`。运行中的活动不能再次启动。首次写入失败允许重交，研究启动后若无法确认结果则不发布简报。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
