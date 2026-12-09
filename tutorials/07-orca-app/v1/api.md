# A3 Orca-style Goal 与 Worktree · 接口

App ID 为 `goal-worktree`。`plan({goal})` 返回 WorkerTask。`execute({approval:'approved'})` 执行 Worker 并生成 diff。`review({decision:'accept'})` 接受当前证据。`cleanup({approval:'approved'})` 删除已审查且干净的工作树。省略授权时 Kernel 会追加 `tool.rejected`，投影通过 `worker.error` 暴露执行失败。

[设计与数据流](../v0/design.md) · [实施正文](07-orca-app.md)
