# 6. Continuous Tasks — Long-Lived Tasks with `dependsOn` Pipelines (NX 21+)

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, Rspack, Module Federation, Playwright | **Last verified:** Angular 21 / NX 22

## Overview

Continuous tasks are long-lived processes — dev servers, file watchers, code generators in watch mode — that run until manually interrupted. Before NX 21, a `dependsOn` dependency on a task that never exits blocked the dependent task forever. Continuous tasks solve this by telling NX to start dependent tasks immediately without waiting for the continuous task to complete. In an MFE workspace, this unlocks single-command workflows: `nx serve remote-conversations` starts the remote's dev server, the shell's dev server, and any code generators in watch mode — all from one terminal.

## Core Concepts

NX's task pipeline assumes that tasks complete: `dependsOn: ["^build"]` means "wait for upstream builds to finish, then start mine." This model breaks for dev servers and watchers because they never finish. A task graph where `e2e` depends on `serve` would deadlock — `serve` runs indefinitely, so `e2e` never starts.

Continuous tasks introduce a simple but fundamental change: marking a target as `"continuous": true` tells NX that the task is expected to run indefinitely. When NX encounters a continuous dependency, it starts the continuous task, then immediately starts the dependent task without waiting for the continuous task to exit. Both tasks run in parallel. When the dependent task finishes (or when the user presses `Ctrl+C`), NX terminates all continuous tasks in the pipeline.

Three rules govern continuous tasks:

1. **A continuous task must be explicitly marked.** Inferred tasks from NX plugins (like `@nx/rspack/plugin`) are automatically flagged as continuous when they correspond to dev servers. Executor-based targets require you to add `"continuous": true` manually.

2. **Continuous tasks are never cached.** Their output is non-deterministic (it depends on runtime state), so NX skips caching entirely. Do not set `"cache": true` on a continuous target.

3. **Non-continuous tasks can depend on continuous tasks, but the reverse is also valid.** A continuous `serve` task can depend on a continuous `watch-codegen` task. NX starts both and keeps both running. A non-continuous `e2e` task can depend on a continuous `serve` task. NX starts `serve`, then starts `e2e`, and when `e2e` finishes, NX terminates `serve`.

The Terminal UI (TUI), also introduced in NX 21, provides a multi-pane log viewer that shows output from all running continuous and non-continuous tasks simultaneously. Each task gets its own panel, making it easy to monitor a shell server, a remote server, and a code generator all at once.

### Module Federation Integration

NX 21+ introduced three Rspack plugins that leverage continuous tasks for MFE development:

- **`NxModuleFederationPlugin`** — configures `rspack.ModuleFederationPlugin` with NX workspace data (shared deps, remote entries).
- **`NxModuleFederationDevServerPlugin`** — for CSR apps, checks which remotes are already running, static-serves the rest, and handles HMR.
- **`NxModuleFederationSSRDevServerPlugin`** — same concept for SSR applications.

With these plugins, `nx serve remote-conversations` triggers the remote's dev server and automatically starts the shell's dev server as a continuous dependency. The `NxModuleFederationDevServerPlugin` in the shell detects that `remote-conversations` is already serving and skips it, serving only the remaining remotes as static builds.

## Implementation

### Marking a Target as Continuous

For executor-based targets, add `"continuous": true` in `project.json`:

```json
{
  "name": "shell",
  "targets": {
    "serve": {
      "continuous": true,
      "executor": "@nx/rspack:dev-server",
      "options": {
        "buildTarget": "shell:build"
      }
    }
  }
}
```

For inferred targets (when using `@nx/rspack/plugin` or `@nx/angular/plugin`), the `serve` target is automatically flagged as continuous. Verify with:

```bash
nx show project shell --json | grep -A3 '"serve"'
```

### E2E Tests Depending on a Continuous Serve

The classic use case: Playwright E2E tests need a running dev server. Configure the E2E project to depend on the app's `serve` target:

```json
{
  "name": "remote-conversations-e2e",
  "targets": {
    "e2e": {
      "dependsOn": [
        {
          "target": "serve",
          "projects": ["remote-conversations"],
          "params": "ignore"
        }
      ]
    }
  }
}
```

The remote's `serve` target must be continuous (it is, via inference or explicit config). Running `nx e2e remote-conversations-e2e` starts the remote's dev server, waits for it to emit its first console output, then launches Playwright. When tests finish, NX terminates the dev server.

