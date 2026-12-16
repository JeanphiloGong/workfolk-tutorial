# K2 事件、检查点与恢复 · 接口

`new Kernel({ journal?, clock?, leaseMs? })` 可加载事件。`clock` 的单位为毫秒，默认 Lease 为 30 秒。`cancel(runId)` 关闭活动 Run 的结果提交边界。`retry(runId, agent, runtime, access?)` 继承原任务和作用域，返回新尝试。正在有效执行、已成功、已有重试和不可重做工具请求会拒绝。

`node dist/workfolk/kernel/replay-file.js <文件>` 输出 `{sequence, runs}`。格式 `version: 1` 包含 `events` 和 `{sequence,digest}`。`digest` 覆盖 JSON 事件数组，针对本地文件的完整性检查。父目录须预先创建，文件不存在时加载为空历史。默认 `new Kernel()` 只使用内存。`new Kernel({ journal: new FileJournal(path) })` 才会持久化事件。回放只重建 Run，不执行工具，也不恢复 App 的业务状态。

[设计与数据流](../v0/design.md) · [实施正文](03-kernel-recovery.md)
