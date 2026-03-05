# 13. Custom Executors and Generators

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/devkit, @nx/plugin, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

Custom executors and generators extend NX with organisation-specific automation. Executors standardise how tasks run — deploying a remote to CDN, triggering brand-specific E2E suites, or publishing shared libraries. Generators scaffold new projects, components, and configuration files following your team's conventions, ensuring every new MFE remote or shared library starts with the correct structure, tags, and Module Federation config.

## Core Concepts

NX ships with hundreds of built-in executors and generators via first-party plugins (`@nx/angular`, `@nx/rspack`, etc.), but every organisation develops patterns that no generic plugin can anticipate. A custom executor wraps a repeatable task — a shell script, a Node.js process, or a composition of other executors — behind a typed schema so it can be cached, orchestrated in task pipelines, and invoked consistently from the CLI or NX Console. A custom generator manipulates the workspace's file tree — creating files, updating JSON configs, adding dependencies — through a safe, testable abstraction called the `Tree`.

### Executors

An executor is an async function that receives typed options and an `ExecutorContext`, performs work, and returns `{ success: boolean }`. The context provides the project name, workspace root, project configuration, and the full project graph. Executors can be **one-shot** (run and exit, like a build) or **continuous** (long-lived, like a dev server that yields multiple results via an async generator).

The executor's **schema** defines its options using JSON Schema. NX uses the schema for CLI argument parsing, validation, NX Console UI generation, and `--help` output. Every option must be declared — no ad-hoc argument parsing.

Executors are registered in an `executors.json` file at the plugin root. Each entry maps a name to an implementation file and a schema file. When a project's `project.json` references `@my-org/my-plugin:deploy`, NX looks up `deploy` in the plugin's `executors.json` to find the implementation.

### Generators

A generator is an async function that receives a `Tree` and typed options. The `Tree` is a virtual file system — generators read, create, update, and delete files on the tree without touching disk until NX commits the changes. This makes generators safe to test and easy to compose.

Generators are registered in a `generators.json` file. Each entry maps a name to an implementation file, a schema file, and optionally a `description` and `aliases`. The schema supports interactive prompts via `x-prompt`, positional arguments via `$default`, and NX Console hints via `x-priority` and `x-dropdown`.

The `@nx/devkit` package provides utility functions for common generator tasks:

- `generateFiles(tree, srcFolder, target, substitutions)` — copies template files with EJS-style interpolation (`<%= name %>`)
- `readProjectConfiguration(tree, projectName)` — reads a project's config
- `updateProjectConfiguration(tree, projectName, config)` — updates a project's config
- `addDependenciesToPackageJson(tree, deps, devDeps)` — modifies `package.json`
- `formatFiles(tree)` — runs Prettier on all modified files
- `installPackagesTask(tree)` — returns a callback that runs `npm install` after changes commit
- `names(name)` — generates casing variants (`className`, `propertyName`, `fileName`)

### Local Plugins

Both executors and generators live inside a **local plugin** — an NX project in the `tools/` directory. The plugin is a regular TypeScript project with its own `package.json`, `tsconfig.json`, and entry points. NX resolves the plugin by its package name (from `package.json`), and TypeScript path aliases in `tsconfig.base.json` ensure the plugin is importable without publishing to npm.

## Implementation

### Setting Up a Local Plugin

Generate the plugin scaffold:

```bash
# Add the plugin package if not installed
nx add @nx/plugin

# Generate a local plugin in tools/
nx g @nx/plugin:plugin tools/workspace-plugin
```

This creates:

```
tools/workspace-plugin/
├── package.json          ← { "name": "@mfe/workspace-plugin" }
├── tsconfig.json
├── src/
│   └── index.ts
├── executors.json        ← executor registry
├── generators.json       ← generator registry
└── jest.config.ts
```

A path alias is added to `tsconfig.base.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@mfe/workspace-plugin": ["tools/workspace-plugin/src/index.ts"]
    }
  }
}
```

### Creating a Custom Executor: `deploy-remote`

This executor deploys an MFE remote's build output to a CDN bucket:

```bash
nx g @nx/plugin:executor tools/workspace-plugin/src/executors/deploy-remote
```

**Schema** (`tools/workspace-plugin/src/executors/deploy-remote/schema.json`):

