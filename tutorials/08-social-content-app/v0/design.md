# A4 Social Content Brief 与草稿 · V0 设计

编辑填写主题、受众和资料原文。研究员先交付来源，编辑确认后写作者才能生成并交付一份本地草稿。

## 现有代码

沿用 `adapters/social-media.ts` 的 `SocialBrief`、`DeterministicSourceTool`、A1 的 `ScopedRun` 和 A2 的表单客户端。草稿的输入关系由 K1 记录。

## 数据流与规则

`brief` 保存来源，`research` 保存成功的 Tool Artifact。`confirm` 只接受已有的研究。`draft` 将该 Artifact 的值和 ID 作为 Task 输入与 `inputArtifactIds`，工具只生成本地文本。`review` 接受草稿。资料读取失败时保留错误，用户可以修正 Brief 并产生新研究 Task。

## 验收场景

空来源记录 `tool.failed` 且草稿生成停止；有效研究在明确确认前仍拒绝写作；确认后的草稿带有实际研究 Artifact ID，评审后投影标记完成。

研究读取随 Brief 提供的本地文本。草稿保存在 App 内存和 Kernel 工具事件中。发布与真实平台账号授权归现有社交应用。

## 实施交接

运行仓库 `385e45f` 加上 A3 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/08-social-content-app.md)
