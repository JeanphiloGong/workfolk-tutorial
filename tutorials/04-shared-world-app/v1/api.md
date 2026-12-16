# A0 Shared World 协作 · 接口

`new SharedWorldApp(run, instanceId, runtime?)` 初始化一个目标、两项活动和一张工作台。A0 传入 `kernel.run.bind(kernel)`，A1 改用 Host 提供的 `ScopedRun`。可选的 K1 Pi Runtime 与默认 Fake Runtime 都调用 `read_source`，工具只接受本次提交的原文。`snapshot()` 返回已提交的 World 副本。

`brief(source)` 先在副本上启动活动。并发提交或启动被拒时不调用工具。首条日志写入失败会抛错，原状态可重交。开始后必须同时确认工具 Artifact 与成功 Run 的输出一致，才能发布领域简报。否则研究失败，写作持有工作台但等待简报；终态未确认时检查 `activities.research.blockedReason` 和 Kernel 历史。

[设计与数据流](../v0/design.md) · [实施正文](04-shared-world-app.md)
