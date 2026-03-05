# 22. `nx sync` — Keeping Generated Configs in Sync (tsconfig, ESLint)

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/js, @nx/eslint, TypeScript, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

`nx sync` runs sync generators that update configuration files — TypeScript project references, ESLint configs, CI scripts — based on the project graph. When you add a new library or change a dependency, `nx sync` ensures that `tsconfig.json` references, workspace configs, and related files stay consistent without manual editing. In an MFE workspace where dozens of projects form a complex dependency graph, sync generators eliminate the drift between the actual project graph and the configuration files that tools rely on.

## Core Concepts

### The Sync Problem

External tools (TypeScript, ESLint, bundlers) maintain their own configuration files that encode dependency relationships. TypeScript uses `references` arrays in `tsconfig.json`. ESLint needs `parserOptions.project` to point at the right tsconfig. These files must mirror the project graph — but the project graph changes whenever a developer adds an import, creates a library, or removes a dependency. Without sync generators, developers must manually update these files every time the graph changes. In practice, they forget, and the files drift.

### What Sync Generators Do

A sync generator reads the project graph and updates configuration files to match. The canonical example is the TypeScript sync generator (`@nx/js:typescript-sync`), which:

1. Reads the project graph to determine which projects depend on which
2. Updates each project's `tsconfig.json` to include the correct `references` entries
3. Updates the root `tsconfig.json` solution file to list all projects

If the files are already correct, the generator does nothing. If they are out of date, it writes the changes and reports which files were modified.

### Two Types of Sync Generators

**Task sync generators** — attached to specific targets (e.g. `build`, `lint`). They run automatically before the task executes. If the workspace is out of sync, NX either prompts the developer to apply changes (local) or fails the task (CI).

**Global sync generators** — not attached to any task. They run only when `nx sync` or `nx sync:check` is invoked explicitly. Use these for workspace-wide files like CI scripts, licence headers, or formatting configs.

### Behaviour by Environment

| Environment | Mode | Outcome if out of sync |
|-------------|------|------------------------|
| Developer machine | Dry-run, then prompt | Developer sees proposed changes and can accept or skip |
| CI | Dry-run, then fail | Pipeline fails immediately with a clear message |

This prevents out-of-sync configs from being committed. Developers are nudged to fix the issue locally; CI enforces it.

### Auto-Sync Before Tasks

NX 22 runs task sync generators automatically before executing the task. When you run `nx build shell`, NX:

1. Runs all sync generators registered on the `build` target
2. If changes are needed, prompts: "The following files are out of sync. Apply changes? [Y/n]"
3. If accepted, writes changes and proceeds with the task
4. If declined or in CI, fails with the out-of-sync message

This auto-sync can be configured or disabled:

```json
{
  "sync": {
    "applyChanges": true
  }
}
```

When `applyChanges` is `true`, NX applies changes without prompting.

## Implementation

### Built-In Sync Generators

NX provides these sync generators out of the box:

**`@nx/js:typescript-sync`** — updates TypeScript project references:

```bash
# Runs automatically before build/serve/typecheck
# Or manually:
nx sync
```

This generator:
- Updates `references` arrays in every project's `tsconfig.json`
- Updates the root `tsconfig.json` solution file
- Removes stale references to deleted projects
- Adds references for new dependencies

**`@nx/workspace:sync`** — syncs workspace-level configs that NX manages.

### Configuring in nx.json

Register sync generators and control behaviour:

```json
{
  "sync": {
    "applyChanges": false,
    "globalGenerators": [
      "@mfe/workspace-plugin:sync-ci-config"
    ],
    "disabledTaskSyncGenerators": []
  }
}
```

- **`applyChanges`** — `true` to auto-apply without prompting, `false` (default) to prompt
- **`globalGenerators`** — array of global sync generators to run on `nx sync`
- **`disabledTaskSyncGenerators`** — array of task sync generators to skip (e.g. `["@nx/js:typescript-sync"]` if you manage references manually)

