# E0 多 App 集成、Registry 与 App Builder · V1 实施

多个业务 App 共同运行后，用速记 App 验证新包可以直接安装。App Builder 生成一个标签改动，跑过迁移检查并经操作者批准后才升级。升级后的历史和回滚前的笔记都可核对。

A1 的注册表负责安装和分发命令。先前示例已验证不同业务流。现在需要验证一个 App 能独立升级、回滚或卸载，Kernel 事件和其他 App 的状态仍可读取。

在同一个 Host 安装七个 App，完整运行既有流程，并跑通一个经过测试与审批的速记升级、回滚、卸载与重新安装。

## 起点

运行仓库 `385e45f` 加上 NW 的已重放改动。使用 TypeScript、Node.js 22 和 npm，从 `workfolk` 根目录执行以下命令。

先应用前置章节的全部代码并通过该章检查。[NW](../../09-new-world-app/v1/09-new-world-app.md)

Registry 只管理当前进程已加载的本地 TypeScript 包。速记版本共用字符串数组，通过状态快照迁移；单步回滚恢复升级前状态。Builder 只接受速记标签修改，候选测试在独立内存 Host 运行。生产包分发、签名、通用代码生成与 App 数据持久化需要对应的后续实现。 [版本计划](plan.md) · [接口](api.md)

## 1. 实现安装、导出、升级、回滚和卸载

已安装的版本和当前 revision 共同约束更换时机。候选初始化成功后才切换实例。快照留给 App 按自身存储合同加载。

### `src/workfolk/app-sdk/host.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/app-sdk/host.ts
+++ b/src/workfolk/app-sdk/host.ts
@@ -22,11 +22,12 @@
 export type AppInstance = {
   commands: Readonly<Record<string, (input: JsonValue) => void | Promise<void>>>;
   project(): JsonValue;
+  exportState?(): JsonValue;
 };

 export type AppPackage = {
   manifest: Manifest;
-  open(run: ScopedRun, instanceId: string): AppInstance;
+  open(run: ScopedRun, instanceId: string, previousState?: JsonValue): AppInstance;
 };

 export type Frame = {
@@ -46,43 +47,59 @@
   }
 }

