# 36. `EnvironmentInjector` — Running Code in an Injection Context Outside the Component Tree

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`EnvironmentInjector` is an injector that lives outside the component tree and provides application-wide or feature-scoped dependency resolution. It is the injector behind `providedIn: 'root'`, route-level providers, and dynamically created scopes. In an MFE platform, `EnvironmentInjector` is the mechanism that lets the shell provide tokens that remotes consume, enables dynamic widget loading without hard component references, and supports creating isolated injector scopes for independently deployed features.

## Core Concepts

### Two Injector Hierarchies

Angular maintains two parallel injector trees:

1. **EnvironmentInjector hierarchy** — exists outside the DOM. Created by `bootstrapApplication()`, lazy-loaded routes, and explicit calls to `createEnvironmentInjector()`. Services declared with `providedIn: 'root'` live here. This is where application-level singletons, route-scoped services, and shared MFE tokens are resolved.

2. **ElementInjector hierarchy** — tied to the DOM. Created implicitly at each component and directive. Configured via the `providers` and `viewProviders` arrays on `@Component()` or `@Directive()`. This is where component-scoped services live.

When a component calls `inject(SomeService)`, Angular first searches the ElementInjector chain (up the component tree), then falls back to the EnvironmentInjector chain (up to the root). The first match wins.

### Where EnvironmentInjectors Are Created

- **`bootstrapApplication()`** creates the root `EnvironmentInjector` from the `ApplicationConfig.providers` array.
- **Lazy-loaded routes** with `providers` in their `Route` config create child `EnvironmentInjector` instances. Services provided there are scoped to that route subtree.
- **`createEnvironmentInjector()`** creates a child injector programmatically, useful for dynamic component loading or isolated feature scopes.
- **Module Federation** — when a remote bootstraps, the shell's `EnvironmentInjector` is typically the parent. Tokens registered in the shell are visible to remotes through the shared injector chain.

### `EnvironmentInjector` API

`EnvironmentInjector` is an abstract class that extends `Injector`:

- **`get<T>(token)`** — retrieves a dependency by token. Throws if not found (unless a fallback is provided).
- **`runInContext(fn)`** — executes a function in this injector's context so `inject()` works inside it. **Deprecated** in favour of the standalone `runInInjectionContext(injector, fn)` function.
- **`destroy()`** — destroys the injector and triggers all registered `DestroyRef` callbacks.
- **`destroyed`** — boolean flag indicating whether the injector has been destroyed.

### `createEnvironmentInjector()`

Creates a new child `EnvironmentInjector`:

```typescript
createEnvironmentInjector(
  providers: (Provider | EnvironmentProviders)[],
  parent: EnvironmentInjector,
  debugName?: string,
): EnvironmentInjector
```

The `providers` array defines what the new injector supplies. The `parent` is the injector it inherits from — tokens not found locally are resolved from the parent. The optional `debugName` helps identify the injector in DevTools.

### `runInInjectionContext()`

The standalone replacement for the deprecated `runInContext()` method:

```typescript
runInInjectionContext(injector: EnvironmentInjector, fn: () => T): T
```

Within `fn`, `inject()` resolves from the given injector. This is how you call `inject()`-based utility functions from places that are not naturally injection contexts — event handlers, async callbacks, dynamic initialisation.

### Relationship to Module Federation

In an MFE platform, the shell's `EnvironmentInjector` is the root. When a remote is loaded via Module Federation, its components are created within the shell's injector tree (as long as `@angular/core` is shared as a singleton). This means:

- Tokens provided in the shell's `ApplicationConfig` (brand signal, auth tokens, tenant signal) are available to remote components via `inject()`.
- Remotes can create their own child `EnvironmentInjector` for remote-scoped services.
- If `@angular/core` is not shared correctly, the remote gets its own root injector and loses access to shell tokens — the most common MFE DI failure.

## Implementation

### Dynamic Component Loading with `EnvironmentInjector`

Loading a widget component dynamically at runtime using `createComponent` and the environment injector.

