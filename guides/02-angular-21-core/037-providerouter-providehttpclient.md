# 37. `provideRouter()`, `provideHttpClient()` — Functional Bootstrap (No NgModule)

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`provideRouter()` and `provideHttpClient()` are the functional provider functions that configure Angular's router and HTTP client without `NgModule`. They are passed to `bootstrapApplication()` via the `ApplicationConfig.providers` array, replacing `RouterModule.forRoot()` and `HttpClientModule`. In an MFE platform, the shell configures these once at bootstrap and remotes inherit them through the shared `EnvironmentInjector`, making the functional approach cleaner and more explicit than the module-based alternative.

## Core Concepts

### Functional Bootstrap

Angular 21 applications bootstrap with `bootstrapApplication()`, which takes a root component and an `ApplicationConfig` object. The `providers` array in `ApplicationConfig` replaces the `imports` array of `AppModule`. Every framework capability — routing, HTTP, animations, change detection — is added through `provide*` functions that return `EnvironmentProviders`.

```typescript
bootstrapApplication(AppComponent, {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes),
    provideHttpClient(),
  ],
});
```

This is the **only** way to configure an Angular 21 application. `RouterModule.forRoot()` and `HttpClientModule` still exist for backward compatibility but are effectively deprecated — they internally delegate to the same provider functions.

### `provideRouter()`

`provideRouter()` registers the `Router`, `ActivatedRoute`, route guards, resolvers, and all navigation infrastructure. It takes two arguments:

1. **`routes: Routes`** — the route configuration array.
2. **`...features: RouterFeatures[]`** — optional feature functions that enable or configure specific router behaviours.

It returns `EnvironmentProviders`, meaning it can only be used in environment-level provider arrays (bootstrap config, route-level `providers`), not in component `providers`.

#### Router Features

Each feature function toggles a specific router capability:

| Feature | Purpose |
|---------|---------|
| `withComponentInputBinding()` | Binds route params, query params, data, and resolved values to component `input()` signals automatically |
| `withPreloading(strategy)` | Configures preloading (e.g., `PreloadAllModules`) |
| `withHashLocation()` | Uses hash-based URLs (`#/path`) instead of HTML5 `pushState` |
| `withInMemoryScrolling(options)` | Restores scroll position on back navigation |
| `withNavigationErrorHandler(fn)` | Global handler for navigation errors |
| `withViewTransitions(options)` | Enables the View Transitions API for route animations |
| `withRouterConfig(options)` | Sets `paramsInheritanceStrategy`, `onSameUrlNavigation`, `urlUpdateStrategy` |
| `withDebugTracing()` | Logs all router events to console (dev only) |
| `withDisabledInitialNavigation()` | Prevents navigation until manually triggered |
| `withEnabledBlockingInitialNavigation()` | Blocks rendering until the first navigation completes |

### `provideHttpClient()`

`provideHttpClient()` registers `HttpClient` and its supporting infrastructure. It accepts optional feature functions:

| Feature | Purpose |
|---------|---------|
| `withFetch()` | Switches from `XMLHttpRequest` to the Fetch API. Recommended for SSR. |
| `withInterceptors([fn1, fn2])` | Registers functional `HttpInterceptorFn` interceptors in order |
| `withInterceptorsFromDi()` | Registers class-based interceptors from DI (legacy bridge) |
| `withJsonpSupport()` | Enables JSONP requests |
| `withNoXsrfProtection()` | Disables the default XSRF/CSRF token handling |
| `withXsrfConfiguration({ cookieName, headerName })` | Customises XSRF cookie and header names |
| `withRequestsMadeViaParent()` | Routes requests through the parent injector's interceptor chain |

By default, `provideHttpClient()` enables XSRF protection. In Angular 21, `HttpClient` is provided by default in new projects, but explicitly calling `provideHttpClient()` with features is still necessary when you need interceptors, fetch mode, or XSRF configuration.

### Provider Composition

Both functions return `EnvironmentProviders`, which compose cleanly:

```typescript
export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(routes, withComponentInputBinding(), withViewTransitions()),
    provideHttpClient(withFetch(), withInterceptors([authInterceptor, loggingInterceptor])),
  ],
};
```

The order within `providers` does not matter — Angular processes all providers before the first component renders.

### Route-Level Providers

Lazy-loaded routes can add their own providers. These create a child `EnvironmentInjector` scoped to that route subtree:

```typescript
{
  path: ':botId/analytics',
  providers: [
    provideHttpClient(withRequestsMadeViaParent(), withInterceptors([analyticsInterceptor])),
    AnalyticsStateService,
  ],
  loadComponent: () => import('./analytics-shell.component').then(m => m.AnalyticsShellComponent),
}
```

`withRequestsMadeViaParent()` ensures the route-level interceptors run **in addition to** the root interceptors, not instead of them.

## Implementation

### Shell Bootstrap Configuration

The complete shell application config for an MFE platform.

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import {
  provideRouter,
  withComponentInputBinding,
  withInMemoryScrolling,
  withNavigationErrorHandler,
  withViewTransitions,
} from '@angular/router';
import {
  provideHttpClient,
  withFetch,
  withInterceptors,
} from '@angular/common/http';
import { SHELL_ROUTES } from './shell.routes';
import { authInterceptor } from '@mfe/shared/util-auth-interceptor';
import { tenantInterceptor } from '@mfe/shared/util-tenant-interceptor';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { BrandService } from '@mfe/shell/util-brand';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(
      SHELL_ROUTES,
      withComponentInputBinding(),
      withInMemoryScrolling({
        scrollPositionRestoration: 'top',
        anchorScrolling: 'enabled',
      }),
      withNavigationErrorHandler((error) => {
        console.error('[Shell] Navigation error:', error);
      }),
      withViewTransitions({ skipInitialTransition: true }),
    ),
    provideHttpClient(
      withFetch(),
      withInterceptors([authInterceptor, tenantInterceptor]),
    ),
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

### Shell Route Configuration with Remote Loading

```typescript
// apps/shell/src/app/shell.routes.ts
import { Routes } from '@angular/router';
import { loadRemoteModule } from '@angular-architects/module-federation';
import { authGuard } from '@mfe/shared/util-auth-guard';

export const SHELL_ROUTES: Routes = [
  {
    path: ':botId',
    canActivate: [authGuard],
    children: [
      {
        path: 'inbox',
        loadComponent: () =>
          loadRemoteModule({
            type: 'module',
            remoteEntry: '/remotes/inbox/remoteEntry.js',
            exposedModule: './Component',
          }).then(m => m.InboxRemoteComponent),
      },
      {
        path: 'analytics',
        loadComponent: () =>
          loadRemoteModule({
            type: 'module',
            remoteEntry: '/remotes/analytics/remoteEntry.js',
            exposedModule: './Component',
          }).then(m => m.AnalyticsRemoteComponent),
      },
      {
        path: 'settings',
        loadComponent: () =>
          loadRemoteModule({
            type: 'module',
            remoteEntry: '/remotes/settings/remoteEntry.js',
            exposedModule: './Component',
          }).then(m => m.SettingsRemoteComponent),
      },
    ],
  },
  { path: '', redirectTo: 'default-bot/inbox', pathMatch: 'full' },
];
```

### Remote Application Config

Remotes can bootstrap independently for local development with their own `provideRouter` and `provideHttpClient`.

```typescript
// apps/inbox-remote/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { INBOX_ROUTES } from './inbox.routes';
import { authInterceptor } from '@mfe/shared/util-auth-interceptor';
import { tenantInterceptor } from '@mfe/shared/util-tenant-interceptor';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { MockBrandService } from './mock-brand.service';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(INBOX_ROUTES, withComponentInputBinding()),
    provideHttpClient(withFetch(), withInterceptors([authInterceptor, tenantInterceptor])),
    { provide: BRAND_SERVICE, useClass: MockBrandService },
  ],
};
```

When loaded as a remote within the shell, the remote does **not** call `bootstrapApplication` — the shell's `provideRouter` and `provideHttpClient` are inherited through the shared `EnvironmentInjector`. The remote's `app.config.ts` is only used during standalone development.

