# K0 Kernel 执行核心 · V1 实施

研究协调者提交一项文本简报任务。脚本 Runtime 返回文本时，调用方能核对哪个 Agent 执行了它，Runtime 抛错时能看到失败原因。

原型把执行记录绑定在 World 的 Activity 上。不同 App 还缺一条共用的执行入口。

同一内存 Kernel 能用确定性 Runtime 跑完一次任务，返回 Run，并按顺序读到开始和终态事件。

## 起点

在现有 `workfolk` 运行仓库根目录执行以下命令，从 `385e45f` 建立相邻工作副本 `workfolk-learning`。需要 Git 和 npm。原型的 `engines` 只写了 `>=22`，但锁定的 Pi 1.4.0 要求 Node.js 至少为 22.19.0。本教程用 22.22.0 复验；若第一条检查失败，请先切换 Node 版本。

```bash
node -e "const [major, minor] = process.versions.node.split('.').map(Number); if (major < 22 || (major === 22 && minor < 19)) throw new Error('Node.js >=22.19.0 required')"
git worktree add --detach ../workfolk-learning 385e45f5a43387c137fd28aa5dbae561a19e4d0e
cd ../workfolk-learning
npm ci
npm test
```

基线应输出七项原型检查。后续所有章节的命令都在这个新副本中执行。 [P0 平台心智模型](../../00-platform-model/v0/platform-model.md)

本章范围是单进程执行、内存状态和 Fake Runtime。工具与授权由 K1 接入，事件落盘和重试由 K2 完成。 [版本计划](plan.md) · [接口](api.md)

## 1. 执行一次简报任务并留下终态

先把任务和单次执行尝试区分开。相同 Runtime 可以执行来自不同 App 的任务，事件仍保留调用 App 的身份。

### `src/workfolk/kernel/model.ts`

创建文件并写入以下完整内容。

```ts
import type { JsonValue } from '../model.ts';

export type Task = {
  id: string;
  appId: string;
  workflowId: string;
  input: JsonValue;
};

export type AgentProfile = { id: string; runtimeId: string };
export type Session = { id: string; agentId: string; runtimeId: string };
export type RunStatus = 'running' | 'succeeded' | 'failed';

export type Run = {
  id: string;
  task: Task;
  attempt: number;
  session: Session;
  status: RunStatus;
  output: JsonValue;
  error: string | null;
};

export type RuntimeContext = { session: Session };
export type Runtime = {
  id: string;
  execute(input: JsonValue, context: RuntimeContext): Promise<JsonValue>;
};

export type RunChange =
  | { type: 'run.started'; run: Run }
  | { type: 'run.succeeded'; output: JsonValue }
  | { type: 'run.failed'; error: string };

export type KernelEvent = RunChange & { appId: string; runId: string; sequence: number };
```


### `src/workfolk/kernel/execution.ts`

创建文件并写入以下完整内容。

```ts
import type { AgentProfile, KernelEvent, Run, RunChange, Runtime, Task } from './model.ts';

export class Kernel {
  #events: KernelEvent[] = [];
  #runs = new Map<string, Run>();

  history(appId?: string): KernelEvent[] {
    return structuredClone(this.#events.filter(event => appId === undefined || event.appId === appId));
  }

  async run(task: Task, agent: AgentProfile, runtime: Runtime): Promise<Run> {
    if (agent.runtimeId !== runtime.id) throw new Error('runtime does not match the agent profile');
    const id = JSON.stringify([task.appId, task.id, 1]);
    if (this.#runs.has(id)) throw new Error('task already has a run');

    const run: Run = {
      id,
      task: structuredClone(task),
      attempt: 1,
      session: { id, agentId: agent.id, runtimeId: runtime.id },
      status: 'running',
      output: null,
      error: null,
    };
    this.#record(run, { type: 'run.started', run });

    let result: RunChange;
    try {
      const output = await runtime.execute(structuredClone(task.input), { session: { ...run.session } });
      result = { type: 'run.succeeded', output };
    } catch (error) {
      result = { type: 'run.failed', error: error instanceof Error ? error.message : String(error) };
    }
    this.#record(run, result);
    return structuredClone(this.#runs.get(run.id)!);
  }

  #record(run: Run, change: RunChange): void {
    const event = structuredClone({
      ...change,
      appId: run.task.appId,
      runId: run.id,
      sequence: this.#events.length + 1,
    });
    this.#events.push(event);
    if (event.type === 'run.started') this.#runs.set(run.id, structuredClone(event.run));
    if (event.type === 'run.succeeded') this.#runs.set(run.id, { ...run, status: 'succeeded', output: event.output });
    if (event.type === 'run.failed') this.#runs.set(run.id, { ...run, status: 'failed', error: event.error });
  }
}
```


### `src/workfolk/kernel/fake-runtime.ts`

创建文件并写入以下完整内容。

```ts
import type { JsonValue } from '../model.ts';
import type { Runtime, RuntimeContext } from './model.ts';

export function fakeRuntime(execute: (input: JsonValue, context: RuntimeContext) => JsonValue | Promise<JsonValue>): Runtime {
  return { id: 'fake', async execute(input, context) { return execute(input, context); } };
}
```


### `tests/test_k0_kernel.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { fakeRuntime } from '../src/workfolk/kernel/fake-runtime.ts';

