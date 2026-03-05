# 2. Project Graph and Dependency Tracking

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, TypeScript Project References | **Last verified:** Angular 21 / NX 22

## Overview

The project graph is NX's runtime model of every project in your monorepo and the dependency edges between them. It powers three capabilities that make large-scale MFE development viable: `nx affected` (running only impacted tasks on a code change), module boundary enforcement (ESLint reads the graph to block illegal imports), and computation caching (inputs are hashed per project based on graph-resolved dependencies). Without a correct graph, NX cannot determine build order, cache keys are wrong, and `affected` over- or under-selects projects.

## Core Concepts

NX constructs the project graph automatically by analysing your source code, configuration files, and installed dependencies. You never maintain a dependency manifest by hand — the graph stays current as long as your imports reflect the real relationships. NX identifies projects through `project.json` or `package.json` files and caches the graph, reanalysing only files that changed since the last invocation.

The graph has two kinds of nodes. **Project nodes** (`ProjectGraphProjectNode`) represent apps and libraries inside the workspace. **External nodes** (`ProjectGraphExternalNode`) represent third-party packages from `node_modules`. Both participate in cache key computation — if a new version of `@angular/core` is installed, every project that depends on it gets a new hash.

Dependencies between nodes fall into three categories:

**Static dependencies** are detected from ES `import` and TypeScript `import type` statements. When `libs/conversations/feature-chat/src/lib/chat.component.ts` imports from `@mfe/shared/types`, NX records a static edge from `conversations-feature-chat` to `shared-types`. These edges are the most reliable because they come directly from code analysis.

**Dynamic dependencies** come from expressions NX can partially resolve, such as `loadChildren(() => import('@mfe/conversations/feature-chat'))`. The Angular plugin recognises lazy route patterns and records them as dynamic edges. Dynamic edges participate in `affected` and cache computation identically to static edges.

**Implicit dependencies** are declared manually in `project.json` when no code import exists but a real relationship does. A remote's E2E project depends on the remote app — there is no import, but the E2E cannot run without the app being built. Implicit dependencies appear in the graph and influence task ordering.

The **task graph** is derived from the project graph at command time. When you run `nx build shell`, NX walks the project graph to find all upstream dependencies, creates a task node for each one that has a `build` target, and orders them using the `dependsOn` configuration. The task graph is not isomorphic to the project graph — running `nx test shell` does not require `shared-types` tests to pass first, only the build to succeed, because `dependsOn` for `test` typically only references `^build`, not `^test`.

The **affected** command exploits the graph to minimise CI work. It compares the current branch to the base branch, identifies changed files, maps those files to their owning projects, then walks the graph forward to find every project that directly or transitively depends on a changed project. The result is the minimal set of projects that need to be rebuilt, tested, or linted.

**Computation hashing** completes the picture. Before running any task, NX computes a SHA hash from: the project's source files (filtered by `inputs`), configuration, the hashes of upstream dependencies, and environment variables. If that hash exists in the local DB cache (NX 22 default) or NX Cloud remote cache, NX replays the cached output — terminal logs and file artefacts — without executing the task.

## Implementation

### Viewing the Project Graph

```bash
# Open the interactive graph in the browser
nx graph

# Focus on a single project and its neighbourhood
nx graph --focus=shell

# Show only projects affected by current changes
nx graph --affected

# Export the raw graph as JSON for programmatic analysis
nx graph --file=output.json

# View the task execution graph for a specific command
nx build shell --graph
```

The interactive viewer supports searching by project name, toggling projects on/off, tracing a dependency path between two projects, clicking on edges to see which source files created the dependency, and exporting the view as a PNG.

### Configuring Implicit Dependencies

When a dependency exists outside of source code (e.g. a deploy pipeline that depends on a config library), declare it in `project.json`:

```json
{
  "name": "shell",
  "sourceRoot": "apps/shell/src",
  "projectType": "application",
  "tags": ["scope:shell", "type:app"],
  "implicitDependencies": ["shared-ui-tokens", "shared-types"]
}
```

