# A3 Orca-style Goal 与 Worktree · 接口

App ID 为 `goal-worktree`。`plan({goal})` 返回 WorkerTask。`execute({approval:'approved'})` 执行 Worker 并生成 diff。`review({decision:'accept'})` 接受当前证据。`cleanup({approval:'approved'})` 检查生成 diff 时记录的整个临时目录摘要，匹配才移除工作树和自建仓库。缺审批时 Kernel 追加 `tool.rejected`；内容变化时 `worker.status` 保持 `accepted`，`worker.error` 说明拒绝原因。工具已完成文件操作但返回的 Run 未确认成功时，`inspection` 要求人工核对。

[设计与数据流](../v0/design.md) · [实施正文](07-orca-app.md)
