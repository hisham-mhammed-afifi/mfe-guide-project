# 26. `untracked()` — Escaping Signal Tracking Inside Computeds and Effects

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`untracked()` executes a function in a non-reactive context, preventing any signal reads inside it from being registered as dependencies. Inside a `computed()` or `effect()`, every signal you call becomes a tracked dependency — the reactive function re-runs when that signal changes. `untracked()` lets you read a signal's current value without creating that dependency. In MFE applications where effects coordinate between shell state (brand, tenant, locale) and imperative APIs, `untracked()` prevents cascading re-evaluations that waste cycles or trigger infinite loops.

## Core Concepts

### Why Untracking Exists

Angular's reactivity model tracks signal reads automatically. When you call `count()` inside a `computed()`, Angular records `count` as a dependency. The computed re-evaluates whenever `count` changes. This automatic tracking is powerful but sometimes too aggressive — you may need to read a signal's value without subscribing to future changes.

Consider an effect that logs the current user and the current page counter. You want the effect to run only when the user changes, not when the counter changes. Without `untracked()`, both signals become dependencies:

```typescript
effect(() => {
  console.log(`User: ${user()}, Counter: ${counter()}`);
  // Re-runs when EITHER user or counter changes
});
```

With `untracked()`, you control exactly which signal triggers the re-run:

```typescript
effect(() => {
  console.log(`User: ${user()}, Counter: ${untracked(counter)}`);
  // Re-runs ONLY when user changes
});
```

### Two Calling Forms

`untracked()` accepts either a signal getter directly or a callback function:

**Signal getter form** — pass the signal itself (without calling it):

```typescript
const value = untracked(mySignal);
// Equivalent to reading mySignal() but without tracking
```

**Callback form** — wrap arbitrary code that may read multiple signals:

```typescript
const result = untracked(() => {
  const a = signalA();
  const b = signalB();
  return a + b;
});
// Neither signalA nor signalB become dependencies
```

The callback form is essential when calling external functions that might read signals internally. Wrapping the call in `untracked()` ensures those internal reads do not create unexpected dependencies.

### Reactive Context Boundaries

A reactive context exists only during the synchronous execution of a `computed()`, `effect()`, `linkedSignal()`, or template render. Signal reads after an `await` in an effect are already untracked — the reactive context does not survive across async boundaries. This means `untracked()` is only meaningful for synchronous code paths within a reactive context.

### Relationship to `assertNotInReactiveContext()`

Angular provides `assertNotInReactiveContext()` for the inverse situation — when you have a function that should never be called from inside a reactive context because it would create unwanted dependencies. This is a development-time guard:

```typescript
import { assertNotInReactiveContext } from '@angular/core';

function subscribeToExternalStream(): void {
  assertNotInReactiveContext(subscribeToExternalStream);
  // Safe: this function won't accidentally be called inside computed/effect
}
```

Where `untracked()` lets you opt out of tracking from inside a reactive context, `assertNotInReactiveContext()` prevents a function from being called inside one at all.

### Performance Implications

Every tracked dependency adds to the signal graph. When an effect tracks ten signals but only needs to react to one, nine signals cause unnecessary re-evaluations. In an MFE workspace where the shell broadcasts brand, tenant, locale, permissions, and feature flags as signals, an effect in a remote that reads all of them but only cares about locale would re-run on every brand change, every tenant change, every permission update. Using `untracked()` on the non-essential reads eliminates those wasted runs.

## Implementation

### Selective Dependency in Effects

