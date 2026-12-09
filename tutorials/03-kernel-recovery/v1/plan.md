# kernel/recovery/V1

- id: kernel/recovery/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 K1 的已重放改动
- files: [03-kernel-recovery.md, api.md]

## 可观察结果

K1 的授权、请求和结果事件只保存在内存中。

持久化有完整性标记的事件，第二个进程可还原 Run，安全的失败或过期任务可以创建新尝试。

## 范围和依赖

教学存储使用本地单写入者文件和原子替换。多写入者协调、电源故障持久性和外部副作用对账需要生产存储与工具协议。

[本地 V0 设计](../v0/design.md) · [K1](../../02-kernel-runtime/v1/02-kernel-runtime.md)

## 实施目标与接口

`src/workfolk/kernel/model.ts`、`src/workfolk/kernel/journal.ts`、`src/workfolk/kernel/execution.ts`、`src/workfolk/kernel/replay-file.ts`、`tests/test_k2_recovery.mjs`、`tests/run.mjs`。

新增 `FileJournal`、`replayRuns`、`Kernel.cancel`、`Kernel.retry` 和文件回放入口。 [接口](api.md)

## 实施和验收顺序

1. 提交事件并用独立进程恢复执行事实。运行 `node --experimental-strip-types tests/test_k2_recovery.mjs`，核对输出 `K2 independent replay and recovery passed`。

持久化一个失败 Run，启动新 Kernel 并重试成功，再用第二个 Node 进程核对两个 Run 和序号。模拟过期、迟到、取消后未知工具效果、截断、版本不匹配和 Checkpoint 不一致。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

A0 把活动规则留在 World，使用本章的 Kernel 执行工具并引用确认事件。 [A0 计划](../../04-shared-world-app/plan.md) [实施正文](03-kernel-recovery.md)