const kernel = new Kernel();
const agent = { id: 'researcher', runtimeId: 'fake' };
const task = { id: 'brief-1', appId: 'shared-world', workflowId: 'brief', input: 'world facts' };
const run = await kernel.run(task, agent, fakeRuntime((input, context) => ({
  summary: input,
  agent: context.session.agentId,
})));
assert.equal(run.status, 'succeeded');
assert.deepEqual(run.output, { summary: 'world facts', agent: 'researcher' });
await assert.rejects(kernel.run(task, agent, fakeRuntime(() => null)), /already has a run/);

const failed = await kernel.run({ ...task, id: 'failure' }, agent, fakeRuntime(() => { throw new Error('fixture failure'); }));
assert.equal(failed.error, 'fixture failure');
assert.equal(failed.status, 'failed');
assert.deepEqual(kernel.history().map(event => [event.sequence, event.type]), [
  [1, 'run.started'], [2, 'run.succeeded'], [3, 'run.started'], [4, 'run.failed'],
]);
assert.equal(kernel.history('another-app').length, 0);
console.log('K0 kernel execution passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -5,3 +5,4 @@
 await import('./test_v5_tool_boundary.mjs');
 await import('./test_v6_viewer.mjs');
 await import('./test_v7_social_adapter.mjs');
+await import('./test_k0_kernel.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_k0_kernel.mjs
```

预期输出 `K0 kernel execution passed`。

## 2. 生成可直接运行的 JavaScript 构建产物

在 Node 的源码检查之外，用 TypeScript 严格检查并输出 ESM。原型的 World 事件辅助函数曾把 `revision` 和 `sequence` 重复算进参数类型，资源事件也多传了一个空位置。修正元组后，资源 ID 落到已有事件字段。

在 `workfolk-learning` 根目录执行以下命令，同时把 `engines.node` 和锁文件中的要求对齐到 Pi 的最低版本。

```bash
npm pkg set engines.node='>=22.19.0'
npm install --save-dev --save-exact typescript@5.8.3 @types/node@22.15.30
npm pkg set scripts.build='tsc -p tsconfig.json'
```


### `tsconfig.json`

创建文件并写入以下完整内容。

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "noEmitOnError": true,
    "skipLibCheck": true,
    "rewriteRelativeImportExtensions": true
  },
  "include": ["src/workfolk/**/*.ts"]
}
```


### `.gitignore`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/.gitignore
+++ b/.gitignore
@@ -8,3 +8,5 @@
 *.egg-info/
 .coverage
 htmlcov/
+
+/dist/
```


### `src/workfolk/world.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/world.ts
+++ b/src/workfolk/world.ts
@@ -13,17 +13,18 @@
   stateSha256,
 } from './model.ts';

-function event(
-  revision: number,
-  sequence: number,
+type EventDetails = [
   type: string,
   details: Record<string, string | number | boolean>,
-  actorId: string | null = null,
-  activityId: string | null = null,
-  executionId: string | null = null,
-  artifactId: string | null = null,
-  resourceId: string | null = null,
-): WorldEvent {
+  actorId?: string | null,
+  activityId?: string | null,
+  executionId?: string | null,
+  artifactId?: string | null,
+  resourceId?: string | null,
+];
+
+function event(revision: number, sequence: number, ...detailsAndIds: EventDetails): WorldEvent {
+  const [type, details, actorId = null, activityId = null, executionId = null, artifactId = null, resourceId = null] = detailsAndIds;
   return { id: `${revision}-${sequence}`, revision, type, actorId, activityId, executionId, artifactId, resourceId, details };
 }

@@ -90,7 +91,7 @@
     const next = clone(this.state);
     const revision = next.revision + 1;
     const events: WorldEvent[] = [];
-    const add = (...args: Parameters<typeof event>) => events.push(event(revision, events.length + 1, ...args));
+    const add = (...args: EventDetails) => events.push(event(revision, events.length + 1, ...args));
     const reject = (reason: string, actorId: string | null = null, activityId: string | null = null) => {
       add('action_rejected', { reason }, actorId, activityId);
     };
@@ -123,7 +124,7 @@
           activity.status = 'waiting';
           activity.blockedReason = `resource ${resource.id} is occupied`;
           if (activity.ownerId) next.agents[activity.ownerId].status = 'waiting';
-          add('resource_unavailable', { reason: activity.blockedReason }, activity.ownerId, activity.id, null, null, null, resource.id);
+          add('resource_unavailable', { reason: activity.blockedReason }, activity.ownerId, activity.id, null, null, resource.id);
           break;
         }
         if (!resource.reservedBy.includes(activity.id)) resource.reservedBy.push(activity.id);
@@ -132,7 +133,7 @@
           activity.status = 'ready';
           activity.blockedReason = null;
         }
-        add('resource_reserved', { kind: resource.kind }, activity.ownerId, activity.id, null, null, null, resource.id);
+        add('resource_reserved', { kind: resource.kind }, activity.ownerId, activity.id, null, null, resource.id);
         break;
       }
       case 'start_execution': {
```


### 读者检查

```bash
npm run build && node --input-type=module -e "import { Kernel } from './dist/workfolk/kernel/execution.js'; if (new Kernel().history().length) process.exit(1)"
```

预期生成 `dist/workfolk/kernel/execution.js`，Node 加载成功。

## 回归与交接

```bash
npm run build && npm test
```

K1 沿用 Run 和 Session，在 Runtime 上下文中增加受控工具调用。 [K1 计划](../../02-kernel-runtime/plan.md)
