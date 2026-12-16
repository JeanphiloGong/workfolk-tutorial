# A3 Orca-style Goal 与 Worktree · V1 实施

一个 Goal 要求补齐操作手册。Coordinator 给 Worker 一项任务，操作者批准创建临时工作树，在页面核对 diff 后再批准清理。

A2 展示交付证据如何触发评审。涉及文件系统时，执行和清理分别需要明确批准，还要核对清理对象仍对应已审查的结果。

完成 Goal、Coordinator、WorkerTask、Worktree diff、审查和清理。从两条工具调用记录看到各自的批准和产物。

## 起点

运行仓库 `385e45f` 加上 A2 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[A2](../../06-multica-app/v1/06-multica-app.md)

本章用 Git 自建仓库与 detached worktree，固定写入 `guide.md`。手动演练结束前在页面完成工作树清理。真实项目接入还需要仓库写入、分支和产物保留策略。 [版本计划](plan.md) · [接口](api.md)

## 1. 运行受批准的临时工作树并审查差异

两项工具写入的对象不同，分别确认创建和清理。只检查 Worker 的 `git status` 不够：清理还会删除同级的主仓库和整个临时根目录。这个固定的小样例在生成 diff 时记录整棵目录的相对路径、类型、权限和文件内容摘要，清理前再比较一次。即使是 Git 忽略的文件或新增空目录也不能跳过。

按单操作者、检查到删除期间没有并发写入的前提演练。遇到链接、未知文件类型、读取失败或内容变化时停止清理。Git 元数据变化也可能触发保留，请先检查现场。这个方法不适合扫描真实项目，也不能防止并发替换路径。

### `src/workfolk/apps/orca.ts`

创建文件并写入以下完整内容。

