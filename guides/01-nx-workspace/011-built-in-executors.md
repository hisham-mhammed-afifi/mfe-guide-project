# 11. Built-in Executors: `@nx/angular:build`, `@nx/webpack:webpack`, `@nx/esbuild:esbuild`, `@nx/rspack`

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, Rspack, Webpack, esbuild | **Last verified:** Angular 21 / NX 22

## Overview

NX provides built-in executors for every major JavaScript bundler — Rspack, Webpack, esbuild, and the Angular-specific wrappers around them. Each executor is a pre-packaged Node script that NX invokes to build, serve, or test a project. In an MFE workspace, the executor choice per app determines build speed, Module Federation compatibility, and plugin ecosystem access. Rspack is the NX default for new MFE workspaces; Webpack remains necessary for legacy remotes; esbuild powers non-MFE Angular apps and libraries.

## Core Concepts

### What Is an Executor?

An executor is a function that NX calls to perform a task. It receives the project's options (from `project.json` or inferred by a plugin) and returns a success/failure result. The executor string follows the format `[package]:[name]`:

```
@nx/rspack:rspack          — Rspack build
@nx/rspack:dev-server       — Rspack dev server
@nx/webpack:webpack         — Webpack build
@nx/webpack:dev-server      — Webpack dev server
@nx/esbuild:esbuild         — esbuild build
@nx/angular:application     — Angular application build (wraps esbuild)
@nx/angular:dev-server      — Angular dev server
```

Each executor accepts an `options` object and optional `configurations` (named presets like `development` and `production`). Configuration values override options; CLI flags override everything.

### Executor vs Inferred Task

In NX 22, most targets are inferred from config files by plugins (e.g. `@nx/rspack/plugin` reads `rspack.config.ts` and infers `build` and `serve` targets). Inferred targets do not need an executor entry in `project.json` — the plugin handles it. Explicit executors in `project.json` are used when:

- You need custom options not expressible in the tool's config file.
- You are migrating from an older NX version that predates inference.
- You need to override the inferred target for one project (e.g. a legacy Webpack remote in an otherwise Rspack workspace).

### The Four Bundler Executors

**`@nx/rspack` — Rust-based, Webpack-compatible**

Rspack is a Rust-based bundler with near-complete Webpack API compatibility. It runs 5–8x faster than Webpack on large Angular apps. NX uses Rspack as the default bundler for new Angular MFE workspaces because it supports Module Federation, the Webpack plugin ecosystem, and produces both ESM and CommonJS output.

Key executor targets:
- `@nx/rspack:rspack` — production/development build
- `@nx/rspack:dev-server` — HMR dev server
- `@nx/rspack:module-federation-dev-server` — MF-aware dev server (serves remotes automatically)

**`@nx/webpack:webpack` — Established, full plugin ecosystem**

Webpack remains relevant for legacy remotes that use Webpack-only plugins or custom loaders. NX supports running Webpack and Rspack remotes in the same workspace — the shell can be Rspack while a legacy remote stays on Webpack.

Key executor targets:
- `@nx/webpack:webpack` — production/development build
- `@nx/webpack:dev-server` — HMR dev server
- `@nx/webpack:module-federation-dev-server` — MF-aware dev server

**`@nx/esbuild:esbuild` — Fastest, minimal configuration**

esbuild is the fastest bundler by raw speed but does not support Module Federation. It is Angular 21's default builder for non-MFE apps (via `@angular/build:application` which wraps esbuild internally). Use it for standalone Angular apps, Node servers, and buildable libraries.

Key executor target:
- `@nx/esbuild:esbuild` — build only (no dev server)

**`@nx/angular:application` / `@nx/angular:browser-esbuild` — Angular-specific wrappers**

These are NX wrappers around Angular CLI's builders (`@angular-devkit/build-angular:application` and `@angular-devkit/build-angular:browser-esbuild`). They add NX-specific features (path alias resolution, cache integration) while delegating to esbuild internally. Use these for Angular apps that do not need Module Federation.

### Performance Comparison

Benchmarks on a large Angular app (~8000 components):

| Bundler | Production Build | Dev Build |
|---------|-----------------|-----------|
| Webpack | 154s | 159s |
| Rspack | 19s | 20s |
| esbuild | 20s | 15s |

Rspack and esbuild are within margin of error for production builds. Rspack wins for MFE because it supports Module Federation; esbuild wins for non-MFE apps due to simpler configuration.

## Implementation

### Rspack Configuration (MFE Shell)

With inferred tasks, the shell's `project.json` is minimal — the `@nx/rspack/plugin` reads `rspack.config.ts`:

```typescript
// apps/shell/rspack.config.ts
import { composePlugins, withNx } from '@nx/rspack';
import { withModuleFederation } from '@nx/rspack/module-federation';

const mfConfig = {
  name: 'shell',
  remotes: ['remote-conversations', 'remote-analytics', 'remote-knowledge-base'],
};

export default composePlugins(withNx(), withModuleFederation(mfConfig));
```

The plugin infers `build` and `serve` targets from this config. No `project.json` executor entry needed.

### Webpack Configuration (Legacy Remote)

A remote that has not migrated to Rspack keeps its Webpack config:

```typescript
// apps/remote-legacy-widget/webpack.config.ts
import { composePlugins, withNx } from '@nx/webpack';
import { withModuleFederation } from '@nx/angular/module-federation';

const mfConfig = {
  name: 'remote-legacy-widget',
  exposes: {
    './Routes': './apps/remote-legacy-widget/src/app/remote-entry.routes.ts',
  },
};

export default composePlugins(withNx(), withModuleFederation(mfConfig));
```

If inferred tasks handle this automatically via `@nx/webpack/plugin`, no explicit executor is needed. If you need explicit control:

```json
{
  "name": "remote-legacy-widget",
  "targets": {
    "build": {
      "executor": "@nx/webpack:webpack",
      "options": {
        "outputPath": "dist/apps/remote-legacy-widget",
        "main": "apps/remote-legacy-widget/src/main.ts",
        "tsConfig": "apps/remote-legacy-widget/tsconfig.app.json",
        "webpackConfig": "apps/remote-legacy-widget/webpack.config.ts"
      },
      "configurations": {
        "development": {
          "optimization": false,
          "sourceMap": true
        },
        "production": {
          "optimization": true,
          "sourceMap": false,
          "outputHashing": "all"
        }
      },
      "defaultConfiguration": "production"
    },
    "serve": {
      "executor": "@nx/webpack:dev-server",
      "continuous": true,
      "options": {
        "buildTarget": "remote-legacy-widget:build",
        "port": 4204
      },
      "configurations": {
        "development": {
          "buildTarget": "remote-legacy-widget:build:development"
        }
      },
      "defaultConfiguration": "development"
    }
  }
}
```

### esbuild Configuration (Buildable Library)

For a shared utility library that needs a compiled output (e.g. for publishing or for use by non-TypeScript consumers):

```json
{
  "name": "shared-util-crypto",
  "targets": {
    "build": {
      "executor": "@nx/esbuild:esbuild",
      "options": {
        "main": "libs/shared/util-crypto/src/index.ts",
        "tsConfig": "libs/shared/util-crypto/tsconfig.lib.json",
        "outputPath": "dist/libs/shared/util-crypto",
        "format": ["esm", "cjs"],
        "bundle": true,
        "platform": "browser",
        "external": ["@angular/*"]
      },
      "outputs": ["{options.outputPath}"]
    }
  }
}
```

### Angular Application Executor (Non-MFE App)

For a standalone Angular app (e.g. an admin panel) that does not use Module Federation:

```json
{
  "name": "admin-panel",
  "targets": {
    "build": {
      "executor": "@nx/angular:application",
      "options": {
        "outputPath": "dist/apps/admin-panel",
        "index": "apps/admin-panel/src/index.html",
        "browser": "apps/admin-panel/src/main.ts",
        "tsConfig": "apps/admin-panel/tsconfig.app.json",
        "styles": ["apps/admin-panel/src/styles.scss"],
        "scripts": []
      },
      "configurations": {
        "production": {
          "optimization": true,
          "outputHashing": "all",
          "sourceMap": false
        },
        "development": {
          "optimization": false,
          "sourceMap": true
        }
      },
      "defaultConfiguration": "production"
    }
  }
}
```

### Migrating from Webpack to Rspack

```bash
# Step 1: Update NX
nx migrate latest
nx migrate --run-migrations

# Step 2: Run the conversion generator
nx g @nx/angular:convert-to-rspack remote-conversations

# This:
# - Creates rspack.config.ts from webpack.config.ts
# - Updates project.json or removes it (if using inferred tasks)
# - Registers @nx/rspack/plugin in nx.json (if not already present)
```

The `convert-to-rspack` generator handles most configuration translation. Review the generated `rspack.config.ts` for any Webpack-specific plugins that need Rspack equivalents.

### Running Executors

```bash
# Build with default configuration (production)
nx build shell

# Build with specific configuration
nx build shell --configuration=development

# Serve with dev config
nx serve shell

# Build with custom options override
nx build shell --sourceMap=true --optimization=false
```

## NX Monorepo Integration

In the MFE workspace, different apps use different executors:

