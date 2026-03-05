# 17. TypeScript Project References — NX 22 Default for Monorepo TS Resolution

> **Domain:** NX 22 Workspace | **Stack:** NX 22, TypeScript 5.x, @nx/js, npm workspaces, Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

TypeScript Project References let the compiler treat each project as an independent compilation unit, caching results in `.tsbuildinfo` files and dramatically reducing memory usage and rebuild times. NX 22 uses the `ts-solution` preset by default, combining package manager workspaces with project references and automating the reference graph via `nx sync`. In a large MFE monorepo with dozens of shared libraries, project references cut type-checking memory from 6 GB to under 1 GB and turn 3-minute rebuilds into 25-second incremental checks.

## Core Concepts

### The Problem Project References Solve

Without project references, TypeScript treats the entire monorepo as a single compilation unit. Every `tsc` invocation loads all source files into memory, resolves all dependencies, and type-checks everything. In a workspace with 30+ projects, this means:

- **Memory blow-up** — the compiler can exceed 6 GB RAM, crashing CI runners on smaller machines
- **No incremental benefit** — changing one file in `shared-types` forces the compiler to re-check every downstream project
- **Slow IDE feedback** — VS Code's TypeScript language server loads the entire workspace, degrading autocomplete and error highlighting

Project references solve this by partitioning the workspace. Each project declares its dependencies via a `references` array in `tsconfig.json`. The compiler processes projects individually, stores per-project results in `.tsbuildinfo` files, and only recompiles projects whose inputs changed.

### How Project References Work

Three `tsconfig.json` settings enable project references:

- **`composite: true`** — marks a project as a referenceable unit. The compiler generates declaration files (`.d.ts`) and a `.tsbuildinfo` cache file.
- **`declaration: true`** — required by `composite`. Downstream projects consume declarations rather than re-parsing source files.
- **`references: [{ "path": "../other-project" }]`** — declares build-order dependencies. The compiler checks referenced projects first, then the current project.

When you run `tsc --build`, TypeScript walks the reference graph, finds stale projects (those whose inputs changed since the last `.tsbuildinfo`), recompiles only those, and updates their declarations and cache files. Downstream projects that depend on unchanged declarations skip recompilation entirely.

### Path Aliases vs Project References

NX historically used **TypeScript path aliases** in `tsconfig.base.json` to link projects:

```json
{
  "compilerOptions": {
    "paths": {
      "@mfe/shared/types": ["libs/shared/types/src/index.ts"]
    }
  }
}
```

This is simple but has drawbacks: the compiler loads all mapped source files into a single compilation context, there is no incremental caching, and some bundlers need extra plugins to resolve the aliases.

The **workspaces + project references** approach replaces path aliases with native Node.js module resolution. Each project has a `package.json` with an `exports` field. Package manager workspaces (npm, yarn, pnpm) create symlinks in `node_modules`, and TypeScript resolves imports through standard `moduleResolution: "bundler"` logic. Project references add incremental caching on top.

### NX 22 `ts-solution` Preset

NX 22's default `ts-solution` preset creates workspaces with:

1. **Package manager workspaces** — root `package.json` declares `"workspaces": ["apps/*", "libs/*"]`
2. **TypeScript project references** — `tsconfig.base.json` sets `composite: true`; each project's `tsconfig.json` has a `references` array
3. **`nx sync`** — a sync generator automatically updates `references` arrays based on the project graph

The preset eliminates `paths` in `tsconfig.base.json` entirely. All cross-project imports resolve through `node_modules` symlinks and `package.json` exports.

### Angular Compatibility

Angular's compiler (`ngc`) does not currently support TypeScript project references for component compilation. The Angular team is working on this, but as of Angular 21, Angular projects in an NX workspace use a hybrid approach:

- **Non-Angular libraries** (pure TypeScript) — use full project references with `composite: true` and `.tsbuildinfo` caching
- **Angular libraries and apps** — use package manager workspaces for module resolution but do not set `composite: true`. They benefit from workspace symlinks and the `exports` field but not from incremental `.tsbuildinfo` caching
- **NX sync** — still manages `references` arrays for Angular projects, enabling correct build ordering even without `composite`

This hybrid works well in practice: shared TypeScript utility libraries get full incremental benefits, and Angular projects get proper module resolution without path aliases.

## Implementation

### Root tsconfig.base.json

```json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    "isolatedModules": true,
    "moduleResolution": "bundler",
    "module": "esnext",
    "target": "es2022",
    "strict": true,
    "noEmitOnError": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "customConditions": ["@mfe/source"]
  }
}
```

