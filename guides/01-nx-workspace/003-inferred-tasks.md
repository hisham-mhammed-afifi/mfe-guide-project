# 3. Inferred Tasks — Automatic Target Detection Without Explicit Config

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, Rspack, Vitest, Playwright, ESLint | **Last verified:** Angular 21 / NX 22

## Overview

Inferred tasks let NX plugins automatically detect tooling configuration files (e.g. `webpack.config.ts`, `vite.config.ts`, `eslint.config.mjs`) and register runnable targets without you writing a single line of `project.json` executor config. In an MFE workspace with a shell, multiple remotes, dozens of libraries, Storybook hosts, and E2E projects, inferred tasks eliminate hundreds of lines of duplicated target configuration and keep cache settings accurate by reading them from the tool's own config.

## Core Concepts

Before NX 18 (Project Crystal), every target in every project required an explicit entry in `project.json` — an executor, options, and cache configuration. A workspace with 30 projects and 5 targets each meant 150 manually maintained target blocks, most of them identical. Inferred tasks invert the model: the plugin reads the tool's own configuration file and derives everything NX needs.

The inference process follows a two-step pattern. First, the plugin declares a glob pattern describing which files it cares about — for example, `@nx/rspack` looks for `rspack.config.{js,ts,mjs}` files. NX scans the workspace and hands matching files to the plugin. Second, the plugin's `createNodesV2` function reads each configuration file and returns a set of targets with their names, commands, cache settings, inputs, outputs, and task dependencies.

Five properties are inferred per target:

1. **Command** — how the tool is invoked (e.g. `rspack build` or `vitest run`).
2. **Cacheability** — whether the task result can be stored and replayed. Build targets are cacheable; serve targets are not.
3. **Inputs** — the file sets NX hashes to compute a cache key. A Vitest plugin infers that source files and test files are inputs.
4. **Outputs** — the directories NX stores when caching. The Rspack plugin reads `output.path` from the config and records it.
5. **Task dependencies** — upstream tasks that must complete first. The Angular plugin infers that `build` depends on `^build` (build dependencies first).

Plugin registration happens in `nx.json` inside the `plugins` array. Each entry can be a bare string (plugin name) or an object with `plugin`, `options`, `include`, and `exclude` fields. The `include`/`exclude` fields accept glob patterns that scope which configuration files trigger inference — critical in MFE workspaces where different apps use different bundlers.

When multiple plugins infer a target with the same name, the last plugin in the array wins. This matters when `@nx/webpack` and `@nx/rspack` both try to infer a `build` target — you must scope them with `include` to avoid collisions.

Configuration precedence for any target follows a three-tier hierarchy:

1. **Inferred config** — the baseline from the plugin (lowest priority).
2. **`targetDefaults` in `nx.json`** — workspace-wide overrides applied across all projects that match.
3. **Project-level `project.json` or `package.json`** — per-project overrides (highest priority).

This layering means you only write config for the exceptions. A remote that needs a custom `publicPath` overrides just that one option in its `project.json`; everything else is inferred.

To inspect what NX has inferred for any project, run `nx show project <name> --web`. This opens a detail view showing every target, its source (which plugin inferred it or which config file defined it), and the resolved options including cache settings.

## Implementation

### Plugin Registration in `nx.json`

A production MFE workspace uses multiple plugins scoped by project type:

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
  "plugins": [
    {
      "plugin": "@nx/angular/plugin",
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve",
        "testTargetName": "test"
      }
    },
    {
      "plugin": "@nx/rspack/plugin",
      "include": ["apps/shell/**/*", "apps/remote-*/**/*"],
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve"
      }
    },
    {
      "plugin": "@nx/eslint/plugin",
      "options": {
        "targetName": "lint"
      }
    },
    {
      "plugin": "@nx/playwright/plugin",
      "include": ["apps/*-e2e/**/*"],
      "options": {
        "targetName": "e2e"
      }
    },
    {
      "plugin": "@nx/storybook/plugin",
      "include": ["libs/**/ui-*/**/*"],
      "options": {
        "buildStorybookTargetName": "build-storybook",
        "serveStorybookTargetName": "storybook"
      }
    }
  ]
}
```

Key decisions in this configuration:

- `@nx/rspack/plugin` is scoped to `apps/shell/**/*` and `apps/remote-*/**/*` so it only infers build/serve for MFE apps, not for libraries.
- `@nx/playwright/plugin` is scoped to `apps/*-e2e/**/*` to avoid false matches.
- `@nx/storybook/plugin` is scoped to `ui-*` libraries — only presentational component libraries get Storybook targets.

### Inspecting Inferred Targets

```bash
# View all resolved targets for the shell app
nx show project shell --web

