# 44. `toSignal()` and `toObservable()` — RxJS / Signal Interop

> **Domain:** Angular 21 Core | **Stack:** Angular 21, RxJS 7, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`toSignal()` converts an RxJS Observable into a signal; `toObservable()` converts a signal into an Observable. Together they form the bridge between Angular's signal-first reactivity and the vast operator library of RxJS. In an MFE platform where shared services still expose Observables (HTTP, router params, auth tokens) while components increasingly consume signals, these two functions are the interop seam that keeps both worlds compatible without redundant subscriptions or manual lifecycle management.

## Core Concepts

### Why Interop Exists

Angular's reactivity is moving from Observable-centric (RxJS everywhere, `async` pipe in templates) to signal-centric (`signal()`, `computed()`, `input()`, `resource()`). But this migration is incremental. HttpClient returns Observables. The Router exposes `ActivatedRoute.params` as an Observable. NgRx Signals Store uses signals internally but many libraries still emit Observables. A clean bridge is essential so developers do not need to choose one model exclusively — they can use each where it is strongest.

### `toSignal()` — Observable to Signal

`toSignal()` subscribes to an Observable immediately and returns a read-only signal that always holds the most recently emitted value. The subscription is tied to the injection context's lifecycle — when the component or service is destroyed, the subscription is cleaned up automatically.

Because signals are synchronous — they always have a current value — `toSignal()` must handle the gap between signal creation and the first Observable emission. Three strategies exist:

1. **`undefined` initial value (default):** The signal's type becomes `Signal<T | undefined>`. Before the Observable emits, reading the signal returns `undefined`.
2. **Explicit `initialValue`:** Pass `{ initialValue: value }` to provide a fallback. The signal's type becomes `Signal<T>` (no `undefined`).
3. **`requireSync: true`:** Asserts the Observable emits synchronously on subscription (e.g., `BehaviorSubject`, `of()`, `startWith()`). If it does not, Angular throws a runtime error. The signal's type is `Signal<T>`.

Error handling: if the source Observable errors, the signal throws when read. This default can be suppressed with `{ rejectErrors: false }`, which causes the signal to retain its last good value.

Completion: if the Observable completes, the signal continues to return the last emitted value indefinitely.

Cleanup: by default, Angular unsubscribes when the injection context is destroyed. Setting `{ manualCleanup: true }` disables this — useful for Observables that self-complete (like `take(1)` or finite HTTP calls) where you want the subscription to outlive a narrow context.

### `toObservable()` — Signal to Observable

`toObservable()` creates an Observable that emits whenever the signal's value changes. Internally it uses an `effect()` that pushes values into a `ReplaySubject(1)`. The first emission may be synchronous (the current value); subsequent emissions are asynchronous (scheduled via microtask).

A critical detail: if a signal is updated multiple times synchronously (e.g., `count.set(1); count.set(2); count.set(3);`), only the final value (`3`) is emitted. The intermediate values are coalesced because the effect runs after the current microtask settles. This matches signal semantics (glitch-free) but differs from `BehaviorSubject` which would emit all three values.

### Injection Context Requirement

Both `toSignal()` and `toObservable()` require an injection context by default. This means they must be called during construction — in a field initialiser, the constructor body, or inside an `inject()` factory. If called outside an injection context (e.g., inside `ngOnInit` or an event handler), pass `{ injector }` explicitly:

```typescript
readonly injector = inject(Injector);

ngOnInit(): void {
  this.data = toSignal(this.http.get('/api/data'), { injector: this.injector });
}
```

### When to Use Which

| Scenario | Use |
|----------|-----|
| Display Observable data in template | `toSignal()` — replaces `async` pipe |
| Feed signal into RxJS pipeline (debounce, switchMap) | `toObservable()` |
| Share HttpClient result across multiple computed signals | `toSignal()` with `shareReplay` |
| Bridge signal input to existing Observable-based service | `toObservable()` |
| One-shot HTTP call consumed once | Direct `subscribe()` or `resource()` — no bridge needed |

## Implementation

### Converting HTTP Response to Signal

