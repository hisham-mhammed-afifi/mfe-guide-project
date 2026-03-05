# 1. Workspace Structure

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, TypeScript Project References | **Last verified:** Angular 21 / NX 22

## Overview

An NX workspace organises all applications and libraries in a single monorepo with a shared dependency graph, build cache, and toolchain. For a multi-brand MFE platform like WideBot, the workspace structure is the foundation everything else builds on — it determines how teams discover code, how boundaries are enforced, and how the CI pipeline scales as more remotes are added.

## Core Concepts

NX organises a monorepo around two top-level directories: `apps/` for deployable applications (shell, remotes, Storybook host) and `libs/` for shared libraries (feature, ui, data-access, util, types). This separation enforces a rule that matters architecturally — nothing in `libs/` produces a deployment artifact. Only `apps/` build things that ship.

The workspace is described by three configuration layers:

**`nx.json`** — workspace-level settings. Defines the default base branch, target defaults for all projects, named inputs (file sets NX uses for cache key computation), and plugin configuration. In NX 22 this file is substantially smaller than in NX 15 because most target configuration is inferred automatically from project structure.

**`project.json`** — one per app or library. In NX 22 with inferred targets, most `project.json` files are minimal. You only add entries when overriding inferred behaviour: custom build options, additional targets, executor overrides, or project tags for boundary enforcement.

**`tsconfig.base.json`** — the root TypeScript config that defines path aliases for every library. When `nx generate @nx/angular:library` runs, NX automatically appends the new library's public API entry to this file. Every consumer in the workspace then imports via the alias (`@mfe/shared/types`) rather than a relative path.

NX 22 uses TypeScript Project References as its default resolution strategy (the `ts-solution` preset). This generates a `tsconfig.json` per project with a `references` array pointing to its declared dependencies. The result is incremental type-checking via `tsc --build`, which dramatically reduces cold type-check times in large workspaces and gives the experimental `tsgo` compiler a valid foundation.

The dependency graph is the central concept. NX builds a directed acyclic graph of all projects and their imports. This graph powers three critical capabilities: `nx affected` (run tasks only for changed code), module boundary enforcement (ESLint plugin reads the graph), and cache invalidation (inputs are hashed per project).

## Implementation

### Initial Workspace Creation

```bash
# NX 22 workspace with Angular preset, Rspack bundler (required for Module Federation)
npx create-nx-workspace@latest mfe-platform \
  --preset=angular-monorepo \
  --appName=shell \
  --framework=angular \
  --bundler=rspack \
  --e2eTestRunner=playwright \
  --style=scss \
  --nxCloud=yes

cd mfe-platform
```

After generation the structure is:

```
mfe-platform/
├── apps/
│   └── shell/
│       ├── src/
│       ├── project.json
│       ├── tsconfig.app.json
│       └── tsconfig.spec.json
├── libs/                        ← empty — you populate this
├── nx.json
├── tsconfig.base.json
├── tsconfig.json                ← root config, references all projects
├── package.json
└── eslint.config.mjs
```

### Full Multi-Brand MFE Structure

The target structure for WideBot / Hulul / AQL with multiple remotes:

```
mfe-platform/
├── apps/
│   ├── shell/                          ← orchestrator
│   ├── remote-conversations/           ← MFE remote
│   ├── remote-analytics/               ← MFE remote
│   ├── remote-knowledge-base/          ← MFE remote
│   ├── shell-e2e/
│   └── remote-conversations-e2e/
├── libs/
│   ├── shared/
│   │   ├── types/                      ← InjectionToken contracts, shared interfaces
│   │   ├── util-auth/                  ← PKCE helpers, token refresh logic
│   │   ├── util-signals/               ← shared signal factories
│   │   └── ui-tokens/                  ← CSS token files per brand
│   ├── conversations/
│   │   ├── feature-chat/               ← routed smart component
│   │   ├── data-access-messages/       ← HTTP + NgRx store slice
│   │   └── ui-message-bubble/          ← presentational component
│   └── analytics/
│       ├── feature-dashboard/
│       └── data-access-reports/
├── nx.json
├── tsconfig.base.json
└── eslint.config.mjs
```