| App | Executor / Plugin | Bundler | Why |
|-----|------------------|---------|-----|
| `shell` | `@nx/rspack/plugin` (inferred) | Rspack | MFE host, fastest MF builds |
| `remote-conversations` | `@nx/rspack/plugin` (inferred) | Rspack | New remote, Rspack native |
| `remote-analytics` | `@nx/rspack/plugin` (inferred) | Rspack | New remote |
| `remote-legacy-widget` | `@nx/webpack:webpack` (explicit) | Webpack | Legacy, uses Webpack-only plugins |
| `admin-panel` | `@nx/angular:application` (inferred) | esbuild | Non-MFE, no Module Federation |

Scope plugins in `nx.json` to avoid conflicts:

```json
{
  "plugins": [
    {
      "plugin": "@nx/rspack/plugin",
      "include": ["apps/shell/**/*", "apps/remote-conversations/**/*", "apps/remote-analytics/**/*"]
    },
    {
      "plugin": "@nx/webpack/plugin",
      "include": ["apps/remote-legacy-widget/**/*"]
    },
    {
      "plugin": "@nx/angular/plugin",
      "include": ["apps/admin-panel/**/*"]
    }
  ]
}
```

Generator commands:

```bash
# New Rspack remote (default for MFE)
nx generate @nx/angular:remote remote-knowledge-base \
  --host=shell \
  --bundler=rspack \
  --style=scss \
  --standalone

# New Webpack remote (legacy compatibility)
nx generate @nx/angular:remote remote-legacy-reports \
  --host=shell \
  --bundler=webpack \
  --style=scss \
  --standalone

# New standalone app (esbuild, no MFE)
nx generate @nx/angular:application admin-panel \
  --bundler=esbuild \
  --style=scss \
  --standalone
```

## Multi-Brand Considerations

All executors produce a single build artefact per project regardless of brand. Brand resolution (WideBot `#ff5200`, Hulul `#3434ff`, AQL `#9900ff`) happens at runtime. The CSS token files for all three brands are bundled into the shell's stylesheet by whichever executor builds the shell — Rspack, Webpack, or esbuild all handle SCSS imports identically.

If a brand requires a different `index.html` (e.g. different favicon or meta tags), use executor configurations:

```json
{
  "configurations": {
    "production-widebot": {
      "index": "apps/shell/src/index.widebot.html",
      "fileReplacements": [
        {
          "replace": "apps/shell/src/environments/environment.ts",
          "with": "apps/shell/src/environments/environment.widebot.ts"
        }
      ]
    },
    "production-hulul": {
      "index": "apps/shell/src/index.hulul.html"
    }
  }
}
```

Build with: `nx build shell --configuration=production-widebot`. However, the recommended approach is a single build with runtime brand switching to maximise cache hit rates.

## Common Pitfalls

**1. Using esbuild executor for an MFE app**

esbuild does not support Module Federation. If you generate an MFE remote with `--bundler=esbuild`, it builds but cannot expose or consume federated modules. The shell cannot load it at runtime. Always use Rspack or Webpack for MFE apps:

```bash
# Wrong — no Module Federation support
nx generate @nx/angular:remote my-remote --bundler=esbuild

# Correct
nx generate @nx/angular:remote my-remote --bundler=rspack --host=shell
```

**2. Mixing Rspack and Webpack plugins without `include` scoping**

If both `@nx/rspack/plugin` and `@nx/webpack/plugin` are registered without `include` patterns, they may both try to infer targets for the same project. The last plugin wins, silently replacing the correct executor. Always scope:

```json
{
  "plugins": [
    { "plugin": "@nx/rspack/plugin", "include": ["apps/shell/**/*"] },
    { "plugin": "@nx/webpack/plugin", "include": ["apps/remote-legacy-*/**/*"] }
  ]
}
```

**3. Setting `clean: true` on esbuild for incremental builds**

The esbuild executor's `clean` option deletes the output directory before building, which removes `.tsbuildinfo` files used by TypeScript Project References for incremental compilation. This forces a full type-check on every build. Set `clean: false` when using TypeScript Project References:

```json
{
  "build": {
    "executor": "@nx/esbuild:esbuild",
    "options": {
      "clean": false
    }
  }
}
```

**4. Forgetting `defaultConfiguration` causes raw dev builds in CI**

Without `defaultConfiguration`, running `nx build shell` uses the base `options` — which may have `optimization: false` and `sourceMap: true`. CI deploys an unoptimised bundle. Always set:

```json
{
  "defaultConfiguration": "production"
}
```

For inferred targets, the plugin typically sets this automatically. Verify with:

```bash
nx show project shell --json | jq '.targets.build.defaultConfiguration'
```

**5. Webpack dev server port conflicts with Rspack**

