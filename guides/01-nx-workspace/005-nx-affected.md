# 5. `nx affected` — Running Only Impacted Tasks on a Code Change

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, GitHub Actions, NX Cloud | **Last verified:** Angular 21 / NX 22

## Overview

`nx affected` determines the minimum set of projects impacted by a code change and runs tasks only on those projects. In an MFE workspace with a shell, multiple remotes, and dozens of libraries, this command is the difference between a CI pipeline that builds and tests everything on every PR (30+ minutes) and one that touches only what changed (2–5 minutes). It works by combining Git diff analysis with the project graph to trace which projects are directly or transitively affected by modified files.

## Core Concepts

The `nx affected` command operates through a six-step algorithm:

**Step 1 — Touched file detection.** NX compares the current branch (head) against a base reference (typically `origin/main`) using Git. It collects every file that was added, modified, or deleted. Uncommitted and untracked files are included by default during local development.

**Step 2 — Path-based project mapping.** Each touched file is mapped to the project whose `root` directory contains it. A change to `libs/shared/types/src/lib/bot.interface.ts` maps to the `shared-types` project because that file lives inside `libs/shared/types/`.

**Step 3 — Task input analysis.** NX checks whether the changed files match any `inputs` patterns declared on the target being run. If a project's `build` target uses the `production` named input (which excludes `*.spec.ts` files), changing a spec file does not mark the project as affected for the `build` task — but it does for the `test` task (which uses the `default` named input).

**Step 4 — Plugin pattern matching.** NX plugins can declare additional file patterns that affect projects. For example, the ESLint plugin recognises that a change to the root `eslint.config.mjs` affects every project that has a `lint` target.

**Step 5 — Dependency update analysis.** When the package manager lock file changes, NX determines which npm packages were actually modified. With `projectsAffectedByDependencyUpdates: "auto"`, only projects that import the changed package are marked affected. Without this setting, all projects are affected.

**Step 6 — Recursive graph traversal.** NX takes the set of directly affected projects and walks forward through the project graph, adding every project that depends on an affected project — recursively, until no new dependants are found. If `shared-types` is affected, and `conversations-feature-chat` depends on `shared-types`, and `remote-conversations` depends on `conversations-feature-chat`, all three are marked affected.

The result is a **minimal, precise set** of projects. NX then creates a task graph for the requested targets on those projects and executes them with full parallelisation and caching.

### Base and Head

The affected calculation needs two Git references:

- **Base** — the commit to compare against. Defaults to the `defaultBase` configured in `nx.json` (typically `main`).
- **Head** — the current state. Defaults to the working directory (uncommitted changes included).

In CI, you override these to match your pipeline's context. The ideal base is not `origin/main` but "the last commit on main where CI passed successfully" — this ensures that if someone merged a broken commit, the next PR still builds the affected projects.

### `.nxignore`

Files matching patterns in `.nxignore` (same syntax as `.gitignore`) are excluded from the affected calculation. This is useful for documentation, design assets, or generated files that should never trigger builds.

### Relationship to Caching

`nx affected` and caching are complementary but independent. `affected` reduces the set of projects; caching reduces the set of tasks within those projects. Running `nx affected -t build` first narrows to affected projects, then checks the cache for each project's build task. A project can be affected (code changed) but still cached (the specific input hash was seen before, e.g. after a rebase).

## Implementation

### Basic Commands

```bash
# Run build on all affected projects
nx affected -t build

# Run multiple targets
nx affected -t build,test,lint

# Visualise affected projects in the browser
nx graph --affected

# List affected project names (for scripting)
nx show projects --affected

# Dry run — show what would execute without running
nx affected -t build --dry-run

# Override base and head
nx affected -t test --base=origin/main --head=HEAD

# Show affected projects as JSON
nx show projects --affected --json
```

