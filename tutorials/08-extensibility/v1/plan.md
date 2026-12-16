# platform/extensibility/V1

- id: platform/extensibility/V1
- kind: implementation
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 NW 的已重放改动
- files: [08-extensibility.md, api.md]

## 可观察结果

A1 的注册表负责安装和分发命令。先前示例已验证不同业务流。现在需要验证一个 App 能独立升级、回滚或卸载，Kernel 事件和其他 App 的状态仍可读取。

在同一个 Host 安装七个 App，完整运行既有流程，并跑通一个经过测试与审批的速记升级、回滚、卸载与重新安装。

## 范围和依赖

Registry 只管理当前进程已加载的本地 TypeScript 包。速记版本共用字符串数组，通过状态快照迁移；单步回滚恢复升级前状态。Builder 只接受速记标签修改，候选测试在独立内存 Host 运行。生产包分发、签名、通用代码生成与 App 数据持久化需要对应的后续实现。

[本地 V0 设计](../v0/design.md) · [NW](../../09-new-world-app/v1/09-new-world-app.md)

## 实施目标与接口

`src/workfolk/app-sdk/host.ts`、`src/workfolk/apps/quick-notes.ts`、`src/workfolk/apps/app-builder.ts`、`src/workfolk/host/start.ts`、`tests/test_e0_platform.mjs`、`tests/test_e0_boundaries.mjs`、`tests/run.mjs`。

新增 `AppHost.upgrade`、`rollback`、`uninstall`、`AppInstance.exportState`、`notesPackage`、`appBuilderPackage`。升级帧可带 `proposalId`，Builder 以 `activated` 区分已生效、未生效和待核对。`WORKFOLK_JOURNAL` 控制执行日志是否落盘。 [接口](api.md)

## 实施和验收顺序

1. 实现安装、导出、升级、回滚和卸载。运行 `npm run build`，核对既有 App 可以继续通过 SDK 编译，速记 App 实现版本状态导出。
2. 用 Builder 提案测试、批准和集成日志验证生命周期。运行 `node --experimental-strip-types tests/test_e0_platform.mjs`，核对输出 `E0 seven Apps, tested upgrade, approval, rollback and retained journal passed`。
3. 运行 `node --experimental-strip-types tests/test_e0_boundaries.mjs`，核对输出 `E0 scoped runs and upgrade reconciliation passed`。再对照默认启动和文件模式下的重启结果。

七个 App 共用有序日志。未批准、提案 ID 不匹配和目标 revision 过期都不能升级。升级后租约到期或写入失败时按提案核对真实效果，历史不足则禁止再次激活。回滚以新实例恢复升级前快照。升级、回滚、卸载及重装后旧回调不能创建 Run；已开始的 Run 可结束。重装后笔记为空、旧 revision 被拒绝，显式文件模式可在重启后读取卸载前事件。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

最终验收依赖 P0 已声明的对象边界和所有教程的 reader check。依次从路线图和 K0 基线进入即可复现。 [教程路线图](../../README.md) [实施正文](08-extensibility.md)
