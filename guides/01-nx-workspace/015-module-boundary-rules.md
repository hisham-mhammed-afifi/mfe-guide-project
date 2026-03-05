# 15. Module Boundary Rules — NX Tags + @nx/eslint-plugin Enforcement

> **Domain:** NX 22 Workspace | **Stack:** NX 22, @nx/eslint-plugin, ESLint (flat config), Angular 21 | **Last verified:** Angular 21 / NX 22

## Overview

Module boundary rules prevent unplanned cross-dependencies between projects in an NX monorepo. Using tags on projects and the `@nx/enforce-module-boundaries` ESLint rule, you declaratively define which projects can depend on which — then NX enforces those rules at lint time. In an MFE workspace, this is critical: remotes must never import from other remotes, only from `libs/shared/`. Without enforcement, a single cross-remote import creates a hidden coupling that breaks independent deployability.

## Core Concepts

Every project in an NX workspace can be annotated with **tags** — string labels in `project.json` or `package.json`. Tags are free-form, but the convention is to use dimensional prefixes: `scope:analytics`, `type:feature`, `platform:web`. A project can have multiple tags across different dimensions.

The `@nx/enforce-module-boundaries` ESLint rule reads these tags and applies **dependency constraints** (`depConstraints`). Each constraint says: "projects with tag X can only depend on projects with tags Y, Z." When a developer writes an `import` statement that violates a constraint, the linter reports an error — in the IDE, in the terminal, and in CI.

### Tag Dimensions

A well-designed tag system uses two or three dimensions:

**Scope** — which domain or bounded context owns the project:
- `scope:shell` — the host application
- `scope:conversations` — the conversations remote and its libraries
- `scope:analytics` — the analytics remote and its libraries
- `scope:shared` — libraries consumed by multiple scopes

**Type** — the architectural layer:
- `type:app` — deployable applications (shell, remotes)
- `type:feature` — smart components with routing and state
- `type:ui` — presentational components, no business logic
- `type:data-access` — services, API clients, state stores
- `type:util` — pure functions, helpers, types, constants

**MFE role** (optional, MFE-specific):
- `mfe:host` — Module Federation host
- `mfe:remote` — Module Federation remote

### Constraint Logic

Constraints are applied with **AND** logic across all matching rules. If a project has tags `scope:analytics` and `type:feature`, every constraint where `sourceTag` matches either `scope:analytics` or `type:feature` applies. The project must satisfy all of them simultaneously.

The `depConstraints` array is processed top-to-bottom. All matching constraints are collected and enforced — it is not a first-match-wins system.

### What Gets Checked

The rule checks:
1. **TypeScript imports** — `import { X } from '@mfe/shared/types'` is checked against the project graph
2. **package.json dependencies** — if a library declares a dependency on another workspace package
3. **Dynamic imports** — `import('@mfe/conversations/feature')` is also checked
4. **Barrel re-exports** — transitive imports through `index.ts` barrels

The rule does **not** check runtime dependencies (HTTP calls, postMessage, custom events). Those require architectural review, not lint rules.

## Implementation

### Setting Up Tags

Assign tags to every project. For MFE apps:

```json
{
  "name": "shell",
  "tags": ["scope:shell", "type:app", "mfe:host"]
}
```

```json
{
  "name": "remote-analytics",
  "tags": ["scope:analytics", "type:app", "mfe:remote"]
}
```

For shared libraries:

```json
{
  "name": "shared-ui-tokens",
  "tags": ["scope:shared", "type:ui"]
}
```

```json
{
  "name": "shared-types",
  "tags": ["scope:shared", "type:util"]
}
```

For domain libraries:

```json
{
  "name": "analytics-feature-dashboard",
  "tags": ["scope:analytics", "type:feature"]
}
```

```json
{
  "name": "analytics-data-access",
  "tags": ["scope:analytics", "type:data-access"]
}
```

### Configuring the ESLint Rule (Flat Config)

NX 22 uses ESLint flat config by default:

```javascript
// eslint.config.mjs
import nx from '@nx/eslint-plugin';

export default [
  ...nx.configs['flat/base'],
  ...nx.configs['flat/typescript'],
  ...nx.configs['flat/javascript'],
  {
    files: ['**/*.ts', '**/*.tsx', '**/*.js', '**/*.jsx'],
    rules: {
      '@nx/enforce-module-boundaries': [
        'error',
        {
          enforceBuildableLibDependency: true,
          allow: [],
          depConstraints: [
            // === Scope dimension ===
            {
              sourceTag: 'scope:shell',
              onlyDependOnLibsWithTags: ['scope:shell', 'scope:shared'],
            },
            {
              sourceTag: 'scope:analytics',
              onlyDependOnLibsWithTags: ['scope:analytics', 'scope:shared'],
            },
            {
              sourceTag: 'scope:conversations',
              onlyDependOnLibsWithTags: [
                'scope:conversations',
                'scope:shared',
              ],
            },
            {
              sourceTag: 'scope:shared',
              onlyDependOnLibsWithTags: ['scope:shared'],
            },

            // === Type dimension ===
            {
              sourceTag: 'type:app',
              onlyDependOnLibsWithTags: [
                'type:feature',
                'type:ui',
                'type:data-access',
                'type:util',
              ],
            },
            {
              sourceTag: 'type:feature',
              onlyDependOnLibsWithTags: [
                'type:ui',
                'type:data-access',
                'type:util',
              ],
            },
            {
              sourceTag: 'type:ui',
              onlyDependOnLibsWithTags: ['type:ui', 'type:util'],
            },
            {
              sourceTag: 'type:data-access',
              onlyDependOnLibsWithTags: ['type:data-access', 'type:util'],
            },
            {
              sourceTag: 'type:util',
              onlyDependOnLibsWithTags: ['type:util'],
            },

            // === MFE dimension ===
            {
              sourceTag: 'mfe:remote',
              notDependOnLibsWithTags: ['mfe:host', 'mfe:remote'],
            },
            {
              sourceTag: 'mfe:host',
              notDependOnLibsWithTags: ['mfe:remote'],
            },
          ],
        },
      ],
    },
  },
];
```

### Using `allSourceTags` for Complex Constraints

When a single `sourceTag` is not precise enough, use `allSourceTags` to combine conditions:

```javascript
{
  // Only applies to projects tagged BOTH scope:analytics AND type:ui
  allSourceTags: ['scope:analytics', 'type:ui'],
  onlyDependOnLibsWithTags: ['scope:shared', 'type:ui', 'type:util'],
  bannedExternalImports: ['@ngrx/*'],
}
```

This constraint prevents analytics UI components from importing NgRx directly — state management belongs in `type:data-access`, not in presentational components.

### Banning External Imports

Prevent specific npm packages from being used in certain project types:

```javascript
{
  sourceTag: 'type:util',
  onlyDependOnLibsWithTags: ['type:util'],
  bannedExternalImports: ['@angular/router', '@angular/forms', 'rxjs'],
}
```

Utility libraries should be framework-agnostic. Banning Angular-specific imports ensures they remain portable.

```javascript
{
  sourceTag: 'mfe:remote',
  bannedExternalImports: ['@angular/platform-browser'],
  // Remotes should not call bootstrapApplication — the shell does that
}
```

### Using `notDependOnLibsWithTags`

The inverse constraint — "this project must NOT depend on projects with these tags":

```javascript
{
  sourceTag: 'mfe:remote',
  notDependOnLibsWithTags: ['mfe:remote'],
  // Remotes cannot import from other remotes — the core MFE rule
}
```

This is the single most important boundary rule in an MFE workspace. If `remote-analytics` imports from `remote-conversations`, they cannot be deployed independently.

## NX Monorepo Integration

Tags are set in each project's `project.json`:

```
libs/
├── shared/
│   ├── types/              ← scope:shared, type:util
│   ├── ui-tokens/          ← scope:shared, type:ui
│   ├── ui-components/      ← scope:shared, type:ui
│   └── data-access-auth/   ← scope:shared, type:data-access
├── analytics/
│   ├── feature-dashboard/  ← scope:analytics, type:feature
│   ├── data-access/        ← scope:analytics, type:data-access
│   └── ui-charts/          ← scope:analytics, type:ui
└── conversations/
    ├── feature-inbox/      ← scope:conversations, type:feature
    └── data-access/        ← scope:conversations, type:data-access
```

Generator commands that set tags automatically:

```bash
# Generate a shared util library with correct tags
nx g @nx/angular:library shared-types \
  --directory=libs/shared/types \
  --tags="scope:shared,type:util" \
  --standalone --buildable=false

# Generate a domain feature library
nx g @nx/angular:library analytics-feature-dashboard \
  --directory=libs/analytics/feature-dashboard \
  --tags="scope:analytics,type:feature" \
  --standalone --prefix=analytics

# Run lint to check boundaries
nx affected -t lint

# Lint a specific project
nx lint remote-analytics
```

ESLint config location:

- `eslint.config.mjs` — root ESLint flat config with `@nx/enforce-module-boundaries` rule
- Each project can extend the root config or add project-specific overrides

Install dependencies:

```bash
nx add @nx/eslint-plugin
```

## Multi-Brand Considerations

