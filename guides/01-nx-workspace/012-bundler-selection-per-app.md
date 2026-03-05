# 12. Bundler Selection Per App — esbuild, Webpack, Rspack in project.json

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, esbuild, Rspack, Webpack, Module Federation | **Last verified:** Angular 21 / NX 22

## Overview

An NX workspace can run different bundlers for different applications in the same monorepo. Angular 21 defaults to esbuild for raw speed, but Module Federation requires either Rspack (NX's default for new MFE apps) or Webpack (legacy). Choosing the right bundler per app — shell, remotes, standalone tools — determines build speed, dev server responsiveness, and which features (HMR, MF, custom loaders) are available.

## Core Concepts

Angular 21 ships with the **application builder** (`@angular/build:application`), which uses esbuild for bundling and Vite for the dev server. This is the fastest option for standalone Angular apps — production builds that took 60+ seconds with Webpack now complete in under 20 seconds. However, esbuild has a fundamental limitation: it does not support Module Federation. There is no plugin architecture in esbuild that allows the runtime module sharing and remote entry negotiation that MFE architectures require.

**Rspack** is a Rust-based bundler that implements the Webpack API surface. NX adopted Rspack as the default bundler for Module Federation workspaces starting in NX 20. The `@nx/rspack-angular` package provides Angular-compatible executors that handle AOT compilation, stylesheet processing, and i18n — the same features the Webpack-based Angular CLI builder provides, but 5–8x faster. Rspack supports the full `ModuleFederationPlugin` API, including `exposes`, `remotes`, `shared` scope configuration, and dynamic remote loading. For new MFE apps in the platform, Rspack is the correct choice.

**Webpack** remains necessary for legacy remotes that depend on custom Webpack loaders or plugins with no Rspack equivalent. Common examples include specialised SVG loaders, WASM plugins, or proprietary asset transformers. NX supports Webpack via `@nx/angular:webpack-browser` (legacy) and `@nx/webpack:webpack` executors. Running Webpack alongside Rspack in the same workspace is fully supported — NX treats each project's executor independently.

The key decision matrix:

| App type | Bundler | Reason |
|----------|---------|--------|
| Shell (MFE host) | Rspack | Module Federation host, fast builds |
| Remote (MFE) | Rspack | Module Federation remote, fast builds |
| Standalone app (no MF) | esbuild | Fastest, no MF needed |
| Legacy remote with custom loaders | Webpack | Rspack-incompatible plugins |
| Library (buildable) | esbuild | Fastest for standalone output |

Each project declares its bundler through the executor field in `project.json` (or inferred via plugins). There is no workspace-level bundler setting — the choice is per-project, which is exactly what a mixed MFE workspace needs.

### Build Performance Comparison

Real-world benchmarks on a workspace with approximately 8,000 components show:

| Bundler | Production build | Dev server cold start | HMR update |
|---------|------------------|-----------------------|------------|
| Webpack | ~154s | ~45s | ~2s |
| Rspack | ~19s | ~8s | ~200ms |
| esbuild | ~20s | ~6s | ~150ms |

Rspack and esbuild are comparable in speed. The difference is feature set: esbuild cannot do Module Federation, Rspack can.

### How NX Resolves the Bundler

NX determines which bundler to use through the executor specified in the project's target configuration. When using inferred targets (Project Crystal), the installed plugin determines the executor:

- `@nx/rspack-angular` → infers Rspack-based `build` and `serve` targets
- `@angular/build` → infers esbuild-based targets
- `@nx/webpack` → infers Webpack-based targets

When multiple plugins could claim the same project, the `include` / `exclude` patterns in `nx.json` plugin configuration control which plugin wins. In a mixed workspace, you scope `@nx/rspack-angular` to MFE apps and let `@angular/build` handle everything else.

## Implementation

### Configuring Rspack for MFE Apps (Shell and Remotes)

Generate a new MFE remote with Rspack:

```bash
nx g @nx/angular:remote remote-analytics \
  --host=shell \
  --bundler=rspack \
  --standalone \
  --style=scss \
  --prefix=analytics
```

The generated `project.json` uses Rspack executors:

```json
{
  "name": "remote-analytics",
  "targets": {
    "build": {
      "executor": "@nx/rspack:rspack",
      "options": {
        "rspackConfig": "apps/remote-analytics/rspack.config.ts",
        "target": "web",
        "outputPath": "dist/apps/remote-analytics"
      },
      "configurations": {
        "production": {
          "optimization": true,
          "sourceMap": false,
          "extractLicenses": true
        },
        "development": {
          "optimization": false,
          "sourceMap": true
        }
      }
    },
    "serve": {
      "executor": "@nx/rspack:dev-server",
      "options": {
        "buildTarget": "remote-analytics:build:development",
        "port": 4201,
        "hmr": true
      }
    }
  }
}
```

The Rspack config file wires up Module Federation:

```typescript
// apps/remote-analytics/rspack.config.ts
import { composePlugins, withNx, withModuleFederation } from '@nx/rspack';
import { withAngular } from '@nx/rspack-angular';
import config from './module-federation.config';

export default composePlugins(
  withNx(),
  withAngular(),
  withModuleFederation(config)
);
```

```typescript
// apps/remote-analytics/module-federation.config.ts
import { ModuleFederationConfig } from '@nx/rspack/module-federation';

const config: ModuleFederationConfig = {
  name: 'remote-analytics',
  exposes: {
    './routes': './apps/remote-analytics/src/app/remote-entry/routes.ts',
  },
};

export default config;
```

### Configuring esbuild for Standalone Apps

For apps that do not participate in Module Federation — admin tools, internal dashboards, or standalone utilities:

```bash
nx g @nx/angular:application admin-panel \
  --bundler=esbuild \
  --standalone \
  --style=scss \
  --prefix=admin
```

The generated `project.json` uses the Angular application builder:

```json
{
  "name": "admin-panel",
  "targets": {
    "build": {
      "executor": "@angular/build:application",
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
          "budgets": [
            { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" }
          ],
          "outputHashing": "all"
        },
        "development": {
          "optimization": false,
          "sourceMap": true
        }
      }
    },
    "serve": {
      "executor": "@angular/build:dev-server",
      "options": {
        "buildTarget": "admin-panel:build:development"
      }
    }
  }
}
```

### Keeping a Legacy Webpack Remote

If a remote depends on a custom Webpack loader (e.g. a proprietary SVG sprite loader), keep it on Webpack while migrating the rest to Rspack:

```json
{
  "name": "remote-legacy",
  "targets": {
    "build": {
      "executor": "@nx/angular:webpack-browser",
      "options": {
        "outputPath": "dist/apps/remote-legacy",
        "index": "apps/remote-legacy/src/index.html",
        "main": "apps/remote-legacy/src/main.ts",
        "tsConfig": "apps/remote-legacy/tsconfig.app.json",
        "customWebpackConfig": {
          "path": "apps/remote-legacy/webpack.config.ts"
        },
        "styles": ["apps/remote-legacy/src/styles.scss"]
      }
    },
    "serve": {
      "executor": "@nx/angular:dev-server",
      "options": {
        "buildTarget": "remote-legacy:build:development",
        "port": 4205
      }
    }
  }
}
```

```typescript
// apps/remote-legacy/webpack.config.ts
import { withModuleFederationForAngular } from '@nx/angular/module-federation';
import config from './module-federation.config';

export default withModuleFederationForAngular(config);
```

A Rspack host can load remotes built with Webpack — Module Federation's runtime protocol is bundler-agnostic. The `remoteEntry.js` file uses the same container interface regardless of which bundler produced it.

### Migrating a Webpack App to Rspack

NX provides a migration generator:

```bash
nx g @nx/angular:convert-to-rspack remote-legacy
```

This generator:
1. Installs `@nx/rspack` and `@nx/rspack-angular` if not present.
2. Replaces `@nx/angular:webpack-browser` with `@nx/rspack:rspack` in `project.json`.
3. Generates an `rspack.config.ts` file from the existing `webpack.config.ts`.
4. Updates `serve` to use `@nx/rspack:dev-server`.
5. Migrates custom Webpack plugin calls to Rspack equivalents where possible.

Review the generated `rspack.config.ts` — custom loaders may need manual conversion. Rspack supports most Webpack loaders natively, but some Node.js-based loaders require the `experiments.rspackFuture.disableTransformByDefault` flag or a compatibility shim.

### Scoping Plugins in nx.json for Mixed Bundlers

When both `@nx/rspack-angular` and `@angular/build` are installed, configure plugin scoping to prevent conflicts:

```json
{
  "plugins": [
    {
      "plugin": "@nx/rspack-angular/plugin",
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve"
      },
      "include": [
        "apps/shell/**",
        "apps/remote-*/**"
      ]
    },
    {
      "plugin": "@angular/build",
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve"
      },
      "exclude": [
        "apps/shell/**",
        "apps/remote-*/**"
      ]
    }
  ]
}
```

The `include` / `exclude` patterns ensure each app is claimed by exactly one plugin. MFE apps use Rspack; everything else uses esbuild.

## NX Monorepo Integration

File paths in the workspace:

```
apps/
├── shell/
│   ├── project.json              ← executor: @nx/rspack:rspack
│   ├── rspack.config.ts
│   └── module-federation.config.ts
├── remote-conversations/
│   ├── project.json              ← executor: @nx/rspack:rspack
│   ├── rspack.config.ts
│   └── module-federation.config.ts
├── remote-legacy/
│   ├── project.json              ← executor: @nx/angular:webpack-browser
│   └── webpack.config.ts
└── admin-panel/
    └── project.json              ← executor: @angular/build:application
```

Generator commands:

```bash
# New MFE remote with Rspack (default for MF)
nx g @nx/angular:remote remote-billing --host=shell --bundler=rspack --standalone --style=scss

# New standalone app with esbuild
nx g @nx/angular:application internal-tool --bundler=esbuild --standalone --style=scss

# Convert existing Webpack app to Rspack
nx g @nx/angular:convert-to-rspack remote-conversations

# Build all apps — each uses its own bundler
nx run-many -t build --parallel=5
```

Build output paths in `nx.json` target defaults:

```json
{
  "targetDefaults": {
    "build": {
      "cache": true,
      "inputs": ["production", "^production"],
      "dependsOn": ["^build"]
    }
  }
}
```

Each project's `outputs` are declared in its own `project.json` — NX caches them regardless of which bundler produced them.

## Multi-Brand Considerations

Bundler selection is brand-agnostic — WideBot, Hulul, and AQL all build with the same bundler per app. Brand differentiation happens at runtime through CSS custom properties and the `data-brand` attribute, not at build time. This means:

- One `shell:build` produces one artefact that serves all three brands. The Rspack build includes all three token CSS files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`) as part of the output.
- No per-brand build configurations like `build:widebot` or `build:hulul`. This maximises cache hit rates (one hash per project, not three).
- The `data-brand` attribute on `<html>` selects the active token set at runtime. Whether the app was built with Rspack, Webpack, or esbuild does not affect brand resolution.

If a specific brand requires a custom asset pipeline (e.g. AQL uses a proprietary icon font loader), that is a reason to keep that remote on Webpack — not to create a separate brand-specific build target. The loader processes all brand assets in a single build pass.

## Common Pitfalls

**1. Using esbuild for an MFE app and wondering why Module Federation fails**

esbuild does not support Module Federation — there is no plugin API for it. If you generate an app with `--bundler=esbuild` and then try to add `module-federation.config.ts`, the build silently ignores the MF config. The app builds as a standalone bundle with no remote entry file.

```bash
# Wrong — this app cannot participate in Module Federation
nx g @nx/angular:application shell --bundler=esbuild
```

```bash
# Correct — use rspack for MFE apps
nx g @nx/angular:application shell --bundler=rspack
```

**2. Running `convert-to-rspack` without checking custom Webpack loaders**

The migration generator converts standard Webpack configuration but cannot automatically convert every custom loader. If a Webpack config uses `svg-sprite-loader`, `worker-loader`, or a custom plugin with Webpack-specific compiler hooks, the generated `rspack.config.ts` compiles but produces incorrect output at runtime.

Before migrating, audit custom loaders:

```bash
# Find custom loader references in webpack configs
grep -r "loader:" apps/*/webpack.config.ts
```

Check each loader against [Rspack's loader compatibility list](https://rspack.dev). Migrate loaders one at a time and verify output before converting the full project.

**3. Two plugins claiming the same project in nx.json**

If both `@nx/rspack-angular/plugin` and `@angular/build` are registered without `include`/`exclude` scoping, both try to infer targets for the same project. NX resolves this by using the first plugin in the array, but the "losing" plugin may still add partial targets, causing confusing duplicate target warnings or incorrect executor selection.

```json
{
  "plugins": [
    { "plugin": "@nx/rspack-angular/plugin" },
    { "plugin": "@angular/build" }
  ]
}
```

Fix by adding explicit scoping as shown in the Implementation section. Every app should be claimed by exactly one bundler plugin.

**4. Expecting Webpack dev server speed after migrating one remote to Rspack**

Migrating a single remote to Rspack improves that remote's build time, but the shell's dev server speed is bottlenecked by the slowest remote in `devRemotes`. If the shell still loads three Webpack remotes and one Rspack remote, the overall `nx serve shell` time is dominated by the Webpack remotes.

Prioritise migrating all remotes listed in `devRemotes` first. Remotes loaded statically (from pre-built bundles) do not affect dev server startup time regardless of their bundler.

**5. Mixing `@nx/angular:webpack-browser` and `@nx/webpack:webpack` executors**

NX has two Webpack executors for Angular. `@nx/angular:webpack-browser` is the Angular-aware executor that handles AOT, styles, and i18n. `@nx/webpack:webpack` is the generic Webpack executor for non-Angular projects. Using the generic executor for an Angular app skips AOT compilation and produces a broken build.

```json
{
  "build": {
    "executor": "@nx/webpack:webpack"
  }
}
```

Always use `@nx/angular:webpack-browser` for Angular apps that must stay on Webpack.

## Advanced Patterns

### Hybrid Workspace: Three Bundlers, One Task Pipeline

A mature MFE workspace may legitimately run all three bundlers. The shell and active remotes use Rspack, a legacy remote stays on Webpack, and internal tools use esbuild. NX's task pipeline treats them uniformly:

```json
{
  "targetDefaults": {
    "build": {
      "cache": true,
      "inputs": ["production", "^production"],
      "dependsOn": ["^build"],
      "outputs": ["{options.outputPath}"]
    }
  }
}
```

Each project's `build` target has different `executor` and `options`, but the caching, dependency ordering, and affected analysis work identically. `nx affected -t build` builds only changed projects — using Rspack for some, esbuild for others, Webpack for the rest — without the developer knowing or caring which bundler runs where.

To verify which bundler each project uses:

```typescript
// tools/scripts/audit-bundlers.ts
import { execSync } from 'node:child_process';

interface ProjectConfig {
  targets?: {
    build?: {
      executor?: string;
    };
  };
}

const projects = JSON.parse(
  execSync('nx show projects --json', { encoding: 'utf-8' })
) as string[];

for (const project of projects) {
  const config = JSON.parse(
    execSync(`nx show project ${project} --json`, { encoding: 'utf-8' })
  ) as ProjectConfig;

  const executor = config.targets?.build?.executor ?? 'none';
  const bundler =
    executor.includes('rspack') ? 'Rspack' :
    executor.includes('webpack') ? 'Webpack' :
    executor.includes('build:application') || executor.includes('esbuild') ? 'esbuild' :
    'unknown';

  console.log(`${project}: ${bundler} (${executor})`);
}
```

Run with:

```bash
npx tsx tools/scripts/audit-bundlers.ts
```

### Gradual Migration Strategy

Migrate remotes from Webpack to Rspack one at a time, verifying Module Federation interop at each step:

1. Pick the simplest remote (fewest custom loaders).
2. Run `nx g @nx/angular:convert-to-rspack <remote>`.
3. Build the remote: `nx build <remote>`.
4. Serve the shell with the migrated remote in `devRemotes`: `nx serve shell`.
5. Verify the remote loads correctly in the shell.
6. Run E2E tests for routes that load the remote.
7. Repeat for the next remote.

Keep the shell as the last migration — it has the most complex configuration (host config, shared scope, dynamic remote loading). All remotes should be on Rspack before the shell migrates.

## Testing

Validate that each app uses the expected bundler and that the build produces the correct output:

```typescript
// tools/tests/bundler-selection.spec.ts
import { execSync } from 'node:child_process';
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

interface ProjectConfig {
  targets?: {
    build?: {
      executor?: string;
      options?: {
        outputPath?: string;
      };
    };
  };
}

describe('Bundler Selection', () => {
  const getProjectConfig = (name: string): ProjectConfig =>
    JSON.parse(
      execSync(`nx show project ${name} --json`, { encoding: 'utf-8' })
    );

  it('shell uses Rspack executor', () => {
    const config = getProjectConfig('shell');
    expect(config.targets?.build?.executor).toContain('rspack');
  });

  it('MFE remotes use Rspack executor', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const remotes = projects.filter((p) => p.startsWith('remote-'));
    for (const remote of remotes) {
      const config = getProjectConfig(remote);
      const executor = config.targets?.build?.executor ?? '';
      expect(
        executor.includes('rspack') || executor.includes('webpack'),
        `${remote} should use Rspack or Webpack (MF-capable), got: ${executor}`
      ).toBe(true);
    }
  });

  it('MFE apps have module-federation.config.ts', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const mfeApps = projects.filter(
      (p) => p === 'shell' || p.startsWith('remote-')
    );

    for (const app of mfeApps) {
      const config = getProjectConfig(app);
      const executor = config.targets?.build?.executor ?? '';
      if (executor.includes('rspack') || executor.includes('webpack')) {
        const root = `apps/${app}`;
        const hasMfConfig =
          existsSync(join(root, 'module-federation.config.ts')) ||
          existsSync(join(root, 'module-federation.config.js'));
        expect(
          hasMfConfig,
          `${app} uses MF-capable bundler but missing module-federation.config`
        ).toBe(true);
      }
    }
  });

  it('standalone apps do not have MF config', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const standalone = projects.filter(
      (p) => !p.startsWith('remote-') && p !== 'shell' && !p.startsWith('shared-')
    );

    for (const app of standalone) {
      const config = getProjectConfig(app);
      const executor = config.targets?.build?.executor ?? '';
      if (executor.includes('esbuild') || executor.includes('build:application')) {
        const hasMfConfig = existsSync(
          join(`apps/${app}`, 'module-federation.config.ts')
        );
        expect(
          hasMfConfig,
          `${app} uses esbuild but has MF config — esbuild cannot do Module Federation`
        ).toBe(false);
      }
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/bundler-selection.spec.ts
```

## Related Topics

- [3. Inferred tasks (Project Crystal)](./003-inferred-tasks.md) — how NX auto-detects bundler targets from installed plugins
- [11. Built-in executors](./011-built-in-executors.md) — the executor packages (`@nx/rspack`, `@nx/webpack`, `@angular/build`) that implement bundler integration
- 41. Module Federation with Rspack — detailed Rspack MF host/remote configuration
- 42. Module Federation with Webpack — legacy Webpack MF setup for remotes that cannot migrate
- 80. Continuous tasks + Rspack MF — dev server orchestration with Rspack-based Module Federation