Use implicit dependencies sparingly. If a relationship can be expressed through an actual import, prefer the import — it is self-documenting and cannot drift.

### Accessing the Graph Programmatically

NX exposes the graph through `@nx/devkit`. This is the foundation for architecture fitness functions, custom generators that need to reason about workspace structure, and CI scripts that produce dependency reports.

```typescript
// tools/scripts/graph-analysis.ts
import { createProjectGraphAsync, ProjectGraph } from '@nx/devkit';

async function analyseGraph(): Promise<void> {
  const graph: ProjectGraph = await createProjectGraphAsync();

  // Count by project type
  const apps = Object.values(graph.nodes).filter(n => n.type === 'app');
  const libs = Object.values(graph.nodes).filter(n => n.type === 'lib');

  console.log(`Apps: ${apps.length}, Libs: ${libs.length}`);

  // Find all direct dependants of a library
  const targetLib = 'shared-types';
  const dependants = Object.entries(graph.dependencies)
    .filter(([_, deps]) => deps.some(d => d.target === targetLib))
    .map(([projectName]) => projectName);

  console.log(`Projects depending on ${targetLib}:`, dependants);

  // Detect external dependencies used across the workspace
  const externalCount = Object.keys(graph.externalNodes ?? {}).length;
  console.log(`External dependencies tracked: ${externalCount}`);
}

analyseGraph();
```

### Configuring `dependsOn` for Task Pipelines

The `dependsOn` array in `nx.json` tells NX how to build the task graph from the project graph:

```json
{
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"],
      "cache": true
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["default", "^production"],
      "cache": true
    },
    "lint": {
      "inputs": ["default"],
      "cache": true
    }
  }
}
```

The `^` prefix means "the same target on upstream dependencies". `"dependsOn": ["^build"]` on the `build` target means: before building `shell`, build every library `shell` depends on. Without the caret, `"dependsOn": ["build"]` means "run `build` on this same project first" — useful when `test` needs the project's own build output.

### Named Inputs for Cache Precision

Named inputs let you exclude irrelevant files from cache key computation. Without them, changing a spec file invalidates the `build` cache:

```json
{
  "namedInputs": {
    "default": ["{projectRoot}/**/*", "sharedGlobals"],
    "sharedGlobals": [
      "{workspaceRoot}/tsconfig.base.json",
      "{workspaceRoot}/nx.json"
    ],
    "production": [
      "default",
      "!{projectRoot}/**/?(*.)+(spec|test).[jt]s?(x)",
      "!{projectRoot}/eslint.config.mjs",
      "!{projectRoot}/**/*.stories.@(js|jsx|ts|tsx|mdx)"
    ]
  }
}
```

The `build` target uses `"inputs": ["production", "^production"]` — it hashes its own production files plus the production files of every upstream project. The `test` target uses `"inputs": ["default", "^production"]` — it hashes all files (including specs) for the current project, but only production files for upstream dependencies.

## NX Monorepo Integration

The project graph is constructed from all projects discovered in the workspace. In the MFE platform, the graph includes:

```
apps/shell/project.json                        → type: app, tags: [scope:shell, type:app]
apps/remote-conversations/project.json          → type: app, tags: [scope:conversations, type:app]
apps/remote-analytics/project.json              → type: app, tags: [scope:analytics, type:app]
libs/shared/types/project.json                  → type: lib, tags: [scope:shared, type:types]
libs/shared/util-auth/project.json              → type: lib, tags: [scope:shared, type:util]
libs/conversations/feature-chat/project.json    → type: lib, tags: [scope:conversations, type:feature]
libs/conversations/data-access-messages/project.json → type: lib, tags: [scope:conversations, type:data-access]
```

Key NX commands that leverage the graph:

```bash
# Rebuild only what changed in a PR (CI)
nx affected -t build,test,lint

# Visualise affected subgraph for review
nx affected -t build --graph

# Show a single project's resolved configuration
nx show project shared-types --web

# List all projects with a specific tag
nx show projects --with-tag scope:shared
```

