# A0 Shared World 协作 · 接口

`new SharedWorldApp(run, instanceId)` 初始化一个目标、两项活动和一张工作台。`run` 接受 Kernel 的公开 Task 请求，调用时需绑定实例。`snapshot()` 返回当前 World 副本。`brief(source)` 提交研究并返回更新后的 World，包含活动、资源、领域产物和可观察事件。非就绪研究会抛错，资料工具失败会写入失败状态。

[设计与数据流](../v0/design.md) · [实施正文](04-shared-world-app.md)
