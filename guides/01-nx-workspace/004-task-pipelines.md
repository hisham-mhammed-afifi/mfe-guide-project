# 4. Task Pipelines: `dependsOn`, `inputs`, `outputs`, `namedInputs`

> **Domain:** NX 22 Workspace | **Stack:** NX 22, Angular 21, Rspack, Vitest, Playwright | **Last verified:** Angular 21 / NX 22

## Overview

Task pipelines define the execution order, cache boundaries, and data flow between targets in an NX workspace. In an MFE platform where the shell depends on shared libraries and remotes depend on the same shared libraries, correct pipeline configuration determines whether builds run in the right order, whether cache keys capture the right file changes, and whether CI finishes in minutes instead of hours. The four primitives — `dependsOn`, `inputs`, `outputs`, and `namedInputs` — are the levers that control all of this.

## Core Concepts

When you run `nx build shell`, NX does not simply execute the build. It first constructs a **task graph** by walking the project graph and applying `dependsOn` rules to determine which other tasks must complete first. It then computes a **hash** for each task from the declared `inputs`. If the hash matches a cached result, NX restores the cached `outputs` and skips execution. If no cache exists, NX runs the task, stores the `outputs`, and records the hash.

### `dependsOn` — Execution Order

The `dependsOn` array declares which tasks must complete before a given target starts. It supports three reference patterns:

- **`"^build"`** — the caret (`^`) means "run this target on all upstream project dependencies first." When `shell` depends on `shared-types` in the project graph, `"dependsOn": ["^build"]` means NX builds `shared-types` before building `shell`.
- **`"prebuild"`** — no prefix means "run this target on the same project first." If `shell` has both `prebuild` and `build` targets, `"dependsOn": ["prebuild"]` on `build` ensures `prebuild` completes first.
- **Object form** — `{ "target": "build", "projects": "dependencies", "params": "forward" }` gives fine-grained control. The `projects` field accepts `"self"`, `"dependencies"`, or explicit project names. The `params` field controls whether CLI arguments are forwarded to the dependency (`"forward"`) or ignored (`"ignore"`, default).

Since NX 19.5, **wildcards** are supported: `"build-*"` matches `build-css` and `build-js` on the current project; `"^build-*"` matches them on dependencies.

**Continuous tasks** (NX 21+) are long-running processes like `serve`. A one-shot task like `e2e` can depend on `serve` only if `serve` is marked `"continuous": true` — this tells NX to start the dependent task without waiting for the continuous task to exit.

### `inputs` — Cache Key Computation

Inputs define every factor that affects a task's output. When any input changes, the cache hash changes and NX re-runs the task. Input types include:

- **File sets** — `"{projectRoot}/**/*"` hashes all files in the project. `"{workspaceRoot}/tsconfig.base.json"` hashes a specific workspace file. Glob patterns like `"{projectRoot}/**/*.ts"` and negation patterns like `"!{projectRoot}/**/*.spec.ts"` are supported.
- **Dependency inputs** — the `^` prefix applies to upstream dependencies. `"^production"` means "use the `production` named input from every project this one depends on."
- **Environment variables** — `{ "env": "NODE_ENV" }` includes the value of `$NODE_ENV` in the hash.
- **Runtime inputs** — `{ "runtime": "node --version" }` executes a command and includes its output.
- **External dependencies** — `{ "externalDependencies": ["@angular/core"] }` restricts the hash to specific packages instead of all external deps.
- **Dependent task outputs** — `{ "dependentTasksOutputFiles": "**/*.d.ts", "transitive": true }` hashes the `.d.ts` output files from all upstream build tasks.

Files listed in `.gitignore` are automatically excluded from file set inputs.

### `outputs` — Cache Storage

Outputs declare the directories and files NX stores when a task succeeds. On a cache hit, NX restores these exact paths. Outputs use the same `{workspaceRoot}` and `{projectRoot}` tokens as inputs, and support glob patterns:

```jsonc
"outputs": ["{workspaceRoot}/dist/apps/shell"]
```

If outputs are misconfigured — pointing to the wrong directory or missing a subdirectory — cache hits restore incomplete artefacts, leading to broken builds that worked without cache.

### `namedInputs` — Reusable Input Sets

Named inputs are variables that factor out common input patterns. They are defined in `nx.json` at workspace level or in `project.json` at project level (project-level overrides workspace-level). The three conventional named inputs are:

- **`default`** — all project files plus shared globals. Used by `test` and `lint` targets.
- **`sharedGlobals`** — workspace-level files that affect every project (root tsconfig, nx.json).
- **`production`** — `default` minus test files, lint config, Storybook files. Used by `build` targets.

