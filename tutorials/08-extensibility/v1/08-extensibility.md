# E0 多 App 集成、Registry 与 App Builder · V1 实施

多个业务 App 共同运行后，用速记 App 验证新包可以直接安装。App Builder 生成一个标签改动，跑过迁移检查并经操作者批准后才升级。升级后的历史和回滚前的笔记都可核对。

A1 的注册表负责安装和分发命令。先前示例已验证不同业务流。现在需要验证一个 App 能独立升级、回滚或卸载，Kernel 事件和其他 App 的状态仍可读取。

在同一个 Host 安装七个 App，完整运行既有流程，并跑通一个经过测试与审批的速记升级、回滚、卸载与重新安装。

## 起点

运行仓库 `385e45f` 加上 NW 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[NW](../../09-new-world-app/v1/09-new-world-app.md)

Registry 只管理当前进程已加载的本地 TypeScript 包。速记版本共用字符串数组，通过状态快照迁移；单步回滚恢复升级前状态。Builder 只接受速记标签修改，候选测试在独立内存 Host 运行。生产包分发、签名、通用代码生成与 App 数据持久化需要对应的后续实现。 [版本计划](plan.md) · [接口](api.md)

## 1. 实现安装、导出、升级、回滚和卸载

已安装的版本和当前 revision 共同约束更换时机。候选初始化成功后才切换实例。每次调用 `ScopedRun` 都核对当前挂载的实例 ID，`open` 不得提前发起执行。升级保留旧包的入口和导出快照；回滚用它们打开新实例，不能让旧回调重新生效。失效的是发起新 Run 的入口，已开始的 Run 仍由 Kernel 管理。

### `src/workfolk/app-sdk/host.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/app-sdk/host.ts
+++ b/src/workfolk/app-sdk/host.ts
@@ -22,17 +22,19 @@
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
   version: number;
   revision: number;
   command: string | null;
+  proposalId?: string;
   projection: JsonValue;
   events: KernelEvent[];
 };
@@ -46,43 +48,63 @@
   }
 }

-type Installed = { manifest: Manifest; instance: AppInstance; frames: Frame[]; busy: boolean };
+type Mounted = { manifest: Manifest; instance: AppInstance; instanceId: string; open: AppPackage['open'] };
+type Backup = { pkg: AppPackage; state: JsonValue };
+type Installed = { active: Mounted; rollback: Backup | null; frames: Frame[]; busy: boolean };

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
+    const id = pkg.manifest.id;
+    if (this.#apps.has(id)) throw new CommandError(409, 'App 已安装');
+    const active = this.#open(pkg);
+    const frame = this.#frame(active, this.#nextRevision.get(id) ?? 0, null, []);
+    this.#apps.set(id, { active, rollback: null, frames: [frame], busy: false });
+    return structuredClone(frame);
+  }
+
+  upgrade(pkg: AppPackage, expectedRevision: number, proposalId?: string): Frame {
+    const app = this.#available(pkg.manifest.id, expectedRevision);
+    const current = app.active;
+    if (pkg.manifest.version <= current.manifest.version || !current.instance.exportState) {
+      throw new CommandError(409, '需要更高版本和可导出的 App 状态');
     }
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
+    const state = structuredClone(current.instance.exportState());
+    const candidate = this.#open(pkg, structuredClone(state));
+    const frame = this.#frame(candidate, expectedRevision + 1, 'app.upgraded', []);
+    if (proposalId !== undefined) frame.proposalId = proposalId;
+    app.rollback = { pkg: { manifest: current.manifest, open: current.open }, state };
+    app.active = candidate;
+    app.frames.push(frame);
     return structuredClone(frame);
   }

+  rollback(id: string, expectedRevision: number): Frame {
+    const app = this.#available(id, expectedRevision);
+    if (!app.rollback) throw new CommandError(409, '没有可恢复的版本');
+    const restored = this.#open(app.rollback.pkg, structuredClone(app.rollback.state));
+    const frame = this.#frame(restored, expectedRevision + 1, 'app.rolled-back', []);
+    app.active = restored;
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
@@ -94,22 +116,15 @@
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
@@ -117,6 +132,40 @@
     }
   }

