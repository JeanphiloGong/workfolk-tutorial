# kernel/runtime-boundary/V1

- id: kernel/runtime-boundary/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K0 的已重放改动
- files: [02-kernel-runtime.md, api.md]

## 可观察结果

K0 可以运行脚本 Runtime，历史里只有 Run 的开始和结束。

授权调用产生请求、结果和带来源的 Artifact。拒绝保存在同一个 Run 的事件轨迹中。

## 范围和依赖

验证使用真实 Pi Agent 循环、固定模型流、内存事件和确定性工具。模型服务实连属于部署配置。

[本地 V0 设计](../v0/design.md) · [K0](../../01-kernel-execution/v1/01-kernel-execution.md)

## 实施目标与接口

`src/workfolk/kernel/model.ts`、`src/workfolk/kernel/execution.ts`、`tests/test_k1_tools.mjs`、`src/workfolk/kernel/pi-runtime.ts`、`tests/pi-source-fixture.mjs`、`tests/test_k1_pi_runtime.mjs`、`tests/run.mjs`。

`Kernel.run` 新增 `ToolAccess`，`RuntimeContext` 提供 `callTool`，`piSourceRuntime` 暴露 Pi 入口。 [接口](api.md)

## 实施和验收顺序

1. 把工具授权写入同一条 Run 轨迹。运行 `node --experimental-strip-types tests/test_k1_tools.mjs`，核对输出 `K1 tool authorization passed`。
2. 使用 Pi 的真实工具循环交付简报。运行 `node --experimental-strip-types tests/test_k1_pi_runtime.mjs`，核对输出 `K1 Pi tool loop passed`。

批准 `world/brief` 后，成功 Run 的工具实际调用一次。将相同批准用于 `other/brief` 时观察到拒绝事件与调用次数保持为 1。Pi 检查覆盖成功工具结果、缺批准且零调用、工具错误和纯文本回复。A0 复用离线消息夹具验证领域交接。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

K2 持久化工具请求和结果，在重启时据此判断能否安全继续。 [K2 计划](../../03-kernel-recovery/plan.md) [实施正文](02-kernel-runtime.md)