-type Installed = { manifest: Manifest; instance: AppInstance; frames: Frame[]; busy: boolean };
+type Mounted = { manifest: Manifest; instance: AppInstance };
+type Installed = { active: Mounted; rollback: Mounted | null; frames: Frame[]; busy: boolean };

 export class AppHost {
   #kernel: Kernel;
   #apps = new Map<string, Installed>();
+  #nextRevision = new Map<string, number>();

   constructor(kernel: Kernel) {
     this.#kernel = kernel;
   }

   install(pkg: AppPackage): Frame {
-    const manifest = structuredClone(pkg.manifest);
-    if (!/^[a-z][a-z0-9-]*$/.test(manifest.id) || manifest.sdkVersion !== 1 ||
-      !Number.isSafeInteger(manifest.version) || manifest.version < 1) {
-      throw new Error('incompatible App manifest');
-    }
-    if (this.#apps.has(manifest.id)) throw new CommandError(409, 'App 已安装');
-    const instanceId = randomUUID();
-    const run: ScopedRun = (task, agent, runtime, access) => {
-      const taskId = JSON.stringify([instanceId, task.id]);
-      return this.#kernel.run({ ...task, id: taskId, appId: manifest.id }, agent, runtime, {
-        declared: manifest.capabilities,
-        tools: access?.tools ?? [],
-        approvals: (access?.grants ?? []).map(grant => ({ ...grant, appId: manifest.id, taskId })),
-      });
-    };
-    const instance = pkg.open(run, instanceId);
-    const frame: Frame = {
-      version: manifest.version, revision: 0, command: null,
-      projection: structuredClone(instance.project()), events: [],
-    };
-    this.#apps.set(manifest.id, { manifest, instance, frames: [frame], busy: false });
+    const id = pkg.manifest.id;
+    if (this.#apps.has(id)) throw new CommandError(409, 'App 已安装');
+    const active = this.#open(pkg);
+    const frame = this.#frame(active, this.#nextRevision.get(id) ?? 0, null, []);
+    this.#apps.set(id, { active, rollback: null, frames: [frame], busy: false });
     return structuredClone(frame);
   }

+  upgrade(pkg: AppPackage, expectedRevision: number): Frame {
+    const app = this.#available(pkg.manifest.id, expectedRevision);
+    const current = app.active;
+    if (pkg.manifest.version <= current.manifest.version || !current.instance.exportState) {
+      throw new CommandError(409, '需要更高版本和可导出的 App 状态');
+    }
+    const candidate = this.#open(pkg, structuredClone(current.instance.exportState()));
+    const frame = this.#frame(candidate, expectedRevision + 1, 'app.upgraded', []);
+    app.rollback = current;
+    app.active = candidate;
+    app.frames.push(frame);
+    return structuredClone(frame);
+  }
+
+  rollback(id: string, expectedRevision: number): Frame {
+    const app = this.#available(id, expectedRevision);
+    if (!app.rollback) throw new CommandError(409, '没有可恢复的版本');
+    const frame = this.#frame(app.rollback, expectedRevision + 1, 'app.rolled-back', []);
+    app.active = app.rollback;
+    app.rollback = null;
+    app.frames.push(frame);
+    return structuredClone(frame);
+  }
+
+  uninstall(id: string, expectedRevision: number): void {
+    this.#available(id, expectedRevision);
+    this.#nextRevision.set(id, expectedRevision + 1);
+    this.#apps.delete(id);
+  }
+
   list(): Manifest[] {
-    return structuredClone([...this.#apps.values()].map(app => app.manifest));
+    return structuredClone([...this.#apps.values()].map(app => app.active.manifest));
   }

   current(id: string): Frame {
@@ -94,27 +111,51 @@
   }

   async submit(id: string, name: string, input: JsonValue, expectedRevision: number): Promise<Frame> {
-    const app = this.#installed(id);
-    const previous = app.frames.at(-1)!;
-    if (app.busy || previous.revision !== expectedRevision) throw new CommandError(409, '状态已更新，请重新确认');
-    if (!Object.hasOwn(app.instance.commands, name)) throw new CommandError(404, '找不到命令');
+    const app = this.#available(id, expectedRevision);
+    if (!Object.hasOwn(app.active.instance.commands, name)) throw new CommandError(404, '找不到命令');

     app.busy = true;
     const lastSequence = this.#kernel.history(id).at(-1)?.sequence ?? 0;
     try {
-      await app.instance.commands[name](structuredClone(input));
-      const frame: Frame = {
-        version: app.manifest.version,
-        revision: previous.revision + 1,
-        command: name,
-        projection: structuredClone(app.instance.project()),
-        events: this.#kernel.history(id).filter(event => event.sequence > lastSequence),
-      };
+      await app.active.instance.commands[name](structuredClone(input));
+      const events = this.#kernel.history(id).filter(event => event.sequence > lastSequence);
+      const frame = this.#frame(app.active, expectedRevision + 1, name, events);
       app.frames.push(frame);
       return structuredClone(frame);
     } finally {
       app.busy = false;
     }
+  }
+
+  #open(pkg: AppPackage, previousState?: JsonValue): Mounted {
+    const manifest = structuredClone(pkg.manifest);
+    if (!/^[a-z][a-z0-9-]*$/.test(manifest.id) || manifest.sdkVersion !== 1 ||
+      !Number.isSafeInteger(manifest.version) || manifest.version < 1) {
+      throw new Error('incompatible App manifest');
+    }
+    const instanceId = randomUUID();
+    const run: ScopedRun = (task, agent, runtime, access) => {
+      const taskId = JSON.stringify([instanceId, task.id]);
+      return this.#kernel.run({ ...task, id: taskId, appId: manifest.id }, agent, runtime, {
+        declared: manifest.capabilities,
+        tools: access?.tools ?? [],
+        approvals: (access?.grants ?? []).map(grant => ({ ...grant, appId: manifest.id, taskId })),
+      });
+    };
+    return { manifest, instance: pkg.open(run, instanceId, previousState) };
+  }
+
+  #frame(active: Mounted, revision: number, command: string | null, events: KernelEvent[]): Frame {
+    return {
+      version: active.manifest.version, revision, command,
+      projection: structuredClone(active.instance.project()), events,
+    };
+  }
+
+  #available(id: string, revision: number): Installed {
+    const app = this.#installed(id);
+    if (app.busy || app.frames.at(-1)!.revision !== revision) throw new CommandError(409, '状态已更新，请重新确认');
+    return app;
   }

   #installed(id: string): Installed {
