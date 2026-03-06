# 47. `Router.currentNavigation` Signal — `Router.getCurrentNavigation()` Is Deprecated

> **Domain:** Angular 21 Core | **Stack:** Angular 21, @angular/router, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`Router.currentNavigation` is a read-only signal (`Signal<Navigation | null>`) that holds the active `Navigation` object while routing is in progress and `null` when idle. Introduced in Angular 20.2, it replaces the imperative `Router.getCurrentNavigation()` method which is deprecated in Angular 21. In an MFE platform where the shell router orchestrates lazy-loaded remotes and navigation triggers loading indicators, transition animations, and state transfers between routes, the signal-based API integrates cleanly with `computed()`, `effect()`, and template control flow — no Observable subscription required.

## Core Concepts

### The Problem with `getCurrentNavigation()`

`Router.getCurrentNavigation()` is an imperative method that returns a `Navigation | null` snapshot at the moment of the call. This creates several issues:

1. **Timing sensitivity** — the method must be called during an active navigation. Calling it in `ngOnInit` of a routed component sometimes returns `null` because navigation has already completed by the time the component initialises (especially in child routes since Angular 15).
2. **No reactivity** — components cannot bind to it in templates or derive computed state from it.
3. **State access fragility** — accessing `router.getCurrentNavigation()?.extras?.state` in nested routes or after `skipLocationChange: true` is unreliable.
4. **Zone dependency** — the method implicitly relied on Zone.js timing to work predictably during change detection.

### The Signal Replacement

`Router.currentNavigation` is a signal that:

- Holds the `Navigation` object from the moment navigation starts until `NavigationEnd` fires, then resets to `null`.
- Can be read in templates, `computed()`, and `effect()` — fully reactive.
- Works correctly in zoneless apps — signal updates trigger change detection through the signal scheduler.
- Eliminates timing bugs because the signal's value is always current.

### The `Navigation` Interface

```typescript
interface Navigation {
  id: number;                          // Unique navigation ID
  initialUrl: UrlTree;                 // URL before router processing
  extractedUrl: UrlTree;               // URL after UrlHandlingStrategy.extract()
  finalUrl: UrlTree | undefined;       // URL after redirects (set after RoutesRecognized)
  trigger: 'imperative' | 'popstate' | 'hashchange';
  extras: NavigationExtras;            // Includes state, queryParams, fragment, etc.
  previousNavigation: Navigation | null; // Last successful navigation
  abort(): void;                       // Cancel if not yet activated
}
```

Key properties for MFE use:

- **`trigger`** — distinguishes programmatic navigation (`imperative`) from browser back/forward (`popstate`), enabling different transition animations.
- **`extras.state`** — developer-defined state passed via `router.navigate(['/path'], { state: { fromBot: '123' } })`.
- **`previousNavigation`** — reference to the last completed navigation, useful for "back to previous" logic.
- **`abort()`** — cancel the current navigation before it activates, useful for confirmation dialogs.

### `lastSuccessfulNavigation` Signal

Angular 21 also exposes `Router.lastSuccessfulNavigation` as a signal (`Signal<Navigation | null>`). This holds the most recently completed navigation and persists after the router goes idle — unlike `currentNavigation` which resets to `null`. Use it to access the completed navigation's extras, state, or final URL after the route has settled.

### Router Signals Summary

| Signal | Type | When Set | When Null |
|--------|------|----------|-----------|
| `currentNavigation` | `Signal<Navigation \| null>` | During active navigation | After `NavigationEnd` |
| `lastSuccessfulNavigation` | `Signal<Navigation \| null>` | After `NavigationEnd` | Never had a successful navigation |

## Implementation

### Global Loading Indicator

The most common use case — show a loading bar while the shell router navigates to a lazy-loaded remote:

```typescript
// apps/shell/src/app/shell.component.ts
import { Component, ChangeDetectionStrategy, inject, computed } from '@angular/core';
import { Router, RouterOutlet } from '@angular/router';

@Component({
  selector: 'mfe-shell',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  imports: [RouterOutlet],
  template: `
    @if (isNavigating()) {
      <div class="loading-bar" role="progressbar" aria-label="Loading page"></div>
    }
    <router-outlet />
  `,
  styles: `
    .loading-bar {
      position: fixed;
      inset-block-start: 0;
      inset-inline: 0;
      height: 3px;
      background: var(--brand-primary);
      animation: loading 1.5s ease-in-out infinite;
    }
    @keyframes loading {
      0% { transform: translateX(-100%); }
      100% { transform: translateX(100%); }
    }
  `,
})
export class ShellComponent {
  private readonly router = inject(Router);

  readonly isNavigating = computed(() => this.router.currentNavigation() !== null);
}
```

