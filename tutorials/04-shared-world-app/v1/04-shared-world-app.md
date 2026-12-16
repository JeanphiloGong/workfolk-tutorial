# A0 Shared World 协作 · V1 实施

研究员和写作者共用一张工作台。写作者要等到简报交付、工作台腾出，才能开始自己的活动。

World 原型可以分配活动和资源。K2 已有独立于 World 的通用执行日志。现在需要让两边对同一次研究使用一致的结果。

在 Shared World 中运行一次研究。写作者同时看到简报依赖和资源让渡，失败时可以看到研究中止。

## 起点

运行仓库 `385e45f` 加上 K2 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[K2](../../03-kernel-recovery/v1/03-kernel-recovery.md)

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。 [版本计划](plan.md) · [接口](api.md)

## 1. 把资料工具结果送到等待中的写作活动

先看一个反例：研究正在执行，调用 `wait` 后再 `reconcile`，原型会把它重新标成可启动。第二个 Execution 会再消耗一份预算。把 `wait` 限制在就绪活动上，启动时再独立检查活动中的执行。资源申请和 `reconcile` 共用 `updateReadiness`：依赖未齐或尚未持有工作台时不能就绪。资源冲突事件记录当时的争用，`blockedReason` 则表示当前仍欠缺的条件。

### `src/workfolk/world.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/world.ts
+++ b/src/workfolk/world.ts
@@ -44,6 +44,16 @@
   };
 }

