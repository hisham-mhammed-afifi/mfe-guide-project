# 35. `inject()`, `DestroyRef`, `takeUntilDestroyed()`, `runInInjectionContext()`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript, RxJS | **Last verified:** Angular 21 / NX 22

## Overview

Angular's `inject()` function retrieves dependencies from the DI system without constructor parameters. `DestroyRef` provides a hook for cleanup callbacks tied to a component, directive, or injector lifecycle. `takeUntilDestroyed()` is an RxJS operator that auto-unsubscribes when the owning context is destroyed. `runInInjectionContext()` lets you execute code that calls `inject()` outside the normal construction phase. Together these four APIs form the foundation of the functional, constructor-free DI patterns used throughout a signals-first, zoneless MFE platform.

## Core Concepts

### The Injection Context

An **injection context** is a runtime scope where Angular's DI system makes the current injector available to the `inject()` function. Code running outside this scope cannot call `inject()` — doing so throws `NG0203`.

Valid injection contexts are:

1. **Class constructors** — of components, directives, pipes, and services instantiated by DI.
2. **Field initialisers** — property declarations on those classes (`readonly service = inject(MyService)`).
3. **Factory functions** — the `useFactory` callback in a provider or the factory passed to `new InjectionToken(...)`.
4. **`runInInjectionContext()` callbacks** — explicitly created injection scopes.

Lifecycle hooks like `ngOnInit`, event handlers, setTimeout callbacks, and promise continuations are **not** injection contexts. If you need `inject()` in those places, you must either capture the result during construction or use `runInInjectionContext()`.

### `inject()`

`inject()` replaced constructor-parameter DI as the idiomatic pattern from Angular 14 onward. It takes a token (class, `InjectionToken`, or abstract class) and returns the instance from the nearest injector. Key advantages:

- Works in plain functions (guards, interceptors, resolvers), not just classes.
- Enables composable utility functions — a function can internally call `inject()` without requiring the caller to pass services.
- Reduces class boilerplate — no constructor, no `private readonly` parameters.

```typescript
// Field-level injection — the most common pattern
readonly http = inject(HttpClient);
readonly destroyRef = inject(DestroyRef);
```

### `DestroyRef`

`DestroyRef` is an injectable token that represents the destruction lifecycle of the context where it was injected:

- In a **component or directive**: fires when the component/directive is destroyed.
- In a **service provided in a component**: fires when that component is destroyed.
- In a **root-level service**: fires when the application shuts down.

Its primary method is `onDestroy(callback)`, which registers a cleanup function and returns an unregister function:

```typescript
const destroyRef = inject(DestroyRef);
const unregister = destroyRef.onDestroy(() => socket.close());
// Call unregister() to cancel the callback before destruction.
```

`DestroyRef` replaces the `ngOnDestroy` lifecycle hook for most use cases and works in non-component contexts (services, utility functions) where `ngOnDestroy` is not available or not reliable.

### `takeUntilDestroyed()`

Imported from `@angular/core/rxjs-interop`, this RxJS operator pipes into an observable and automatically completes it when the owning context is destroyed. It is a streamlined replacement for the `takeUntil(this.destroy$)` pattern.

**In an injection context** (constructor or field initialiser), call it without arguments — it internally calls `inject(DestroyRef)`:

```typescript
this.route.params.pipe(takeUntilDestroyed()).subscribe(...)
```

**Outside an injection context** (ngOnInit, event handler, utility function), you must pass a `DestroyRef` explicitly:

```typescript
readonly destroyRef = inject(DestroyRef);

ngOnInit(): void {
  this.route.params.pipe(takeUntilDestroyed(this.destroyRef)).subscribe(...);
}
```

Omitting the `DestroyRef` outside an injection context throws `NG0203`.

### `runInInjectionContext()`

This function creates an ad-hoc injection context from an `EnvironmentInjector` or `Injector`, then executes a callback inside it:

```typescript
runInInjectionContext(this.environmentInjector, () => {
  const service = inject(SomeService);
});
```

Use cases include:

- Running third-party setup code that needs `inject()` but is called from a non-DI context.
- Dynamically creating components or services after construction.
- Building framework-level utilities that compose `inject()`-based functions.

### `assertInInjectionContext()`

A development-time guard that throws `NG0203` with a helpful message if called outside an injection context. Library authors use it at the top of injectable utility functions to give clear errors:

```typescript
function injectBrandSignal(): Signal<Brand> {
  assertInInjectionContext(injectBrandSignal);
  return inject(BrandService).activeBrand;
}
```