```


### `src/workfolk/apps/quick-notes.ts`

创建文件并写入以下完整内容。

```ts
import { CommandError, type AppPackage } from '../app-sdk/host.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';

export const notesId = 'quick-notes';

export function notesPackage(version = 1, prefix = '记录'): AppPackage {
  return {
    manifest: { id: notesId, name: '速记', version, sdkVersion: 1, capabilities: [] },
    open(run, _, previousState) {
      // 两个教学版本都使用字符串数组作为持久状态。
      const entries = (previousState as string[] | undefined) ?? [];
      return {
        project: () => ({ prefix, notes: entries.map(entry => prefix + '：' + entry) }),
        exportState: () => entries,
        commands: {
          async add(input) {
            if (typeof input !== 'string' || !input.trim() || input.length > 120) {
              throw new CommandError(400, '需要 120 字以内的笔记');
            }
            const result = await run({
              id: 'note/' + (entries.length + 1), workflowId: 'record-note', input: input.trim(),
            }, { id: 'notetaker', runtimeId: 'fake' }, fakeRuntime(text => text));
            if (result.status !== 'succeeded' || typeof result.output !== 'string') throw new Error('note run did not complete');
            entries.push(result.output);
          },
        },
      };
    },
  };
}
```


### 读者检查

```bash
npm run build
```

预期既有 App 可以继续通过 SDK 编译，速记 App 实现版本状态导出。

## 2. 用 Builder 提案测试、批准和集成日志验证生命周期

提案与实际安装分属两步。与人工批准关联的工具调用负责应用已经测试过的候选。回滚和卸载通过注册表操作，Kernel 日志仍由原 Journal 持有。

### `src/workfolk/apps/app-builder.ts`

创建文件并写入以下完整内容。

```ts
import { AppHost, CommandError, type AppPackage } from '../app-sdk/host.ts';
import { Kernel } from '../kernel/execution.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import { notesId, notesPackage } from './quick-notes.ts';

const activateCapability = 'app.upgrade';
type Proposal = {
  id: string; version: number; baseRevision: number; prefix: string;
  tested: true; activated: boolean; error: string | null;
};

async function verifyNotesUpgrade(version: number, prefix: string): Promise<void> {
  const fixture = new AppHost(new Kernel());
  fixture.install(notesPackage(version - 1));
  const data = await fixture.submit(notesId, 'add', '验证样例', 0);
  const candidate = fixture.upgrade(notesPackage(version, prefix), data.revision);
  const expected = { prefix, notes: [prefix + '：验证样例'] };
  if (JSON.stringify(candidate.projection) !== JSON.stringify(expected)) throw new Error('候选版本未通过迁移检查');
}

