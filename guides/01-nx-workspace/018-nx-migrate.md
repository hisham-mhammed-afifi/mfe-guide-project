# 18. `nx migrate` — Automated Migration Between NX Versions

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/angular, Angular 21, npm | **Last verified:** Angular 21 / NX 22

## Overview

`nx migrate` automates dependency upgrades and code transformations across an NX workspace. Instead of manually updating `package.json`, reading changelogs, and rewriting deprecated patterns by hand, `nx migrate` generates a `migrations.json` file containing every code modification needed — then executes them in order. In an MFE workspace with Angular, Rspack, Vitest, Playwright, and dozens of shared libraries, this is the difference between a two-day manual upgrade and a one-hour automated one.

## Core Concepts

### Why Manual Upgrades Fail at Scale

An MFE monorepo depends on dozens of interrelated packages: `@angular/core`, `@nx/angular`, `@nx/rspack`, `vitest`, `playwright`, `eslint`, and their transitive dependencies. Each has its own release cadence, breaking changes, and migration scripts. Upgrading Angular from 20 to 21 requires simultaneous updates to `@angular/compiler`, `@angular/router`, `zone.js`, TypeScript, and NX's Angular plugin — all at compatible versions. Manual coordination across 30+ projects is error-prone and time-consuming.

### The Three-Step Workflow

`nx migrate` breaks the upgrade into three discrete steps:

**Step 1 — Generate** (`nx migrate latest`):
- Updates version numbers in `package.json` (but does NOT install packages yet)
- Generates a `migrations.json` file listing every code migration needed
- Each migration is a generator that modifies files — renaming APIs, updating configs, removing deprecated patterns

**Step 2 — Install** (`npm install`):
- Installs the updated packages from the modified `package.json`
- Creates the `node_modules` tree with the new versions

**Step 3 — Run migrations** (`nx migrate --run-migrations`):
- Executes each migration in `migrations.json` sequentially
- Modifies source code, configuration files, and workspace settings
- Each migration is idempotent — safe to run multiple times

After all three steps, review the changes, run tests, and commit.

### The `migrations.json` File

The generated file lists migrations from each plugin:

```json
{
  "migrations": [
    {
      "version": "22.0.0",
      "description": "Update angular projects to use @nx/rspack",
      "factory": "./src/migrations/update-22-0-0/update-to-rspack",
      "package": "@nx/angular",
      "name": "update-to-rspack"
    },
    {
      "version": "22.0.0",
      "description": "Remove deprecated build options",
      "factory": "./src/migrations/update-22-0-0/remove-deprecated-options",
      "package": "@nx/angular",
      "name": "remove-deprecated-options"
    }
  ]
}
```

Each entry has a `package`, a `version` (the target version that introduced this migration), a `description`, and a `factory` (the generator implementation). You can edit this file before running migrations — reordering, removing, or adding entries.

### One Major Version at a Time

NX enforces a critical constraint: **migrate one major version at a time**. Angular maintains migration scripts for a single major version. If you try to jump from NX 20 to NX 22, only the NX 22 migrations run — the NX 21 migrations are skipped, leaving your workspace in a broken state.

The correct approach:

```bash
# From NX 20 to NX 21
nx migrate 21
npm install
nx migrate --run-migrations

# Then from NX 21 to NX 22
nx migrate 22
npm install
nx migrate --run-migrations
```

### Plugin Migrations

Every NX plugin can provide migrations. When you run `nx migrate latest`, NX collects migrations from all installed plugins:

- `@nx/angular` — Angular version updates, template syntax changes, standalone migration
- `@nx/rspack` — Rspack config format changes
- `@nx/vite` — Vitest and Vite version updates
- `@nx/eslint` — ESLint config format migrations (`.eslintrc` → flat config)
- `@nx/playwright` — Playwright version updates

Community plugins also provide migrations. Check which plugins are installed with:

```bash
nx report
```

## Implementation

### Standard Upgrade to Latest

```bash
# Step 1: Generate migrations
nx migrate latest

# Step 2: Install updated packages
npm install

# Step 3: Run code migrations
nx migrate --run-migrations

# Step 4: Clean up
rm migrations.json

# Step 5: Verify
nx run-many -t lint,test,build --parallel=3
```