Targets reference named inputs by name: `"inputs": ["production", "^production"]` means "hash this project's production files and every upstream dependency's production files."

## Implementation

### Complete `nx.json` Pipeline Configuration

```json
{
  "$schema": "./node_modules/nx/schemas/nx-schema.json",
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
      "!{projectRoot}/**/*.stories.@(js|jsx|ts|tsx|mdx)",
      "!{projectRoot}/.storybook/**/*",
      "!{projectRoot}/vitest.config.ts"
    ]
  },
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["production", "^production"],
      "outputs": ["{options.outputPath}"],
      "cache": true
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": ["default", "^production"],
      "cache": true
    },
    "lint": {
      "inputs": [
        "default",
        "{workspaceRoot}/eslint.config.mjs",
        "{workspaceRoot}/.eslintignore"
      ],
      "cache": true
    },
    "e2e": {
      "dependsOn": ["build"],
      "cache": true
    },
    "storybook": {
      "dependsOn": ["^build"],
      "continuous": true
    },
    "build-storybook": {
      "dependsOn": ["^build"],
      "inputs": ["default", "^production"],
      "outputs": ["{options.outputDir}"],
      "cache": true
    }
  }
}
```

Key design decisions:

- `build` uses `"^build"` to ensure libraries are compiled before apps. The `production` named input excludes test and Storybook files so documentation changes never invalidate build caches.
- `test` depends on `"build"` (same project, no caret) because Vitest may need the project's compiled output. It uses `"default"` for its own project (includes test files) but `"^production"` for dependencies (test files in a dependency are irrelevant).
- `storybook` is marked `"continuous": true` because it starts a long-running dev server.
- `outputs` uses `{options.outputPath}` which resolves to whatever the executor's `outputPath` option is set to — this works with both inferred and explicit targets.

### Per-Project Output Override

When a remote's build output goes to a non-standard location (e.g. during Webpack-to-Rspack migration), override outputs in its `project.json`:

```json
{
  "name": "remote-conversations",
  "targets": {
    "build": {
      "outputs": [
        "{workspaceRoot}/dist/apps/remote-conversations",
        "{workspaceRoot}/dist/apps/remote-conversations/remoteEntry.js"
      ]
    }
  }
}
```

### Continuous Task Pipeline for E2E

The E2E target depends on the remote's `serve` target, which never exits. Mark `serve` as continuous and wire the dependency:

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

In the remote's config (or via inferred tasks), ensure `serve` is continuous:

```json
{
  "name": "remote-conversations",
  "targets": {
    "serve": {
      "continuous": true
    }
  }
}
```

Now `nx e2e remote-conversations-e2e` starts the remote's dev server and runs Playwright tests against it, without the tests waiting for the server to terminate.

### Advanced `dependsOn` with Object Syntax and Wildcards

```json
{
  "targetDefaults": {
    "build": {
      "dependsOn": [
        "^build",
        "build-tokens",
        { "target": "codegen", "projects": "self", "params": "ignore" }
      ]
    },
    "deploy": {
      "dependsOn": [
        { "target": "build", "projects": "self", "params": "forward" },
        { "target": "validate-manifest", "projects": "self" }
      ]
    },
    "build-*": {
      "dependsOn": ["^build-*"]
    }
  }
}
```

- `build` depends on upstream builds, the same-project `build-tokens` target, and a `codegen` target (ignoring any CLI params).
- `deploy` forwards CLI params (like `--configuration=production`) to the `build` target it depends on.
- `build-*` is a wildcard rule: `build-css` depends on `^build-css`, `build-js` depends on `^build-js`.

### Environment-Sensitive Caching

For targets whose output depends on environment variables (e.g. API base URL baked in at build time):

```json
{
  "targetDefaults": {
    "build": {
      "inputs": [
        "production",
        "^production",
        { "env": "API_BASE_URL" },
        { "env": "NX_TASK_TARGET_CONFIGURATION" }
      ]
    }
  }
}
```

Changing `API_BASE_URL` invalidates the build cache — preventing production builds from serving staging API URLs from cache.

## NX Monorepo Integration

In the MFE workspace, the task graph for `nx build shell` expands as follows:

```
shell:build
  ├── shared-types:build         (^build)
  ├── shared-util-auth:build     (^build)
  ├── shared-util-signals:build  (^build)
  ├── shared-ui-tokens:build     (^build)
  └── shell:build-tokens         (same-project dependency)
```