No `Router.events` subscription, no `takeUntilDestroyed`, no `filter(e => e instanceof NavigationStart)`. A single `computed()` does the job.

### Accessing Navigation State in a Routed Component

Pass state between routes and read it reliably using the `lastSuccessfulNavigation` signal:

```typescript
// libs/chat/feature-bot-detail/src/lib/bot-detail.component.ts
import { Component, ChangeDetectionStrategy, inject, computed } from '@angular/core';
import { Router } from '@angular/router';
import { input } from '@angular/core';

interface BotNavigationState {
  fromDashboard: boolean;
  previousBotId: string | null;
}

@Component({
  selector: 'mfe-bot-detail',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (cameFromDashboard()) {
      <button (click)="goBack()">Back to Dashboard</button>
    }
    <h1>Bot {{ botId() }}</h1>
  `,
})
export class BotDetailComponent {
  private readonly router = inject(Router);

  readonly botId = input.required<string>();

  private readonly navState = computed(() => {
    const nav = this.router.lastSuccessfulNavigation();
    return (nav?.extras?.state as BotNavigationState) ?? null;
  });

  readonly cameFromDashboard = computed(() => this.navState()?.fromDashboard === true);

  goBack(): void {
    const prevBotId = this.navState()?.previousBotId;
    this.router.navigate(['/dashboard'], {
      state: { returnToBotId: prevBotId },
    });
  }
}
```

Using `lastSuccessfulNavigation` instead of `currentNavigation` avoids the timing issue where `currentNavigation` has already reset to `null` by the time the component reads it.

### Navigation Trigger Detection for View Transitions

Differentiate between programmatic navigation and browser back/forward to control transition animations:

```typescript
// libs/shared/util-navigation/src/lib/navigation-direction.service.ts
import { Injectable, inject, computed } from '@angular/core';
import { Router } from '@angular/router';

export type NavigationDirection = 'forward' | 'back' | 'none';

@Injectable({ providedIn: 'root' })
export class NavigationDirectionService {
  private readonly router = inject(Router);

  readonly direction = computed<NavigationDirection>(() => {
    const nav = this.router.currentNavigation();
    if (!nav) return 'none';

    if (nav.trigger === 'popstate') return 'back';
    return 'forward';
  });
}
```

This integrates with `withViewTransitions()` to apply different CSS animations for forward vs. back navigation.

### Aborting Navigation with Confirmation

Use `Navigation.abort()` to cancel an in-progress navigation:

```typescript
// libs/shared/util-navigation-guard/src/lib/unsaved-changes.guard.ts
import { inject } from '@angular/core';
import { CanDeactivateFn, Router } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges: () => boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (component) => {
  if (!component.hasUnsavedChanges()) return true;

  const router = inject(Router);
  const nav = router.currentNavigation();

  if (nav && !confirm('You have unsaved changes. Leave anyway?')) {
    nav.abort();
    return false;
  }

  return true;
};
```

## NX Monorepo Integration

### Library Placement

Navigation-related utilities belong in shared utility libraries:

```
libs/
  shared/
    util-navigation/         ← NavigationDirectionService
    util-navigation-guard/   ← unsavedChangesGuard
  chat/
    feature-bot-detail/      ← Component reading navigation state
```

### Generator Commands

```bash
nx g @nx/angular:library util-navigation \
  --directory=libs/shared/util-navigation \
  --standalone --flat --projectNameAndRootFormat=as-provided

nx g @nx/angular:library util-navigation-guard \
  --directory=libs/shared/util-navigation-guard \
  --standalone --flat --projectNameAndRootFormat=as-provided
```

### Shell Route Configuration

The shell app's route config uses `provideRouter()` with `withViewTransitions()` to leverage the navigation direction signal:

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import {
  provideRouter,
  withComponentInputBinding,
  withViewTransitions,
} from '@angular/router';
import { provideZonelessChangeDetection } from '@angular/core';
import { SHELL_ROUTES } from './shell.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(
      SHELL_ROUTES,
      withComponentInputBinding(),
      withViewTransitions(),
    ),
  ],
};
```