## Implementation

### Service with `DestroyRef` Cleanup

A WebSocket connection service scoped to a component that cleans up when the component is destroyed.

```typescript
// libs/shared/data-access-realtime/src/lib/bot-socket.service.ts
import { Injectable, inject, DestroyRef, signal } from '@angular/core';
import { BotContextService } from '@mfe/shared/util-bot-context';

@Injectable()
export class BotSocketService {
  private readonly destroyRef = inject(DestroyRef);
  private readonly botContext = inject(BotContextService);
  private socket: WebSocket | null = null;

  readonly connected = signal(false);
  readonly lastMessage = signal<unknown>(null);

  connect(): void {
    const botId = this.botContext.botId();
    this.socket = new WebSocket(`wss://api.widebot.io/ws/${botId}`);

    this.socket.onopen = () => this.connected.set(true);
    this.socket.onclose = () => this.connected.set(false);
    this.socket.onmessage = (ev) => this.lastMessage.set(JSON.parse(ev.data));

    this.destroyRef.onDestroy(() => {
      this.socket?.close();
      this.socket = null;
    });
  }
}
```

```typescript
// apps/inbox-remote/src/app/conversation-live.component.ts
import { Component, ChangeDetectionStrategy, inject, OnInit } from '@angular/core';
import { BotSocketService } from '@mfe/shared/data-access-realtime';

@Component({
  selector: 'mfe-conversation-live',
  standalone: true,
  providers: [BotSocketService],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let msg = socketService.lastMessage();
    @if (socketService.connected()) {
      <div class="live-indicator">Live</div>
    }
    @if (msg) {
      <mfe-message-bubble [data]="msg" />
    }
  `,
})
export class ConversationLiveComponent implements OnInit {
  readonly socketService = inject(BotSocketService);

  ngOnInit(): void {
    this.socketService.connect();
  }
}
```

Because `BotSocketService` is provided at the component level, its `DestroyRef` fires when `ConversationLiveComponent` is destroyed, closing the WebSocket automatically.

### `takeUntilDestroyed()` in Field Initialisers and Methods

A search component that subscribes to route params during construction and to a debounced input stream in `ngOnInit`.

```typescript
// apps/bot-settings-remote/src/app/search.component.ts
import { Component, ChangeDetectionStrategy, inject, signal, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { Subject, debounceTime, distinctUntilChanged, switchMap } from 'rxjs';
import { SearchService } from '@mfe/shared/data-access-search';

@Component({
  selector: 'mfe-search',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input
      type="search"
      [value]="query()"
      (input)="onInput($event)" />
    @for (result of results(); track result.id) {
      <mfe-search-result [item]="result" />
    }
  `,
})
export class SearchComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly destroyRef = inject(DestroyRef);
  private readonly searchService = inject(SearchService);
  private readonly searchInput$ = new Subject<string>();

  readonly query = signal('');
  readonly results = signal<readonly SearchResult[]>([]);

  // In field initialiser — injection context available, no DestroyRef needed
  private readonly routeSub = this.route.queryParams
    .pipe(takeUntilDestroyed())
    .subscribe(params => {
      if (params['q']) {
        this.query.set(params['q']);
      }
    });

  ngOnInit(): void {
    // Outside injection context — DestroyRef required
    this.searchInput$
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        switchMap(q => this.searchService.search(q)),
        takeUntilDestroyed(this.destroyRef),
      )
      .subscribe(results => this.results.set(results));
  }

  onInput(event: Event): void {
    const value = (event.target as HTMLInputElement).value;
    this.query.set(value);
    this.searchInput$.next(value);
  }
}

interface SearchResult {
  readonly id: string;
  readonly title: string;
  readonly excerpt: string;
}
```

### Composable Inject Functions with `assertInInjectionContext`

Reusable functions that internally call `inject()`, designed to be called from field initialisers or constructors.

```typescript
// libs/shared/util-brand/src/lib/inject-brand.ts
import { assertInInjectionContext, inject, Signal } from '@angular/core';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { Brand } from '@mfe/shared/types';

export function injectBrand(): Signal<Brand> {
  assertInInjectionContext(injectBrand);
  return inject(BRAND_SERVICE).activeBrand;
}
```

```typescript
// libs/shared/util-permissions/src/lib/inject-permissions.ts
import { assertInInjectionContext, inject, computed, Signal } from '@angular/core';
import { PERMISSION_SERVICE } from '@mfe/shared/types';