### Using `withComponentInputBinding` with Signal Inputs

Route params, query params, data, and resolved values are automatically bound to matching `input()` signals:

```typescript
// apps/inbox-remote/src/app/conversation-detail.component.ts
import { Component, ChangeDetectionStrategy, input, inject } from '@angular/core';
import { ConversationService } from '@mfe/shared/data-access-conversations';

@Component({
  selector: 'mfe-conversation-detail',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @let conv = conversationService.getById(conversationId());
    @if (conv) {
      <h2>{{ conv.contact.name }}</h2>
      <p>Bot: {{ botId() }}</p>
    }
  `,
})
export class ConversationDetailComponent {
  readonly botId = input.required<string>();
  readonly conversationId = input.required<string>();

  readonly conversationService = inject(ConversationService);
}
```

With route `path: ':botId/inbox/:conversationId'` and `withComponentInputBinding()` enabled, `botId` and `conversationId` inputs are automatically populated from the URL — no `ActivatedRoute` subscription needed.

## NX Monorepo Integration

The bootstrap config lives in each application's `src/app/app.config.ts`. Shared interceptors and guards live in utility libraries:

```
apps/
  shell/
    src/app/
      app.config.ts              ← provideRouter + provideHttpClient
      shell.routes.ts            ← root route config with remote loading
  inbox-remote/
    src/app/
      app.config.ts              ← standalone dev config
      inbox.routes.ts

libs/
  shared/
    util-auth-interceptor/
      src/lib/
        auth.interceptor.ts       ← HttpInterceptorFn
    util-tenant-interceptor/
      src/lib/
        tenant.interceptor.ts     ← HttpInterceptorFn
    util-auth-guard/
      src/lib/
        auth.guard.ts             ← CanActivateFn
```

Generate interceptor libraries:

```bash
nx g @nx/angular:library shared-util-auth-interceptor \
  --directory=libs/shared/util-auth-interceptor \
  --prefix=mfe \
  --standalone \
  --skipModule

nx g @nx/angular:library shared-util-tenant-interceptor \
  --directory=libs/shared/util-tenant-interceptor \
  --prefix=mfe \
  --standalone \
  --skipModule
```

The shell's `project.json` does not need special configuration for `provideRouter` or `provideHttpClient` — they are standard Angular provider calls. The relevant NX config is in the Module Federation `module-federation.config.ts` which must share `@angular/router` and `@angular/common` as singletons.

## Multi-Brand Considerations

The shell's `provideRouter` configuration applies uniformly across all brands. Brand-specific behaviour at the route level is handled through the brand signal, not through separate route trees:

```typescript
// libs/shared/util-auth-interceptor/src/lib/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { BRAND_SERVICE } from '@mfe/shared/types';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const brand = inject(BRAND_SERVICE).activeBrand();

  const apiBase = brand.key === 'widebot'
    ? 'https://api.widebot.io'
    : brand.key === 'hulul'
      ? 'https://api.hulul.io'
      : 'https://api.aql.io';

  if (req.url.startsWith('/api/')) {
    const brandedReq = req.clone({
      url: `${apiBase}${req.url}`,
      setHeaders: {
        'X-Brand': brand.key,
      },
    });
    return next(brandedReq);
  }

  return next(req);
};
```

| Brand | API Base | Header `X-Brand` |
|-------|----------|-------------------|
| WideBot | `https://api.widebot.io` | `widebot` |
| Hulul | `https://api.hulul.io` | `hulul` |
| AQL | `https://api.aql.io` | `aql` |

The tenant interceptor adds the `botId` from the URL:

```typescript
// libs/shared/util-tenant-interceptor/src/lib/tenant.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { TENANT_SERVICE } from '@mfe/shared/types';

export const tenantInterceptor: HttpInterceptorFn = (req, next) => {
  const botId = inject(TENANT_SERVICE).activeBotId();

  if (botId && req.url.startsWith('/api/')) {
    return next(req.clone({
      setHeaders: { 'X-Bot-Id': botId },
    }));
  }

  return next(req);
};
```