### Running nx sync Manually

```bash
# Apply all sync generator changes
nx sync

# Check if workspace is in sync (no modifications)
nx sync:check

# Skip sync when running a task
nx build shell --skip-sync
```

### Viewing Sync Generators for a Project

```bash
# Show which sync generators are registered for a project's targets
nx show project shell
```

The output includes `syncGenerators` arrays on targets that have them.

### Adding to CI

Run `nx sync:check` at the start of CI to fail fast:

```yaml
# .github/workflows/ci.yml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0

  - uses: actions/setup-node@v4
    with:
      node-version: 22
      cache: npm

  - run: npm ci

  - name: Check configs are in sync
    run: nx sync:check

  - name: Lint, test, build affected
    run: nx affected -t lint,test,build --parallel=3
```

If a developer added a new library but forgot to run `nx sync`, the CI check fails immediately with a descriptive message like "TypeScript project references are out of sync. Run `nx sync` to fix."

### Creating a Custom Global Sync Generator

Create a sync generator that ensures every MFE app has a `deploy.json` configuration file:

```bash
nx g @nx/plugin:generator tools/workspace-plugin/src/generators/sync-deploy-config
```

```typescript
// tools/workspace-plugin/src/generators/sync-deploy-config/generator.ts
import {
  Tree,
  createProjectGraphAsync,
  joinPathFragments,
  readJson,
  writeJson,
} from '@nx/devkit';

interface SyncGeneratorResult {
  outOfSyncMessage?: string;
}

interface DeployConfig {
  bucket: string;
  prefix: string;
}

export async function syncDeployConfigGenerator(
  tree: Tree
): Promise<SyncGeneratorResult> {
  const projectGraph = await createProjectGraphAsync();
  const outOfSync: string[] = [];

  for (const [name, node] of Object.entries(projectGraph.nodes)) {
    // Only MFE remotes need deploy configs
    if (!name.startsWith('remote-')) continue;

    const deployConfigPath = joinPathFragments(
      node.data.root,
      'deploy.json'
    );

    const expectedConfig: DeployConfig = {
      bucket: 'mfe-platform-cdn',
      prefix: `remotes/${name}/`,
    };

    if (!tree.exists(deployConfigPath)) {
      writeJson(tree, deployConfigPath, expectedConfig);
      outOfSync.push(name);
    } else {
      const existing = readJson<DeployConfig>(tree, deployConfigPath);
      if (existing.prefix !== expectedConfig.prefix) {
        writeJson(tree, deployConfigPath, {
          ...existing,
          prefix: expectedConfig.prefix,
        });
        outOfSync.push(name);
      }
    }
  }

  if (outOfSync.length > 0) {
    return {
      outOfSyncMessage: `Deploy configs out of sync for: ${outOfSync.join(', ')}. Run 'nx sync' to fix.`,
    };
  }

  return {};
}

export default syncDeployConfigGenerator;
```

Register as a global sync generator in `nx.json`:

```json
{
  "sync": {
    "globalGenerators": [
      "@mfe/workspace-plugin:sync-deploy-config"
    ]
  }
}
```

### Creating a Custom Task Sync Generator

Create a sync generator that runs before `build` to ensure brand token imports are present:

