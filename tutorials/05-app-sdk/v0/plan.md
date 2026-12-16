# apps/sdk-projection/V0

- id: apps/sdk-projection/V0
- kind: design
- mode: frontend
- baseline: 运行仓库 `385e45f` 加上 A0 的已重放改动
- files: [design.md]

## 目标与现状

A0 的调用方需要直接构造 Shared World。接入第二个 App 时，Host 需要通用的安装、命令和读模型入口，以及检测旧页面状态的方法。

安装 Shared World Package，从浏览器提交命令、观察真实结果和拒绝原因，再按 revision 查询历史投影。

## 边界与前置

Host 仅监听 127.0.0.1，运行本地可信 TypeScript App，HTTP 服务供本机单操作者使用。投影帧保存在本进程，重启后回放已落盘的 Kernel Event 使用 K2 的独立入口。

[Kernel 边界](../../../contracts/kernel-boundary.md) · [App Package](../../../contracts/app-package.md) · [A0](../../04-shared-world-app/v1/04-shared-world-app.md)

## 设计验收与交接

一次命令只追加一个业务 revision。两个提交竞争同一个 revision，只有一个进入 Kernel。冲突页应保留输入并重新读取当前帧，不自动重交。输入或来源不合法时无写入，未声明的工具进入拒绝事件。

阅读 [设计正文](design.md) 中的状态和失败场景，再进入 [V1 计划](../v1/plan.md) 核对代码落点与检查。
