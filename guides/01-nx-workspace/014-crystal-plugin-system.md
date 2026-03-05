# 14. Crystal Plugin System — Inference API for Smart Custom Plugins

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/devkit, TypeScript, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

Project Crystal is NX's inference engine — plugins detect configuration files in the workspace and automatically register targets, inputs, outputs, and dependencies without explicit `project.json` entries. Instead of manually configuring every project's `build`, `test`, and `lint` targets, a Crystal plugin scans for `rspack.config.ts`, `vitest.config.ts`, or `playwright.config.ts` and infers the correct targets from the tool's own config. In an MFE workspace with a shell, multiple remotes, and dozens of libraries, this eliminates hundreds of lines of repetitive target configuration.

## Core Concepts

Before Project Crystal (NX 18+), every project needed explicit target definitions in `project.json`. A workspace with 30 projects and 4 targets each meant 120 hand-written target entries, all following the same patterns with minor variations. When a convention changed (e.g. switching from Jest to Vitest), every project needed a manual update or a migration script.

Project Crystal inverts this: plugins **infer** targets by reading existing tool configuration files. If a project has a `vitest.config.ts`, the Vitest plugin creates a `test` target automatically. If it has an `rspack.config.ts`, the Rspack plugin creates `build` and `serve` targets. The developer writes zero NX-specific configuration — the tool's own config is the source of truth.

### The `createNodesV2` API

The core inference API is `createNodesV2`, a tuple of a glob pattern and an async function:

```typescript
type CreateNodesV2<T> = [
  filePattern: string,
  createNodesFn: (
    matchedFiles: string[],
    options: T,
    context: CreateNodesContextV2
  ) => Promise<CreateNodesResultV2>
];
```

- **`filePattern`** — a glob string (e.g. `**/vitest.config.{ts,js}`) that tells NX which files to scan for. NX only invokes the plugin for files matching this pattern.
- **`matchedFiles`** — the list of files that matched the glob. The function processes all of them in a single invocation (unlike the deprecated `createNodes` v1 which was called once per file).
- **`options`** — typed plugin options from `nx.json`, such as custom target names.
- **`context`** — provides `workspaceRoot`, `nxJsonConfiguration`, and `configFiles`.

The function returns an array of `[filePath, CreateNodesResult]` tuples. Each result can define `projects` (with targets, tags, metadata) and `externalNodes` (npm packages, external dependencies).

### The `createDependencies` API

While `createNodesV2` adds projects and targets, `createDependencies` adds edges between projects in the project graph:

```typescript
type CreateDependencies<T> = (
  options: T,
  context: CreateDependenciesContext
) => CandidateDependency[] | Promise<CandidateDependency[]>;
```

Dependencies come in three types:
- **`static`** — file-level imports detected by source analysis. Associated with a source file and cached across runs.
- **`dynamic`** — runtime imports (lazy routes, dynamic `import()`). Also file-associated.
- **`implicit`** — logical dependencies not tied to any file (e.g. a remote depends on the shell for deployment ordering). Recomputed every invocation.

### Plugin Registration

Plugins are registered in `nx.json`:

```json
{
  "plugins": [
    {
      "plugin": "@nx/rspack-angular/plugin",
      "options": {
        "buildTargetName": "build",
        "serveTargetName": "serve"
      },
      "include": ["apps/shell/**", "apps/remote-*/**"],
      "exclude": []
    }
  ]
}
```

- **`plugin`** — package name or relative path to a `.ts` file
- **`options`** — passed to `createNodesV2` and `createDependencies`
- **`include`/`exclude`** — file glob filters controlling which projects the plugin processes

### Merge Rules

When multiple plugins create nodes for the same project root, NX merges them:
- **Literal properties** (name, sourceRoot, projectType) — last plugin wins
- **Tags** — merged and deduplicated
- **Targets** — merged; if two plugins define the same target name, the last plugin listed in `nx.json` wins
- **Named inputs** — merged by key

This means plugin ordering in `nx.json` matters. Place more specific plugins later so they can override generic ones.

### Why Crystal Matters for MFE

In the MFE workspace, Crystal plugins handle:
- **Rspack plugin** — infers `build` and `serve` from `rspack.config.ts` (shell + remotes)
- **Vitest plugin** — infers `test` from `vitest.config.ts` (all projects)
- **Playwright plugin** — infers `e2e` from `playwright.config.ts` (E2E projects)
- **ESLint plugin** — infers `lint` from `.eslintrc.*` or `eslint.config.*` (all projects)

