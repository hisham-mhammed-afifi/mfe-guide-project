# 19. Migrate UI in NX Console — Visual Migration Workflow (NX 21+)

> **Domain:** NX 22 Workspace | **Stack:** NX 22, NX Console (VS Code / Cursor), Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

The Migrate UI is a visual interface inside NX Console that replaces the multi-step CLI migration workflow with a guided, step-by-step experience. Instead of running `nx migrate latest`, inspecting `migrations.json` manually, and running migrations blind, the Migrate UI shows each migration's file changes as diffs, lets you accept or undo each one individually, and handles git commits automatically. For an MFE workspace where a single migration failure can ripple across the shell, multiple remotes, and shared libraries, the visual feedback prevents costly rollbacks.

## Core Concepts

### Why a Visual Migration Interface

The CLI-based `nx migrate` workflow (covered in topic 18) involves three commands, manual file inspection, and git operations. It works but has friction points:

- **No visibility into individual migrations** — `nx migrate --run-migrations` executes all migrations in `migrations.json` sequentially. If migration #7 of 15 breaks, you see an error but do not know which files were changed by migrations #1–6.
- **No easy undo** — reverting a single migration requires `git reset` and re-running from scratch. You cannot selectively reject one migration while keeping others.
- **Error context is sparse** — CLI error messages show the migration name and a stack trace. The Migrate UI links directly to the migration's source code, helping you understand what the migration tried to do and why it failed.

The Migrate UI solves these by making migration an interactive, reviewable process — closer to a code review than a batch script.

### How It Works

The Migrate UI orchestrates the same three-step process as the CLI, but with visual checkpoints:

1. **Version selection** — choose the target NX version (defaults to the next major release)
2. **Package.json review** — see a diff of dependency version changes before installing
3. **Step-by-step migration** — each migration runs individually, showing file diffs. Accept or undo per migration.
4. **Finalisation** — squash or preserve commits, set a commit message, clean up `migrations.json`

Each step pauses for developer input. Nothing is committed without explicit approval.

### Availability

The Migrate UI is available in:
- **NX Console for VS Code** — install from the VS Code marketplace (`nrwl.angular-console`)
- **NX Console for Cursor** — same extension, works in Cursor editor
- **NX Console for JetBrains** — WebStorm, IntelliJ IDEA (NX 22+)

The Migrate UI requires NX 21 or later. On older NX versions, NX Console shows the migration section but falls back to CLI commands.

## Implementation

### Starting a Migration

1. Open the NX Console sidebar in VS Code (Command Palette → `Show Nx Console`).
2. When an NX update is available, a badge appears on the NX Console icon in the Activity Bar.
3. In the sidebar, find the **Nx Migrate** section and click **Start Migration**.

The default target is the latest version of the next major release — ensuring you upgrade one major at a time. Click the pencil icon to customise:

- **Specific version**: `@nx/workspace@22.1.0`
- **CLI options**: `--to="typescript@5.7.0"` or `--from="nx@21.0.0"`

**Prerequisite**: Your git working tree must be clean. The Start Migration button is disabled if you have uncommitted changes. Stash or commit your work first.

### Reviewing Package.json Changes

After clicking Start Migration, NX Console runs `nx migrate <target>` behind the scenes. This updates `package.json` and generates `migrations.json` — but does not install packages yet.

The Migrate UI shows a diff of every version change in `package.json`:

```diff
- "@angular/core": "^20.0.0",
+ "@angular/core": "^21.0.0",
- "@nx/angular": "21.0.0",
+ "@nx/angular": "22.0.0",
- "typescript": "~5.5.0",
+ "typescript": "~5.7.0",
```

Review the changes. If a version looks wrong (e.g. a peer dependency conflict), you can cancel and adjust using the CLI's `--to` flag.

Click **Confirm** to proceed. NX Console runs `npm install` (or your configured package manager) to install the updated dependencies.

### Stepping Through Migrations

After installation, the Migrate UI opens a panel showing each migration from `migrations.json` in order. For each migration:

**Information displayed:**
- Migration name and description
- Source package (e.g. `@nx/angular 22.0.0`)
- Link to the migration's source code on GitHub
- List of files changed (if any), with clickable links to view diffs

**Actions available:**
- **Accept** — keep the changes and move to the next migration
- **Undo** — revert the changes made by this migration and continue
- **Skip** — skip this migration entirely (useful for migrations that do not apply to your workspace)

If a migration produces no file changes (e.g. it only updates internal NX metadata), it auto-completes and the UI moves to the next one.

### Handling Migration Errors

When a migration fails, the Migrate UI:

1. **Pauses execution** — no further migrations run
2. **Shows the error message** — the full error output appears in the panel
3. **Links to source code** — click through to the migration implementation to understand what it tried to do