The most common use case: turning an `HttpClient` Observable into a signal for template consumption.

```typescript
// libs/chat/feature-bot-list/src/lib/bot-list.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';
import { Bot } from '@mfe/shared/types';

@Component({
  selector: 'mfe-bot-list',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (bots(); as botList) {
      @for (bot of botList; track bot.id) {
        <div>{{ bot.name }}</div>
      }
    } @else {
      <p>Loading...</p>
    }
  `,
})
export class BotListComponent {
  private readonly http = inject(HttpClient);

  readonly bots = toSignal(this.http.get<Bot[]>('/api/bots'), {
    initialValue: undefined,
  });
}
```

No `async` pipe, no `subscribe()`, no `ngOnDestroy`. The signal is `undefined` until the HTTP response arrives, then holds the bot array for the component's lifetime.

### Signal-Driven Search with Debounce

When a signal (like a search query input) needs RxJS operators before fetching, convert to Observable, pipe, then convert back.

```typescript
// libs/chat/feature-bot-search/src/lib/bot-search.component.ts
import { Component, ChangeDetectionStrategy, signal, inject } from '@angular/core';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';
import { debounceTime, distinctUntilChanged, switchMap, catchError } from 'rxjs';
import { of } from 'rxjs';
import { Bot } from '@mfe/shared/types';

@Component({
  selector: 'mfe-bot-search',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input
      type="text"
      [value]="query()"
      (input)="query.set($any($event.target).value)"
      placeholder="Search bots..."
    />
    @for (bot of results(); track bot.id) {
      <div>{{ bot.name }}</div>
    }
  `,
})
export class BotSearchComponent {
  private readonly http = inject(HttpClient);

  readonly query = signal('');

  readonly results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(q =>
        q.length < 2
          ? of([])
          : this.http.get<Bot[]>('/api/bots', { params: { q } }),
      ),
      catchError(() => of([])),
    ),
    { initialValue: [] },
  );
}
```

This is the canonical "signal → Observable → signal" sandwich. The query signal feeds into RxJS for debouncing and switchMapping, then the result comes back as a signal for the template.

### `requireSync` with BehaviorSubject

When wrapping a `BehaviorSubject` or any Observable that emits synchronously, use `requireSync` to get a non-nullable signal type.

```typescript
// libs/shared/data-access-auth/src/lib/auth.service.ts
import { Injectable, signal } from '@angular/core';
import { BehaviorSubject } from 'rxjs';
import { toSignal } from '@angular/core/rxjs-interop';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly isAuthenticated$ = new BehaviorSubject<boolean>(false);

  // Signal<boolean> — no undefined, because BehaviorSubject always emits on subscribe
  readonly isAuthenticated = toSignal(this.isAuthenticated$, {
    requireSync: true,
  });

  login(): void {
    this.isAuthenticated$.next(true);
  }

  logout(): void {
    this.isAuthenticated$.next(false);
  }
}
```

### `toObservable` for Route-Driven Data Loading

Convert a signal-based route input into an Observable to leverage `switchMap` for data fetching.

```typescript
// libs/chat/feature-bot-detail/src/lib/bot-detail.component.ts
import { Component, ChangeDetectionStrategy, input, inject } from '@angular/core';
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { switchMap, retry } from 'rxjs';
import { HttpClient } from '@angular/common/http';
import { BotDetail } from '@mfe/shared/types';

@Component({
  selector: 'mfe-bot-detail',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (bot(); as detail) {
      <h1>{{ detail.name }}</h1>
    }
  `,
})
export class BotDetailComponent {
  private readonly http = inject(HttpClient);

  readonly botId = input.required<string>();

  readonly bot = toSignal(
    toObservable(this.botId).pipe(
      switchMap(id => this.http.get<BotDetail>(`/api/bots/${encodeURIComponent(id)}`)),
      retry({ count: 2, delay: 1000 }),
    ),
  );
}
```

The `botId` signal input changes whenever the route parameter changes (via `withComponentInputBinding`). `toObservable` feeds each new ID into `switchMap`, cancelling any in-flight request.

## NX Monorepo Integration

### Library Placement

Interop code lives wherever the conversion happens — typically in feature or data-access libraries:

```
libs/
  shared/
    data-access-auth/       ← toSignal wrapping BehaviorSubject
    data-access-bots/       ← toSignal wrapping HttpClient calls
  chat/
    feature-bot-search/     ← toObservable → pipe → toSignal in component
    feature-bot-detail/     ← toObservable(input()) → switchMap → toSignal