### `nx.json` — Production Configuration

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "defaultBase": "main",
  "namedInputs": {
    "default": ["{projectRoot}/**/*", "sharedGlobals"],
    "sharedGlobals": ["{workspaceRoot}/tsconfig.base.json"],
    "production": [
      "default",
      "!{projectRoot}/**/?(*.)+(spec|test).[jt]s?(x)",
      "!{projectRoot}/eslint.config.mjs",
      "!{projectRoot}/**/*.stories.@(js|jsx|ts|tsx|mdx)"
    ]
  },
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"],
      "cache": true
    },
    "test": {
      "inputs": ["default", "^production"],
      "cache": true
    },
    "lint": {
      "inputs": ["default"],
      "cache": true
    },
    "e2e": {
      "cache": true
    }
  },
  "plugins": [
    {
      "plugin": "@nx/angular/plugin",
      "options": {
        "buildTargetName": "build",
        "testTargetName": "test",
        "serveTargetName": "serve"
      }
    },
    "@nx/eslint/plugin",
    "@nx/playwright/plugin"
  ],
  "nxCloudId": "<your-nx-cloud-id>"
}
```

### `tsconfig.base.json` — Path Aliases

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "rootDir": ".",
    "sourceMap": true,
    "declaration": false,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "moduleResolution": "bundler",
    "target": "ES2022",
    "module": "ES2022",
    "lib": ["ES2022", "dom"],
    "skipLibCheck": true,
    "paths": {
      "@mfe/shared/types": ["libs/shared/types/src/index.ts"],
      "@mfe/shared/util-auth": ["libs/shared/util-auth/src/index.ts"],
      "@mfe/shared/util-signals": ["libs/shared/util-signals/src/index.ts"],
      "@mfe/shared/ui-tokens": ["libs/shared/ui-tokens/src/index.ts"],
      "@mfe/conversations/feature-chat": ["libs/conversations/feature-chat/src/index.ts"],
      "@mfe/conversations/data-access-messages": ["libs/conversations/data-access-messages/src/index.ts"],
      "@mfe/conversations/ui-message-bubble": ["libs/conversations/ui-message-bubble/src/index.ts"]
    }
  }
}
```

## NX Monorepo Integration

### Generating Remotes and Libraries

```bash
# Add a new remote to the workspace (registers it with the shell automatically)
nx generate @nx/angular:remote remote-knowledge-base \
  --host=shell \
  --bundler=rspack \
  --style=scss \
  --standalone

# Add a feature library in the knowledge-base domain
nx generate @nx/angular:library feature-scraper \
  --directory=libs/knowledge-base/feature-scraper \
  --standalone \
  --changeDetection=OnPush

# Add a data-access library
nx generate @nx/angular:library data-access-documents \
  --directory=libs/knowledge-base/data-access-documents \
  --standalone
```

After each generation, NX updates `tsconfig.base.json` with the new path alias and `tsconfig.json` with the new project reference automatically.

### Useful Workspace Commands

```bash
# Open the interactive dependency graph in the browser
nx graph

# Show only the projects affected by current uncommitted changes
nx graph --affected

# List all project names
nx show projects

# Check what tasks would run for a given change (dry run)
nx affected -t build --dry-run

# Sync generated config files (tsconfig project references, eslint) after manual changes
nx sync
```

## Multi-Brand Considerations

The `libs/shared/ui-tokens/` library is the workspace anchor for multi-brand support. It holds one CSS file per brand, each defining the full set of custom properties:

```
libs/shared/ui-tokens/
└── src/
    ├── lib/
    │   ├── tokens.widebot.css   ← --color-primary: #ff5200; --radius: 0.625rem;
    │   ├── tokens.hulul.css     ← --color-primary: #3434ff; --radius: 0.75rem;
    │   └── tokens.aql.css       ← --color-primary: #9900ff; --radius: 0.875rem;
    └── index.ts                 ← exports token file paths for shell to load
```

The shell app imports all three token files at build time. At runtime, the shell resolves the brand from `window.location.hostname` and sets `document.documentElement.setAttribute('data-brand', resolvedBrand)`. Every remote reads `var(--color-primary)` and the correct value is inherited automatically — no remote needs to know which brand is active.

This means the `libs/shared/ui-tokens/` library has zero runtime logic. It is pure CSS. Any remote that depends on `@mfe/shared/ui-tokens` gets the token files bundled into the shell's global stylesheet, not into its own chunk.

## Common Pitfalls

**1. Direct imports between `apps/`**

