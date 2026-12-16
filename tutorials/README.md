# 教程路线图

从一次 Kernel 执行开始，逐步加入授权、恢复、App 注册和浏览器界面。五个业务 App 最终共用一个 Host 与 Kernel，E0 再安装速记和 App Builder 来验证升级与回滚。

| 阶段 | 计划 | 正文 | 读者完成后可以验证 |
| --- | --- | --- | --- |
| P0 | [平台模型](00-platform-model/plan.md) | [设计](00-platform-model/v0/platform-model.md) | 沿着一次 New World 决策判断对象的归属 |
| K0 | [执行核心](01-kernel-execution/plan.md) | [实施](01-kernel-execution/v1/01-kernel-execution.md) | 运行 Task，核对 Run、Session 和终态事件 |
| K1 | [Runtime 和工具](02-kernel-runtime/plan.md) | [实施](02-kernel-runtime/v1/02-kernel-runtime.md) | 在 Pi 工具循环中核对批准、拒绝和 Artifact |
| K2 | [日志与恢复](03-kernel-recovery/plan.md) | [实施](03-kernel-recovery/v1/03-kernel-recovery.md) | 从独立进程回放日志、重试并观察迟到结果 |
| A0 | [Shared World](04-shared-world-app/plan.md) | [实施](04-shared-world-app/v1/04-shared-world-app.md) | 验证 Pi 简报交接、拒绝启动和日志失败后的状态 |
| A1 | [App SDK 与 Host](05-app-sdk/plan.md) | [实施](05-app-sdk/v1/05-app-sdk.md) | 从控制室提交简报、处理冲突与回看旧帧 |
| A2 | [Multica-style](06-multica-app/plan.md) | [实施](06-multica-app/v1/06-multica-app.md) | 分配 Issue、交付和评审 |
| A3 | [Orca-style](07-orca-app/plan.md) | [实施](07-orca-app/v1/07-orca-app.md) | 批准临时 Worktree、查看 diff 并清理 |
| A4 | [Social Content](08-social-content-app/plan.md) | [实施](08-social-content-app/v1/08-social-content-app.md) | 确认来源后生成可追溯草稿 |
| NW | [New World](09-new-world-app/plan.md) | [实施](09-new-world-app/v1/09-new-world-app.md) | 在预算内选择能源政策并推进一个季度 |
| E0 | [Registry 与 App Builder](08-extensibility/plan.md) | [实施](08-extensibility/v1/08-extensibility.md) | 核对升级效果、旧实例失效和日志重启行为 |

## 在同一个工作副本中复现

```text
P0 → K0 → K1 → K2 → A0 → A1 → A2 → A3 → A4 → NW → E0
```

从 K0 的 `workfolk@385e45f` 开始，使用 Node.js 22.19.0 或更高版本。每章依赖上一章已经通过的改动。A2、A3、A4 和 NW 业务上都依赖 A1，正文按顺序追加 App 注册、路由和测试入口。完成相应阶段后用该章的读者检查核对结果，再进入下一章。 [K0 起点](01-kernel-execution/v1/01-kernel-execution.md#起点)

A1 之后，`npm run build && npm run host` 启动本机控制室。浏览器地址为 `http://127.0.0.1:4173/`。默认重启会清空执行事件和投影。E0 可设置 `WORKFOLK_JOURNAL` 保留执行事件，七个 App 的集成检查显式使用文件日志。完整重放后 `npm test` 应有 20 项通过。 [E0 验收](08-extensibility/v1/08-extensibility.md#回归与交接)

旧路线的版本正文已移除，模块级入口跳转到新阶段。原型代码仍是本教程的起始基线。