### Full-Stack Dev with Backend API

If the MFE shell also needs a backend API server during development:

```json
{
  "name": "shell",
  "targets": {
    "serve": {
      "continuous": true,
      "dependsOn": [
        {
          "target": "serve",
          "projects": ["api"],
          "params": "ignore"
        }
      ]
    }
  }
}
```

And in the API project:

```json
{
  "name": "api",
  "targets": {
    "serve": {
      "continuous": true,
      "executor": "@nx/js:node",
      "options": {
        "buildTarget": "api:build",
        "watch": true
      }
    }
  }
}
```

Now `nx serve shell` starts the API server and the shell dev server. One command, one terminal.

### Watch-Mode Code Generation

A GraphQL codegen watcher that regenerates types when `.graphql` files change:

```json
{
  "name": "shared-data-access-graphql",
  "targets": {
    "watch-codegen": {
      "continuous": true,
      "command": "graphql-codegen --config {projectRoot}/codegen.ts --watch"
    }
  }
}
```

Wire it into the serve pipeline so the shell always has fresh types:

```json
{
  "name": "shell",
  "targets": {
    "serve": {
      "continuous": true,
      "dependsOn": [
        "^watch-codegen"
      ]
    }
  }
}
```

The `^` prefix means "run `watch-codegen` on all upstream dependencies that have it." Libraries without a `watch-codegen` target are silently skipped.

### Module Federation: Serving Shell + Remote Together

With the NX Rspack MF plugins, the remote's `rspack.config.ts` declares the shell as a dependency:

```typescript
// apps/remote-conversations/rspack.config.ts
import { NxModuleFederationPlugin } from '@nx/rspack/module-federation';
import { NxModuleFederationDevServerPlugin } from '@nx/rspack/module-federation';
import { composePlugins, withNx, withRspack } from '@nx/rspack';

export default composePlugins(withNx(), withRspack(), (config) => {
  config.plugins?.push(
    new NxModuleFederationPlugin({
      name: 'remote-conversations',
      exposes: {
        './Routes': './apps/remote-conversations/src/app/remote-entry.routes.ts',
      },
    }),
    new NxModuleFederationDevServerPlugin({
      host: 'shell',
    })
  );
  return config;
});
```

The `NxModuleFederationDevServerPlugin` with `host: 'shell'` makes `nx serve remote-conversations` automatically start the shell's dev server as a continuous task. The shell detects that `remote-conversations` is already running and serves all other remotes as static builds. The developer works on `remote-conversations` with HMR while seeing it inside the shell — one command.

### `targetDefaults` for Workspace-Wide Continuous Config

Rather than marking `serve` as continuous in every project, set it once in `nx.json`:

```json
{
  "targetDefaults": {
    "serve": {
      "continuous": true
    },
    "storybook": {
      "continuous": true
    }
  }
}
```

This applies to every project that has a `serve` or `storybook` target, whether inferred or explicit.

## NX Monorepo Integration

Continuous tasks integrate with the broader NX infrastructure:

**Terminal UI (TUI)** — When running multiple continuous tasks, NX 21+ displays a multi-pane terminal showing each task's output in its own panel. Navigate between panels with keyboard shortcuts. The TUI is enabled by default in NX 22.

**Task graph visualisation** — `nx serve shell --graph` shows the full pipeline including continuous dependencies. Continuous tasks appear with a distinct visual indicator.

**NX Console** — The VS Code / JetBrains extension visualises continuous task dependencies in the project detail view and provides one-click run for the full pipeline.

Generator commands that create the right structure:

```bash
# Generate a remote — serve target is automatically continuous via inference
nx generate @nx/angular:remote remote-knowledge-base \
  --host=shell \
  --bundler=rspack \
  --style=scss \
  --standalone

# Generate an E2E project — dependsOn serve is wired automatically
nx generate @nx/playwright:configuration \
  --project=remote-knowledge-base-e2e \
  --webServerCommand="nx serve remote-knowledge-base" \
  --webServerAddress="http://localhost:4203"
```

File paths:

- `nx.json` — `targetDefaults` with `"continuous": true` for `serve` and `storybook`
- `apps/shell/project.json` — shell's `serve` target with MF dev server plugin dependencies
- `apps/remote-*/project.json` — each remote's `serve` target (usually minimal with inference)
- `apps/*-e2e/project.json` — E2E projects with `dependsOn` pointing to the app's `serve`

