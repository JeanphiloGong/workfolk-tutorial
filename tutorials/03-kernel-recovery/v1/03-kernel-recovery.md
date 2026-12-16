# K2 事件、检查点与恢复 · V1 实施

简报工具已返回或者写入效果尚不确定时，执行进程可能中断。接手者先检查可确认的历史，再决定能否重开 Run。

K1 的授权、请求和结果事件只保存在内存中。

持久化有完整性标记的事件，第二个进程可还原 Run，安全的失败或过期任务可以创建新尝试。

## 起点

运行仓库 `385e45f` 加上 K1 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[K1](../../02-kernel-runtime/v1/02-kernel-runtime.md)

教学存储使用本地单写入者文件和原子替换。多写入者协调、电源故障持久性和外部副作用对账需要生产存储与工具协议。 [版本计划](plan.md) · [接口](api.md)

## 1. 提交事件并用独立进程恢复执行事实

事件先写入文件，成功后才推进内存。重启只读已确认事件。Lease 和工具的可重复属性共同决定能否重新执行。工具请求已提交而结果缺失时，不能推断动作没有发生；E0 会用一次速记升级演练这种情况。本章恢复的是单个 Run，不负责调度多个步骤，也不保存 App 投影。

### `src/workfolk/kernel/model.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/kernel/model.ts
+++ b/src/workfolk/kernel/model.ts
@@ -10,12 +10,13 @@

 export type AgentProfile = { id: string; runtimeId: string };
 export type Session = { id: string; agentId: string; runtimeId: string };
