# NW New World 能源季度 · 接口

App ID 为 `new-world`。`advise({actorId:'treasurer'})` 返回建议；`decide({actorId:'president',policy})` 接受 `efficiency`、`reserve` 或 `contract`。投影包括国家、季度、预算、供电、需求、建议和确认的 Decision。`adviceQuarter` 在取得建议前为 `null`，取得后固定为提出建议的季度；结算只推进 `quarter`。角色拒绝返回 403，预算和状态拒绝返回 409。

[设计与数据流](../v0/design.md) · [实施正文](09-new-world-app.md)