+  #open(pkg: AppPackage, previousState?: JsonValue): Mounted {
+    const manifest = structuredClone(pkg.manifest);
+    if (!/^[a-z][a-z0-9-]*$/.test(manifest.id) || manifest.sdkVersion !== 1 ||
+      !Number.isSafeInteger(manifest.version) || manifest.version < 1) {
+      throw new Error('incompatible App manifest');
+    }
+    const instanceId = randomUUID();
+    const run: ScopedRun = async (task, agent, runtime, access) => {
+      if (this.#apps.get(manifest.id)?.active.instanceId !== instanceId) {
+        throw new CommandError(409, 'App 实例未挂载或已失效');
+      }
+      const taskId = JSON.stringify([instanceId, task.id]);
+      return this.#kernel.run({ ...task, id: taskId, appId: manifest.id }, agent, runtime, {
+        declared: manifest.capabilities,
+        tools: access?.tools ?? [],
+        approvals: (access?.grants ?? []).map(grant => ({ ...grant, appId: manifest.id, taskId })),
+      });
+    };
+    return { manifest, instanceId, open: pkg.open, instance: pkg.open(run, instanceId, previousState) };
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
+  }
+
   #installed(id: string): Installed {
     const app = this.#apps.get(id);
     if (!app) throw new CommandError(404, '找不到已安装的 App');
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
      // 两个教学版本都用字符串数组传递升级快照。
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

提案与实际安装分属两步。只有获准的工具可以应用已经测试过的候选。还有一个容易忽略的顺序：`host.upgrade` 先切换实例，Kernel 随后才尝试记录 `tool.succeeded`。假如此时租约到期，重做升级会重复一项已经发生的操作。

把提案 ID 写入 `app.upgraded` 帧。工具调用后，Builder 从速记历史里核对 `baseRevision + 1` 那一帧的命令、提案 ID 和版本，不能只看 Run 终态或当前版本。`activated` 表示这次提案是否生效过，回滚不会抹去这个事实。缺少目标历史时标记待核对，不覆盖旧提案，也不再发起升级。这里核对的是进程内的注册表，没有跨进程恢复安装历史的能力。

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
  tested: true; activated: boolean | null; error: string | null;
};