Key settings:
- `moduleResolution: "bundler"` — resolves `exports` field in `package.json`
- `customConditions: ["@mfe/source"]` — in development, TypeScript resolves to source files (not compiled output) for full type information and go-to-definition support
- `declarationMap: true` — enables "Go to Definition" to jump to source `.ts` files rather than `.d.ts` files

### Root tsconfig.json (Solution File)

```json
{
  "extends": "./tsconfig.base.json",
  "files": [],
  "references": [
    { "path": "./apps/shell" },
    { "path": "./apps/remote-conversations" },
    { "path": "./apps/remote-analytics" },
    { "path": "./libs/shared/types" },
    { "path": "./libs/shared/ui-tokens" },
    { "path": "./libs/shared/ui-components" },
    { "path": "./libs/shared/data-access-auth" }
  ]
}
```

This file is maintained by `nx sync` — you rarely edit it manually.

### Root package.json (Workspaces)

```json
{
  "name": "mfe-platform",
  "workspaces": [
    "apps/*",
    "libs/shared/*",
    "libs/analytics/*",
    "libs/conversations/*",
    "tools/*"
  ]
}
```

### Library package.json (Non-Buildable)

For libraries consumed as source (most shared libraries):

```json
{
  "name": "@mfe/shared-types",
  "version": "0.0.1",
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "@mfe/source": "./src/index.ts",
      "types": "./src/index.ts",
      "default": "./src/index.ts"
    }
  }
}
```

The `@mfe/source` condition matches the `customConditions` in `tsconfig.base.json`, directing TypeScript to source files during development.

### Library package.json (Buildable/Publishable)

For libraries that compile to `dist/` (publishable packages):

```json
{
  "name": "@mfe/shared-ui-components",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./src/index.ts",
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "@mfe/source": "./src/index.ts",
      "types": "./src/index.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    }
  }
}
```

### Library tsconfig.json

```json
{
  "extends": "../../tsconfig.base.json",
  "files": [],
  "references": [
    { "path": "./tsconfig.lib.json" },
    { "path": "./tsconfig.spec.json" }
  ]
}
```

### Library tsconfig.lib.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src/**/*.ts"],
  "exclude": ["src/**/*.spec.ts"],
  "references": [
    { "path": "../shared/types/tsconfig.lib.json" }
  ]
}
```

### Library tsconfig.spec.json

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "types": ["vitest/globals"]
  },
  "include": ["src/**/*.spec.ts", "src/**/*.ts"],
  "references": [
    { "path": "./tsconfig.lib.json" }
  ]
}
```

### Application package.json

MFE apps declare workspace dependencies:

```json
{
  "name": "@mfe/shell",
  "private": true,
  "devDependencies": {
    "@mfe/shared-types": "*",
    "@mfe/shared-ui-tokens": "*",
    "@mfe/shared-ui-components": "*",
    "@mfe/shared-data-access-auth": "*"
  }
}
```

### Registering the TypeScript Plugin

In `nx.json`, register `@nx/js/typescript` to enable automatic sync and inferred targets:

```json
{
  "plugins": [
    {
      "plugin": "@nx/js/typescript",
      "options": {
        "typecheck": {
          "targetName": "typecheck"
        },
        "build": {
          "targetName": "build",
          "configName": "tsconfig.lib.json"
        }
      }
    }
  ]
}
```

This plugin infers `typecheck` and `build` targets for projects with matching tsconfig files.

### Running nx sync

`nx sync` updates all `references` arrays based on the project graph:

```bash
# Manually sync references
nx sync

# NX automatically runs sync before build/serve/dev
nx build shell
# → [NX] Syncing project references...
# → [NX] Updated 3 tsconfig.json files
```

When you add a new library or change a dependency, `nx sync` detects the change and prompts you to update references. This runs automatically before `build`, `serve`, and `dev` commands.

## NX Monorepo Integration

File structure:

```
├── tsconfig.base.json              ← composite: true, no paths
├── tsconfig.json                   ← solution file with all references
├── package.json                    ← workspaces: ["apps/*", "libs/**/*"]
├── apps/
│   ├── shell/
│   │   ├── package.json            ← devDependencies on shared libs
│   │   ├── tsconfig.json           ← references to tsconfig.app.json, tsconfig.spec.json
│   │   └── tsconfig.app.json       ← references to shared lib tsconfig.lib.json files
│   └── remote-analytics/
│       ├── package.json
│       └── tsconfig.json
└── libs/
    └── shared/
        ├── types/
        │   ├── package.json        ← exports field with @mfe/source condition
        │   ├── tsconfig.json
        │   ├── tsconfig.lib.json   ← composite, outDir, rootDir
        │   └── tsconfig.spec.json
        └── ui-tokens/
            ├── package.json
            └── tsconfig.json
```