## Common Pitfalls

### 1. Calling `provideRouter()` in Both Shell and Remote

**Wrong:**

```typescript
// Remote's component-level providers
@Component({
  providers: [provideRouter(REMOTE_ROUTES)], // Creates a second Router instance!
})
export class RemoteShellComponent {}
```

`provideRouter` returns `EnvironmentProviders` and should only be called at the bootstrap level or in a route's `providers` array. Calling it in a component's `providers` creates a parallel `Router` instance that fights with the shell's router.

**Fix:** Remotes expose a routed component, not a second router. The shell's `provideRouter` handles all navigation. For remote-internal routes, use child routes within the shell's route config.

### 2. Missing `withRequestsMadeViaParent()` in Route-Level `provideHttpClient`

**Wrong:**

```typescript
{
  path: 'analytics',
  providers: [
    provideHttpClient(withInterceptors([analyticsInterceptor])),
  ],
  loadComponent: () => import('./analytics.component'),
}
```

This replaces the root interceptor chain entirely. The `authInterceptor` and `tenantInterceptor` from the shell are bypassed — API calls from the analytics route go out unauthenticated.

**Fix:** Add `withRequestsMadeViaParent()`:

```typescript
providers: [
  provideHttpClient(
    withRequestsMadeViaParent(),
    withInterceptors([analyticsInterceptor]),
  ),
],
```

### 3. Using `HttpClientModule` Alongside `provideHttpClient`

**Wrong:**

```typescript
// app.config.ts
providers: [
  provideHttpClient(withFetch()),
]

// Some component
@Component({
  imports: [HttpClientModule], // DEPRECATED — re-provides HttpClient without withFetch
})
```

Importing `HttpClientModule` in a standalone component re-registers `HttpClient` without the `withFetch()` feature, creating inconsistent behaviour.

**Fix:** Remove all `HttpClientModule` imports. `provideHttpClient()` at the bootstrap level is sufficient.

### 4. Forgetting `withComponentInputBinding()` and Subscribing to `ActivatedRoute` Manually

**Wrong:**

```typescript
@Component({ /* ... */ })
export class DetailComponent implements OnInit {
  private readonly route = inject(ActivatedRoute);
  id = '';

  ngOnInit(): void {
    this.route.params.subscribe(p => this.id = p['id']);
  }
}
```

This is verbose and requires manual cleanup. With `withComponentInputBinding()`, the `id` input signal is populated automatically.

**Fix:**

```typescript
@Component({ /* ... */ })
export class DetailComponent {
  readonly id = input.required<string>();
}
```

### 5. Not Sharing `@angular/router` as a Singleton in Module Federation

If the shell and remote bundle separate copies of `@angular/router`, `provideRouter` creates two independent router instances. Navigation in the shell does not update the remote's `ActivatedRoute`.

**Fix:** Share `@angular/router` as a singleton in `module-federation.config.ts` for both shell and all remotes.

## Advanced Patterns

### Dynamic Route Registration at Runtime

In an MFE platform where remotes are discovered at runtime (e.g., from a manifest), routes can be added dynamically:

```typescript
// apps/shell/src/app/dynamic-route-loader.service.ts
import { Injectable, inject } from '@angular/core';
import { Router } from '@angular/router';
import { loadRemoteModule } from '@angular-architects/module-federation';

interface RemoteManifest {
  readonly name: string;
  readonly path: string;
  readonly remoteEntry: string;
  readonly exposedModule: string;
}

@Injectable({ providedIn: 'root' })
export class DynamicRouteLoaderService {
  private readonly router = inject(Router);

  loadRemotes(manifests: readonly RemoteManifest[]): void {
    const botRoute = this.router.config.find(r => r.path === ':botId');
    if (!botRoute?.children) return;

    for (const manifest of manifests) {
      const exists = botRoute.children.some(r => r.path === manifest.path);
      if (exists) continue;

      botRoute.children.push({
        path: manifest.path,
        loadComponent: () =>
          loadRemoteModule({
            type: 'module',
            remoteEntry: manifest.remoteEntry,
            exposedModule: manifest.exposedModule,
          }).then(m => m.default),
      });
    }

    this.router.resetConfig(this.router.config);
  }
}
```