### Upgrading to a Specific Version

```bash
# Migrate to a specific NX version
nx migrate @nx/workspace@22.1.0

# Migrate Angular to a specific version alongside NX
nx migrate latest --to="@angular/core@21.0.0"
```

### Interactive Mode

Choose which migrations to accept or skip:

```bash
nx migrate latest --interactive
```

The interactive prompt shows each package update and lets you accept or skip it. Skipped updates can be collected later:

```bash
# Later: pick up previously skipped updates
nx migrate latest --from=nx@21.0.0 --exclude-applied-migrations
```

### Creating Git Commits Per Migration

For large upgrades, create a separate commit for each migration to make review easier:

```bash
nx migrate --run-migrations --create-commits
```

With a custom commit prefix:

```bash
nx migrate --run-migrations --create-commits \
  --commit-prefix="chore(migrate): "
```

This produces commits like:

```
chore(migrate): update-to-rspack (from @nx/angular 22.0.0)
chore(migrate): remove-deprecated-options (from @nx/angular 22.0.0)
chore(migrate): update-vitest-config (from @nx/vite 22.0.0)
```

### Overriding Package Versions

Force specific versions when the defaults conflict with your workspace:

```bash
nx migrate latest --to="jest@29.7.0,typescript@5.6.0"
```

Use this carefully — NX does not test every version combination.

### Skipping Specific Migrations

Edit `migrations.json` before running to remove migrations that do not apply:

```json
{
  "migrations": [
    {
      "version": "22.0.0",
      "description": "Convert Jest to Vitest",
      "factory": "...",
      "package": "@nx/vite",
      "name": "convert-jest-to-vitest"
    }
  ]
}
```

Remove the entry if your workspace intentionally keeps Jest for certain projects.

### Handling Failed Migrations

When a migration fails mid-run:

```bash
# Revert all changes
git reset --hard
git clean -fd

# Fix the issue, then re-run remaining migrations
# migrations.json still contains all migrations — completed ones are harmless to re-run
nx migrate --run-migrations
```

If a specific migration consistently fails, you can:
1. Remove it from `migrations.json`
2. Apply the change manually based on the migration's description
3. Continue with the remaining migrations

### Upgrading Community Plugins Separately

Community plugins are not updated by `nx migrate latest`. Update them individually:

```bash
# Check installed plugins
nx report

# Migrate a community plugin
nx migrate @jsverse/transloco@latest
npm install
nx migrate --run-migrations
```

## NX Monorepo Integration

Files involved in the migration process:

```
├── package.json              ← version numbers updated by Step 1
├── package-lock.json         ← regenerated by Step 2 (npm install)
├── migrations.json           ← generated by Step 1, consumed by Step 3, deleted after
├── nx.json                   ← may be modified by migrations (plugin config, cache settings)
├── tsconfig.base.json        ← may be modified (compiler options, paths)
├── eslint.config.mjs         ← may be modified (rule updates, plugin renames)
├── apps/
│   ├── shell/
│   │   ├── project.json      ← executor names may change
│   │   └── rspack.config.ts  ← bundler config may be updated
│   └── remote-*/
│       └── project.json
└── libs/
    └── shared/
        └── */
            └── project.json
```

Commands:

```bash
# Standard upgrade
nx migrate latest
npm install
nx migrate --run-migrations

# Check what version you're on
nx report

# Upgrade one major at a time
nx migrate 21
npm install
nx migrate --run-migrations
nx migrate 22
npm install
nx migrate --run-migrations

# Interactive selection
nx migrate latest --interactive

# Per-migration commits
nx migrate --run-migrations --create-commits

# Override specific package versions
nx migrate latest --to="typescript@5.7.0"

# Verify after migration
nx run-many -t lint,test,build --parallel=5
```

## Multi-Brand Considerations

Migration scripts are brand-agnostic — they modify code patterns, not runtime brand configuration. However, verify after migration that:

1. **Brand token CSS files** are still imported correctly. Some Angular migrations restructure `styles` arrays in `project.json`, which could drop brand token imports.
2. **`data-brand` attribute logic** in the shell still works. If migrations update the shell's bootstrap code, verify that `document.documentElement.setAttribute('data-brand', brand)` is preserved.
3. **CSS custom properties** used by WideBot (`--brand-primary: #ff5200`), Hulul (`--brand-primary: #3434ff`), and AQL (`--brand-primary: #9900ff`) are not overwritten by theme-related migrations.

