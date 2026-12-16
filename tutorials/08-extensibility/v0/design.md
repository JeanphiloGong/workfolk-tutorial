# E0 多 App 集成、Registry 与 App Builder · V0 设计

多个业务 App 共同运行后，用速记 App 验证新包可以直接安装。App Builder 生成一个标签改动，跑过迁移检查并经操作者批准后才升级。升级后的历史和回滚前的笔记都可核对。

## 现有代码

沿用 `AppHost` 的安装作用域、命令 revision 和帧历史。沿用 K2 `FileJournal` 验收重启读取。Registry 和 App Builder 都在 Kernel 外实现。

## 数据流与规则

Registry 的 `upgrade` 检查目标 revision 和版本，先建立候选包并生成有效投影，再切换活动实例。`rollback` 用旧包和升级前快照创建新实例，`uninstall` 移除当前包并保留 revision 下界。只有当前实例的 `ScopedRun` 可以启动新任务，回滚不恢复旧回调的权限。

`propose` 通过 Agent 产生模板标签并实际试跑一次升级。`activate` 检查提案 ID，向 Kernel 请求一次 `app.upgrade`。工具以提案创建时的目标 revision 升级速记；目标期间有新数据则拒绝安装旧提案。Builder 从速记升级帧核对提案 ID、版本与 revision。执行日志不完整时仍能确认已发生的变更；升级历史丢失时停止重试并提示核对。

## 验收场景

七个 App 共用同一个 Kernel。未批准、提案 ID 不匹配和目标 revision 过期都不能升级。升级后核对目标帧，证据不足则停止重试。回滚恢复升级前快照，旧实例不可再启动 Run。进程内重装后旧 revision 被拒绝，显式使用同一文件日志时重开 Kernel 可读取卸载前事件。

Registry 只管理当前进程已加载的本地 TypeScript 包。速记版本共用字符串数组，通过状态快照迁移；单步回滚恢复升级前状态。Builder 只接受速记标签修改，候选测试在独立内存 Host 运行。生产包分发、签名、通用代码生成与 App 数据持久化需要对应的后续实现。

## 实施交接

运行仓库 `385e45f` 加上 NW 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/08-extensibility.md)