+function updateReadiness(state: WorldState, activity: Activity): void {
+  const missing = activity.inputArtifactIds.some(id => !Object.hasOwn(state.artifacts, id));
+  const unreserved = activity.resourceIds.find(id => !state.resources[id]?.reservedBy.includes(activity.id));
+  activity.blockedReason = missing ? 'required artifact is missing'
+    : unreserved !== undefined ? `resource ${unreserved} is not reserved` : null;
+  activity.status = activity.blockedReason ? 'waiting' : 'ready';
+  const agent = activity.ownerId && state.agents[activity.ownerId];
+  if (agent && agent.currentActivityId === activity.id) agent.status = activity.blockedReason ? 'waiting' : 'deciding';
+}
+
 export function initialState(worldId = 'workfolk-demo'): WorldState {
   const goal: Goal = {
     id: 'goal-1',
@@ -92,9 +102,7 @@
     const revision = next.revision + 1;
     const events: WorldEvent[] = [];
     const add = (...args: EventDetails) => events.push(event(revision, events.length + 1, ...args));
-    const reject = (reason: string, actorId: string | null = null, activityId: string | null = null) => {
-      add('action_rejected', { reason }, actorId, activityId);
-    };
+    const running = (id: string) => Object.values(next.executions).some(item => item.activityId === id && item.status === 'running');

     switch (action.kind) {
       case 'propose_activity': {
@@ -105,14 +113,9 @@
         if (!agent) return this.rejected(action, revision, 'owner agent does not exist');
         if (next.activities[draft.id]) return this.rejected(action, revision, 'activity already exists');
         const activity = emptyActivity(draft);
-        const missingInputs = activity.inputArtifactIds.some(id => !next.artifacts[id]);
-        if (missingInputs) {
-          activity.status = 'waiting';
-          activity.blockedReason = 'required artifact is missing';
-        }
         next.activities[activity.id] = activity;
-        next.agents[agent.id].currentActivityId = activity.id;
-        next.agents[agent.id].status = activity.status === 'waiting' ? 'waiting' : 'deciding';
+        agent.currentActivityId = activity.id;
+        updateReadiness(next, activity);
         add('activity_proposed', { kind: activity.kind }, agent.id, activity.id);
         break;
       }
@@ -120,26 +123,29 @@
         const activity = next.activities[action.activityId];
         const resource = next.resources[action.resourceId];
         if (!activity || !resource) return this.rejected(action, revision, 'activity or resource does not exist');
+        if (!['ready', 'waiting'].includes(activity.status)) return this.rejected(action, revision, 'activity cannot reserve');
+        activity.resourceIds = [...new Set([...activity.resourceIds, resource.id])];
         if (resource.reservedBy.length >= resource.capacity && !resource.reservedBy.includes(activity.id)) {
-          activity.status = 'waiting';
-          activity.blockedReason = `resource ${resource.id} is occupied`;
-          if (activity.ownerId) next.agents[activity.ownerId].status = 'waiting';
-          add('resource_unavailable', { reason: activity.blockedReason }, activity.ownerId, activity.id, null, null, resource.id);
+          updateReadiness(next, activity);
+          add('resource_unavailable', { reason: `resource ${resource.id} is occupied` }, activity.ownerId, activity.id, null, null, resource.id);
           break;
         }
         if (!resource.reservedBy.includes(activity.id)) resource.reservedBy.push(activity.id);
-        activity.resourceIds = [...new Set([...activity.resourceIds, resource.id])];
-        if (activity.status === 'waiting' && !activity.blockedReason?.startsWith('required artifact')) {
-          activity.status = 'ready';
-          activity.blockedReason = null;
-        }
+        updateReadiness(next, activity);
         add('resource_reserved', { kind: resource.kind }, activity.ownerId, activity.id, null, null, resource.id);
         break;
       }
       case 'start_execution': {
         const activity = next.activities[action.activityId];
-        if (!activity || !['ready', 'deciding'].includes(activity.status)) return this.rejected(action, revision, 'activity is not ready');
+        if (!activity || activity.status !== 'ready') return this.rejected(action, revision, 'activity is not ready');
         if (!activity.ownerId || !next.agents[activity.ownerId]) return this.rejected(action, revision, 'activity has no owner', null, action.activityId);
+        if (running(activity.id)) return this.rejected(action, revision, 'activity already has a running execution', activity.ownerId, activity.id);
+        const owner = next.agents[activity.ownerId];
+        if (activity.requiredCapabilities.some(capability => !owner.capabilities.includes(capability))) {
+          return this.rejected(action, revision, 'owner lacks an activity capability', owner.id, activity.id);
+        }
+        updateReadiness(next, activity);
+        if (activity.blockedReason) return this.rejected(action, revision, activity.blockedReason, owner.id, activity.id);
         if (next.executions[action.executionId]) return this.rejected(action, revision, 'execution already exists', activity.ownerId, activity.id);
         const goal = next.goals[activity.goalId];
         if (!goal || goal.budget.usedExecutions >= goal.budget.maxExecutions) return this.rejected(action, revision, 'goal execution budget is exhausted', activity.ownerId, activity.id);
@@ -183,8 +189,7 @@
       case 'complete_activity': {
         const activity = next.activities[action.activityId];
         if (!activity || activity.status !== 'running' || !activity.ownerId) return this.rejected(action, revision, 'activity is not running', null, action.activityId);
-        const activeExecution = Object.values(next.executions).find(item => item.activityId === activity.id && item.status === 'running');
-        if (activeExecution) return this.rejected(action, revision, 'activity still has a running execution', activity.ownerId, activity.id);
+        if (running(activity.id)) return this.rejected(action, revision, 'activity still has a running execution', activity.ownerId, activity.id);
         activity.status = 'completed';
         activity.blockedReason = null;
         next.agents[activity.ownerId].status = 'idle';
@@ -207,6 +212,7 @@
       case 'wait': {
         const activity = next.activities[action.activityId];
         if (!activity || !activity.ownerId) return this.rejected(action, revision, 'activity does not exist');
+        if (activity.status !== 'ready' || running(activity.id)) return this.rejected(action, revision, 'activity cannot wait', activity.ownerId, activity.id);
         activity.status = 'waiting';
         activity.blockedReason = action.reason;
         next.agents[activity.ownerId].status = 'waiting';
@@ -216,16 +222,18 @@
       case 'release_resource': {
         const resource = next.resources[action.resourceId];
         if (!resource || !resource.reservedBy.includes(action.activityId)) return this.rejected(action, revision, 'resource is not reserved by activity');
+        const activity = next.activities[action.activityId];
+        if (activity.status === 'running') return this.rejected(action, revision, 'activity is running');
         resource.reservedBy = resource.reservedBy.filter(id => id !== action.activityId);
+        if (activity.status === 'ready' || activity.status === 'waiting') updateReadiness(next, activity);
         add('resource_released', {}, null, action.activityId, null, null, action.resourceId);
         break;
       }
       case 'reconcile': {
         for (const activity of Object.values(next.activities)) {
-          if (activity.status !== 'waiting' || activity.inputArtifactIds.some(id => !next.artifacts[id])) continue;
-          activity.status = 'ready';
-          activity.blockedReason = null;
-          if (activity.ownerId) next.agents[activity.ownerId].status = 'deciding';
+          if (activity.status !== 'waiting' || running(activity.id)) continue;
+          updateReadiness(next, activity);
+          if (activity.blockedReason) continue;
           add('activity_ready', { inputCount: activity.inputArtifactIds.length }, activity.ownerId, activity.id);
         }
         break;
```


### `src/workfolk/controllers.ts`

原型 `PiActivityRunner` 使用 V5 的直接工具入口。`World.dispatch` 会返回带 `action_rejected` 的 Transition，并不会抛错。提案或启动被拒时要在调用工具前停止；发布或完成被拒时不能返回产物 ID。这个入口验证原型的状态规则，平台的授权入口在下一步。

```diff
--- a/src/workfolk/controllers.ts
+++ b/src/workfolk/controllers.ts
@@ -1,4 +1,4 @@
-import type { Tool } from './model.ts';
+import type { Action, Tool } from './model.ts';
 import { PiController } from './pi-controller.ts';
 import { World } from './world.ts';

@@ -15,19 +15,28 @@
     this.tool = tool;
   }

+  #apply(action: Action): void {
+    const rejection = this.world.dispatch(action).events.find(event => event.type === 'action_rejected');
+    if (rejection) throw new Error(String(rejection.details.reason));
+  }
+
   async run(input: Input): Promise<string> {
     const draft = await this.controller.proposeActivity(this.world.snapshot(), this.agentId);
-    this.world.dispatch({ kind: 'propose_activity', activity: draft });
+    this.#apply({ kind: 'propose_activity', activity: draft });
     const executionId = `${draft.id}-execution-1`;
-    this.world.dispatch({ kind: 'start_execution', activityId: draft.id, executionId, toolId: this.tool.id });
+    this.#apply({ kind: 'start_execution', activityId: draft.id, executionId, toolId: this.tool.id });
+    const artifactId = `${draft.id}-artifact-1`;
     try {
       const result = await this.tool.run(input);
-      this.world.dispatch({ kind: 'publish_artifact', activityId: draft.id, executionId, artifact: { id: `${draft.id}-artifact-1`, kind: result.kind, body: result.body } });
-      this.world.dispatch({ kind: 'complete_activity', activityId: draft.id });
-      return `${draft.id}-artifact-1`;
+      this.#apply({ kind: 'publish_artifact', activityId: draft.id, executionId,
+        artifact: { id: artifactId, kind: result.kind, body: result.body } });
     } catch (error) {
-      this.world.dispatch({ kind: 'fail_execution', executionId, reason: error instanceof Error ? error.message : String(error) });
+      if (this.world.snapshot().executions[executionId].status === 'running') {
+        this.#apply({ kind: 'fail_execution', executionId, reason: error instanceof Error ? error.message : String(error) });
+      }
       throw error;
     }
+    this.#apply({ kind: 'complete_activity', activityId: draft.id });
+    return artifactId;
   }
 }
```

### `src/workfolk/apps/shared-world.ts`

`brief` 在副本上尝试启动，成功才调用 Kernel。两个 Runtime 都通过 `read_source` 读取本次提交的原文。`started` 在 Kernel 提交 `run.started` 并进入 Runtime 后才置位；`confirmed` 只来自 `callTool` 返回的 Artifact。单凭模型回复或 `run.succeeded` 不能发布简报。

首条日志写入失败时丢弃副本，调用方可以原样重交。开始后若终态无法确认，就记录研究失败、让出工作台并保留核对提示，不自动创建第二次执行。所有领域操作完成后才替换可读的 World。这是本机单次研究的提交规则，不提供日志与任意外部效果之间的事务。

创建文件并写入以下完整内容。

```ts
import { consumerActivity } from '../activities.ts';
import { World, initialState } from '../world.ts';
import { exclusiveResource } from '../resources.ts';
import { DeterministicSourceTool } from '../tools.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { Kernel } from '../kernel/execution.ts';
import type { Run, Runtime } from '../kernel/model.ts';
import type { Action } from '../model.ts';

export const sharedWorldId = 'shared-world';

export class SharedWorldApp {
  #world: World;
  #run: Kernel['run'];
  #instanceId: string;
  #runtime: Runtime;
  #busy = false;

  constructor(run: Kernel['run'], instanceId: string, runtime?: Runtime) {
    this.#run = run;
    this.#instanceId = instanceId;
    this.#runtime = runtime ?? fakeRuntime(async (input, ctx) => (await ctx.callTool('read_source', input)).value);
    this.#world = new World(initialState(instanceId));
    this.#world.registerAgent({
      id: 'researcher', name: 'Researcher', controller: this.#runtime.id === 'pi' ? 'pi' : 'scripted',
      capabilities: ['source-reading'], status: 'idle', currentActivityId: null,
    });
    this.#world.registerAgent({
      id: 'writer', name: 'Writer', controller: 'scripted',
      capabilities: ['writing'], status: 'idle', currentActivityId: null,
    });
    this.#world.registerResource(exclusiveResource('desk', 'workstation'));
    this.#dispatch({
      kind: 'propose_activity', activity: {
        id: 'research', goalId: 'goal-1', kind: 'source-reading', proposedBy: 'researcher',
        ownerId: 'researcher', requiredCapabilities: ['source-reading'],
      },
    });
    this.#dispatch({ kind: 'reserve_resource', activityId: 'research', resourceId: 'desk' });
    this.#dispatch({
      kind: 'propose_activity',
      activity: consumerActivity('writing', 'goal-1', 'researcher', 'writer', ['briefing']),
    });
    this.#dispatch({ kind: 'reserve_resource', activityId: 'writing', resourceId: 'desk' });
  }

  snapshot() {
    return this.#world.snapshot();
  }

  async brief(source: string) {
    if (this.#busy || this.snapshot().activities.research.status !== 'ready') throw new Error('research is no longer ready');
    this.#busy = true;
    try {
      return await this.#research(source);
    } finally {
      this.#busy = false;
    }
  }

  async #research(source: string) {
    const draft = new World(this.snapshot());
    const apply = (action: Action) => this.#dispatch(action, draft);
    const id = this.#instanceId + '/research';
    apply({ kind: 'start_execution', activityId: 'research', executionId: id, toolId: 'read_source' });
    const tool = new DeterministicSourceTool();
    let started = false;
    let confirmed: string | undefined;
    const runtime: Runtime = {
      id: this.#runtime.id,
      execute: (input, context) => {
        started = true;
        return this.#runtime.execute(input, {
          ...context,
          async callTool(name, value) {
            const artifact = await context.callTool(name, value);
            if (typeof artifact.value === 'string') confirmed = artifact.value;
            return artifact;
          },
        });
      },
    };
    let run: Run | undefined;
    try {
      run = await this.#run({ id, appId: sharedWorldId, workflowId: 'briefing', input: source },
        { id: 'researcher', runtimeId: runtime.id }, runtime, {
          declared: ['source.read'],
          approvals: [{ appId: sharedWorldId, taskId: id, capability: 'source.read', approvedBy: 'world policy', expiresAt: Date.now() + 60_000 }],
          tools: [{ name: 'read_source', capability: 'source.read', repeatable: true, async execute(input) {
            if (input !== source) throw new Error('source does not match the request');
            return (await tool.run({ source })).body;
          } }],
        });
    } catch (error) {
      if (!started) throw error;
      // Run 已开始，不能把未确认的结果当作一次全新的研究重交。
    }
    if (run?.status === 'succeeded' && confirmed !== undefined && run.output === confirmed) {
      apply({ kind: 'publish_artifact', activityId: 'research', executionId: id,
        artifact: { id: 'briefing', kind: 'briefing', body: confirmed } });
      apply({ kind: 'complete_activity', activityId: 'research' });
    } else {
      apply({ kind: 'fail_execution', executionId: id, reason: run?.error ?? '研究结果未确认，请核对执行日志' });
    }
    apply({ kind: 'release_resource', activityId: 'research', resourceId: 'desk' });
    apply({ kind: 'reserve_resource', activityId: 'writing', resourceId: 'desk' });
    this.#world = draft;
    return this.snapshot();
  }

  #dispatch(action: Action, world = this.#world): void {
    const result = world.dispatch(action);
    const rejection = result.events.find(event => event.type === 'action_rejected');
    if (rejection) throw new Error(String(rejection.details.reason));
  }
}
```


### `tests/test_a0_shared_world_app.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { SharedWorldApp, sharedWorldId } from '../src/workfolk/apps/shared-world.ts';