```typescript
// apps/shell/src/app/shell.component.ts
import { Component, inject, OnInit } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { DynamicRouteLoaderService } from './dynamic-route-loader.service';

@Component({
  selector: 'mfe-shell',
  standalone: true,
  imports: [RouterOutlet],
  template: `<router-outlet />`,
})
export class ShellComponent implements OnInit {
  private readonly routeLoader = inject(DynamicRouteLoaderService);

  ngOnInit(): void {
    fetch('/api/remote-manifest.json')
      .then(r => r.json())
      .then(manifests => this.routeLoader.loadRemotes(manifests));
  }
}
```

This pattern separates the route configuration from the build — new remotes can be deployed and registered without rebuilding the shell. `router.resetConfig()` updates the router with the new routes at runtime.

### Interceptor Ordering and Conditional Interceptors

Interceptors execute in the order they are listed in `withInterceptors()`. Use this for a precise pipeline:

```typescript
provideHttpClient(
  withFetch(),
  withInterceptors([
    // 1. Auth — adds Bearer token
    authInterceptor,
    // 2. Tenant — adds X-Bot-Id
    tenantInterceptor,
    // 3. Retry — retries 5xx errors
    retryInterceptor,
    // 4. Logging — logs request/response (last so it sees final request)
    loggingInterceptor,
  ]),
),
```

For interceptors that should only run in certain environments, use conditional logic inside the interceptor function rather than conditional provider registration.

## Testing

### Testing with `provideRouter` and `provideHttpClient`

```typescript
// apps/shell/src/app/shell.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideHttpClientTesting, HttpTestingController } from '@angular/common/http/testing';
import { provideLocationMock } from '@angular/common/testing';
import { Router } from '@angular/router';
import { ShellComponent } from './shell.component';
import { BRAND_SERVICE } from '@mfe/shared/types';
import { signal } from '@angular/core';

describe('ShellComponent routing', () => {
  let fixture: ComponentFixture<ShellComponent>;
  let router: Router;
  let httpTesting: HttpTestingController;

  const mockBrand = {
    activeBrand: signal({
      key: 'widebot' as const,
      primaryColor: '#ff5200',
      radius: '0.625rem',
      baseTypeScale: '16px',
    }),
  };

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [ShellComponent],
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([
          {
            path: ':botId',
            children: [
              {
                path: 'inbox',
                loadComponent: () =>
                  import('./test-stub.component').then(m => m.StubComponent),
              },
            ],
          },
        ]),
        provideHttpClient(),
        provideHttpClientTesting(),
        provideLocationMock(),
        { provide: BRAND_SERVICE, useValue: mockBrand },
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(ShellComponent);
    router = TestBed.inject(Router);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  it('should navigate to inbox route', async () => {
    await router.navigate(['/bot-123', 'inbox']);
    fixture.detectChanges();
    expect(router.url).toBe('/bot-123/inbox');
  });

  afterEach(() => {
    httpTesting.verify();
  });
});
```

Use `provideHttpClientTesting()` to replace the real HTTP backend with `HttpTestingController`. Use `provideLocationMock()` to prevent actual URL changes during tests. Both work with the functional provider API — no modules needed.

## Related Topics

- [35. inject(), DestroyRef, takeUntilDestroyed()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — functional interceptors and guards use `inject()` to access services
- [36. EnvironmentInjector](guides/02-angular-21-core/036-environment-injector.md) — `provideRouter` and `provideHttpClient` return `EnvironmentProviders` that configure the root `EnvironmentInjector`
- [38. Functional guards: CanActivateFn, CanMatchFn](guides/02-angular-21-core/) — guards registered in the route config work with `provideRouter`
- [40. Functional interceptors: HttpInterceptorFn](guides/02-angular-21-core/) — interceptors registered via `withInterceptors` in `provideHttpClient`
