# NW New World 能源季度 · V1 实施

阿尔维亚共和国在第一季度面临 4 单位供电缺口。财政部长提交建议，玩家扮演总统，在有限预算内选择民用能源政策。

Shared World 已证明活动协作，A1 到 A4 验证了同一底座能接不同领域。现在需要把 P0 的 Role、Actor 和决策模型接成一个可玩的季度。

在浏览器征求财政建议、提交合法政策，看到第 2 季度的预算和供需。角色无权或超预算时保留旧季度。

## 起点

运行仓库 `385e45f` 加上 A4 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[A4](../../08-social-content-app/v1/08-social-content-app.md)

教学场景覆盖一个虚构国家、两个角色、三项民用能源政策和一次季度结算。角色由本机操作者与脚本扮演。完整模拟的角色系统、外交和长期周期需要后续场景设计。 [版本计划](plan.md) · [接口](api.md)

## 1. 把 Role、Actor 和 Agent 串进季度结算

Role 决定 Actor 可执行的领域动作，AgentProfile 记录驱动它的执行者。预算拒绝在创建 Kernel Task 前完成。

### `src/workfolk/apps/new-world.ts`

创建文件并写入以下完整内容。

```ts
import { CommandError, type AppPackage } from '../app-sdk/host.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { JsonValue } from '../model.ts';

type Action = 'advise' | 'decide';
type Role = { name: string; action: Action };
type Actor = { role: Role; agentId: string };
type World = { country: string; quarter: number; budget: number; supply: number; demand: number };
type Decision = { actorId: string; policy: string; cost: number; unmetDemand: number };

const actors: Readonly<Record<string, Actor>> = {
  treasurer: { role: { name: '财政部长', action: 'advise' }, agentId: 'treasury-script' },
  president: { role: { name: '总统', action: 'decide' }, agentId: 'local-player' },
};
const policies = {
  efficiency: { label: '公共设施节能', cost: 3, supply: 0, savings: 2 },
  reserve: { label: '启用民用储备', cost: 5, supply: 4, savings: 0 },
  contract: { label: '新增长期供电合同', cost: 9, supply: 7, savings: 0 },
};

function command(input: JsonValue, action: Action) {
  if (!input || typeof input !== 'object' || Array.isArray(input) || typeof input.actorId !== 'string') {
    throw new CommandError(400, '命令需要角色实例');
  }
  const actor = Object.hasOwn(actors, input.actorId) ? actors[input.actorId] : undefined;
  if (actor?.role.action !== action) throw new CommandError(403, '该角色没有这项决策权限');
  return { input, actor };
}

export const newWorldPackage: AppPackage = {
  manifest: { id: 'new-world', name: 'New World', version: 1, sdkVersion: 1, capabilities: [] },
  open(run) {
    let world: World = { country: '阿尔维亚共和国', quarter: 1, budget: 8, supply: 6, demand: 10 };
    let advice: string | null = null;
    let adviceQuarter: number | null = null;
    let decision: Decision | null = null;
    return {
      project: () => ({ ...world, advice, adviceQuarter, decision }),
      commands: {
        async advise(raw) {
          const { actor } = command(raw, 'advise');
          if (decision) throw new CommandError(409, '本次演练已结算');
          if (advice !== null) throw new CommandError(409, '本季度已有财政建议');
          const result = await run({ id: 'quarter-1/advice', workflowId: 'treasury-advice', input: world },
            { id: actor.agentId, runtimeId: 'fake' }, fakeRuntime(() =>
              '季度预算为 ' + world.budget + '，供电缺口为 ' + (world.demand - world.supply) + '。民用储备可以补足缺口。'));
          if (result.status !== 'succeeded' || typeof result.output !== 'string') throw new Error('advice did not complete');
          advice = result.output;
          adviceQuarter = world.quarter;
        },
        async decide(raw) {
          const { input, actor } = command(raw, 'decide');
          if (advice === null || decision) throw new CommandError(409, '需要一轮已取得建议且尚未结算的决策');
          if (typeof input.policy !== 'string' || !Object.hasOwn(policies, input.policy)) {
            throw new CommandError(400, '请选择已知能源政策');
          }
          const policy = policies[input.policy as keyof typeof policies];
          if (policy.cost > world.budget) throw new CommandError(409, '所选政策超过季度预算');
          const next: World = {
            country: world.country, quarter: world.quarter + 1, budget: world.budget - policy.cost,
            supply: world.supply + policy.supply, demand: world.demand - policy.savings,
          };
          const outcome: Decision = {
            actorId: String(input.actorId), policy: policy.label, cost: policy.cost,
            unmetDemand: Math.max(0, next.demand - next.supply),
          };
          const runResult = await run({
            id: 'quarter-1/decision', workflowId: 'resolve-energy-policy',
            input: { actorId: outcome.actorId, policy: input.policy, quarter: world.quarter },
          }, { id: actor.agentId, runtimeId: 'fake' }, fakeRuntime(() => ({ world: next, decision: outcome })));
          if (runResult.status !== 'succeeded') throw new Error('decision did not complete');
          world = next;
          decision = outcome;
        },
      },
    };
  },
};
```