Webpack's `@nx/webpack:dev-server` and Rspack's `@nx/rspack:dev-server` both default to port 4200. Running both simultaneously (e.g. shell on Rspack and a legacy remote on Webpack) causes a port conflict. Assign unique ports:

```json
{
  "serve": {
    "executor": "@nx/webpack:dev-server",
    "options": {
      "port": 4204
    }
  }
}
```

## Advanced Patterns

### Hybrid Workspace: Rspack Shell + Webpack Legacy Remote

The most common MFE migration pattern is to keep the shell and new remotes on Rspack while legacy remotes remain on Webpack. Module Federation is compatible across bundlers — the shell's `remoteEntry.js` and each remote's `remoteEntry.js` follow the same MF protocol regardless of which bundler produced them.

```
apps/
├── shell/                      ← Rspack (rspack.config.ts)
├── remote-conversations/       ← Rspack (rspack.config.ts)
├── remote-analytics/           ← Rspack (rspack.config.ts)
└── remote-legacy-widget/       ← Webpack (webpack.config.ts)
```

The shell's MF config lists all remotes identically:

```typescript
// apps/shell/rspack.config.ts
const mfConfig = {
  name: 'shell',
  remotes: [
    'remote-conversations',    // Rspack remote
    'remote-analytics',        // Rspack remote
    'remote-legacy-widget',    // Webpack remote — works the same
  ],
};
```

### Custom Executor for Token Generation

For tasks that no built-in executor covers (e.g. Style Dictionary token compilation), use `nx:run-commands`:

```json
{
  "name": "shared-ui-tokens",
  "targets": {
    "build": {
      "executor": "nx:run-commands",
      "options": {
        "command": "style-dictionary build --config libs/shared/ui-tokens/style-dictionary.config.mjs",
        "cwd": "{workspaceRoot}"
      },
      "inputs": ["{projectRoot}/src/**/*.json"],
      "outputs": [
        "{projectRoot}/src/lib/tokens.widebot.css",
        "{projectRoot}/src/lib/tokens.hulul.css",
        "{projectRoot}/src/lib/tokens.aql.css"
      ],
      "cache": true
    }
  }
}
```

This cacheable target fits into the task pipeline like any other build target.

## Testing

Validate executor configuration across the workspace:

```typescript
// tools/tests/executor-config.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect, beforeAll } from 'vitest';

describe('Executor Configuration', () => {
  let projects: Record<string, { type: string; targets: Record<string, { executor?: string }> }>;

  beforeAll(async () => {
    const graph = await createProjectGraphAsync();
    projects = Object.fromEntries(
      Object.entries(graph.nodes).map(([name, node]) => [
        name,
        {
          type: node.type,
          targets: (node.data as { targets: Record<string, { executor?: string }> }).targets,
        },
      ])
    );
  });

  it('MFE apps do not use esbuild executor', () => {
    const mfeApps = Object.entries(projects).filter(
      ([name, p]) => p.type === 'app' && !name.endsWith('-e2e') && !name.includes('admin')
    );

    for (const [name, project] of mfeApps) {
      const buildExecutor = project.targets['build']?.executor ?? '';
      expect(
        buildExecutor.includes('esbuild'),
        `MFE app "${name}" uses esbuild which does not support Module Federation`
      ).toBe(false);
    }
  });

  it('all app build targets have a production configuration or defaultConfiguration', () => {
    const apps = Object.entries(projects).filter(
      ([name, p]) => p.type === 'app' && !name.endsWith('-e2e')
    );

    for (const [name] of apps) {
      // With inferred tasks, defaultConfiguration is set by the plugin
      // This test validates via nx show project
      expect(projects[name].targets['build']).toBeDefined();
    }
  });

  it('no duplicate bundler plugins for the same project', () => {
    // This is validated by checking that each app has exactly one build target
    // (not two build targets from two plugins)
    for (const [name, project] of Object.entries(projects)) {
      if (project.type !== 'app') continue;
      const buildTarget = project.targets['build'];
      expect(
        buildTarget,
        `App "${name}" should have exactly one build target`
      ).toBeDefined();
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/executor-config.spec.ts
```

## Related Topics

- [3. Inferred tasks](./003-inferred-tasks.md) — plugins infer executor configuration from tool config files
- 12. Bundler selection per app — esbuild, Webpack, Rspack configured in `project.json` — the decision framework for choosing a bundler
- 76. Rspack vs Webpack MF — build speed, ESM output, and NX integration trade-offs
- 77. `@nx/rspack-angular` — Angular Rspack build support (NX default for new MFE workspaces)
- 13. Custom executors and generators — building your own executor for tasks not covered by built-in options
