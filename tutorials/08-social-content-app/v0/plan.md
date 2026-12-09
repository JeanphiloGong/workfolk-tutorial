# apps/social-content/V0

- id: apps/social-content/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A3 的已重放改动
- files: [design.md]

## 目标与现状

已有 Social Brief 和确定性资料工具。此前它们用于 World 原型；这一章用已注册的内容 App 承接简报、证据和编辑确认。

同一个 Brief 可以在浏览器完成研究、确认、草稿和评审，草稿 Artifact 能追溯来源。

## 边界与前置

研究读取随 Brief 提供的本地文本。草稿保存在 App 内存和 Kernel 工具事件中。发布与真实平台账号授权归现有社交应用。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [A3](../../07-orca-app/v1/07-orca-app.md)

## 设计验收与交接

空来源记录 `tool.failed` 且草稿生成停止；有效研究在明确确认前仍拒绝写作；确认后的草稿带有实际研究 Artifact ID，评审后投影标记完成。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