You have three options:
- **Fix and retry** — make the necessary adjustment in your workspace, then click Retry
- **Skip** — skip this migration if it does not apply (e.g. a Jest migration when you use Vitest)
- **Abort** — cancel the entire migration process and roll back

### Finalising the Migration

When all migrations are done (or you choose to stop early), click **Finish**. The Migrate UI:

1. **Prompts for a commit message** — suggests something like `chore: migrate to NX 22`
2. **Squashes commits** (default) — all migration commits are squashed into a single commit. This keeps git history clean.
3. **Preserves commits** (optional) — uncheck the squash option to keep individual per-migration commits. Useful for large upgrades where reviewers want to see each step.
4. **Removes `migrations.json`** — the file is deleted automatically after finalisation

After finalisation, run your test suite to verify:

```bash
nx run-many -t lint,test,build --parallel=5
```

### Using Migrate UI with the CLI

The Migrate UI and CLI are interchangeable. You can:

- Start a migration with the CLI (`nx migrate latest`), then open NX Console to use the Migrate UI for stepping through `migrations.json`
- Start with the Migrate UI but finish from the CLI if you prefer (`nx migrate --run-migrations`)
- Mix approaches: use the Migrate UI for Angular/NX migrations, then use the CLI for community plugin migrations

## NX Monorepo Integration

The Migrate UI integrates with NX Console's existing features:

**Project graph awareness** — after migration, NX Console refreshes the project graph. If a migration adds or removes projects (e.g. splitting a library, renaming a project), the graph updates automatically.

**Task runner integration** — after finalisation, you can run verification tasks directly from NX Console's Run panel: lint, test, build, e2e.

**NX Cloud integration** — if NX Cloud is configured, migrations that modify `nx.json` cloud settings are highlighted in the diff view.

Files involved:

```
├── package.json              ← version diffs shown in review step
├── package-lock.json         ← regenerated during install step
├── migrations.json           ← consumed step-by-step, deleted at finalisation
├── nx.json                   ← may be modified by migrations
├── apps/*/project.json       ← executor names may change
├── libs/*/project.json       ← target configs may update
└── eslint.config.mjs         ← ESLint migrations update rules
```

Extension install:

```bash
# VS Code — install from marketplace
code --install-extension nrwl.angular-console

# Or search "Nx Console" in VS Code Extensions panel
```

Useful commands from the Command Palette:

- `Nx: Show Nx Console` — open the NX Console sidebar
- `Nx: Migrate` — jump directly to the migration section
- `Nx: Run Task` — run verification tasks after migration

## Multi-Brand Considerations

The Migrate UI's diff view makes it easy to verify that brand-related files are not modified unexpectedly during migration. Watch for:

- **Token CSS files** — if a migration touches `tokens.widebot.css`, `tokens.hulul.css`, or `tokens.aql.css` in the diff view, inspect carefully. Most NX/Angular migrations should not modify brand tokens.
- **Shell bootstrap code** — the `data-brand` attribute setup in `app.component.ts` may appear in diffs if Angular migrations restructure component initialisation. Verify that brand resolution logic (`window.location.hostname` → brand signal) is preserved.
- **Style arrays in project.json** — some migrations restructure the `styles` array. Verify that brand token imports are still present:

```json
{
  "styles": [
    "apps/shell/src/styles.scss",
    "libs/shared/ui-tokens/src/tokens.widebot.css",
    "libs/shared/ui-tokens/src/tokens.hulul.css",
    "libs/shared/ui-tokens/src/tokens.aql.css"
  ]
}
```

If the Migrate UI shows a diff removing these entries, click **Undo** on that migration and add the entries back manually.

## Common Pitfalls

**1. Starting migration with uncommitted changes**

The Migrate UI disables the Start Migration button when the git working tree is dirty. Some developers stash changes hastily, run the migration, then pop the stash — causing merge conflicts with migrated files. Commit your work properly before starting:

```bash
git add -A
git commit -m "chore: save work before NX migration"
# Then start migration in NX Console
```

**2. Accepting all migrations without reviewing diffs**

The Migrate UI makes it easy to click Accept rapidly. But some migrations make assumptions that do not apply to your workspace — for example, a migration that converts all apps to esbuild when your MFE apps need Rspack for Module Federation. Review every diff, especially for:

- Executor changes (e.g. `@nx/angular:webpack-browser` → `@angular/build:application`)
- Config file deletions (e.g. removing `webpack.config.ts` when you still need it)
- New dependencies added to `package.json`

**3. Skipping migrations without understanding their purpose**

Some migrations look optional but are prerequisites for later migrations. Skipping migration #3 might cause migration #8 to fail because it expects the changes from #3. If you skip a migration, read its description and source code to understand if downstream migrations depend on it.

**4. Not running the full test suite after migration**

The Migrate UI finalises with a clean commit, but that does not mean the workspace is healthy. Always run the full verification after migration:

```bash
nx run-many -t lint,test,build --parallel=5
nx run-many -t e2e
```

Pay particular attention to:
- Module Federation remotes loading correctly in the shell
- Brand rendering across WideBot, Hulul, and AQL
- Shared library imports resolving (especially after TypeScript config migrations)

**5. Using Migrate UI across multiple major versions in one session**

The Migrate UI defaults to the next major version for safety. If you manually set the target to skip a major version (e.g. NX 20 → NX 22), Angular migrations for NX 21 are skipped. Always migrate one major version at a time, even in the Migrate UI:

1. Start migration → target NX 21 → finalise
2. Start migration again → target NX 22 → finalise

## Advanced Patterns

### Team Migration Workflow

For large teams, coordinate migrations to avoid branch conflicts:

1. **One developer** runs the Migrate UI on the `main` branch, creating a migration PR.
2. **Other developers** review the PR diffs — the squashed commit shows all changes cleanly.
3. **After merge**, all developers pull `main` and run `npm install`. No individual migration is needed — the committed changes include all migration results.
4. **Feature branches** that were created before the migration need rebasing onto the migrated `main`. Resolve conflicts in `package.json` and `project.json` by accepting the migrated version.

### Partial Migration with Selective Acceptance

For a workspace with mixed concerns (Angular MFE apps + Node.js backend + React admin panel), some migrations apply to only a subset of projects. The Migrate UI's Accept/Undo workflow handles this naturally:

1. **Accept** Angular-related migrations that modify MFE apps and shared Angular libraries.
2. **Undo** React-related migrations that do not apply (if using `@nx/react` for an internal tool).
3. **Accept** NX core migrations that affect all projects (cache config, task pipeline updates).

The per-migration granularity means you never apply a batch of changes you cannot review.

### Comparing Migrate UI vs CLI for Different Scenarios

| Scenario | Recommended tool |
|----------|-----------------|
| First-time migration on a new workspace | Migrate UI — visual feedback helps learn the process |
| Routine minor version bump | CLI — `nx migrate latest && npm install && nx migrate --run-migrations` is faster |
| Major version upgrade with Angular | Migrate UI — Angular migrations often touch many files and need review |
| Automated CI migration check | CLI — Migrate UI requires a GUI |
| Debugging a failed migration | Migrate UI — source code links and isolated diffs help diagnose |

## Testing

Validate NX Console and Migrate UI availability:

```typescript
// tools/tests/nx-console.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

describe('NX Console and Migrate UI', () => {
  it('nx report shows current NX version', () => {
    const report = execSync('nx report 2>&1', { encoding: 'utf-8' });
    expect(report).toContain('nx :');
    expect(report).toContain('@nx/angular');
  });

  it('no pending migrations.json exists', () => {
    const { existsSync } = require('node:fs');
    const { join } = require('node:path');
    expect(
      existsSync(join(process.cwd(), 'migrations.json')),
      'migrations.json should not exist — indicates an incomplete migration'
    ).toBe(false);
  });

  it('all @nx/* packages are on the same major version', () => {
    const report = execSync('nx report 2>&1', { encoding: 'utf-8' });
    const versionRegex = /(@nx\/[\w-]+)\s+:\s+(\d+)\.\d+\.\d+/g;
    const majors = new Set<string>();
    let match: RegExpExecArray | null;

    while ((match = versionRegex.exec(report)) !== null) {
      majors.add(match[2]);
    }

    expect(
      majors.size,
      `All @nx/* packages should share a major version, found: ${[...majors].join(', ')}`
    ).toBeLessThanOrEqual(1);
  });

  it('nx migrate --help is available', () => {
    const output = execSync('nx migrate --help 2>&1', {
      encoding: 'utf-8',
    });
    expect(output).toContain('--run-migrations');
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-console.spec.ts
```

For visual verification of the Migrate UI itself, no automated test is possible — it is an IDE extension feature. Instead, include a manual QA checklist in your team's migration runbook:

1. Open NX Console sidebar → verify Nx Migrate section is visible
2. Click Start Migration → verify version selection appears
3. Confirm package.json → verify diff is readable
4. Step through first migration → verify Accept/Undo buttons work
5. Finish → verify commit is created and `migrations.json` is deleted

## Related Topics

- [18. nx migrate](./018-nx-migrate.md) — the CLI workflow that the Migrate UI wraps with a visual interface
- [23. NX Console VS Code / JetBrains plugin](./023-nx-console-vscode-jetbrains-plugin.md) — the IDE extension that hosts the Migrate UI
- [11. Built-in executors](./011-built-in-executors.md) — executor renames that appear in migration diffs
- [17. TypeScript Project References](./017-typescript-project-references.md) — migration from path aliases to project references shows as diffs in the Migrate UI
- [7. Terminal UI (TUI)](./007-terminal-ui-tui.md) — the TUI runs verification tasks after migration completes
