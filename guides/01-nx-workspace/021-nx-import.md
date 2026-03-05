# 21. `nx import` — Importing Existing Projects into an NX Workspace

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Git, npm workspaces, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

`nx import` moves an existing project from an external repository into the NX monorepo while preserving its git history. When consolidating independently deployed MFE remotes, legacy Angular apps, or shared libraries from separate repositories into the monorepo, `nx import` automates the git history filtering, file relocation, and plugin detection — turning a multi-day manual migration into a single command followed by targeted cleanup.

## Core Concepts

### The Consolidation Problem

Many MFE platforms start with independent repositories per remote — one repo for `remote-analytics`, another for `remote-conversations`, a third for shared UI components. Over time, the overhead of maintaining separate CI pipelines, duplicated tooling configs, and manual version coordination outweighs the isolation benefits. The solution is consolidation into a single NX monorepo.

The naive approach — copying files and committing — loses all git history. `git blame`, `git log`, and bisect become useless for the imported code. The `nx import` command solves this by replaying the source repository's relevant commits into the destination repository, preserving authorship, dates, and messages.

### How `nx import` Works

The command performs these steps:

1. **Clones the source repository** (or uses a local path) into a temporary location
2. **Filters git history** — extracts only commits that touched the project being imported. If the source repo is a monorepo with multiple projects, only the relevant project's history is imported.
3. **Rewrites file paths** — maps files from their source location to the destination directory in the target workspace
4. **Merges into the destination** — applies the filtered, path-rewritten commits onto the destination repository's history
5. **Detects plugins** — analyses the imported code and suggests NX plugins to install (e.g. `@nx/angular` if Angular files are detected)

### Source Repository Formats

The `sourceRepository` argument accepts:

- **Local file path** — `../legacy-analytics-app` (the repository must be a git checkout)
- **Git URL** — `https://github.com/myorg/legacy-analytics-app.git`
- **SSH URL** — `git@github.com:myorg/legacy-analytics-app.git`

### Destination Directory

The `destinationDirectory` argument specifies where in the monorepo the project should live. This follows the workspace's existing conventions:

- `apps/remote-analytics` — for an MFE remote app
- `libs/shared/legacy-utils` — for a shared library
- `tools/legacy-scripts` — for build tooling

## Implementation

### Basic Import from a Local Repository

```bash
# From the NX workspace root
nx import ../legacy-analytics-app apps/remote-analytics
```

NX prompts for confirmation, shows the number of commits to import, and runs the merge.

### Import from a Remote Git URL

```bash
nx import https://github.com/myorg/legacy-analytics-app.git apps/remote-analytics
```

For private repositories, use SSH:

```bash
nx import git@github.com:myorg/legacy-analytics-app.git apps/remote-analytics
```

### Interactive Mode

Run without arguments to be prompted for each input:

```bash
nx import
# Prompts:
# ? What is the URL or local path of the repository to import? ../legacy-analytics-app
# ? Where in this workspace should the imported project be located? apps/remote-analytics
```

### Specifying a Branch

Import from a specific branch instead of the default:

```bash
nx import ../legacy-analytics-app apps/remote-analytics --ref=develop
```

### Importing a Subdirectory from a Monorepo

If the source repository is itself a monorepo, import only a specific project:

```bash
nx import ../legacy-monorepo apps/remote-analytics --source-root=packages/analytics
```

This filters the git history to only include commits that touched `packages/analytics/`.

### Post-Import Checklist

After `nx import` completes, you are typically 90–95% done. The remaining work is manual:

**1. Install NX plugins:**

```bash
# nx import suggests plugins — accept the suggestions or install manually
nx add @nx/angular
nx add @nx/rspack
```

**2. Update configuration files:**

The imported project likely extends root configs from its original repository. Update these to extend the monorepo's root configs:

```json
// apps/remote-analytics/tsconfig.json
// Before: "extends": "../../tsconfig.base.json" (from old repo)
// After:  "extends": "../../tsconfig.base.json" (verify path matches monorepo root)
{
  "extends": "../../tsconfig.base.json"
}
```

**3. Resolve dependency conflicts:**

Compare the imported project's `package.json` dependencies with the monorepo's root `package.json`. Align versions:

```bash
# Check for version conflicts
diff <(jq '.dependencies' apps/remote-analytics/package.json) \
     <(jq '.dependencies' package.json)
```

**4. Add NX project configuration:**

If the imported project does not have a `project.json`, create one or let NX plugins infer targets:

```json
{
  "name": "remote-analytics",
  "tags": ["scope:analytics", "type:app", "mfe:remote"],
  "implicitDependencies": []
}
```

**5. Update path aliases or workspace dependencies:**

If the monorepo uses TypeScript project references, add the new project to `tsconfig.json` references and create a workspace dependency in `package.json`:

```json
{
  "devDependencies": {
    "@mfe/shared-types": "*"
  }
}
```

Run `npm install` and `nx sync` to update symlinks and references.

**6. Verify the project builds:**

```bash
nx build remote-analytics
nx lint remote-analytics
nx test remote-analytics
```