Without Crystal, adding a new remote requires updating `project.json` with build, serve, test, and lint targets. With Crystal, dropping the config files into the project directory is enough.

## Implementation

### Creating a Simple Inference Plugin as a File

For lightweight inference needs, you do not need a full `@nx/plugin` library. A single TypeScript file in `tools/` is sufficient:

```typescript
// tools/plugins/mfe-tags-plugin.ts
import {
  CreateNodesV2,
  CreateNodesContextV2,
  CreateNodesResultV2,
  logger,
} from '@nx/devkit';
import { dirname } from 'node:path';

interface MfeTagsPluginOptions {
  shellApp: string;
  remotePrefix: string;
}

export const createNodesV2: CreateNodesV2<MfeTagsPluginOptions> = [
  '**/module-federation.config.{ts,js}',
  async (
    configFiles: string[],
    options: MfeTagsPluginOptions,
    _context: CreateNodesContextV2
  ): Promise<CreateNodesResultV2> => {
    const shellApp = options?.shellApp ?? 'shell';
    const remotePrefix = options?.remotePrefix ?? 'remote-';

    return configFiles.map((configFile) => {
      const projectRoot = dirname(configFile);
      const projectName = projectRoot.split('/').pop() ?? projectRoot;
      const isShell = projectName === shellApp;
      const isRemote = projectName.startsWith(remotePrefix);

      const tags: string[] = [];
      if (isShell) {
        tags.push('type:app', 'scope:shell', 'mfe:host');
      } else if (isRemote) {
        const scope = projectName.replace(remotePrefix, '');
        tags.push('type:app', `scope:${scope}`, 'mfe:remote');
      }

      return [
        configFile,
        {
          projects: {
            [projectRoot]: {
              tags,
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
    {
      "plugin": "./tools/plugins/mfe-tags-plugin.ts",
      "options": {
        "shellApp": "shell",
        "remotePrefix": "remote-"
      }
    }
  ]
}
```

This plugin automatically tags all MFE apps based on the presence of `module-federation.config.ts` — no manual tag assignment needed.

### Creating a Full Crystal Plugin with createNodesV2

For a more complete plugin that infers targets, use the `@nx/plugin` scaffold:

```bash
nx g @nx/plugin:plugin tools/mfe-plugin
```

```typescript
// tools/mfe-plugin/src/plugin.ts
import {
  CreateNodesV2,
  CreateNodesContextV2,
  CreateNodesResultV2,
  TargetConfiguration,
  readJsonFile,
  logger,
} from '@nx/devkit';
import { dirname, join } from 'node:path';
import { existsSync, readFileSync } from 'node:fs';

interface MfePluginOptions {
  deployTargetName?: string;
  bucket?: string;
}

function createDeployTarget(
  projectRoot: string,
  options: MfePluginOptions
): TargetConfiguration {
  return {
    command: `aws s3 sync dist/${projectRoot} s3://${options.bucket ?? 'mfe-cdn'}/${projectRoot} --delete`,
    cache: false,
    dependsOn: ['build'],
    inputs: [{ dependentTasksOutputFiles: '**/*' }],
    metadata: {
      description: 'Deploy MFE remote to CDN',
      technologies: ['aws-cli'],
    },
  };
}

