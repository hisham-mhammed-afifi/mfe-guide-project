# 42. Zoneless as Angular 21 Default — New Apps Exclude zone.js; `onpush_zoneless_migration` Schematic

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Angular 21 makes zoneless change detection the default for new applications. Running `ng new` or `nx g @nx/angular:application` generates a project with no zone.js dependency — change detection is driven by signals, template events, and explicit `markForCheck()` calls. For existing applications, the `onpush_zoneless_migration` tool analyses your codebase and produces a step-by-step plan to migrate components to `OnPush` and remove zone.js. In an MFE platform with multiple remotes, this migration must be coordinated across the workspace to avoid mixed zone/zoneless behaviour.

## Core Concepts

### What Changed in Angular 21

Angular 21 introduces three changes to the default project setup:

1. **No zone.js polyfill** — `angular.json` / `project.json` no longer lists `zone.js` in the `polyfills` array. The package is not installed.
2. **No `provideZoneChangeDetection()`** — the default bootstrap config uses `provideZonelessChangeDetection()` (or omits it entirely, since zoneless is the default).
3. **`OnPush` as recommended default** — the Angular team recommends `OnPush` for all application components. The roadmap includes making `OnPush` the default `changeDetection` strategy.

Existing applications migrated via `nx migrate` or `ng update` are **not** automatically converted. Zone.js remains in their polyfills and `provideZoneChangeDetection()` stays in their bootstrap config. Migration is opt-in.

### The `onpush_zoneless_migration` Tool

This is an Angular-provided analysis tool available through the Angular MCP server (and as a CLI schematic). It:

1. Scans all components in the project.
2. Identifies components that use the `Default` change detection strategy.
3. Detects patterns that depend on zone.js (e.g., mutable state in `setTimeout`, reliance on `NgZone.onStable`).
4. Produces a prioritised migration plan: which components to convert to `OnPush` first, which need code changes (replace mutable properties with signals), and which can be converted as-is.

Usage:

```bash
ng generate @angular/core:onpush-zoneless-migration
```

The schematic does not modify code — it generates a report. You apply the changes manually or with the assistance of the migration plan.

### Migration Strategy for Existing Apps

The recommended approach is phased:

**Phase 1 — OnPush everywhere.** Switch all components to `ChangeDetectionStrategy.OnPush`. This is safe even with zone.js still loaded — `OnPush` components work correctly in zone-based apps. This phase reveals which components silently depend on zone.js to trigger change detection.

**Phase 2 — Fix zone-dependent code.** For each component that breaks under `OnPush`, convert mutable class properties to signals, replace `NgZone.onStable` with `afterNextRender()`, and replace `setTimeout`-based state mutations with signal updates.

**Phase 3 — Switch to zoneless.** Replace `provideZoneChangeDetection()` with `provideZonelessChangeDetection()` in the shell and all remotes.

**Phase 4 — Remove zone.js.** Delete `zone.js` from polyfills and uninstall the package.

### What Triggers Change Detection in Zoneless Angular 21

Without zone.js, Angular relies on explicit notifications:

| Trigger | How It Works |
|---------|-------------|
| Signal update read in template | Signal setter marks the component and ancestors dirty |
| Template event binding | `(click)`, `(input)`, etc. run the handler then schedule CD |
| `AsyncPipe` | Calls `markForCheck()` internally when the Observable emits |
| `ChangeDetectorRef.markForCheck()` | Manual escape hatch for imperative code |
| `ComponentRef.setInput()` | Programmatic input setting marks the component dirty |

Anything not in this list — `setTimeout`, `Promise.then`, `setInterval`, `requestAnimationFrame`, third-party callbacks — does **not** trigger change detection.

### `provideCheckNoChangesConfig()`

A development-time verification tool that periodically re-checks all template bindings:

```typescript
provideCheckNoChangesConfig({ exhaustive: true, interval: 500 })
```

If a binding has changed without a proper notification, Angular throws `ExpressionChangedAfterItHasBeenCheckedError`. Run this during development and in CI to catch zone-dependent code before it reaches production.

## Implementation

### New Angular 21 App Config (Default)

A freshly generated Angular 21 application has this config:

```typescript
// apps/dashboard-remote/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withFetch } from '@angular/common/http';
import { APP_ROUTES } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(APP_ROUTES),
    provideHttpClient(withFetch()),
  ],
};
```

No zone.js import. No `provideZoneChangeDetection()`. No `polyfills.ts` file.

### Migrating an Existing Component from Default to OnPush + Signals

**Before (zone-dependent, Default strategy):**

```typescript
// DEPRECATED pattern — relies on Zone.js
import { Component } from '@angular/core';
import { UserService } from '@mfe/shared/data-access-user';

@Component({
  selector: 'mfe-user-profile',
  standalone: true,
  template: `
    <h2>{{ user?.name }}</h2>
    <p>{{ user?.email }}</p>
  `,
})
export class UserProfileComponent {
  user: User | null = null;

  constructor(private userService: UserService) {
    this.userService.getUser().subscribe(u => {
      this.user = u; // Zone.js detects subscribe callback, triggers CD
    });
  }
}
```

**After (zoneless-compatible, OnPush + signals):**

```typescript
// libs/shared/feature-user-profile/src/lib/user-profile.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { UserService, User } from '@mfe/shared/data-access-user';

@Component({
  selector: 'mfe-user-profile',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let user = userData();
    @if (user) {
      <h2>{{ user.name }}</h2>
      <p>{{ user.email }}</p>
    }
  `,
})
export class UserProfileComponent {
  private readonly userService = inject(UserService);
  readonly userData = toSignal(this.userService.getUser(), { initialValue: null });
}
```

Key changes:
- `ChangeDetectionStrategy.OnPush` added.
- `inject()` replaces constructor injection.
- `toSignal()` converts the Observable to a signal — template reads signal, triggering CD automatically.
- `@let` + `@if` replace the nullable property + optional chaining.

### Running the Migration Schematic

```bash
# Step 1 — Run the analysis
ng generate @angular/core:onpush-zoneless-migration

# Step 2 — Review the generated report
# The schematic outputs a migration plan listing:
# - Components already on OnPush (no action)
# - Components safe to convert (no zone dependency detected)
# - Components requiring manual changes (zone-dependent patterns found)

# Step 3 — Apply OnPush to safe components
# For NX workspaces, scope to specific projects:
nx g @angular/core:onpush-zoneless-migration --project=inbox-remote
```

### Workspace-Wide `OnPush` Enforcement with ESLint

After migration, enforce `OnPush` for all new components:

```json
// .eslintrc.json (root)
{
  "rules": {
    "@angular-eslint/prefer-on-push-component-change-detection": "error"
  }
}
```

This prevents new `Default` strategy components from being introduced.

## NX Monorepo Integration

### Per-App Migration

In an NX monorepo with multiple applications (shell + remotes), migrate each app independently:

```bash
# Migrate shell first
nx g @angular/core:onpush-zoneless-migration --project=shell

# Then each remote
nx g @angular/core:onpush-zoneless-migration --project=inbox-remote
nx g @angular/core:onpush-zoneless-migration --project=analytics-remote
nx g @angular/core:onpush-zoneless-migration --project=settings-remote
```

### Build Config Cleanup

For each migrated app, update `project.json`:

```json
// apps/shell/project.json
{
  "targets": {
    "build": {
      "options": {
        "polyfills": []
      }
    },
    "test": {
      "options": {
        "polyfills": []
      }
    }
  }
}
```

### NX 22.3+ Default

NX 22.3 (with Angular 21 support) generates zoneless apps by default:

```bash
nx g @nx/angular:application inbox-remote \
  --directory=apps/inbox-remote \
  --prefix=mfe \
  --standalone \
  --changeDetection=OnPush
```

The generated `app.config.ts` includes `provideZonelessChangeDetection()` and no zone.js polyfill.

### Shared Libraries

Libraries under `libs/` do not have their own bootstrap config — they inherit the zone/zoneless setting from the consuming application. However, all library components should use `OnPush`:

```bash
nx g @nx/angular:component bot-card \
  --project=shared-ui-bot-card \
  --changeDetection=OnPush \
  --standalone
