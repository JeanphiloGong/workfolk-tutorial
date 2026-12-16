# A2 Multica-style Issue 交付 · V1 实施

Handbook 项目有一项上手说明需要补齐。维护者把 Issue 交给 Writer，收到执行证据后决定接受或要求修改。

A1 已经让 App 声明命令和投影。交付 App 需要一条单独的状态机，区分 Agent 完成运行与维护者接受交付。

创建 Issue、分配执行者、生成可评审成果，并通过 Review Gate 完成交付。浏览器可执行完整流程。

## 起点

运行仓库 `385e45f` 加上 A1 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[A1](../../05-app-sdk/v1/05-app-sdk.md)

本章使用本地项目、一条 Issue 和固定的演示角色。交付工具返回可核对的文本 Artifact，Host 中的角色由本机操作者扮演。 [版本计划](plan.md) · [接口](api.md)

## 1. 用 Issue 规则包住一次 Agent 交付

先满足分配，再根据工具证据进入待评审。只有维护者决策才让 Issue 完成交付。

### `src/workfolk/apps/multica.ts`

创建文件并写入以下完整内容。

```ts
import { CommandError, type AppPackage } from '../app-sdk/host.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { Artifact } from '../kernel/model.ts';

type Issue = {
  id: string;
  title: string;
  assignee: string | null;
  status: 'open' | 'assigned' | 'review' | 'revise' | 'done';
  evidence: Artifact | null;
  review: { reviewer: string; decision: 'accept' | 'revise' } | null;
};
const capability = 'delivery.prepare';

export const multicaPackage: AppPackage = {
  manifest: { id: 'issue-delivery', name: 'Issue 交付', version: 1, sdkVersion: 1, capabilities: [capability] },
  open(run) {
    const project = 'Handbook';
    let issue: Issue | null = null;
    let delivery = 0;
    return {
      project: () => ({ project, issue }),
      commands: {
        create(input) {
          if (issue) throw new CommandError(409, '这个项目已有演示 Issue');
          if (!input || typeof input !== 'object' || Array.isArray(input) ||
              typeof input.title !== 'string' || !input.title.trim() || input.title.length > 100) {
            throw new CommandError(400, '请填写 Issue 标题');
          }
          issue = { id: 'handbook-1', title: input.title.trim(), assignee: null, status: 'open', evidence: null, review: null };
        },
        assign(input) {
          if (issue?.status !== 'open') throw new CommandError(409, '需要待分配的 Issue');
          if (!input || typeof input !== 'object' || Array.isArray(input) || input.assignee !== 'writer') {
            throw new CommandError(400, '请选择当前项目的 writer');
          }
          issue.assignee = input.assignee;
          issue.status = 'assigned';
        },
        async deliver() {
          if (!issue?.assignee || (issue.status !== 'assigned' && issue.status !== 'revise')) {
            throw new CommandError(409, '需要已分配或待修改的 Issue');
          }
          let evidence: Artifact | undefined;
          const completed = await run({
            id: issue.id + '/delivery/' + ++delivery, workflowId: 'prepare-delivery', input: issue.title,
          }, { id: issue.assignee, runtimeId: 'fake' }, fakeRuntime(async (title, ctx) => {
            evidence = await ctx.callTool('prepare-note', title);
            return evidence.id;
          }), {
            grants: [{ capability, approvedBy: 'project delivery policy', expiresAt: Date.now() + 60_000 }],
            tools: [{ name: 'prepare-note', capability, repeatable: true, async execute(title) {
              return '交付说明：' + title + '。已整理操作步骤和验收清单。';
            } }],
          });
          if (completed.status !== 'succeeded' || !evidence) throw new Error('delivery run did not complete');
          issue.evidence = evidence;
          issue.status = 'review';
          issue.review = null;
        },
        review(input) {
          if (issue?.status !== 'review' || !issue.evidence) throw new CommandError(409, '需要已交付的证据');
          if (!input || typeof input !== 'object' || Array.isArray(input) ||
              (input.decision !== 'accept' && input.decision !== 'revise')) {
            throw new CommandError(400, '请选择接受或要求修改');
          }
          if (input.reviewer !== 'maintainer') throw new CommandError(403, '维护者才能评审交付');
          issue.review = { reviewer: input.reviewer, decision: input.decision };
          issue.status = input.decision === 'accept' ? 'done' : 'revise';
        },
      },
    };
  },
};
```


