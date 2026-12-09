# A0 Shared World 协作 · V1 实施

研究员和写作者共用一张工作台。写作者要等到简报交付、工作台腾出，才能开始自己的活动。

World 原型可以分配活动和资源。K2 已有独立于 World 的通用执行日志。现在需要让两边对同一次研究使用一致的结果。

在 Shared World 中运行一次研究。写作者同时看到简报依赖和资源让渡，失败时可以看到研究中止。

## 起点

运行仓库 `385e45f` 加上 K2 的已重放改动。使用 TypeScript、Node.js 22 和 npm，从 `workfolk` 根目录执行以下命令。

先应用前置章节的全部代码并通过该章检查。[K2](../../03-kernel-recovery/v1/03-kernel-recovery.md)

从一个 World Goal 和两项 Activity 开始。教学样例让已知的本地资料工具按 App 策略获得短期 Approval。新的 App 注册与浏览器入口在 A1 接入。 [版本计划](plan.md) · [接口](api.md)

## 1. 把资料工具结果送到等待中的写作活动

保留 World 对活动就绪规则的所有权。调用 Kernel 获得确认结果后，由 App 完成领域发布与资源交接。

### `src/workfolk/world.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/world.ts
+++ b/src/workfolk/world.ts
@@ -120,6 +120,7 @@
         const activity = next.activities[action.activityId];
         const resource = next.resources[action.resourceId];
         if (!activity || !resource) return this.rejected(action, revision, 'activity or resource does not exist');
+        activity.resourceIds = [...new Set([...activity.resourceIds, resource.id])];
         if (resource.reservedBy.length >= resource.capacity && !resource.reservedBy.includes(activity.id)) {
           activity.status = 'waiting';
           activity.blockedReason = `resource ${resource.id} is occupied`;
@@ -128,8 +129,8 @@
           break;
         }
         if (!resource.reservedBy.includes(activity.id)) resource.reservedBy.push(activity.id);
-        activity.resourceIds = [...new Set([...activity.resourceIds, resource.id])];
-        if (activity.status === 'waiting' && !activity.blockedReason?.startsWith('required artifact')) {
+        if (activity.status === 'waiting' && activity.inputArtifactIds.every(id => next.artifacts[id]) &&
+          activity.resourceIds.every(id => next.resources[id]?.reservedBy.includes(activity.id))) {
           activity.status = 'ready';
           activity.blockedReason = null;
         }
@@ -140,6 +141,13 @@
         const activity = next.activities[action.activityId];
         if (!activity || !['ready', 'deciding'].includes(activity.status)) return this.rejected(action, revision, 'activity is not ready');
         if (!activity.ownerId || !next.agents[activity.ownerId]) return this.rejected(action, revision, 'activity has no owner', null, action.activityId);
+        if (activity.requiredCapabilities.some(capability => !next.agents[activity.ownerId!].capabilities.includes(capability))) {
+          return this.rejected(action, revision, 'owner lacks an activity capability', activity.ownerId, activity.id);
+        }
+        if (activity.inputArtifactIds.some(id => !next.artifacts[id]) ||
+          activity.resourceIds.some(id => !next.resources[id]?.reservedBy.includes(activity.id))) {
+          return this.rejected(action, revision, 'activity inputs or reservations are missing', activity.ownerId, activity.id);
+        }
         if (next.executions[action.executionId]) return this.rejected(action, revision, 'execution already exists', activity.ownerId, activity.id);
         const goal = next.goals[activity.goalId];
         if (!goal || goal.budget.usedExecutions >= goal.budget.maxExecutions) return this.rejected(action, revision, 'goal execution budget is exhausted', activity.ownerId, activity.id);
@@ -222,7 +230,8 @@
       }
       case 'reconcile': {
         for (const activity of Object.values(next.activities)) {
-          if (activity.status !== 'waiting' || activity.inputArtifactIds.some(id => !next.artifacts[id])) continue;
+          if (activity.status !== 'waiting' || activity.inputArtifactIds.some(id => !next.artifacts[id]) ||
+            activity.resourceIds.some(id => !next.resources[id]?.reservedBy.includes(activity.id))) continue;
           activity.status = 'ready';
           activity.blockedReason = null;
           if (activity.ownerId) next.agents[activity.ownerId].status = 'deciding';
```


### `src/workfolk/apps/shared-world.ts`

创建文件并写入以下完整内容。

```ts
import { consumerActivity } from '../activities.ts';
import { World, initialState } from '../world.ts';
import { exclusiveResource } from '../resources.ts';
import { DeterministicSourceTool } from '../tools.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { Kernel } from '../kernel/execution.ts';
import type { Action } from '../model.ts';

export const sharedWorldId = 'shared-world';

export class SharedWorldApp {
  #world: World;
  #run: Kernel['run'];
  #instanceId: string;

  constructor(run: Kernel['run'], instanceId: string) {
    this.#run = run;
    this.#instanceId = instanceId;
    this.#world = new World(initialState(instanceId));
    this.#world.registerAgent({
      id: 'researcher', name: 'Researcher', controller: 'scripted',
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
    if (this.snapshot().activities.research.status !== 'ready') throw new Error('research is no longer ready');
    const id = this.#instanceId + '/research';
    this.#dispatch({ kind: 'start_execution', activityId: 'research', executionId: id, toolId: 'source-reader' });
    const tool = new DeterministicSourceTool();
    const run = await this.#run({ id, appId: sharedWorldId, workflowId: 'briefing', input: source },
      { id: 'researcher', runtimeId: 'fake' },
      fakeRuntime(async (input, ctx) => (await ctx.callTool(tool.id, input)).value),
      {
        declared: ['source.read'],
        approvals: [{ appId: sharedWorldId, taskId: id, capability: 'source.read', approvedBy: 'world policy', expiresAt: Date.now() + 60_000 }],
        tools: [{ name: tool.id, capability: 'source.read', repeatable: true, async execute(input) {
          return (await tool.run({ source: String(input) })).body;
        } }],
      });
    if (run.status === 'succeeded' && typeof run.output === 'string') {
      this.#dispatch({ kind: 'publish_artifact', activityId: 'research', executionId: id,
        artifact: { id: 'briefing', kind: 'briefing', body: run.output } });
      this.#dispatch({ kind: 'complete_activity', activityId: 'research' });
    } else {
      this.#dispatch({ kind: 'fail_execution', executionId: id, reason: run.error ?? 'research did not complete' });
    }
    this.#dispatch({ kind: 'release_resource', activityId: 'research', resourceId: 'desk' });
    this.#dispatch({ kind: 'reserve_resource', activityId: 'writing', resourceId: 'desk' });
    return this.snapshot();
  }

  #dispatch(action: Action): void {
    const result = this.#world.dispatch(action);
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


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -9,3 +9,4 @@
 await import('./test_k1_tools.mjs');
 await import('./test_k1_pi_runtime.mjs');
 await import('./test_k2_recovery.mjs');
+await import('./test_a0_shared_world_app.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_a0_shared_world_app.mjs
```

预期输出 `A0 Shared World briefing and handoff passed`。

## 回归与交接

```bash
npm run build && npm test
```

A1 把 Shared World 注册为 App Package，将私有 World 快照映射成 Host 控制室可读取的投影。 [A1 计划](../../05-app-sdk/plan.md)