```

### Generator Commands

```bash
# Create a data-access library for bot operations
nx g @nx/angular:library data-access-bots \
  --directory=libs/shared/data-access-bots \
  --standalone --flat --projectNameAndRootFormat=as-provided

# Create a feature library with search component
nx g @nx/angular:library feature-bot-search \
  --directory=libs/chat/feature-bot-search \
  --standalone --flat --projectNameAndRootFormat=as-provided
```

### Import Path

All interop functions come from `@angular/core/rxjs-interop` — a secondary entry point that tree-shakes independently. No extra package install needed.

```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
```

### Lint Rule for Consistent Usage

Add an ESLint rule to flag `async` pipe usage in templates when `toSignal` is preferred:

```json
// .eslintrc.json (per-project)
{
  "rules": {
    "@angular-eslint/template/prefer-signal-reads": "warn"
  }
}
```

## Multi-Brand Considerations

The `toSignal` / `toObservable` bridge is brand-agnostic — it operates at the reactivity layer, below any brand logic. However, brand-dependent Observables benefit from signal conversion:

```typescript
// libs/shared/data-access-theme/src/lib/theme.service.ts
import { Injectable, inject, computed } from '@angular/core';
import { toObservable } from '@angular/core/rxjs-interop';
import { switchMap } from 'rxjs';
import { HttpClient } from '@angular/common/http';
import { BRAND_SERVICE } from '@mfe/shared/types';

@Injectable({ providedIn: 'root' })
export class ThemeService {
  private readonly brandService = inject(BRAND_SERVICE);
  private readonly http = inject(HttpClient);

  // Convert brand signal to Observable for HTTP switching
  readonly themeConfig$ = toObservable(
    computed(() => this.brandService.activeBrand().key),
  ).pipe(
    switchMap(brandKey =>
      this.http.get(`/api/themes/${encodeURIComponent(brandKey)}`),
    ),
  );
}
```

When the brand switches (WideBot `#ff5200` → Hulul `#3434ff` → AQL `#9900ff`), the `computed` signal emits the new brand key. `toObservable` feeds it into `switchMap`, cancelling any in-flight theme request and fetching the new theme configuration. This pattern avoids manual subscription management for brand-reactive data loading.

| Brand | Key | Use Case |
|-------|-----|----------|
| WideBot | `widebot` | Default theme; most common path |
| Hulul | `hulul` | Arabic-first; may load RTL-specific theme tokens |
| AQL | `aql` | Smaller base type scale (14px); theme adjusts spacing |

## Common Pitfalls

### 1. Calling `toSignal()` Inside `ngOnInit` Without Injector

**Wrong:**

```typescript
export class MyComponent {
  data!: Signal<Data | undefined>;

  ngOnInit(): void {
    this.data = toSignal(this.http.get<Data>('/api/data'));
    // ❌ NG0203: toSignal() requires an injection context
  }
}
```

`toSignal` needs an injection context. `ngOnInit` runs outside the constructor injection phase.

**Fix:** Call `toSignal` at field initialisation or pass `{ injector }`:

```typescript
export class MyComponent {
  private readonly injector = inject(Injector);
  private readonly http = inject(HttpClient);

  readonly data = toSignal(this.http.get<Data>('/api/data'));
  // ✅ Field initialiser runs in injection context
}
```

### 2. Using `toSignal` on a Cold Observable That Creates Duplicate Requests

**Wrong:**

```typescript
export class DashboardComponent {
  private readonly http = inject(HttpClient);

  // Each toSignal subscribes independently — two HTTP requests!
  readonly bots = toSignal(this.http.get<Bot[]>('/api/bots'));
  readonly botCount = computed(() => this.bots()?.length ?? 0);
}
```