### Configuring `defaultBase` in `nx.json`

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "defaultBase": "main"
}
```

Change this to `develop` or `master` if your repository uses a different trunk branch.

### Smart Dependency Update Handling

By default, any change to `package-lock.json` marks all projects affected. Enable smart detection to narrow this:

```json
{
  "pluginsConfig": {
    "@nx/js": {
      "projectsAffectedByDependencyUpdates": "auto"
    }
  }
}
```

With `"auto"`, NX parses the lock file diff to identify which packages changed, then marks only projects that import those packages. This prevents a `prettier` upgrade from rebuilding every remote.

### `.nxignore` Configuration

```gitignore
# .nxignore — files that should never trigger affected
docs/
*.md
!CHANGELOG.md
design-assets/
*.sketch
*.fig
```

Changes to files matching these patterns are invisible to `nx affected`.

### GitHub Actions CI Pipeline

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  affected:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # CRITICAL: full history for accurate affected

      - uses: nrwl/nx-set-shas@v4
        # Sets NX_BASE and NX_HEAD environment variables
        # NX_BASE = last successful commit on main
        # NX_HEAD = current commit

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci

      - name: Lint affected
        run: nx affected -t lint --parallel=3

      - name: Test affected
        run: nx affected -t test --parallel=3

      - name: Build affected
        run: nx affected -t build --parallel=3

      - name: E2E affected
        run: nx affected -t e2e
```

Key points:

- `fetch-depth: 0` clones the full Git history. Without it, `nx affected` cannot compute diffs and falls back to running everything.
- `nrwl/nx-set-shas@v4` sets `NX_BASE` to the last successful CI commit on the base branch, not just `origin/main`. This is more precise — if a merge broke main, the next PR still tests everything that changed since the last green build.
- Lint and test run with `--parallel=3` to utilise CI runner cores. Build also parallelises but may need more memory per task.

### Azure DevOps Pipeline

```yaml
# azure-pipelines.yml
trigger:
  branches:
    include: [main]
pr:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self
    fetchDepth: 0

  - task: NodeTool@0
    inputs:
      versionSpec: 22.x

  - script: npm ci
    displayName: Install dependencies

  - script: |
      NX_BASE=$(git merge-base origin/main HEAD)
      echo "##vso[task.setvariable variable=NX_BASE]$NX_BASE"
    displayName: Compute NX_BASE

  - script: nx affected -t lint,test,build --base=$(NX_BASE)
    displayName: Run affected tasks
```

### Per-Remote Deployment with Affected

In an MFE platform, each remote deploys independently. Use `nx show projects --affected` to determine which remotes need deployment:

```bash
#!/usr/bin/env bash
# scripts/deploy-affected.sh

AFFECTED=$(nx show projects --affected --type=app --json)

for project in $(echo "$AFFECTED" | jq -r '.[]'); do
  if [[ "$project" == remote-* ]]; then
    echo "Deploying $project..."
    nx run "$project":build --configuration=production
    # Push dist to CDN
    aws s3 sync "dist/apps/$project" "s3://mfe-cdn/$project/" --delete
  fi
done
```

## NX Monorepo Integration

In the MFE workspace, the affected command interacts with every structural layer:

**Project graph** — NX walks the graph to find transitive dependants. Changing `libs/shared/types/` affects the shell and every remote because they all depend on `shared-types`.

**Task pipelines** — `nx affected -t build` respects `dependsOn` rules. If `shared-types` is affected and `shell:build` depends on `^build`, NX builds `shared-types` first.

**Named inputs** — The `production` named input excludes spec files, so changing a test in `shared-types` marks it affected for `test` but not for `build`.

**Caching** — Even within the affected set, tasks with matching cache hashes are skipped. After a rebase that does not change code, all affected tasks hit cache.

Useful commands for the MFE workflow:

```bash
# Which remotes are affected by my changes?
nx show projects --affected --type=app | grep remote-

# Visualise the affected subgraph
nx graph --affected

# Run architecture fitness functions on affected projects only
nx affected -t architecture

# Build only affected, then deploy
nx affected -t build --configuration=production
```

File paths relevant to affected configuration:

- `nx.json` — `defaultBase`, `namedInputs`, `targetDefaults` with `inputs`
- `.nxignore` — file exclusion patterns
- `.github/workflows/ci.yml` — CI pipeline using `nx affected`

## Multi-Brand Considerations