-export type RunStatus = 'running' | 'succeeded' | 'failed';
+export type RunStatus = 'running' | 'succeeded' | 'failed' | 'cancelled' | 'interrupted';

 export type Run = {
   id: string;
   task: Task;
   attempt: number;
+  leaseUntil: number;
   session: Session;
   status: RunStatus;
   output: JsonValue;
@@ -43,6 +44,7 @@
   | { type: 'run.started'; run: Run }
   | { type: 'run.succeeded'; output: JsonValue }
   | { type: 'run.failed'; error: string }
+  | { type: 'run.cancelled' | 'run.interrupted'; error: string }
   | { type: 'tool.rejected'; name: string; reason: string }
   | { type: 'tool.requested'; call: ToolCall; approvedBy: string }
   | { type: 'tool.succeeded'; callId: string; artifact: Artifact }
```


### `src/workfolk/kernel/journal.ts`

创建文件并写入以下完整内容。

```ts
import { createHash, randomUUID } from 'node:crypto';
import { readFileSync, renameSync, rmSync, writeFileSync } from 'node:fs';
import type { KernelEvent, Run } from './model.ts';

function digest(events: KernelEvent[]): string {
  return createHash('sha256').update(JSON.stringify(events)).digest('hex');
}

export class FileJournal {
  readonly path: string;

  constructor(path: string) {
    this.path = path;
  }

  load(): KernelEvent[] {
    let json: string;
    try {
      json = readFileSync(this.path, 'utf8');
    } catch (error) {
      if ((error as NodeJS.ErrnoException).code === 'ENOENT') return [];
      throw error;
    }

    let record: { version?: number; events?: KernelEvent[]; checkpoint?: { sequence: number; digest: string } };
    try {
      record = JSON.parse(json);
    } catch (error) {
      throw new Error('incomplete or invalid journal: ' + this.path, { cause: error });
    }
    if (record?.version !== 1) throw new Error('unsupported journal version: ' + this.path);
    const { events, checkpoint } = record;
    if (!Array.isArray(events) || !checkpoint || checkpoint.sequence !== events.length || checkpoint.digest !== digest(events)) {
      throw new Error('checkpoint does not match journal: ' + this.path);
    }
    return events;
  }

  save(events: KernelEvent[]): void {
    const temp = this.path + '.' + randomUUID() + '.tmp';
    try {
      writeFileSync(temp, JSON.stringify({ version: 1, events, checkpoint: { sequence: events.length, digest: digest(events) } }),
        { flag: 'wx', mode: 0o600 });
      renameSync(temp, this.path);
    } finally {
      rmSync(temp, { force: true });
    }
  }
}

export function applyRunEvent(runs: Map<string, Run>, event: KernelEvent): void {
  if (event.type === 'run.started') {
    if (runs.has(event.runId) || event.run.id !== event.runId || event.run.task.appId !== event.appId) {
      throw new Error('invalid run start at event ' + event.sequence);
    }
    runs.set(event.runId, event.run);
    return;
  }
  const run = runs.get(event.runId);
  if (!run || run.task.appId !== event.appId || run.status !== 'running') {
    throw new Error('invalid run transition at event ' + event.sequence);
  }
  if (event.type === 'run.succeeded') runs.set(run.id, { ...run, status: 'succeeded', output: event.output });
  if (event.type === 'run.failed') runs.set(run.id, { ...run, status: 'failed', error: event.error });
  if (event.type === 'run.cancelled') runs.set(run.id, { ...run, status: 'cancelled', error: event.error });
  if (event.type === 'run.interrupted') runs.set(run.id, { ...run, status: 'interrupted', error: event.error });
}

export function replayRuns(events: KernelEvent[]): Map<string, Run> {
  const runs = new Map<string, Run>();
  for (const [index, event] of events.entries()) {
    if (event.sequence !== index + 1) throw new Error('invalid sequence at event ' + (index + 1));
    applyRunEvent(runs, event);
  }
  return runs;
}
```


### `src/workfolk/kernel/execution.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/kernel/execution.ts
+++ b/src/workfolk/kernel/execution.ts
@@ -1,11 +1,25 @@
 import type { JsonValue } from '../model.ts';
+import { applyRunEvent, FileJournal, replayRuns } from './journal.ts';
 import type {
   AgentProfile, Artifact, KernelEvent, Run, RunChange, Runtime, Task, ToolAccess, ToolCall,
 } from './model.ts';

 export class Kernel {
-  #events: KernelEvent[] = [];
-  #runs = new Map<string, Run>();
+  #events: KernelEvent[];
+  #runs: Map<string, Run>;
+  #journal: FileJournal | undefined;
+  #clock: () => number;
+  #leaseMs: number;
+
+  constructor({ journal, clock = Date.now, leaseMs = 30_000 }: {
+    journal?: FileJournal; clock?: () => number; leaseMs?: number;
+  } = {}) {
+    this.#journal = journal;
+    this.#clock = clock;
+    this.#leaseMs = leaseMs;
+    this.#events = journal?.load() ?? [];
+    this.#runs = replayRuns(this.#events);
+  }

   history(appId?: string): KernelEvent[] {
     return structuredClone(this.#events.filter(event => appId === undefined || event.appId === appId));
@@ -13,14 +27,42 @@

   async run(task: Task, agent: AgentProfile, runtime: Runtime,
     access: ToolAccess = { declared: [], approvals: [], tools: [] }): Promise<Run> {
+    return this.#start(task, agent, runtime, access, 1);
+  }
+
+  cancel(runId: string): void {
+    const run = this.#runs.get(runId);
+    if (!run || run.status !== 'running') throw new Error('run is no longer active');
+    this.#record(run, { type: 'run.cancelled', error: 'cancelled by caller' });
+  }
+
+  async retry(runId: string, agent: AgentProfile, runtime: Runtime,
+    access: ToolAccess = { declared: [], approvals: [], tools: [] }): Promise<Run> {
+    const run = this.#runs.get(runId);
+    if (!run || run.status === 'succeeded' || (run.status === 'running' && run.leaseUntil > this.#clock())) {
+      throw new Error('run cannot be retried');
+    }
     if (agent.runtimeId !== runtime.id) throw new Error('runtime does not match the agent profile');
-    const id = JSON.stringify([task.appId, task.id, 1]);
+    if (this.#events.some(event => event.appId === run.task.appId && event.runId === runId &&
+      event.type === 'tool.requested' && !event.call.repeatable)) {
+      throw new Error('non-repeatable effect requires inspection');
+    }
+    const nextId = JSON.stringify([run.task.appId, run.task.id, run.attempt + 1]);
+    if (this.#runs.has(nextId)) throw new Error('run already has a retry');
+    if (run.status === 'running') this.#record(run, { type: 'run.interrupted', error: 'lease expired' });
+    return this.#start(run.task, agent, runtime, access, run.attempt + 1);
+  }
+
+  async #start(task: Task, agent: AgentProfile, runtime: Runtime, access: ToolAccess, attempt: number): Promise<Run> {
+    if (agent.runtimeId !== runtime.id) throw new Error('runtime does not match the agent profile');
+    const id = JSON.stringify([task.appId, task.id, attempt]);
     if (this.#runs.has(id)) throw new Error('task already has a run');

     const run: Run = {
       id,
       task: structuredClone(task),
-      attempt: 1,
+      attempt,
+      leaseUntil: this.#clock() + this.#leaseMs,
       session: { id, agentId: agent.id, runtimeId: runtime.id },
       status: 'running',
       output: null,
@@ -30,11 +72,13 @@

     let result: RunChange;
     let toolIndex = 0;
+    let acceptingTools = true;
     const pendingTools: Promise<Artifact>[] = [];
     try {
       const output = await runtime.execute(structuredClone(task.input), {
         session: { ...run.session },
         callTool: (name, input) => {
+          if (!acceptingTools) return Promise.reject(new Error('runtime is finished'));
           const pending = this.#callTool(run, access, ++toolIndex, name, input);
           pendingTools.push(pending);
           void pending.catch(() => {});
@@ -45,16 +89,17 @@
     } catch (error) {
       result = { type: 'run.failed', error: error instanceof Error ? error.message : String(error) };
     }
+    acceptingTools = false;
     await Promise.allSettled(pendingTools);
-    this.#record(run, result);
+    if (this.#canFinish(run)) this.#record(run, result);
     return structuredClone(this.#runs.get(run.id)!);
   }

   async #callTool(run: Run, access: ToolAccess, index: number, name: string, input: JsonValue): Promise<Artifact> {
-    if (this.#runs.get(run.id)?.status !== 'running') throw new Error('run is no longer active');
+    if (!this.#canFinish(run)) throw new Error('run is no longer active');
     const tool = access.tools.find(tool => tool.name === name);
     const approval = access.approvals.find(item => item.appId === run.task.appId && item.taskId === run.task.id &&
-      item.capability === tool?.capability && item.expiresAt > Date.now());
+      item.capability === tool?.capability && item.expiresAt > this.#clock());
     if (!tool || !access.declared.includes(tool.capability) || !approval) {
       const reason = 'tool is undeclared or unapproved';
       this.#record(run, { type: 'tool.rejected', name, reason });
@@ -66,12 +111,19 @@
     try {
       value = await tool.execute(structuredClone(input));
     } catch (error) {
-      this.#record(run, { type: 'tool.failed', callId: call.id, error: error instanceof Error ? error.message : String(error) });
+      if (this.#canFinish(run)) {
+        this.#record(run, { type: 'tool.failed', callId: call.id, error: error instanceof Error ? error.message : String(error) });
+      }
       throw error;
     }
+    if (!this.#canFinish(run)) throw new Error('run is no longer active');
     const artifact = { id: call.id, runId: run.id, value, inputArtifactIds: [...(run.task.inputArtifactIds ?? [])] };
     this.#record(run, { type: 'tool.succeeded', callId: call.id, artifact });
     return structuredClone(artifact);
+  }
+
+  #canFinish(run: Run): boolean {
+    return this.#runs.get(run.id)?.status === 'running' && this.#clock() < run.leaseUntil;
   }

   #record(run: Run, change: RunChange): void {
@@ -81,9 +133,8 @@
       runId: run.id,
       sequence: this.#events.length + 1,
     });
+    this.#journal?.save([...this.#events, event]);
+    applyRunEvent(this.#runs, event);
     this.#events.push(event);
-    if (event.type === 'run.started') this.#runs.set(run.id, structuredClone(event.run));
-    if (event.type === 'run.succeeded') this.#runs.set(run.id, { ...run, status: 'succeeded', output: event.output });
-    if (event.type === 'run.failed') this.#runs.set(run.id, { ...run, status: 'failed', error: event.error });
   }
 }
```


### `src/workfolk/kernel/replay-file.ts`

创建文件并写入以下完整内容。

```ts
import { FileJournal, replayRuns } from './journal.ts';

const path = process.argv[2];
if (!path) throw new Error('Usage: node replay-file.js <journal>');
const events = new FileJournal(path).load();
console.log(JSON.stringify({ sequence: events.length, runs: [...replayRuns(events).values()] }));
```


### `tests/test_k2_recovery.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { execFileSync } from 'node:child_process';
import { mkdtempSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { fakeRuntime } from '../src/workfolk/kernel/fake-runtime.ts';
import { FileJournal } from '../src/workfolk/kernel/journal.ts';

const tmp = mkdtempSync(join(tmpdir(), 'workfolk-k2-'));
try {
  const journal = new FileJournal(join(tmp, 'events.json'));
  const agent = { id: 'scribe', runtimeId: 'fake' };
  const task = { id: 'brief', appId: 'shared-world', workflowId: 'brief', input: 'facts' };
  const failed = await new Kernel({ journal }).run(task, agent, fakeRuntime(() => { throw new Error('stop'); }));
  const restarted = new Kernel({ journal });
  const recovered = await restarted.retry(failed.id, agent, fakeRuntime(input => input));
  assert.equal(recovered.attempt, 2);
  assert.equal(recovered.status, 'succeeded');
  await assert.rejects(restarted.retry(failed.id, agent, fakeRuntime(() => 'again')), /already has a retry/);

  const child = JSON.parse(execFileSync(process.execPath, ['--experimental-strip-types',
    'src/workfolk/kernel/replay-file.ts', journal.path], { encoding: 'utf8' }));
  assert.deepEqual(child.runs, [failed, recovered]);
  assert.equal(child.sequence, 4);

  let clock = 100;
  const expiring = new Kernel({ clock: () => clock, leaseMs: 10 });
  let finish;
  const late = expiring.run(task, agent, fakeRuntime(() => new Promise(resolve => { finish = resolve; })));
  const first = expiring.history()[0].run;
  await assert.rejects(expiring.retry(first.id, agent, fakeRuntime(() => 'too soon')), /cannot be retried/);
  clock += 10;
  const replacement = await expiring.retry(first.id, agent, fakeRuntime(() => 'fresh'));
  finish('late');
  assert.equal((await late).status, 'interrupted');
  assert.equal(replacement.output, 'fresh');
  assert.equal(expiring.history().some(event => event.output === 'late'), false);

  const guarded = new Kernel();
  let confirm;
  const effect = guarded.run(task, agent, fakeRuntime(async (input, ctx) => (await ctx.callTool('change', input)).value), {
    declared: ['fixture.change'],
    approvals: [{ appId: task.appId, taskId: task.id, capability: 'fixture.change', approvedBy: 'fixture', expiresAt: Date.now() + 60_000 }],
    tools: [{ name: 'change', capability: 'fixture.change', repeatable: false,
      execute: () => new Promise(resolve => { confirm = resolve; }) }],
  });
  const active = guarded.history()[0].run;
  guarded.cancel(active.id);
  confirm('late effect');
  assert.equal((await effect).status, 'cancelled');
  await assert.rejects(guarded.retry(active.id, agent, fakeRuntime(() => null)), /requires inspection/);
  assert.deepEqual(guarded.history().map(event => event.type), ['run.started', 'tool.requested', 'run.cancelled']);

  writeFileSync(journal.path, '{"version":1');
  assert.throws(() => journal.load(), /incomplete or invalid journal/);
  writeFileSync(journal.path, '{"version":2}');
  assert.throws(() => journal.load(), /unsupported journal version/);
  writeFileSync(journal.path, '{"version":1,"events":[],"checkpoint":{"sequence":1,"digest":"bad"}}');
  assert.throws(() => journal.load(), /checkpoint does not match journal/);
  console.log('K2 independent replay and recovery passed');
} finally {
  rmSync(tmp, { recursive: true });
}
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -8,3 +8,4 @@
 await import('./test_k0_kernel.mjs');
 await import('./test_k1_tools.mjs');
 await import('./test_k1_pi_runtime.mjs');
+await import('./test_k2_recovery.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_k2_recovery.mjs
```

预期输出 `K2 independent replay and recovery passed`。

## 回归与交接

```bash
npm run build && npm test
```

A0 把活动规则留在 World，使用本章的 Kernel 执行工具并引用确认事件。 [A0 计划](../../04-shared-world-app/plan.md)