This is fine if `bots` and `botCount` share the same signal. But if you accidentally call `toSignal` twice on the same cold Observable:

```typescript
// ❌ Two separate subscriptions = two HTTP requests
readonly bots1 = toSignal(this.http.get<Bot[]>('/api/bots'));
readonly bots2 = toSignal(this.http.get<Bot[]>('/api/bots'));
```

**Fix:** Share the source Observable or reuse the signal:

```typescript
private readonly bots$ = this.http.get<Bot[]>('/api/bots').pipe(shareReplay(1));
readonly bots = toSignal(this.bots$);
readonly botsAlt = this.bots; // Reuse the same signal
```

### 3. Expecting `toObservable` to Emit Intermediate Synchronous Values

**Wrong assumption:**

```typescript
const count = signal(0);
const count$ = toObservable(count);

count$.subscribe(v => console.log(v)); // Expect: 1, 2, 3
count.set(1);
count.set(2);
count.set(3);
// Actual: only 3 is logged (after microtask)
```

`toObservable` coalesces synchronous updates — only the last value emits. This is by design (glitch-free semantics) but surprises developers expecting `BehaviorSubject`-like behaviour.

**Fix:** If you need every intermediate value, use a `Subject` directly instead of converting a signal.

### 4. Forgetting `initialValue` and Getting `undefined` in Strict Templates

**Wrong:**

```typescript
readonly user = toSignal(this.authService.user$);
// Type: Signal<User | undefined>
// Template: user().name — ❌ Object is possibly 'undefined'
```

**Fix:** Provide `initialValue` or use nullish handling in the template:

```typescript
readonly user = toSignal(this.authService.user$, {
  initialValue: { name: 'Guest', role: 'anonymous' } as User,
});
// Type: Signal<User> — no undefined
```

### 5. Using `manualCleanup` in a Component Without Completing the Observable

**Wrong:**

```typescript
readonly data = toSignal(this.someService.infiniteStream$, {
  manualCleanup: true,
});
// ❌ Memory leak — subscription never cleaned up when component destroys
```

`manualCleanup: true` disables automatic teardown. It is safe for self-completing Observables (`take(1)`, HTTP calls) but leaks on infinite streams.

**Fix:** Only use `manualCleanup` for Observables that complete naturally. For infinite streams, rely on the default automatic cleanup.

## Advanced Patterns

### Composable Data-Fetch Factory

Create a reusable factory that wraps `toSignal` with loading and error state:

```typescript
// libs/shared/util-signal-fetch/src/lib/signal-fetch.ts
import { Signal, signal, computed, Injector } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { Observable, catchError, of, startWith, map } from 'rxjs';

interface FetchState<T> {
  data: T | undefined;
  loading: boolean;
  error: unknown | undefined;
}

interface FetchResult<T> {
  data: Signal<T | undefined>;
  loading: Signal<boolean>;
  error: Signal<unknown | undefined>;
}

export function signalFetch<T>(
  source$: Observable<T>,
  injector: Injector,
): FetchResult<T> {
  const state = toSignal(
    source$.pipe(
      map(data => ({ data, loading: false, error: undefined } as FetchState<T>)),
      startWith({ data: undefined, loading: true, error: undefined } as FetchState<T>),
      catchError(err =>
        of({ data: undefined, loading: false, error: err } as FetchState<T>),
      ),
    ),
    { requireSync: true, injector },
  );

  return {
    data: computed(() => state().data),
    loading: computed(() => state().loading),
    error: computed(() => state().error),
  };
}
```

Usage in a component:

```typescript
// libs/chat/feature-analytics/src/lib/analytics.component.ts
import { Component, ChangeDetectionStrategy, inject, Injector } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { signalFetch } from '@mfe/shared/util-signal-fetch';
import { AnalyticsData } from '@mfe/shared/types';

@Component({
  selector: 'mfe-analytics',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (analytics.loading()) {
      <mfe-skeleton />
    } @else if (analytics.error()) {
      <p>Failed to load analytics</p>
    } @else {
      <mfe-chart [data]="analytics.data()!" />
    }
  `,
})
export class AnalyticsComponent {
  private readonly http = inject(HttpClient);
  private readonly injector = inject(Injector);