A remote that imports from `apps/shell/src/...` compiles fine but breaks independent deployability. The remote now has a build-time dependency on the shell — change the shell, rebuild the remote. Extract anything shared to `libs/shared/types` and have both the shell and the remote depend on the lib.

**2. Skipping domain grouping in `libs/`**

Starting with a flat `libs/button/`, `libs/auth-service/` structure seems fine at 10 libraries. At 40 it becomes impossible to navigate and impossible to enforce meaningful boundary rules. NX tags like `scope:conversations` only make sense when the folder structure reflects domains. Adopt `libs/<domain>/<type>/` before the first pull request.

**3. Barrel files that export everything**

An `index.ts` that re-exports every file in the library defeats the public API discipline. It makes tree-shaking less effective, slows TypeScript resolution, and exposes internal implementation details to consumers. Every `index.ts` should be a curated list of what external consumers are allowed to use.

**4. Not running `nx sync` after manual file moves**

NX 22 generates `tsconfig.json` project references automatically. Manually moving a library file or directory without running `nx sync` leaves stale references that cause cryptic TypeScript errors. Run `nx sync` after any manual structural change, and add it as a pre-commit hook.

**5. Forgetting to tag new projects**

NX boundary rules are enforced via project tags. A project with no tags is invisible to the ESLint boundary plugin — it can import from anywhere and be imported from anywhere. Every generated library should immediately get `scope:` and `type:` tags in its `project.json`.

## Advanced Patterns

### Architecture Fitness Functions

NX exposes the project graph programmatically via `@nx/devkit`. You can write Vitest specs that assert architectural rules and run them in CI as a gate — harder to bypass than ESLint rules because they operate on the resolved graph, not source text:

```typescript
// tools/tests/architecture.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect } from 'vitest';

describe('Architecture Fitness Functions', () => {
  it('no app depends directly on another app', async () => {
    const graph = await createProjectGraphAsync();

    for (const [projectName, deps] of Object.entries(graph.dependencies)) {
      if (graph.nodes[projectName]?.type !== 'app') continue;

      for (const dep of deps) {
        const depType = graph.nodes[dep.target]?.type;
        expect(depType).not.toBe(
          'app',
          `"${projectName}" illegally depends on app "${dep.target}"`
        );
      }
    }
  });

  it('every library has a scope tag and a type tag', async () => {
    const graph = await createProjectGraphAsync();

    for (const [name, node] of Object.entries(graph.nodes)) {
      if (node.type !== 'lib') continue;
      const tags = node.data.tags ?? [];
      expect(tags.some(t => t.startsWith('scope:'))).toBe(
        true,
        `Lib "${name}" is missing a scope: tag`
      );
      expect(tags.some(t => t.startsWith('type:'))).toBe(
        true,
        `Lib "${name}" is missing a type: tag`
      );
    }
  });
});
```

Add this to `nx.json` as a separate `architecture` target so CI can gate on it independently of unit tests.

## Testing

The workspace structure is not tested with application tests — it is validated through NX's project graph and ESLint module boundary rules. The fitness function above covers the graph. The ESLint rule covers import paths. Together they run on every CI push:

```bash
# Run architecture fitness functions
nx run tools:architecture

# Run module boundary lint across all projects
nx affected -t lint
```

For a new workspace, write a smoke test that confirms the shell builds and the first remote loads:

```typescript
// apps/shell-e2e/src/app.spec.ts
import { test, expect } from '@playwright/test';

test('shell loads and shows navigation', async ({ page }) => {
  await page.goto('/');
  await expect(page.getByRole('navigation')).toBeVisible();
});

test('conversations remote loads when navigated to', async ({ page }) => {
  await page.goto('/conversations');
  // The remote loaded if the page does not show the error boundary
  await expect(page.getByTestId('remote-error')).not.toBeVisible();
});
```

## Related Topics

- **2. Project graph and dependency tracking** — the graph is what makes `nx affected`, boundary rules, and cache invalidation work; this topic shows how NX builds and traverses it
- **6. NX Library Architecture** — expands on the `libs/<domain>/<type>/` convention and the `buildable` vs `publishable` distinction introduced here
- **14. Module boundary rules** — the full ESLint boundary rule configuration with all constraint patterns
- **99. Design token three-layer hierarchy** — how `libs/shared/ui-tokens/` fits into the complete token system described here