### `tests/test_a2_issue_delivery.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { multicaPackage } from '../src/workfolk/apps/multica.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';

const host = new AppHost(new Kernel());
const id = 'issue-delivery';
host.install(multicaPackage);
const submit = (name, input = null) => host.submit(id, name, input, host.current(id).revision);
await submit('create', { title: '补齐上手说明' });
await submit('assign', { assignee: 'writer' });
await assert.rejects(submit('review', { reviewer: 'maintainer', decision: 'accept' }), /已交付的证据/);
const first = await submit('deliver');
const fact = first.events.find(event => event.type === 'tool.succeeded');
assert.deepEqual(first.projection.issue.evidence, fact.artifact);
assert.equal(first.events[0].run.session.agentId, 'writer');
await assert.rejects(submit('review', { reviewer: 'writer', decision: 'accept' }), /维护者/);
await submit('review', { reviewer: 'maintainer', decision: 'revise' });
const next = await submit('deliver');
assert.notEqual(next.projection.issue.evidence.id, fact.artifact.id);
const done = await submit('review', { reviewer: 'maintainer', decision: 'accept' });
assert.equal(done.projection.issue.status, 'done');
assert.equal(host.replay(id)[3].projection.issue.status, 'review');
assert.deepEqual(done.events, []);
console.log('A2 assignment, delivery artifact and review gate passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -12,3 +12,4 @@
 await import('./test_a0_boundaries.mjs');
 await import('./test_a0_shared_world_app.mjs');
 await import('./test_a1_app_host.mjs');
+await import('./test_a2_issue_delivery.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_a2_issue_delivery.mjs
```

预期输出 `A2 assignment, delivery artifact and review gate passed`。

## 2. 在控制室接入 Issue 页面

页面显示 Issue 交付和评审。App 通过公开投影提供证据，页面提交表单时携带当前 revision。

### `src/workfolk/host/start.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -1,10 +1,12 @@
 import { AppHost } from '../app-sdk/host.ts';
+import { multicaPackage } from '../apps/multica.ts';
 import { sharedWorldPackage } from '../apps/shared-world.ts';
 import { Kernel } from '../kernel/execution.ts';
 import { localServer } from './local.ts';

 const host = new AppHost(new Kernel());
 host.install(sharedWorldPackage);
+host.install(multicaPackage);
 const server = localServer(host);
 server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
   const address = server.address();
```


### `src/workfolk/host/local.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/local.ts
+++ b/src/workfolk/host/local.ts
@@ -7,6 +7,9 @@
   ['/', ['index.html', 'text/html']],
   ['/room.js', ['room.js', 'text/javascript']],
   ['/room.css', ['room.css', 'text/css']],
+  ['/app-client.js', ['app-client.js', 'text/javascript']],
+  ['/issues', ['issue.html', 'text/html']],
+  ['/issue.js', ['issue.js', 'text/javascript']],
 ]);

 function json(response: ServerResponse, status: number, value: unknown): void {
```


### `control-room/index.html`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/control-room/index.html
+++ b/control-room/index.html
@@ -10,6 +10,7 @@
 <body>
   <main>
     <h1>Workfolk 控制室</h1>
+    <nav><a href="/issues">Issue 交付</a></nav>
     <section aria-labelledby="world-heading">
       <h2 id="world-heading">Shared World</h2>
       <dl id="world">
```


### `control-room/room.css`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/control-room/room.css
+++ b/control-room/room.css
@@ -8,12 +8,16 @@
 main { max-width: 54rem; margin: 0 auto; padding: clamp(1rem, 4vw, 3rem); }
 h1 { margin: 0 0 1.25rem; font-size: 1.75rem; }
 h2 { margin: 0 0 .75rem; font-size: 1.25rem; }
+nav { margin: 0 0 1rem; display: flex; flex-wrap: wrap; gap: .75rem; }
+a { color: #185747; }
 section { padding: 1.25rem 0; border-top: 1px solid #bdcec2; overflow-wrap: anywhere; }
 dl, .actions { display: flex; flex-wrap: wrap; gap: .7rem 1.25rem; }
 dl { margin: .75rem 0 1rem; }
 dl > div { min-width: 8rem; }
 dd { margin: 0; font-weight: 650; }
 label { display: block; margin-bottom: .35rem; }
+fieldset { border: 0; margin: 1rem 0; padding: 0; min-width: 0; }
+legend, fieldset > select { display: block; padding-inline-start: 0; margin-bottom: .5rem; }
 button, input, select { box-sizing: border-box; max-width: 100%; font: inherit; padding: .5rem .75rem; border: 1px solid #607f71; border-radius: .35rem; }
 input { min-width: min(100%, 14rem); flex: 1; }
 button { background: #185747; color: white; cursor: pointer; }
```


### `control-room/app-client.js`

创建文件并写入以下完整内容。

```js
export const byId = id => document.getElementById(id);
export function show(id, value) {
  byId(id).textContent = value;
}

export async function connect(id, render) {
  const endpoint = '/api/apps/' + id;
  const forms = Array.from(document.querySelectorAll('form[data-command]'));
  let current;

  const refresh = async () => {
    const response = await fetch(endpoint + '/current');
    const result = await response.json();
    if (!response.ok) throw new Error(result.error);
    current = result;
    render(current.projection);
  };

  for (const form of forms) {
    form.addEventListener('submit', async event => {
      event.preventDefault();
      const input = Object.fromEntries(new FormData(form, event.submitter));
      for (const node of forms) node.querySelector('fieldset').disabled = true;
      try {
        const response = await fetch(endpoint + '/commands', {
          method: 'POST',
          headers: { 'content-type': 'application/json' },
          body: JSON.stringify({ name: form.dataset.command, input, expectedRevision: current.revision }),
        });
        const result = await response.json();
        if (!response.ok) {
          if (response.status === 409) await refresh();
          throw new Error(result.error);
        }
        current = result;
        render(current.projection);
        show('status', '命令已处理');
      } catch (error) {
        show('status', error.message);
      } finally {
        for (const node of forms) node.querySelector('fieldset').disabled = false;
      }
    });
  }
  try {
    await refresh();
    for (const form of forms) form.querySelector('fieldset').disabled = false;
  } catch (error) {
    show('status', error.message);
  }
}
```


### `control-room/issue.html`

创建文件并写入以下完整内容。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Issue 交付 · Workfolk</title>
  <link rel="stylesheet" href="/room.css">
  <script type="module" src="/issue.js"></script>
</head>
<body>
  <main>
    <nav><a href="/">控制室</a></nav>
    <h1>Issue 交付</h1>
    <section aria-labelledby="issue-title">
      <h2 id="issue-title">项目 Handbook</h2>
      <p id="issue">尚未创建 Issue</p>
      <p id="evidence"></p>
      <form data-command="create">
        <fieldset disabled>
          <legend>新建 Issue</legend>
          <label for="title">标题</label>
          <div class="actions"><input id="title" name="title" required maxlength="100"><button>创建</button></div>
        </fieldset>
      </form>
      <form data-command="assign">
        <fieldset disabled>
          <legend>分配任务</legend>
          <label for="assignee">执行者</label>
          <select name="assignee" id="assignee"><option value="writer">Writer</option></select>
          <button>分配</button>
        </fieldset>
      </form>
      <form data-command="deliver"><fieldset disabled><legend>提交成果</legend><button>生成交付说明</button></fieldset></form>
      <form data-command="review">
        <fieldset disabled>
          <legend>交付评审</legend>
          <input type="hidden" name="reviewer" value="maintainer">
          <button name="decision" value="accept">接受交付</button>
          <button name="decision" value="revise">要求修改</button>
        </fieldset>
      </form>
      <p role="status" id="status"></p>
    </section>
  </main>
</body>
</html>
```


### `control-room/issue.js`

创建文件并写入以下完整内容。

```js
import { connect, show } from '/app-client.js';

const statuses = { open: '待分配', assigned: '已分配', review: '待评审', revise: '待修改', done: '已交付' };
await connect('issue-delivery', ({ issue }) => {
  show('issue', issue ? issue.title + ' · ' + statuses[issue.status] : '尚未创建 Issue');
  show('evidence', issue?.evidence?.value ?? '');
});
```


编译后运行 `npm run host`，打开 `http://127.0.0.1:4173/issues`。创建 Issue、分配给 Writer、生成交付说明，然后选择「要求修改」。再次生成说明并接受交付，观察 Issue 状态变为「已交付」。

### 读者检查

```bash
npm run build
```

预期 Issue App 的注册与所有 TypeScript 入口一起编译。

## 回归与交接

```bash
npm run build && npm test
```

A3 使用同一个 App SDK，将执行门槛换成 Worktree 的创建、审查与清理。 [A3 计划](../../07-orca-app/plan.md)