```ts
import { execFileSync } from 'node:child_process';
import { createHash } from 'node:crypto';
import { lstatSync, mkdtempSync, readFileSync, readdirSync, rmSync, writeFileSync } from 'node:fs';
import { devNull } from 'node:os';
import { join } from 'node:path';
import { CommandError, type AppPackage } from '../app-sdk/host.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { Artifact } from '../kernel/model.ts';
import type { JsonValue } from '../model.ts';

type Workspace = { root: string; repository: string; checkout: string; fingerprint: string; diff: string };
type WorkerTask = {
  instruction: string;
  status: 'planned' | 'review' | 'accepted' | 'cleaned' | 'inspection';
  evidence: Artifact | null;
  error: string | null;
};

function git(cwd: string, ...args: string[]): string {
  const env = Object.fromEntries(Object.entries(process.env).filter(([name]) => !name.startsWith('GIT_')));
  return execFileSync('git', [
    '-c', 'user.name=Workfolk Tutorial', '-c', 'user.email=tutorial@example.invalid',
    '-c', 'commit.gpgSign=false', '-c', 'core.hooksPath=' + devNull, ...args,
  ], {
    cwd, env: { ...env, GIT_CONFIG_NOSYSTEM: '1', GIT_CONFIG_GLOBAL: devNull },
    encoding: 'utf8', stdio: ['ignore', 'pipe', 'pipe'], timeout: 5_000,
  });
}

function fingerprint(root: string): string {
  const hash = createHash('sha256');
  function visit(relative: string): void {
    const path = join(root, relative);
    const stat = lstatSync(path);
    if (stat.isDirectory()) {
      hash.update(JSON.stringify([relative, stat.mode, 'directory']));
      for (const name of readdirSync(path).sort()) visit(join(relative, name));
    } else if (stat.isFile()) {
      const digest = createHash('sha256').update(readFileSync(path)).digest('hex');
      hash.update(JSON.stringify([relative, stat.mode, digest]));
    } else {
      throw new Error('临时目录含有未审查的文件类型');
    }
  }
  visit('');
  return hash.digest('hex');
}

function createWorkspace(parent: string, instruction: string): Workspace {
  const root = mkdtempSync(join(parent, 'workfolk-orca-'));
  try {
    const repository = join(root, 'repository');
    const checkout = join(root, 'worker');
    git(root, 'init', 'repository');
    writeFileSync(join(repository, 'guide.md'), '# 操作手册\n');
    git(repository, 'add', 'guide.md');
    git(repository, 'commit', '-m', 'Create tutorial fixture');
    git(repository, 'worktree', 'add', '--detach', checkout);
    writeFileSync(join(checkout, 'guide.md'), '# 操作手册\n\n' + instruction + '\n');
    git(checkout, 'commit', '-a', '-m', 'Record worker proposal');
    const diff = git(checkout, 'diff', 'HEAD^', 'HEAD', '--', 'guide.md');
    return { root, repository, checkout, fingerprint: fingerprint(root), diff };
  } catch (error) {
    rmSync(root, { recursive: true, force: true });
    throw error;
  }
}

const createCapability = 'worktree.create';
const cleanupCapability = 'worktree.cleanup';
function approval(input: JsonValue, capability: string) {
  const granted = input && typeof input === 'object' && !Array.isArray(input) && input.approval === 'approved';
  return granted ? [{ capability, approvedBy: 'local operator', expiresAt: Date.now() + 60_000 }] : [];
}

export function orcaPackage(tempParent: string): AppPackage {
  return {
    manifest: { id: 'goal-worktree', name: 'Goal 与工作树', version: 1, sdkVersion: 1,
      capabilities: [createCapability, cleanupCapability] },
    open(run) {
      let goal: string | null = null;
      let worker: WorkerTask | null = null;
      let workspace: Workspace | undefined;
      let attempts = 0;
      return {
        project: () => ({ goal, worker }),
        commands: {
          async plan(input) {
            if (worker) throw new CommandError(409, '已经有一个工作树目标');
            if (!input || typeof input !== 'object' || Array.isArray(input) ||
                typeof input.goal !== 'string' || !input.goal.trim() || input.goal.length > 120) {
              throw new CommandError(400, '请填写 120 字以内的目标');
            }
            const planned = await run({ id: 'plan', workflowId: 'coordinate', input: input.goal.trim() },
              { id: 'coordinator', runtimeId: 'fake' }, fakeRuntime(goalText => '验收说明：' + goalText));
            if (planned.status !== 'succeeded' || typeof planned.output !== 'string') throw new Error('planning did not complete');
            goal = input.goal.trim();
            worker = { instruction: planned.output, status: 'planned', evidence: null, error: null };
          },
          async execute(input) {
            if (!worker || worker.status !== 'planned') throw new CommandError(409, '需要已规划的 WorkerTask');
            let evidence: Artifact | undefined;
            const result = await run({
              id: 'execute/' + ++attempts, workflowId: 'worktree-worker', input: worker.instruction,
            }, { id: 'worker', runtimeId: 'fake' }, fakeRuntime(async (instruction, ctx) => {
              evidence = await ctx.callTool('create-worktree', instruction);
              return evidence.id;
            }), {
              grants: approval(input, createCapability),
              tools: [{ name: 'create-worktree', capability: createCapability, repeatable: false, async execute(instruction) {
                workspace = createWorkspace(tempParent, String(instruction));
                return workspace.diff;
              } }],
            });
            worker.error = result.status === 'succeeded' ? null : (result.error ?? '执行中断');
            if (result.status === 'succeeded' && evidence) {
              worker.evidence = evidence;
              worker.status = 'review';
            } else if (workspace) {
              worker.status = 'inspection';
              worker.error = '工作树已创建，结果未确认，请核对临时目录';
            }
          },
          review(input) {
            if (!worker || worker.status !== 'review' || !worker.evidence) {
              throw new CommandError(409, '需要可审查的 Worktree Diff');
            }
            if (!input || typeof input !== 'object' || Array.isArray(input) || input.decision !== 'accept') {
              throw new CommandError(400, '请确认已审查当前 Diff');
            }
            worker.status = 'accepted';
          },
          async cleanup(input) {
            if (!worker || worker.status !== 'accepted' || !workspace || !worker.evidence) {
              throw new CommandError(409, '先接受当前 Worktree Diff');
            }
            const { checkout, repository, root, fingerprint: reviewed } = workspace;
            let removed = false;
            const result = await run({
              id: 'cleanup/' + ++attempts, workflowId: 'worktree-cleanup',
              input: null, inputArtifactIds: [worker.evidence.id],
            }, { id: 'cleanup', runtimeId: 'fake' }, fakeRuntime(async (_, ctx) => {
              return (await ctx.callTool('remove-worktree', null)).value;
            }), {
              grants: approval(input, cleanupCapability),
              tools: [{ name: 'remove-worktree', capability: cleanupCapability, repeatable: false, async execute() {
                if (fingerprint(root) !== reviewed) {
                  throw new Error('临时目录包含未审查的改动，已保留');
                }
                git(repository, 'worktree', 'remove', checkout);
                rmSync(root, { recursive: true, force: true });
                removed = true;
                return '工作树已清理';
              } }],
            });
            worker.error = result.status === 'succeeded' ? null : (result.error ?? '清理中断');
            if (result.status === 'succeeded') {
              worker.status = 'cleaned';
              workspace = undefined;
            } else if (removed) {
              worker.status = 'inspection';
              worker.error = '目录已移除，清理结果未确认，请核对日志';
            }
          },
        },
      };
    },
  };
}
```