```

### Module Federation Considerations

When the shell is zoneless but a legacy remote still expects zone.js:

1. **Keep zone.js in the shell's polyfills temporarily** — zone.js can coexist with `provideZonelessChangeDetection()`. The shell runs zoneless; zone.js is loaded for the legacy remote.
2. **Do NOT share zone.js** in Module Federation `shared` config — each app should control its own zone.js dependency.
3. **Migrate remotes one at a time** — once a remote passes the `onpush_zoneless_migration` analysis, remove its zone.js dependency.
4. **Remove zone.js from polyfills** only when all apps are migrated.

## Multi-Brand Considerations

The zoneless migration is brand-independent — all brands (WideBot, Hulul, AQL) run the same Angular runtime. The brand signal pattern already follows zoneless best practices:

```typescript
// Already zoneless-compatible — signal-based
@Injectable({ providedIn: 'root' })
export class BrandService {
  readonly activeBrand = signal<Brand>(this.resolveBrand());

  private resolveBrand(): Brand {
    const host = window.location.hostname;
    if (host.includes('hulul')) return HULUL_BRAND;
    if (host.includes('aql')) return AQL_BRAND;
    return WIDEBOT_BRAND;
  }
}
```

| Brand | `primaryColor` | `radius` | `baseTypeScale` |
|-------|----------------|----------|-----------------|
| WideBot | `#ff5200` | `0.625rem` | `16px` |
| Hulul | `#3434ff` | `0.75rem` | `16px` |
| AQL | `#9900ff` | `0.875rem` | `14px` |

The migration schematic does not analyse brand-specific code differently. Ensure brand-conditional logic (in interceptors, guards, or components) uses signals or reactive patterns rather than mutable properties.

## Common Pitfalls

### 1. Running `ng update` and Assuming Zoneless Is Automatic

**Wrong assumption:** "I updated to Angular 21, so my app is now zoneless."

`ng update` / `nx migrate` does not change existing apps to zoneless. Zone.js stays in polyfills and `provideZoneChangeDetection()` stays in the bootstrap config.

**Fix:** Explicitly follow the four-phase migration: OnPush → fix zone-dependent code → switch provider → remove zone.js.

### 2. Converting to `OnPush` Without Fixing Mutable State

**Wrong:**

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush, // Just added this
  template: `<span>{{ count }}</span>`,
})
export class CounterComponent {
  count = 0;

  increment(): void {
    this.count++; // Never updates the template — OnPush doesn't detect this
  }
}
```

Switching to `OnPush` without converting `count` to a signal means the template never updates on `increment()` (unless called from a template event, which does trigger CD for that component).

**Fix:** Convert to a signal:

```typescript
readonly count = signal(0);
increment(): void { this.count.update(c => c + 1); }
```

### 3. Migrating Shell Before Remotes in Module Federation

If the shell switches to zoneless and removes zone.js from polyfills, but a remote's code depends on zone.js, the remote silently breaks — its async operations no longer trigger change detection.

**Fix:** Keep zone.js loaded (as a polyfill) until **all** remotes are migrated. The shell can use `provideZonelessChangeDetection()` with zone.js still on the page — this is explicitly supported. Remove zone.js only when every app in the workspace is zoneless-ready.

### 4. Ignoring the `provideCheckNoChangesConfig` Verification Step

Skipping the exhaustive check means zone-dependent components pass tests (because `fixture.detectChanges()` manually triggers CD) but fail in production where no manual trigger exists.

**Fix:** Add exhaustive checking to CI:

```typescript
// test-setup.ts
TestBed.configureTestingModule({
  providers: [
    provideZonelessChangeDetection(),
    provideCheckNoChangesConfig({ exhaustive: true, interval: 100 }),
  ],
});
```

### 5. SSR App Losing Async Data After Migration

Without zone.js, Angular's SSR serialiser does not know to wait for `setTimeout` or untracked Promises. The server renders the initial state (empty) and sends it to the client.

**Fix:** Use `PendingTasks` for SSR-critical async work:

```typescript
import { PendingTasks, inject } from '@angular/core';

