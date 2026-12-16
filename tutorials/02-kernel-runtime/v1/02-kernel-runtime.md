# K1 Runtime 与副作用边界 · V1 实施

简报任务需要调用 `read_source`。工具是否允许由 Kernel 依据 App 声明和具体任务的批准记录判断，Pi 负责模型会话和工具调用循环。

K0 可以运行脚本 Runtime，历史里只有 Run 的开始和结束。

授权调用产生请求、结果和带来源的 Artifact。拒绝保存在同一个 Run 的事件轨迹中。

## 起点

运行仓库 `385e45f` 加上 K0 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[K0](../../01-kernel-execution/v1/01-kernel-execution.md)

验证使用真实 Pi Agent 循环、固定模型流、内存事件和确定性工具。模型服务实连属于部署配置。 [版本计划](plan.md) · [接口](api.md)

## 1. 把工具授权写入同一条 Run 轨迹

外部工具调用的第一条事实是已批准的请求。调用成功之后才有 Artifact 和它引用的输入产物。

### `src/workfolk/kernel/model.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/kernel/model.ts
+++ b/src/workfolk/kernel/model.ts
@@ -5,6 +5,7 @@
   appId: string;
   workflowId: string;
   input: JsonValue;
+  inputArtifactIds?: string[];
 };

 export type AgentProfile = { id: string; runtimeId: string };
@@ -21,7 +22,18 @@
   error: string | null;
 };

