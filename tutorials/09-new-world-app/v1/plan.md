# apps/new-world/V1

- id: apps/new-world/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 A4 的已重放改动
- files: [09-new-world-app.md, api.md]

## 可观察结果

Shared World 已证明活动协作，A1 到 A4 验证了同一底座能接不同领域。现在需要把 P0 的 Role、Actor 和决策模型接成一个可玩的季度。

在浏览器征求财政建议、提交合法政策，看到第 2 季度的预算和供需。角色无权或超预算时保留旧季度。

## 范围和依赖

教学场景覆盖一个虚构国家、两个角色、三项民用能源政策和一次季度结算。角色由本机操作者与脚本扮演。完整模拟的角色系统、外交和长期周期需要后续场景设计。

[本地 V0 设计](../v0/design.md) · [A4](../../08-social-content-app/v1/08-social-content-app.md)

## 实施目标与接口

`src/workfolk/apps/new-world.ts`、`tests/test_nw_energy_quarter.mjs`、`tests/run.mjs`、`src/workfolk/host/start.ts`、`src/workfolk/host/local.ts`、`control-room/index.html`、`control-room/new-world.html`、`control-room/new-world.js`。

新增 `newWorldPackage`、`advise`、`decide` 和 `/new-world`。 [接口](api.md)

## 实施和验收顺序

1. 把 Role、Actor 和 Agent 串进季度结算。运行 `node --experimental-strip-types tests/test_nw_energy_quarter.mjs`，核对输出 `NW energy decision, role and budget boundaries passed`。
2. 在 New World 页面完成一次决策。运行 `npm run build`，核对 New World 页面所用 App Package 随 Host 构建。

Host 接口检查未取得建议、错误角色（403）和超支（409）均不会创建决策 Run。页面固定角色，演练超预算拒绝后再选择民用储备。进入第 2 季度后供电缺口为 0，建议标注 `adviceQuarter` 为第 1 季度，回放仍能看到第 1 季度。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

E0 把这个 App 与四个验证 App 一起安装，再用一项新 App 的升级证明生命周期独立。 [E0 计划](../../08-extensibility/plan.md) [实施正文](09-new-world-app.md)