```typescript
// libs/shared/util-dynamic-loader/src/lib/widget-loader.service.ts
import {
  Injectable,
  EnvironmentInjector,
  ViewContainerRef,
  Type,
  inject,
  createComponent,
} from '@angular/core';

@Injectable({ providedIn: 'root' })
export class WidgetLoaderService {
  private readonly envInjector = inject(EnvironmentInjector);

  loadWidget<T>(
    container: ViewContainerRef,
    component: Type<T>,
  ): T {
    const ref = createComponent(component, {
      environmentInjector: this.envInjector,
      elementInjector: container.injector,
    });
    container.insert(ref.hostView);
    return ref.instance;
  }
}
```

```typescript
// apps/dashboard-remote/src/app/dashboard-shell.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  inject,
  viewChild,
  afterNextRender,
  ViewContainerRef,
} from '@angular/core';
import { WidgetLoaderService } from '@mfe/shared/util-dynamic-loader';

@Component({
  selector: 'mfe-dashboard-shell',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="widget-grid">
      <ng-container #widgetSlot />
    </div>
  `,
})
export class DashboardShellComponent {
  private readonly loader = inject(WidgetLoaderService);
  private readonly widgetSlot = viewChild.required('widgetSlot', { read: ViewContainerRef });

  constructor() {
    afterNextRender(async () => {
      const { AnalyticsChartComponent } = await import(
        '@mfe/dashboard/feature-analytics-chart'
      );
      this.loader.loadWidget(this.widgetSlot(), AnalyticsChartComponent);
    });
  }
}
```

The `createComponent` call receives the root `EnvironmentInjector` (for resolving global tokens like brand and auth) and the `elementInjector` from the container (for resolving component-tree-scoped tokens).

### Creating a Scoped Injector for Feature Isolation

A feature module that creates its own `EnvironmentInjector` to provide scoped services that are destroyed when the feature unloads.

```typescript
// libs/analytics/util-analytics-scope/src/lib/analytics-scope.service.ts
import {
  Injectable,
  EnvironmentInjector,
  createEnvironmentInjector,
  inject,
  DestroyRef,
} from '@angular/core';
import { AnalyticsTracker } from '@mfe/shared/data-access-analytics';

@Injectable({ providedIn: 'root' })
export class AnalyticsScopeService {
  private readonly parentInjector = inject(EnvironmentInjector);
  private scopedInjector: EnvironmentInjector | null = null;

  createScope(botId: string): EnvironmentInjector {
    this.destroyScope();

    this.scopedInjector = createEnvironmentInjector(
      [
        {
          provide: AnalyticsTracker,
          useFactory: () => new AnalyticsTracker(botId),
        },
      ],
      this.parentInjector,
      `AnalyticsScope[${botId}]`,
    );

    return this.scopedInjector;
  }

  destroyScope(): void {
    if (this.scopedInjector && !this.scopedInjector.destroyed) {
      this.scopedInjector.destroy();
      this.scopedInjector = null;
    }
  }
}
```

```typescript
// apps/analytics-remote/src/app/analytics-feature.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  inject,
  OnInit,
  DestroyRef,
  EnvironmentInjector,
  runInInjectionContext,
} from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { AnalyticsScopeService } from '@mfe/analytics/util-analytics-scope';
import { AnalyticsTracker } from '@mfe/shared/data-access-analytics';