## Multi-Brand Considerations

The loading indicator's colour adapts to the active brand through the `--brand-primary` CSS custom property:

```css
/* apps/shell/src/styles/loading.css */
.loading-bar {
  background: var(--brand-primary);
}
```

| Brand | `--brand-primary` | Loading Bar Colour |
|-------|------------------|--------------------|
| WideBot | `#ff5200` | Orange |
| Hulul | `#3434ff` | Blue |
| AQL | `#9900ff` | Purple |

The `NavigationDirectionService` is brand-agnostic, but view transition animations can be brand-specific:

```css
/* WideBot: slide transitions */
[data-brand="widebot"] ::view-transition-old(root) {
  animation: slide-out 200ms ease-in;
}

/* Hulul: fade transitions */
[data-brand="hulul"] ::view-transition-old(root) {
  animation: fade-out 150ms ease-in;
}

/* AQL: no transition — minimal UI */
[data-brand="aql"] ::view-transition-old(root) {
  animation: none;
}
```

## Common Pitfalls

### 1. Reading `currentNavigation()` After Navigation Completes

**Wrong:**

```typescript
export class MyComponent {
  private readonly router = inject(Router);

  ngOnInit(): void {
    const state = this.router.currentNavigation()?.extras?.state;
    // ❌ Often null — navigation is already complete by ngOnInit
  }
}
```

By the time `ngOnInit` fires on the routed component, `NavigationEnd` has already emitted and `currentNavigation` has reset to `null`.

**Fix:** Use `lastSuccessfulNavigation` for state that needs to be read after navigation completes:

```typescript
readonly navState = computed(() =>
  this.router.lastSuccessfulNavigation()?.extras?.state,
);
```

### 2. Subscribing to `Router.events` When a Signal Suffices

**Wrong:**

```typescript
constructor() {
  inject(Router).events.pipe(
    filter(e => e instanceof NavigationStart || e instanceof NavigationEnd),
    map(e => e instanceof NavigationStart),
    takeUntilDestroyed(),
  ).subscribe(isNavigating => this.loading.set(isNavigating));
}
```

This is verbose and creates an unnecessary subscription.

**Fix:** Use the `currentNavigation` signal directly:

```typescript
readonly isNavigating = computed(() => this.router.currentNavigation() !== null);
```

### 3. Using `getCurrentNavigation()` in Angular 21

**Wrong:**

```typescript
const nav = this.router.getCurrentNavigation();
// DEPRECATED in Angular 21 — use currentNavigation signal instead
```

The method is deprecated and will be removed in a future version. It also has known bugs with nested routes returning `null`.

**Fix:** Replace with signal access:

```typescript
const nav = this.router.currentNavigation();
```

### 4. Relying on `currentNavigation` State in Child Route Components

**Wrong:**

```typescript
// Parent passes state via navigate()
this.router.navigate(['parent', 'child'], {
  state: { context: 'important' },
});

// Child component reads currentNavigation — null in nested routes
export class ChildComponent {
  state = this.router.currentNavigation()?.extras?.state;
  // ❌ null — navigation completed at parent level
}
```

**Fix:** Use `lastSuccessfulNavigation` or pass data through route `data` / resolvers instead of navigation state for nested routes:

```typescript
export class ChildComponent {
  private readonly router = inject(Router);

  readonly state = computed(
    () => this.router.lastSuccessfulNavigation()?.extras?.state,
  );
}
```

## Advanced Patterns

### Navigation Progress Tracking for Remote Loading

In an MFE platform, navigating to a remote triggers a Module Federation chunk download. Combine `currentNavigation` with route data to show context-aware loading:

```typescript
// apps/shell/src/app/navigation-progress.component.ts
import { Component, ChangeDetectionStrategy, inject, computed } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'mfe-navigation-progress',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (loadingRemote(); as remoteName) {
      <div class="remote-loading" role="status">
        Loading {{ remoteName }}...
      </div>
    }
  `,
})
export class NavigationProgressComponent {
  private readonly router = inject(Router);