Each of those upstream builds has its own `^build` dependencies resolved recursively. NX parallelises independent tasks and serialises dependent ones.

View the resolved task graph:

```bash
# See the full task execution plan
nx build shell --graph

# Dry run to see what would execute
nx affected -t build --dry-run

# Run build across all affected projects
nx affected -t build,test,lint
```

Generator commands that create new projects automatically inherit `targetDefaults`:

```bash
# New remote gets build, serve, test, lint targets
# All inherit dependsOn, inputs, outputs from targetDefaults
nx generate @nx/angular:remote remote-knowledge-base \
  --host=shell \
  --bundler=rspack \
  --style=scss \
  --standalone

# Verify the resolved pipeline
nx show project remote-knowledge-base --web
```

File paths in the MFE workspace:

- `nx.json` — workspace-level `targetDefaults` and `namedInputs`
- `apps/shell/project.json` — per-project overrides (e.g. `build-tokens` target)
- `apps/remote-conversations-e2e/project.json` — E2E pipeline with continuous serve dependency

## Multi-Brand Considerations

The `production` named input excludes Storybook files but includes CSS token files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`) because they are in `libs/shared/ui-tokens/src/lib/` which matches `{projectRoot}/**/*`. This is intentional — a token change for any brand must invalidate the build cache because all three brand files are bundled into the shell.

If build-time token generation is introduced (e.g. Style Dictionary compiling JSON → CSS per brand), add a `build-tokens` target to `nx.json`:

```json
{
  "targetDefaults": {
    "build-tokens": {
      "inputs": [
        "{workspaceRoot}/libs/shared/ui-tokens/src/**/*.json",
        "{workspaceRoot}/tools/style-dictionary.config.mjs"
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

The `build` target's `dependsOn` includes `"build-tokens"`, so every shell build starts with fresh compiled tokens — but the tokens themselves are cached unless the source JSON changes.

## Common Pitfalls

**1. `dependsOn: ["^build"]` on `test` causes unnecessary serialisation**

Setting `"dependsOn": ["^build"]` on the `test` target means NX builds every upstream dependency before running any tests. In most cases, tests only need the current project's build output — not all upstream builds (those are already linked via TypeScript Project References). Use `"dependsOn": ["build"]` (no caret) for `test` to depend only on the same project's build:

```json
{
  "test": {
    "dependsOn": ["build"],
    "inputs": ["default", "^production"]
  }
}
```

The `"^production"` in `inputs` still captures upstream file changes for cache invalidation — the distinction is execution order versus cache keys.

**2. Missing `outputs` on a cacheable target**

If a target has `"cache": true` but no `outputs`, NX caches only the terminal output — not file artefacts. On a cache hit, the `dist/` directory is empty. The build "succeeds" (terminal output is replayed) but downstream tasks fail because the files do not exist. Always declare `outputs` for any target that produces files:

```json
{
  "build": {
    "outputs": ["{workspaceRoot}/dist/apps/shell"],
    "cache": true
  }
}
```

**3. `{projectRoot}/src` without trailing slash or glob**

The input `"{projectRoot}/src"` matches a file named `src`, not the directory. To match all files in the directory, use `"{projectRoot}/src/**/*"` or `"{projectRoot}/src/"`. This subtle bug causes the cache to never invalidate on source changes — your build appears cached even after code changes.

**4. Continuous task referenced by non-continuous task without `continuous: true`**

If `e2e` has `"dependsOn": [{ "target": "serve", "projects": ["shell"] }]` but `serve` is not marked `"continuous": true`, NX waits for `serve` to exit before starting `e2e`. Since `serve` never exits, `e2e` never starts and CI hangs. Always mark long-running targets:

```json
{
  "serve": {
    "continuous": true
  }
}
```

**5. `namedInputs` override at project level silently replacing workspace definition**

If `nx.json` defines `"production": ["default", "!{projectRoot}/**/*.spec.ts"]` and a project's `project.json` defines `"production": ["{projectRoot}/src/**/*"]`, the project-level definition completely replaces the workspace definition — it does not merge. The project's `production` input no longer excludes spec files. If you need to extend a workspace-level named input at the project level, you must repeat the base definition:

```json
{
  "namedInputs": {
    "production": [
      "default",
      "!{projectRoot}/**/*.spec.ts",
      "!{projectRoot}/custom-file-to-exclude.ts"
    ]
  }
}
```

## Advanced Patterns

### Tiered Cache Strategy for MFE Remotes

In a large MFE workspace, not all targets benefit equally from caching. Remote `build` targets benefit enormously (Rspack compilation is expensive). Library `lint` targets benefit less (ESLint is fast). You can fine-tune cache behaviour per target category:

```json
{
  "targetDefaults": {
    "build": {
      "cache": true,
      "inputs": [
        "production",
        "^production",
        { "env": "NODE_ENV" },
        { "externalDependencies": ["@angular/core", "@angular/compiler", "rspack"] }
      ],
      "outputs": ["{options.outputPath}"]
    },
    "lint": {
      "cache": true,
      "inputs": [
        "default",
        "{workspaceRoot}/eslint.config.mjs"
      ]
    },
    "test": {
      "cache": true,
      "inputs": [
        "default",
        "^production",
        { "externalDependencies": ["vitest", "@angular/core"] }
      ]
    }
  }
}
```

The `externalDependencies` field narrows the external package hash. Without it, NX hashes all external dependencies — upgrading an unrelated package like `prettier` would invalidate `build` caches. By specifying only the packages that genuinely affect build output, you increase cache hit rates.

### Dependent Task Outputs for TypeScript Project References

With TypeScript Project References (NX 22 default), the `build` target produces `.d.ts` files that downstream projects consume. Use `dependentTasksOutputFiles` to hash only the declaration files from upstream builds:

```json
{
  "targetDefaults": {
    "build": {
      "inputs": [
        "production",
        { "dependentTasksOutputFiles": "**/*.d.ts", "transitive": true }
      ]
    }
  }
}
```

This is more precise than `"^production"` — it hashes the actual compiled output rather than the source files. If an upstream library's source changes but its public API (`.d.ts`) does not, the downstream build cache remains valid.

## Testing

Validate pipeline configuration by asserting that resolved targets have the expected properties:

```typescript
// tools/tests/pipeline-config.spec.ts
import { createProjectGraphAsync } from '@nx/devkit';
import { describe, it, expect, beforeAll } from 'vitest';

interface ResolvedTarget {
  dependsOn?: Array<string | Record<string, unknown>>;
  inputs?: unknown[];
  outputs?: string[];
  cache?: boolean;
  continuous?: boolean;
}

describe('Task Pipeline Configuration', () => {
  let targets: Record<string, Record<string, ResolvedTarget>>;

  beforeAll(async () => {
    const graph = await createProjectGraphAsync();
    targets = Object.fromEntries(
      Object.entries(graph.nodes).map(([name, node]) => [
        name,
        (node.data as { targets: Record<string, ResolvedTarget> }).targets,
      ])
    );
  });

  it('all build targets are cacheable', () => {
    for (const [name, projectTargets] of Object.entries(targets)) {
      const build = projectTargets['build'];
      if (!build) continue;
      expect(build.cache, `${name}:build should be cacheable`).toBe(true);
    }
  });

  it('all build targets have outputs defined', () => {
    for (const [name, projectTargets] of Object.entries(targets)) {
      const build = projectTargets['build'];
      if (!build) continue;
      expect(
        build.outputs?.length,
        `${name}:build has no outputs — cache will not restore files`
      ).toBeGreaterThan(0);
    }
  });

  it('serve targets are marked as continuous', () => {
    for (const [name, projectTargets] of Object.entries(targets)) {
      const serve = projectTargets['serve'];
      if (!serve) continue;
      expect(
        serve.continuous,
        `${name}:serve should be continuous to avoid blocking dependents`
      ).toBe(true);
    }
  });

  it('e2e targets depend on a serve or build target', () => {
    for (const [name, projectTargets] of Object.entries(targets)) {
      const e2e = projectTargets['e2e'];
      if (!e2e) continue;
      const deps = JSON.stringify(e2e.dependsOn ?? []);
      const hasBuildOrServe = deps.includes('build') || deps.includes('serve');
      expect(
        hasBuildOrServe,
        `${name}:e2e should depend on build or serve`
      ).toBe(true);
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/pipeline-config.spec.ts
```

## Related Topics

- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — the project graph is the foundation from which task graphs are derived
- [3. Inferred tasks](./003-inferred-tasks.md) — plugins infer `dependsOn`, `inputs`, and `outputs` automatically from tool config files
- 5. `nx affected` — running only impacted tasks on a code change — uses `inputs` to determine which projects changed
- 6. Continuous tasks — long-lived tasks with `dependsOn` pipelines (NX 21+) — the `continuous` flag described here
- 8. Local DB cache — NX 22 default — the cache that stores and restores `outputs`
