# Workfolk Platform 教程总计划

- id: platform
- kind: composite

Workfolk Platform 组合 Kernel、Host、App SDK 和 App 生命周期。Shared World 首先用现有协作原型验证平台。New World 是面向用户的游戏与模拟 App，Multica-style、Orca-style 和 Social Content 用不同业务验证同一个底座。外部产品提供需求观察，Workfolk 内部的 App 使用自有契约。 [Issue #1](https://github.com/JeanphiloGong/workfolk/issues/1)

## 对象归属

| 对象 | 承担的责任 |
| --- | --- |
| Platform | 组合基础设施，支持多个 App 的安装、运行和版本管理 |
| Host | 提供浏览器入口、命令反馈和回放 |
| Kernel | 执行 Task，记录 Run、Session、事件、权限、产物和恢复事实 |
| App SDK | 为 App 绑定执行作用域，注册 Manifest、命令和投影 |
| App | 保存业务规则、工作流、状态和界面 |
| Reference | 提供外部需求参照和产品边界问题 |
| Tutorial | 划分教学阶段，给出完整改动和可复现验收 |

一次操作沿 `App Command → App Policy → Kernel Task/Run → Event/Artifact → App Projection → Host` 传递。New World 把预算和能源计算放在 App，Kernel 记录执行身份和结果。 [P0 正文](tutorials/00-platform-model/v0/platform-model.md)

## 规划与构建顺序

| 阶段 | 教学交付 | 上一可执行基线 |
| --- | --- | --- |
| [P0](tutorials/00-platform-model/plan.md) | 平台模型与对象归属 | Issue #1、运行原型 |
| [K0](tutorials/01-kernel-execution/plan.md) | Task、Run、Session 与 Fake Runtime | P0、`workfolk@385e45f` |
| [K1](tutorials/02-kernel-runtime/plan.md) | Pi、Tool、Capability、Approval 与 Artifact | K0 |
| [K2](tutorials/03-kernel-recovery/plan.md) | Journal、Checkpoint、Replay、Lease 与 Retry | K1 |
| [A0](tutorials/04-shared-world-app/plan.md) | World、Activity、Resource 和简报交接 | K2 |
| [A1](tutorials/05-app-sdk/plan.md) | App SDK、Projection 和本地 Host | A0 |
| [A2](tutorials/06-multica-app/plan.md) | Issue 分配、交付和评审 | A1 |
| [A3](tutorials/07-orca-app/plan.md) | Goal、Worker 和 Worktree 审查 | A2 |
| [A4](tutorials/08-social-content-app/plan.md) | Brief、Research 和本地 Draft | A3 |
| [NW](tutorials/09-new-world-app/plan.md) | New World 民用能源季度 | A4 |
| [E0](tutorials/08-extensibility/plan.md) | 多 App、Registry、受控 App Builder | NW |

四个 App 章节独立拥有领域规则。正文串行应用 Host、页面入口和回归清单的改动，集成版依赖前面所有实现。 [正文入口](tutorials/README.md)

## 技术与验收

- TypeScript 5.8.3 与 Node.js 22 覆盖 Kernel、App SDK、App 和 Host。现有 Workfolk 原型和 Pi 均提供 TypeScript 接口。
- Pi 1.4.0 的真实工具循环在 K1 使用确定性模型消息测试。三个工作流 App 和 New World 使用可重放的本地输入。
- Node HTTP 和原生浏览器模块提供控制室。K2 的本地 Journal 记录通用执行事实，Host 在进程内保存 App 投影。
- 每个阶段提供可观察的成功与失败。十个实施版本从固定原型基线逐章应用正文并通过回归，P0 以设计一致性验收。

后续平台演进包括持久 App 存储、多操作者身份、生产模型服务和包分发。 [平台方案](plans/agent-kernel-platform.md) · [Kernel 契约](contracts/kernel-boundary.md) · [App 契约](contracts/app-package.md)
