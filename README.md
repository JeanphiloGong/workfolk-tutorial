# Workfolk Platform 手册

Workfolk Platform 是承载多个 Agent App 的内部底座。Kernel 提供执行、工具权限、事件和恢复，App SDK 把这些能力交给各 App，Host 提供入口与投影。Shared World 是协作参考 App，New World 是第一个面向用户的模拟 App。

从 **P0 平台心智模型** 了解对象归属，再按路线图逐章应用改动。每个实施阶段都提供设计、计划、完整新文件或补丁，以及可执行的读者检查。 [P0 正文](tutorials/00-platform-model/v0/platform-model.md) · [教程路线图](tutorials/README.md)

教程基于运行仓库 `workfolk@385e45f`，需要 **Node.js 22.19.0 或更高版本、npm 和 Git**。复验环境为 Node.js 22.22.0、npm 10.9.4、TypeScript 5.8.3。K1 用固定模型消息驱动 Pi 1.4.0 的真实工具循环，A0 把确认的工具结果交给 World。无需模型服务或密钥。 [K0 起点](tutorials/01-kernel-execution/v1/01-kernel-execution.md#起点)

代码随章节发布，在独立工作副本中串行应用。A1 的控制室默认使用内存；E0 可设置 `WORKFOLK_JOURNAL` 保留执行日志。重启不会恢复 App 数据或页面历史。教程验收仅覆盖这个副本，工程路线中的通用工作流等要求见[验收对照](plan.md#工程验收对照)。

- [Workfolk Platform 总计划](plan.md)
- [Agent Kernel 平台方案](plans/agent-kernel-platform.md)
- [Kernel 通用边界契约](contracts/kernel-boundary.md)
- [App Package 契约](contracts/app-package.md)