```typescript
// tools/workspace-plugin/src/generators/sync-brand-tokens/generator.ts
import {
  Tree,
  createProjectGraphAsync,
  joinPathFragments,
} from '@nx/devkit';

interface SyncGeneratorResult {
  outOfSyncMessage?: string;
}

const REQUIRED_BRANDS = ['widebot', 'hulul', 'aql'];

export async function syncBrandTokensGenerator(
  tree: Tree
): Promise<SyncGeneratorResult> {
  const projectGraph = await createProjectGraphAsync();
  const missingImports: string[] = [];

  for (const [name, node] of Object.entries(projectGraph.nodes)) {
    if (name !== 'shell' && !name.startsWith('remote-')) continue;

    const stylesPath = joinPathFragments(
      node.data.root,
      'src',
      'styles.scss'
    );

    if (!tree.exists(stylesPath)) continue;

    const content = tree.read(stylesPath, 'utf-8') ?? '';
    const missingBrands = REQUIRED_BRANDS.filter(
      (brand) => !content.includes(`tokens.${brand}`)
    );

    if (missingBrands.length > 0) {
      missingImports.push(`${name} (missing: ${missingBrands.join(', ')})`);
    }
  }

  if (missingImports.length > 0) {
    return {
      outOfSyncMessage: `Brand token imports missing in: ${missingImports.join('; ')}`,
    };
  }

  return {};
}

export default syncBrandTokensGenerator;
```

Register on the `build` target in `targetDefaults`:

```json
{
  "targetDefaults": {
    "build": {
      "syncGenerators": [
        "@mfe/workspace-plugin:sync-brand-tokens"
      ]
    }
  }
}
```

Now every `nx build` checks that brand tokens are imported before building.

## NX Monorepo Integration

Files managed by sync generators:

```
├── tsconfig.json                   ← root solution file, updated by @nx/js:typescript-sync
├── nx.json                         ← sync configuration
├── apps/
│   ├── shell/
│   │   ├── tsconfig.json           ← references updated by typescript-sync
│   │   └── deploy.json             ← updated by custom sync-deploy-config
│   └── remote-analytics/
│       ├── tsconfig.json           ← references updated
│       └── deploy.json             ← updated by custom sync
└── libs/
    └── shared/
        └── types/
            └── tsconfig.json       ← references updated
```

Commands:

```bash
# Sync all configs
nx sync

# Check if in sync (CI)
nx sync:check

# Skip sync for a specific task
nx build shell --skip-sync

# Disable a specific sync generator
# In nx.json: sync.disabledTaskSyncGenerators: ["@nx/js:typescript-sync"]
```

## Multi-Brand Considerations

The custom `sync-brand-tokens` generator (shown above) ensures every MFE app imports all three brand token files. This prevents a common issue where a developer creates a new remote, forgets to import Hulul or AQL tokens, and the app renders with missing CSS custom properties for those brands.

The sync generator checks for imports of:
- `tokens.widebot` — WideBot brand (`#ff5200`, `0.625rem` radius)
- `tokens.hulul` — Hulul brand (`#3434ff`, `0.75rem` radius)
- `tokens.aql` — AQL brand (`#9900ff`, `0.875rem` radius)

If any are missing, `nx build` reports the issue before compilation starts — catching the problem in seconds rather than after a deployment.

## Common Pitfalls

**1. Setting `applyChanges: true` without understanding the implications**

When `applyChanges` is `true`, NX modifies files silently before running tasks. If a developer is not expecting file changes, they may be confused when `git status` shows modifications they did not make. In teams where developers prefer explicit control, keep the default (`false`) and rely on prompts:

```json
{
  "sync": {
    "applyChanges": false
  }
}
```

Developers will be prompted and can choose to apply or skip.

**2. Not running `nx sync:check` in CI**

Without `nx sync:check` in CI, out-of-sync configs slip through. The build may still succeed (TypeScript resolves imports through other means), but the workspace configuration does not match the actual dependency graph. Add the check as the first CI step:

```yaml
- name: Check configs in sync
  run: nx sync:check
```

**3. Writing non-idempotent sync generators**

A sync generator that appends to a file on every run creates an infinite loop — each run detects "changes" because the file was modified, triggering another sync. Sync generators must be idempotent:

```typescript
// Wrong — appends every time
tree.write(path, existingContent + '\nnew line');

// Correct — only write if content differs
const expected = generateExpectedContent();
const current = tree.read(path, 'utf-8');
if (current !== expected) {
  tree.write(path, expected);
}
```

**4. Disabling typescript-sync and managing references manually**

