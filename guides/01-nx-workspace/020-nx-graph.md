# 20. `nx graph` — Interactive Dependency Explorer

> **Domain:** NX 22 Workspace | **Stack:** NX 22, NX Console, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

`nx graph` opens an interactive browser-based visualisation of every project in the workspace and the dependencies between them. In an MFE monorepo where the shell depends on shared libraries, remotes expose routes through Module Federation, and dozens of domain libraries form a layered architecture, the graph is the primary tool for understanding structure, detecting unintended coupling, and verifying that `nx affected` will select the right projects before running CI.

## Core Concepts

### The Project Graph

NX constructs a **project graph** automatically by analysing source code — import statements, `package.json` dependencies, and plugin-inferred relationships. Every project (app or library) is a node; every dependency is a directed edge. The graph updates every time you run an NX command, with no manual maintenance needed.

The graph drives everything in NX: task scheduling, affected analysis, caching, and module boundary enforcement all use the same graph. Understanding what the graph shows is understanding how NX works.

### Types of Dependencies

Three kinds of edges appear in the graph:

- **Static dependencies** — resolved from `import` and `require` statements in source files. These are the most common edges. Example: `remote-analytics` imports `@mfe/shared-types`.
- **Dynamic dependencies** — resolved from dynamic `import()` calls. Example: a lazy-loaded route in the shell that loads `remote-conversations`. Shown as dashed edges.
- **Implicit dependencies** — declared in `project.json` via the `implicitDependencies` property. Not derived from source code. Example: an E2E project depends on the app it tests.

### The Task Graph

Beyond project dependencies, NX builds a **task graph** for each command. The task graph shows which tasks run in which order, based on `dependsOn` pipelines. When you run `nx build shell`, the task graph includes `shared-types:build`, `shared-ui:build`, and `shell:build` — ordered by their dependencies.

You can visualise the task graph by adding `--graph` to any task command:

```bash
nx build shell --graph
```

This opens the same browser interface but shows task nodes (project + target) instead of project nodes.

### Composite Nodes

In large workspaces, the graph groups projects by folder into **composite nodes**. A composite node labelled `libs/shared` represents all projects in that folder. Click to expand it and see individual projects. This keeps the visualisation manageable when you have 30+ projects.

### Graph in NX Console

NX Console (VS Code / JetBrains) embeds the graph directly in the IDE. Right-click a project in the NX Console sidebar → "Show in Graph" to open it focused on that project. The IDE integration avoids context-switching to a browser.

## Implementation

### Basic Usage

```bash
# Open the full project graph in a browser
nx graph

# Open with a specific project focused
nx graph --focus=shell

# Show only affected projects
nx graph --affected

# Show task graph for a specific command
nx affected -t build --graph
```

### Focusing on a Project

The full graph of a large MFE workspace is too dense to read. Focus narrows the view to one project and its neighbours:

```bash
# Focus on the shell — shows shell + all direct and transitive dependencies
nx graph --focus=shell

# Focus on a shared library — shows its dependents (who imports it) and dependencies
nx graph --focus=shared-types
```

In the browser UI, you can also:
1. Click any node to focus on it
2. Use the proximity slider to show 1st-degree, 2nd-degree, or all transitive connections
3. Toggle between "dependencies" (what this project imports) and "dependents" (what imports this project)

### Excluding Projects

Remove noise by excluding projects from the view:

```bash
# Focus on shell but exclude E2E projects
nx graph --focus=shell --exclude=e2e-shell,e2e-remote-analytics

# Exclude all projects matching a pattern
nx graph --exclude='*-e2e'
```

### Viewing Affected Projects

See which projects are affected by your current changes:

```bash
# Graph showing only affected projects
nx graph --affected

# Task graph showing what would be built
nx affected -t build --graph

# Task graph showing what would be tested
nx affected -t test --graph
```

The affected graph highlights changed projects and their downstream dependents. This is invaluable before pushing a PR — you can see exactly which remotes will be rebuilt if you change a shared library.

### Tracing Dependencies Between Projects

Find the dependency path between two projects:

1. Open `nx graph`
2. Click the "Trace" button in the UI
3. Select a start project (e.g. `shell`) and an end project (e.g. `shared-types`)
4. The graph highlights the shortest dependency path between them

This answers questions like "Why does changing `shared-types` cause `remote-analytics` to rebuild?" — the trace shows the dependency chain.

### Exporting the Graph

**JSON export** for programmatic analysis:

```bash
nx graph --file=graph.json
```

The JSON contains the full project graph structure — nodes, edges, dependency types, and file sources. Use this for custom tooling:

```typescript
// tools/scripts/analyze-graph.ts
import { readFileSync } from 'node:fs';

interface GraphJson {
  graph: {
    nodes: Record<string, { type: string; data: { tags?: string[] } }>;
    dependencies: Record<string, Array<{ target: string; type: string }>>;
  };
}

const graphData = JSON.parse(
  readFileSync('graph.json', 'utf-8')
) as GraphJson;

const { nodes, dependencies } = graphData.graph;

// Find projects with no dependents (potential dead code)
const allTargets = new Set(
  Object.values(dependencies)
    .flat()
    .map((d) => d.target)
);

for (const [name, node] of Object.entries(nodes)) {
  if (!allTargets.has(name) && node.type === 'lib') {
    console.log(`Unused library: ${name}`);
  }
}
```

**PNG export** for documentation — click the floating action button in the bottom-right of the browser UI to save the current view as an image.

### Viewing Individual Project Details

```bash
# Show a project's configuration in the browser
nx show project remote-analytics --web

# Show in terminal
nx show project remote-analytics
```

This displays targets, inputs, outputs, tags, dependencies, and executor configuration for a single project.

### Watch Mode

Keep the graph open and auto-refresh as you make changes:

```bash
nx graph --watch
```

The graph updates whenever the project graph changes (new files added, imports changed, projects created).

## NX Monorepo Integration

The graph reflects the full workspace structure:

```
┌─────────────────────────────────────────────────────────────────┐
│  PROJECT GRAPH                                                   │
│                                                                   │
│  ┌─────────┐        ┌──────────────────┐                        │
│  │  shell   │───────▶│  shared-types     │                        │
│  │ (app)    │        │  (lib)            │                        │
│  └────┬─────┘        └──────────────────┘                        │
│       │                       ▲                                   │
│       │              ┌───────┘                                   │
│       ▼              │                                            │
│  ┌─────────────┐  ┌──────────────────┐                           │
│  │ remote-     │  │  shared-ui-      │                           │
│  │ analytics   │──│  components      │                           │
│  │ (app)       │  │  (lib)           │                           │
│  └─────────────┘  └──────────────────┘                           │
│       │                                                           │
│       ▼                                                           │
│  ┌─────────────────┐                                             │
│  │ analytics-       │                                             │
│  │ feature-dashboard│                                             │
│  │ (lib)            │                                             │
│  └─────────────────┘                                             │
└─────────────────────────────────────────────────────────────────┘
```

Commands:

```bash
# Full project graph
nx graph

# Focus on a project
nx graph --focus=shell

# Affected graph
nx graph --affected

# Task graph for a build
nx build shell --graph

# Export as JSON
nx graph --file=graph.json

# Show project details in browser
nx show project shell --web

# List all projects
nx show projects

# List projects with a specific tag
nx show projects --projects 'tag:scope:shared'
```

## Multi-Brand Considerations

The project graph is brand-agnostic — WideBot, Hulul, and AQL brand tokens do not create separate graph nodes. The `shared-ui-tokens` library appears as a single node with edges to every project that imports it. This is correct: the library contains all three brand token files, and brand resolution happens at runtime.

Use the graph to verify brand architecture invariants:

1. **`shared-ui-tokens` is depended on by the shell and all remotes** — if a remote does not have an edge to `shared-ui-tokens`, it may not render brand styles correctly.
2. **No brand-specific libraries exist outside `libs/shared/`** — if you see a library tagged `brand:widebot-only` in a domain scope, investigate whether it should be in shared instead.
3. **The shell is the only project that imports brand resolution logic** — search the graph for edges pointing to `shared-data-access-brand` (or wherever the brand signal lives). Only the shell should import it directly; remotes consume the brand via an `InjectionToken`.

