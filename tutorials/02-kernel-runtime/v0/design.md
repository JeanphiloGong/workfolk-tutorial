# K1 Runtime 与副作用边界 · V0 设计

简报任务需要调用 `read_source`。工具是否允许由 Kernel 依据 App 声明和具体任务的批准记录判断，Pi 负责模型会话和工具调用循环。

## 现有代码

原型 `pi-controller.ts` 通过 `Agent` 和 `streamFn` 读取结构化回复，`tools.ts` 提供确定性本地工具。K1 用锁定的 Pi 1.4.0 运行注册工具，并让工具经 Kernel 执行。

## 数据流与规则

Runtime 发出工具名与 JSON 输入。Kernel 通过注册表取得 Capability，核对声明与 `appId + taskId + capability` 上下文匹配、批准尚未到期，然后记录 `tool.requested` 并调用工具。工具返回时记录 `tool.succeeded`，Artifact 用调用 ID 作为标识并继承输入产物 ID。未获授权记录 `tool.rejected`，工具抛错记录 `tool.failed`。一次 Pi 会话需要至少一个成功的注册工具结果才能交付简报。

## 验收场景

批准 `world/brief` 后，成功 Run 的工具实际调用一次。将相同批准用于 `other/brief` 时观察到拒绝事件与调用次数保持为 1。Pi 检查覆盖成功、缺少批准、工具错误和纯文本回复。没有批准时工具调用次数为零。

验证使用真实 Pi Agent 循环、固定模型流、内存事件和确定性工具。模型服务实连属于部署配置。

## 实施交接

运行仓库 `385e45f` 加上 K0 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/02-kernel-runtime.md)