# Same output in JSON for scripting
nx show project shell --json

# List all projects that have a 'build' target (inferred or explicit)
nx show projects --with-target build
```

The JSON output includes a `metadata.targetGroups` object that maps each target to the plugin or config file that created it — invaluable for debugging which plugin owns a target.

### Overriding Inferred Settings Globally

Use `targetDefaults` in `nx.json` to adjust inferred values across all projects without touching individual configs:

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
    },
    "e2e": {
      "dependsOn": ["build"],
      "cache": true
    }
  }
}
```

These values merge with the plugin-inferred values. If the `@nx/rspack/plugin` infers `"cache": true` for `build` and you also set `"cache": true` in `targetDefaults`, the result is the same — no conflict. If you set `"cache": false` in `targetDefaults`, it overrides the plugin.

### Per-Project Override

When a single remote needs a non-standard configuration — for example, a legacy remote still using Webpack while all others use Rspack — override at the project level:

```json
{
  "name": "remote-legacy-widget",
  "sourceRoot": "apps/remote-legacy-widget/src",
  "projectType": "application",
  "tags": ["scope:widget", "type:app"],
  "targets": {
    "build": {
      "executor": "@nx/webpack:webpack",
      "options": {
        "outputPath": "dist/apps/remote-legacy-widget",
        "main": "apps/remote-legacy-widget/src/main.ts",
        "tsConfig": "apps/remote-legacy-widget/tsconfig.app.json",
        "webpackConfig": "apps/remote-legacy-widget/webpack.config.ts"
      }
    }
  }
}
```

This project-level target completely replaces the inferred `build` target. The remaining targets (`lint`, `test`) are still inferred from the relevant plugins.

### Migrating an Existing Workspace to Inferred Tasks

```bash
# Run the migration generator — it prompts for which plugins to convert
nx g convert-to-inferred

# Or target a specific plugin
nx g @nx/rspack:convert-to-inferred
nx g @nx/eslint:convert-to-inferred
nx g @nx/playwright:convert-to-inferred
```

The generator removes executor entries from `project.json`, adds the plugin to `nx.json`, and moves configuration values that were in `project.json` options back into the tool's own config file (e.g. `rspack.config.ts`). After migration, verify each target:

```bash
nx run shell:build
nx run shell:serve
nx run shared-types:lint
nx run shell-e2e:e2e
```

## NX Monorepo Integration

In the MFE workspace, inferred tasks map to specific file patterns:

| Plugin | Config file detected | Targets inferred | Location |
|--------|---------------------|-----------------|----------|
| `@nx/angular/plugin` | `angular.json` or Angular-specific files | `build`, `serve`, `test` | `apps/shell/`, `apps/remote-*/` |
| `@nx/rspack/plugin` | `rspack.config.ts` | `build`, `serve`, `preview` | `apps/shell/`, `apps/remote-*/` |
| `@nx/eslint/plugin` | `eslint.config.mjs` | `lint` | Every project with an ESLint config |
| `@nx/playwright/plugin` | `playwright.config.ts` | `e2e` | `apps/*-e2e/` |
| `@nx/storybook/plugin` | `.storybook/main.ts` | `storybook`, `build-storybook` | `libs/**/ui-*/` |

Generator commands create the config files that trigger inference:

```bash
# Generate a new remote — rspack.config.ts is created automatically
nx generate @nx/angular:remote remote-knowledge-base \
  --host=shell \
  --bundler=rspack \
  --style=scss \
  --standalone

# The new remote immediately has build, serve, lint, test targets
# without any explicit project.json target entries
nx show project remote-knowledge-base --json
```

The project's `project.json` after generation with inferred tasks is minimal:

```json
{
  "name": "remote-knowledge-base",
  "sourceRoot": "apps/remote-knowledge-base/src",
  "projectType": "application",
  "tags": ["scope:knowledge-base", "type:app"]
}
```