Export the graph as JSON and write a validation script:

```typescript
// tools/scripts/validate-brand-graph.ts
import { execSync } from 'node:child_process';

const graphJson = JSON.parse(
  execSync('nx graph --file=-', { encoding: 'utf-8' })
);

const tokensDeps = graphJson.graph.dependencies['shared-ui-tokens'] ?? [];
const mfeApps = Object.keys(graphJson.graph.nodes).filter(
  (n) => n === 'shell' || n.startsWith('remote-')
);

for (const app of mfeApps) {
  const dependsOnTokens = Object.values(
    graphJson.graph.dependencies[app] ?? []
  ).some((d: { target: string }) => d.target === 'shared-ui-tokens');

  if (!dependsOnTokens) {
    console.warn(`${app} does not depend on shared-ui-tokens — brand styles may be missing`);
  }
}
```

## Common Pitfalls

**1. Confusing the project graph with the task graph**

`nx graph` shows the **project graph** — which projects depend on which. `nx build shell --graph` shows the **task graph** — which tasks run in which order. Developers sometimes look at the project graph to understand build order, but the task graph is what determines execution sequence (including `dependsOn` pipelines):

```bash
# Project graph — shows dependency structure
nx graph

# Task graph — shows execution order for a specific command
nx build shell --graph
```

**2. Not using `--focus` in large workspaces**

Opening `nx graph` in a workspace with 30+ projects shows a dense, unreadable mess. Always focus on the project you are investigating:

```bash
# Wrong — opens the full graph
nx graph

# Correct — focused view
nx graph --focus=remote-analytics
```

Then use the proximity slider to expand the view as needed.

**3. Assuming the graph is out of date**

The project graph is computed on every NX command by analysing source code. It is always up to date. If a dependency does not appear in the graph, it does not exist — the import might be commented out, behind a `// @ts-ignore`, or in a file excluded from the project's `include` patterns. Do not manually add `implicitDependencies` to compensate; fix the source code instead.

The one exception: `implicitDependencies` is correct for E2E projects that depend on apps they test but do not import them directly.

**4. Ignoring circular dependencies visible in the graph**

Circular dependencies (A → B → A) cause infinite task loops and break TypeScript project references. The graph shows them as bidirectional edges. If you see a cycle, extract the shared code into a third library:

```bash
# Check for cycles
nx graph --focus=lib-a
# If lib-a shows an edge to lib-b AND lib-b shows an edge back to lib-a, there is a cycle
```

**5. Not using the graph for PR impact analysis**

Before merging a PR that changes a shared library, check the affected graph to understand the blast radius:

```bash
nx graph --affected
```

If the graph shows that changing `shared-types` affects all 8 remotes and the shell, the PR reviewer knows to expect a full rebuild and should verify that the change is backwards-compatible.

## Advanced Patterns

### Architecture Fitness Function via Graph JSON

Export the graph as JSON and run automated checks in CI to enforce architectural rules:

```typescript
// tools/scripts/graph-fitness.ts
import { execSync } from 'node:child_process';

interface Dep { target: string; type: string }
interface GraphData {
  graph: {
    nodes: Record<string, { type: string; data: { tags?: string[] } }>;
    dependencies: Record<string, Dep[]>;
  };
}

const graphData = JSON.parse(
  execSync('nx graph --file=- 2>/dev/null', { encoding: 'utf-8' })
) as GraphData;

const { nodes, dependencies } = graphData.graph;
let violations = 0;

// Rule 1: Remotes must not depend on other remotes
for (const [name, deps] of Object.entries(dependencies)) {
  if (!name.startsWith('remote-')) continue;

  for (const dep of deps) {
    if (dep.target.startsWith('remote-') && dep.target !== name) {
      console.error(`VIOLATION: ${name} depends on ${dep.target} (remote-to-remote)`);
      violations++;
    }
  }
}

// Rule 2: Libraries tagged type:util must not depend on type:feature
for (const [name, deps] of Object.entries(dependencies)) {
  const tags = nodes[name]?.data?.tags ?? [];
  if (!tags.includes('type:util')) continue;

  for (const dep of deps) {
    const targetTags = nodes[dep.target]?.data?.tags ?? [];
    if (targetTags.includes('type:feature')) {
      console.error(`VIOLATION: util ${name} depends on feature ${dep.target}`);
      violations++;
    }
  }
}

// Rule 3: No circular dependencies (simplified check)
for (const [name, deps] of Object.entries(dependencies)) {
  for (const dep of deps) {
    const reverseDeps = dependencies[dep.target] ?? [];
    if (reverseDeps.some((d) => d.target === name)) {
      console.error(`VIOLATION: circular dependency ${name} ↔ ${dep.target}`);
      violations++;
    }
  }
}

if (violations > 0) {
  console.error(`\n${violations} graph violation(s) found.`);
  process.exit(1);
} else {
  console.log('Graph fitness check passed.');
}
```

Add to CI:

```yaml
- name: Graph fitness check
  run: npx tsx tools/scripts/graph-fitness.ts
```

### Comparing Graphs Between Branches

Export the graph from `main` and from the feature branch, then diff to see what changed:

```bash
# On main
nx graph --file=graph-main.json

# On feature branch
nx graph --file=graph-feature.json

# Diff (using jq)
diff <(jq '.graph.dependencies' graph-main.json) \
     <(jq '.graph.dependencies' graph-feature.json)
```

This shows new dependencies introduced by the feature branch — useful for architectural reviews.

## Testing

Validate graph structure programmatically:

```typescript
// tools/tests/nx-graph.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

interface Dep { target: string; type: string }
interface GraphData {
  graph: {
    nodes: Record<string, { type: string }>;
    dependencies: Record<string, Dep[]>;
  };
}

describe('NX Project Graph', () => {
  const graphData = JSON.parse(
    execSync('nx graph --file=- 2>/dev/null', { encoding: 'utf-8' })
  ) as GraphData;

  it('shell exists in the graph', () => {
    expect(graphData.graph.nodes['shell']).toBeDefined();
  });

  it('shell depends on shared-types', () => {
    const shellDeps = graphData.graph.dependencies['shell'] ?? [];
    expect(shellDeps.some((d) => d.target === 'shared-types')).toBe(true);
  });

  it('no remote depends on another remote', () => {
    const remotes = Object.keys(graphData.graph.nodes).filter((n) =>
      n.startsWith('remote-')
    );

    for (const remote of remotes) {
      const deps = graphData.graph.dependencies[remote] ?? [];
      const remoteDeps = deps.filter(
        (d) => d.target.startsWith('remote-') && d.target !== remote
      );
      expect(
        remoteDeps,
        `${remote} depends on other remotes: ${remoteDeps.map((d) => d.target).join(', ')}`
      ).toHaveLength(0);
    }
  });

  it('no circular dependencies exist', () => {
    const { dependencies } = graphData.graph;
    for (const [name, deps] of Object.entries(dependencies)) {
      for (const dep of deps) {
        const reverseDeps = dependencies[dep.target] ?? [];
        const isCyclic = reverseDeps.some((d) => d.target === name);
        expect(
          isCyclic,
          `Circular dependency: ${name} ↔ ${dep.target}`
        ).toBe(false);
      }
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/nx-graph.spec.ts
```

## Related Topics

- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — the underlying data structure that `nx graph` visualises
- [5. nx affected](./005-nx-affected.md) — `nx graph --affected` shows the same projects that `nx affected` operates on
- [15. Module boundary rules](./015-module-boundary-rules.md) — the tags visible in the graph feed into `@nx/enforce-module-boundaries`
- [4. Task pipelines](./004-task-pipelines.md) — the task graph (`--graph` flag) visualises the execution order defined by `dependsOn`
- [23. NX Console VS Code / JetBrains plugin](./023-nx-console-vscode-jetbrains-plugin.md) — embeds the graph directly in the IDE
