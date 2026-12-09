# A1 App SDK、Host 与控制室

- id: apps/sdk-projection
- kind: leaf
- mode: frontend

安装 Shared World Package，从浏览器提交命令、观察真实结果和拒绝原因，再按 revision 查询历史投影。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/sdk-projection/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/sdk-projection/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/05-app-sdk.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 A0 的已重放改动。将 A0 的 Kernel 调用换成 `ScopedRun`，保留 `World` 和已有活动规则。原型 Viewer 提供回放时间线的交互参照。新增 Host 不读取 World 私有状态。

前置章节 [A0](../04-shared-world-app/v1/04-shared-world-app.md)。

A2、A3、A4 和 NW 都通过同一 `AppPackage` 和 `AppHost` 获取执行与回放。 [下一章 A2](../06-multica-app/plan.md)