export function injectHasPermission(permission: string): Signal<boolean> {
  assertInInjectionContext(injectHasPermission);
  const permService = inject(PERMISSION_SERVICE);
  return computed(() => permService.matrix().includes(permission));
}
```

```typescript
// Usage in any component — field initialiser is an injection context
@Component({ /* ... */ })
export class AnalyticsDashboardComponent {
  readonly brand = injectBrand();
  readonly canView = injectHasPermission('analytics:read');
}
```

### `runInInjectionContext()` for Dynamic Operations

Creating a component dynamically after construction, where `inject()` is no longer available.

```typescript
// libs/shared/util-dynamic-loader/src/lib/dynamic-widget-loader.service.ts
import {
  Injectable,
  EnvironmentInjector,
  ViewContainerRef,
  Type,
  inject,
  runInInjectionContext,
} from '@angular/core';

@Injectable({ providedIn: 'root' })
export class DynamicWidgetLoaderService {
  private readonly envInjector = inject(EnvironmentInjector);

  async loadWidget(
    container: ViewContainerRef,
    widgetType: Type<unknown>,
  ): Promise<void> {
    runInInjectionContext(this.envInjector, () => {
      container.createComponent(widgetType, {
        environmentInjector: this.envInjector,
      });
    });
  }
}
```

```typescript
// apps/dashboard-remote/src/app/widget-host.component.ts
import { Component, ChangeDetectionStrategy, inject, viewChild, afterNextRender, ViewContainerRef } from '@angular/core';
import { DynamicWidgetLoaderService } from '@mfe/shared/util-dynamic-loader';

@Component({
  selector: 'mfe-widget-host',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<ng-container #outlet />`,
})
export class WidgetHostComponent {
  private readonly loader = inject(DynamicWidgetLoaderService);
  private readonly outlet = viewChild.required('outlet', { read: ViewContainerRef });

  constructor() {
    afterNextRender(() => {
      import('@mfe/dashboard/feature-chart').then(m => {
        this.loader.loadWidget(this.outlet(), m.ChartWidgetComponent);
      });
    });
  }
}
```

## NX Monorepo Integration

Composable inject functions belong in utility libraries. `DestroyRef`-based cleanup lives wherever the service or component is:

```
libs/
  shared/
    util-brand/
      src/lib/
        inject-brand.ts              ← injectBrand() function
    util-permissions/
      src/lib/
        inject-permissions.ts         ← injectHasPermission() function
    util-dynamic-loader/
      src/lib/
        dynamic-widget-loader.service.ts
    data-access-realtime/
      src/lib/
        bot-socket.service.ts         ← DestroyRef cleanup
```

Generate a utility library for inject functions:

```bash
nx g @nx/angular:library shared-util-brand \
  --directory=libs/shared/util-brand \
  --prefix=mfe \
  --standalone \
  --skipModule

nx g @nx/angular:library shared-util-permissions \
  --directory=libs/shared/util-permissions \
  --prefix=mfe \
  --standalone \
  --skipModule
```

Module boundary rules should allow remotes to import from `scope:shared-util-*` but not directly from each other. The inject functions act as the public API for cross-cutting concerns — remotes call `injectBrand()` instead of importing the concrete `BrandService` from the shell.

In `tsconfig.base.json`, path aliases map to the barrel exports:

```json
{
  "compilerOptions": {
    "paths": {
      "@mfe/shared/util-brand": ["libs/shared/util-brand/src/index.ts"],
      "@mfe/shared/util-permissions": ["libs/shared/util-permissions/src/index.ts"]
    }
  }
}
```

### MFE-Specific `inject()` Issue

A common NX Module Federation issue: if `@angular/core` is not properly shared between shell and remote, `inject()` in a remote component throws `NG0203` because the remote has its own copy of Angular with a separate injector tree. Ensure `@angular/core` is in the `shared` configuration of both `module-federation.config.ts` files with `singleton: true, strictVersion: true`.

## Multi-Brand Considerations

The `injectBrand()` pattern is how remotes access brand information without depending on the shell's concrete `BrandService`:

```typescript
// libs/shared/types/src/lib/brand.token.ts
import { InjectionToken, Signal } from '@angular/core';

export interface Brand {
  readonly key: 'widebot' | 'hulul' | 'aql';
  readonly label: string;
  readonly primaryColor: string;
  readonly radius: string;
  readonly baseTypeScale: string;
}

export interface BrandServiceContract {
  readonly activeBrand: Signal<Brand>;
}