function activationReceipt(host: AppHost, candidate: Proposal): boolean | null {
  try {
    const frames = host.replay(notesId);
    if (!frames.some(frame => frame.revision === candidate.baseRevision)) return null;
    const next = frames.find(frame => frame.revision === candidate.baseRevision + 1);
    return next?.command === 'app.upgraded' && next.proposalId === candidate.id && next.version === candidate.version;
  } catch (error) {
    if (error instanceof CommandError && error.status === 404) return null;
    throw error;
  }
}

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
            if (proposal?.activated === null) throw new CommandError(409, '上一提案待核对');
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
            if (candidate?.activated === null) throw new CommandError(409, '升级结果待核对，禁止重复执行');
            if (!candidate || candidate.activated) throw new CommandError(409, '需要待发布的已验证提案');
            if (!input || typeof input !== 'object' || Array.isArray(input) || input.proposalId !== candidate.id) {
              throw new CommandError(409, '提案已更换，请确认当前提案');
            }
            let entered = false;
            let failure: string | null = null;
            try {
              const result = await run({
                id: 'activate/' + ++activations, workflowId: 'activate-notes-version',
                input: { proposalId: candidate.id, version: candidate.version, baseRevision: candidate.baseRevision },
              }, { id: 'app-builder', runtimeId: 'fake' }, fakeRuntime(async (change, ctx) =>
                (await ctx.callTool('upgrade-notes', change)).value), {
                grants: input.approval === 'approved' ? [
                  { capability: activateCapability, approvedBy: 'local operator', expiresAt: Date.now() + 60_000 },
                ] : [],
                tools: [{ name: 'upgrade-notes', capability: activateCapability, repeatable: false, async execute() {
                  entered = true;
                  const next = host.upgrade(notesPackage(candidate.version, candidate.prefix), candidate.baseRevision, candidate.id);
                  return { proposalId: candidate.id, version: next.version, revision: next.revision };
                } }],
              });
              if (result.status !== 'succeeded') failure = result.error ?? '执行未确认';
            } catch (error) {
              if (!entered) throw error;
              failure = '执行日志写入失败';
            }
            candidate.activated = entered && activationReceipt(host, candidate);
            if (candidate.activated === null) candidate.error = '升级结果待核对，请检查速记历史和执行日志';
            else if (candidate.activated) candidate.error = failure ? '已升级，请核对未正常结束的执行日志' : null;
            else candidate.error = failure ?? '未找到匹配的升级记录';
          },
        },
      };
    },
  };
}
```


### `src/workfolk/host/start.ts`

默认启动使用内存 Kernel。需要保留执行事件时，给 `WORKFOLK_JOURNAL` 指定一个已有目录中的独占文件路径，禁止同时启动两个写入者。日志包含任务输入与工具结果，演练只使用测试资料。

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -1,19 +1,25 @@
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
+import { FileJournal } from '../kernel/journal.ts';
 import { localServer } from './local.ts';

-const host = new AppHost(new Kernel());
+const path = process.env.WORKFOLK_JOURNAL;
+const host = new AppHost(new Kernel({ journal: path ? new FileJournal(path) : undefined }));
 host.install(sharedWorldPackage);
 host.install(multicaPackage);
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
  assert.equal(denied.projection.proposal.activated, false);
  assert.ok(denied.events.some(event => event.type === 'tool.rejected'));
  assert.equal(host.current(notesId).version, 1);

  // 目标 App 改变时，旧提案绑定的 revision 不再有效。
  await send(notesId, 'add', '升级前的补充');
  const stale = await builder('activate', { proposalId, approval: 'approved' });
  assert.equal(stale.projection.proposal.activated, false);
  assert.ok(stale.events.some(event => event.type === 'tool.failed'));
  assert.equal(host.current(notesId).version, 1);
  const verified = await builder('propose', { prefix: '会议纪要' });
  const activated = await builder('activate', { proposalId: verified.projection.proposal.id, approval: 'approved' });
  assert.ok(activated.events.some(event => event.type === 'tool.requested' && event.approvedBy === 'local operator'));
  assert.ok(activated.events.some(event => event.type === 'tool.succeeded'));
  const upgraded = host.current(notesId);
  assert.equal(upgraded.proposalId, verified.projection.proposal.id);
  assert.equal(activated.projection.proposal.activated, true);
  assert.equal(activated.projection.proposal.error, null);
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


### `tests/test_e0_boundaries.mjs`

创建以下测试。先保留不同挂载实例的回调，再分别在切换后调用。随后用独立日志模拟升级后的租约过期、两处写入失败、历史消失和另一提案抢先升级。

```js
import assert from 'node:assert/strict';
import { mkdtempSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { appBuilderPackage } from '../src/workfolk/apps/app-builder.ts';
import { notesId, notesPackage } from '../src/workfolk/apps/quick-notes.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';
import { fakeRuntime } from '../src/workfolk/kernel/fake-runtime.ts';
import { FileJournal } from '../src/workfolk/kernel/journal.ts';

const kernel = new Kernel();
const host = new AppHost(kernel);
const scopes = [];
function fixture(version) {
  return {
    manifest: { id: 'scope', name: 'Scope', version, sdkVersion: 1, capabilities: [] },
    open(run) {
      scopes.push((id, execute = () => 'done') => run({ id, workflowId: 'check', input: null },
        { id: 'test', runtimeId: 'fake' }, fakeRuntime(execute)));
      return { commands: {}, project: () => null, exportState: () => null };
    },
  };
}
host.install(fixture(1));
let finish;
const active = scopes[0]('active', () => new Promise(resolve => { finish = resolve; }));
host.upgrade(fixture(2), 0);
await assert.rejects(scopes[0]('after-upgrade'), /已失效/);
finish('completed');
assert.equal((await active).output, 'completed');
host.rollback('scope', 1);
await assert.rejects(scopes[1]('after-rollback'), /已失效/);
await assert.rejects(scopes[0]('old-version-one'), /已失效/);
assert.equal((await scopes[2]('restored')).status, 'succeeded');
host.uninstall('scope', 2);
await assert.rejects(scopes[2]('after-uninstall'), /已失效/);
host.install(fixture(1));
await assert.rejects(scopes[2]('after-reinstall'), /已失效/);
assert.equal(kernel.history().filter(event => event.type === 'run.started').length, 2);

const root = mkdtempSync(join(tmpdir(), 'wf-e0-boundaries-'));
try {
  for (const fault of ['lease', 'tool.succeeded', 'run.succeeded', 'missing-history', 'other-proposal']) {
    let now = 100;
    const journal = new FileJournal(join(root, fault + '.json'));
    const engine = new Kernel({ journal, clock: () => now, leaseMs: 10 });
    const registry = new AppHost(engine);
    registry.install(notesPackage());
    registry.install(appBuilderPackage(registry));
    const builder = (name, input) => registry.submit('app-builder', name, input, registry.current('app-builder').revision);
    const proposal = (await builder('propose', { prefix: '纪要' })).projection.proposal;
    const activate = () => builder('activate', { proposalId: proposal.id, approval: 'approved' });
    const save = journal.save.bind(journal);
    journal.save = events => {
      if (events.at(-1).type === fault) throw new Error('write failed');
      save(events);
    };
    const upgrade = registry.upgrade.bind(registry);
    registry.upgrade = (...args) => {
      const frame = upgrade(...args);
      if (fault === 'lease') now += 10;
      if (fault === 'missing-history') registry.uninstall(notesId, frame.revision);
      return frame;
    };
    if (fault === 'other-proposal') upgrade(notesPackage(2, '纪要'), 0, 'different');
    const result = await activate();
    const change = result.projection.proposal;
    assert.deepEqual(new Kernel({ journal }).history(), engine.history());
    if (fault === 'other-proposal') {
      assert.equal(change.activated, false);
      assert.equal(registry.current(notesId).proposalId, 'different');
      continue;
    }
    if (fault === 'missing-history') {
      assert.equal(change.activated, null);
      assert.match(change.error, /待核对/);
      await assert.rejects(builder('propose', { prefix: '覆盖' }), /待核对/);
    } else {
      const actual = registry.current(notesId);
      assert.deepEqual([actual.proposalId, actual.version, actual.revision], [proposal.id, 2, 1]);
      assert.equal(change.activated, true);
      assert.match(change.error, /已升级.*核对/);
      const last = { lease: 'tool.requested', 'tool.succeeded': 'run.failed', 'run.succeeded': 'tool.succeeded' };
      assert.equal(result.events.at(-1).type, last[fault]);
      now += 10;
      await assert.rejects(engine.retry(result.events[0].runId, { id: 'app-builder', runtimeId: 'fake' },
        fakeRuntime(() => null)), /requires inspection/);
    }
    await assert.rejects(activate(), { status: 409 });
    assert.equal(engine.history().filter(event => event.type === 'tool.requested').length, 1);
  }
} finally {
  rmSync(root, { recursive: true, force: true });
}
console.log('E0 scoped runs and upgrade reconciliation passed');
```

### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -16,3 +16,5 @@
 await import('./test_a3_worktree.mjs');
 await import('./test_a4_social_content.mjs');
 await import('./test_nw_energy_quarter.mjs');
+await import('./test_e0_platform.mjs');
+await import('./test_e0_boundaries.mjs');
```


运行 `npm run build && npm run host` 后，`GET /api/apps` 会列出七个 App。可通过 A1 的 `current` 与 `commands` 接口操作速记和 Builder。升级、回滚、卸载与跨 App 日志核对均由以下集成测试从公开入口执行。

另做一次重启对照：关闭默认 Host，在同一终端用 `dir=$(mktemp -d)` 创建私有目录，再运行 `WORKFOLK_JOURNAL="$dir/events.json" npm run host`。在首页提交一条测试简报，停止 Host 后执行 `node dist/workfolk/kernel/replay-file.js "$dir/events.json"`，应看到 `shared-world` 的成功 Run。以相同路径重启后，刷新首页会回到版本 0，再提交一次可看到文件里的第二个 Run。文件保存的是 Kernel 事件，不能还原简报、投影、Registry 或 Builder 提案。停止进程后可删除这次测试文件和空目录。

### 读者检查

```bash
node --experimental-strip-types tests/test_e0_platform.mjs
node --experimental-strip-types tests/test_e0_boundaries.mjs
```

预期依次输出 `E0 seven Apps, tested upgrade, approval, rollback and retained journal passed` 和 `E0 scoped runs and upgrade reconciliation passed`。

## 回归与交接

```bash
npm run build && npm test
```

最终验收依赖 P0 已声明的对象边界和所有教程的 reader check。依次从路线图和 K0 基线进入即可复现。 [教程路线图](../../README.md)