Brand-specific code should be minimal, but when it exists, use tags to prevent brand leakage across scopes:

```javascript
// Constraint: brand-specific libraries stay in their scope
{
  sourceTag: 'scope:analytics',
  notDependOnLibsWithTags: ['brand:widebot-only', 'brand:hulul-only', 'brand:aql-only'],
}
```

The shared UI tokens library (`scope:shared`, `type:ui`) contains all three brand token files (`tokens.widebot.css`, `tokens.hulul.css`, `tokens.aql.css`). It is tagged `scope:shared` so every remote can import it. But if a team creates a WideBot-specific component library, tag it `brand:widebot-only` and prevent other scopes from depending on it.

The recommended approach — brand resolution via `data-brand` attribute and CSS custom properties — means most libraries are brand-agnostic and need no brand tag. Only add brand tags when code genuinely varies by brand at the TypeScript level (e.g. brand-specific API endpoints or feature flags).

## Common Pitfalls

**1. Leaving projects untagged**

An untagged project cannot depend on any other project. Developers see cryptic lint errors like "A project without tags cannot depend on any other project." The fix is not adding a wildcard constraint — it is tagging the project properly:

```json
{
  "name": "remote-analytics",
  "tags": []
}
```

Fix:

```json
{
  "name": "remote-analytics",
  "tags": ["scope:analytics", "type:app", "mfe:remote"]
}
```

A custom generator (see topic 13) should enforce that every project gets tags at creation time.

**2. Adding `{ sourceTag: "*", onlyDependOnLibsWithTags: ["*"] }` as a catch-all**

This wildcard constraint disables all boundary enforcement. It is sometimes added "temporarily" to silence lint errors and never removed:

```javascript
// Wrong — disables all boundaries
depConstraints: [
  { sourceTag: '*', onlyDependOnLibsWithTags: ['*'] },
]
```

Instead, define constraints for every tag dimension. If a constraint is missing, add it — do not bypass the system.

**3. Forgetting the MFE-critical "no remote-to-remote" rule**

Without an explicit constraint preventing remotes from importing each other, a developer can `import { AnalyticsService } from '@mfe/analytics/data-access'` inside `remote-conversations`. This compiles fine locally but breaks independent deployment — the remote now has a build-time dependency on another remote's source code:

```javascript
// Must be present in every MFE workspace
{
  sourceTag: 'mfe:remote',
  notDependOnLibsWithTags: ['mfe:remote', 'mfe:host'],
}
```

Cross-remote communication should happen through shared contracts (`libs/shared/types/`) and runtime mechanisms (custom events, shell-mediated signals), never through direct imports.

**4. Constraints that are too granular, creating maintenance burden**

With 5 scopes and 4 types, you need at most 9 constraints (5 scope + 4 type). Some teams create per-project constraints (`sourceTag: 'project:remote-analytics'`), leading to dozens of rules that nobody maintains. Keep constraints at the dimension level, not the project level.

**5. Not running lint in CI**

Boundary rules only work if lint runs in CI on every PR. Without it, developers can bypass rules locally with `// eslint-disable-next-line` and push code that violates boundaries:

```yaml
# .github/workflows/ci.yml
- name: Lint affected
  run: nx affected -t lint --parallel=3
```

## Advanced Patterns

### Architecture Fitness Function: Boundary Violation Trend

Track the number of boundary violations over time as a fitness function. Create a script that runs lint in dry-run mode and counts violations:

```typescript
// tools/scripts/boundary-audit.ts
import { execSync } from 'node:child_process';

const output = execSync('nx run-many -t lint --all --parallel=5 2>&1', {
  encoding: 'utf-8',
  env: { ...process.env, FORCE_COLOR: '0' },
});

const violations = (output.match(/@nx\/enforce-module-boundaries/g) ?? []).length;

console.log(`Module boundary violations: ${violations}`);

if (violations > 0) {
  console.log('\nViolation details:');
  const lines = output.split('\n');
  for (const line of lines) {
    if (line.includes('enforce-module-boundaries')) {
      console.log(`  ${line.trim()}`);
    }
  }
  process.exit(1);
}
```

Run in CI alongside lint:

```bash
npx tsx tools/scripts/boundary-audit.ts
```

### Dynamic Constraint Generation from Project Graph

For large workspaces, generate constraints programmatically rather than maintaining them by hand:

```typescript
// tools/scripts/generate-constraints.ts
import { execSync } from 'node:child_process';

interface ProjectConfig {
  name: string;
  tags?: string[];
}

const projects = JSON.parse(
  execSync('nx show projects --json', { encoding: 'utf-8' })
) as string[];

const scopes = new Set<string>();
const types = new Set<string>();

for (const project of projects) {
  const config = JSON.parse(
    execSync(`nx show project ${project} --json`, { encoding: 'utf-8' })
  ) as ProjectConfig;

  for (const tag of config.tags ?? []) {
    if (tag.startsWith('scope:')) scopes.add(tag);
    if (tag.startsWith('type:')) types.add(tag);
  }
}

console.log('Discovered scopes:', [...scopes]);
console.log('Discovered types:', [...types]);

// Validate: every app-type project should have both scope and type tags
for (const project of projects) {
  const config = JSON.parse(
    execSync(`nx show project ${project} --json`, { encoding: 'utf-8' })
  ) as ProjectConfig;

  const tags = config.tags ?? [];
  const hasScope = tags.some((t) => t.startsWith('scope:'));
  const hasType = tags.some((t) => t.startsWith('type:'));

  if (!hasScope || !hasType) {
    console.warn(`WARNING: ${project} missing scope or type tag: [${tags.join(', ')}]`);
  }
}
```

### Layered Constraint Hierarchy for MFE

Define a strict architectural hierarchy that maps to the MFE deployment model:

```
┌─────────────────────────────────┐
│         type:app (shell/remotes)│  ← can depend on everything below
├─────────────────────────────────┤
│         type:feature            │  ← smart components, routing
├─────────────────────────────────┤
│         type:data-access        │  ← services, stores, API clients
├─────────────────────────────────┤
│         type:ui                 │  ← presentational components
├─────────────────────────────────┤
│         type:util               │  ← pure functions, types, constants
└─────────────────────────────────┘
```

Dependencies only flow downward. A `type:ui` library can never import from `type:feature` or `type:data-access`. This prevents the common pattern of UI components pulling in business logic, which makes them untestable in Storybook and non-reusable across domains.

## Testing

Validate that the ESLint configuration and tags are correct:

```typescript
// tools/tests/module-boundaries.spec.ts
import { execSync } from 'node:child_process';
import { describe, it, expect } from 'vitest';

interface ProjectConfig {
  name: string;
  tags?: string[];
}

describe('Module Boundary Rules', () => {
  const getProjectConfig = (name: string): ProjectConfig =>
    JSON.parse(
      execSync(`nx show project ${name} --json`, { encoding: 'utf-8' })
    );

  it('all MFE apps have scope, type, and mfe tags', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const mfeApps = projects.filter(
      (p) => p === 'shell' || p.startsWith('remote-')
    );

    for (const app of mfeApps) {
      const config = getProjectConfig(app);
      const tags = config.tags ?? [];

      expect(
        tags.some((t) => t.startsWith('scope:')),
        `${app} missing scope tag`
      ).toBe(true);

      expect(
        tags.some((t) => t.startsWith('type:')),
        `${app} missing type tag`
      ).toBe(true);

      expect(
        tags.some((t) => t.startsWith('mfe:')),
        `${app} missing mfe tag`
      ).toBe(true);
    }
  });

  it('shared libraries have scope:shared tag', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const sharedLibs = projects.filter((p) => p.startsWith('shared-'));

    for (const lib of sharedLibs) {
      const config = getProjectConfig(lib);
      expect(
        config.tags,
        `${lib} missing scope:shared tag`
      ).toContain('scope:shared');
    }
  });

  it('lint passes without boundary violations', () => {
    const result = execSync('nx run-many -t lint --all --parallel=5 2>&1', {
      encoding: 'utf-8',
      env: { ...process.env, FORCE_COLOR: '0' },
    });

    expect(result).not.toContain('@nx/enforce-module-boundaries');
  });

  it('remotes do not have mfe:host tag', () => {
    const projects = JSON.parse(
      execSync('nx show projects --json', { encoding: 'utf-8' })
    ) as string[];

    const remotes = projects.filter((p) => p.startsWith('remote-'));

    for (const remote of remotes) {
      const config = getProjectConfig(remote);
      expect(config.tags).not.toContain('mfe:host');
      expect(config.tags).toContain('mfe:remote');
    }
  });
});
```

Run:

```bash
npx vitest run tools/tests/module-boundaries.spec.ts
```

## Related Topics

- [2. Project graph and dependency tracking](./002-project-graph-dependency-tracking.md) — the graph that boundary rules enforce constraints against
- [14. Crystal plugin system](./014-crystal-plugin-system.md) — plugins that auto-tag projects based on config file presence
- [13. Custom executors and generators](./013-custom-executors-and-generators.md) — generators that assign tags at project creation time
- 41. Module Federation with Rspack — the host/remote architecture that boundary rules protect
- 87. Shared library contracts via InjectionToken — the pattern that replaces cross-remote imports with shared contracts