```json
{
  "$schema": "https://json-schema.org/schema",
  "type": "object",
  "cli": "nx",
  "title": "Deploy Remote Executor",
  "description": "Deploy an MFE remote to the CDN bucket",
  "properties": {
    "buildTarget": {
      "type": "string",
      "description": "The build target to use for producing artefacts",
      "default": "build:production",
      "x-priority": "important"
    },
    "bucket": {
      "type": "string",
      "description": "S3 bucket name for deployment",
      "x-priority": "important"
    },
    "prefix": {
      "type": "string",
      "description": "Key prefix inside the bucket (e.g. remotes/analytics/)",
      "x-priority": "important"
    },
    "dryRun": {
      "type": "boolean",
      "description": "Simulate deployment without uploading",
      "default": false
    }
  },
  "required": ["bucket", "prefix"]
}
```

**TypeScript interface** (`tools/workspace-plugin/src/executors/deploy-remote/schema.d.ts`):

```typescript
export interface DeployRemoteExecutorSchema {
  buildTarget: string;
  bucket: string;
  prefix: string;
  dryRun: boolean;
}
```

**Implementation** (`tools/workspace-plugin/src/executors/deploy-remote/executor.ts`):

```typescript
import { ExecutorContext, runExecutor, logger } from '@nx/devkit';
import { execSync } from 'node:child_process';
import { DeployRemoteExecutorSchema } from './schema';

export default async function deployRemoteExecutor(
  options: DeployRemoteExecutorSchema,
  context: ExecutorContext
): Promise<{ success: boolean }> {
  const projectName = context.projectName;
  if (!projectName) {
    logger.error('No project name in executor context');
    return { success: false };
  }

  // Step 1: Run the build target first
  const [project, target, configuration] = options.buildTarget.split(':');
  const buildResult = await runExecutor(
    {
      project: project || projectName,
      target: target || 'build',
      configuration: configuration || 'production',
    },
    {},
    context
  );

  for await (const result of buildResult) {
    if (!result.success) {
      logger.error(`Build failed for ${projectName}`);
      return { success: false };
    }
  }

  // Step 2: Determine output path
  const projectConfig = context.projectsConfigurations?.projects[projectName];
  const outputPath =
    projectConfig?.targets?.['build']?.options?.outputPath ??
    `dist/apps/${projectName}`;

  // Step 3: Upload to S3
  const s3Destination = `s3://${options.bucket}/${options.prefix}`;
  const syncCommand = `aws s3 sync ${outputPath} ${s3Destination} --delete`;

  if (options.dryRun) {
    logger.info(`[DRY RUN] Would execute: ${syncCommand}`);
    return { success: true };
  }

  try {
    logger.info(`Deploying ${projectName} to ${s3Destination}`);
    execSync(syncCommand, { stdio: 'inherit' });
    logger.info(`Deployment complete: ${projectName}`);
    return { success: true };
  } catch (error) {
    logger.error(`Deployment failed: ${String(error)}`);
    return { success: false };
  }
}
```

**Register in `executors.json`**:

```json
{
  "executors": {
    "deploy-remote": {
      "implementation": "./src/executors/deploy-remote/executor",
      "schema": "./src/executors/deploy-remote/schema.json",
      "description": "Deploy an MFE remote to a CDN bucket"
    }
  }
}
```

**Use in a project's `project.json`**:

```json
{
  "name": "remote-analytics",
  "targets": {
    "deploy": {
      "executor": "@mfe/workspace-plugin:deploy-remote",
      "options": {
        "bucket": "mfe-platform-cdn",
        "prefix": "remotes/analytics/"
      },
      "dependsOn": ["build"]
    }
  }
}
```

Run:

```bash
nx deploy remote-analytics
nx deploy remote-analytics --dryRun
```

### Creating a Custom Generator: `mfe-remote`

This generator scaffolds a new MFE remote with the correct tags, Module Federation config, brand token imports, and route setup:

```bash
nx g @nx/plugin:generator tools/workspace-plugin/src/generators/mfe-remote
```

**Schema** (`tools/workspace-plugin/src/generators/mfe-remote/schema.json`):

```json
{
  "$schema": "https://json-schema.org/schema",
  "cli": "nx",
  "id": "mfe-remote",
  "title": "MFE Remote Generator",
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Remote application name (without 'remote-' prefix)",
      "$default": { "$source": "argv", "index": 0 },
      "x-prompt": "What is the name of the remote? (e.g. analytics, conversations)"
    },
    "port": {
      "type": "number",
      "description": "Dev server port",
      "x-prompt": "Which port should the dev server use?"
    },
    "host": {
      "type": "string",
      "description": "Shell app name",
      "default": "shell",
      "x-priority": "internal"
    }
  },
  "required": ["name", "port"]
}
```

**Implementation** (`tools/workspace-plugin/src/generators/mfe-remote/generator.ts`):

```typescript
import {
  Tree,
  formatFiles,
  generateFiles,
  readProjectConfiguration,
  updateProjectConfiguration,
  names,
  logger,
} from '@nx/devkit';
import { join } from 'node:path';