export function appBuilderPackage(host: AppHost): AppPackage {
  return {
    manifest: { id: 'app-builder', name: 'App Builder', version: 1, sdkVersion: 1, capabilities: [activateCapability] },
    open(run) {
      let proposal: Proposal | null = null;
      let proposals = 0;
      let activations = 0;
      return {
        project: () => ({ proposal }),
        commands: {
          async propose(input) {
            if (!input || typeof input !== 'object' || Array.isArray(input) ||
                typeof input.prefix !== 'string' || !input.prefix.trim() || input.prefix.length > 24) {
              throw new CommandError(400, '需要 24 字以内的标签');
            }
            const base = host.current(notesId);
            const candidate = await run({
              id: 'propose/' + ++proposals, workflowId: 'propose-note-label', input: input.prefix,
            }, { id: 'app-author', runtimeId: 'fake' }, fakeRuntime(value => String(value).trim()));
            if (candidate.status !== 'succeeded' || typeof candidate.output !== 'string') throw new Error('proposal did not complete');
            await verifyNotesUpgrade(base.version + 1, candidate.output);
            proposal = { id: candidate.id, version: base.version + 1, baseRevision: base.revision,
              prefix: candidate.output, tested: true, activated: false, error: null };
          },
          async activate(input) {
            const candidate = proposal;
            if (!candidate || candidate.activated) throw new CommandError(409, '需要待发布的已验证提案');
            if (!input || typeof input !== 'object' || Array.isArray(input) || input.proposalId !== candidate.id) {
              throw new CommandError(409, '提案已更换，请确认当前提案');
            }
            const result = await run({
              id: 'activate/' + ++activations, workflowId: 'activate-notes-version',
              input: { proposalId: candidate.id, version: candidate.version, baseRevision: candidate.baseRevision },
            }, { id: 'app-builder', runtimeId: 'fake' }, fakeRuntime(async (change, ctx) =>
              (await ctx.callTool('upgrade-notes', change)).value), {
              grants: input.approval === 'approved' ? [
                { capability: activateCapability, approvedBy: 'local operator', expiresAt: Date.now() + 60_000 },
              ] : [],
              tools: [{ name: 'upgrade-notes', capability: activateCapability, repeatable: false, async execute() {
                const next = host.upgrade(notesPackage(candidate.version, candidate.prefix), candidate.baseRevision);
                return { version: next.version, revision: next.revision };
              } }],
            });
            candidate.activated = result.status === 'succeeded';
            candidate.error = candidate.activated ? null : (result.error ?? '升级中断');
          },
        },
      };
    },
  };
}
```


### `src/workfolk/host/start.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -1,8 +1,10 @@
 import { tmpdir } from 'node:os';
 import { AppHost } from '../app-sdk/host.ts';
+import { appBuilderPackage } from '../apps/app-builder.ts';
 import { multicaPackage } from '../apps/multica.ts';
 import { newWorldPackage } from '../apps/new-world.ts';
 import { orcaPackage } from '../apps/orca.ts';
+import { notesPackage } from '../apps/quick-notes.ts';
 import { sharedWorldPackage } from '../apps/shared-world.ts';
 import { socialContentPackage } from '../apps/social-content.ts';
 import { Kernel } from '../kernel/execution.ts';
@@ -14,6 +16,8 @@
 host.install(orcaPackage(tmpdir()));
 host.install(socialContentPackage);
 host.install(newWorldPackage);
+host.install(notesPackage());
+host.install(appBuilderPackage(host));
 const server = localServer(host);
 server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
   const address = server.address();