### `tests/test_a3_worktree.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { existsSync, mkdtempSync, readFileSync, readdirSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { orcaPackage } from '../src/workfolk/apps/orca.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';

const parent = mkdtempSync(join(tmpdir(), 'wf-a3-test-'));
try {
  const host = new AppHost(new Kernel());
  const id = 'goal-worktree';
  host.install(orcaPackage(parent));
  const submit = (name, input = null) => host.submit(id, name, input, host.current(id).revision);
  const approve = { approval: 'approved' };
  const plan = await submit('plan', { goal: '检查一次草稿回放' });
  assert.equal(plan.events[0].run.session.agentId, 'coordinator');
  await assert.rejects(submit('cleanup', approve), /先接受/);
  const denied = await submit('execute');
  assert.ok(denied.events.some(event => event.type === 'tool.rejected'));
  assert.deepEqual(readdirSync(parent), []);

  const run = await submit('execute', approve);
  const [workspace] = readdirSync(parent);
  const root = join(parent, workspace);
  const base = join(root, 'repository', 'guide.md');
  const worker = join(root, 'worker', 'guide.md');
  assert.equal(readFileSync(base, 'utf8'), '# 操作手册\n');
  assert.match(readFileSync(worker, 'utf8'), /检查一次草稿回放/);
  assert.match(run.projection.worker.evidence.value, /^diff --git/m);
  await submit('review', { decision: 'accept' });

  const deniedCleanup = await submit('cleanup');
  assert.ok(deniedCleanup.events.some(event => event.type === 'tool.rejected'));
  assert.ok(existsSync(worker));
  const original = readFileSync(worker, 'utf8');
  writeFileSync(worker, original + '额外编辑\n');
  const dirty = await submit('cleanup', approve);
  assert.match(dirty.projection.worker.error, /未审查/);
  assert.ok(existsSync(worker));
  writeFileSync(worker, original);
  for (const directory of ['worker', 'repository', 'repository/.git', '']) {
    const extra = join(root, directory, 'unreviewed.txt');
    writeFileSync(extra, '保留现场');
    const blocked = await submit('cleanup', approve);
    assert.equal(blocked.projection.worker.status, 'accepted');
    assert.match(blocked.projection.worker.error, /未审查/);
    assert.ok(blocked.events.some(event => event.type === 'tool.failed'));
    assert.equal(readFileSync(extra, 'utf8'), '保留现场');
    assert.ok(existsSync(base) && existsSync(worker));
    rmSync(extra);
  }
  const cleaned = await submit('cleanup', approve);
  assert.equal(cleaned.projection.worker.status, 'cleaned');
  assert.deepEqual(cleaned.events.find(event => event.type === 'tool.succeeded').artifact.inputArtifactIds,
    [run.projection.worker.evidence.id]);
  assert.deepEqual(readdirSync(parent), []);
  assert.deepEqual(cleaned.projection.worker.evidence, run.projection.worker.evidence);
} finally {
  rmSync(parent, { recursive: true, force: true });
}
console.log('A3 temporary worktree approval, diff review and cleanup passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -13,3 +13,4 @@
 await import('./test_a0_shared_world_app.mjs');
 await import('./test_a1_app_host.mjs');
 await import('./test_a2_issue_delivery.mjs');
+await import('./test_a3_worktree.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_a3_worktree.mjs
```

预期输出 `A3 temporary worktree approval, diff review and cleanup passed`。

## 2. 从 Goal 页面审批两次文件系统动作

页面把 Diff 展示在清理按钮前。选择创建和选择清理分别发出独立命令。

### `src/workfolk/host/start.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -1,5 +1,7 @@
+import { tmpdir } from 'node:os';
 import { AppHost } from '../app-sdk/host.ts';
 import { multicaPackage } from '../apps/multica.ts';
+import { orcaPackage } from '../apps/orca.ts';
 import { sharedWorldPackage } from '../apps/shared-world.ts';
 import { Kernel } from '../kernel/execution.ts';
 import { localServer } from './local.ts';
@@ -7,6 +9,7 @@
 const host = new AppHost(new Kernel());
 host.install(sharedWorldPackage);
 host.install(multicaPackage);
+host.install(orcaPackage(tmpdir()));
 const server = localServer(host);
 server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
   const address = server.address();
```


### `src/workfolk/host/local.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/local.ts
+++ b/src/workfolk/host/local.ts
@@ -10,6 +10,8 @@
   ['/app-client.js', ['app-client.js', 'text/javascript']],
   ['/issues', ['issue.html', 'text/html']],
   ['/issue.js', ['issue.js', 'text/javascript']],
+  ['/worktrees', ['worktree.html', 'text/html']],
+  ['/worktree.js', ['worktree.js', 'text/javascript']],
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
-    <nav><a href="/issues">Issue 交付</a></nav>
+    <nav><a href="/issues">Issue 交付</a><a href="/worktrees">Goal 与工作树</a></nav>
     <section aria-labelledby="world-heading">
       <h2 id="world-heading">Shared World</h2>
       <dl id="world">
```


### `control-room/room.css`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/control-room/room.css
+++ b/control-room/room.css
@@ -25,3 +25,4 @@
 :focus-visible { outline: 3px solid #a8441f; outline-offset: 3px; }
 [role=status] { min-height: 1.55em; margin-bottom: 0; color: #314d43; }
 #briefing, #events { overflow-wrap: anywhere; }
+pre { overflow: auto; padding: .8rem; border: 1px solid #bdcec2; background: #edf4ef; }
```


### `control-room/worktree.html`

创建文件并写入以下完整内容。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Goal 与工作树 · Workfolk</title>
  <link rel="stylesheet" href="/room.css">
  <script type="module" src="/worktree.js"></script>
</head>
<body>
  <main>
    <nav><a href="/">控制室</a></nav>
    <h1>Goal 与工作树</h1>
    <section aria-labelledby="workflow-title">
      <h2 id="workflow-title">工作树状态</h2>
      <p id="worker">尚未规划</p>
      <p id="error"></p>
      <form data-command="plan">
        <fieldset disabled>
          <legend>规划</legend>
          <label for="goal">目标</label>
          <div class="actions"><input id="goal" name="goal" required maxlength="120"><button>生成任务</button></div>
        </fieldset>
      </form>
      <form data-command="execute">
        <fieldset disabled>
          <legend>执行 WorkerTask</legend>
          <button name="approval" value="approved">批准并创建工作树</button>
        </fieldset>
      </form>
      <pre id="diff" tabindex="0" aria-label="工作树差异" hidden></pre>
      <form data-command="review"><fieldset disabled><legend>审查</legend><button name="decision" value="accept">接受差异</button></fieldset></form>
      <form data-command="cleanup"><fieldset disabled><legend>清理</legend><button name="approval" value="approved">批准并清理工作树</button></fieldset></form>
      <p id="status" role="status"></p>
    </section>
  </main>
</body>
</html>
```


### `control-room/worktree.js`

创建文件并写入以下完整内容。

```js
import { byId, connect, show } from '/app-client.js';

const states = { planned: '待执行', review: '待审查', accepted: '已接受', cleaned: '已清理', inspection: '待核对' };
await connect('goal-worktree', ({ worker }) => {
  show('worker', worker ? worker.instruction + ' · ' + states[worker.status] : '尚未规划');
  show('error', worker?.error ?? '');
  byId('diff').hidden = !worker?.evidence;
  show('diff', worker?.evidence?.value ?? '');
});
```


编译后运行 `npm run host` 并访问 `http://127.0.0.1:4173/worktrees`。填写目标、生成任务、批准创建、阅读 diff、接受差异并批准清理。页面保留原差异并显示「已清理」。

### 读者检查

```bash
npm run build
```

预期工作树 App 的注册和静态资源路由通过构建。

## 回归与交接

```bash
npm run build && npm test
```

A4 用 Kernel Artifact 的输入关系串起研究与草稿。 [A4 计划](../../08-social-content-app/plan.md)
