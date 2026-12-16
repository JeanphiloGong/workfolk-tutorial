# A1 App SDK、Host 与控制室 · V1 实施

研究员从浏览器提交资料。写作者从控制室看到工作台交接，也能回看提交前的等待状态。

A0 的调用方需要直接构造 Shared World。接入第二个 App 时，Host 需要通用的安装、命令和读模型入口，以及检测旧页面状态的方法。

安装 Shared World Package，从浏览器提交命令、观察真实结果和拒绝原因，再按 revision 查询历史投影。

## 起点

运行仓库 `385e45f` 加上 A0 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[A0](../../04-shared-world-app/v1/04-shared-world-app.md)

Host 仅监听 127.0.0.1，运行本地可信 TypeScript App，HTTP 服务供本机单操作者使用。投影帧保存在本进程，重启后回放已落盘的 Kernel Event 使用 K2 的独立入口。 [版本计划](plan.md) · [接口](api.md)

## 1. 固定安装范围与命令 revision

把 App ID、Capability 和 Task 的作用域交给 Host 确定。App 只提交业务 Task 和短期授权信息。写操作按 App 串行，观察者读取提交完成的帧。

### `src/workfolk/app-sdk/host.ts`

创建文件并写入以下完整内容。

```ts
import { randomUUID } from 'node:crypto';
import type { Kernel } from '../kernel/execution.ts';
import type { AgentProfile, Approval, KernelEvent, Run, Runtime, Task, Tool } from '../kernel/model.ts';
import type { JsonValue } from '../model.ts';

export type Manifest = {
  id: string;
  name: string;
  version: number;
  sdkVersion: 1;
  capabilities: readonly string[];
};

type Grant = Pick<Approval, 'capability' | 'approvedBy' | 'expiresAt'>;
export type ScopedRun = (
  task: Omit<Task, 'appId'>,
  agent: AgentProfile,
  runtime: Runtime,
  access?: { tools: readonly Tool[]; grants: readonly Grant[] },
) => Promise<Run>;

export type AppInstance = {
  commands: Readonly<Record<string, (input: JsonValue) => void | Promise<void>>>;
  project(): JsonValue;
};

export type AppPackage = {
  manifest: Manifest;
  open(run: ScopedRun, instanceId: string): AppInstance;
};

export type Frame = {
  version: number;
  revision: number;
  command: string | null;
  projection: JsonValue;
  events: KernelEvent[];
};

export class CommandError extends Error {
  readonly status: 400 | 403 | 404 | 409;

  constructor(status: 400 | 403 | 404 | 409, message: string) {
    super(message);
    this.status = status;
  }
}

type Installed = { manifest: Manifest; instance: AppInstance; frames: Frame[]; busy: boolean };

export class AppHost {
  #kernel: Kernel;
  #apps = new Map<string, Installed>();

  constructor(kernel: Kernel) {
    this.#kernel = kernel;
  }

  install(pkg: AppPackage): Frame {
    const manifest = structuredClone(pkg.manifest);
    if (!/^[a-z][a-z0-9-]*$/.test(manifest.id) || manifest.sdkVersion !== 1 ||
      !Number.isSafeInteger(manifest.version) || manifest.version < 1) {
      throw new Error('incompatible App manifest');
    }
    if (this.#apps.has(manifest.id)) throw new CommandError(409, 'App 已安装');
    const instanceId = randomUUID();
    const run: ScopedRun = (task, agent, runtime, access) => {
      const taskId = JSON.stringify([instanceId, task.id]);
      return this.#kernel.run({ ...task, id: taskId, appId: manifest.id }, agent, runtime, {
        declared: manifest.capabilities,
        tools: access?.tools ?? [],
        approvals: (access?.grants ?? []).map(grant => ({ ...grant, appId: manifest.id, taskId })),
      });
    };
    const instance = pkg.open(run, instanceId);
    const frame: Frame = {
      version: manifest.version, revision: 0, command: null,
      projection: structuredClone(instance.project()), events: [],
    };
    this.#apps.set(manifest.id, { manifest, instance, frames: [frame], busy: false });
    return structuredClone(frame);
  }

  list(): Manifest[] {
    return structuredClone([...this.#apps.values()].map(app => app.manifest));
  }

  current(id: string): Frame {
    return structuredClone(this.#installed(id).frames.at(-1)!);
  }

  replay(id: string): Frame[] {
    return structuredClone(this.#installed(id).frames);
  }

  async submit(id: string, name: string, input: JsonValue, expectedRevision: number): Promise<Frame> {
    const app = this.#installed(id);
    const previous = app.frames.at(-1)!;
    if (app.busy || previous.revision !== expectedRevision) throw new CommandError(409, '状态已更新，请重新确认');
    if (!Object.hasOwn(app.instance.commands, name)) throw new CommandError(404, '找不到命令');

    app.busy = true;
    const lastSequence = this.#kernel.history(id).at(-1)?.sequence ?? 0;
    try {
      await app.instance.commands[name](structuredClone(input));
      const frame: Frame = {
        version: app.manifest.version,
        revision: previous.revision + 1,
        command: name,
        projection: structuredClone(app.instance.project()),
        events: this.#kernel.history(id).filter(event => event.sequence > lastSequence),
      };
      app.frames.push(frame);
      return structuredClone(frame);
    } finally {
      app.busy = false;
    }
  }

  #installed(id: string): Installed {
    const app = this.#apps.get(id);
    if (!app) throw new CommandError(404, '找不到已安装的 App');
    return app;
  }
}
```


