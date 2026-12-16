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

- TypeScript 5.8.3 与 Node.js 22.19.0 及以上版本覆盖 Kernel、App SDK、App 和 Host。教程复验使用 Node.js 22.22.0。
- K1 用确定性模型消息驱动 Pi 1.4.0 的真实工具循环。A0、A1 验证 Pi 经 Kernel 授权向 World 交付简报，默认页面使用 Fake Runtime。
- Node HTTP 和原生浏览器模块提供控制室。默认 Kernel 和 Host 都使用内存。E0 可用 `WORKFOLK_JOURNAL` 接入 K2 的单写入者日志；重启只重建 Run，不恢复 App 数据、帧、安装历史或授权。
- 每个阶段提供可观察的成功与失败。十个实施版本从固定原型基线逐章应用正文并通过回归，P0 以设计一致性验收。

## 工程验收对照

[运行仓库的 PLAN.md](https://github.com/JeanphiloGong/workfolk/blob/385e45f5a43387c137fd28aa5dbae561a19e4d0e/PLAN.md) 按产品交付编号。上面的教学编号按学习顺序排列，两者不一一对应。以下证据来自按章节构建的学习副本，不能据此认定运行仓库已经交付或关闭 Issue #1。

| 工程里程碑 | 教程中的证据 | 尚未覆盖的验收 |
| --- | --- | --- |
| K0 执行契约 | P0、K0 至 K2：Task、Run、工具、批准、事件和检查点 | 教程接口尚未落入原型基线 |
| K1 Workflow Runtime | K2：单 Run 取消、过期、重试及回放；各 App 自行串联命令 | 同一通用调度器运行串行步骤、并行依赖和失败恢复 |
| K2 App SDK 与生命周期 | A1、E0：命令、作用域、投影、迁移、回滚，多 App 共用 Kernel | 持久 App 存储与跨进程生命周期恢复 |
| K3 Multica-style | A2：分派、交付、工具证据、返修和接受 | 只验证本地项目样例 |
| K4 Orca-style | A3：规划、临时工作树、审查及清理 | 只验证自建仓库，不接管真实项目 |
| K5 App Builder | E0：标签提案、迁移检查、批准及升级核对 | Agent 自主检查 SDK、生成和验证通用变更 |
| K6 App Registry | E0：进程内安装、兼容检查、升级、回滚、卸载 | 签名、持久安装历史与远程分发 |

后续平台演进还包括多操作者身份和生产模型服务。 [平台方案](plans/agent-kernel-platform.md) · [Kernel 契约](contracts/kernel-boundary.md) · [App 契约](contracts/app-package.md)
