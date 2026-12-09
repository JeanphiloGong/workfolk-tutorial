# K2 事件、检查点与恢复 · V0 设计

简报工具已返回或者写入效果尚不确定时，执行进程可能中断。接手者先检查可确认的历史，再决定能否重开 Run。

## 现有代码

原型 `journal.ts` 和 `replay.ts` 展示按顺序校验状态的思路，其输入是 World Action。新 Kernel 的回放使用 K1 确认的执行事件。

## 数据流与规则

每次追加事件，`FileJournal` 在同一个文件中提交格式版本、完整有序事件和 Checkpoint 的长度及 SHA-256。提交成功后才推进内存状态。`replayRuns` 按序重建 Run 记录，读取入口没有 Runtime。Lease 截止前可提交结果或取消，过期或取消后的旧结果被丢弃。重试使用新 `attempt`，保留旧历史；凡曾请求不可重做的工具，由操作者检查效果后再决定后续操作。

## 验收场景

持久化一个失败 Run，启动新 Kernel 并重试成功，再用第二个 Node 进程核对两个 Run 和序号。模拟过期、迟到、取消后未知工具效果、截断、版本不匹配和 Checkpoint 不一致。

教学存储使用本地单写入者文件和原子替换。多写入者协调、电源故障持久性和外部副作用对账需要生产存储与工具协议。

## 实施交接

运行仓库 `385e45f` 加上 K1 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/03-kernel-recovery.md)