const tasks = inject(PendingTasks);
tasks.run(async () => {
  const data = await fetchCriticalData();
  this.state.set(data);
});
```

## Advanced Patterns

### Gradual Migration with Parallel Test Suites

Run two test configurations in CI — one with zone.js, one without — to track migration progress:

```json
// nx.json
{
  "targetDefaults": {
    "test-zoneless": {
      "executor": "@nx/vite:test",
      "options": {
        "config": "vitest.zoneless.config.ts"
      }
    }
  }
}
```

```typescript
// vitest.zoneless.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    setupFiles: ['./src/test-setup-zoneless.ts'],
  },
});
```

```typescript
// src/test-setup-zoneless.ts
import { provideZonelessChangeDetection, provideCheckNoChangesConfig } from '@angular/core';
import { TestBed } from '@angular/core/testing';

TestBed.initTestEnvironment([], {
  providers: [
    provideZonelessChangeDetection(),
    provideCheckNoChangesConfig({ exhaustive: true, interval: 100 }),
  ],
});
```

Run both targets:

```bash
nx run-many -t test          # Existing tests with zone.js
nx run-many -t test-zoneless  # Same tests, zoneless mode
```

Track the failure delta — when `test-zoneless` reaches zero failures, you are ready to switch.

### Automated OnPush Conversion with `ng generate`

For bulk conversion of components to `OnPush`, combine the migration schematic with a workspace-wide find-and-replace:

```bash
# Run the migration analysis first
ng generate @angular/core:onpush-zoneless-migration --dry-run

# For components flagged as "safe to convert", apply OnPush:
# NX generators already support --changeDetection=OnPush for new components
# For existing components, the schematic modifies the decorator
ng generate @angular/core:onpush-zoneless-migration --apply
```

After bulk conversion, run the full test suite to verify nothing breaks, then enforce `OnPush` via the ESLint rule.

### Migration Tracking Dashboard

For large MFE workspaces, track migration progress per project:

```bash
# Count components by change detection strategy
nx affected --target=lint 2>/dev/null
grep -r "changeDetection:" libs/ apps/ --include="*.ts" | \
  grep -c "ChangeDetectionStrategy.Default"
# Target: 0

grep -r "changeDetection:" libs/ apps/ --include="*.ts" | \
  grep -c "ChangeDetectionStrategy.OnPush"
# Target: all components
```

## Testing

### Verifying a Migrated Component

```typescript
// libs/shared/feature-user-profile/src/lib/user-profile.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { UserProfileComponent } from './user-profile.component';
import { UserService } from '@mfe/shared/data-access-user';
import { of } from 'rxjs';

describe('UserProfileComponent (zoneless)', () => {
  let fixture: ComponentFixture<UserProfileComponent>;

  const mockUser = { name: 'Ahmed', email: 'ahmed@widebot.io' };
  const mockUserService = {
    getUser: () => of(mockUser),
  };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [UserProfileComponent],
      providers: [
        provideZonelessChangeDetection(),
        { provide: UserService, useValue: mockUserService },
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(UserProfileComponent);
  });

  it('should render user data from signal', async () => {
    await fixture.whenStable();

    const name = fixture.nativeElement.querySelector('h2');
    expect(name?.textContent).toContain('Ahmed');

    const email = fixture.nativeElement.querySelector('p');
    expect(email?.textContent).toContain('ahmed@widebot.io');
  });

  it('should not render when user is null', async () => {
    const emptyService = { getUser: () => of(null) };
    TestBed.overrideProvider(UserService, { useValue: emptyService });

    fixture = TestBed.createComponent(UserProfileComponent);
    await fixture.whenStable();

    const name = fixture.nativeElement.querySelector('h2');
    expect(name).toBeNull();
  });
});
```

Use `await fixture.whenStable()` instead of `fixture.detectChanges()` — it waits for the zoneless scheduler to process all pending notifications, matching production behaviour.

## Related Topics

- [41. provideZonelessChangeDetection()](guides/02-angular-21-core/041-providezonelesschangedetection.md) — the stable API that powers zoneless; this guide covers the Angular 21 default and migration tooling
- [43. Zone.js migration path](guides/02-angular-21-core/) — handling third-party libraries that still depend on zone.js
- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — signals are the primary change detection trigger in zoneless mode
- [24. Standalone components](guides/02-angular-21-core/024-standalone-components.md) — standalone + OnPush is the foundation of the zoneless architecture