Brand token files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`) all live in `libs/shared/ui-tokens/src/lib/`. A change to any single brand's token file marks `shared-ui-tokens` as affected. Because the shell and all remotes depend on `shared-ui-tokens` (directly or transitively), every project in the workspace becomes affected.

This is architecturally correct but operationally expensive. To reduce the blast radius of brand-specific token changes:

1. **Split token libraries by brand** — `libs/shared/ui-tokens-widebot/`, `libs/shared/ui-tokens-hulul/`, `libs/shared/ui-tokens-aql/`, with a shared `libs/shared/ui-tokens-core/` for primitive tokens. Remotes depend on `ui-tokens-core` only. The shell depends on all four.

2. **Use `.nxignore` for design-only token changes** — if token JSON source files (pre-compilation) live in a `design-tokens/` directory that is not directly consumed at build time, add it to `.nxignore`. Only the compiled CSS outputs should be tracked as inputs.

3. **Narrow inputs on the build target** — if token files are loaded at runtime (not compiled into the bundle), exclude them from the `production` named input:

```json
{
  "namedInputs": {
    "production": [
      "default",
      "!{projectRoot}/**/*.spec.ts",
      "!{projectRoot}/**/*.stories.ts"
    ]
  }
}
```

This only applies if tokens are truly runtime-loaded. If they are bundled (the default), they must remain in the build inputs.

## Common Pitfalls

**1. Shallow Git clone in CI causes all projects to be affected**

GitHub Actions `actions/checkout` defaults to `fetch-depth: 1`, cloning only the latest commit. NX cannot compute a diff between the PR branch and the base branch, so it falls back to marking all projects affected. Always use `fetch-depth: 0`:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

**2. Lock file changes rebuild the entire workspace**

Without `projectsAffectedByDependencyUpdates: "auto"`, any change to `package-lock.json` or `pnpm-lock.yaml` affects every project. A PR that upgrades `prettier` triggers a full rebuild. Enable smart detection:

```json
{
  "pluginsConfig": {
    "@nx/js": {
      "projectsAffectedByDependencyUpdates": "auto"
    }
  }
}
```

**3. Using `nx affected -t build` without `--base` in CI**

Without explicit `--base`, NX uses the `defaultBase` from `nx.json` (e.g. `main`). In a CI pipeline triggered by a push to `main`, the base and head are the same commit — so nothing is affected and nothing builds. Use `nrwl/nx-set-shas` or compute the base manually:

```bash
# For push-to-main pipelines
nx affected -t build --base=HEAD~1 --head=HEAD
```

**4. Deleting a library marks all projects affected**

When NX detects that a project existed in the base commit but no longer exists in the head commit, it conservatively marks all projects as affected. This is by design — NX cannot determine which projects might have depended on the deleted library. Plan library removals in dedicated PRs where a full CI run is acceptable.

**5. `tsconfig.base.json` changes affect all projects via `sharedGlobals`**

The standard `namedInputs` configuration includes `tsconfig.base.json` in `sharedGlobals`, which feeds into `default`, which feeds into `production`. Any change to `tsconfig.base.json` — even adding a comment — invalidates every cache in the workspace. This is usually correct (compiler options affect all builds), but be aware of it when adding path aliases. Use `nx sync` to batch path alias changes with the code change that requires them, so CI runs once, not twice.

## Advanced Patterns

### Affected-Based Deployment Matrix

For MFE platforms where each remote deploys to its own CDN path, generate a dynamic GitHub Actions matrix from the affected set:

```yaml
# .github/workflows/deploy.yml
name: Deploy Affected Remotes
on:
  push:
    branches: [main]

jobs:
  determine-affected:
    runs-on: ubuntu-latest
    outputs:
      remotes: ${{ steps.affected.outputs.remotes }}
      has_remotes: ${{ steps.affected.outputs.has_remotes }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: nrwl/nx-set-shas@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci

      - name: Get affected remotes
        id: affected
        run: |
          AFFECTED=$(nx show projects --affected --type=app --json)
          REMOTES=$(echo "$AFFECTED" | jq '[.[] | select(startswith("remote-"))]')
          echo "remotes=$REMOTES" >> "$GITHUB_OUTPUT"
          HAS_REMOTES=$(echo "$REMOTES" | jq 'length > 0')
          echo "has_remotes=$HAS_REMOTES" >> "$GITHUB_OUTPUT"

  deploy:
    needs: determine-affected
    if: needs.determine-affected.outputs.has_remotes == 'true'
    runs-on: ubuntu-latest
    strategy:
      matrix:
        remote: ${{ fromJson(needs.determine-affected.outputs.remotes) }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - run: npm ci

      - name: Build remote
        run: nx build ${{ matrix.remote }} --configuration=production

      - name: Deploy to CDN
        run: |
          aws s3 sync dist/apps/${{ matrix.remote }} \
            s3://mfe-cdn/${{ matrix.remote }}/ --delete
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CF_DIST_ID }} \
            --paths "/${{ matrix.remote }}/*"
