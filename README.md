# Workfolk Platform 手册

Workfolk Platform 是承载多个 Agent App 的内部底座。Kernel 提供执行、工具权限、事件和恢复，App SDK 把这些能力交给各 App，Host 提供入口与投影。Shared World 是协作参考 App，New World 是第一个面向用户的模拟 App。

从 **P0 平台心智模型** 了解对象归属，再按路线图逐章应用改动。每个实施阶段都提供设计、计划、完整新文件或补丁，以及可执行的读者检查。 [P0 正文](tutorials/00-platform-model/v0/platform-model.md) · [教程路线图](tutorials/README.md)

教程使用 **TypeScript 5.8.3、Node.js 22、npm 和 Git**，基于运行仓库 `workfolk@385e45f`。K1 接入 Pi 1.4.0，A1 使用 Node HTTP 和浏览器原生模块，K2 使用本地单写入者事件文件。P0 设计与 K0 至 E0 的十个实施阶段均已完成复验。实现代码随章节发布，执行检查在独立的运行副本中完成。 [K0 起点](tutorials/01-kernel-execution/v1/01-kernel-execution.md#起点)

- [Workfolk Platform 总计划](plan.md)
- [Agent Kernel 平台方案](plans/agent-kernel-platform.md)
- [Kernel 通用边界契约](contracts/kernel-boundary.md)
- [App Package 契约](contracts/app-package.md)