  readonly analytics = signalFetch(
    this.http.get<AnalyticsData>('/api/analytics'),
    this.injector,
  );
}
```

This eliminates the repetitive `toSignal` + loading flag + error handling pattern across dozens of feature components in the MFE platform. The factory runs in any injection context because it accepts an explicit `Injector`.

### Cross-MFE Event Bridge with `toObservable`

When a shell signal (like the active tenant) must be consumed by a remote that still uses Observable-based services:

```typescript
// libs/shared/util-tenant-bridge/src/lib/tenant-bridge.ts
import { inject, Injectable } from '@angular/core';
import { toObservable } from '@angular/core/rxjs-interop';
import { TENANT_SERVICE } from '@mfe/shared/types';

@Injectable({ providedIn: 'root' })
export class TenantBridge {
  private readonly tenantService = inject(TENANT_SERVICE);

  /** Observable for legacy services that have not migrated to signals */
  readonly activeTenant$ = toObservable(this.tenantService.activeTenant);
}
```

Remote teams inject `TenantBridge` and subscribe to `activeTenant$` in their existing RxJS pipelines without needing to refactor to signals yet.

## Testing

### Testing `toSignal` with Vitest

```typescript
// libs/shared/data-access-bots/src/lib/bot.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideHttpClient } from '@angular/common/http';
import { BotService } from './bot.service';

describe('BotService', () => {
  let service: BotService;
  let httpController: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideHttpClient(),
        provideHttpClientTesting(),
        BotService,
      ],
    });

    service = TestBed.inject(BotService);
    httpController = TestBed.inject(HttpTestingController);
  });

  it('should expose HTTP response as signal', () => {
    // Signal starts undefined before HTTP responds
    expect(service.bots()).toBeUndefined();

    // Flush the HTTP request
    const req = httpController.expectOne('/api/bots');
    req.flush([{ id: '1', name: 'TestBot' }]);

    // Signal now holds the response
    expect(service.bots()).toEqual([{ id: '1', name: 'TestBot' }]);
  });

  afterEach(() => httpController.verify());
});
```

### Testing `toObservable` with Vitest

```typescript
// libs/shared/util-tenant-bridge/src/lib/tenant-bridge.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { firstValueFrom } from 'rxjs';
import { TenantBridge } from './tenant-bridge';
import { TENANT_SERVICE } from '@mfe/shared/types';

describe('TenantBridge', () => {
  const mockTenant = signal('bot-123');

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        { provide: TENANT_SERVICE, useValue: { activeTenant: mockTenant } },
        TenantBridge,
      ],
    });
  });

  it('should emit current tenant on subscribe', async () => {
    const bridge = TestBed.inject(TenantBridge);
    const value = await firstValueFrom(bridge.activeTenant$);
    expect(value).toBe('bot-123');
  });

  it('should emit when tenant signal changes', async () => {
    const bridge = TestBed.inject(TenantBridge);
    const values: string[] = [];

    bridge.activeTenant$.subscribe(v => values.push(v));

    // Wait for initial emission
    await TestBed.inject(TestBed).whenStable();

    mockTenant.set('bot-456');

    // Wait for effect to propagate
    await new Promise(resolve => setTimeout(resolve, 0));

    expect(values).toContain('bot-456');
  });
});
```

## Related Topics

- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — the signal primitives that `toSignal` produces and `toObservable` consumes
- [41. provideZonelessChangeDetection()](guides/02-angular-21-core/041-providezonelesschangedetection.md) — zoneless mode makes signal-based reactivity the primary change detection trigger, increasing the importance of `toSignal`
- [40. Functional interceptors: HttpInterceptorFn](guides/02-angular-21-core/040-functional-interceptors.md) — HTTP interceptors process the requests that `toSignal` wraps into signals
- [43. Zone.js migration path](guides/02-angular-21-core/043-zonejs-migration-path.md) — `toSignal` is a key tool for migrating zone-dependent Observable code to zoneless-compatible signal code