@Component({
  selector: 'mfe-analytics-feature',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<mfe-analytics-dashboard />`,
})
export class AnalyticsFeatureComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly scopeService = inject(AnalyticsScopeService);
  private readonly destroyRef = inject(DestroyRef);

  ngOnInit(): void {
    const botId = this.route.snapshot.params['botId'];
    const scopedInjector = this.scopeService.createScope(botId);

    this.destroyRef.onDestroy(() => this.scopeService.destroyScope());

    // Access the scoped tracker
    runInInjectionContext(scopedInjector, () => {
      const tracker = inject(AnalyticsTracker);
      tracker.init();
    });
  }
}
```

The scoped injector inherits all tokens from the parent (brand, auth, http) but adds a bot-specific `AnalyticsTracker`. When the component is destroyed, the scoped injector is destroyed too, triggering cleanup in any services that registered `DestroyRef` callbacks within it.

### Route-Level Providers as EnvironmentInjector Scopes

Lazy-loaded routes automatically create child `EnvironmentInjector` instances. Use this to scope services to a feature route:

```typescript
// apps/inbox-remote/src/app/inbox.routes.ts
import { Routes } from '@angular/router';
import { ConversationStateService } from '@mfe/inbox/data-access-conversation-state';

export const INBOX_ROUTES: Routes = [
  {
    path: ':botId/inbox',
    providers: [ConversationStateService],
    children: [
      {
        path: '',
        loadComponent: () =>
          import('@mfe/inbox/feature-list').then(m => m.ConversationListComponent),
      },
      {
        path: ':conversationId',
        loadComponent: () =>
          import('@mfe/inbox/feature-detail').then(m => m.ConversationDetailComponent),
      },
    ],
  },
];
```

`ConversationStateService` is instantiated in a child `EnvironmentInjector` created by the router for the `:botId/inbox` path. Both `ConversationListComponent` and `ConversationDetailComponent` share the same instance. When the user navigates away from the inbox route, the injector is destroyed and the service is cleaned up.

## NX Monorepo Integration

`EnvironmentInjector`-related code fits into utility and data-access libraries:

```
libs/
  shared/
    util-dynamic-loader/
      src/lib/
        widget-loader.service.ts       ← createComponent with EnvironmentInjector
    types/
      src/lib/
        brand.token.ts                  ← InjectionToken<BrandServiceContract>
        auth.token.ts                   ← InjectionToken<AuthServiceContract>
  analytics/
    util-analytics-scope/
      src/lib/
        analytics-scope.service.ts      ← createEnvironmentInjector
    data-access-analytics/
      src/lib/
        analytics-tracker.ts
```

Generate:

```bash
nx g @nx/angular:library analytics-util-analytics-scope \
  --directory=libs/analytics/util-analytics-scope \
  --prefix=mfe \
  --standalone \
  --skipModule
```

Module boundary rules should ensure that only the shell can provide root-level `EnvironmentInjector` tokens. Remotes consume them through `InjectionToken` contracts in `libs/shared/types/`:

```json
{
  "sourceTag": "type:app-remote",
  "onlyDependOnLibsWithTags": [
    "scope:shared",
    "scope:analytics"
  ]
}
```

The shell's `ApplicationConfig` is the single source of truth for the root `EnvironmentInjector`:

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { BrandService } from '@mfe/shell/util-brand';
import { SHELL_ROUTES } from './shell.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(SHELL_ROUTES),
    provideHttpClient(),
    { provide: BRAND_SERVICE, useClass: BrandService },
  ],
};
```

## Multi-Brand Considerations

The brand token is provided at the root `EnvironmentInjector` level by the shell. All remotes access it through the `BRAND_SERVICE` `InjectionToken`:

```typescript
// libs/shared/types/src/lib/brand.token.ts
import { InjectionToken, Signal } from '@angular/core';

export interface Brand {
  readonly key: 'widebot' | 'hulul' | 'aql';
  readonly primaryColor: string;
  readonly radius: string;
  readonly baseTypeScale: string;
}

export interface BrandServiceContract {
  readonly activeBrand: Signal<Brand>;
}

export const BRAND_SERVICE = new InjectionToken<BrandServiceContract>('BrandService');
```

When creating scoped injectors with `createEnvironmentInjector`, the brand token is inherited from the parent — no re-registration needed:

| Brand | `primaryColor` | `radius` | `baseTypeScale` |
|-------|----------------|----------|-----------------|
| WideBot | `#ff5200` | `0.625rem` | `16px` |
| Hulul | `#3434ff` | `0.75rem` | `16px` |
| AQL | `#9900ff` | `0.875rem` | `14px` |

Scoped injectors can override brand tokens for preview or white-label scenarios — e.g., a "theme preview" widget that temporarily switches brand without affecting the rest of the app:

```typescript
const previewInjector = createEnvironmentInjector(
  [{ provide: BRAND_SERVICE, useValue: previewBrandService }],
  this.parentInjector,
  'ThemePreview',
);
```

## Common Pitfalls

### 1. Forgetting to Destroy Programmatic Injectors