```typescript
// libs/shared/util-analytics/src/lib/analytics-tracker.service.ts
import { Injectable, effect, inject, untracked } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';
import { Router, NavigationEnd } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { filter, map } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AnalyticsTrackerService {
  private readonly router = inject(Router);
  private readonly brand = inject(BRAND_TOKEN);

  /** Signal derived from router events */
  private readonly currentUrl = toSignal(
    this.router.events.pipe(
      filter((e): e is NavigationEnd => e instanceof NavigationEnd),
      map((e) => e.urlAfterRedirects)
    ),
    { initialValue: '/' }
  );

  constructor() {
    effect(() => {
      const url = this.currentUrl(); // TRACKED — re-run on navigation

      // Read brand without tracking — we don't want navigation tracking
      // to re-fire just because the brand signal updates
      const brandId = untracked(this.brand).id;

      this.sendPageView(url, brandId);
    });
  }

  private sendPageView(url: string, brand: string): void {
    // Send to analytics backend
    fetch('/api/analytics/pageview', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url, brand, timestamp: Date.now() }),
    });
  }
}
```

The effect re-runs when the URL changes (navigation). The brand is read but not tracked — changing brands does not trigger a redundant analytics call.

### Untracking External Service Calls

When an effect calls a service method that might read signals internally, wrap the call in `untracked()` to prevent those internal reads from becoming dependencies of the effect:

```typescript
// libs/shared/util-logger/src/lib/activity-logger.service.ts
import { Injectable, effect, inject, untracked, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ActivityLoggerService {
  private readonly logLevel = signal<'debug' | 'info' | 'warn'>('info');

  log(message: string): void {
    const level = this.logLevel(); // Reads logLevel signal
    console.log(`[${level.toUpperCase()}] ${message}`);
  }
}

// In a component or another service:
import { Component, ChangeDetectionStrategy, signal, effect, inject } from '@angular/core';
import { ActivityLoggerService } from '@mfe/shared/util-logger';

@Component({
  selector: 'mfe-user-panel',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<div>{{ userName() }}</div>`,
})
export class UserPanelComponent {
  private readonly logger = inject(ActivityLoggerService);
  readonly userName = signal('');

  constructor() {
    effect(() => {
      const name = this.userName(); // TRACKED

      // Wrap the logger call — logger.log() internally reads logLevel signal,
      // but we don't want logLevel changes to re-run this effect
      untracked(() => {
        this.logger.log(`User name updated to: ${name}`);
      });
    });
  }
}
```

Without the `untracked()` wrapper, changes to `logLevel` in `ActivityLoggerService` would cause this effect to re-run — a non-obvious and unintended dependency.

### Untracking in Computed Signals

`untracked()` works in `computed()` the same way as in `effect()`:

```typescript
// libs/shared/feature-dashboard/src/lib/dashboard.store.ts
import { Injectable, signal, computed, untracked } from '@angular/core';

interface DashboardConfig {
  refreshRate: number;
  maxWidgets: number;
}

@Injectable()
export class DashboardStore {
  private readonly widgets = signal<string[]>([]);
  private readonly config = signal<DashboardConfig>({ refreshRate: 30, maxWidgets: 10 });
  private readonly selectedWidget = signal<string | null>(null);

  /**
   * Computed that derives widget display info.
   * Depends on `widgets` and `selectedWidget` — NOT on `config`.
   * Config is read for the label but should not trigger recomputation.
   */
  readonly widgetSummary = computed(() => {
    const list = this.widgets();
    const selected = this.selectedWidget();

    // Read config without tracking — changing refreshRate
    // should not recompute the summary string
    const maxWidgets = untracked(this.config).maxWidgets;

    const remaining = maxWidgets - list.length;
    return {
      total: list.length,
      remaining,
      selected,
      canAdd: remaining > 0,
    };
  });
}
```

### Reading Multiple Signals Without Tracking

When you need to read several signals without tracking any of them, use the callback form:

```typescript
import { effect, untracked, signal } from '@angular/core';

const trigger = signal(0);
const contextA = signal('alpha');
const contextB = signal('beta');
const contextC = signal('gamma');