interface MfeRemoteGeneratorSchema {
  name: string;
  port: number;
  host: string;
}

export default async function mfeRemoteGenerator(
  tree: Tree,
  options: MfeRemoteGeneratorSchema
): Promise<void> {
  const remoteName = `remote-${options.name}`;
  const { className, propertyName, fileName } = names(options.name);

  // Step 1: Run the built-in Angular remote generator
  const { remoteGenerator } = await import('@nx/angular/generators');
  await remoteGenerator(tree, {
    name: remoteName,
    host: options.host,
    bundler: 'rspack',
    standalone: true,
    style: 'scss',
    prefix: options.name,
    port: options.port,
    tags: `scope:${options.name},type:app`,
  });

  // Step 2: Add project tags for module boundary enforcement
  const projectConfig = readProjectConfiguration(tree, remoteName);
  projectConfig.tags = [`scope:${options.name}`, 'type:app'];
  updateProjectConfiguration(tree, remoteName, projectConfig);

  // Step 3: Generate additional template files
  generateFiles(
    tree,
    join(__dirname, 'files'),
    `apps/${remoteName}/src`,
    {
      name: options.name,
      className,
      propertyName,
      fileName,
      remoteName,
      port: options.port,
      tmpl: '', // strips __tmpl__ from filenames
    }
  );

  await formatFiles(tree);

  logger.info(`\nRemote "${remoteName}" created on port ${options.port}`);
  logger.info(`Add to shell's module-federation.config.ts remotes array.`);
}
```

**Template files** (`tools/workspace-plugin/src/generators/mfe-remote/files/app/remote-entry/routes.ts__tmpl__`):

```typescript
import { Route } from '@angular/router';

export const routes: Route[] = [
  {
    path: '',
    loadComponent: () =>
      import('../<%= fileName %>/<%= fileName %>.component').then(
        (m) => m.<%= className %>Component
      ),
  },
];
```

**Register in `generators.json`**:

```json
{
  "generators": {
    "mfe-remote": {
      "factory": "./src/generators/mfe-remote/generator",
      "schema": "./src/generators/mfe-remote/schema.json",
      "description": "Generate a new MFE remote with standard configuration"
    }
  }
}
```

Run:

```bash
nx g @mfe/workspace-plugin:mfe-remote billing --port=4206
```

### Composing Executors

Executors can invoke other executors using `runExecutor`. This is how you build composite workflows — for example, running lint, test, and build in sequence before deploying:

```typescript
import { ExecutorContext, runExecutor } from '@nx/devkit';

interface ValidateAndDeployOptions {
  bucket: string;
  prefix: string;
}

export default async function validateAndDeployExecutor(
  options: ValidateAndDeployOptions,
  context: ExecutorContext
): Promise<{ success: boolean }> {
  const projectName = context.projectName!;

  // Run lint, test, build sequentially
  for (const target of ['lint', 'test', 'build']) {
    const results = await runExecutor(
      { project: projectName, target },
      {},
      context
    );

    for await (const result of results) {
      if (!result.success) {
        return { success: false };
      }
    }
  }

  // Then deploy
  const deployResults = await runExecutor(
    { project: projectName, target: 'deploy' },
    { bucket: options.bucket, prefix: options.prefix },
    context
  );

  for await (const result of deployResults) {
    if (!result.success) {
      return { success: false };
    }
  }

  return { success: true };
}
```

### Continuous Executor (Async Generator)

For long-lived tasks like file watchers, return an async generator instead of a single result:

```typescript
import { ExecutorContext } from '@nx/devkit';
import { watch } from 'chokidar';

interface WatchOptions {
  path: string;
  command: string;
}

