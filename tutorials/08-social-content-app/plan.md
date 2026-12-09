# A4 Social Content Brief 与草稿

- id: apps/social-content
- kind: leaf
- mode: backend

同一个 Brief 可以在浏览器完成研究、确认、草稿和评审，草稿 Artifact 能追溯来源。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/social-content/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/social-content/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/08-social-content-app.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 A3 的已重放改动。沿用 `adapters/social-media.ts` 的 `SocialBrief`、`DeterministicSourceTool`、A1 的 `ScopedRun` 和 A2 的表单客户端。草稿的输入关系由 K1 记录。

前置章节 [A3](../07-orca-app/v1/07-orca-app.md)。

NW 将同一个 SDK 接到 New World 的角色决策和季度结算。 [NW 计划](../09-new-world-app/plan.md)