Some teams disable `@nx/js:typescript-sync` because it "adds unwanted references." But manual reference management inevitably drifts. Instead of disabling, use the `--skip-sync` flag for specific runs, or configure the sync generator's include/exclude patterns to scope it correctly.

**5. Sync generators that import heavy dependencies**

Sync generators run before every task. If a generator imports `webpack`, `@angular/compiler`, or other large packages, it adds seconds of startup time to every `nx build` and `nx serve` invocation. Keep sync generators lightweight — read files, compare strings, write JSON:

```typescript
// Wrong — imports heavy package
import { webpack } from 'webpack';

// Correct — uses only @nx/devkit and node:fs
import { Tree, readJson, writeJson } from '@nx/devkit';
```

## Advanced Patterns

### Layered Sync Strategy

Organise sync generators by scope:

1. **Infrastructure sync** (global) — CI configs, licence files, root-level settings
2. **TypeScript sync** (task) — project references, solution file (`@nx/js:typescript-sync`)
3. **Domain sync** (task) — MFE-specific configs like deploy targets, brand tokens

```json
{
  "sync": {
    "globalGenerators": [
      "@mfe/workspace-plugin:sync-ci-config",
      "@mfe/workspace-plugin:sync-deploy-config"
    ]
  },
  "targetDefaults": {
    "build": {
      "syncGenerators": [
        "@nx/js:typescript-sync",
        "@mfe/workspace-plugin:sync-brand-tokens"
      ]
    }
  }
}
```

### Pre-Commit Hook Integration

Run `nx sync` in a pre-commit hook to catch issues before they reach CI:

```bash
# .husky/pre-commit
npx nx sync:check || {
  echo "Workspace out of sync. Running nx sync..."
  npx nx sync
  git add -A
}
```

This automatically fixes sync issues and stages the changes for the commit.

### Monitoring Sync Health Over Time

Track how often CI fails due to out-of-sync configs. If the failure rate is high, it means developers are not running `nx sync` locally. Solutions:

1. Set `applyChanges: true` so sync happens automatically
2. Add a pre-commit hook (above)
3. Configure NX Console to show sync status in the sidebar

## Testing

Validate sync generators work correctly:

```typescript
// tools/tests/nx-sync.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

describe('NX Sync', () => {
  it('workspace is in sync', () => {
    const output = execSync('nx sync:check 2>&1', {
      encoding: 'utf-8',
      env: { ...process.env, NX_DAEMON: 'false' },
    });
    // sync:check exits with 0 if in sync, non-zero if not
    expect(output).not.toContain('out of sync');
  });

  it('typescript-sync is not disabled', () => {
    const nxJson = JSON.parse(
      require('node:fs').readFileSync('nx.json', 'utf-8')
    );
    const disabled = nxJson.sync?.disabledTaskSyncGenerators ?? [];
    expect(disabled).not.toContain('@nx/js:typescript-sync');
  });

  it('nx sync produces no changes on a clean workspace', () => {
    // Run sync
    execSync('nx sync 2>&1', {
      encoding: 'utf-8',
      env: { ...process.env, NX_DAEMON: 'false' },
    });

    // Check git status — no modifications expected
    const status = execSync('git status --porcelain', {
      encoding: 'utf-8',
    }).trim();

    expect(
      status,
      'nx sync should not produce changes on an already-synced workspace'
    ).toBe('');
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-sync.spec.ts
```

## Related Topics

- [17. TypeScript Project References](./017-typescript-project-references.md) — the `references` arrays that `@nx/js:typescript-sync` manages
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — creating the plugin that hosts custom sync generators
- [14. Crystal plugin system](./014-crystal-plugin-system.md) — plugins that infer targets can also register sync generators on those targets
- [4. Task pipelines](./004-task-pipelines.md) — sync generators run before task execution, integrating with the pipeline
- [15. Module boundary rules](./015-module-boundary-rules.md) — ESLint configs managed by sync generators enforce boundary rules
