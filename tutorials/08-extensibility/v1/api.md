# E0 多 App 集成、Registry 与 App Builder · 接口

`upgrade(pkg, expectedRevision, proposalId?)` 要求目标已安装、可导出状态且候选版本更高，返回 `app.upgraded` 帧。提供的 `proposalId` 进入该帧。候选包的 `open` 接收 `previousState` 副本。`rollback(id, expectedRevision)` 用升级前的包和快照重新安装一次，`uninstall(id, expectedRevision)` 移除实例和帧。两者都校验当前 revision。`ScopedRun` 只允许当前挂载实例发起新 Run，未挂载或已失效时拒绝并返回 409。

`quick-notes` 提供 `add(text)`。`app-builder` 提供 `propose({prefix})` 和 `activate({proposalId,approval:'approved'})`。从 `projection.proposal` 读取提案、候选版本、基准 revision、测试结果和升级结果。

| `activated` | 如何处理 |
| --- | --- |
| `false` | 尚未生效。缺批准可补充批准，基准过期须重新提案。 |
| `true` | 速记历史确认这次升级生效过。若 `error` 提示核对日志，检查执行事件，不能重做升级。当前版本另查 `current`。 |
| `null` | 目标历史不足，无法判定。保留当前提案，拒绝再次激活或覆盖提案，交由操作者核对。 |

`WORKFOLK_JOURNAL` 可指定单写入者的事件文件。未设置时 Kernel 使用内存；设置后也只恢复执行事件和 Run，不恢复 App 数据、安装版本或帧。

[设计与数据流](../v0/design.md) · [实施正文](08-extensibility.md)
