# platform/mental-model/V0

- id: platform/mental-model/V0
- kind: design
- mode: backend
- baseline: `workfolk@385e45f5a43387c137fd28aa5dbae561a19e4d0e`
- files: [platform-model.md, ../../../contracts/kernel-boundary.md, ../../../contracts/app-package.md]

## 目标

用一轮能源政策决策确定 Platform、Kernel、App SDK、Host、App、Reference 和 Tutorial 的业务边界。把执行权限、领域校验和可观察结果分别交给对应对象。

## 边界与证据

现有原型可用 World、Action、Transition、Journal、Replay 与 PiController 解释共享世界执行。P0 把通用事实与领域语义分别归位，交付设计和两个边界契约。运行机制在 K0 开始编写，首个游戏场景在 NW 实现。 [Issue #1](https://github.com/JeanphiloGong/workfolk/issues/1) · [Kernel 契约](../../../contracts/kernel-boundary.md) · [App 契约](../../../contracts/app-package.md)

## 验收与交接

按正文说明总统从提议到观察季度的流程，并指出超预算请求停止时会保留哪些状态。确定 App 执行身份和领域角色的区别后，按 K0 的固定基线运行首次简报 Task。 [P0 设计](platform-model.md) · [K0 计划](../../01-kernel-execution/plan.md)