With TypeScript Project References (`ts-solution` preset), each `tsconfig.json` includes a `references` array that mirrors the project graph's dependency edges. Running `nx sync` regenerates these references when the graph changes, ensuring `tsc --build` follows the same dependency order NX computes.

## Multi-Brand Considerations

The project graph does not distinguish between brands — WideBot, Hulul, and AQL share the same workspace graph because they share the same source code. The brand-specific token files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`) all live in `libs/shared/ui-tokens/`, so the `shared-ui-tokens` library is a single node in the graph with a single set of dependants.

This means a change to `tokens.hulul.css` invalidates the cache for every project that depends on `shared-ui-tokens`, including the shell and all remotes — even if they serve WideBot. This is correct behaviour: the CSS files are bundled together, so a token change in any brand requires revalidation.

If brand-specific token files grow large and changes become frequent, consider splitting into `libs/shared/ui-tokens-widebot/`, `libs/shared/ui-tokens-hulul/`, and `libs/shared/ui-tokens-aql/` with a shared `libs/shared/ui-tokens-core/` for primitive tokens. The shell would depend on all three brand libs; each remote would depend only on `ui-tokens-core`. This narrows the `affected` blast radius — a Hulul token change no longer rebuilds remotes that only consume core primitives. Apply this split only when cache miss frequency justifies the structural overhead.

## Common Pitfalls

**1. Circular dependencies silently degrade `affected`**

Two libraries that import from each other create a cycle in the project graph. NX does not fail — it constructs the graph but marks the cycle. The result is that `affected` treats the cycle as a single unit: change one, and both are always selected. In an MFE workspace this usually happens when `data-access-messages` imports a type from `feature-chat` and `feature-chat` imports a service from `data-access-messages`. Fix by extracting the shared type to `libs/shared/types/` or `libs/conversations/util-types/`.

```bash
# Detect cycles
nx graph --file=graph.json
# Then inspect graph.json for mutual edges, or use madge:
npx madge --circular --ts-config=tsconfig.base.json libs/
```

**2. Missing `implicitDependencies` on E2E projects**

E2E apps (`apps/shell-e2e/`) have no source-code import of the app they test. Without an implicit dependency, `nx affected -t e2e` will not select `shell-e2e` when `shell` changes. NX generators add this automatically, but if you create E2E projects manually, you must declare it:

```json
{
  "name": "shell-e2e",
  "implicitDependencies": ["shell"]
}
```

**3. Stale graph from NX Daemon after branch switches**

The NX Daemon caches the project graph in memory. When switching branches that add or remove projects, the daemon may serve a stale graph. Symptoms: `nx affected` misses projects, or `nx graph` shows a project that no longer exists. Fix:

```bash
# Reset the daemon
nx reset
```

Run `nx reset` in CI at the start of each job, or rely on the NX Cloud distributed task runner which does not use the local daemon.

**4. `dependsOn` pointing to a continuous task that never exits**

If `build` has `"dependsOn": ["serve"]` and `serve` is a long-running dev server, the build task will never start because `serve` never completes. Continuous tasks (NX 21+) must be referenced with the `{ "target": "serve", "params": "forward" }` syntax and only from other continuous tasks. Never reference a continuous task from a one-shot task's `dependsOn`.

**5. Over-broad `inputs` invalidating the cache on irrelevant changes**

The default `"inputs": ["{projectRoot}/**/*"]` hashes every file including READMEs, `.md` docs, and Storybook files. A documentation typo fix invalidates build caches across the workspace. Always override with the `production` named input for `build` targets:

```json
{
  "build": {
    "inputs": ["production", "^production"],
    "cache": true
  }
}
```

## Advanced Patterns

### Architecture Fitness Functions via the Graph API

Beyond basic cycle detection, you can encode complex architectural constraints as Vitest specs that query the graph. These run in CI and fail the pipeline if a structural rule is violated — stronger enforcement than ESLint because they operate on the resolved graph, not source text patterns.

```typescript
// tools/tests/graph-fitness.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect } from 'vitest';