export default async function* watchExecutor(
  options: WatchOptions,
  _context: ExecutorContext
): AsyncGenerator<{ success: boolean }> {
  const watcher = watch(options.path, { ignoreInitial: true });

  yield { success: true }; // Signal initial success

  for await (const _event of watcher) {
    // Process file change
    yield { success: true };
  }
}
```

Mark the target as continuous in `project.json`:

```json
{
  "watch-assets": {
    "executor": "@mfe/workspace-plugin:watch-assets",
    "options": { "path": "assets/**/*" },
    "continuous": true
  }
}
```

## NX Monorepo Integration

The local plugin lives in `tools/workspace-plugin/` and is resolved via the TypeScript path alias `@mfe/workspace-plugin` in `tsconfig.base.json`. No npm publishing is needed.

File structure:

```
tools/workspace-plugin/
├── package.json                          ← { "name": "@mfe/workspace-plugin" }
├── executors.json                        ← executor registry
├── generators.json                       ← generator registry
├── tsconfig.json
├── src/
│   ├── index.ts
│   ├── executors/
│   │   └── deploy-remote/
│   │       ├── executor.ts
│   │       ├── executor.spec.ts
│   │       ├── schema.json
│   │       └── schema.d.ts
│   └── generators/
│       └── mfe-remote/
│           ├── generator.ts
│           ├── generator.spec.ts
│           ├── schema.json
│           ├── schema.d.ts
│           └── files/                    ← EJS templates
│               └── app/
│                   └── remote-entry/
│                       └── routes.ts__tmpl__
```

Generator commands:

```bash
# Create the local plugin
nx g @nx/plugin:plugin tools/workspace-plugin

# Scaffold a new executor
nx g @nx/plugin:executor tools/workspace-plugin/src/executors/my-executor

# Scaffold a new generator
nx g @nx/plugin:generator tools/workspace-plugin/src/generators/my-generator

# Scaffold an executor with custom hasher
nx g @nx/plugin:executor tools/workspace-plugin/src/executors/my-executor --includeHasher

# List available generators in the local plugin
nx list @mfe/workspace-plugin

# Run a generator
nx g @mfe/workspace-plugin:mfe-remote billing --port=4206

# Run an executor
nx run remote-analytics:deploy
```

## Multi-Brand Considerations

Custom generators are the ideal place to enforce brand-aware scaffolding. When the `mfe-remote` generator creates a new remote, it can automatically import all three brand token files and set up the `data-brand` attribute:

```typescript
// Inside the generator
generateFiles(tree, join(__dirname, 'files'), `apps/${remoteName}/src`, {
  brands: ['widebot', 'hulul', 'aql'],
  className,
  fileName,
  tmpl: '',
});
```

Template file (`styles.scss__tmpl__`):

```scss
@use '@mfe/shared/ui-tokens/tokens.widebot' as widebot;
@use '@mfe/shared/ui-tokens/tokens.hulul' as hulul;
@use '@mfe/shared/ui-tokens/tokens.aql' as aql;

:host {
  display: block;
}
```

Custom executors for deployment can include brand validation — verifying that the built artefact correctly includes all three token CSS files before uploading:

```typescript
import { existsSync } from 'node:fs';
import { join } from 'node:path';

const brands = ['widebot', 'hulul', 'aql'];
for (const brand of brands) {
  const tokenPath = join(outputPath, `tokens.${brand}.css`);
  if (!existsSync(tokenPath)) {
    logger.error(`Missing brand token file: ${tokenPath}`);
    return { success: false };
  }
}
```

This prevents deploying a remote that would break brand resolution for WideBot (`#ff5200`), Hulul (`#3434ff`), or AQL (`#9900ff`).

## Common Pitfalls

**1. Returning `{ success: true }` without actually checking the result**

Executors that shell out to external commands often ignore the exit code. The executor reports success, NX caches the "successful" result, and subsequent runs skip the broken task entirely:

```typescript
// Wrong — ignores failures
export default async function executor(options: Options): Promise<{ success: boolean }> {
  execSync(`deploy.sh ${options.target}`);
  return { success: true }; // Always succeeds
}
```

```typescript
// Correct — check exit code
export default async function executor(options: Options): Promise<{ success: boolean }> {
  try {
    execSync(`deploy.sh ${options.target}`, { stdio: 'inherit' });
    return { success: true };
  } catch {
    return { success: false };
  }
}
```

**2. Modifying files directly in a generator instead of using the Tree**

Generators receive a `Tree` — a virtual file system. Writing directly to disk with `fs.writeFileSync` bypasses the Tree, which means `--dry-run` does not work, `formatFiles` does not format the file, and tests cannot verify the change:

```typescript
// Wrong — bypasses Tree
import { writeFileSync } from 'node:fs';
export default async function generator(tree: Tree, options: Options): Promise<void> {
  writeFileSync('apps/new-app/src/main.ts', 'bootstrap()');
}
```

```typescript
// Correct — use Tree API
export default async function generator(tree: Tree, options: Options): Promise<void> {
  tree.write('apps/new-app/src/main.ts', 'bootstrap()');
  await formatFiles(tree);
}
```

**3. Using the wrong package name when invoking a local plugin**

NX resolves plugins by the `name` field in their `package.json`, not by the directory name. If `tools/workspace-plugin/package.json` has `"name": "@mfe/workspace-plugin"`, but you invoke `nx g workspace-plugin:mfe-remote`, NX cannot find the generator:

```bash
# Wrong — uses directory name
nx g workspace-plugin:mfe-remote billing

# Correct — uses package.json name
nx g @mfe/workspace-plugin:mfe-remote billing
```

**4. Custom hasher that always returns the same hash**

A custom hasher that returns a constant value makes every invocation a cache hit, even when inputs change. This silently serves stale results:

```typescript
// Wrong — constant hash
export const customHasher: CustomHasher = async () => {
  return { value: 'static-hash', details: {} };
};
```

```typescript
// Correct — extend the default hasher
import { CustomHasher, Task, HasherContext } from '@nx/devkit';

export const customHasher: CustomHasher = async (
  task: Task,
  context: HasherContext
) => {
  return context.hasher.hashTask(task);
};
```

Only override the hasher when you need to include or exclude specific inputs that NX's default hashing does not handle (e.g. external API versions, environment-specific config files).

**5. Not testing generators against the virtual Tree**

Generators are easy to unit test because the Tree is in-memory. Skipping tests means schema changes or template errors go undetected until someone runs the generator on a real workspace:

```typescript
// generator.spec.ts — always include this
import { createTreeWithEmptyWorkspace } from '@nx/devkit/testing';
import { Tree } from '@nx/devkit';
import generator from './generator';

describe('mfe-remote generator', () => {
  let tree: Tree;

  beforeEach(() => {
    tree = createTreeWithEmptyWorkspace();
  });

  it('should create remote entry routes', async () => {
    await generator(tree, { name: 'billing', port: 4206, host: 'shell' });
    expect(tree.exists('apps/remote-billing/src/app/remote-entry/routes.ts')).toBe(true);
  });
});
```

## Advanced Patterns

### Generator Composition: Wrapping Built-In Generators

The most powerful pattern for custom generators is wrapping NX's built-in generators with organisation-specific defaults. Instead of documenting "always pass these 12 flags", encode them in a generator:

```typescript
import {
  Tree,
  formatFiles,
  updateProjectConfiguration,
  readProjectConfiguration,
} from '@nx/devkit';

interface LibrarySchema {
  name: string;
  scope: string;
  type: 'feature' | 'data-access' | 'ui' | 'util';
}

export default async function libraryGenerator(
  tree: Tree,
  options: LibrarySchema
): Promise<void> {
  const { libraryGenerator: angularLibGen } = await import(
    '@nx/angular/generators'
  );

  const fullName = `${options.scope}-${options.type}-${options.name}`;
  const directory = `libs/${options.scope}/${options.type}-${options.name}`;

  await angularLibGen(tree, {
    name: fullName,
    directory,
    standalone: true,
    buildable: options.type === 'ui',
    changeDetection: 'OnPush',
    prefix: options.scope,
    style: 'scss',
    tags: `scope:${options.scope},type:${options.type}`,
    skipModule: true,
  });

  // Add custom configuration
  const config = readProjectConfiguration(tree, fullName);
  config.tags = [`scope:${options.scope}`, `type:${options.type}`];
  updateProjectConfiguration(tree, fullName, config);

  await formatFiles(tree);
}
```

Now creating a library is one command with two options instead of twelve flags:

```bash
nx g @mfe/workspace-plugin:library auth --scope=shared --type=data-access
```

This ensures every library follows the domain/type convention, has correct tags for module boundary enforcement, and uses OnPush change detection — without relying on developers remembering the conventions.

### Executor with Custom Hasher for Environment-Dependent Tasks

When a task depends on external state (e.g. a deployed API version), the default file-based hasher misses it. Add a custom hasher that includes the external state in the hash:

```typescript
// hasher.ts
import { CustomHasher, Task, HasherContext } from '@nx/devkit';
import { execSync } from 'node:child_process';

export const customHasher: CustomHasher = async (
  task: Task,
  context: HasherContext
) => {
  const defaultHash = await context.hasher.hashTask(task);

  // Include the deployed API version in the hash
  const apiVersion = execSync('curl -s https://api.example.com/version', {
    encoding: 'utf-8',
  }).trim();

  return {
    value: `${defaultHash.value}-${apiVersion}`,
    details: {
      ...defaultHash.details,
      apiVersion,
    },
  };
};

export default customHasher;
```

Register the hasher in `executors.json`:

```json
{
  "executors": {
    "e2e-api": {
      "implementation": "./src/executors/e2e-api/executor",
      "hasher": "./src/executors/e2e-api/hasher",
      "schema": "./src/executors/e2e-api/schema.json"
    }
  }
}
```

## Testing

### Testing a Generator

```typescript
// tools/workspace-plugin/src/generators/mfe-remote/generator.spec.ts
import { createTreeWithEmptyWorkspace } from '@nx/devkit/testing';
import { Tree, readProjectConfiguration } from '@nx/devkit';
import { describe, it, expect, beforeEach } from 'vitest';
import generator from './generator';

describe('mfe-remote generator', () => {
  let tree: Tree;

  beforeEach(() => {
    tree = createTreeWithEmptyWorkspace();
  });

  it('should create the remote project', async () => {
    await generator(tree, { name: 'billing', port: 4206, host: 'shell' });

    const config = readProjectConfiguration(tree, 'remote-billing');
    expect(config).toBeDefined();
    expect(config.tags).toContain('scope:billing');
    expect(config.tags).toContain('type:app');
  });

  it('should generate remote entry routes', async () => {
    await generator(tree, { name: 'billing', port: 4206, host: 'shell' });

    const routesFile = tree.read(
      'apps/remote-billing/src/app/remote-entry/routes.ts',
      'utf-8'
    );
    expect(routesFile).toContain('BillingComponent');
    expect(routesFile).toContain("loadComponent");
  });

  it('should set the correct dev server port', async () => {
    await generator(tree, { name: 'billing', port: 4206, host: 'shell' });

    const config = readProjectConfiguration(tree, 'remote-billing');
    expect(config.targets?.['serve']?.options?.port).toBe(4206);
  });
});
```

### Testing an Executor

```typescript
// tools/workspace-plugin/src/executors/deploy-remote/executor.spec.ts
import { ExecutorContext } from '@nx/devkit';
import { describe, it, expect, vi, beforeEach } from 'vitest';
import executor from './executor';

vi.mock('node:child_process', () => ({
  execSync: vi.fn(),
}));

describe('deploy-remote executor', () => {
  let context: ExecutorContext;

  beforeEach(() => {
    context = {
      root: '/workspace',
      cwd: '/workspace',
      isVerbose: false,
      projectName: 'remote-analytics',
      projectsConfigurations: {
        version: 2,
        projects: {
          'remote-analytics': {
            root: 'apps/remote-analytics',
            targets: {
              build: {
                executor: '@nx/rspack:rspack',
                options: {
                  outputPath: 'dist/apps/remote-analytics',
                },
              },
            },
          },
        },
      },
    } as unknown as ExecutorContext;
  });

  it('should report success on dry run without executing', async () => {
    const result = await executor(
      {
        buildTarget: 'remote-analytics:build:production',
        bucket: 'test-bucket',
        prefix: 'remotes/analytics/',
        dryRun: true,
      },
      context
    );

    expect(result.success).toBe(true);
  });
});
```

Run:

```bash
npx vitest run tools/workspace-plugin/src
```

## Related Topics

- [14. Crystal plugin system](./014-crystal-plugin-system.md) — the inference API that lets custom plugins auto-detect targets without explicit project.json config
- [3. Inferred tasks](./003-inferred-tasks.md) — how plugins register `createNodesV2` to infer targets automatically
- [15. Module boundary rules](./015-module-boundary-rules.md) — NX tags that custom generators should apply to enforce architectural boundaries
- [4. Task pipelines](./004-task-pipelines.md) — `dependsOn` configuration that custom executor targets participate in
- 80. Continuous tasks + Rspack MF — long-lived executor patterns for dev servers
