# 41. `provideZonelessChangeDetection()` — Stable Since v20.2

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`provideZonelessChangeDetection()` removes Zone.js from Angular's change detection pipeline, replacing implicit async-event monitoring with explicit notifications through signals, template events, and `markForCheck()`. Introduced experimentally in v18, promoted to developer preview in v20, and stabilised in v20.2, it is now the **default** in Angular 21 — new apps no longer include Zone.js. In an MFE platform where shell and remotes share a single Angular runtime, going zoneless eliminates the most common source of over-rendering and reduces the shared bundle by ~45 KB.

## Core Concepts

### How Zone.js Change Detection Works (Legacy)

Zone.js monkey-patches every browser async API — `setTimeout`, `Promise`, `addEventListener`, `XMLHttpRequest`, `fetch`, `MutationObserver`, and more. After each patched operation completes, Angular runs change detection from the root component downward. This is convenient — developers never need to think about when the UI updates — but wasteful. A `setTimeout` in a logging service triggers a full component tree check even though no template binding changed.

### How Zoneless Change Detection Works

Without Zone.js, Angular schedules change detection only when explicitly notified. The notification sources are:

1. **Signal updates read in templates** — when a signal's value changes and a template expression reads that signal, Angular marks the component and its ancestors dirty.
2. **Bound template event listeners** — `(click)`, `(input)`, `(submit)`, and other DOM events bound in templates trigger change detection after the handler executes.
3. **`AsyncPipe`** — internally calls `ChangeDetectorRef.markForCheck()` when the Observable emits.
4. **`ChangeDetectorRef.markForCheck()`** — the manual escape hatch for imperative code.
5. **`ComponentRef.setInput()`** — programmatically setting an input marks the component dirty.

If none of these happen, Angular does **nothing**. A `setTimeout` that modifies a class property will not update the template unless the property is a signal or the code calls `markForCheck()`.

### `provideZonelessChangeDetection()`

This provider function configures the application to use the zoneless scheduler. In Angular 21, new applications are zoneless by default — the function is implicitly applied. For apps migrating from older versions, it replaces `provideZoneChangeDetection()`:

```typescript
// Before (zone-based)
bootstrapApplication(AppComponent, {
  providers: [provideZoneChangeDetection({ eventCoalescing: true })],
});

// After (zoneless)
bootstrapApplication(AppComponent, {
  providers: [provideZonelessChangeDetection()],
});
```

The function returns `EnvironmentProviders` and belongs in the `ApplicationConfig.providers` array.

### `provideExperimentalZonelessChangeDetection()` (Deprecated)

This was the experimental API from Angular 18-19. It is **deprecated** in v20+ — replace it with `provideZonelessChangeDetection()`. The behaviour is identical; only the name and stability guarantee changed.

### `OnPush` and Zoneless

`ChangeDetectionStrategy.OnPush` is not strictly required for zoneless, but it is **strongly recommended**. With `OnPush`, a component only checks when its inputs change or it is explicitly marked dirty — aligning perfectly with the zoneless model. Components using the `Default` strategy still work but must rely on signals or `markForCheck()` to trigger updates.

In this guide's code standards, all components use `OnPush`. Combined with zoneless, this means change detection runs only for components with actual state changes — the most efficient configuration.

### Removing Zone.js

After switching to `provideZonelessChangeDetection()`, remove Zone.js completely:

1. Delete `zone.js` and `zone.js/testing` from the `polyfills` array in `angular.json` or `project.json`.
2. Remove any `import 'zone.js';` from `polyfills.ts`.
3. Uninstall: `npm uninstall zone.js`.

Angular 21 new projects do not include Zone.js at all. The build will emit warning `NG0914` if Zone.js polyfills are still referenced.

### What Breaks Without Zone.js

Code patterns that relied on Zone.js patching to trigger change detection:

- **`setTimeout` / `setInterval`** that mutate component state — the mutation is invisible to Angular.
- **Raw `Promise` chains** that update class properties — no change detection after resolution.
- **`NgZone.onMicrotaskEmpty`** / `NgZone.onStable` / `NgZone.isStable` — these observables never emit in a zoneless app.
- **Third-party libraries** that patch or depend on Zone.js (some older Angular Material versions, some animation libraries).

### `NgZone` Compatibility

`NgZone.run()` and `NgZone.runOutsideAngular()` still work in zoneless apps — they are no-ops but do not throw. This allows shared code to be zone-agnostic. However, `NgZone.onStable`, `NgZone.onUnstable`, and `NgZone.onMicrotaskEmpty` never emit, so any code waiting on them will hang.

## Implementation

### Shell Bootstrap with Zoneless

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { SHELL_ROUTES } from './shell.routes';
import { authInterceptor } from '@mfe/shared/util-auth-interceptor';
import { tenantInterceptor } from '@mfe/shared/util-tenant-interceptor';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { BrandService } from '@mfe/shell/util-brand';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(SHELL_ROUTES, withComponentInputBinding()),
    provideHttpClient(withFetch(), withInterceptors([authInterceptor, tenantInterceptor])),
    { provide: BRAND_SERVICE, useClass: BrandService },
  ],
};
```

```typescript
// apps/shell/src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { ShellComponent } from './app/shell.component';

bootstrapApplication(ShellComponent, appConfig).catch(console.error);
```

### Migrating a Component from Zone-Dependent to Zoneless

**Before (zone-dependent):**

```typescript
// DEPRECATED pattern — relies on Zone.js to detect property changes
@Component({
  template: `<span>{{ counter }}</span>`,
})
export class CounterComponent implements OnInit {
  counter = 0;

  ngOnInit(): void {
    setInterval(() => {
      this.counter++; // Zone.js patches setInterval, triggers CD
    }, 1000);
  }
}
```

**After (zoneless-compatible):**

```typescript
// libs/shared/ui-counter/src/lib/counter.component.ts
import { Component, ChangeDetectionStrategy, signal, DestroyRef, inject } from '@angular/core';

