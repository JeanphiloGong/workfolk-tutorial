# kernel/execution-core/V1

- id: kernel/execution-core/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f`
- files: [01-kernel-execution.md, api.md]

## 可观察结果

原型把执行记录绑定在 World 的 Activity 上。不同 App 还缺一条共用的执行入口。

同一内存 Kernel 能用确定性 Runtime 跑完一次任务，返回 Run，并按顺序读到开始和终态事件。

## 范围和依赖

先检查 Node.js 至少为 22.19.0，再在学习副本中同步 `package.json` 和锁文件的最低版本。本章范围是单进程执行、内存状态和 Fake Runtime。工具与授权由 K1 接入，事件落盘和重试由 K2 完成。

[本地 V0 设计](../v0/design.md) · [平台模型](../../00-platform-model/v0/platform-model.md)

## 实施目标与接口

`src/workfolk/kernel/model.ts`、`src/workfolk/kernel/execution.ts`、`src/workfolk/kernel/fake-runtime.ts`、`tests/test_k0_kernel.mjs`、`tests/run.mjs`、`tsconfig.json`、`.gitignore`、`src/workfolk/world.ts`、`package.json`、`package-lock.json`。

新增 `Kernel.run`、`Kernel.history`、`Runtime` 和 `fakeRuntime`。 [接口](api.md)

## 实施和验收顺序

1. 执行一次简报任务并留下终态。运行 `node --experimental-strip-types tests/test_k0_kernel.mjs`，核对输出 `K0 kernel execution passed`。
2. 生成可直接运行的 JavaScript 构建产物。运行 `npm run build && node --input-type=module -e "import { Kernel } from './dist/workfolk/kernel/execution.js'; if (new Kernel().history().length) process.exit(1)"`，核对生成 `dist/workfolk/kernel/execution.js`，Node 加载成功。

对同一个内存 Kernel 提交 `brief-1` 和 `failure`，读到序号 1–4 的开始与终态。以相同 ID 再提交 `brief-1` 会被拒绝，原 Run 保留。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

K1 沿用 Run 和 Session，在 Runtime 上下文中增加受控工具调用。 [K1 计划](../../02-kernel-runtime/plan.md) [实施正文](01-kernel-execution.md)
