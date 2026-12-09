# E0 多 App 集成、Registry 与 App Builder · 接口

`upgrade(pkg, expectedRevision)` 要求 App 已安装、有状态导出入口、版本变大，返回新版本帧。候选 App 的 `open` 接受 `previousState` 副本。`rollback(id,expectedRevision)` 恢复一次历史版本，`uninstall(id,expectedRevision)` 移除安装实例。两者都校验当前 revision。\n\n`quick-notes` 提供 `add(text)`。`app-builder` 提供 `propose({prefix})` 和 `activate({proposalId,approval:'approved'})`。`propose` 结束后从 `projection.proposal` 读取结果。`activate` 验证提案身份、候选测试和目标 revision，由 Kernel 记录执行或失败。

[设计与数据流](../v0/design.md) · [实施正文](08-extensibility.md)
