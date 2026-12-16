# A1 App SDK、Host 与控制室 · V0 设计

研究员从浏览器提交资料。写作者从控制室看到工作台交接，也能回看提交前的等待状态。

## 现有代码

将 A0 的 Kernel 调用换成 `ScopedRun`，保留 `World` 和已有活动规则。原型 Viewer 提供回放时间线的交互参照。新增 Host 不读取 World 私有状态。

## 数据流与规则

Manifest 给出 App ID、版本和 Capability。安装时分配实例 ID，`ScopedRun` 用它绑定 Task ID，填入 App ID，将短期 Grant 变成 Kernel Approval。App Command 检查输入与状态。Host 在入口比较 `expectedRevision` 并占用当前 App 的命令槽，执行后将 App Projection 和这次命令产生的 Kernel Event 追加到 Frame。浏览器回看旧 Frame 时停用提交按钮，旧标签页的请求也会被 Host 拒绝。

## 验收场景

一次命令只追加一个业务 revision。两个提交竞争同一个 revision，只有一个进入 Kernel。旧页面收到 409 后保留输入和拒绝提示，重新读取最新帧，不自动重交。刷新失败时标明快照过期，允许再次读取。错误输入和跨源请求无写入，未经 Manifest 声明的工具进入拒绝事件，回放保持独立帧。

Host 仅监听 127.0.0.1，运行本地可信 TypeScript App，HTTP 服务供本机单操作者使用。投影帧保存在本进程，重启后回放已落盘的 Kernel Event 使用 K2 的独立入口。

## 实施交接

运行仓库 `385e45f` 加上 A0 的已重放改动。接口由本章 [V1 接口](../v1/api.md) 定义，平台边界沿用既有契约。 [Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md)

[实施计划](../v1/plan.md) · [实施正文](../v1/05-app-sdk.md)
