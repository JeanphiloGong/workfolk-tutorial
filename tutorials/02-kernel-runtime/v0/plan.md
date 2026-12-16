# kernel/runtime-boundary/V0

- id: kernel/runtime-boundary/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K0 的已重放改动
- files: [design.md]

## 目标与现状

K0 可以运行脚本 Runtime，历史里只有 Run 的开始和结束。

授权调用产生请求、结果和带来源的 Artifact。拒绝保存在同一个 Run 的事件轨迹中。

## 边界与前置

验证使用真实 Pi Agent 循环、固定模型流、内存事件和确定性工具。模型服务实连属于部署配置。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [K0](../../01-kernel-execution/v1/01-kernel-execution.md)

## 设计验收与交接

批准 `world/brief` 后，成功 Run 的工具实际调用一次。将相同批准用于 `other/brief` 时观察到拒绝事件与调用次数保持为 1。Pi 检查覆盖成功、缺少批准、工具错误和纯文本回复。没有批准时工具调用次数为零。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
