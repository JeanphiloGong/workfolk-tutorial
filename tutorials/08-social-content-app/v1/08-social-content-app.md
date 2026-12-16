# A4 Social Content Brief 与草稿 · V1 实施

编辑填写主题、受众和资料原文。研究员先交付来源，编辑确认后写作者才能生成并交付一份本地草稿。

已有 Social Brief 和确定性资料工具。此前它们用于 World 原型；这一章用已注册的内容 App 承接简报、证据和编辑确认。

同一个 Brief 可以在浏览器完成研究、确认、草稿和评审，草稿 Artifact 能追溯来源。

## 起点

运行仓库 `385e45f` 加上 A3 的已重放改动。沿用 K0 的 TypeScript、Node.js（至少 22.19.0）和 npm 环境，在 `workfolk-learning` 根目录继续操作。

先应用前置章节的全部代码并通过该章检查。[A3](../../07-orca-app/v1/07-orca-app.md)

研究读取随 Brief 提供的本地文本。草稿保存在 App 内存和 Kernel 工具事件中。发布与真实平台账号授权归现有社交应用。 [版本计划](plan.md) · [接口](api.md)

## 1. 从可追溯资料生成本地草稿

确认使用已返回的 Artifact。读取失败时不能确认，也不能创建草稿，修正 Brief 后可以重新研究。

### `src/workfolk/apps/social-content.ts`

创建文件并写入以下完整内容。

```ts
import type { SocialBrief } from '../adapters/social-media.ts';
import { CommandError, type AppPackage } from '../app-sdk/host.ts';
import { fakeRuntime } from '../kernel/fake-runtime.ts';
import type { Artifact } from '../kernel/model.ts';
import { DeterministicSourceTool } from '../tools.ts';

export const socialContentPackage: AppPackage = {
  manifest: { id: 'social-content', name: '内容工作台', version: 1, sdkVersion: 1,
    capabilities: ['source.read', 'draft.compose'] },
  open(run) {
    let brief: SocialBrief | null = null;
    let research: Artifact | null = null;
    let confirmed = false;
    let draft: Artifact | null = null;
    let reviewed = false;
    let failure: string | null = null;
    let briefCount = 0;
    return {
      project: () => ({
        brief: brief && { id: brief.id, topic: brief.topic, audience: brief.audience, acceptance: brief.acceptance },
        research, confirmed, draft, reviewed, failure,
      }),
      commands: {
        brief(input) {
          if (brief && !failure) throw new CommandError(409, '当前 Brief 正在处理');
          if (!input || typeof input !== 'object' || Array.isArray(input) ||
              typeof input.topic !== 'string' || !input.topic.trim() || input.topic.length > 100 ||
              typeof input.audience !== 'string' || !input.audience.trim() || input.audience.length > 100 ||
              typeof input.sourceText !== 'string' || input.sourceText.length > 1000) {
            throw new CommandError(400, '填写主题、受众和 1000 字以内的来源');
          }
          brief = { id: 'brief-' + ++briefCount, topic: input.topic.trim(), audience: input.audience.trim(),
            sourceText: input.sourceText, acceptance: '标明资料来自用户提供的原文' };
          failure = null;
        },
        async research() {
          if (!brief || research || failure) throw new CommandError(409, '需要待研究的 Brief');
          let artifact: Artifact | undefined;
          const tool = new DeterministicSourceTool();
          const result = await run({ id: brief.id + '/research', workflowId: 'research', input: brief.sourceText },
            { id: 'researcher', runtimeId: 'fake' }, fakeRuntime(async (source, ctx) => {
              artifact = await ctx.callTool(tool.id, source);
              return artifact.id;
            }), {
              grants: [{ capability: 'source.read', approvedBy: 'brief policy', expiresAt: Date.now() + 60_000 }],
              tools: [{ name: tool.id, capability: 'source.read', repeatable: true, async execute(source) {
                return (await tool.run({ source: String(source) })).body;
              } }],
            });
          if (result.status === 'succeeded' && artifact) research = artifact;
          else failure = result.error ?? '研究中断';
        },
        confirm() {
          if (!research || confirmed) throw new CommandError(409, '需要尚未确认的研究成果');
          confirmed = true;
        },
        async draft() {
          if (!brief || !research || !confirmed || draft) throw new CommandError(409, '先确认研究成果');
          let artifact: Artifact | undefined;
          const { topic, audience, acceptance } = brief;
          const result = await run({ id: brief.id + '/draft', workflowId: 'draft', input: research.value,
            inputArtifactIds: [research.id] }, { id: 'writer', runtimeId: 'fake' }, fakeRuntime(async (facts, ctx) => {
            artifact = await ctx.callTool('compose-draft', facts);
            return artifact.id;
          }), {
            grants: [{ capability: 'draft.compose', approvedBy: 'confirmed research policy', expiresAt: Date.now() + 60_000 }],
            tools: [{ name: 'compose-draft', capability: 'draft.compose', repeatable: true, async execute(facts) {
              return '# ' + topic + '\n读者：' + audience + '\n\n' + facts + '\n\n' + acceptance;
            } }],
          });
          if (result.status !== 'succeeded' || !artifact) throw new Error('draft run did not complete');
          draft = artifact;
        },
        review() {
          if (!draft || reviewed) throw new CommandError(409, '需要待评审的草稿');
          reviewed = true;
        },
      },
    };
  },
};
```


