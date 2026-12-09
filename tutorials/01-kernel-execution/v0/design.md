# K0 Kernel 执行核心 · V0 设计

研究协调者提交一项文本简报任务。脚本 Runtime 返回文本时，调用方能核对哪个 Agent 执行了它，Runtime 抛错时能看到失败原因。

## 现有代码

原型 `src/workfolk/model.ts` 定义 JSON 值，`world.ts` 展示如何让一次操作产生确认事件，`tests/run.mjs` 是现有回归入口。

## 数据流与规则

App 传入带 `appId` 和 `workflowId` 的 `Task`。Kernel 为具体尝试建立 `Run`，`Session` 关联 Agent 与 Runtime。Runtime 获取输入和会话，返回 JSON 或抛出错误。Kernel 生成 `run.started`，随后写入唯一一个 `run.succeeded` 或 `run.failed`。同一个 App 的任务 ID 在第一个尝试中只使用一次，跨 App 的同名任务独立。Runtime 身份不匹配或重复提交在分配状态前拒绝。

## 验收场景

对同一个内存 Kernel 提交 `brief-1` 和 `failure`，读到序号 1–4 的开始与终态。以相同 ID 再提交 `brief-1` 会被拒绝，原 Run 保留。

本章范围是单进程执行、内存状态和 Fake Runtime。工具与授权由 K1 接入，事件落盘和重试由 K2 完成。

## 实施交接

运行仓库 `385e45f`。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/01-kernel-execution.md)