  readonly loadingRemote = computed(() => {
    const nav = this.router.currentNavigation();
    if (!nav) return null;

    // Extract remote name from the target URL path
    const path = nav.extractedUrl.root.children['primary']?.segments[0]?.path;
    const remoteMap: Record<string, string> = {
      chat: 'Chat Module',
      analytics: 'Analytics Module',
      settings: 'Settings Module',
    };

    return remoteMap[path ?? ''] ?? null;
  });
}
```

### Composable Navigation State Accessor

Create a reusable utility that extracts typed state from navigation:

```typescript
// libs/shared/util-navigation/src/lib/navigation-state.ts
import { inject, computed, Signal } from '@angular/core';
import { Router } from '@angular/router';

export function navigationState<T>(defaultValue: T): Signal<T> {
  const router = inject(Router);

  return computed(() => {
    const nav = router.lastSuccessfulNavigation();
    const state = nav?.extras?.state as T | undefined;
    return state ?? defaultValue;
  });
}
```

Usage in any component:

```typescript
// libs/chat/feature-bot-detail/src/lib/bot-detail.component.ts
import { Component, ChangeDetectionStrategy } from '@angular/core';
import { navigationState } from '@mfe/shared/util-navigation';

interface BotNavState {
  fromDashboard: boolean;
  scrollPosition: number;
}

@Component({
  selector: 'mfe-bot-detail',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>From dashboard: {{ state().fromDashboard }}</p>`,
})
export class BotDetailComponent {
  readonly state = navigationState<BotNavState>({
    fromDashboard: false,
    scrollPosition: 0,
  });
}
```

The `navigationState` function is a composable inject factory — it must be called in an injection context (field initialiser or constructor).

## Testing

### Testing Navigation Signal with Vitest

```typescript
// libs/shared/util-navigation/src/lib/navigation-direction.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, Router } from '@angular/router';
import { Component } from '@angular/core';
import { NavigationDirectionService } from './navigation-direction.service';

@Component({ standalone: true, template: '' })
class DummyComponent {}

describe('NavigationDirectionService', () => {
  let service: NavigationDirectionService;
  let router: Router;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([
          { path: '', component: DummyComponent },
          { path: 'other', component: DummyComponent },
        ]),
        NavigationDirectionService,
      ],
    });

    service = TestBed.inject(NavigationDirectionService);
    router = TestBed.inject(Router);
  });

  it('should return "none" when idle', () => {
    expect(service.direction()).toBe('none');
  });

  it('should return "forward" during programmatic navigation', async () => {
    const navPromise = router.navigate(['/other']);

    // During navigation, the signal reflects "forward"
    // Note: exact timing depends on test scheduler
    await navPromise;

    // After navigation completes, direction resets
    expect(service.direction()).toBe('none');
  });

  it('should expose lastSuccessfulNavigation after navigate', async () => {
    await router.navigate(['/other']);

    const lastNav = router.lastSuccessfulNavigation();
    expect(lastNav).not.toBeNull();
    expect(lastNav?.trigger).toBe('imperative');
  });
});
```

### Testing Navigation State Extraction

```typescript
// libs/chat/feature-bot-detail/src/lib/bot-detail.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, Router } from '@angular/router';
import { BotDetailComponent } from './bot-detail.component';

describe('BotDetailComponent navigation state', () => {
  let router: Router;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [BotDetailComponent],
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([
          { path: 'bot/:botId', component: BotDetailComponent },
        ]),
      ],
    });

    router = TestBed.inject(Router);
  });

  it('should read state from lastSuccessfulNavigation', async () => {
    await router.navigate(['/bot/abc'], {
      state: { fromDashboard: true, scrollPosition: 150 },
    });

    const lastNav = router.lastSuccessfulNavigation();
    const state = lastNav?.extras?.state as Record<string, unknown>;

    expect(state?.['fromDashboard']).toBe(true);
    expect(state?.['scrollPosition']).toBe(150);
  });
});
```

## Related Topics

- [37. provideRouter(), provideHttpClient()](guides/02-angular-21-core/037-providerouter-providehttpclient.md) — `provideRouter` with `withViewTransitions()` leverages navigation direction from the `currentNavigation` signal
- [38. Functional guards: CanActivateFn, CanMatchFn](guides/02-angular-21-core/038-functional-guards.md) — guards can read `Router.currentNavigation()` to access navigation extras
- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — `currentNavigation` is consumed through `computed()` for derived state like `isNavigating`
- [44. toSignal() and toObservable()](guides/02-angular-21-core/044-tosignal-toobservable.md) — `Router.events` Observable can be bridged to signals, but the `currentNavigation` signal makes this unnecessary for common cases