const kernel = new Kernel();
const app = new SharedWorldApp(kernel.run.bind(kernel), 'first');
const before = app.snapshot();
assert.equal(before.activities.writing.status, 'waiting');
assert.deepEqual(before.resources.desk.reservedBy, ['research']);
assert.equal(before.events.at(-1).resourceId, 'desk');

const after = await app.brief('Verified facts');
assert.equal(after.activities.research.status, 'completed');
assert.equal(after.activities.writing.status, 'ready');
assert.deepEqual(after.activities.writing.inputArtifactIds, ['briefing']);
assert.deepEqual(after.resources.desk.reservedBy, ['writing']);
const events = kernel.history(sharedWorldId);
assert.equal(events.find(event => event.type === 'tool.succeeded').artifact.value, after.artifacts.briefing.body);
await assert.rejects(app.brief('duplicate'), /no longer ready/);

const failure = await new SharedWorldApp(kernel.run.bind(kernel), 'second').brief('');
assert.equal(failure.activities.research.status, 'failed');
assert.equal(failure.activities.writing.status, 'waiting');
assert.deepEqual(failure.artifacts, {});
console.log('A0 Shared World briefing and handoff passed');
```


### `tests/test_a0_boundaries.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { mkdirSync, mkdtempSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { PiActivityRunner } from '../src/workfolk/controllers.ts';
import { PiController } from '../src/workfolk/pi-controller.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { FileJournal } from '../src/workfolk/kernel/journal.ts';
import { SharedWorldApp } from '../src/workfolk/apps/shared-world.ts';
import { initialState, World } from '../src/workfolk/world.ts';
import { offlinePi } from './pi-source-fixture.mjs';

const world = new World(initialState('guards'));
world.registerAgent({ id: 'reader', name: 'Reader', capabilities: ['source-reading'], controller: 'pi',
  status: 'idle', currentActivityId: null });
const activity = { id: 'read', goalId: 'goal-1', kind: 'source-reading', proposedBy: 'reader', ownerId: 'reader' };
let calls = 0;
const tool = { id: 'source-reader', async run() { calls++; return { kind: 'briefing', body: 'facts' }; } };
function runner(fields) {
  const controller = new PiController({ ask: async () => JSON.stringify({ ...activity, ...fields }) });
  return new PiActivityRunner(world, 'reader', controller, tool);
}
await assert.rejects(runner({ inputArtifactIds: ['absent'] }).run(), /not ready/);
await assert.rejects(runner({}).run(), /already exists/);
await assert.rejects(runner({ id: 'other', requiredCapabilities: ['writing'] }).run(), /lacks/);
assert.equal(calls, 0);
assert.deepEqual(world.snapshot().artifacts, {});

// 工具返回之前，执行已被另一条合法 Action 结束。不能把迟到结果当作发布成功。
const late = new PiController({ ask: async () => JSON.stringify({ ...activity, id: 'late' }) });
await assert.rejects(new PiActivityRunner(world, 'reader', late, {
  id: tool.id, async run() {
    world.dispatch({ kind: 'fail_execution', executionId: 'late-execution-1', reason: 'stopped' });
    return { kind: 'briefing', body: 'late result' };
  },
}).run(), /execution is not active/);
assert.deepEqual(world.snapshot().artifacts, {});

world.dispatch({ kind: 'propose_activity', activity: { ...activity, id: 'work' } });
const start = { kind: 'start_execution', activityId: 'work', executionId: 'first' };
world.dispatch(start);
const running = world.snapshot();
assert.equal(running.executions.first.status, 'running');
assert.equal(world.dispatch({ kind: 'wait', activityId: 'work', reason: 'pause' }).events[0].type, 'action_rejected');
world.dispatch({ kind: 'reconcile' });
assert.equal(world.dispatch({ ...start, executionId: 'second' }).events[0].type, 'action_rejected');
assert.deepEqual(world.snapshot().executions, running.executions);
assert.deepEqual(world.snapshot().goals, running.goals);
assert.equal(world.snapshot().activities.work.status, 'running');

function open(kernel, id, runtime) {
  return new SharedWorldApp(kernel.run.bind(kernel), id, runtime);
}

const pi = new Kernel();
const app = open(pi, 'pi', offlinePi('facts'));
const pending = app.brief('facts');
assert.equal(app.snapshot().activities.research.status, 'ready');
await assert.rejects(app.brief('duplicate'));
const result = await pending;
const events = pi.history('shared-world');
assert.equal(events[0].run.session.runtimeId, 'pi');
assert.equal(events.find(event => event.type === 'tool.requested').call.name, 'read_source');
assert.equal(events.find(event => event.type === 'tool.succeeded').artifact.value, result.artifacts.briefing.body);
assert.equal(result.agents.writer.status, 'deciding');
assert.equal(result.activities.writing.blockedReason, null);
for (const runtime of [offlinePi(null), offlinePi('other source'), { id: 'plain', execute: async () => 'invented' }]) {
  const failed = await open(new Kernel(), 'invalid', runtime).brief('facts');
  assert.equal(failed.activities.research.status, 'failed');
  assert.equal(failed.agents.writer.status, 'waiting');
  assert.equal(failed.activities.writing.blockedReason, 'required artifact is missing');
  assert.deepEqual(failed.resources.desk.reservedBy, ['writing']);
  assert.deepEqual(failed.artifacts, {});
}

const root = mkdtempSync(join(tmpdir(), 'wf-a0-journal-'));
try {
  const journal = new FileJournal(join(root, 'offline', 'events.json'));
  const kernel = new Kernel({ journal });
  const atomic = open(kernel, 'atomic');
  const before = atomic.snapshot();
  await assert.rejects(atomic.brief('facts'), /ENOENT/);
  assert.deepEqual(atomic.snapshot(), before);
  assert.deepEqual(kernel.history(), []);
  mkdirSync(join(root, 'offline'));
  assert.equal((await atomic.brief('facts')).activities.research.status, 'completed');

  const save = journal.save.bind(journal);
  journal.save = events => {
    if (events.at(-1).type === 'run.succeeded') throw new Error('terminal write failed');
    save(events);
  };
  const uncertain = open(new Kernel({ journal }), 'late');
  const stopped = await uncertain.brief('facts');
  assert.equal(journal.load().at(-1).type, 'tool.succeeded');
  assert.match(stopped.activities.research.blockedReason, /核对/);
  assert.deepEqual(stopped.artifacts, {});
  await assert.rejects(uncertain.brief('facts'));
} finally {
  rmSync(root, { recursive: true, force: true });
}
console.log('A0 World action guards, Pi handoff and journal failure boundary passed');
```

### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -9,3 +9,5 @@
 await import('./test_k1_tools.mjs');
 await import('./test_k1_pi_runtime.mjs');
 await import('./test_k2_recovery.mjs');
+await import('./test_a0_boundaries.mjs');
+await import('./test_a0_shared_world_app.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_a0_shared_world_app.mjs
node --experimental-strip-types tests/test_a0_boundaries.mjs
```

预期依次输出 `A0 Shared World briefing and handoff passed` 和 `A0 World action guards, Pi handoff and journal failure boundary passed`。第二项使用 K1 的离线消息，不访问模型服务。

## 回归与交接

```bash
npm run build && npm test
```

A1 把 Shared World 注册为 App Package，将私有 World 快照映射成 Host 控制室可读取的投影。 [A1 计划](../../05-app-sdk/plan.md)