@Component({
  selector: 'mfe-counter',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<span>{{ counter() }}</span>`,
})
export class CounterComponent {
  readonly counter = signal(0);
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    const interval = setInterval(() => {
      this.counter.update(c => c + 1); // Signal update triggers CD
    }, 1000);

    this.destroyRef.onDestroy(() => clearInterval(interval));
  }
}
```

The key change: replace mutable class properties with `signal()`. Signal updates notify Angular's scheduler directly.

### Debug Verification with `provideCheckNoChangesConfig`

During development, enable exhaustive change-detection checking to catch missed notifications:

```typescript
// apps/shell/src/app/app.config.ts (dev only)
import { provideCheckNoChangesConfig } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    // Only in development — remove for production
    provideCheckNoChangesConfig({ exhaustive: true, interval: 500 }),
    // ...other providers
  ],
};
```

This periodically re-checks all bindings. If a binding has changed without a proper notification (signal update, `markForCheck`, etc.), Angular throws `ExpressionChangedAfterItHasBeenCheckedError`. This surfaces zone-dependent code that silently breaks in zoneless mode.

## NX Monorepo Integration

### Build Configuration

Remove Zone.js polyfills from every app's build config:

```json
// apps/shell/project.json
{
  "targets": {
    "build": {
      "options": {
        "polyfills": []
      }
    }
  }
}
```

In NX 22 with Angular 21, new apps generated with `nx g @nx/angular:application` exclude Zone.js by default. For migrated apps, verify and remove:

```bash
# Search for zone.js references across the workspace
nx affected --target=lint
grep -r "zone.js" apps/ libs/ --include="*.json" --include="*.ts"
```

### Testing Configuration

Vitest tests in Angular 21 run zoneless by default. For apps still using Zone.js in tests:

```typescript
// libs/shared/util-testing/src/lib/test-setup.ts
import { provideZonelessChangeDetection } from '@angular/core';

// Add to every TestBed configuration
export const ZONELESS_PROVIDERS = [provideZonelessChangeDetection()];
```

### Module Federation Shared Scope

Zone.js must **not** be in the shared scope. If the shell includes Zone.js (for legacy reasons) and a remote does not, the shared bundle is inconsistent. In a fully zoneless platform, remove Zone.js from all apps and do not share it:

```typescript
// module-federation.config.ts
shared: (libName, config) => {
  if (libName === 'zone.js') {
    return false; // Do not share Zone.js
  }
  return config;
},
```

## Multi-Brand Considerations

Zoneless change detection is brand-agnostic — it operates at the framework level, below any brand logic. However, the brand signal pattern benefits from zoneless because signal-based reactivity is the primary change detection mechanism:

```typescript
// libs/shell/util-brand/src/lib/brand.service.ts
import { Injectable, signal, computed } from '@angular/core';
import { Brand } from '@mfe/shared/types';

const BRAND_MAP: Record<string, Brand> = {
  'app.widebot.io': {
    key: 'widebot', primaryColor: '#ff5200',
    radius: '0.625rem', baseTypeScale: '16px',
  },
  'app.hulul.io': {
    key: 'hulul', primaryColor: '#3434ff',
    radius: '0.75rem', baseTypeScale: '16px',
  },
  'app.aql.io': {
    key: 'aql', primaryColor: '#9900ff',
    radius: '0.875rem', baseTypeScale: '14px',
  },
};

@Injectable({ providedIn: 'root' })
export class BrandService {
  readonly activeBrand = signal<Brand>(
    BRAND_MAP[window.location.hostname] ?? BRAND_MAP['app.widebot.io'],
  );
}
```

Because `activeBrand` is a signal, any component template that reads `brand()` is automatically re-checked when the brand changes — no Zone.js needed, no `markForCheck()` call required.

| Brand | `primaryColor` | `radius` | `baseTypeScale` |
|-------|----------------|----------|-----------------|
| WideBot | `#ff5200` | `0.625rem` | `16px` |
| Hulul | `#3434ff` | `0.75rem` | `16px` |
| AQL | `#9900ff` | `0.875rem` | `14px` |

## Common Pitfalls

### 1. `setTimeout` / `setInterval` That Mutate Non-Signal State

**Wrong:**

```typescript
export class NotificationComponent {
  message = '';

  showTemporaryMessage(text: string): void {
    this.message = text;
    setTimeout(() => {
      this.message = ''; // Invisible to Angular — template still shows text
    }, 3000);
  }
}
```

**Fix:** Use a signal:

```typescript
readonly message = signal('');

showTemporaryMessage(text: string): void {
  this.message.set(text);
  setTimeout(() => this.message.set(''), 3000);
}
```

### 2. Waiting on `NgZone.onStable` for Initialisation

**Wrong:**

```typescript
constructor() {
  inject(NgZone).onStable.pipe(take(1)).subscribe(() => {
    this.initChart(); // Never fires in zoneless
  });
}
```

`NgZone.onStable` never emits in a zoneless app.

**Fix:** Use `afterNextRender()`:

```typescript
constructor() {
  afterNextRender(() => this.initChart());
}
```

### 3. Still Referencing `provideExperimentalZonelessChangeDetection`

**Wrong:**

```typescript
import { provideExperimentalZonelessChangeDetection } from '@angular/core';
// DEPRECATED in Angular 21 — use provideZonelessChangeDetection instead
```

The experimental API was removed in Angular 21. The import will fail.

**Fix:** Replace with the stable API:

```typescript
import { provideZonelessChangeDetection } from '@angular/core';
```

### 4. Zone.js Polyfill Still in `angular.json`

**Wrong:**

```json
"polyfills": ["zone.js"]
```

If Zone.js is loaded, Angular silently falls back to zone-based change detection even if `provideZonelessChangeDetection()` is configured. The app appears to work but carries the Zone.js overhead and may mask zoneless-incompatible code.

**Fix:** Remove `zone.js` from polyfills. Angular 21 emits warning `NG0914` if Zone.js is detected alongside zoneless configuration.

### 5. Third-Party Library That Depends on Zone.js Patching

Some libraries (e.g., older versions of `@angular/material`, certain drag-and-drop libraries) rely on Zone.js to detect async operations. In a zoneless app, their callbacks fire but Angular never learns about the state change.

**Fix:** Wrap the library's output in a signal or call `markForCheck()` in the callback. See topic 43 (Zone.js migration path) for detailed strategies.

## Advanced Patterns

### Hybrid Zone/Zoneless Migration with `provideCheckNoChangesConfig`

For large MFE platforms that cannot migrate all remotes at once, use a phased approach:

1. **Phase 1** — Add `OnPush` to all components across all remotes. Run `provideCheckNoChangesConfig({ exhaustive: true })` in CI tests to surface zone-dependent code.
2. **Phase 2** — Switch the shell to `provideZonelessChangeDetection()`. Keep Zone.js loaded (in polyfills) so legacy remotes still work — Zone.js coexists with zoneless.
3. **Phase 3** — Migrate each remote to zoneless, one at a time. When all remotes are migrated, remove Zone.js from polyfills.

During Phase 2, the shell runs zoneless while Zone.js is still loaded. This is explicitly supported — the Angular docs state: "This will work when ZoneJS is not present on the page at all or if it exists because something else is using it."

### `PendingTasks` for SSR Compatibility

In SSR scenarios, Angular needs to know when async work completes before serialising the page. Without Zone.js, use `PendingTasks`:

```typescript
// libs/shared/util-ssr-tasks/src/lib/pending-data.service.ts
import { Injectable, inject } from '@angular/core';
import { PendingTasks } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class PendingDataService {
  private readonly pendingTasks = inject(PendingTasks);

  async loadCriticalData<T>(fn: () => Promise<T>): Promise<T> {
    return this.pendingTasks.run(fn);
  }
}
```

`PendingTasks.run()` registers the async work so Angular's SSR serialiser waits for it before outputting HTML.

### Exhaustive Change Detection in CI

Add a CI-only test configuration that catches zoneless incompatibility:

```typescript
// libs/shared/util-testing/src/lib/zoneless-ci.providers.ts
import { provideZonelessChangeDetection, provideCheckNoChangesConfig } from '@angular/core';

export const CI_ZONELESS_PROVIDERS = [
  provideZonelessChangeDetection(),
  provideCheckNoChangesConfig({ exhaustive: true, interval: 100 }),
];
```

Use these providers in a dedicated CI test target that runs all component tests with exhaustive checking. Any component that silently relied on Zone.js will throw `ExpressionChangedAfterItHasBeenCheckedError`, making zoneless incompatibility a build-time failure rather than a runtime mystery.

## Testing

### Verifying Zoneless Behaviour

```typescript
// libs/shared/ui-counter/src/lib/counter.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { CounterComponent } from './counter.component';

describe('CounterComponent (zoneless)', () => {
  let fixture: ComponentFixture<CounterComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [CounterComponent],
      providers: [provideZonelessChangeDetection()],
    }).compileComponents();

    fixture = TestBed.createComponent(CounterComponent);
  });

  it('should render initial counter value', async () => {
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent.trim()).toBe('0');
  });

  it('should update when signal changes', async () => {
    fixture.componentInstance.counter.set(42);
    await fixture.whenStable();
    expect(fixture.nativeElement.textContent.trim()).toBe('42');
  });
});
```

Use `await fixture.whenStable()` instead of `fixture.detectChanges()` — it waits for all pending change detection to complete, matching production zoneless behaviour more closely.

## Related Topics

- [42. Zoneless as Angular 21 default](guides/02-angular-21-core/) — new apps exclude Zone.js entirely; the `onpush_zoneless_migration` schematic
- [43. Zone.js migration path](guides/02-angular-21-core/) — handling third-party libraries that still depend on Zone.js
- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — signals are the primary change detection trigger in zoneless mode
- [24. Standalone components](guides/02-angular-21-core/024-standalone-components.md) — standalone components with `OnPush` are the foundation of zoneless architecture