### `tests/test_a4_social_content.mjs`

创建文件并写入以下完整内容。

```js
import assert from 'node:assert/strict';
import { AppHost } from '../src/workfolk/app-sdk/host.ts';
import { socialContentPackage } from '../src/workfolk/apps/social-content.ts';
import { Kernel } from '../src/workfolk/kernel/execution.ts';

const id = 'social-content';
const host = new AppHost(new Kernel());
host.install(socialContentPackage);
const submit = (name, input = null) => host.submit(id, name, input, host.current(id).revision);
const brief = { topic: '活动记录', audience: '读者', sourceText: '' };
await submit('brief', brief);
const failed = await submit('research');
assert.ok(failed.events.some(event => event.type === 'tool.failed'));
assert.equal(failed.projection.research, null);
await assert.rejects(submit('draft'), /先确认/);

await submit('brief', { ...brief, sourceText: '周五开放源文件。' });
const facts = await submit('research');
await assert.rejects(submit('draft'), /先确认/);
await submit('confirm');
const created = await submit('draft');
assert.deepEqual(created.projection.draft.inputArtifactIds, [facts.projection.research.id]);
assert.match(created.projection.draft.value, /周五开放源文件/);
assert.ok(created.events.some(event => event.type === 'tool.succeeded' && event.artifact.id === created.projection.draft.id));
assert.equal((await submit('review')).projection.reviewed, true);
console.log('A4 confirmed research, linked draft and failed source passed');
```


### `tests/run.mjs`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/tests/run.mjs
+++ b/tests/run.mjs
@@ -14,3 +14,4 @@
 await import('./test_a1_app_host.mjs');
 await import('./test_a2_issue_delivery.mjs');
 await import('./test_a3_worktree.mjs');
+await import('./test_a4_social_content.mjs');
```


### 读者检查

```bash
node --experimental-strip-types tests/test_a4_social_content.mjs
```

预期输出 `A4 confirmed research, linked draft and failed source passed`。

## 2. 让编辑在内容工作台核对来源

研究和草稿分别显示，编辑先确认事实再制作草稿。

### `src/workfolk/host/start.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/start.ts
+++ b/src/workfolk/host/start.ts
@@ -3,6 +3,7 @@
 import { multicaPackage } from '../apps/multica.ts';
 import { orcaPackage } from '../apps/orca.ts';
 import { sharedWorldPackage } from '../apps/shared-world.ts';
+import { socialContentPackage } from '../apps/social-content.ts';
 import { Kernel } from '../kernel/execution.ts';
 import { localServer } from './local.ts';

@@ -10,6 +11,7 @@
 host.install(sharedWorldPackage);
 host.install(multicaPackage);
 host.install(orcaPackage(tmpdir()));