### `src/workfolk/apps/shared-world.ts`

保留 A0 的工作副本和结果核对。把 Task 的命名空间及授权绑定交给 Host，用 `createSharedWorldPackage(runtime?)` 选择执行器。默认包使用本地 Fake Runtime，读者检查另装一次 K1 的 Pi 适配器。

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/apps/shared-world.ts
+++ b/src/workfolk/apps/shared-world.ts
@@ -3,7 +3,7 @@
 import { exclusiveResource } from '../resources.ts';
 import { DeterministicSourceTool } from '../tools.ts';
 import { fakeRuntime } from '../kernel/fake-runtime.ts';
-import type { Kernel } from '../kernel/execution.ts';
+import { CommandError, type AppPackage, type ScopedRun } from '../app-sdk/host.ts';
 import type { Run, Runtime } from '../kernel/model.ts';
 import type { Action } from '../model.ts';

@@ -11,12 +11,12 @@

 export class SharedWorldApp {
   #world: World;
-  #run: Kernel['run'];
+  #run: ScopedRun;
   #instanceId: string;
   #runtime: Runtime;
   #busy = false;

-  constructor(run: Kernel['run'], instanceId: string, runtime?: Runtime) {
+  constructor(run: ScopedRun, instanceId: string, runtime?: Runtime) {
     this.#run = run;
     this.#instanceId = instanceId;
     this.#runtime = runtime ?? fakeRuntime(async (input, ctx) => (await ctx.callTool('read_source', input)).value);
@@ -49,7 +49,7 @@
   }

   async brief(source: string) {
-    if (this.#busy || this.snapshot().activities.research.status !== 'ready') throw new Error('research is no longer ready');
+    if (this.#busy || this.snapshot().activities.research.status !== 'ready') throw new CommandError(409, '研究已开始或已结束');
     this.#busy = true;
     try {
       return await this.#research(source);
@@ -82,10 +82,9 @@
     };
     let run: Run | undefined;
     try {
-      run = await this.#run({ id, appId: sharedWorldId, workflowId: 'briefing', input: source },
+      run = await this.#run({ id: 'research', workflowId: 'briefing', input: source },
         { id: 'researcher', runtimeId: runtime.id }, runtime, {
-          declared: ['source.read'],
-          approvals: [{ appId: sharedWorldId, taskId: id, capability: 'source.read', approvedBy: 'world policy', expiresAt: Date.now() + 60_000 }],
+          grants: [{ capability: 'source.read', approvedBy: 'world policy', expiresAt: Date.now() + 60_000 }],
           tools: [{ name: 'read_source', capability: 'source.read', repeatable: true, async execute(input) {
             if (input !== source) throw new Error('source does not match the request');
             return (await tool.run({ source })).body;
@@ -114,3 +113,34 @@
     if (rejection) throw new Error(String(rejection.details.reason));
   }
 }
+
+export function createSharedWorldPackage(runtime?: Runtime): AppPackage {
+  return {
+    manifest: { id: sharedWorldId, name: 'Shared World', version: 1, sdkVersion: 1, capabilities: ['source.read'] },
+    open(run, instanceId) {
+      const world = new SharedWorldApp(run, instanceId, runtime);
+      return {
+        commands: {
+          async brief(input) {
+            if (typeof input !== 'string' || input.length > 500) throw new CommandError(400, '资料需要是 500 字以内的文本');
+            await world.brief(input);
+          },
+        },
+        project() {
+          const state = world.snapshot();
+          return {
+            research: state.activities.research.status,
+            researchError: state.activities.research.blockedReason,
+            writing: state.activities.writing.status,
+            writer: state.agents.writer.status,
+            blockedReason: state.activities.writing.blockedReason,
+            desk: state.resources.desk.reservedBy,
+            briefing: state.artifacts.briefing?.body ?? null,
+          };
+        },
+      };
+    },
+  };
+}
+
+export const sharedWorldPackage = createSharedWorldPackage();
```


### `tests/test_a0_shared_world_app.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/test_a0_shared_world_app.mjs
+++ b/tests/test_a0_shared_world_app.mjs
@@ -1,25 +1,64 @@
 import assert from 'node:assert/strict';
+import { mkdirSync, mkdtempSync, rmSync } from 'node:fs';
+import { tmpdir } from 'node:os';
+import { join } from 'node:path';
 import { Kernel } from '../src/workfolk/kernel/execution.ts';
-import { SharedWorldApp, sharedWorldId } from '../src/workfolk/apps/shared-world.ts';
+import { FileJournal } from '../src/workfolk/kernel/journal.ts';
+import { AppHost } from '../src/workfolk/app-sdk/host.ts';
+import { createSharedWorldPackage, sharedWorldPackage, sharedWorldId } from '../src/workfolk/apps/shared-world.ts';
+import { offlinePi } from './pi-source-fixture.mjs';

 const kernel = new Kernel();
-const app = new SharedWorldApp(kernel.run.bind(kernel), 'first');
-const before = app.snapshot();
-assert.equal(before.activities.writing.status, 'waiting');
-assert.deepEqual(before.resources.desk.reservedBy, ['research']);
-assert.equal(before.events.at(-1).resourceId, 'desk');
+const host = new AppHost(kernel);
+const before = host.install(sharedWorldPackage);
+assert.equal(before.projection.writing, 'waiting');
+assert.deepEqual(before.projection.desk, ['research']);

-const after = await app.brief('Verified facts');
-assert.equal(after.activities.research.status, 'completed');
-assert.equal(after.activities.writing.status, 'ready');
-assert.deepEqual(after.activities.writing.inputArtifactIds, ['briefing']);
-assert.deepEqual(after.resources.desk.reservedBy, ['writing']);
+const after = await host.submit(sharedWorldId, 'brief', 'Verified facts', 0);
+assert.equal(after.projection.research, 'completed');
+assert.equal(after.projection.writing, 'ready');
+assert.equal(after.projection.writer, 'deciding');
+assert.equal(after.projection.blockedReason, null);
+assert.deepEqual(after.projection.desk, ['writing']);
 const events = kernel.history(sharedWorldId);
-assert.equal(events.find(event => event.type === 'tool.succeeded').artifact.value, after.artifacts.briefing.body);
-await assert.rejects(app.brief('duplicate'), /no longer ready/);
+assert.equal(events.find(event => event.type === 'tool.succeeded').artifact.value, after.projection.briefing);
+await assert.rejects(host.submit(sharedWorldId, 'brief', 'duplicate', 1), /研究已开始或已结束/);

-const failure = await new SharedWorldApp(kernel.run.bind(kernel), 'second').brief('');
-assert.equal(failure.activities.research.status, 'failed');
-assert.equal(failure.activities.writing.status, 'waiting');
-assert.deepEqual(failure.artifacts, {});
+const second = new AppHost(new Kernel());
+second.install(sharedWorldPackage);
+const failure = await second.submit(sharedWorldId, 'brief', '', 0);
+assert.equal(failure.projection.research, 'failed');
+assert.equal(failure.projection.writing, 'waiting');
+assert.equal(failure.projection.writer, 'waiting');
+assert.equal(failure.projection.blockedReason, 'required artifact is missing');
+assert.equal(failure.projection.briefing, null);
+
+for (const allowed of [true, false]) {
+  const scoped = new AppHost(new Kernel());
+  const pkg = createSharedWorldPackage(offlinePi('facts'));
+  if (!allowed) pkg.manifest.capabilities = [];
+  scoped.install(pkg);
+  const frame = await scoped.submit(sharedWorldId, 'brief', 'facts', 0);
+  assert.equal(frame.events[0].run.session.runtimeId, 'pi');
+  assert.equal(frame.events.some(event => event.type === 'tool.rejected'), !allowed);
+  assert.equal(frame.events.some(event => event.type === 'tool.requested'), allowed);
+  assert.equal(frame.projection.briefing, allowed ? 'Facts from supplied source:\nfacts' : null);
+}
+
+const root = mkdtempSync(join(tmpdir(), 'wf-a1-'));
+try {
+  const journal = new FileJournal(join(root, 'offline', 'events.json'));
+  const durable = new AppHost(new Kernel({ journal }));
+  const initial = durable.install(sharedWorldPackage);
+  const submit = () => durable.submit(sharedWorldId, 'brief', 'facts', 0);
+  await assert.rejects(submit(), /ENOENT/);
+  assert.deepEqual(durable.replay(sharedWorldId), [initial]);
+  mkdirSync(join(root, 'offline'));
+  const retried = await submit();
+  assert.equal(retried.revision, 1);
+  assert.equal(retried.projection.writing, 'ready');
+  assert.deepEqual(journal.load(), retried.events);
+} finally {
+  rmSync(root, { recursive: true, force: true });
+}
 console.log('A0 Shared World briefing and handoff passed');
```


### `tests/test_a0_boundaries.mjs`

这个夹具需要观察未公开的 World 集合，只在测试包的 `open` 内保留实例引用。将以下差异保存到临时文件，用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/test_a0_boundaries.mjs
+++ b/tests/test_a0_boundaries.mjs
@@ -7,6 +7,7 @@
 import { Kernel } from '../src/workfolk/kernel/execution.ts';
 import { FileJournal } from '../src/workfolk/kernel/journal.ts';
 import { SharedWorldApp } from '../src/workfolk/apps/shared-world.ts';
+import { AppHost } from '../src/workfolk/app-sdk/host.ts';
 import { initialState, World } from '../src/workfolk/world.ts';
 import { offlinePi } from './pi-source-fixture.mjs';

@@ -39,7 +40,16 @@
 assert.equal(world.snapshot().activities.work.status, 'running');

 function open(kernel, id, runtime) {
-  return new SharedWorldApp(kernel.run.bind(kernel), id, runtime);
+  const host = new AppHost(kernel);
+  let app;
+  host.install({
+    manifest: { id: 'shared-world', name: id, version: 1, sdkVersion: 1, capabilities: ['source.read'] },
+    open(run, instanceId) {
+      app = new SharedWorldApp(run, instanceId, runtime);
+      return { commands: {}, project: () => null };
+    },
+  });
+  return app;
 }

 const pi = new Kernel();
```

### 读者检查

```bash
node --experimental-strip-types tests/test_a0_shared_world_app.mjs
node --experimental-strip-types tests/test_a0_boundaries.mjs
```

预期 A0 的成功和失败仍能从公开投影观察到。第二项还会使用安装实例的 `ScopedRun` 检查原始 World 快照。

## 2. 从浏览器提交简报并回看旧状态

HTTP 将 JSON 解析成命令，浏览器只显示读模型和事件。点击上一版后，写作应回到等待状态。收到 409 时只重新读取帧，不替操作者重交输入。如果读取失败，旧帧标成待刷新，操作按钮允许重新读取。

### `src/workfolk/host/local.ts`

创建文件并写入以下完整内容。

```ts
import { readFileSync } from 'node:fs';
import { createServer, type IncomingMessage, type ServerResponse } from 'node:http';
import { AppHost, CommandError } from '../app-sdk/host.ts';
import type { JsonValue } from '../model.ts';

const assets = new Map([
  ['/', ['index.html', 'text/html']],
  ['/room.js', ['room.js', 'text/javascript']],
  ['/room.css', ['room.css', 'text/css']],
]);

function json(response: ServerResponse, status: number, value: unknown): void {
  response.writeHead(status, { 'content-type': 'application/json; charset=utf-8' });
  response.end(JSON.stringify(value));
}

async function readCommand(request: IncomingMessage) {
  if (request.headers['content-type'] !== 'application/json') throw new CommandError(400, '需要 JSON 命令');
  const parts: Buffer[] = [];
  let size = 0;
  for await (const chunk of request.iterator({ destroyOnReturn: false })) {
    size += chunk.length;
    if (size > 16_384) throw new CommandError(400, '命令过长');
    parts.push(chunk);
  }
  let value: JsonValue;
  try {
    value = JSON.parse(Buffer.concat(parts).toString('utf8'));
  } catch {
    throw new CommandError(400, 'JSON 无法解析');
  }
  if (!value || typeof value !== 'object' || Array.isArray(value) || typeof value.name !== 'string' ||
    typeof value.expectedRevision !== 'number' || !Number.isSafeInteger(value.expectedRevision) ||
    value.expectedRevision < 0 || !Object.hasOwn(value, 'input')) {
    throw new CommandError(400, '命令需要 name、input 和 expectedRevision');
  }
  return { name: value.name, input: value.input, expectedRevision: value.expectedRevision };
}

export function localServer(host: AppHost) {
  return createServer(async (request, response) => {
    const address = request.socket.localPort;
    if (request.headers.host !== '127.0.0.1:' + address || (request.headers.origin !== undefined &&
      request.headers.origin !== 'http://127.0.0.1:' + address)) {
      json(response, 403, { error: '请从本地控制室访问' });
      return;
    }
    const path = request.url?.split('?')[0] ?? '';
    try {
      const asset = assets.get(path);
      if (request.method === 'GET' && asset) {
        const [file, type] = asset;
        const body = readFileSync(new URL('../../../control-room/' + file, import.meta.url));
        response.writeHead(200, { 'content-type': type + '; charset=utf-8' });
        response.end(body);
        return;
      }
      if (request.method === 'GET' && path === '/favicon.ico') {
        response.writeHead(204).end();
        return;
      }
      if (request.method === 'GET' && path === '/api/apps') {
        json(response, 200, host.list());
        return;
      }
      const route = /^\/api\/apps\/([a-z][a-z0-9-]*)\/(current|replay|commands)$/.exec(path);
      if (route) {
        const [, id, resource] = route;
        if (request.method === 'GET' && resource === 'current') {
          json(response, 200, host.current(id));
          return;
        }
        if (request.method === 'GET' && resource === 'replay') {
          json(response, 200, host.replay(id));
          return;
        }
        if (request.method === 'POST' && resource === 'commands') {
          const command = await readCommand(request);
          json(response, 200, await host.submit(id, command.name, command.input, command.expectedRevision));
          return;
        }
      }
      json(response, 404, { error: '找不到入口' });
    } catch (error) {
      if (!(error instanceof CommandError)) console.error(error);
      json(response, error instanceof CommandError ? error.status : 500,
        { error: error instanceof CommandError ? error.message : '命令处理失败' });
    }
  });
}
```


### `src/workfolk/host/start.ts`

创建文件并写入以下完整内容。

```ts
import { AppHost } from '../app-sdk/host.ts';
import { sharedWorldPackage } from '../apps/shared-world.ts';
import { Kernel } from '../kernel/execution.ts';
import { localServer } from './local.ts';

const host = new AppHost(new Kernel());
host.install(sharedWorldPackage);
const server = localServer(host);
server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
  const address = server.address();
  if (address && typeof address !== 'string') console.log('http://127.0.0.1:' + address.port);
});
```


### `control-room/index.html`

创建文件并写入以下完整内容。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Workfolk 控制室</title>
  <link rel="stylesheet" href="/room.css">
  <script type="module" src="/room.js"></script>
</head>
<body>
  <main>
    <h1>Workfolk 控制室</h1>
    <section aria-labelledby="world-heading">
      <h2 id="world-heading">Shared World</h2>
      <dl id="world">
        <div><dt>研究</dt><dd id="research">加载中</dd></div>
        <div><dt>写作</dt><dd id="writing">加载中</dd></div>
        <div><dt>写作者</dt><dd id="writer">加载中</dd></div>
        <div><dt>工作台</dt><dd id="desk">加载中</dd></div>
      </dl>
      <p id="reason" hidden></p>
      <p id="briefing" hidden></p>
      <form id="brief">
        <label for="source">资料</label>
        <div class="actions">
          <input id="source" name="source" required maxlength="500" autocomplete="off">
          <button id="submit" disabled>提交简报</button>
        </div>
      </form>
      <p role="status" id="message"></p>
    </section>
    <section aria-labelledby="replay-heading">
      <h2 id="replay-heading">回放</h2>
      <div class="actions">
        <button type="button" id="previous" disabled>上一版</button>
        <button type="button" id="latest" disabled>回到当前</button>
      </div>
      <p role="status" id="revision"></p>
      <ol id="events"></ol>
    </section>
  </main>
</body>
</html>
```


### `control-room/room.css`

创建文件并写入以下完整内容。

```css
:root {
  color-scheme: light;
  font: 1rem/1.55 system-ui, sans-serif;
  color: #192b29;
  background: #fff;
}
body { margin: 0; }
main { max-width: 54rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
h1 { margin: 0 0 1.25rem; font-size: 1.75rem; }
h2 { margin: 0 0 .75rem; font-size: 1.25rem; }
section { padding: 1.25rem 0; border-top: 1px solid #bdcec2; overflow-wrap: anywhere; }
dl, .actions { display: flex; flex-wrap: wrap; gap: .7rem 1.25rem; }
dl { margin: .75rem 0 1rem; }
dl > div { min-width: 8rem; }
dd { margin: 0; font-weight: 650; }
label { display: block; margin-bottom: .35rem; }
button, input, select { box-sizing: border-box; max-width: 100%; font: inherit; padding: .5rem .75rem; border: 1px solid #607f71; border-radius: .35rem; }
input { min-width: min(100%, 14rem); flex: 1; }
button { background: #185747; color: white; cursor: pointer; }
button:disabled { background: #e4eae6; color: #465c54; cursor: default; }
:focus-visible { outline: 3px solid #a8441f; outline-offset: 3px; }
[role=status] { min-height: 1.55em; margin-bottom: 0; color: #314d43; }
#briefing, #events { overflow-wrap: anywhere; }
```


### `control-room/room.js`

创建文件并写入以下完整内容。

```js
const find = id => document.getElementById(id);
const show = (id, text) => { find(id).textContent = text; };
const states = { ready: '就绪', waiting: '等待', deciding: '准备行动', completed: '已完成', failed: '失败' };
let frames;
let displayed = 0;
let stale = false;

async function request(resource, command) {
  const response = await fetch('/api/apps/shared-world/' + resource, command && {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(command),
  });
  const value = await response.json();
  if (!response.ok) {
    const error = new Error(value.error);
    error.status = response.status;
    throw error;
  }
  return value;
}

function render() {
  const frame = frames[displayed];
  const state = frame.projection;
  show('research', states[state.research]);
  show('writing', states[state.writing]);
  show('writer', states[state.writer]);
  const reason = state.blockedReason === 'required artifact is missing' ? '写作等待简报' : '写作等待工作台';
  find('reason').hidden = !state.blockedReason;
  show('reason', state.blockedReason ? reason : '');
  const holders = { research: '研究', writing: '写作' };
  show('desk', state.desk.map(owner => holders[owner]).join('、') || '空闲');
  find('briefing').hidden = state.briefing === null;
  show('briefing', state.briefing ?? '');
  const current = !stale && displayed === frames.length - 1;
  find('submit').disabled = !current;
  find('previous').disabled = stale || displayed === 0;
  find('latest').disabled = false;
  show('latest', current || stale ? '刷新当前' : '回到当前');
  show('revision', '版本 ' + frame.revision + (stale ? ' · 待刷新' : current ? ' · 当前' : ' · 回放'));
  find('events').replaceChildren(...frame.events.map(event => {
    const item = document.createElement('li');
    item.value = event.sequence;
    item.textContent = event.type;
    return item;
  }));
}

function lock() {
  for (const id of ['submit', 'previous', 'latest']) find(id).disabled = true;
}

async function refresh(message = '') {
  lock();
  try {
    frames = await request('replay');
    displayed = frames.length - 1;
    stale = false;
    show('message', message);
  } catch {
    stale = true;
    show('message', message + ' 读取失败，请刷新当前状态。');
    find('latest').disabled = false;
    show('latest', '刷新当前');
  }
  if (frames) render();
}

find('previous').addEventListener('click', () => { displayed -= 1; render(); });
find('latest').addEventListener('click', () => refresh());
find('brief').addEventListener('submit', async event => {
  event.preventDefault();
  if (find('submit').disabled) return;
  lock();
  try {
    const input = new FormData(event.currentTarget).get('source');
    const frame = await request('commands', { name: 'brief', input, expectedRevision: frames.at(-1).revision });
    frames.push(frame);
    displayed = frames.length - 1;
    show('message', frame.projection.briefing !== null ? '简报已提交' :
      frame.projection.researchError === 'source is empty' ? '资料不能为空' : '研究失败，请核对执行日志');
  } catch (error) {
    if (error.status === 409) return refresh(error.message);
    show('message', error.message);
  }
  render();
});

await refresh();
```


### `package.json`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/package.json
+++ b/package.json
@@ -5,7 +5,8 @@
   "type": "module",
   "scripts": {
     "test": "node --experimental-strip-types tests/run.mjs",
-    "build": "tsc -p tsconfig.json"
+    "build": "tsc -p tsconfig.json",
+    "host": "node dist/workfolk/host/start.js"
   },
   "engines": {
     "node": ">=22.19.0"
```


### `tests/test_a1_app_host.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { once } from 'node:events';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { sharedWorldPackage } from '../src/workfolk/apps/shared-world.ts';
import { localServer } from '../src/workfolk/host/local.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { fakeRuntime } from '../src/workfolk/kernel/fake-runtime.ts';

const kernel = new Kernel();
const host = new AppHost(kernel);
host.install(sharedWorldPackage);
const server = localServer(host).listen(0, '127.0.0.1');
await once(server, 'listening');

try {
  const origin = 'http://127.0.0.1:' + server.address().port;
  const base = origin + '/api/apps/shared-world';
  const send = (input, expectedRevision, headers = {}) => fetch(base + '/commands', {
    method: 'POST', headers: { 'content-type': 'application/json', ...headers },
    body: JSON.stringify({ name: 'brief', input, expectedRevision }),
  });
  assert.match(await (await fetch(origin)).text(), /Workfolk 控制室/);
  const apps = await (await fetch(origin + '/api/apps')).json();
  assert.deepEqual(apps.map(app => app.id), ['shared-world']);
  assert.equal((await (await fetch(base + '/current')).json()).revision, 0);
  assert.equal((await send(12, 0)).status, 400);
  assert.equal((await send('facts', 0, { origin: 'https://example.invalid' })).status, 403);
  const responses = await Promise.all([send('facts', 0), send('facts', 0)]);
  assert.deepEqual(responses.map(response => response.status).sort(), [200, 409]);
  const result = await responses.find(response => response.ok).json();
  assert.equal(result.revision, 1);
  assert.equal(result.projection.writing, 'ready');
  assert.equal(result.events.filter(event => event.type === 'tool.succeeded').length, 1);
  const frames = await (await fetch(base + '/replay')).json();
  assert.deepEqual(frames.map(frame => frame.revision), [0, 1]);
  assert.equal(frames[0].projection.writing, 'waiting');
  assert.deepEqual(frames[1], result);
  assert.equal(kernel.history('shared-world').length, result.events.length);
} finally {
  await new Promise((resolve, reject) => server.close(error => error ? reject(error) : resolve()));
}

let invoked = false;
const checked = new AppHost(kernel);
checked.install({
  manifest: { id: 'inspection', name: 'Inspection', version: 1, sdkVersion: 1, capabilities: [] },
  open(run) {
    return {
      project: () => null,
      commands: {
        async inspect() {
          await run({ id: 'check', appId: 'shared-world', workflowId: 'check', input: null },
            { id: 'fake', runtimeId: 'fake' },
            fakeRuntime((input, ctx) => ctx.callTool('inspect', input)),
            {
              grants: [{ capability: 'source.read', approvedBy: 'fixture', expiresAt: Date.now() + 60_000 }],
              tools: [{ name: 'inspect', capability: 'source.read', repeatable: true, async execute() {
                invoked = true;
                return null;
              } }],
            });
        },
      },
    };
  },
});
const rejected = await checked.submit('inspection', 'inspect', null, 0);
assert.equal(invoked, false);
assert.ok(rejected.events.every(event => event.appId === 'inspection'));
assert.ok(rejected.events.some(event => event.type === 'tool.rejected'));
assert.equal(checked.replay('inspection').length, 2);
assert.throws(() => checked.install({ manifest: { ...sharedWorldPackage.manifest, sdkVersion: 2 } }), /incompatible/);
console.log('A1 App Host HTTP, command revision and replay passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -11,3 +11,4 @@
 await import('./test_k2_recovery.mjs');
 await import('./test_a0_boundaries.mjs');
 await import('./test_a0_shared_world_app.mjs');
+await import('./test_a1_app_host.mjs');
```


运行 `npm run build` 和 `npm run host`，在两个标签页打开 `http://127.0.0.1:4173/`，确认都在版本 0。第一页用 Tab 聚焦资料框，填入资料、按 Enter，核对「简报已提交」、写作就绪和写作者准备行动。第二页填入不同资料并提交，应保留原输入、显示拒绝原因并切到版本 1，简报仍来自第一页。网络面板应只有一次 POST，随后是读取 `/replay` 的 GET。选择「上一版」确认写作等待，再选「回到当前」恢复最新帧。结束后用 Ctrl+C 停止本地 Host。

### 读者检查

```bash
node --experimental-strip-types tests/test_a1_app_host.mjs
```

预期输出 `A1 App Host HTTP, command revision and replay passed`。

## 回归与交接

```bash
npm run build && npm test
```

A2、A3、A4 和 NW 都通过同一 `AppPackage` 和 `AppHost` 获取执行与回放。 [下一章 A2](../../06-multica-app/plan.md)