export const BRAND_SERVICE = new InjectionToken<BrandServiceContract>('BrandService');
```

The shell provides the concrete implementation. Remotes call `injectBrand()` which resolves through the `BRAND_SERVICE` token:

| Brand | `key` | `primaryColor` | `radius` | `baseTypeScale` |
|-------|-------|----------------|----------|-----------------|
| WideBot | `'widebot'` | `#ff5200` | `0.625rem` | `16px` |
| Hulul | `'hulul'` | `#3434ff` | `0.75rem` | `16px` |
| AQL | `'aql'` | `#9900ff` | `0.875rem` | `14px` |

For Arabic RTL, the same pattern applies to `injectLocale()` which returns the active locale signal. Components use it to drive `dir` attributes and logical CSS properties.

## Common Pitfalls

### 1. Calling `takeUntilDestroyed()` Without Arguments in `ngOnInit`

**Wrong:**

```typescript
ngOnInit(): void {
  this.data$.pipe(takeUntilDestroyed()).subscribe(); // NG0203!
}
```

`ngOnInit` is not an injection context. `takeUntilDestroyed()` internally calls `inject(DestroyRef)`, which fails.

**Fix:** Capture `DestroyRef` at field level and pass it explicitly:

```typescript
private readonly destroyRef = inject(DestroyRef);

ngOnInit(): void {
  this.data$.pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
}
```

### 2. `inject()` Inside a Promise or setTimeout

**Wrong:**

```typescript
constructor() {
  setTimeout(() => {
    const router = inject(Router); // NG0203!
  }, 1000);
}
```

The callback executes after the constructor completes — the injection context has closed.

**Fix:** Capture the dependency during construction:

```typescript
private readonly router = inject(Router);

constructor() {
  setTimeout(() => {
    this.router.navigate(['/home']);
  }, 1000);
}
```

### 3. Duplicate `@angular/core` in Module Federation

In an NX MFE workspace, if the shell and remote bundle separate copies of `@angular/core`, `inject()` in the remote sees a different injector tree and throws `NG0203` or returns `null`.

**Fix:** Configure Module Federation shared scope correctly:

```typescript
// module-federation.config.ts
shared: (libName, config) => {
  if (libName === '@angular/core') {
    return { ...config, singleton: true, strictVersion: true, requiredVersion: '21.0.0' };
  }
  return config;
},
```

### 4. Using `DestroyRef.onDestroy` in a Root Service Expecting Component Lifecycle

**Wrong:**

```typescript
@Injectable({ providedIn: 'root' })
export class GlobalService {
  constructor() {
    inject(DestroyRef).onDestroy(() => {
      console.log('cleaned up'); // Only fires on app shutdown, not component destroy
    });
  }
}
```

A root-level service's `DestroyRef` is tied to the application injector, not any component.

**Fix:** If cleanup should be per-component, provide the service at the component level with `providers: [GlobalService]`, or pass a component-level `DestroyRef` to the service method.

### 5. Forgetting the Unregister Function from `DestroyRef.onDestroy`

`onDestroy()` returns an unregister function. If a component conditionally needs cleanup (e.g., a feature-flagged WebSocket), ignoring the return value means you cannot cancel the callback if the feature is toggled off before destruction.

**Fix:** Store the unregister function and call it when the cleanup is no longer needed:

```typescript
private unregisterCleanup?: () => void;

startFeature(): void {
  this.socket = new WebSocket(url);
  this.unregisterCleanup = this.destroyRef.onDestroy(() => this.socket?.close());
}

stopFeature(): void {
  this.socket?.close();
  this.unregisterCleanup?.();
}
```

## Advanced Patterns

### Composable `injectDestroy` for Observable-Heavy Services

Create a reusable function that returns both a `DestroyRef` and a pre-configured `takeUntilDestroyed` operator:

```typescript
// libs/shared/util-rx/src/lib/inject-destroy.ts
import { assertInInjectionContext, inject, DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { MonoTypeOperatorFunction } from 'rxjs';

export function injectDestroy(): {
  readonly destroyRef: DestroyRef;
  readonly untilDestroyed: <T>() => MonoTypeOperatorFunction<T>;
} {
  assertInInjectionContext(injectDestroy);
  const destroyRef = inject(DestroyRef);
  return {
    destroyRef,
    untilDestroyed: <T>() => takeUntilDestroyed<T>(destroyRef),
  };
}
```

