# P0 · 平台心智模型

Workfolk Platform 是内部底座。Shared World 验证协作，New World 是第一个面向用户的游戏 App。Multica-style、Orca-style 和 Social Content 是同一底座上的其他 App。

| 边界 | 所有权 | 例子 |
| --- | --- | --- |
| Platform | 组合执行、入口、SDK 和 App 生命周期 | 安装、升级、回滚 |
| Kernel | 保存各 App 共用的执行与副作用事实 | Task、Run、Session、Event、ToolCall、Artifact |
| App SDK | 让包接入 Kernel，并声明宿主能调用的操作 | Manifest、ScopedRun、Command、Projection |
| Host | 接收请求并展示状态与反馈 | 控制室、命令 revision、投影回放 |
| App | 保存具体产品的流程、数据和界面 | 季度预算、Issue、Worktree Review、Brief |
| Reference | 提供外部需求和边界观察 | Multica、Orca、T3 Code、Lody、Raft |
| Tutorial | 解释分层并给出可复现的版本 | P0–E0 的计划、正文和读者检查 |

## 一次季度决策

在 New World 的阿尔维亚共和国，民用供电缺口为 4，预算为 8。财政部长建议启用储备。总统要在预算范围内选择政策并推进一个季度。

| 对象 | 含义 | 这次操作的值 |
| --- | --- | --- |
| Role | App 定义的职责和可用动作 | 财政部长提建议，总统提交决策 |
| Actor | 某个 World 中的角色实例 | 阿尔维亚共和国总统 |
| AgentProfile | Kernel 记录的执行身份和 Runtime | `local-player` 与 `fake` |
| Session | Agent 与 Runtime 在该次 Run 中的标识 | 关联本次季度决策 |

```text
Host 表单提交 actorId、policy 和 expectedRevision
  → Host 校验 revision，New World 校验角色、建议和预算
  → SDK 绑定 App 与 Task 作用域
  → Kernel 为本次决策创建 Run 和 Session，记录结算结果
  → New World 提交新季度，Host 展示投影和可回放的事件
```

选择成本 9 的长期合同会在 App 预算检查处停止，该次请求不会创建 Run。选择成本 5 的民用储备会让预算降至 3、供电增至 10、季度推至 2。App 将这些领域结果交给 Host；Kernel 可以用相同的执行记录来承载资料读取或 Issue 交付。 [New World 正文](../../09-new-world-app/v1/09-new-world-app.md)

## 同一底座上的其他产品

- Shared World 保存活动和资源规则。产物可用且工作台空出后，写作才能就绪。 [A0](../../04-shared-world-app/plan.md)
- Multica-style 用 Issue 分配和 Review Gate 验证交付。Orca-style 用 Goal、Coordinator、Worker 和 Worktree 审查验证执行隔离。 [A2](../../06-multica-app/plan.md) · [A3](../../07-orca-app/plan.md)
- Social Content 把确认的研究 Artifact 与本地草稿关联起来。 [A4](../../08-social-content-app/plan.md)

外部产品的观察落到需求、接口或 App 领域规则。例如，Issue 评审进入 Issue App，批准的工具调用进入 Kernel 能力边界。 [平台方案](../../../plans/agent-kernel-platform.md#6-参照产品的使用方式) · [Issue #1](https://github.com/JeanphiloGong/workfolk/issues/1)

## P0 检查与 K0 交接

沿着上面的能源命令，指出 revision、预算规则、Runtime、Event 和投影的拥有者。比较超预算和运行失败分别停在哪一层，再尝试用同一条执行链描述一次 Issue 交付。 [Kernel 契约](../../../contracts/kernel-boundary.md) · [App Package 契约](../../../contracts/app-package.md)

K0 从 `workfolk@385e45f` 和 Node.js 22.19.0 或更高版本开始，加入 Task、Run、Session 与 Fake Runtime，并使用 TypeScript 构建。完成首次执行后再进入 K1 的工具和批准。 [K0 正文](../../01-kernel-execution/v1/01-kernel-execution.md)