-export type RuntimeContext = { session: Session };
+export type Tool = {
+  name: string;
+  capability: string;
+  repeatable: boolean;
+  execute(input: JsonValue): Promise<JsonValue>;
+};
+export type Approval = { appId: string; taskId: string; capability: string; approvedBy: string; expiresAt: number };
+export type ToolAccess = { declared: readonly string[]; approvals: readonly Approval[]; tools: readonly Tool[] };
+export type ToolCall = { id: string; name: string; capability: string; input: JsonValue; repeatable: boolean };
+export type Artifact = { id: string; runId: string; value: JsonValue; inputArtifactIds: string[] };
+
+export type RuntimeContext = { session: Session; callTool(name: string, input: JsonValue): Promise<Artifact> };
 export type Runtime = {
   id: string;
   execute(input: JsonValue, context: RuntimeContext): Promise<JsonValue>;
@@ -30,6 +42,10 @@
 export type RunChange =
   | { type: 'run.started'; run: Run }
   | { type: 'run.succeeded'; output: JsonValue }
-  | { type: 'run.failed'; error: string };
+  | { type: 'run.failed'; error: string }
+  | { type: 'tool.rejected'; name: string; reason: string }
+  | { type: 'tool.requested'; call: ToolCall; approvedBy: string }
+  | { type: 'tool.succeeded'; callId: string; artifact: Artifact }
+  | { type: 'tool.failed'; callId: string; error: string };

 export type KernelEvent = RunChange & { appId: string; runId: string; sequence: number };
```


### `src/workfolk/kernel/execution.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/kernel/execution.ts
+++ b/src/workfolk/kernel/execution.ts
@@ -1,4 +1,7 @@
-import type { AgentProfile, KernelEvent, Run, RunChange, Runtime, Task } from './model.ts';
+import type { JsonValue } from '../model.ts';
+import type {
+  AgentProfile, Artifact, KernelEvent, Run, RunChange, Runtime, Task, ToolAccess, ToolCall,
+} from './model.ts';

 export class Kernel {
   #events: KernelEvent[] = [];
@@ -8,7 +11,8 @@
     return structuredClone(this.#events.filter(event => appId === undefined || event.appId === appId));
   }

-  async run(task: Task, agent: AgentProfile, runtime: Runtime): Promise<Run> {
+  async run(task: Task, agent: AgentProfile, runtime: Runtime,
+    access: ToolAccess = { declared: [], approvals: [], tools: [] }): Promise<Run> {
     if (agent.runtimeId !== runtime.id) throw new Error('runtime does not match the agent profile');
     const id = JSON.stringify([task.appId, task.id, 1]);
     if (this.#runs.has(id)) throw new Error('task already has a run');
@@ -25,14 +29,49 @@
     this.#record(run, { type: 'run.started', run });

     let result: RunChange;
+    let toolIndex = 0;
+    const pendingTools: Promise<Artifact>[] = [];
     try {
-      const output = await runtime.execute(structuredClone(task.input), { session: { ...run.session } });
+      const output = await runtime.execute(structuredClone(task.input), {
+        session: { ...run.session },
+        callTool: (name, input) => {
+          const pending = this.#callTool(run, access, ++toolIndex, name, input);
+          pendingTools.push(pending);
+          void pending.catch(() => {});
+          return pending;
+        },
+      });
       result = { type: 'run.succeeded', output };
     } catch (error) {
       result = { type: 'run.failed', error: error instanceof Error ? error.message : String(error) };
     }
+    await Promise.allSettled(pendingTools);
     this.#record(run, result);
     return structuredClone(this.#runs.get(run.id)!);
+  }
+
+  async #callTool(run: Run, access: ToolAccess, index: number, name: string, input: JsonValue): Promise<Artifact> {
+    if (this.#runs.get(run.id)?.status !== 'running') throw new Error('run is no longer active');
+    const tool = access.tools.find(tool => tool.name === name);
+    const approval = access.approvals.find(item => item.appId === run.task.appId && item.taskId === run.task.id &&
+      item.capability === tool?.capability && item.expiresAt > Date.now());
+    if (!tool || !access.declared.includes(tool.capability) || !approval) {
+      const reason = 'tool is undeclared or unapproved';
+      this.#record(run, { type: 'tool.rejected', name, reason });
+      throw new Error(reason);
+    }
+    const call: ToolCall = { id: run.id + '/tool-' + index, name, input, capability: tool.capability, repeatable: tool.repeatable };
+    this.#record(run, { type: 'tool.requested', call, approvedBy: approval.approvedBy });
+    let value: JsonValue;
+    try {
+      value = await tool.execute(structuredClone(input));
+    } catch (error) {
+      this.#record(run, { type: 'tool.failed', callId: call.id, error: error instanceof Error ? error.message : String(error) });
+      throw error;
+    }
+    const artifact = { id: call.id, runId: run.id, value, inputArtifactIds: [...(run.task.inputArtifactIds ?? [])] };
+    this.#record(run, { type: 'tool.succeeded', callId: call.id, artifact });
+    return structuredClone(artifact);
   }

   #record(run: Run, change: RunChange): void {
```


### `tests/test_k1_tools.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { fakeRuntime } from '../src/workfolk/kernel/fake-runtime.ts';

const kernel = new Kernel();
const agent = { id: 'scribe', runtimeId: 'fake' };
const runtime = fakeRuntime(async (input, ctx) => (await ctx.callTool('read_source', input)).value);
let calls = 0;
const tools = [{ name: 'read_source', capability: 'source.read', repeatable: true, async execute(input) {
  calls += 1;
  return 'brief: ' + input;
} }];
const approvals = [{ appId: 'world', taskId: 'brief', capability: 'source.read', approvedBy: 'owner', expiresAt: Date.now() + 60_000 }];
const task = { appId: 'world', id: 'brief', workflowId: 'briefing', input: 'facts', inputArtifactIds: ['source-1'] };
const ok = await kernel.run(task, agent, runtime, { declared: ['source.read'], approvals, tools });
assert.equal(ok.output, 'brief: facts');
assert.deepEqual(kernel.history('world').map(event => event.type),
  ['run.started', 'tool.requested', 'tool.succeeded', 'run.succeeded']);
assert.deepEqual(kernel.history('world')[2].artifact.inputArtifactIds, ['source-1']);

const denied = await kernel.run({ ...task, appId: 'other' }, agent, runtime, { declared: ['source.read'], approvals, tools });
assert.equal(denied.status, 'failed');
assert.equal(calls, 1);
assert.deepEqual(kernel.history('other').map(event => event.type), ['run.started', 'tool.rejected', 'run.failed']);
console.log('K1 tool authorization passed');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_k1_tools.mjs
```

预期输出 `K1 tool authorization passed`。

## 2. 使用 Pi 的真实工具循环交付简报

Pi 收到模型工具调用后执行 TypeBox 校验，注册工具把源文本递交 Kernel，工具响应随会话回到 Pi。检查只替换模型消息来源，所以会经过注册、执行和工具结果处理。

### `src/workfolk/kernel/pi-runtime.ts`

创建文件并写入以下完整内容。

```ts
import { Agent, type AgentOptions, type AgentTool } from '@earendil-works/pi-agent-core';
import { Type } from 'typebox';
import type { Artifact, Runtime } from './model.ts';

const sourceParams = Type.Object({ source: Type.String() });

export function piSourceRuntime(model: NonNullable<NonNullable<AgentOptions['initialState']>['model']>,
  streamFn: NonNullable<AgentOptions['streamFn']>): Runtime {
  return {
    id: 'pi',
    async execute(input, context) {
      let result: Artifact | undefined;
      const tool: AgentTool<typeof sourceParams> = {
        name: 'read_source',
        label: 'Read source',
        description: 'Create a briefing from the supplied source text.',
        parameters: sourceParams,
        async execute(_callId, args) {
          result = await context.callTool('read_source', args.source);
          return { content: [{ type: 'text', text: JSON.stringify(result.value) }], details: undefined };
        },
      };
      const agent = new Agent({
        initialState: { model, tools: [tool], systemPrompt: 'Use read_source to produce the briefing.' },
        streamFn,
      });
      await agent.prompt(JSON.stringify(input));
      const last = agent.state.messages.findLast(message => message.role === 'assistant');
      if (!last || last.stopReason !== 'stop') throw new Error('Pi did not finish the session');
      if (!result) throw new Error('Pi session produced no successful tool result');
      return result.value;
    },
  };
}
```


### `tests/pi-source-fixture.mjs`

创建这个只替换模型消息的夹具。`source` 为 `null` 时模型只返回文本；其余输入会发起一次工具调用。A0 将复用它来核对简报是否真正进入 World。

```js
import { createAssistantMessageEventStream } from '@earendil-works/pi-ai';
import { piSourceRuntime } from '../src/workfolk/kernel/pi-runtime.ts';

const model = {
  id: 'fixture', name: 'Offline fixture', provider: 'openai', api: 'openai-completions',
  baseUrl: 'http://127.0.0.1', input: ['text'], reasoning: false, contextWindow: 8192, maxTokens: 512,
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
};
function scriptedStream(source) {
  return (_model, context) => {
    const requested = source !== null && !context.messages.some(message => message.role === 'toolResult');
    const message = {
      role: 'assistant', api: model.api, provider: model.provider, model: model.id,
      usage: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, totalTokens: 0,
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0 } },
      timestamp: Date.now(),
      stopReason: requested ? 'toolUse' : 'stop',
      content: requested
        ? [{ type: 'toolCall', id: 'pi-call-1', name: 'read_source', arguments: { source } }]
        : [{ type: 'text', text: 'Done.' }],
    };
    const stream = createAssistantMessageEventStream();
    stream.push({ type: 'done', reason: message.stopReason, message });
    return stream;
  };
}

export function offlinePi(source) {
  return piSourceRuntime(model, scriptedStream(source));
}
```

### `tests/test_k1_pi_runtime.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { offlinePi } from './pi-source-fixture.mjs';

const kernel = new Kernel();
const agent = { id: 'researcher', runtimeId: 'pi' };
for (const [id, source, expected] of [
  ['success', 'facts', 'succeeded'], ['denied', 'facts', 'failed'], ['tool-error', '', 'failed'], ['text', null, 'failed'],
]) {
  const task = { id, appId: 'shared-world', workflowId: 'brief', input: 'read source' };
  let calls = 0;
  const access = {
    declared: ['source.read'],
    approvals: id === 'denied' ? [] : [{ appId: task.appId, taskId: id, capability: 'source.read', approvedBy: 'fixture', expiresAt: Date.now() + 60_000 }],
    tools: [{ name: 'read_source', capability: 'source.read', repeatable: true, async execute(input) {
      calls += 1;
      if (!input) throw new Error('empty source');
      return 'facts: ' + input;
    } }],
  };
  const run = await kernel.run(task, agent, offlinePi(source), access);
  assert.equal(run.status, expected);
  const events = kernel.history().filter(event => event.runId === run.id);
  assert.equal(calls, Number(id === 'success' || id === 'tool-error'));
  assert.equal(events.some(event => event.type === 'tool.rejected'), id === 'denied');
  assert.equal(events.some(event => event.type === 'tool.succeeded'), id === 'success');
  assert.equal(events.some(event => event.type === 'tool.failed'), id === 'tool-error');
  if (id === 'success') assert.equal(run.output, 'facts: facts');
}
console.log('K1 Pi tool loop passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -6,3 +6,5 @@
 await import('./test_v6_viewer.mjs');
 await import('./test_v7_social_adapter.mjs');
 await import('./test_k0_kernel.mjs');
+await import('./test_k1_tools.mjs');
+await import('./test_k1_pi_runtime.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_k1_pi_runtime.mjs
```

预期输出 `K1 Pi tool loop passed`。

## 回归与交接

```bash
npm run build && npm test
```

K2 持久化工具请求和结果，在重启时据此判断能否安全继续。 [K2 计划](../../03-kernel-recovery/plan.md)