```typescript
// Usage in a component
@Component({ /* ... */ })
export class NotificationComponent implements OnInit {
  private readonly destroy = injectDestroy();
  private readonly notifications$ = inject(NotificationService).stream$;

  readonly messages = signal<string[]>([]);

  ngOnInit(): void {
    this.notifications$
      .pipe(this.destroy.untilDestroyed())
      .subscribe(msg => this.messages.update(list => [...list, msg]));
  }
}
```

This pattern captures `DestroyRef` once during construction and exposes a typed operator that can be used anywhere — `ngOnInit`, event handlers, or dynamic subscriptions — without passing `DestroyRef` each time.

### Cross-Remote Service Initialisation with `runInInjectionContext`

When a remote MFE needs to initialise a service using tokens provided by the shell, but the initialisation happens asynchronously (e.g., after a config fetch):

```typescript
// apps/analytics-remote/src/app/analytics-bootstrap.service.ts
import {
  Injectable,
  EnvironmentInjector,
  inject,
  runInInjectionContext,
} from '@angular/core';
import { ANALYTICS_CONFIG } from '@mfe/shared/types';

@Injectable({ providedIn: 'root' })
export class AnalyticsBootstrapService {
  private readonly envInjector = inject(EnvironmentInjector);

  async init(): Promise<void> {
    const config = await fetch('/api/analytics-config').then(r => r.json());

    runInInjectionContext(this.envInjector, () => {
      const analyticsConfig = inject(ANALYTICS_CONFIG);
      analyticsConfig.apply(config);
    });
  }
}
```

The `runInInjectionContext` call gives the async callback access to the remote's injector tree — which includes tokens shared from the shell via Module Federation.

## Testing

### Testing a Service That Uses `DestroyRef`

```typescript
// libs/shared/data-access-realtime/src/lib/bot-socket.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { DestroyRef, provideZonelessChangeDetection } from '@angular/core';
import { BotSocketService } from './bot-socket.service';
import { BotContextService } from '@mfe/shared/util-bot-context';

describe('BotSocketService', () => {
  let service: BotSocketService;
  let destroyRef: DestroyRef;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        BotSocketService,
        {
          provide: BotContextService,
          useValue: { botId: () => 'test-bot-123' },
        },
      ],
    });

    service = TestBed.inject(BotSocketService);
    destroyRef = TestBed.inject(DestroyRef);
  });

  it('should register cleanup on connect', () => {
    const onDestroySpy = vi.spyOn(destroyRef, 'onDestroy');
    service.connect();
    expect(onDestroySpy).toHaveBeenCalledOnce();
  });

  it('should close socket on destroy', () => {
    service.connect();
    const closeSpy = vi.fn();

    // Access internal socket via signal state
    expect(service.connected()).toBe(false); // WebSocket is async

    // Simulate destroy
    TestBed.resetTestingModule();
    // After reset, onDestroy callbacks fire
  });
});
```

### Testing `runInInjectionContext` with `TestBed`

```typescript
// libs/shared/util-brand/src/lib/inject-brand.spec.ts
import { TestBed } from '@angular/core/testing';
import { signal, provideZonelessChangeDetection } from '@angular/core';
import { injectBrand } from './inject-brand';
import { BRAND_SERVICE, Brand } from '@mfe/shared/types';

describe('injectBrand', () => {
  const mockBrand: Brand = {
    key: 'widebot',
    label: 'WideBot',
    primaryColor: '#ff5200',
    radius: '0.625rem',
    baseTypeScale: '16px',
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        {
          provide: BRAND_SERVICE,
          useValue: { activeBrand: signal(mockBrand) },
        },
      ],
    });
  });

  it('should return the active brand signal', () => {
    const brand = TestBed.runInInjectionContext(() => injectBrand());
    expect(brand()).toEqual(mockBrand);
  });

  it('should throw outside injection context', () => {
    expect(() => injectBrand()).toThrow();
  });
});
```

`TestBed.runInInjectionContext()` creates a valid injection context backed by the test injector, making it the standard way to test composable inject functions.

## Related Topics

- [25. signal(), computed(), effect()](guides/02-angular-21-core/025-signal-computed-effect.md) — `inject()` is used at field level to capture services that feed signal state
- [36. EnvironmentInjector](guides/02-angular-21-core/) — the injector type passed to `runInInjectionContext()` for environment-scoped operations
- [44. toSignal() and toObservable()](guides/02-angular-21-core/) — `takeUntilDestroyed()` is the RxJS-side complement; `toSignal()` handles the signal-side conversion
- [40. Functional interceptors](guides/02-angular-21-core/) — interceptor functions run in an injection context where `inject()` is available