describe('Project Graph Fitness Functions', () => {
  it('remotes depend only on shared libs, never on other remotes', async () => {
    const graph = await createProjectGraphAsync();
    const remotes = Object.entries(graph.nodes)
      .filter(([name]) => name.startsWith('remote-'));

    for (const [remoteName] of remotes) {
      const deps = graph.dependencies[remoteName] ?? [];
      for (const dep of deps) {
        const target = graph.nodes[dep.target];
        if (!target) continue; // external dependency
        expect(
          target.type === 'lib' || dep.target === 'shell',
          `Remote "${remoteName}" illegally depends on non-lib "${dep.target}"`
        ).toBe(true);
        expect(
          dep.target.startsWith('remote-'),
          `Remote "${remoteName}" illegally depends on remote "${dep.target}"`
        ).toBe(false);
      }
    }
  });

  it('shared libs have no dependency on any app', async () => {
    const graph = await createProjectGraphAsync();
    const sharedLibs = Object.entries(graph.nodes)
      .filter(([name, node]) => node.type === 'lib' && name.startsWith('shared-'));

    for (const [libName] of sharedLibs) {
      const deps = graph.dependencies[libName] ?? [];
      for (const dep of deps) {
        const target = graph.nodes[dep.target];
        if (!target) continue;
        expect(
          target.type,
          `Shared lib "${libName}" depends on app "${dep.target}"`
        ).not.toBe('app');
      }
    }
  });

  it('affected set for a shared-types change includes all remotes and shell', async () => {
    // This test validates that shared-types is correctly wired
    const graph = await createProjectGraphAsync();
    const dependants = Object.entries(graph.dependencies)
      .filter(([_, deps]) => deps.some(d => d.target === 'shared-types'))
      .map(([name]) => name);

    const apps = Object.values(graph.nodes)
      .filter(n => n.type === 'app' && !n.name.endsWith('-e2e'))
      .map(n => n.name);

    for (const app of apps) {
      // Every non-e2e app should transitively depend on shared-types
      // (direct or through a lib that depends on shared-types)
      expect(
        hasDependencyPath(graph, app, 'shared-types'),
        `App "${app}" has no path to shared-types — it may be missing the shared contract`
      ).toBe(true);
    }
  });
});

function hasDependencyPath(
  graph: Awaited<ReturnType<typeof createProjectGraphAsync>>,
  from: string,
  to: string,
  visited: Set<string> = new Set()
): boolean {
  if (from === to) return true;
  if (visited.has(from)) return false;
  visited.add(from);
  const deps = graph.dependencies[from] ?? [];
  return deps.some(d => hasDependencyPath(graph, d.target, to, visited));
}
```

Register this as a workspace target in `nx.json`:

```json
{
  "plugins": [
    {
      "plugin": "@nx/vite/plugin",
      "include": ["tools/tests/**"]
    }
  ]
}
```

Or run directly:

```bash
npx vitest run tools/tests/graph-fitness.spec.ts
```

### Custom Graph Plugin for Non-TypeScript Dependencies

If your workspace has configuration files that create real dependencies (e.g. `manifest.json` referencing remote URLs that map to workspace projects), you can extend the project graph with a custom plugin:

```typescript
// tools/plugins/manifest-graph-plugin.ts
import {
  CreateDependencies,
  CreateDependenciesContext,
  RawProjectGraphDependency,
  DependencyType,
} from '@nx/devkit';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';