### Importing Multiple Projects

When importing several projects from separate repositories, import leaf projects (those without dependencies on other imported projects) first:

```bash
# Step 1: Import shared libraries first
nx import ../legacy-shared-utils libs/shared/legacy-utils

# Step 2: Import remotes that depend on shared libs
nx import ../legacy-analytics-app apps/remote-analytics

# Step 3: Import the shell last (depends on everything)
nx import ../legacy-shell apps/shell
```

This ensures that when each project is imported, its dependencies are already present in the monorepo.

### Enabling npm Workspaces for Import

If the destination monorepo does not use npm workspaces, temporarily enable them to simplify the import:

```json
{
  "workspaces": ["apps/*", "libs/**/*"]
}
```

```bash
npm install
nx import ../legacy-app apps/new-app
```

After importing, you can either keep npm workspaces or merge the imported project's dependencies into the root `package.json` and remove the workspaces config.

## NX Monorepo Integration

File structure after importing a legacy remote:

```
apps/
├── shell/                        ← existing
├── remote-conversations/         ← existing
├── remote-analytics/             ← imported via nx import
│   ├── package.json              ← imported, needs dependency alignment
│   ├── project.json              ← created or generated post-import
│   ├── tsconfig.json             ← needs path updates
│   ├── rspack.config.ts          ← created post-import for MFE
│   ├── module-federation.config.ts ← created post-import
│   └── src/
│       ├── main.ts
│       ├── app/
│       └── ...                   ← imported with full git history
```

Commands:

```bash
# Import a project
nx import ../legacy-app apps/remote-analytics

# Import from remote URL
nx import https://github.com/myorg/legacy-app.git apps/remote-analytics

# Import a subdirectory
nx import ../legacy-monorepo apps/remote-analytics --source-root=packages/analytics

# Import from a specific branch
nx import ../legacy-app apps/remote-analytics --ref=main

# After import: install plugins
nx add @nx/angular

# After import: verify
nx build remote-analytics
nx graph --focus=remote-analytics
```

## Multi-Brand Considerations

When importing a legacy app that was built for a single brand (e.g. WideBot only), you need to add multi-brand support after import:

1. **Add brand token imports** to the imported project's styles:

```scss
// apps/remote-analytics/src/styles.scss
@use '@mfe/shared-ui-tokens/tokens.widebot' as widebot;
@use '@mfe/shared-ui-tokens/tokens.hulul' as hulul;
@use '@mfe/shared-ui-tokens/tokens.aql' as aql;
```

2. **Replace hardcoded brand values** with CSS custom properties:

```scss
// Before (single-brand)
.header { background: #ff5200; border-radius: 0.625rem; }

// After (multi-brand)
.header { background: var(--brand-primary); border-radius: var(--brand-radius); }
```

3. **Add the `data-brand` attribute handling** if the imported app was standalone. In the monorepo, the shell provides brand context via `InjectionToken<Signal<string>>` — the imported remote consumes it rather than resolving the brand itself.

4. **Verify all three brands render correctly** after import by running the shell with the imported remote:

```bash
nx serve shell
# Test with each brand hostname
```

## Common Pitfalls

**1. Importing without committing workspace changes first**

`nx import` merges git history into the destination repository. If you have uncommitted changes, the merge can conflict with your work-in-progress. Always start with a clean working tree:

```bash
git status  # should be clean
nx import ../legacy-app apps/new-app
```

**2. Importing a project that depends on code outside its directory**

If the source project imports utilities from a sibling directory in the source repo (e.g. `../shared-utils/`), those files are not included in the import. After import, the project fails to build because the sibling directory does not exist in the monorepo.

**Solution**: Import the dependency first, or identify the equivalent library already in the monorepo:

```bash
# Import the dependency first
nx import ../legacy-repo libs/shared/legacy-utils --source-root=packages/shared-utils

# Then import the project
nx import ../legacy-repo apps/remote-analytics --source-root=packages/analytics
```

**3. Not aligning dependency versions after import**

The imported project may use `@angular/core@19.0.0` while the monorepo uses `@angular/core@21.0.0`. npm installs the monorepo version (hoisted), but the imported code may use deprecated APIs. After import, run `nx migrate` to bring the imported code up to the workspace's Angular version:

```bash
# Check for version mismatches
cat apps/remote-analytics/package.json | grep angular

# If versions differ, run migrations
nx migrate latest
npm install
nx migrate --run-migrations
```

**4. Forgetting to add tags for module boundary enforcement**

The imported project has no tags by default. Without tags, `@nx/enforce-module-boundaries` prevents it from depending on any other project:

```json
{
  "name": "remote-analytics",
  "tags": []
}
```

Add the correct tags immediately after import:

```json
{
  "name": "remote-analytics",
  "tags": ["scope:analytics", "type:app", "mfe:remote"]
}
```

**5. Importing into the wrong directory structure**

Importing a remote into `libs/remote-analytics` instead of `apps/remote-analytics` confuses the project type. NX infers `projectType: "library"` for projects in `libs/` and `projectType: "application"` for projects in `apps/`. An MFE remote is an application — it has a `main.ts`, produces a deployable bundle, and runs on its own port:

```bash
# Wrong — treated as a library
nx import ../legacy-app libs/remote-analytics

# Correct — treated as an application
nx import ../legacy-app apps/remote-analytics
```

## Advanced Patterns

### Staged Import with Gradual Integration

For large legacy projects, import in stages:

**Stage 1 — Import and build independently:**
```bash
nx import ../legacy-app apps/remote-analytics
# Minimal changes: just make it compile
nx build remote-analytics
```

**Stage 2 — Integrate with the monorepo's shared libraries:**
Replace the imported project's local copies of shared code with the monorepo's shared libraries:

```typescript
// Before (local copy)
import { AuthService } from '../shared/auth.service';

// After (monorepo shared library)
import { AuthService } from '@mfe/shared-data-access-auth';
```

Delete the local copies after migration.

**Stage 3 — Add Module Federation:**
Convert the imported standalone app into an MFE remote:

```bash
# Generate MF config
nx g @nx/angular:setup-mf remote-analytics --mfType=remote --host=shell --port=4203
```

**Stage 4 — Add to the shell's remote list:**
Update the shell's `module-federation.config.ts` to include the new remote.

### Automating Post-Import Validation

Create a script that validates an imported project meets monorepo standards:

```typescript
// tools/scripts/validate-import.ts
import { execSync } from 'node:child_process';
import { readFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';

const projectName = process.argv[2];
if (!projectName) {
  console.error('Usage: npx tsx tools/scripts/validate-import.ts <project-name>');
  process.exit(1);
}

const config = JSON.parse(
  execSync(`nx show project ${projectName} --json`, { encoding: 'utf-8' })
) as { root: string; tags?: string[]; targets?: Record<string, unknown> };

const checks: Array<{ name: string; pass: boolean; message: string }> = [];

// Check 1: Project has tags
checks.push({
  name: 'Tags assigned',
  pass: (config.tags ?? []).length > 0,
  message: 'Add scope and type tags to project.json',
});

// Check 2: Project has a build target
checks.push({
  name: 'Build target exists',
  pass: !!config.targets?.['build'],
  message: 'Add or infer a build target',
});

// Check 3: No hardcoded brand colors
const srcDir = join(config.root, 'src');
if (existsSync(srcDir)) {
  const grep = execSync(
    `grep -r "#ff5200\\|#3434ff\\|#9900ff" ${srcDir} --include="*.scss" --include="*.css" -l 2>/dev/null || true`,
    { encoding: 'utf-8' }
  ).trim();

  checks.push({
    name: 'No hardcoded brand colors',
    pass: grep.length === 0,
    message: `Replace hardcoded colors with CSS custom properties in: ${grep}`,
  });
}

for (const check of checks) {
  const status = check.pass ? 'PASS' : 'FAIL';
  console.log(`[${status}] ${check.name}`);
  if (!check.pass) console.log(`       → ${check.message}`);
}

const failures = checks.filter((c) => !c.pass);
if (failures.length > 0) {
  process.exit(1);
}
```

Run after import:

```bash
npx tsx tools/scripts/validate-import.ts remote-analytics
```

## Testing

Validate that the imported project integrates correctly:

```typescript
// tools/tests/imported-project.spec.ts
import { execSync } from 'node:child_process';
import { existsSync } from 'node:fs';
import { describe, it, expect } from 'vitest';

describe('Imported Project Integration', () => {
  it('imported project appears in the project graph', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    // Replace with your imported project name
    expect(projects).toContain('remote-analytics');
  });

  it('imported project has required tags', () => {
    const config = JSON.parse(
      execSync('nx show project remote-analytics --json', {
        encoding: 'utf-8',
      })
    ) as { tags?: string[] };

    expect(config.tags).toContain('type:app');
    expect(config.tags?.some((t) => t.startsWith('scope:'))).toBe(true);
  });

  it('imported project builds successfully', () => {
    const output = execSync(
      'nx build remote-analytics --no-tui 2>&1',
      { encoding: 'utf-8', timeout: 120_000 }
    );
    expect(output).not.toContain('ERROR');
  });

  it('git history is preserved for imported files', () => {
    const log = execSync(
      'git log --oneline -- apps/remote-analytics/src/main.ts | head -5',
      { encoding: 'utf-8' }
    );
    // Should have commits from the original repository
    expect(log.trim().split('\n').length).toBeGreaterThan(0);
  });
});
```

Run:

```bash
npx vitest run tools/tests/imported-project.spec.ts
```

## Related Topics

- [1. Workspace structure](./001-workspace-structure.md) — the `apps/` and `libs/` conventions that determine where imported projects go
- [18. nx migrate](./018-nx-migrate.md) — bring imported projects up to the workspace's NX and Angular versions after import
- [15. Module boundary rules](./015-module-boundary-rules.md) — add tags to imported projects for boundary enforcement
- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — verify the imported project's place in the graph with `nx graph`
- [17. TypeScript Project References](./017-typescript-project-references.md) — update references and workspace deps after import