effect(() => {
  const t = trigger(); // TRACKED — only this triggers re-run

  const snapshot = untracked(() => ({
    a: contextA(),
    b: contextB(),
    c: contextC(),
  }));

  console.log(`Trigger ${t}: context =`, snapshot);
});
```

This pattern is useful for capturing a point-in-time snapshot of several signals when a single trigger signal fires.

### Untracked Reads in Template-Adjacent Code

Components sometimes compute derived values in methods called from the template. If those methods read signals, the template reactivity tracks them. Use `untracked()` when a method read should not cause re-renders:

```typescript
import { Component, ChangeDetectionStrategy, signal, computed, untracked, inject } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Component({
  selector: 'mfe-status-bar',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="status-bar">
      {{ statusMessage() }}
    </div>
  `,
})
export class StatusBarComponent {
  private readonly brand = inject(BRAND_TOKEN);
  private readonly connectionStatus = signal<'online' | 'offline'>('online');

  /**
   * Computed that depends on connectionStatus.
   * Brand name is included in the message but should not trigger re-render
   * when the brand changes (brand changes are handled by CSS custom properties).
   */
  readonly statusMessage = computed(() => {
    const status = this.connectionStatus();
    const brandName = untracked(this.brand).name;
    return status === 'online'
      ? `Connected to ${brandName}`
      : `Disconnected from ${brandName}`;
  });
}
```

## NX Monorepo Integration

`untracked()` is a core Angular API — no NX-specific configuration is needed. It integrates with the library architecture through the same patterns as other signal utilities:

```
libs/
├── shared/
│   ├── util-analytics/              ← AnalyticsTrackerService uses untracked()
│   │   ├── src/lib/
│   │   │   └── analytics-tracker.service.ts
│   │   └── project.json
│   ├── util-logger/                 ← LoggerService whose methods read signals
│   │   ├── src/lib/
│   │   │   └── activity-logger.service.ts
│   │   └── project.json
│   └── types/                       ← BRAND_TOKEN, interfaces
│       └── src/lib/
│           └── brand.token.ts
```

Generate a utility library:

```bash
nx g @nx/angular:library shared-util-analytics \
  --directory=libs/shared/util-analytics \
  --tags="scope:shared,type:util" \
  --skipModule
```

Export the service:

```typescript
// libs/shared/util-analytics/src/index.ts
export { AnalyticsTrackerService } from './lib/analytics-tracker.service';
```

## Multi-Brand Considerations

In the MFE platform, the brand signal is provided by the shell and consumed by every remote. Many effects and computed signals read the brand signal for contextual information (brand name in logs, brand ID in analytics payloads) without needing to react to brand changes.

**Analytics tracking** — the `AnalyticsTrackerService` shown above reads `BRAND_TOKEN` with `untracked()` because analytics events should fire on navigation, not on brand changes. WideBot (`#ff5200`), Hulul (`#3434ff`), and AQL (`#9900ff`) brand identifiers are included in the payload but do not trigger re-tracking.

**Theme effects** — the `ThemePersistenceService` (from topic 25) does NOT use `untracked()` for the brand signal because it must react to brand changes to update CSS custom properties. The distinction is intentional: effects that sync brand to the DOM track the brand signal; effects that merely include brand metadata do not.

**Tenant ID in effects** — effects that make API calls often need the current `botId` from the URL but should only fire when a specific trigger signal changes:

```typescript
effect(() => {
  const query = this.searchQuery(); // TRACKED
  const botId = untracked(this.activeBotId); // NOT tracked
  this.searchBots(botId, query);
});
```

Changing the active bot navigates to a new route (handled elsewhere). The search effect should not re-run on bot change — only on query change.

## Common Pitfalls

**1. Forgetting `untracked()` when calling external services inside effects**

This is the most common mistake. A service method reads signals internally, creating hidden dependencies:

```typescript
// Wrong — logger.log() internally reads logLevel signal,
// making this effect re-run on logLevel changes
effect(() => {
  const count = this.counter();
  this.logger.log(`Counter: ${count}`);
});

// Correct — wrap the call to isolate internal signal reads
effect(() => {
  const count = this.counter();
  untracked(() => this.logger.log(`Counter: ${count}`));
});
```

As a best practice, wrap any call to external code inside `untracked()` unless you explicitly want to depend on signals that code reads.

**2. Using `untracked()` outside a reactive context**

`untracked()` is meaningless outside a `computed()`, `effect()`, or template. In a regular function or event handler, signal reads are already untracked:

```typescript
// Unnecessary — button click handlers are not reactive contexts
onClick(): void {
  const value = untracked(this.count); // Does nothing special
  // This is equivalent to:
  const value2 = this.count(); // Also not tracked outside reactive context
}
```

Using `untracked()` outside reactive contexts adds noise without benefit.

**3. Untracking the signal you actually need to track**

Developers sometimes `untracked()` too aggressively, removing the dependency that should trigger the reactive function:

```typescript
// Wrong — nothing is tracked, so the effect never re-runs after initial execution
effect(() => {
  const user = untracked(this.currentUser);
  const theme = untracked(this.theme);
  this.applyThemeForUser(user, theme);
});

// Correct — track at least one signal to drive re-execution
effect(() => {
  const user = this.currentUser(); // TRACKED
  const theme = untracked(this.theme); // Not tracked
  this.applyThemeForUser(user, theme);
});
```

An effect with zero tracked dependencies runs exactly once and never again. This is rarely the intent.

**4. Assuming `untracked()` works across async boundaries**

Signal reads after an `await` are already outside the reactive context. `untracked()` cannot fix tracking issues caused by async code — the tracking window has already closed:

```typescript
// Wrong approach to "fixing" async tracking
effect(async () => {
  const trigger = this.trigger(); // Tracked (before await)
  const data = await this.fetchData();
  // This read is already untracked by the async boundary — untracked() is redundant
  const brand = untracked(this.brand);
});

// Correct — read all needed signals before await
effect(async () => {
  const trigger = this.trigger(); // Tracked
  const brand = this.brand(); // Tracked (read before await)
  const data = await this.fetchData();
  this.process(data, brand);
});
```

**5. Using `untracked()` to prevent infinite loops in poorly designed effects**

When an effect reads and writes the same signal, developers add `untracked()` to break the cycle:

```typescript
// Wrong — masking a design problem with untracked
const items = signal<string[]>([]);
const count = signal(0);

effect(() => {
  const list = items();
  // "Fix" the infinite loop by untracking count
  untracked(() => count.set(list.length));
});

// Correct — use computed() instead
const items = signal<string[]>([]);
const count = computed(() => items().length);
```

`untracked()` should not be a band-aid for effects that should be computeds.

## Advanced Patterns

### Snapshot Pattern for Batch Logging

Capture a full state snapshot when a specific event fires, without tracking the snapshot signals:

```typescript
// libs/shared/util-diagnostics/src/lib/diagnostics.service.ts
import { Injectable, signal, effect, inject, untracked } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

@Injectable({ providedIn: 'root' })
export class DiagnosticsService {
  private readonly brand = inject(BRAND_TOKEN);
  private readonly errorCount = signal(0);
  private readonly warningCount = signal(0);
  private readonly activeRoute = signal('/');
  private readonly reportTrigger = signal(0);

  constructor() {
    effect(() => {
      const trigger = this.reportTrigger(); // TRACKED — only this drives re-runs
      if (trigger === 0) return; // Skip initial run

      // Capture full snapshot without tracking any of these signals
      const snapshot = untracked(() => ({
        brand: this.brand().id,
        errors: this.errorCount(),
        warnings: this.warningCount(),
        route: this.activeRoute(),
        timestamp: Date.now(),
      }));

      navigator.sendBeacon(
        '/api/diagnostics',
        JSON.stringify(snapshot)
      );
    });
  }

  triggerReport(): void {
    this.reportTrigger.update((v) => v + 1);
  }

  incrementErrors(): void {
    this.errorCount.update((v) => v + 1);
  }
}
```

The effect only fires when `triggerReport()` is called. Error count changes, warning count changes, route changes, and brand changes do not trigger the report — they are captured at the moment the report fires.

### Untracked Reads in NgRx Signal Store Methods

When using NgRx Signal Store, `signalMethod()` processor functions run in a reactive context where only the input signal is tracked. Additional signal reads inside the processor should use `untracked()`:

```typescript
import { signalStore, withMethods, patchState, withState } from '@ngrx/signals';
import { inject } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';
import { untracked } from '@angular/core';

export const BotStore = signalStore(
  withState({ bots: [] as Bot[], loading: false }),
  withMethods((store) => {
    const brand = inject(BRAND_TOKEN);

    return {
      loadBots: rxMethod<string>(
        switchMap((query) => {
          // Read brand without tracking — the rxMethod should only
          // react to query changes, not brand changes
          const brandId = untracked(brand).id;
          return botApi.search(brandId, query).pipe(
            tap((bots) => patchState(store, { bots, loading: false }))
          );
        })
      ),
    };
  })
);
```

## Testing

```typescript
// libs/shared/util-analytics/src/lib/analytics-tracker.service.spec.ts
import { TestBed, fakeAsync, tick } from '@angular/core/testing';
import { signal } from '@angular/core';
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { Router, provideRouter } from '@angular/router';
import { provideZonelessChangeDetection } from '@angular/core';
import { BRAND_TOKEN, Brand } from '@mfe/shared/types';
import { AnalyticsTrackerService } from './analytics-tracker.service';

describe('AnalyticsTrackerService', () => {
  const mockBrand = signal<Brand>({
    id: 'widebot',
    name: 'WideBot',
    primaryColor: '#ff5200',
  });

  let fetchSpy: ReturnType<typeof vi.fn>;

  beforeEach(() => {
    fetchSpy = vi.fn().mockResolvedValue(new Response());
    vi.stubGlobal('fetch', fetchSpy);

    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([
          { path: '**', component: class {} as any },
        ]),
        { provide: BRAND_TOKEN, useValue: mockBrand },
        AnalyticsTrackerService,
      ],
    });
  });

  it('sends a page view on navigation', fakeAsync(() => {
    TestBed.inject(AnalyticsTrackerService);
    const router = TestBed.inject(Router);

    router.navigateByUrl('/dashboard');
    tick();

    expect(fetchSpy).toHaveBeenCalledWith(
      '/api/analytics/pageview',
      expect.objectContaining({
        method: 'POST',
      })
    );

    const body = JSON.parse(fetchSpy.mock.calls[0][1].body);
    expect(body.brand).toBe('widebot');
    expect(body.url).toContain('/dashboard');
  }));

  it('does NOT re-send when brand changes (untracked)', fakeAsync(() => {
    TestBed.inject(AnalyticsTrackerService);
    const router = TestBed.inject(Router);

    router.navigateByUrl('/dashboard');
    tick();
    const callCountAfterNav = fetchSpy.mock.calls.length;

    // Change brand — should NOT trigger the effect
    mockBrand.set({ id: 'hulul', name: 'Hulul', primaryColor: '#3434ff' });
    tick();

    expect(fetchSpy.mock.calls.length).toBe(callCountAfterNav);
  }));
});
```

Run:

```bash
nx test shared-util-analytics
```

## Related Topics

- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — the reactive primitives that `untracked()` modifies
- [29. linkedSignal()](./029-linkedsignal.md) — derived writable signal where `untracked()` can be used in the computation function
- [30. resource(), rxResource(), httpResource()](./030-resource-rxresource-httpresource.md) — async data loading where parameter functions run in reactive contexts
- [35. inject(), DestroyRef, takeUntilDestroyed()](./035-inject-destroyref-takeuntildestroyed.md) — injection context required by `effect()` where `untracked()` is commonly used
- [27. input(), output(), model()](./027-input-output-model.md) — signal-based inputs that can be read with `untracked()` inside effects