### `tests/test_nw_energy_quarter.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { newWorldPackage } from '../src/workfolk/apps/new-world.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';

const id = 'new-world';
const kernel = new Kernel();
const host = new AppHost(kernel);
host.install(newWorldPackage);
const submit = (name, input) => host.submit(id, name, input, host.current(id).revision);
const decide = { actorId: 'president', policy: 'reserve' };
await assert.rejects(submit('decide', decide), /取得建议/);

const report = await submit('advise', { actorId: 'treasurer' });
assert.match(report.projection.advice, /预算为 8/);
assert.equal(report.projection.adviceQuarter, 1);
assert.equal(report.events[0].run.session.agentId, 'treasury-script');
await assert.rejects(submit('decide', { ...decide, actorId: 'treasurer' }), { status: 403, message: /没有这项决策权限/ });
await assert.rejects(submit('decide', { ...decide, policy: 'contract' }), { status: 409, message: /超过季度预算/ });
assert.deepEqual(host.current(id), report);
assert.equal(kernel.history(id).length, 2);

const result = await submit('decide', decide);
assert.equal(result.events[0].run.session.agentId, 'local-player');
assert.equal(result.projection.quarter, 2);
assert.equal(result.projection.adviceQuarter, 1);
assert.equal(result.projection.advice, report.projection.advice);
assert.equal(result.projection.budget, 3);
assert.equal(result.projection.supply, 10);
assert.equal(result.projection.decision.unmetDemand, 0);
assert.equal(host.replay(id)[0].projection.quarter, 1);
await assert.rejects(submit('decide', decide), /尚未结算/);
await assert.rejects(submit('advise', { actorId: 'treasurer' }), /已结算/);
console.log('NW energy decision, role and budget boundaries passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -15,3 +15,4 @@
 await import('./test_a2_issue_delivery.mjs');
 await import('./test_a3_worktree.mjs');
 await import('./test_a4_social_content.mjs');
+await import('./test_nw_energy_quarter.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_nw_energy_quarter.mjs
```

预期输出 `NW energy decision, role and budget boundaries passed`。

## 2. 在 New World 页面完成一次决策

两个表单分别固定财政部长和总统身份，便于演练建议与决策。错误角色由上一步通过 Host 接口验证，页面只演练超支和合法结算。建议属于提出它的季度，不能按结算后的季度重新标记。

### `src/workfolk/host/start.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -1,6 +1,7 @@
 import { tmpdir } from 'node:os';
 import { AppHost } from '../app-sdk/host.ts';
 import { multicaPackage } from '../apps/multica.ts';
+import { newWorldPackage } from '../apps/new-world.ts';
 import { orcaPackage } from '../apps/orca.ts';
 import { sharedWorldPackage } from '../apps/shared-world.ts';
 import { socialContentPackage } from '../apps/social-content.ts';
@@ -12,6 +13,7 @@
 host.install(multicaPackage);
 host.install(orcaPackage(tmpdir()));
 host.install(socialContentPackage);
+host.install(newWorldPackage);
 const server = localServer(host);
 server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
   const address = server.address();
```


### `src/workfolk/host/local.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/local.ts
+++ b/src/workfolk/host/local.ts
@@ -14,6 +14,8 @@
   ['/worktree.js', ['worktree.js', 'text/javascript']],
   ['/content', ['content.html', 'text/html']],
   ['/content.js', ['content.js', 'text/javascript']],
+  ['/new-world', ['new-world.html', 'text/html']],
+  ['/new-world.js', ['new-world.js', 'text/javascript']],
 ]);

 function json(response: ServerResponse, status: number, value: unknown): void {
```


### `control-room/index.html`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/control-room/index.html
+++ b/control-room/index.html
@@ -10,7 +10,7 @@
 <body>
   <main>
     <h1>Workfolk 控制室</h1>
-    <nav><a href="/issues">Issue 交付</a><a href="/worktrees">Goal 与工作树</a><a href="/content">内容工作台</a></nav>
+    <nav><a href="/new-world">New World</a><a href="/issues">Issue 交付</a><a href="/worktrees">Goal 与工作树</a><a href="/content">内容工作台</a></nav>
     <section aria-labelledby="world-heading">
       <h2 id="world-heading">Shared World</h2>
       <dl id="world">
```


### `control-room/new-world.html`

创建文件并写入以下完整内容。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>New World · Workfolk</title>
  <link rel="stylesheet" href="/room.css">
  <script type="module" src="/new-world.js"></script>
</head>
<body>
  <main>
    <nav><a href="/">控制室</a></nav>
    <h1>New World</h1>
    <section aria-labelledby="country">
      <h2 id="country">阿尔维亚共和国</h2>
      <p id="quarter">加载中</p>
      <dl>
        <div><dt>预算</dt><dd id="budget">–</dd></div>
        <div><dt>供电</dt><dd id="supply">–</dd></div>
        <div><dt>需求</dt><dd id="demand">–</dd></div>
      </dl>
      <form data-command="advise">
        <fieldset disabled>
          <legend>财政部长</legend>
          <input name="actorId" type="hidden" value="treasurer">
          <button>征求财政建议</button>
        </fieldset>
      </form>
      <p id="advice" role="status"></p>
      <form data-command="decide">
        <fieldset disabled>
          <legend>总统决策</legend>
          <input name="actorId" type="hidden" value="president">
          <label for="policy">能源政策</label>
          <select id="policy" name="policy">
            <option value="reserve">启用民用储备（支出 5）</option>
            <option value="efficiency">公共设施节能（支出 3）</option>
            <option value="contract">新增长期供电合同（支出 9）</option>
          </select>
          <button>结算季度</button>
        </fieldset>
      </form>
      <p role="status" id="status"></p>
      <p id="decision"></p>
    </section>
  </main>
</body>
</html>
```


### `control-room/new-world.js`

创建文件并写入以下完整内容。

```js
import { connect, show } from '/app-client.js';

await connect('new-world', ({ country, quarter, budget, supply, demand, advice, adviceQuarter, decision }) => {
  show('country', country);
  show('quarter', '第 ' + quarter + ' 季度');
  show('budget', budget);
  show('supply', supply);
  show('demand', demand);
  show('advice', advice ? '第 ' + adviceQuarter + ' 季度财政建议：' + advice : '');
  document.querySelector('[data-command="advise"]').hidden = advice !== null;
  document.querySelector('[data-command="decide"]').hidden = decision !== null;
  show('decision', decision ? '已执行' + decision.policy + '，供电缺口 ' + decision.unmetDemand : '');
});
```


编译后运行 `npm run host` 并访问 `http://127.0.0.1:4173/new-world`。征求财政建议，先选择长期供电合同并结算，看到超预算提示和第 1 季度。再选择民用储备，核对第 2 季度、预算 3 和缺口 0。原建议仍标明「第 1 季度财政建议」，不再显示结算表单。

### 读者检查

```bash
npm run build
```

预期 New World 页面所用 App Package 随 Host 构建。

## 回归与交接

```bash
npm run build && npm test
```

E0 把这个 App 与四个验证 App 一起安装，再用一项新 App 的升级证明生命周期独立。 [E0 计划](../../08-extensibility/plan.md)
