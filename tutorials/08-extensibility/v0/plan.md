# platform/extensibility/V0

- id: platform/extensibility/V0
- kind: design
- mode: backend
- baseline: 运行仓库 `385e45f` 加上 NW 的已重放改动
- files: [design.md]

## 目标与现状

A1 的注册表负责安装和分发命令。先前示例已验证不同业务流。现在需要验证一个 App 能独立升级、回滚或卸载，Kernel 事件和其他 App 的状态仍可读取。

在同一个 Host 安装七个 App，完整运行既有流程，并跑通一个经过测试与审批的速记升级、回滚、卸载与重新安装。

## 边界与前置

Registry 只管理当前进程已加载的本地 TypeScript 包。速记版本共用字符串数组，通过状态快照迁移；单步回滚恢复升级前状态。Builder 只接受速记标签修改，候选测试在独立内存 Host 运行。生产包分发、签名、通用代码生成与 App 数据持久化需要对应的后续实现。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [NW](../../09-new-world-app/v1/09-new-world-app.md)

## 设计验收与交接

七个 App 共用同一个 Kernel。未批准、提案 ID 不匹配和目标 revision 过期都不能升级。升级后核对目标帧，证据不足则停止重试。回滚恢复升级前快照，旧实例不可再启动 Run。进程内重装后旧 revision 被拒绝，显式使用同一文件日志时重开 Kernel 可读取卸载前事件。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