## Multi-Brand Considerations

Continuous tasks are brand-agnostic — the same `serve` pipeline runs regardless of whether the developer is testing WideBot, Hulul, or AQL. Brand resolution happens at runtime from `window.location.hostname`, so no per-brand serve targets are needed.

However, if you need to test a specific brand locally, you can run the shell with an environment variable that forces a brand:

```json
{
  "name": "shell",
  "targets": {
    "serve:widebot": {
      "continuous": true,
      "command": "FORCE_BRAND=widebot nx serve shell"
    },
    "serve:hulul": {
      "continuous": true,
      "command": "FORCE_BRAND=hulul nx serve shell"
    },
    "serve:aql": {
      "continuous": true,
      "command": "FORCE_BRAND=aql nx serve shell"
    }
  }
}
```

The shell reads `FORCE_BRAND` in its bootstrap code and bypasses hostname resolution. These brand-specific serve targets are continuous and can be used as dependencies for E2E tests that validate brand-specific styling:

```json
{
  "name": "shell-e2e",
  "targets": {
    "e2e:hulul": {
      "command": "playwright test --project=hulul",
      "dependsOn": [
        {
          "target": "serve:hulul",
          "projects": ["shell"],
          "params": "ignore"
        }
      ]
    }
  }
}
```

## Common Pitfalls

**1. Forgetting `continuous: true` on executor-based serve targets**

Inferred targets from `@nx/rspack/plugin` or `@nx/angular/plugin` are automatically flagged. But if you define a custom `serve` target using an executor (e.g. `@nx/js:node`), you must add `"continuous": true` manually. Without it, any task that depends on `serve` waits forever:

```json
{
  "serve": {
    "executor": "@nx/js:node",
    "continuous": true,
    "options": {
      "buildTarget": "api:build",
      "watch": true
    }
  }
}
```

**2. Setting `cache: true` on a continuous target**

Continuous tasks produce non-deterministic output — the same inputs yield different terminal logs depending on when you stop the server. Caching a continuous task makes no sense and can cause NX to skip starting the server entirely on a false cache hit. Never cache continuous targets:

```json
{
  "serve": {
    "continuous": true,
    "cache": false
  }
}
```

**3. Circular continuous dependencies deadlock the pipeline**

If `shell:serve` depends on `remote-conversations:serve` and `remote-conversations:serve` depends on `shell:serve` (via the MF dev server plugin), NX detects the cycle and throws an error. In MFE workspaces, the dependency is always one-directional: the remote's serve depends on the shell's serve (because the remote loads inside the shell), never the reverse. If you see a cycle, check that `NxModuleFederationDevServerPlugin` has `host: 'shell'` set only on remote configs, not on the shell's own config.

**4. E2E tests start before the server is ready**

Marking `serve` as continuous means NX starts `e2e` immediately after launching `serve` — but the server may not be listening on its port yet. Playwright handles this with `webServer.url` in `playwright.config.ts`, which polls until the URL responds:

```typescript
// apps/remote-conversations-e2e/playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  webServer: {
    command: 'nx serve remote-conversations',
    url: 'http://localhost:4201',
    reuseExistingServer: !process.env['CI'],
    timeout: 120_000,
  },
  use: {
    baseURL: 'http://localhost:4201',
  },
});
```

Note: when using `dependsOn` in `project.json` to start the server, Playwright's `webServer` is redundant for starting the process — but the `url` polling is still useful to wait for readiness. Alternatively, use `@nx/js:node` executor's `waitUntilTargets` which waits for console output before proceeding.

**5. Port conflicts when serving multiple remotes simultaneously**

Running `nx serve shell` starts the shell and all remotes. If two remotes use the same port, one fails silently. Establish a port convention and configure it in each remote's Rspack config:

```
shell:         4200
remote-conversations:  4201
remote-analytics:      4202
remote-knowledge-base: 4203
Storybook:     6006
```

## Advanced Patterns

### Composing Multiple Continuous Dependencies

A development workflow that starts everything — API server, GraphQL codegen watcher, shell with all remotes, and Storybook for the active component library:

```json
{
  "name": "workspace-root",
  "targets": {
    "dev": {
      "continuous": true,
      "dependsOn": [
        { "target": "serve", "projects": ["shell"] },
        { "target": "serve", "projects": ["api"] },
        { "target": "storybook", "projects": ["conversations-ui-message-bubble"] }
      ]
    }
  }
}
```

Run `nx dev workspace-root` and the TUI shows four panels: API, shell (which chains all remotes), Storybook, and the root `dev` task. `Ctrl+C` tears down everything cleanly.

### Conditional Remote Serving for Focused Development

When working on a single remote, you do not need all remotes running with HMR. The `NxModuleFederationDevServerPlugin` serves non-active remotes as static builds (faster, less memory). To control which remotes get HMR:

```bash
# Only remote-conversations gets HMR; others are static
nx serve remote-conversations

# Shell serves everything — all remotes are static (fastest startup)
nx serve shell

# Two remotes with HMR
nx serve shell --devRemotes=remote-conversations,remote-analytics
```

This is handled entirely by the MF dev server plugin and continuous task infrastructure — no custom scripting needed.

### CI-Only Continuous Tasks

In CI, E2E tests need a server but not the TUI. NX automatically disables the TUI in non-interactive environments. The pipeline works identically:

```yaml
# .github/workflows/e2e.yml
- name: E2E tests
  run: nx affected -t e2e
  # NX starts serve (continuous) for each affected E2E project,
  # runs Playwright, then terminates the servers
```

NX terminates all continuous tasks when the non-continuous dependent task completes — no orphaned server processes in CI.

## Testing

Validate continuous task configuration by checking that serve targets are correctly flagged and E2E targets have the right dependencies:

```typescript
// tools/tests/continuous-tasks.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect, beforeAll } from 'vitest';

interface TargetConfig {
  continuous?: boolean;
  dependsOn?: Array<string | { target: string; projects?: string | string[] }>;
  cache?: boolean;
}

describe('Continuous Tasks Configuration', () => {
  let projectTargets: Record<string, Record<string, TargetConfig>>;

  beforeAll(async () => {
    const graph = await createProjectGraphAsync();
    projectTargets = Object.fromEntries(
      Object.entries(graph.nodes).map(([name, node]) => [
        name,
        (node.data as { targets: Record<string, TargetConfig> }).targets,
      ])
    );
  });

  it('all serve targets are marked continuous', () => {
    for (const [name, targets] of Object.entries(projectTargets)) {
      const serve = targets['serve'];
      if (!serve) continue;
      expect(
        serve.continuous,
        `${name}:serve must be continuous`
      ).toBe(true);
    }
  });

  it('no continuous target has cache enabled', () => {
    for (const [name, targets] of Object.entries(projectTargets)) {
      for (const [targetName, config] of Object.entries(targets)) {
        if (!config.continuous) continue;
        expect(
          config.cache,
          `${name}:${targetName} is continuous but has cache enabled`
        ).not.toBe(true);
      }
    }
  });

  it('E2E projects depend on a serve target', () => {
    const e2eProjects = Object.entries(projectTargets)
      .filter(([name]) => name.endsWith('-e2e'));

    for (const [name, targets] of e2eProjects) {
      const e2e = targets['e2e'];
      if (!e2e) continue;
      const deps = JSON.stringify(e2e.dependsOn ?? []);
      expect(
        deps.includes('serve'),
        `${name}:e2e should depend on a serve target`
      ).toBe(true);
    }
  });

  it('storybook targets are marked continuous', () => {
    for (const [name, targets] of Object.entries(projectTargets)) {
      const storybook = targets['storybook'];
      if (!storybook) continue;
      expect(
        storybook.continuous,
        `${name}:storybook must be continuous`
      ).toBe(true);
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/continuous-tasks.spec.ts
```

## Related Topics

- [4. Task pipelines](./004-task-pipelines.md) — `dependsOn`, `inputs`, `outputs` are the foundation that continuous tasks extend
- [5. nx affected](./005-nx-affected.md) — `nx affected -t e2e` leverages continuous tasks to start servers for E2E testing
- 7. Terminal UI (TUI) — the multi-task log viewer that makes continuous task output manageable
- 80. Continuous tasks + Rspack MF — `nx serve remote` serving shell automatically — the MFE-specific continuous task workflow
- 79. `NxModuleFederationDevServerPlugin` and `NxModuleFederationSSRDevServerPlugin` — the plugins that wire shell/remote serve dependencies
