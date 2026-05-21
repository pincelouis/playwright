# Playwright Development Skill

> Paste the contents of this file when creating a new skill in Claude web (Projects → Skills → New Skill).

---

## What This Skill Covers

Expert knowledge for developing the [microsoft/playwright](https://github.com/microsoft/playwright) monorepo: adding APIs, MCP tools, CLI commands, vendoring dependencies, debugging regressions, and analysing CI failures.

---

## Monorepo Structure

### Key Packages

| Package | npm name | Purpose |
|---------|----------|---------|
| `playwright-core` | `playwright-core` | Browser automation engine: client, server, dispatchers, protocol |
| `playwright` | `playwright` | Test runner + browser automation (public package) |
| `playwright-test` | `@playwright/test` | Test runner entry point |
| `playwright-client` | `@playwright/client` | Standalone client package |
| `protocol` | *(internal)* | RPC protocol definitions (`protocol.yml` → generated `channels.d.ts`) |

Browser packages: `playwright-chromium`, `playwright-firefox`, `playwright-webkit` (per-browser distributions).

Tooling packages: `html-reporter`, `trace-viewer`, `recorder`, `web`, `injected`.

Component testing: `playwright-ct-core`, `playwright-ct-react`, `playwright-ct-vue`.

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `tests/` | All test suites (page, library, playwright-test, mcp, components) |
| `docs/src/` | API documentation — **source of truth** for public TypeScript types |
| `docs/src/api/` | Per-class API reference (`class-page.md`, `class-locator.md`, …) |
| `utils/` | Build scripts, code generation, linting, doc tools |
| `browser_patches/` | Browser engine patches |

---

## Build, Lint, and Test

### Build

```bash
npm run build       # Full build
npm run watch       # Watch mode (recommended during development)
```

Assume watch is running; generated files (types, channels, validators) are produced automatically.

### Lint (always run before committing)

```bash
npm run flint
```

Runs eslint, tsc, doclint, check-deps, generate_channels, generate_types, lint-tests, test-types, lint-packages, code-snippet linting in parallel. **Do not use `tsc --noEmit` or individual lint commands separately.**

### Test Commands

| Command | Scope |
|---------|-------|
| `npm run ctest <filter>` | Chromium-only library tests — **use during development** |
| `npm run test <filter> -- --project=<chromium\|firefox\|webkit>` | All library / per project |
| `npm run ttest <filter>` | Test runner (`tests/playwright-test/`) |
| `npm run ctest-mcp <filter>` | Chromium-only MCP tools (`tests/mcp/`) |
| `npm run test-mcp <filter> -- --project=<chromium\|firefox\|webkit>` | MCP tools (`tests/mcp/`) |

**Filtering:**
```bash
npm run ctest tests/page/locator-click.spec.ts         # Specific file
npm run ctest tests/page/locator-click.spec.ts:12      # Specific line
npm run ctest -- --grep "should click"                 # By test name
npm run ctest-mcp snapshot                             # By file name part
```

### Test Directories and Fixtures

| Directory | Import | Key Fixtures | What to Test |
|-----------|--------|--------------|--------------|
| `tests/page/` | `import { test, expect } from './pageTest'` | `page`, `server`, `browserName` | User interactions: click, fill, navigate, locators, assertions |
| `tests/library/` | `import { browserTest, expect } from '../config/browserTest'` | `browser`, `context`, `browserType` | Browser/context lifecycle, cookies, permissions |
| `tests/playwright-test/` | `import { test, expect } from './playwright-test-fixtures'` | test runner fixtures | Test runner: reporters, config, annotations, retries |
| `tests/mcp/` | `import { test, expect } from './fixtures'` | `client`, `server` | MCP tools via `client.callTool()` |

**Decision rule:** Does the test need `browser`/`browserType`/`context` → `tests/library/`. Just needs `page` + `server` → `tests/page/`.

---

## Architecture: Client, Server, and Dispatchers

Playwright uses a **client-server architecture** connected by a protocol layer. The client provides the public API; the server performs actual browser automation; dispatchers bridge the two over an RPC channel.

### Package Layout

```
packages/protocol/src/
  protocol.yml              — RPC protocol definition (source of truth)
  channels.d.ts             — generated TypeScript channel interfaces

packages/playwright-core/src/
  client/                   — public API objects (ChannelOwner subclasses)
  server/                   — browser automation implementation (SdkObject subclasses)
  server/dispatchers/       — protocol bridge (Dispatcher subclasses)
  protocol/                 — validators (generated + primitives)
  utils/isomorphic/         — shared code used by both client and server
```

### DEPS / Import Rules

**Key rule:** Client code NEVER imports server code. Server code NEVER imports client code. They communicate only through the protocol.

Every directory has a `DEPS.list` constraining its imports, enforced by `npm run flint`. Entries can be relative paths, alias paths (`@isomorphic/**`, `@utils/**`), or `node_modules/<pkg>`. The `"strict"` marker disables inheritance from parent folders; section headers like `[filename.ts]` scope rules to a single file.

**Vendored npm packages** (anything under `node_modules/`) go through `src/utilsBundle.ts` — a single bundled file. See the Vendoring section for how to add one.

### Protocol Layer

`packages/protocol/src/protocol.yml` defines all RPC interfaces. Running `node utils/generate_channels.js` (or watch) produces:
- `channels.d.ts` — TypeScript types (`PageChannel`, `PageGotoParams`, `PageGotoResult`, etc.)
- `validator.ts` — runtime validators
- `protocolMetainfo.ts` — method flags (slowMo, snapshot, etc.)

**Wire format:**
```
Client → Server (RPC call):   { id, guid, method, params, metadata? }
Server → Client (response):   { id, result } or { id, error, log? }
Server → Client (event):      { guid, method, params }
Server → Client (lifecycle):  { guid, method: '__create__'|'__adopt__'|'__dispose__', params }
```

### Client Layer — ChannelOwner

Every client-side API object (`Page`, `Frame`, `Browser`, etc.) extends `ChannelOwner<T>` in `packages/playwright-core/src/client/channelOwner.ts`.

Key properties: `_connection`, `_channel` (Proxy that intercepts calls and sends RPC), `_guid`, `_type`, `_parent`, `_objects`, `_initializer`.

`_channel` is a Proxy: calling `this._channel.goto(params)` → validates `PageGotoParams` → calls `connection.sendMessageToServer()`.

### Server Layer — SdkObject

Every server-side domain object extends `SdkObject` in `packages/playwright-core/src/server/instrumentation.ts`.

Key properties: `guid`, `attribution` (ownership chain), `instrumentation` (hooks for tracing, debugging).

`Page` delegates browser-specific operations to a `PageDelegate` interface; implementations live in `server/chromium/crPage.ts`, `server/firefox/ffPage.ts`, `server/webkit/wkPage.ts`.

### Dispatcher Layer

Dispatchers translate protocol calls to server code calls — they do NOT implement logic themselves. Each wraps an `SdkObject` and exposes methods matching the protocol channel.

```typescript
class Dispatcher<Type extends SdkObject, ChannelType, ParentScopeType extends DispatcherScope>
```

Key methods: `_dispatchEvent`, `_runCommand`, `_dispose`, `adopt`.

Static factory pattern (ensures one dispatcher per object):
```typescript
static from(parentScope, object): XxxDispatcher {
  return parentScope.connection.existingDispatcher<XxxDispatcher>(object) || new XxxDispatcher(parentScope, object);
}
```

### End-to-End Flow: `await page.goto('https://example.com')`

```
CLIENT:
  Page.goto() → _wrapApiCall() → _channel.goto({ url, timeout })
    → Proxy validates PageGotoParams
    → connection.sendMessageToServer() → sends { id: 1, guid: 'page@abc', method: 'goto', params }

SERVER:
  DispatcherConnection.dispatch(message)
    → validates params → creates CallMetadata
    → instrumentation.onBeforeCall()
    → PageDispatcher._runCommand('goto', params)
      → Frame.goto() → PageDelegate.navigateFrame() → CDP/protocol call
    → validates result → instrumentation.onAfterCall()
    → sends { id: 1, result: { response: { guid: 'response@xyz' } } }

CLIENT:
  connection.dispatch(response) → resolves callback → returns Response object
```

---

## Adding and Modifying APIs (6-Step Process)

Before implementing, go over all steps to understand and plan. Follow them in order.

### Step 1: Define API in Documentation

Define (or update) API in `docs/src/api/class-xxx.md`. Use the version from `package.json` (without `-next`).

```markdown
## async method: Page.methodName
* since: v1.XX
- returns: <[null]|[Response]>

Description of the method.

### param: Page.methodName.paramName
* since: v1.XX
- `paramName` <[string]>

### option: Page.methodName.optionName
* since: v1.XX
- `optionName` <[string]>
```

Key syntax: `* since: v1.XX`, `* langs: js, python`, `<[string]>`, `<[null]|[Response]>`, `<[Array]<[Locator]>>`, `### param:` (required), `### option:` (optional), `= %%-placeholder-name-%%` (shared param reuse).

Watch auto-generates `types/types.d.ts` and `types/test.d.ts`. Keep methods sorted alphabetically within each file.

### Step 2: Implement Client API

In `packages/playwright-core/src/client/xxx.ts`:

```typescript
// Direct channel call (most common)
async methodName(param: string, options: channels.FrameMethodNameOptions = {}): Promise<void> {
  await this._channel.methodName({ param, ...options, timeout: this._timeout(options) });
}

// With response wrapping
async goto(url: string, options: channels.FrameGotoOptions = {}): Promise<network.Response | null> {
  return network.Response.fromNullable(
    (await this._channel.goto({ url, ...options, timeout: this._timeout(options) })).response
  );
}
```

### Step 3: Define Protocol Channel

In `packages/protocol/src/protocol.yml`:

```yaml
Page:
  commands:
    methodName:
      title: Short description for tracing
      parameters:
        url: string                    # required
        timeout: float
        referer: string?               # optional (? suffix)
        button:
          type: enum?
          literals: [left, right, middle]
        modifiers:
          type: array?
          items:
            type: enum
            literals: [Alt, Control, Meta, Shift]
        position: Point?
      returns:
        response: Response?
      flags:
        slowMo: true
        snapshot: true
```

Type primitives: `string`, `int`, `float`, `boolean`, `binary`, `json`. Optional: append `?`. Arrays: `type: array` with `items:`. Flags: `slowMo`, `snapshot`, `pausesBeforeAction`, `pausesBeforeInput`.

Watch auto-generates `channels.d.ts`, `validator.ts`, `protocolMetainfo.ts`.

### Step 4: Implement Dispatcher

In `packages/playwright-core/src/server/dispatchers/xxxDispatcher.ts`:

```typescript
// Simple pass-through
async methodName(params: channels.PageMethodNameParams, progress: Progress): Promise<void> {
  await this._page.methodName(progress, params.value);
}

// With response wrapping
async goto(params: channels.FrameGotoParams, progress: Progress): Promise<channels.FrameGotoResult> {
  return { response: ResponseDispatcher.fromNullable(this._browserContextDispatcher,
    await this._frame.goto(progress, params.url, params)) };
}

// With dispatcher extraction
async expectScreenshot(params: channels.PageExpectScreenshotParams, progress: Progress): Promise<channels.PageExpectScreenshotResult> {
  const mask = (params.mask || []).map(({ frame, selector }) => ({
    frame: (frame as FrameDispatcher)._object, selector,
  }));
  return await this._page.expectScreenshot(progress, { ...params, mask });
}
```

All methods receive `Progress` for timeout/cancellation.

### Step 5: Implement Server Logic

In `packages/playwright-core/src/server/xxx.ts`. Delegates browser-specific operations to `crPage.ts` / `ffPage.ts` / `wkPage.ts`.

### Step 6: Write Tests

- Page interactions → `tests/page/xxx.spec.ts` (use `page` fixture)
- Browser/context lifecycle → `tests/library/xxx.spec.ts` (use `context` fixture)

```typescript
// Page test
import { test as it, expect } from './pageTest';
it('should do something @smoke', async ({ page, server }) => {
  await page.goto(server.EMPTY_PAGE);
  expect(page.url()).toBe(server.EMPTY_PAGE);
});

// Library test
import { contextTest as it, expect } from '../config/browserTest';
it('should work with context', async ({ context, server }) => {
  const page = await context.newPage();
  await page.goto(server.EMPTY_PAGE);
});
```

Available fixtures: `page`, `context`, `server` (`server.EMPTY_PAGE`, `server.PREFIX`, `server.CROSS_PROCESS_PREFIX`), `httpsServer`, `asset(name)`, `browserName`, `channel`, `isAndroid`, `isBidi`, `isElectron`, `isWindows`, `isMac`, `isLinux`, `mode`.

---

## Adding MCP Tools

### Step 1: Create the Tool File

Create `packages/playwright-core/src/tools/backend/<your-tool>.ts`.

```typescript
import { z } from '../../zodBundle';
import { defineTool, defineTabTool } from './tool';

const myTool = defineTabTool({
  capability: 'core',          // ToolCapability

  schema: {
    name: 'browser_my_tool',   // MCP tool name (browser_ prefix)
    title: 'My Tool',
    description: 'Does something',
    inputSchema: z.object({
      ref: z.string().describe('Element reference from snapshot'),
      value: z.string().optional().describe('Optional value'),
    }),
    type: 'action',            // 'input' | 'assertion' | 'action' | 'readOnly'
  },

  handle: async (tab, params, response) => {
    await tab.page.click(`[ref="${params.ref}"]`);
    response.addCode(`await page.click('[ref="${params.ref}"]');`);
    response.setIncludeSnapshot();
  },
});

export default [myTool];
```

**`defineTabTool` vs `defineTool`:** Use `defineTabTool` for most tools (receives a `Tab`, auto-handles modal state). Use `defineTool` when you need `context.ensureBrowserContext()` without a specific tab.

**Response API:** `addTextResult(text)`, `addError(error)`, `addCode(code)`, `setIncludeSnapshot()`, `setIncludeFullSnapshot(filename?)`, `addResult(title, data, fileTemplate)`, `registerImageResult(data, 'png'|'jpeg')`.

**Schema types:** `'action'` (state-changing), `'input'` (user input), `'readOnly'` (queries), `'assertion'` (verification).

### Step 2: Add ToolCapability (if needed)

In `packages/playwright-core/src/tools/mcp/config.d.ts`. Tools with `core*` capabilities are always enabled; others need `--caps` or config `capabilities` array. `skillOnly: true` tools are only available in skill mode.

### Step 3: Register the Tool

In `packages/playwright-core/src/tools/backend/tools.ts`:
```typescript
import myTool from './myTool';
export const browserTools: Tool<any>[] = [...existing, ...myTool];
```

### Step 4: Write MCP Tests

Create `tests/mcp/<category>.spec.ts`:

```typescript
import { test, expect } from './fixtures';

test('browser_my_tool', async ({ client, server }) => {
  await client.callTool({ name: 'browser_navigate', arguments: { url: server.PREFIX } });
  expect(await client.callTool({
    name: 'browser_my_tool',
    arguments: { ref: 'e1' },
  })).toHaveResponse({
    code: `await page.click('[ref="e1"]');`,
    snapshot: expect.stringContaining('some content'),
  });
});
```

**Custom matchers:** `toHaveResponse({ code?, snapshot?, page?, error?, isError?, result?, events?, modalState? })`, `toHaveTextResponse(text)`.

Run: `npm run ctest-mcp <category>` (do not use `test --debug`).

---

## Adding CLI Commands

CLI commands are thin wrappers over MCP tools. Implement the MCP tool first.

### Declare the Command

In `packages/playwright-core/src/tools/cli-daemon/commands.ts`:

```typescript
import { z } from '../../zodBundle';
import { declareCommand } from './command';

const myCommand = declareCommand({
  name: 'my-command',
  description: 'Does something',
  category: 'core',
  args: z.object({
    url: z.string().describe('The URL to navigate to'),
  }),
  options: z.object({
    submit: z.boolean().optional().describe('Whether to submit'),
  }),
  toolName: 'browser_my_tool',
  // OR dynamic: toolName: ({ submit }) => submit ? 'browser_submit' : 'browser_type',
  toolParams: ({ url, submit }) => ({ url, submit }),
});
```

Add to the `commandsArray` at the bottom in the correct category section.

**Special patterns:** `toolName: ''` for daemon-handled commands (close, list, install); `numberArg` for numeric CLI args; dynamic `toolName` function.

### Write CLI Tests

Create `tests/mcp/cli-<category>.spec.ts`:

```typescript
import { test, expect } from './cli-fixtures';

test('my-command', async ({ cli, server }) => {
  await cli('open', server.PREFIX);
  const { output, snapshot } = await cli('my-command', 'arg1', '--option=value');
  expect(output).toContain('expected text');
});
```

`cli(...args)` returns `{ output, error, exitCode, snapshot, attachments }`.

Run: `npm run ctest-mcp cli-<category>`.

---

## Adding Config Options

When adding a new config option, update these files in order:

1. **Type definition:** `packages/playwright-core/src/tools/mcp/config.d.ts` — add to `Config` type with JSDoc.
2. **CLI options type:** `packages/playwright-core/src/tools/mcp/config.ts` — add to `CLIOptions` type. If needed in `FullConfig`, update `FullConfig` and `defaultConfig`.
3. **Config from CLI:** `configFromCLIOptions()` in `config.ts` — map CLI option to config.
4. **Config from env:** `configFromEnv()` in `config.ts` — `envToString`, `envToBoolean`, `numberParser`, `commaSeparatedList`, `semicolonSeparatedList`.
5. **MCP server CLI:** `packages/playwright-core/src/tools/mcp/program.ts` — add `command.option('--my-option <value>', 'description')`.
6. **Merge config:** If nested, update `mergeConfig()` in `config.ts`.

**Config resolution order:** `defaultConfig` → config file → env vars → CLI args (last wins).

---

## Vendoring NPM Dependencies

To inline a new npm package into `utilsBundle` (so it loads via `require('./utilsBundle').<key>`):

1. **Install:** Add to root `package.json` `devDependencies`.

2. **Export from `src/utilsBundle.ts`:**
   ```ts
   import fooLibrary from 'foo';
   export const foo = fooLibrary;       // default export
   // OR:
   import * as fooLibrary from 'foo';
   export const foo = fooLibrary;       // namespace
   ```

3. **Add mapping to `utils/build/utilsBundleMapping.js`:**
   ```js
   'foo': { default: 'foo' },
   // OR:
   'foo': { namespace: 'foo' },
   // OR:
   'foo': { named: { namedSymbol: 'fooNamedSymbol' } },
   ```

4. **Update DEPS.list:** Add `node_modules/foo` to the file/folder's `DEPS.list`.

5. **Run `npm run flint`** — missing mappings surface as `node_modules/` references leaking into `coreBundle.js`.

**In-tree third-party helpers:** Drop a `.ts` file under `server/utils/third_party/`, re-export from `server/utils/index.ts`, and import via `@utils/third_party/<name>`.

---

## Coding Conventions

### Naming (exported classes)

- `private _method()` — only used within the class itself
- `_method()` (no `private`) — used by other code in the same file, not outside
- `method()` (public) — used in other files

Non-exported classes have no naming convention.

### Comments

Default to **no comments**. Only add one when the WHY is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug, behavior that would surprise a reader. Never explain WHAT the code does.

---

## Commit Convention

Before committing: `npm run flint` and fix all errors.

Semantic commit messages: `label(scope): description`

Labels: `fix`, `feat`, `chore`, `docs`, `test`, `devops`

```bash
git checkout -b fix-39562
# ... make changes ...
git add <changed-files>
git commit -m "$(cat <<'EOF'
fix(proxy): handle SOCKS proxy authentication

Fixes: https://github.com/microsoft/playwright/issues/39562
EOF
)"
```

- **Never amend commits.** Always create a new commit for follow-up changes. Amending rewrites history and forces a force-push, losing the incremental review trail.
- **Never `git push` without an explicit instruction to push.** Wait for confirmation before pushing.
- Never add Co-Authored-By agents or "Generated with" in commit messages.
- Branch naming for issue fixes: `fix-<issue-number>`

---

## Debugging Regressions Across Published Versions

When a user reports a regression between two published versions (e.g. "works in 1.58, broken in 1.59.1"), reproduce side by side from npm — do NOT try to bisect against the monorepo source.

```bash
mkdir -p ~/tmp/<good>/tests ~/tmp/<bad>/tests
# Skip npm init playwright@latest (interactive). Do this instead:
( cd ~/tmp/<good> && npm init -y && npm install @playwright/test@<good-ver> && npx playwright install chromium )
( cd ~/tmp/<bad>  && npm init -y && npm install @playwright/test@<bad-ver> && npx playwright install chromium )
```

Use a **minimal** `playwright.config.ts` with a **single chromium project** (the default scaffold's 3-project config multiplies test runs by 3):

```ts
import { defineConfig, devices } from '@playwright/test';
export default defineConfig({
  testDir: './tests',
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
});
```

**Investigating the diff:** The compiled JS in `node_modules/playwright-core/lib/` is the source of truth. Grep for candidate functions and diff between versions. Patches are usually 1–3 lines.

**Verifying:** Edit the compiled JS in `~/tmp/<bad>/node_modules/playwright/lib/...` directly and re-run — no build step needed.

**Pitfalls:**
- Don't use `npm init playwright@latest` (interactive). Use `npm init -y` + `npm install @playwright/test@<ver>`.
- Don't use the scaffold's default 3-project config.
- Don't map the bug to monorepo source first — investigate `node_modules/` first, then propose the upstream patch.
- `/tmp/` is not `~/tmp/` — prefer `~/tmp/`.

---

## Analysing CI Failures

To analyse CI health for the last commit on `main`:

1. **Fetch logs:**
   ```bash
   bash .claude/skills/playwright-devops/fetch-commit-logs.sh [<sha>]
   ```
   Creates `~/tmp/commit-<short-sha>/` with `summary.json` and `<workflow>/<job>.log` files for each failed job.

2. **Read `summary.json`** to get commit message and list of failed workflows/jobs.

3. **Read each `.log` file** and extract failing test names and error messages.

4. **Compile a report** grouped by root cause: possible regressions (related to this commit), pre-existing/flaky, infrastructure issues.

5. Save to `ci-failures-<short-sha>.md` in the repo root.

---

## MCP Tools Directory Reference

```
packages/playwright-core/src/tools/
├── backend/          # All MCP tool implementations
│   ├── tool.ts       # defineTool(), defineTabTool()
│   ├── tools.ts      # Tool registry (browserTools array)
│   ├── navigate.ts   # navigate, goBack, goForward, reload
│   ├── form.ts       # click, type, fill, select, check
│   ├── snapshot.ts   # page snapshot
│   ├── keyboard.ts   # press, keydown, keyup
│   ├── mouse.ts      # mouse move, click, wheel
│   ├── tabs.ts       # tab management
│   ├── cookies.ts    # cookie CRUD
│   ├── route.ts      # request mocking/routing
│   ├── screenshot.ts # screenshots
│   ├── tracing.ts    # trace recording
│   ├── video.ts      # video recording
│   ├── runCode.ts    # run Playwright code
│   └── verify.ts     # assertions
├── mcp/              # MCP server (config.d.ts, config.ts, program.ts)
├── cli-client/       # CLI client (program.ts, session.ts)
└── cli-daemon/       # CLI daemon (command.ts, commands.ts, helpGenerator.ts)

tests/mcp/
├── fixtures.ts       # MCP fixtures (client, startClient, server)
├── cli-fixtures.ts   # CLI fixtures (cli helper)
└── *.spec.ts         # Tests
```
