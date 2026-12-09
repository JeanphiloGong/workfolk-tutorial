# A2 Multica-style Issue 交付 · 接口

App ID 为 `issue-delivery`。依次提交 `create({title})`、`assign({assignee:'writer'})`、`deliver(null)` 和 `review({reviewer:'maintainer',decision:'accept'|'revise'})`。投影为 `{project, issue}`，Issue 包含分配、状态、Artifact 和最近一次评审。浏览器通过 A1 的接口读写，命令仍须带当前 revision。

[设计与数据流](../v0/design.md) · [实施正文](06-multica-app.md)