```


### `tests/test_e0_platform.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { mkdtempSync, readdirSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { appBuilderPackage } from '../src/workfolk/apps/app-builder.ts';
import { multicaPackage } from '../src/workfolk/apps/multica.ts';
import { newWorldPackage } from '../src/workfolk/apps/new-world.ts';
import { orcaPackage } from '../src/workfolk/apps/orca.ts';
import { notesId, notesPackage } from '../src/workfolk/apps/quick-notes.ts';
import { sharedWorldPackage } from '../src/workfolk/apps/shared-world.ts';
import { socialContentPackage } from '../src/workfolk/apps/social-content.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { FileJournal } from '../src/workfolk/kernel/journal.ts';

const root = mkdtempSync(join(tmpdir(), 'wf-e0-test-'));
try {
  const journal = new FileJournal(join(root, 'events.json'));
  const kernel = new Kernel({ journal });
  const host = new AppHost(kernel);
  for (const pkg of [
    sharedWorldPackage, newWorldPackage, multicaPackage, orcaPackage(root), socialContentPackage,
    notesPackage(), appBuilderPackage(host),
  ]) host.install(pkg);
  assert.equal(host.list().length, 7);
  const send = (id, name, input = null) => host.submit(id, name, input, host.current(id).revision);
  const issue = (name, input) => send('issue-delivery', name, input);
  const orca = (name, input) => send('goal-worktree', name, input);
  const social = (name, input) => send('social-content', name, input);
  const builder = (name, input) => send('app-builder', name, input);
  assert.equal((await send('shared-world', 'brief', '校验平台共用日志')).projection.writing, 'ready');
  await send('new-world', 'advise', { actorId: 'treasurer' });
  assert.equal((await send('new-world', 'decide', { actorId: 'president', policy: 'reserve' })).projection.quarter, 2);
  await issue('create', { title: '验收教程' });
  await issue('assign', { assignee: 'writer' });
  await issue('deliver');
  assert.equal((await issue('review', { reviewer: 'maintainer', decision: 'accept' })).projection.issue.status, 'done');
  await orca('plan', { goal: '验证工作树清理' });
  await orca('execute', { approval: 'approved' });
  await orca('review', { decision: 'accept' });
  assert.equal((await orca('cleanup', { approval: 'approved' })).projection.worker.status, 'cleaned');
  await social('brief', { topic: '交付', audience: '开发者', sourceText: '验收需要回放。' });
  await social('research');
  await social('confirm');
  await social('draft');
  assert.equal((await social('review')).projection.reviewed, true);

  const original = await send(notesId, 'add', '保留原来的笔记');
  const proposed = await builder('propose', { prefix: '会议纪要' });
  const proposalId = proposed.projection.proposal.id;
  assert.equal(proposed.projection.proposal.tested, true);
  await assert.rejects(builder('activate', { proposalId: 'other', approval: 'approved' }), /提案已更换/);
  const denied = await builder('activate', { proposalId });
  assert.ok(denied.events.some(event => event.type === 'tool.rejected'));
  assert.equal(host.current(notesId).version, 1);

  // 目标 App 改变时，旧提案绑定的 revision 不再有效。
  await send(notesId, 'add', '升级前的补充');
  const stale = await builder('activate', { proposalId, approval: 'approved' });
  assert.ok(stale.events.some(event => event.type === 'tool.failed'));
  assert.equal(host.current(notesId).version, 1);
  const verified = await builder('propose', { prefix: '会议纪要' });
  const activated = await builder('activate', { proposalId: verified.projection.proposal.id, approval: 'approved' });
  assert.ok(activated.events.some(event => event.type === 'tool.requested' && event.approvedBy === 'local operator'));
  assert.ok(activated.events.some(event => event.type === 'tool.succeeded'));
  const upgraded = host.current(notesId);
  assert.equal(upgraded.version, 2);
  assert.deepEqual(upgraded.projection.notes, ['会议纪要：保留原来的笔记', '会议纪要：升级前的补充']);
  const later = await send(notesId, 'add', '新版试记');
  const restored = host.rollback(notesId, later.revision);
  assert.equal(restored.version, original.version);
  assert.deepEqual(restored.projection.notes, ['记录：保留原来的笔记', '记录：升级前的补充']);
  assert.equal(host.replay(notesId).some(frame => frame.version === 2), true);

  const events = kernel.history();
  assert.equal(new Set(events.map(event => event.appId)).size, 7);
  assert.deepEqual(events.map(event => event.sequence), events.map((_, index) => index + 1));
  const world = host.current('new-world');
  host.uninstall(notesId, restored.revision);
  assert.throws(() => host.current(notesId), /找不到/);
  assert.deepEqual(host.current('new-world'), world);
  assert.deepEqual(new Kernel({ journal }).history(), events);
  const clean = host.install(notesPackage());
  assert.deepEqual(clean.projection.notes, []);
  await assert.rejects(host.submit(notesId, 'add', '旧标签页', 0), /状态已更新/);
  await host.submit(notesId, 'add', '新实例', clean.revision);
  assert.equal(new Set(kernel.history(notesId).filter(event => event.type === 'run.started').map(event => event.runId)).size, 4);
  assert.deepEqual(readdirSync(root), ['events.json']);
} finally {
  rmSync(root, { recursive: true, force: true });
}
console.log('E0 seven Apps, tested upgrade, approval, rollback and retained journal passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -15,3 +15,4 @@
 await import('./test_a3_worktree.mjs');
 await import('./test_a4_social_content.mjs');
 await import('./test_nw_energy_quarter.mjs');
+await import('./test_e0_platform.mjs');
```


运行 `npm run host` 后，`GET /api/apps` 会列出七个 App。可通过 A1 的 `current` 与 `commands` 接口操作速记和 Builder。升级、回滚、卸载与跨 App 日志核对均由以下集成测试从公开入口执行。

### 读者检查

```bash
node --experimental-strip-types tests/test_e0_platform.mjs
```

预期输出 `E0 seven Apps, tested upgrade, approval, rollback and retained journal passed`。

## 回归与交接

```bash
npm run build && npm test
```

最终验收依赖 P0 已声明的对象边界和所有教程的 reader check。依次从路线图和 K0 基线进入即可复现。 [教程路线图](../../README.md)