All targets are inferred from the config files the generator created.

## Multi-Brand Considerations

Inferred tasks are brand-agnostic — the same `rspack.config.ts` builds the shell for WideBot, Hulul, and AQL because brand resolution happens at runtime (reading `window.location.hostname`), not at build time. No per-brand build targets are needed.

However, if you introduce build-time token compilation (e.g. generating optimised CSS per brand with Style Dictionary), you would add a custom target in the shell's `project.json`:

```json
{
  "targets": {
    "build-tokens": {
      "command": "node tools/build-tokens.mjs",
      "inputs": [
        "{workspaceRoot}/libs/shared/ui-tokens/src/**/*.json"
      ],
      "outputs": [
        "{workspaceRoot}/libs/shared/ui-tokens/src/lib/tokens.widebot.css",
        "{workspaceRoot}/libs/shared/ui-tokens/src/lib/tokens.hulul.css",
        "{workspaceRoot}/libs/shared/ui-tokens/src/lib/tokens.aql.css"
      ],
      "cache": true
    }
  }
}
```

This custom target coexists with all inferred targets. You can wire it into the pipeline:

```json
{
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build", "build-tokens"]
    }
  }
}
```

Now the shell's `build` depends on `build-tokens` completing first, ensuring fresh CSS tokens are available before the Rspack build bundles them.

## Common Pitfalls

**1. Two plugins inferring the same target name without `include` scoping**

If both `@nx/webpack/plugin` and `@nx/rspack/plugin` are registered without `include` patterns, and a project has both `webpack.config.ts` and `rspack.config.ts` (unlikely but possible during migration), the last plugin in the array silently overrides the first. The `build` command runs with the wrong bundler. Always scope plugins:

```json
{
  "plugins": [
    {
      "plugin": "@nx/webpack/plugin",
      "include": ["apps/remote-legacy-*/**/*"]
    },
    {
      "plugin": "@nx/rspack/plugin",
      "include": ["apps/shell/**/*", "apps/remote-conversations/**/*"]
    }
  ]
}
```

**2. Config file naming breaks inference**

Plugins look for specific filenames. `@nx/rspack/plugin` expects `rspack.config.{js,ts,mjs}`. Naming your file `rspack.custom.config.ts` or `config/rspack.ts` means the plugin never finds it and no targets are inferred. The project appears to have no `build` target. Always use the canonical filename in the project root.

**3. `nx reset` required after local plugin changes**

When developing a custom inference plugin (a local workspace plugin), NX caches the plugin's output in the daemon. Changing the plugin code does not invalidate this cache automatically. You must run `nx reset` after every plugin change during development, or the daemon serves stale inferred targets.

```bash
nx reset
nx show project shell --json  # now reflects updated inference
```

**4. Inferred `outputs` mismatch with actual build output**

If the Rspack config uses a dynamic `output.path` (e.g. based on an environment variable), the plugin may infer the wrong output directory. Cache restoration then writes files to the wrong location. Verify inferred outputs match reality:

```bash
nx show project shell --json | grep -A5 '"outputs"'
```

If wrong, override in `project.json`:

```json
{
  "targets": {
    "build": {
      "outputs": ["{workspaceRoot}/dist/apps/shell"]
    }
  }
}
```

**5. Legacy `useInferencePlugins: false` blocking adoption**

Workspaces that upgraded through NX 17 → 18 → 22 may have `"useInferencePlugins": false` in `nx.json`. This flag disables all plugin-based inference. New projects generated with `nx generate` will have full executor configs in `project.json` instead of relying on inference. Remove the flag and run `nx g convert-to-inferred` to adopt the modern pattern:

```json
{
  "useInferencePlugins": true
}
```

## Advanced Patterns

### Custom Inference Plugin for MFE Manifest Validation

You can create a workspace-local plugin that infers a `validate-manifest` target for any project that contains a `manifest.json`. This ensures every MFE app validates its remote manifest as a cacheable task:

```typescript
// tools/plugins/manifest-validate-plugin.ts
import { CreateNodesV2, CreateNodesResultV2, TargetConfiguration } from '@nx/devkit';
import { existsSync } from 'node:fs';
import { dirname, join } from 'node:path';

export const createNodesV2: CreateNodesV2 = [
  '**/manifest.json',
  async (configFiles, _opts, context): Promise<CreateNodesResultV2> => {
    return configFiles.map((configFile) => {
      const projectRoot = dirname(configFile);
      const projectJsonPath = join(context.workspaceRoot, projectRoot, 'project.json');

      if (!existsSync(projectJsonPath)) {
        return [configFile, {}];
      }

      const validateTarget: TargetConfiguration = {
        command: `node tools/scripts/validate-manifest.mjs ${configFile}`,
        cache: true,
        inputs: [
          `{projectRoot}/manifest.json`,
          '{workspaceRoot}/tools/scripts/validate-manifest.mjs',
        ],
        outputs: [],
        metadata: {
          description: 'Validate MFE manifest against deployed remotes',
          technologies: ['module-federation'],
        },
      };

      return [
        configFile,
        {
          projects: {
            [projectRoot]: {
              targets: {
                'validate-manifest': validateTarget,
              },
            },
          },
        },
      ];
    });
  },
];
```

Register in `nx.json`:

```json
{
  "plugins": [
    "./tools/plugins/manifest-validate-plugin.ts"
  ]
}
```

Now every app with a `manifest.json` automatically has a `validate-manifest` target:

```bash
nx run shell:validate-manifest
nx affected -t validate-manifest
```

The target is cached — if `manifest.json` has not changed, validation is skipped. This pattern scales to any custom tooling your MFE platform needs: token generation, OpenAPI codegen, translation extraction.

## Testing

Verify that inferred tasks are correctly detected and configured using a Vitest spec that queries the project graph:

```typescript
// tools/tests/inferred-tasks.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect, beforeAll } from 'vitest';

describe('Inferred Tasks', () => {
  let projects: Record<string, { targets: Record<string, unknown> }>;

  beforeAll(async () => {
    const graph = await createProjectGraphAsync();
    projects = Object.fromEntries(
      Object.entries(graph.nodes).map(([name, node]) => [
        name,
        { targets: (node.data as { targets: Record<string, unknown> }).targets },
      ])
    );
  });

  it('shell has build, serve, lint, and test targets', () => {
    const shellTargets = Object.keys(projects['shell']?.targets ?? {});
    expect(shellTargets).toContain('build');
    expect(shellTargets).toContain('serve');
    expect(shellTargets).toContain('lint');
    expect(shellTargets).toContain('test');
  });

  it('every remote app has a build target', () => {
    const remotes = Object.entries(projects)
      .filter(([name]) => name.startsWith('remote-') && !name.endsWith('-e2e'));

    expect(remotes.length).toBeGreaterThan(0);

    for (const [name, project] of remotes) {
      expect(
        Object.keys(project.targets),
        `Remote "${name}" is missing a build target — check rspack.config.ts exists`
      ).toContain('build');
    }
  });

  it('E2E projects have an e2e target', () => {
    const e2eProjects = Object.entries(projects)
      .filter(([name]) => name.endsWith('-e2e'));

    for (const [name, project] of e2eProjects) {
      expect(
        Object.keys(project.targets),
        `E2E project "${name}" is missing an e2e target — check playwright.config.ts exists`
      ).toContain('e2e');
    }
  });

  it('UI libraries have storybook targets', () => {
    const uiLibs = Object.entries(projects)
      .filter(([name]) => name.includes('-ui-'));

    for (const [name, project] of uiLibs) {
      const targets = Object.keys(project.targets);
      expect(
        targets.includes('storybook') || targets.includes('build-storybook'),
        `UI lib "${name}" is missing Storybook targets — check .storybook/main.ts exists`
      ).toBe(true);
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/inferred-tasks.spec.ts
```

This test catches configuration drift — if someone renames a config file or removes a plugin entry, the test fails before CI wastes time on missing targets.

## Related Topics

- [1. Workspace structure](./001-workspace-structure.md) — the `nx.json` configuration where plugins are registered
- 4. Task pipelines: `dependsOn`, `inputs`, `outputs`, `namedInputs` — the properties that inferred tasks populate automatically
- 13. Custom executors and generators — building explicit executors for cases where inference is not sufficient
- 14. Crystal plugin system — the inference API (`createNodesV2`) for writing smart custom plugins
- 12. Bundler selection per app — how `@nx/rspack/plugin` and `@nx/webpack/plugin` are scoped to different apps