Run a visual smoke test for each brand after migration:

```bash
nx serve shell
# Open in browser, switch brands via hostname, verify styling
```

## Common Pitfalls

**1. Skipping major versions during migration**

Jumping from NX 19 to NX 22 skips the NX 20 and NX 21 migrations. Angular's migration scripts only support one major version at a time — skipping versions means critical code transformations are missed:

```bash
# Wrong — skips intermediate migrations
nx migrate @nx/workspace@22.0.0  # from NX 19

# Correct — step through each major version
nx migrate @nx/workspace@20.0.0
npm install && nx migrate --run-migrations
nx migrate @nx/workspace@21.0.0
npm install && nx migrate --run-migrations
nx migrate @nx/workspace@22.0.0
npm install && nx migrate --run-migrations
```

**2. Running `npm install` before `nx migrate --run-migrations`**

Wait — this is actually required. The pitfall is the reverse: running `nx migrate --run-migrations` *before* `npm install`. The migrations need the new package versions installed to execute correctly. If you run migrations with old packages, generators fail because the migration code expects new APIs:

```bash
# Wrong order
nx migrate latest
nx migrate --run-migrations  # fails — old packages still installed
npm install

# Correct order
nx migrate latest
npm install
nx migrate --run-migrations
```

**3. Deleting `migrations.json` before running migrations**

`migrations.json` is a regular file that `nx migrate latest` creates. Some developers `.gitignore` it or delete it thinking it is a temporary artifact. If you delete it before running `nx migrate --run-migrations`, no code migrations execute and your source code is left in an incompatible state with the updated packages:

```bash
nx migrate latest
npm install
rm migrations.json  # Wrong — migrations not run yet!
```

Keep `migrations.json` until after running migrations and verifying the workspace builds successfully. Then delete it and commit.

**4. Not committing between migration steps**

If a migration fails partway through, reverting with `git reset --hard` loses all successful migrations from earlier in the sequence. Commit after each major step:

```bash
nx migrate latest
git add package.json migrations.json
git commit -m "chore: update package versions for NX 22"

npm install
git add package-lock.json
git commit -m "chore: install NX 22 dependencies"

nx migrate --run-migrations --create-commits
# Each migration gets its own commit
```

**5. Manually editing `package.json` versions instead of using `nx migrate`**

Manually changing `@nx/angular` from `21.0.0` to `22.0.0` in `package.json` updates the package but skips the code migrations. Your workspace has NX 22 packages but NX 21 configuration patterns — executors may be renamed, config formats changed, and deprecated APIs removed:

```bash
# Wrong — no migrations generated
# Manually edit package.json, then npm install

# Correct — generates and runs migrations
nx migrate @nx/workspace@22.0.0
npm install
nx migrate --run-migrations
```

## Advanced Patterns

### Automated Migration in CI

Create a scheduled workflow that checks for available updates and opens a PR:

```yaml
# .github/workflows/nx-migrate.yml
name: NX Migrate Check

on:
  schedule:
    - cron: '0 9 * * 1'  # Every Monday at 9am
  workflow_dispatch:

jobs:
  migrate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci

      - name: Check for updates
        id: migrate
        run: |
          npx nx migrate latest --dry-run 2>&1 | tee migrate-output.txt
          if grep -q "migrations.json" migrate-output.txt; then
            echo "has_updates=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_updates=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Create migration PR
        if: steps.migrate.outputs.has_updates == 'true'
        run: |
          npx nx migrate latest
          npm install
          npx nx migrate --run-migrations --create-commits
          rm migrations.json
          git checkout -b chore/nx-migrate-$(date +%Y%m%d)
          git add -A
          git commit -m "chore: clean up after NX migration"
          git push origin HEAD
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### Migration Dry Run for Impact Assessment

Before committing to a migration, preview what changes will be made:

```bash
# See which packages would be updated
nx migrate latest --dry-run