+host.install(socialContentPackage);
 const server = localServer(host);
 server.listen(Number(process.env.WORKFOLK_PORT ?? '4173'), '127.0.0.1', () => {
   const address = server.address();
```


### `src/workfolk/host/local.ts`

将差异保存到临时文件后，从仓库根目录用 `git apply <补丁路径>` 应用。

```diff
--- a/src/workfolk/host/local.ts
+++ b/src/workfolk/host/local.ts
@@ -12,6 +12,8 @@
   ['/issue.js', ['issue.js', 'text/javascript']],
   ['/worktrees', ['worktree.html', 'text/html']],
   ['/worktree.js', ['worktree.js', 'text/javascript']],
+  ['/content', ['content.html', 'text/html']],
+  ['/content.js', ['content.js', 'text/javascript']],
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
-    <nav><a href="/issues">Issue 交付</a><a href="/worktrees">Goal 与工作树</a></nav>
+    <nav><a href="/issues">Issue 交付</a><a href="/worktrees">Goal 与工作树</a><a href="/content">内容工作台</a></nav>
     <section aria-labelledby="world-heading">
       <h2 id="world-heading">Shared World</h2>
       <dl id="world">
```


### `control-room/content.html`

创建文件并写入以下完整内容。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>内容工作台 · Workfolk</title>
  <link rel="stylesheet" href="/room.css">
  <script type="module" src="/content.js"></script>
</head>
<body>
  <main>
    <nav><a href="/">控制室</a></nav>
    <h1>内容工作台</h1>
    <section aria-labelledby="brief-title">
      <h2 id="brief-title">Brief 与研究</h2>
      <p id="brief"></p>
      <form data-command="brief">
        <fieldset disabled>
          <legend>填写 Brief</legend>
          <p><label for="topic">主题</label><input id="topic" name="topic" required maxlength="100"></p>
          <p><label for="audience">受众</label><input id="audience" name="audience" required maxlength="100"></p>
          <p><label for="sourceText">资料原文</label><input id="sourceText" name="sourceText" maxlength="1000"></p>
          <button>保存 Brief</button>
        </fieldset>
      </form>
      <form data-command="research"><fieldset disabled><legend>研究</legend><button>读取资料</button></fieldset></form>
      <pre id="research" hidden></pre>
      <p id="result"></p>
      <form data-command="confirm"><fieldset disabled><legend>确认</legend><button>确认研究结果</button></fieldset></form>
    </section>
    <section aria-labelledby="draft-title">
      <h2 id="draft-title">草稿</h2>
      <form data-command="draft"><fieldset disabled><legend>编写</legend><button>生成草稿</button></fieldset></form>
      <pre id="draft" hidden></pre>
      <form data-command="review"><fieldset disabled><legend>评审</legend><button>接受草稿</button></fieldset></form>
      <p id="review"></p>
      <p id="status" role="status"></p>
    </section>
  </main>
</body>
</html>
```


### `control-room/content.js`

创建文件并写入以下完整内容。

```js
import { byId, connect, show } from '/app-client.js';

await connect('social-content', ({ brief, research, confirmed, draft, reviewed, failure }) => {
  show('brief', brief ? brief.topic + ' · ' + brief.audience : '尚无 Brief');
  show('result', failure ?? (confirmed ? '已确认资料' : ''));
  for (const [id, artifact] of [['research', research], ['draft', draft]]) {
    byId(id).hidden = !artifact;
    show(id, artifact?.value ?? '');
  }
  show('review', reviewed ? '草稿已评审' : '');
});
```


编译后运行 `npm run host` 并访问 `http://127.0.0.1:4173/content`。保存主题和受众，留空资料并尝试读取，观察失败。补充资料并再次保存，依次读取资料、确认研究结果、生成草稿、接受草稿。

### 读者检查

```bash
npm run build
```

预期内容 App 的注册与入口通过构建。

## 回归与交接

```bash
npm run build && npm test
```

NW 将同一个 SDK 接到 New World 的角色决策和季度结算。 [NW 计划](../../09-new-world-app/plan.md)
