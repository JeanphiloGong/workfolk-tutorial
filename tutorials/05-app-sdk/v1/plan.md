# apps/sdk-projection/V1

- id: apps/sdk-projection/V1
- kind: implementation
- mode: frontend
- baseline: 运行仓库 `385e45f` 加上 A0 的已重放改动
- files: [05-app-sdk.md, api.md]

## 可观察结果

A0 的调用方需要直接构造 Shared World。接入第二个 App 时，Host 需要通用的安装、命令和读模型入口，以及检测旧页面状态的方法。

安装 Shared World Package，从浏览器提交命令、观察真实结果和拒绝原因，再按 revision 查询历史投影。

## 范围和依赖

Host 仅监听 127.0.0.1，运行本地可信 TypeScript App，HTTP 服务供本机单操作者使用。投影帧保存在本进程，重启后回放已落盘的 Kernel Event 使用 K2 的独立入口。

[本地 V0 设计](../v0/design.md) · [A0](../../04-shared-world-app/v1/04-shared-world-app.md)

## 实施目标与接口

`src/workfolk/app-sdk/host.ts`、`src/workfolk/apps/shared-world.ts`、`tests/test_a0_shared_world_app.mjs`、`tests/test_a0_boundaries.mjs`、`src/workfolk/host/local.ts`、`src/workfolk/host/start.ts`、`control-room/index.html`、`control-room/room.css`、`control-room/room.js`、`package.json`、`tests/test_a1_app_host.mjs`、`tests/run.mjs`。

新增 `Manifest`、`AppPackage`、`ScopedRun`、`AppHost`、`Frame` 和本地 HTTP 接口。 [接口](api.md)

## 实施和验收顺序

1. 固定安装范围与命令 revision。运行 `node --experimental-strip-types tests/test_a0_shared_world_app.mjs` 和 `node --experimental-strip-types tests/test_a0_boundaries.mjs`，核对 Pi 授权与拒绝、Writer 投影、首次日志写入失败后仍可用原 revision 提交。
2. 从浏览器提交简报并回看旧状态。运行 `node --experimental-strip-types tests/test_a1_app_host.mjs`，核对输出 `A1 App Host HTTP, command revision and replay passed`。

一次命令只追加一个业务 revision。两个提交竞争同一个 revision，只有一个进入 Kernel。错误输入和跨源请求无写入，未经 Manifest 声明的工具进入拒绝事件，回放保持独立帧。双标签页冲突后，旧页只刷新帧，保留输入与提示；刷新失败时不能把旧帧当作当前状态提交。

## 冻结条件与交接

各组代码及其读者检查依次通过，最后运行 `npm run build` 和 `npm test`。

A2、A3、A4 和 NW 都通过同一 `AppPackage` 和 `AppHost` 获取执行与回放。 [下一章 A2](../../06-multica-app/plan.md) [实施正文](05-app-sdk.md)