# See the migrations that would be generated
nx migrate latest
cat migrations.json | jq '.migrations[] | "\(.package): \(.description)"'
# Then revert if you're not ready
git checkout -- package.json
rm migrations.json
```

### Writing Custom Migrations for Your Plugin

When your workspace plugin changes conventions (e.g. renaming a target, restructuring a config), write a migration so the change propagates automatically:

```bash
nx g @nx/plugin:migration tools/workspace-plugin/src/migrations/update-deploy-config \
  --version=2.0.0
```

```typescript
// tools/workspace-plugin/src/migrations/update-deploy-config/update-deploy-config.ts
import {
  Tree,
  getProjects,
  updateProjectConfiguration,
  formatFiles,
} from '@nx/devkit';

export default async function updateDeployConfig(tree: Tree): Promise<void> {
  const projects = getProjects(tree);

  for (const [name, config] of projects) {
    const deployTarget = config.targets?.['deploy'];
    if (deployTarget?.executor === '@mfe/workspace-plugin:deploy-remote') {
      // Rename option from 'bucket' to 'cdnBucket'
      if (deployTarget.options?.['bucket']) {
        deployTarget.options['cdnBucket'] = deployTarget.options['bucket'];
        delete deployTarget.options['bucket'];
        updateProjectConfiguration(tree, name, config);
      }
    }
  }

  await formatFiles(tree);
}
```

Register in the plugin's `migrations.json`:

```json
{
  "generators": {
    "update-deploy-config": {
      "version": "2.0.0",
      "description": "Rename deploy executor 'bucket' option to 'cdnBucket'",
      "implementation": "./src/migrations/update-deploy-config/update-deploy-config"
    }
  }
}
```

Reference the migrations file in `package.json`:

```json
{
  "name": "@mfe/workspace-plugin",
  "nx-migrations": "./migrations.json"
}
```

## Testing

Validate that migrations have been applied correctly:

```typescript
// tools/tests/migration-health.spec.ts
import { execSync } from 'node:child_process';
import { existsSync, readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('Migration Health', () => {
  it('no pending migrations.json in the workspace root', () => {
    expect(
      existsSync(join(process.cwd(), 'migrations.json')),
      'migrations.json should be deleted after running migrations'
    ).toBe(false);
  });

  it('NX and @nx/* packages are on the same version', () => {
    const report = execSync('nx report 2>&1', { encoding: 'utf-8' });
    const versionRegex = /(@nx\/\w+)\s+:\s+([\d.]+)/g;
    const versions = new Set<string>();
    let match: RegExpExecArray | null;

    while ((match = versionRegex.exec(report)) !== null) {
      versions.add(match[2]);
    }

    expect(
      versions.size,
      `All @nx/* packages should be on the same version, found: ${[...versions].join(', ')}`
    ).toBeLessThanOrEqual(1);
  });

  it('workspace builds successfully after migration', () => {
    const output = execSync(
      'nx run-many -t build --projects=shell --parallel=1 --no-tui 2>&1',
      { encoding: 'utf-8', timeout: 120_000 }
    );
    expect(output).not.toContain('error');
  });

  it('no deprecated executor references remain', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const deprecatedExecutors = [
      '@nrwl/',  // old NX scope
      '@angular-devkit/build-angular:browser',  // replaced by @angular/build:application
    ];

    for (const project of projects) {
      const config = JSON.parse(
        execSync(`nx show project ${project} --json`, { encoding: 'utf-8' })
      ) as { targets?: Record<string, { executor?: string }> };

      for (const [targetName, target] of Object.entries(config.targets ?? {})) {
        for (const deprecated of deprecatedExecutors) {
          expect(
            target.executor?.includes(deprecated),
            `${project}:${targetName} uses deprecated executor ${target.executor}`
          ).toBeFalsy();
        }
      }
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/migration-health.spec.ts
```

## Related Topics

- [19. Migrate UI in NX Console](./019-migrate-ui-in-nx-console.md) — visual interface for reviewing and approving migrations
- [11. Built-in executors](./011-built-in-executors.md) — executor names that change between NX versions and are updated by migrations
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — writing custom migration generators for your workspace plugin
- [17. TypeScript Project References](./017-typescript-project-references.md) — migration from path aliases to project references is handled via `nx migrate`
- 322. CI pipeline with `nx affected` — run the full test suite after migrations to verify workspace health
