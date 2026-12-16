# apps/new-world/V0

- id: apps/new-world/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A4 的已重放改动
- files: [design.md]

## 目标与现状

Shared World 已证明活动协作，A1 到 A4 验证了同一底座能接不同领域。现在需要把 P0 的 Role、Actor 和决策模型接成一个可玩的季度。

在浏览器征求财政建议、提交合法政策，看到第 2 季度的预算和供需。角色无权或超预算时保留旧季度。

## 边界与前置

教学场景覆盖一个虚构国家、两个角色、三项民用能源政策和一次季度结算。角色由本机操作者与脚本扮演。完整模拟的角色系统、外交和长期周期需要后续场景设计。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [A4](../../08-social-content-app/v1/08-social-content-app.md)

## 设计验收与交接

Host 接口核对缺少建议、错误角色和超支均不会创建决策 Run。浏览器使用固定角色，验证超支拒绝和合法结算。选择民用储备后进入第 2 季度，缺口为 0，建议仍标明第 1 季度。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