Commands:

```bash
# Sync project references
nx sync

# Type-check all projects incrementally
nx run-many -t typecheck --parallel=5

# Type-check a specific project (uses .tsbuildinfo for speed)
nx typecheck shared-types

# Build with project references
tsc --build tsconfig.json

# Show inferred targets
nx show project shared-types
```

## Multi-Brand Considerations

The `@mfe/shared-ui-tokens` library's `package.json` exports brand token CSS files alongside the TypeScript barrel:

```json
{
  "name": "@mfe/shared-ui-tokens",
  "exports": {
    "./package.json": "./package.json",
    ".": {
      "@mfe/source": "./src/index.ts",
      "types": "./src/index.ts",
      "default": "./src/index.ts"
    },
    "./tokens.widebot.css": "./src/tokens.widebot.css",
    "./tokens.hulul.css": "./src/tokens.hulul.css",
    "./tokens.aql.css": "./src/tokens.aql.css"
  }
}
```

Consumers import brand tokens via the package path:

```scss
@use '@mfe/shared-ui-tokens/tokens.widebot.css';
@use '@mfe/shared-ui-tokens/tokens.hulul.css';
@use '@mfe/shared-ui-tokens/tokens.aql.css';
```

This works because the workspace symlink in `node_modules/@mfe/shared-ui-tokens` points to the library's root, and the `exports` map resolves the CSS files. No TypeScript path aliases are needed.

## Common Pitfalls

**1. Keeping `paths` in `tsconfig.base.json` alongside project references**

Path aliases override the `exports`-based resolution that project references rely on. If `paths` entries remain, TypeScript resolves through them instead of through `node_modules` symlinks, bypassing the `composite` incremental cache:

```json
{
  "compilerOptions": {
    "composite": true,
    "paths": {
      "@mfe/shared-types": ["libs/shared/types/src/index.ts"]
    }
  }
}
```

Remove all `paths` entries when using project references. The workspace symlinks handle resolution.

**2. Forgetting to run `npm install` after adding a workspace dependency**

When you add `"@mfe/shared-types": "*"` to a project's `package.json`, the symlink is not created until the package manager runs install. Without the symlink, TypeScript reports `TS2307: Cannot find module '@mfe/shared-types'`:

```bash
# After adding a dependency to package.json
npm install
# Then sync references
nx sync
```

**3. Package names with multiple slashes**

npm package names allow at most one `/` (the scope separator). If your library was aliased as `@mfe/shared/types` via path aliases, this is not a valid package name. Flatten to `@mfe/shared-types`:

```json
{
  "name": "@mfe/shared-types"
}
```

Update all imports across the workspace:

```typescript
// Before (path alias)
import { BotConfig } from '@mfe/shared/types';

// After (package name)
import { BotConfig } from '@mfe/shared-types';
```

**4. Angular projects with `composite: true` failing to compile**

Angular's compiler does not support TypeScript's composite mode for Angular-specific files (components, directives, pipes). Setting `composite: true` in an Angular library's `tsconfig.lib.json` causes compilation errors:

```json
{
  "compilerOptions": {
    "composite": true
  }
}
```

For Angular projects, omit `composite` from project-level tsconfigs. The workspace symlinks and `references` arrays still provide correct build ordering and module resolution — you just do not get `.tsbuildinfo` caching for Angular compilation specifically. The Angular compiler has its own incremental caching mechanism.

**5. Circular references between projects**

TypeScript project references do not support circular dependencies. If `lib-a` references `lib-b` and `lib-b` references `lib-a`, `tsc --build` fails with an error. Run `nx graph` to visualise and resolve cycles before migrating:

```bash
nx graph
# Look for bidirectional edges between projects
```

Extract the shared code into a third library that both depend on.

## Advanced Patterns

### Hybrid Workspace: Angular Apps with Pure TS Libraries

The recommended architecture for the MFE platform:

```
                    ┌──────────────┐
                    │  tsconfig.   │
                    │  base.json   │
                    │ composite:   │
                    │   true       │
                    └──────┬───────┘
                           │
           ┌───────────────┼──────────────────┐
           │               │                  │
    ┌──────▼──────┐  ┌─────▼──────┐    ┌──────▼──────┐
    │ shared-types │  │ shared-ui  │    │   shell     │
    │  (pure TS)   │  │ (Angular)  │    │  (Angular)  │
    │ composite:   │  │ composite: │    │ composite:  │
    │   true       │  │   false    │    │   false     │
    │ .tsbuildinfo │  │ no cache   │    │ no cache    │
    └──────────────┘  └────────────┘    └─────────────┘
```

Pure TypeScript libraries (`shared-types`, `shared-util`) get full project reference benefits — incremental compilation, `.tsbuildinfo` caching, reduced memory. Angular libraries and apps use workspace symlinks for resolution but rely on Angular's own incremental mechanisms.

### Conditional Exports for Development vs Production

The `@mfe/source` custom condition lets TypeScript resolve to source files during development (for full type info and go-to-definition) while bundlers resolve to compiled output in production:

```json
{
  "exports": {
    ".": {
      "@mfe/source": "./src/index.ts",
      "types": "./src/index.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    }
  }
}
```

- **Development** — `customConditions: ["@mfe/source"]` in `tsconfig.base.json` resolves to `./src/index.ts`
- **Production build** — bundler resolves to `./dist/index.js` (compiled output)
- **Published package** — consumers without the custom condition get `./dist/index.js`

### Automated Reference Validation in CI

Add a CI step that verifies references are in sync:

```yaml
- name: Verify TypeScript references
  run: |
    nx sync --check
    if [ $? -ne 0 ]; then
      echo "TypeScript project references are out of sync. Run 'nx sync' locally."
      exit 1
    fi
```

## Testing

Validate the TypeScript project reference setup:

```typescript
// tools/tests/ts-project-refs.spec.ts
import { execSync } from 'node:child_process';
import { readFileSync, existsSync } from 'node:fs';
import { join } from 'node:path';
import { describe, it, expect } from 'vitest';

describe('TypeScript Project References', () => {
  const rootTsConfig = JSON.parse(
    readFileSync(join(process.cwd(), 'tsconfig.base.json'), 'utf-8')
  );

  it('composite is enabled in tsconfig.base.json', () => {
    expect(rootTsConfig.compilerOptions.composite).toBe(true);
  });

  it('declaration is enabled', () => {
    expect(rootTsConfig.compilerOptions.declaration).toBe(true);
  });

  it('moduleResolution is bundler', () => {
    expect(rootTsConfig.compilerOptions.moduleResolution).toBe('bundler');
  });

  it('no paths aliases in tsconfig.base.json', () => {
    expect(rootTsConfig.compilerOptions.paths).toBeUndefined();
  });

  it('solution tsconfig.json has references', () => {
    const solutionTsConfig = JSON.parse(
      readFileSync(join(process.cwd(), 'tsconfig.json'), 'utf-8')
    );
    expect(solutionTsConfig.references).toBeDefined();
    expect(solutionTsConfig.references.length).toBeGreaterThan(0);
  });

  it('shared libraries have package.json with exports', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const sharedLibs = projects.filter((p) => p.startsWith('shared-'));
    for (const lib of sharedLibs) {
      const config = JSON.parse(
        execSync(`nx show project ${lib} --json`, { encoding: 'utf-8' })
      ) as { root: string };

      const pkgJsonPath = join(config.root, 'package.json');
      expect(existsSync(pkgJsonPath), `${lib} missing package.json`).toBe(
        true
      );

      const pkgJson = JSON.parse(readFileSync(pkgJsonPath, 'utf-8'));
      expect(
        pkgJson.exports,
        `${lib} package.json missing exports field`
      ).toBeDefined();
    }
  });

  it('typecheck passes across all projects', () => {
    const output = execSync('nx run-many -t typecheck --parallel=5 2>&1', {
      encoding: 'utf-8',
    });
    expect(output).not.toContain('error TS');
  });
});
```

Run:

```bash
npx vitest run tools/tests/ts-project-refs.spec.ts
```

## Related Topics

- [3. Inferred tasks](./003-inferred-tasks.md) — `@nx/js/typescript` plugin infers `typecheck` and `build` targets from tsconfig files
- [22. nx sync](./022-nx-sync.md) — the sync command that keeps project references up to date
- [4. Task pipelines](./004-task-pipelines.md) — `dependsOn: ["^build"]` ensures referenced projects build before dependents
- [16. nx release](./016-nx-release.md) — publishable libraries need correct `exports` for npm consumers
- [15. Module boundary rules](./015-module-boundary-rules.md) — tags enforce architectural boundaries that project references formalise at the TypeScript level