export const createDependencies: CreateDependencies = (
  _opts: unknown,
  ctx: CreateDependenciesContext
): RawProjectGraphDependency[] => {
  const deps: RawProjectGraphDependency[] = [];
  const shellRoot = ctx.projects['shell']?.root;
  if (!shellRoot) return deps;

  const manifestPath = join(ctx.workspaceRoot, shellRoot, 'src/assets/manifest.json');
  let manifest: Record<string, string>;
  try {
    manifest = JSON.parse(readFileSync(manifestPath, 'utf-8'));
  } catch {
    return deps;
  }

  for (const remoteName of Object.keys(manifest)) {
    const projectName = `remote-${remoteName}`;
    if (ctx.projects[projectName]) {
      deps.push({
        source: 'shell',
        target: projectName,
        type: DependencyType.implicit,
        sourceFile: `${shellRoot}/src/assets/manifest.json`,
      });
    }
  }

  return deps;
};
```

Register the plugin in `nx.json`:

```json
{
  "plugins": ["./tools/plugins/manifest-graph-plugin.ts"]
}
```

Now `nx graph` shows edges from `shell` to each remote declared in `manifest.json`, and `nx affected` correctly selects the shell when a remote is modified — even if no TypeScript import connects them.

## Testing

Validate that the project graph is correct and complete using a Vitest spec that runs the graph API:

```typescript
// tools/tests/graph-integrity.spec.ts
import { createProjectGraphAsync, ProjectGraph } from '@nx/devkit';
import { describe, it, expect } from 'vitest';

describe('Project Graph Integrity', () => {
  let graph: ProjectGraph;

  beforeAll(async () => {
    graph = await createProjectGraphAsync();
  });

  it('graph contains expected number of app projects', () => {
    const apps = Object.values(graph.nodes).filter(n => n.type === 'app');
    // shell + at least 2 remotes + their e2e counterparts
    expect(apps.length).toBeGreaterThanOrEqual(5);
  });

  it('every library has at least one dependant', () => {
    const libs = Object.values(graph.nodes)
      .filter(n => n.type === 'lib')
      .map(n => n.name);

    for (const lib of libs) {
      const dependants = Object.entries(graph.dependencies)
        .filter(([_, deps]) => deps.some(d => d.target === lib))
        .map(([name]) => name);

      expect(
        dependants.length,
        `Library "${lib}" is orphaned — no project depends on it`
      ).toBeGreaterThan(0);
    }
  });

  it('no circular dependencies exist between projects', () => {
    const visited = new Set<string>();
    const stack = new Set<string>();

    function hasCycle(node: string): boolean {
      visited.add(node);
      stack.add(node);
      for (const dep of graph.dependencies[node] ?? []) {
        if (!graph.nodes[dep.target]) continue; // external
        if (stack.has(dep.target)) return true;
        if (!visited.has(dep.target) && hasCycle(dep.target)) return true;
      }
      stack.delete(node);
      return false;
    }

    for (const name of Object.keys(graph.nodes)) {
      expect(
        hasCycle(name),
        `Cycle detected involving "${name}"`
      ).toBe(false);
      visited.clear();
      stack.clear();
    }
  });

  it('shell has implicit dependencies on all remotes', () => {
    const shellDeps = (graph.dependencies['shell'] ?? []).map(d => d.target);
    const remotes = Object.keys(graph.nodes).filter(n => n.startsWith('remote-') && !n.endsWith('-e2e'));

    for (const remote of remotes) {
      expect(
        shellDeps.includes(remote),
        `Shell is missing dependency on "${remote}" — add implicitDependencies or a manifest plugin`
      ).toBe(true);
    }
  });
});
```

Run the integrity check:

```bash
npx vitest run tools/tests/graph-integrity.spec.ts
```

## Related Topics

- [1. Workspace structure](./001-workspace-structure.md) — the file and folder layout that NX analyses to construct the project graph
- 5. `nx affected` — running only impacted tasks on a code change — the primary consumer of the project graph
- 15. Module boundary rules — NX tags + `@nx/eslint-plugin` enforcement — uses the graph to validate import constraints
- 4. Task pipelines: `dependsOn`, `inputs`, `outputs`, `namedInputs` — configuring how the task graph derives from the project graph
- 20. `nx graph` — interactive dependency explorer — the visual tool for inspecting the graph described here