**Wrong:**

```typescript
handleAction(): void {
  const injector = createEnvironmentInjector([...], this.parentInjector);
  runInInjectionContext(injector, () => { /* use services */ });
  // injector is never destroyed — memory leak
}
```

Every `createEnvironmentInjector` call allocates memory for providers. If called repeatedly (e.g., in an event handler), leaked injectors accumulate.

**Fix:** Store the injector and destroy it when no longer needed, or tie it to a `DestroyRef`:

```typescript
private scopedInjector: EnvironmentInjector | null = null;
private readonly destroyRef = inject(DestroyRef);

handleAction(): void {
  this.scopedInjector?.destroy();
  this.scopedInjector = createEnvironmentInjector([...], this.parentInjector);
  this.destroyRef.onDestroy(() => this.scopedInjector?.destroy());
}
```

### 2. Using `elementInjector` When `environmentInjector` Is Needed

**Wrong:**

```typescript
const ref = createComponent(MyComponent, {
  elementInjector: someContainerRef.injector,
  // missing environmentInjector — uses NullInjector for environment tokens
});
```

Without `environmentInjector`, the component cannot resolve `providedIn: 'root'` services like `HttpClient`, `Router`, or the brand signal.

**Fix:** Always pass both injectors:

```typescript
const ref = createComponent(MyComponent, {
  environmentInjector: this.envInjector,
  elementInjector: someContainerRef.injector,
});
```

### 3. Singleton Violation via Duplicate `@angular/core` in Module Federation

If the shell and remote bundle separate copies of `@angular/core`, they have separate root `EnvironmentInjector` instances. A `providedIn: 'root'` service in the shell is invisible to the remote.

**Fix:** Configure Module Federation shared scope:

```typescript
// module-federation.config.ts (both shell and remote)
shared: {
  '@angular/core': { singleton: true, strictVersion: true, requiredVersion: '21.0.0' },
  '@angular/common': { singleton: true, strictVersion: true, requiredVersion: '21.0.0' },
  '@angular/router': { singleton: true, strictVersion: true, requiredVersion: '21.0.0' },
},
```

### 4. `runInInjectionContext` with a Destroyed Injector

**Wrong:**

```typescript
const injector = createEnvironmentInjector([...], parent);
injector.destroy();
runInInjectionContext(injector, () => inject(SomeService)); // throws
```

Calling `runInInjectionContext` on a destroyed injector throws a runtime error.

**Fix:** Check `injector.destroyed` before use, or restructure code so the injector's lifetime outlives its consumers.

## Advanced Patterns

### Lazy Feature Injectors with Automatic Cleanup

Create a factory that produces feature-scoped injectors tied to route activation:

```typescript
// libs/shared/util-feature-scope/src/lib/provide-feature-scope.ts
import {
  EnvironmentInjector,
  Provider,
  createEnvironmentInjector,
  inject,
  DestroyRef,
  EnvironmentProviders,
} from '@angular/core';

export function provideFeatureScope(
  providers: (Provider | EnvironmentProviders)[],
  debugName: string,
): Provider {
  return {
    provide: EnvironmentInjector,
    useFactory: () => {
      const parent = inject(EnvironmentInjector);
      const destroyRef = inject(DestroyRef);
      const scoped = createEnvironmentInjector(providers, parent, debugName);
      destroyRef.onDestroy(() => scoped.destroy());
      return scoped;
    },
  };
}
```

```typescript
// Usage in route config
export const ANALYTICS_ROUTES: Routes = [
  {
    path: ':botId/analytics',
    providers: [
      provideFeatureScope(
        [AnalyticsStateService, AnalyticsTracker],
        'AnalyticsFeature',
      ),
    ],
    loadComponent: () =>
      import('./analytics-shell.component').then(m => m.AnalyticsShellComponent),
  },
];
```

This pattern automatically destroys the scoped injector when the route deactivates, preventing memory leaks without manual cleanup. The scoped `EnvironmentInjector` overrides the default one for that route subtree, so any component under the route that calls `inject(EnvironmentInjector)` receives the scoped instance.

### Multi-Injector Component Rendering for Widget Marketplace