export const createNodesV2: CreateNodesV2<MfePluginOptions> = [
  '**/module-federation.config.{ts,js}',
  async (
    configFiles: string[],
    options: MfePluginOptions,
    context: CreateNodesContextV2
  ): Promise<CreateNodesResultV2> => {
    const deployTargetName = options?.deployTargetName ?? 'deploy';

    return configFiles.map((configFile) => {
      const projectRoot = dirname(configFile);

      return [
        configFile,
        {
          projects: {
            [projectRoot]: {
              targets: {
                [deployTargetName]: createDeployTarget(projectRoot, options),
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
    {
      "plugin": "@mfe/mfe-plugin",
      "options": {
        "deployTargetName": "deploy",
        "bucket": "mfe-platform-cdn"
      },
      "include": ["apps/remote-*/**"]
    }
  ]
}
```

Now every remote with a `module-federation.config.ts` automatically gets a `deploy` target — no `project.json` edits needed.

### Adding Custom Dependencies with createDependencies

Detect MFE host-remote dependencies from Module Federation config files:

```typescript
// tools/mfe-plugin/src/plugin.ts
import {
  CreateDependencies,
  CreateDependenciesContext,
  DependencyType,
  FileMap,
  validateDependency,
} from '@nx/devkit';
import { readFileSync } from 'node:fs';
import { dirname, join } from 'node:path';

interface CandidateDependency {
  source: string;
  target: string;
  sourceFile: string;
  dependencyType: DependencyType;
}

export const createDependencies: CreateDependencies<MfePluginOptions> = (
  _options: MfePluginOptions,
  context: CreateDependenciesContext
): CandidateDependency[] => {
  const results: CandidateDependency[] = [];
  const projects = Object.entries(context.projects);

  for (const [projectName, config] of projects) {
    const mfConfigPath = join(config.root, 'module-federation.config.ts');
    const fileContent = context.fileMap?.projectFileMap?.[projectName]?.find(
      (f) => f.file === mfConfigPath
    );

    if (!fileContent) continue;

    // Read the MF config to find remote references
    try {
      const content = readFileSync(
        join(context.workspaceRoot, mfConfigPath),
        'utf-8'
      );

      // Simple regex to find remote names in the config
      const remotesMatch = content.match(/remotes\s*:\s*\[([^\]]+)\]/);
      if (remotesMatch) {
        const remoteNames = remotesMatch[1]
          .split(',')
          .map((r) => r.trim().replace(/['"]/g, ''))
          .filter(Boolean);

        for (const remoteName of remoteNames) {
          // Find the project that matches this remote name
          const targetProject = projects.find(
            ([name]) => name === remoteName || name === `remote-${remoteName}`
          );

          if (targetProject) {
            const dep: CandidateDependency = {
              source: projectName,
              target: targetProject[0],
              sourceFile: mfConfigPath,
              dependencyType: DependencyType.dynamic,
            };
            validateDependency(dep, context);
            results.push(dep);
          }
        }
      }
    } catch {
      // File not readable — skip
    }
  }

  return results;
};
```

Export both from the plugin entry point:

```typescript
// tools/mfe-plugin/src/index.ts
export { createNodesV2, createDependencies } from './plugin';
```

### Verifying Inferred Targets

After registering a plugin, verify that targets are inferred correctly:

```bash
# Show inferred targets for a specific project
nx show project remote-analytics --json

# Show the full project graph
nx graph

# Debug plugin output
NX_DAEMON=false NX_CACHE_PROJECT_GRAPH=false nx show project remote-analytics
```

## NX Monorepo Integration

Plugin files can live in two places:

**Simple file plugin** (no compilation needed):

```
tools/plugins/
├── mfe-tags-plugin.ts        ← referenced as "./tools/plugins/mfe-tags-plugin.ts"
└── brand-validator-plugin.ts
```

**Full plugin project** (with generators, executors, and inference):

```
tools/mfe-plugin/
├── package.json              ← { "name": "@mfe/mfe-plugin" }
├── src/
│   ├── index.ts              ← exports createNodesV2, createDependencies
│   ├── plugin.ts             ← inference implementation
│   ├── generators/
│   └── executors/
├── generators.json
└── executors.json
```

Generator commands:

```bash
# Create a plugin project
nx g @nx/plugin:plugin tools/mfe-plugin

# Verify inferred targets
nx show project shell --json
nx show project remote-analytics --json

# Debug with daemon and cache disabled
NX_DAEMON=false NX_CACHE_PROJECT_GRAPH=false nx graph
```

Configuration in `nx.json`:

```json
{
  "plugins": [
    {
      "plugin": "@nx/rspack-angular/plugin",
      "options": { "buildTargetName": "build", "serveTargetName": "serve" },
      "include": ["apps/shell/**", "apps/remote-*/**"]
    },
    {
      "plugin": "@nx/vite/plugin",
      "options": { "testTargetName": "test" }
    },
    {
      "plugin": "@nx/eslint/plugin",
      "options": { "targetName": "lint" }
    },
    {
      "plugin": "./tools/plugins/mfe-tags-plugin.ts",
      "options": { "shellApp": "shell", "remotePrefix": "remote-" }
    },
    {
      "plugin": "@mfe/mfe-plugin",
      "options": { "deployTargetName": "deploy", "bucket": "mfe-platform-cdn" },
      "include": ["apps/remote-*/**"]
    }
  ]
}
```

## Multi-Brand Considerations

A Crystal plugin can enforce brand completeness at the graph level. Create a plugin that scans for brand token imports and adds validation targets:

```typescript
// tools/plugins/brand-completeness-plugin.ts
import { CreateNodesV2, CreateNodesResultV2 } from '@nx/devkit';
import { readFileSync } from 'node:fs';
import { dirname } from 'node:path';

const REQUIRED_BRANDS = ['widebot', 'hulul', 'aql'];

export const createNodesV2: CreateNodesV2 = [
  '**/styles.scss',
  async (configFiles, _options, _context): Promise<CreateNodesResultV2> => {
    return configFiles
      .filter((f) => f.startsWith('apps/'))
      .map((styleFile) => {
        const projectRoot = dirname(dirname(styleFile)); // apps/remote-x/src/styles.scss → apps/remote-x
        const content = readFileSync(styleFile, 'utf-8');
        const missingBrands = REQUIRED_BRANDS.filter(
          (brand) => !content.includes(`tokens.${brand}`)
        );

        if (missingBrands.length > 0) {
          return [
            styleFile,
            {
              projects: {
                [projectRoot]: {
                  targets: {
                    'validate-brands': {
                      command: `echo "Missing brand tokens: ${missingBrands.join(', ')}" && exit 1`,
                      cache: true,
                      inputs: ['{projectRoot}/src/styles.scss'],
                    },
                  },
                },
              },
            },
          ];
        }

        return [
          styleFile,
          {
            projects: {
              [projectRoot]: {
                targets: {
                  'validate-brands': {
                    command: 'echo "All brand tokens present"',
                    cache: true,
                    inputs: ['{projectRoot}/src/styles.scss'],
                  },
                },
              },
            },
          },
        ];
      });
  },
];
```

This ensures every MFE app imports token files for WideBot (`#ff5200`), Hulul (`#3434ff`), and AQL (`#9900ff`). The `validate-brands` target can be added to CI pipelines.

## Common Pitfalls

**1. Two plugins inferring the same target name for the same project**

When `@nx/rspack-angular/plugin` and `@angular/build` both register a `build` target for the same project, the last plugin in the `nx.json` array wins. The other plugin's target is silently discarded, leading to unexpected executor selection:

```json
{
  "plugins": [
    { "plugin": "@nx/rspack-angular/plugin" },
    { "plugin": "@angular/build" }
  ]
}
```

Fix by using `include`/`exclude` to scope each plugin to its projects:

```json
{
  "plugins": [
    {
      "plugin": "@nx/rspack-angular/plugin",
      "include": ["apps/shell/**", "apps/remote-*/**"]
    },
    {
      "plugin": "@angular/build",
      "exclude": ["apps/shell/**", "apps/remote-*/**"]
    }
  ]
}
```

**2. Importing heavy dependencies in a simple file plugin**

When using `"plugin": "./tools/plugins/my-plugin.ts"`, NX compiles and executes the file during graph computation. If the file imports large packages (e.g. `@angular/compiler`, `webpack`), graph computation becomes slow. Crystal plugins should be lightweight — read files, parse config, return nodes:

```typescript
// Wrong — imports webpack just to read config
import webpack from 'webpack';

// Correct — read the file as text and parse what you need
import { readFileSync } from 'node:fs';
const content = readFileSync(configPath, 'utf-8');
```

**3. Not disabling the daemon during plugin development**

The NX daemon caches the project graph and reuses it across runs. During plugin development, code changes are not picked up until the daemon restarts. Set environment variables to disable caching:

```bash
NX_DAEMON=false NX_CACHE_PROJECT_GRAPH=false nx show project remote-analytics
```

Or restart the daemon manually:

```bash
nx daemon --stop
```

**4. Using `createNodes` (v1) instead of `createNodesV2`**

The v1 API (`createNodes`) was called once per matched file, making it slower for large workspaces and harder to share state between files. In NX 22, `createNodesV2` is the standard — the v1 API is deprecated and will be removed:

```typescript
// Deprecated — v1 API
export const createNodes: CreateNodes = [
  '**/vitest.config.ts',
  (configFile, options, context) => { /* called once per file */ }
];

// Correct — v2 API
export const createNodesV2: CreateNodesV2 = [
  '**/vitest.config.ts',
  async (configFiles, options, context) => { /* called once with all files */ }
];
```

**5. Returning projects keyed by file path instead of project root**

The `projects` object in the return value must be keyed by project root directory, not by the config file path. Using the file path creates phantom projects:

```typescript
// Wrong — keyed by file path
return {
  projects: {
    'apps/remote-analytics/rspack.config.ts': { targets: {} }
  }
};

// Correct — keyed by project root
return {
  projects: {
    'apps/remote-analytics': { targets: {} }
  }
};
```

## Advanced Patterns

### Multi-Layer Plugin Architecture

Organise plugins in layers matching your team structure:

1. **Infrastructure layer** — plugins from NX packages (`@nx/rspack-angular`, `@nx/vite`, `@nx/eslint`)
2. **Platform layer** — organisation-wide plugins (`@mfe/mfe-plugin` for deploy targets, brand validation)
3. **Domain layer** — team-specific simple file plugins (`./tools/plugins/analytics-plugin.ts`)

Each layer can only add to or override the layer above it. Register them in order in `nx.json`:

```json
{
  "plugins": [
    "@nx/rspack-angular/plugin",
    "@nx/vite/plugin",
    "@nx/eslint/plugin",
    "@mfe/mfe-plugin",
    "./tools/plugins/mfe-tags-plugin.ts",
    "./tools/plugins/brand-completeness-plugin.ts"
  ]
}
```

### Hashable Metadata for Cache-Aware Inference

When a plugin infers targets, include `inputs` and `outputs` so NX can cache the results. Without these, inferred targets run every time:

```typescript
const buildTarget: TargetConfiguration = {
  command: `rspack build -c ${configFile}`,
  cache: true,
  inputs: [
    'production',
    '^production',
    { externalDependencies: ['@rspack/core'] },
  ],
  outputs: [`{projectRoot}/dist`],
  metadata: {
    technologies: ['rspack'],
    description: 'Build with Rspack',
    help: { command: 'npx rspack --help', example: {} },
  },
};
```

The `metadata` object provides NX Console with technology icons, descriptions, and help text — making inferred targets indistinguishable from built-in ones.

### Inference-Driven Migration

When you change a convention (e.g. switching from `vitest.config.ts` to `vitest.config.mts`), update the plugin's glob pattern rather than migrating 30 config files. The plugin automatically picks up the new pattern, and old files continue working until removed:

```typescript
export const createNodesV2: CreateNodesV2 = [
  '**/vitest.config.{ts,mts,js,mjs}', // Accept both old and new extensions
  async (configFiles, options, context) => {
    // Same inference logic handles all variants
  },
];
```

## Testing

Test Crystal plugins by creating an in-memory workspace and verifying the inferred graph:

```typescript
// tools/mfe-plugin/src/plugin.spec.ts
import { vol } from 'memfs';
import { CreateNodesContextV2 } from '@nx/devkit';
import { describe, it, expect, beforeEach } from 'vitest';
import { createNodesV2 } from './plugin';

vi.mock('node:fs', async () => {
  const memfs = await import('memfs');
  return memfs.fs;
});

describe('MFE Crystal Plugin', () => {
  const [glob, createNodesFn] = createNodesV2;
  const context: CreateNodesContextV2 = {
    workspaceRoot: '/',
    nxJsonConfiguration: {},
    configFiles: [],
  };

  beforeEach(() => {
    vol.reset();
  });

  it('should infer deploy target for remotes', async () => {
    vol.fromJSON({
      '/apps/remote-analytics/module-federation.config.ts': `
        export default { name: 'remote-analytics', exposes: {} };
      `,
    });

    const results = await createNodesFn(
      ['apps/remote-analytics/module-federation.config.ts'],
      { deployTargetName: 'deploy', bucket: 'test-bucket' },
      context
    );

    const [_file, nodeResult] = results[0];
    const project = nodeResult.projects?.['apps/remote-analytics'];
    expect(project?.targets?.['deploy']).toBeDefined();
    expect(project?.targets?.['deploy']?.dependsOn).toContain('build');
  });

  it('should match the correct glob pattern', () => {
    expect(glob).toBe('**/module-federation.config.{ts,js}');
  });

  it('should use custom target name from options', async () => {
    vol.fromJSON({
      '/apps/remote-billing/module-federation.config.ts': `
        export default { name: 'remote-billing', exposes: {} };
      `,
    });

    const results = await createNodesFn(
      ['apps/remote-billing/module-federation.config.ts'],
      { deployTargetName: 'publish' },
      context
    );

    const [_file, nodeResult] = results[0];
    const project = nodeResult.projects?.['apps/remote-billing'];
    expect(project?.targets?.['publish']).toBeDefined();
    expect(project?.targets?.['deploy']).toBeUndefined();
  });
});
```

Run:

```bash
npx vitest run tools/mfe-plugin/src/plugin.spec.ts
```

## Related Topics

- [3. Inferred tasks](./003-inferred-tasks.md) — the user-facing concept that Crystal plugins power under the hood
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — executors and generators that complement Crystal inference
- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — the graph that `createNodesV2` and `createDependencies` extend
- [15. Module boundary rules](./015-module-boundary-rules.md) — tags applied by Crystal plugins feed into boundary enforcement
- [4. Task pipelines](./004-task-pipelines.md) — `dependsOn` and `inputs` that inferred targets declare