```

This creates one parallel deployment job per affected remote. If only `remote-conversations` changed, only that remote builds and deploys. The shell deploys separately when it is affected.

### Selective Affected with Custom File Patterns

For non-Git workflows or when you need to test the affected set for specific files without committing:

```bash
# Simulate affected for specific files
nx affected -t test --files=libs/shared/types/src/lib/bot.interface.ts

# Useful for pre-commit hooks — run tests only for staged files
STAGED=$(git diff --cached --name-only)
nx affected -t test --files="$STAGED"
```

### Reducing Affected Blast Radius with Architectural Boundaries

The broadest affected sets happen when a change hits a widely-imported library. Track which libraries have the highest dependant count and consider splitting them:

```typescript
// tools/scripts/affected-blast-radius.ts
import { createProjectGraphAsync } from '@nx/devkit';

async function blastRadius(): Promise<void> {
  const graph = await createProjectGraphAsync();
  const counts: Array<{ name: string; dependants: number }> = [];

  for (const name of Object.keys(graph.nodes)) {
    const dependants = Object.entries(graph.dependencies)
      .filter(([_, deps]) => deps.some(d => d.target === name))
      .length;
    counts.push({ name, dependants });
  }

  counts.sort((a, b) => b.dependants - a.dependants);
  console.log('Top 10 highest-impact libraries:');
  counts.slice(0, 10).forEach(({ name, dependants }) => {
    console.log(`  ${name}: ${dependants} dependants`);
  });
}

blastRadius();
```

If `shared-types` has 30 dependants, any change to it triggers 30 affected projects. Splitting it into `shared-types-auth`, `shared-types-messaging`, `shared-types-analytics` reduces each split library's dependant count, and a change in auth types no longer rebuilds the analytics remote.

## Testing

Validate that the affected command works correctly for your workspace by writing integration tests that simulate file changes:

```typescript
// tools/tests/affected-accuracy.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

function getAffectedProjects(files: string): string[] {
  const output = execSync(
    `nx show projects --affected --files=${files} --json`,
    { encoding: 'utf-8' }
  );
  return JSON.parse(output);
}

describe('Affected Accuracy', () => {
  it('changing shared-types affects shell and all remotes', () => {
    const affected = getAffectedProjects(
      'libs/shared/types/src/lib/bot.interface.ts'
    );
    expect(affected).toContain('shell');
    expect(affected.some(p => p.startsWith('remote-'))).toBe(true);
  });

  it('changing a remote component only affects that remote', () => {
    const affected = getAffectedProjects(
      'apps/remote-conversations/src/app/chat.component.ts'
    );
    expect(affected).toContain('remote-conversations');
    expect(affected).not.toContain('remote-analytics');
    // Shell is not affected unless it imports from this remote
    expect(affected).not.toContain('shell');
  });

  it('changing a spec file does not affect build target', () => {
    const output = execSync(
      'nx show projects --affected --files=libs/shared/types/src/lib/bot.interface.spec.ts --json',
      { encoding: 'utf-8' }
    );
    const affected = JSON.parse(output);
    // shared-types is affected for test, but we verify it is
    // not marked as needing a build by checking the build target
    const buildOutput = execSync(
      'nx affected -t build --files=libs/shared/types/src/lib/bot.interface.spec.ts --dry-run',
      { encoding: 'utf-8' }
    );
    // If production namedInput correctly excludes spec files,
    // shared-types:build should not appear
    expect(buildOutput).not.toContain('shared-types:build');
  });
});
```

Run:

```bash
npx vitest run tools/tests/affected-accuracy.spec.ts
```

## Related Topics

- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — the graph that `affected` walks to find transitive dependants
- [4. Task pipelines](./004-task-pipelines.md) — `inputs` and `namedInputs` control which file changes affect which targets
- 9. NX Cloud — remote distributed cache, workspace token setup — caching complements `affected` to further reduce CI time
- 10. NX Agents — distributing CI task execution across ephemeral machines — distributes the affected task set across runners
- 22. `nx sync` — keeping generated configs in sync — prevents `tsconfig.base.json` changes from causing unnecessary affected runs