For a widget marketplace where each widget runs with its own provider set (different API keys, different configs) but shares platform services:

```typescript
// libs/shared/util-widget-runtime/src/lib/widget-runtime.service.ts
import {
  Injectable,
  EnvironmentInjector,
  ViewContainerRef,
  Type,
  inject,
  createEnvironmentInjector,
  createComponent,
  Provider,
} from '@angular/core';

interface WidgetManifest {
  readonly component: Type<unknown>;
  readonly providers: Provider[];
  readonly name: string;
}

@Injectable({ providedIn: 'root' })
export class WidgetRuntimeService {
  private readonly rootInjector = inject(EnvironmentInjector);
  private readonly activeInjectors = new Map<string, EnvironmentInjector>();

  mount(manifest: WidgetManifest, container: ViewContainerRef): void {
    const widgetInjector = createEnvironmentInjector(
      manifest.providers,
      this.rootInjector,
      `Widget:${manifest.name}`,
    );
    this.activeInjectors.set(manifest.name, widgetInjector);

    createComponent(manifest.component, {
      environmentInjector: widgetInjector,
      elementInjector: container.injector,
    });
  }

  unmount(name: string): void {
    const injector = this.activeInjectors.get(name);
    if (injector && !injector.destroyed) {
      injector.destroy();
      this.activeInjectors.delete(name);
    }
  }

  unmountAll(): void {
    this.activeInjectors.forEach(inj => inj.destroy());
    this.activeInjectors.clear();
  }
}
```

Each widget gets its own `EnvironmentInjector` with widget-specific providers (API keys, config), but inherits platform services (HttpClient, brand, auth) from the root.

## Testing

### Testing with `createEnvironmentInjector`

```typescript
// libs/analytics/util-analytics-scope/src/lib/analytics-scope.service.spec.ts
import { TestBed } from '@angular/core/testing';
import {
  EnvironmentInjector,
  provideZonelessChangeDetection,
  runInInjectionContext,
  inject,
} from '@angular/core';
import { AnalyticsScopeService } from './analytics-scope.service';
import { AnalyticsTracker } from '@mfe/shared/data-access-analytics';

describe('AnalyticsScopeService', () => {
  let service: AnalyticsScopeService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        AnalyticsScopeService,
      ],
    });
    service = TestBed.inject(AnalyticsScopeService);
  });

  it('should create a scoped injector with AnalyticsTracker', () => {
    const scopedInjector = service.createScope('bot-123');
    expect(scopedInjector).toBeTruthy();
    expect(scopedInjector.destroyed).toBe(false);

    const tracker = runInInjectionContext(scopedInjector, () =>
      inject(AnalyticsTracker),
    );
    expect(tracker).toBeInstanceOf(AnalyticsTracker);
  });

  it('should destroy the previous scope when creating a new one', () => {
    const first = service.createScope('bot-1');
    const second = service.createScope('bot-2');

    expect(first.destroyed).toBe(true);
    expect(second.destroyed).toBe(false);
  });

  it('should destroy scope on explicit call', () => {
    const injector = service.createScope('bot-1');
    service.destroyScope();
    expect(injector.destroyed).toBe(true);
  });

  it('should resolve parent tokens through the scoped injector', () => {
    const scopedInjector = service.createScope('bot-1');

    // Parent EnvironmentInjector (TestBed's) provides standard services
    const parentEnvInjector = runInInjectionContext(scopedInjector, () =>
      inject(EnvironmentInjector),
    );
    expect(parentEnvInjector).toBeTruthy();
  });
});
```

`TestBed` creates its own root `EnvironmentInjector`. Scoped injectors created during tests inherit from it, so resolution works the same as in production.

## Related Topics

- [35. inject(), DestroyRef, takeUntilDestroyed(), runInInjectionContext()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — `runInInjectionContext` takes an `EnvironmentInjector` as its first argument
- [37. provideRouter(), provideHttpClient()](guides/02-angular-21-core/) — these provider functions configure the root `EnvironmentInjector` during bootstrap
- [24. Standalone components](guides/02-angular-21-core/024-standalone-components.md) — standalone components are the primary consumers of `EnvironmentInjector`-provided tokens
