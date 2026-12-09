# apps/social-content/V1

- id: apps/social-content/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A3 的已重放改动
- files: [08-social-content-app.md, api.md]

## 可观察结果

已有 Social Brief 和确定性资料工具。此前它们用于 World 原型；这一章用已注册的内容 App 承接简报、证据和编辑确认。

同一个 Brief 可以在浏览器完成研究、确认、草稿和评审，草稿 Artifact 能追溯来源。

## 范围和依赖

研究读取随 Brief 提供的本地文本。草稿保存在 App 内存和 Kernel 工具事件中。发布与真实平台账号授权归现有社交应用。

[本地 V0 设计](../v0/design.md) · [A3](../../07-orca-app/v1/07-orca-app.md)

## 实施目标与接口

`src/workfolk/apps/social-content.ts`、`tests/test_a4_social_content.mjs`、`tests/run.mjs`、`src/workfolk/host/start.ts`、`src/workfolk/host/local.ts`、`control-room/index.html`、`control-room/content.html`、`control-room/content.js`。

新增 `socialContentPackage` 的 `brief`、`research`、`confirm`、`draft`、`review` 及 `/content`。 [接口](api.md)

## 实施和验收顺序

1. 从可追溯资料生成本地草稿。运行 `node --experimental-strip-types tests/test_a4_social_content.mjs`，核对输出 `A4 confirmed research, linked draft and failed source passed`。
2. 让编辑在内容工作台核对来源。运行 `npm run build`，核对内容 App 的注册与入口通过构建。

空来源记录 `tool.failed` 且草稿生成停止；有效研究在明确确认前仍拒绝写作；确认后的草稿带有实际研究 Artifact ID，评审后投影标记完成。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

NW 将同一个 SDK 接到 New World 的角色决策和季度结算。 [NW 计划](../../09-new-world-app/plan.md) [实施正文](08-social-content-app.md)
