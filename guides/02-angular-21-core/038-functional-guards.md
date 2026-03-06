# 38. Functional Guards: `CanActivateFn`, `CanMatchFn`, `CanDeactivateFn`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

Functional guards are plain functions that control route access — no classes, no interfaces, no boilerplate. Angular 21 provides `CanActivateFn`, `CanActivateChildFn`, `CanMatchFn`, and `CanDeactivateFn` as the only guard patterns. The class-based `CanActivate`, `CanDeactivate`, and `CanLoad` interfaces are removed. In an MFE platform, functional guards enforce authentication, tenant-level permissions, and feature flags at the route level, and because they run in an injection context, they can call `inject()` directly.

## Core Concepts

### Guard Types

Angular's router evaluates guards at specific phases of navigation. Each guard type has a distinct signature and purpose:

**`CanActivateFn`** — determines whether a route can be activated. Runs after URL matching and before the component renders. The most commonly used guard for authentication and authorization.

```typescript
type CanActivateFn = (
  route: ActivatedRouteSnapshot,
  state: RouterStateSnapshot,
) => MaybeAsync<GuardResult>;
```

**`CanActivateChildFn`** — determines whether child routes of a parent can be activated. Runs once for the parent, protecting the entire child subtree.

```typescript
type CanActivateChildFn = (
  childRoute: ActivatedRouteSnapshot,
  state: RouterStateSnapshot,
) => MaybeAsync<GuardResult>;
```

**`CanMatchFn`** — determines whether a route configuration should even be considered during URL matching. If the guard returns `false`, the router skips this route and tries the next matching route in the configuration. This is fundamentally different from `CanActivateFn`, which blocks navigation entirely.

```typescript
type CanMatchFn = (
  route: Route,
  segments: UrlSegment[],
) => MaybeAsync<GuardResult>;
```

**`CanDeactivateFn<T>`** — determines whether the user can leave the current route. The first parameter is the component instance being deactivated, which allows the guard to check component state (e.g., unsaved form data).

```typescript
type CanDeactivateFn<T> = (
  component: T,
  currentRoute: ActivatedRouteSnapshot,
  currentState: RouterStateSnapshot,
  nextState: RouterStateSnapshot,
) => MaybeAsync<GuardResult>;
```

### `GuardResult`

All guards return `GuardResult`, which is `boolean | UrlTree | RedirectCommand`:

- **`true`** — allow navigation to proceed.
- **`false`** — block navigation (for `CanMatchFn`, skip this route and try the next one).
- **`UrlTree`** — cancel current navigation and redirect to a different route.
- **`RedirectCommand`** — a newer API for redirects with more control.

Guards can also return `Observable<GuardResult>` or `Promise<GuardResult>`. The router subscribes, takes the first emitted value, and unsubscribes.

### Why `CanLoad` Was Removed

`CanLoad` was deprecated in Angular 15.1 and removed in Angular 16+. The problems:

1. **Single execution** — `CanLoad` ran once to decide whether to download a lazy chunk. Once the chunk loaded, the guard never ran again, even on subsequent navigations.
2. **Forced duplication** — developers had to use both `canLoad` and `canActivate` on the same route to guard both the initial load and subsequent visits.
3. **Architectural confusion** — lazy loading is a performance optimisation, not a security mechanism. Tying guard logic to chunk loading conflated two concerns.

`CanMatchFn` replaces `CanLoad` and runs on every navigation, not just the first. It determines whether the route matches — if it does not, the router tries other routes. If it does, the route proceeds through `canActivate` as normal.

### Injection Context

Functional guards execute inside an injection context. This means `inject()` works directly in the guard body — no constructor, no class fields:

```typescript
export const authGuard: CanActivateFn = () => {
  const authService = inject(AuthService);
  const router = inject(Router);
  // ...
};
```

### Multiple Guards

A route can have multiple guards in its `canActivate`, `canMatch`, or `canDeactivate` arrays. Guards execute in order. If any guard returns `false` or a `UrlTree`, the remaining guards are skipped. For `canMatch`, returning `false` does not block — it simply tells the router to try the next route configuration.

### Security Note

Client-side guards are UX conveniences, not security mechanisms. They prevent accidental navigation and provide user feedback. **All authorization must be enforced server-side.** A guard that hides an admin route does not prevent a determined user from hitting the API directly.

## Implementation

### Authentication Guard

A guard that checks for a valid auth session and redirects to login if absent.

```typescript
// libs/shared/util-auth-guard/src/lib/auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AUTH_SERVICE } from '@mfe/shared/types';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AUTH_SERVICE);
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};
```

### Permission Guard Factory

A higher-order function that returns a guard checking for a specific permission. This pattern is common in multi-tenant MFE platforms where different bots have different feature sets.

```typescript
// libs/shared/util-permission-guard/src/lib/permission.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { PERMISSION_SERVICE } from '@mfe/shared/types';

export function requirePermission(permission: string): CanActivateFn {
  return (route, state) => {
    const permissions = inject(PERMISSION_SERVICE);
    const router = inject(Router);

    if (permissions.matrix().includes(permission)) {
      return true;
    }

    return router.createUrlTree([route.params['botId'], 'unauthorized']);
  };
}
```

```typescript
// Usage in route config
{
  path: ':botId/analytics',
  canActivate: [authGuard, requirePermission('analytics:read')],
  loadComponent: () => import('./analytics.component').then(m => m.AnalyticsComponent),
}
```

### `CanMatchFn` for Feature Flags

Use `canMatch` to conditionally expose routes based on feature flags. When the flag is off, the router skips this route and falls through to the next match (typically a "feature unavailable" page or a different version of the feature).

```typescript
// libs/shared/util-feature-guard/src/lib/feature-flag.guard.ts
import { inject } from '@angular/core';
import { CanMatchFn } from '@angular/router';
import { FEATURE_FLAG_SERVICE } from '@mfe/shared/types';

export function requireFeature(featureName: string): CanMatchFn {
  return () => {
    const featureFlags = inject(FEATURE_FLAG_SERVICE);
    return featureFlags.isEnabled(featureName);
  };
}
```

```typescript
// apps/shell/src/app/shell.routes.ts
import { Routes } from '@angular/router';
import { requireFeature } from '@mfe/shared/util-feature-guard';

export const SHELL_ROUTES: Routes = [
  {
    path: ':botId/analytics',
    canMatch: [requireFeature('analytics-v2')],
    loadComponent: () => import('./analytics-v2.component').then(m => m.AnalyticsV2Component),
  },
  {
    path: ':botId/analytics',
    // Fallback — no canMatch guard, always matches if v2 doesn't
    loadComponent: () => import('./analytics-v1.component').then(m => m.AnalyticsV1Component),
  },
];
```

If `analytics-v2` is enabled, the first route matches. If not, the router skips it and matches the second route (v1). This enables A/B testing and progressive rollouts without conditional logic in templates.

### `CanDeactivateFn` for Unsaved Changes

A guard that prevents leaving a route when a form has unsaved changes.

```typescript
// libs/shared/util-deactivate-guard/src/lib/unsaved-changes.guard.ts
import { CanDeactivateFn } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

export const unsavedChangesGuard: CanDeactivateFn<HasUnsavedChanges> = (
  component,
  currentRoute,
  currentState,
  nextState,
) => {
  if (component.hasUnsavedChanges()) {
    return confirm('You have unsaved changes. Leave this page?');
  }
  return true;
};
```

```typescript
// apps/bot-settings-remote/src/app/bot-config.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';
import { HasUnsavedChanges } from '@mfe/shared/util-deactivate-guard';

@Component({
  selector: 'mfe-bot-config',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <form (input)="dirty.set(true)">
      <!-- form fields -->
      <button type="submit" (click)="save()">Save</button>
    </form>
  `,
})
export class BotConfigComponent implements HasUnsavedChanges {
  readonly dirty = signal(false);

  hasUnsavedChanges(): boolean {
    return this.dirty();
  }

  save(): void {
    // persist changes
    this.dirty.set(false);
  }
}
```

```typescript
// Route config
{
  path: ':botId/settings',
  canDeactivate: [unsavedChangesGuard],
  loadComponent: () => import('./bot-config.component').then(m => m.BotConfigComponent),
}
```

## NX Monorepo Integration

Guards belong in shared utility libraries, one per concern:

```
libs/
  shared/
    util-auth-guard/
      src/lib/
        auth.guard.ts
    util-permission-guard/
      src/lib/
        permission.guard.ts
    util-feature-guard/
      src/lib/
        feature-flag.guard.ts
    util-deactivate-guard/
      src/lib/
        unsaved-changes.guard.ts
    types/
      src/lib/
        auth.token.ts              ← InjectionToken<AuthServiceContract>
        permission.token.ts        ← InjectionToken<PermissionServiceContract>
        feature-flag.token.ts      ← InjectionToken<FeatureFlagServiceContract>
```

Generate:

```bash
nx g @nx/angular:library shared-util-auth-guard \
  --directory=libs/shared/util-auth-guard \
  --prefix=mfe \
  --standalone \
  --skipModule

nx g @nx/angular:library shared-util-permission-guard \
  --directory=libs/shared/util-permission-guard \
  --prefix=mfe \
  --standalone \
  --skipModule
```

Guards depend on `InjectionToken` contracts from `libs/shared/types/`, not on concrete service implementations. This ensures remotes can reference guards without pulling in the shell's service code. Module boundary rules enforce this:

```json
{
  "sourceTag": "type:util",
  "onlyDependOnLibsWithTags": ["type:types", "type:util"]
}
```

## Multi-Brand Considerations

Guards themselves are brand-agnostic — they check permissions and feature flags that are resolved per-tenant, not per-brand. However, the **redirect targets** may differ by brand:

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AUTH_SERVICE);
  const brand = inject(BRAND_SERVICE).activeBrand();
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }

  // Each brand has its own login URL
  const loginPaths: Record<string, string> = {
    widebot: '/login',
    hulul: '/hulul-login',
    aql: '/aql-login',
  };

  return router.createUrlTree([loginPaths[brand.key]], {
    queryParams: { returnUrl: state.url },
  });
};
```

| Brand | Login Path | Primary Color |
|-------|-----------|---------------|
| WideBot | `/login` | `#ff5200` |
| Hulul | `/hulul-login` | `#3434ff` |
| AQL | `/aql-login` | `#9900ff` |

Feature flags may also vary by brand — a feature enabled for WideBot might be disabled for AQL. The `CanMatchFn` guard reads the feature flag service, which accounts for the active brand internally.

## Common Pitfalls

### 1. Using `CanActivateFn` When `CanMatchFn` Is Appropriate

**Wrong:**

```typescript
// Two routes for same path, using canActivate to select
{
  path: ':botId/dashboard',
  canActivate: [requireFeature('dashboard-v2')],
  loadComponent: () => import('./v2.component'),
},
{
  path: ':botId/dashboard',
  loadComponent: () => import('./v1.component'),
}
```

`canActivate` blocks navigation if the guard returns `false`. The second route is never tried — the user sees a blank page or gets redirected.

**Fix:** Use `canMatch` — returning `false` tells the router to skip this route and try the next one:

```typescript
{
  path: ':botId/dashboard',
  canMatch: [requireFeature('dashboard-v2')],
  loadComponent: () => import('./v2.component'),
},
{
  path: ':botId/dashboard',
  loadComponent: () => import('./v1.component'),
}
```

### 2. Returning `false` Instead of a `UrlTree` in `CanActivateFn`

**Wrong:**

```typescript
export const authGuard: CanActivateFn = () => {
  return inject(AUTH_SERVICE).isAuthenticated(); // false = blank page, no redirect
};
```

Returning `false` cancels navigation silently. The user stays on the current page with no feedback.

**Fix:** Return a `UrlTree` to redirect to login:

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AUTH_SERVICE);
  if (auth.isAuthenticated()) return true;
  return inject(Router).createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};
```

### 3. Calling `inject()` Inside an Async Callback Within a Guard

**Wrong:**

```typescript
export const asyncGuard: CanActivateFn = async () => {
  const response = await fetch('/api/check');
  const router = inject(Router); // NG0203 — injection context is gone after await
  return response.ok ? true : router.createUrlTree(['/error']);
};
```

After `await`, the injection context has closed. `inject()` throws `NG0203`.

**Fix:** Capture all dependencies before any `await`:

```typescript
export const asyncGuard: CanActivateFn = async () => {
  const router = inject(Router);
  const response = await fetch('/api/check');
  return response.ok ? true : router.createUrlTree(['/error']);
};
```

### 4. Forgetting That `CanMatchFn` Runs on Every Navigation

`CanMatchFn` is called every time the router evaluates routes, including during `router.navigate()`, back/forward, and redirects. If the guard makes an HTTP call, it fires on every navigation — a performance problem.

**Fix:** Cache the result in a signal or service:

```typescript
export function requireFeature(name: string): CanMatchFn {
  return () => {
    const flags = inject(FEATURE_FLAG_SERVICE);
    return flags.isEnabled(name); // reads from a cached signal, no HTTP call
  };
}
```

### 5. Not Sharing Guard Libraries Across Remotes in Module Federation

If each remote bundles its own copy of the guard library, the `inject()` calls inside the guard may resolve from a different injector tree (if `@angular/core` is not shared as a singleton). The guard appears to work in isolation but fails when loaded as a remote.

**Fix:** Ensure `@angular/core` and `@angular/router` are shared singletons, and place guard libraries in `libs/shared/` so they are shared through Module Federation's shared scope.

## Advanced Patterns

### Composable Guard Pipeline

Build complex guard logic by composing simple guards into a pipeline:

```typescript
// libs/shared/util-guard-compose/src/lib/compose-guards.ts
import { inject } from '@angular/core';
import { CanActivateFn, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';

export function composeGuards(...guards: CanActivateFn[]): CanActivateFn {
  return async (route: ActivatedRouteSnapshot, state: RouterStateSnapshot) => {
    for (const guard of guards) {
      const result = await guard(route, state);
      if (result !== true) {
        return result;
      }
    }
    return true;
  };
}
```

```typescript
// Usage
const fullGuard = composeGuards(
  authGuard,
  requirePermission('analytics:read'),
  requireFeatureActive('analytics'),
);

{
  path: ':botId/analytics',
  canActivate: [fullGuard],
  loadComponent: () => import('./analytics.component'),
}
```

This is useful when the same combination of guards is applied to many routes — define it once, reference it everywhere.

### Tenant-Aware Guard with Bot Validation

A guard that validates the `botId` parameter belongs to the authenticated user's tenant:

```typescript
// libs/shared/util-tenant-guard/src/lib/tenant.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AUTH_SERVICE, TENANT_SERVICE } from '@mfe/shared/types';

export const tenantGuard: CanActivateFn = async (route) => {
  const auth = inject(AUTH_SERVICE);
  const tenant = inject(TENANT_SERVICE);
  const router = inject(Router);

  const botId = route.params['botId'];
  if (!botId) {
    return router.createUrlTree(['/']);
  }

  const userTenants = auth.tenants();
  const botTenant = await tenant.resolveBotTenant(botId);

  if (userTenants.includes(botTenant)) {
    tenant.setActiveBotId(botId);
    return true;
  }

  return router.createUrlTree(['/unauthorized']);
};
```

This guard runs after `authGuard` and ensures the user has access to the specific bot in the URL. It also sets the active bot context for downstream services.

## Testing

### Testing Functional Guards with `TestBed.runInInjectionContext`

```typescript
// libs/shared/util-auth-guard/src/lib/auth.guard.spec.ts
import { TestBed } from '@angular/core/testing';
import { Router, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { provideRouter } from '@angular/router';
import { authGuard } from './auth.guard';
import { AUTH_SERVICE } from '@mfe/shared/types';

describe('authGuard', () => {
  const mockAuth = {
    isAuthenticated: vi.fn(),
  };

  const mockRoute = {} as ActivatedRouteSnapshot;
  const mockState = { url: '/bot-123/inbox' } as RouterStateSnapshot;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([]),
        { provide: AUTH_SERVICE, useValue: mockAuth },
      ],
    });
  });

  it('should allow navigation when authenticated', () => {
    mockAuth.isAuthenticated.mockReturnValue(true);

    const result = TestBed.runInInjectionContext(() =>
      authGuard(mockRoute, mockState),
    );

    expect(result).toBe(true);
  });

  it('should redirect to login when not authenticated', () => {
    mockAuth.isAuthenticated.mockReturnValue(false);

    const result = TestBed.runInInjectionContext(() =>
      authGuard(mockRoute, mockState),
    );

    const router = TestBed.inject(Router);
    const expectedTree = router.createUrlTree(['/login'], {
      queryParams: { returnUrl: '/bot-123/inbox' },
    });

    expect(result).toEqual(expectedTree);
  });
});
```

### Testing `CanMatchFn` Guards

```typescript
// libs/shared/util-feature-guard/src/lib/feature-flag.guard.spec.ts
import { TestBed } from '@angular/core/testing';
import { Route, UrlSegment } from '@angular/router';
import { provideZonelessChangeDetection } from '@angular/core';
import { requireFeature } from './feature-flag.guard';
import { FEATURE_FLAG_SERVICE } from '@mfe/shared/types';

describe('requireFeature', () => {
  const mockFlags = {
    isEnabled: vi.fn(),
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        { provide: FEATURE_FLAG_SERVICE, useValue: mockFlags },
      ],
    });
  });

  it('should match when feature is enabled', () => {
    mockFlags.isEnabled.mockReturnValue(true);
    const guard = requireFeature('analytics-v2');

    const result = TestBed.runInInjectionContext(() =>
      guard({} as Route, [] as UrlSegment[]),
    );

    expect(result).toBe(true);
  });

  it('should skip route when feature is disabled', () => {
    mockFlags.isEnabled.mockReturnValue(false);
    const guard = requireFeature('analytics-v2');

    const result = TestBed.runInInjectionContext(() =>
      guard({} as Route, [] as UrlSegment[]),
    );

    expect(result).toBe(false);
  });
});
```

`TestBed.runInInjectionContext()` provides the injection context that guards need. Mock the service tokens, call the guard function, and assert on the return value.

## Related Topics

- [37. provideRouter(), provideHttpClient()](guides/02-angular-21-core/037-providerouter-providehttpclient.md) — guards are registered in the route config passed to `provideRouter()`
- [35. inject(), DestroyRef, takeUntilDestroyed()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — guards execute in an injection context where `inject()` is available
- [39. Functional resolvers: ResolveFn<T>](guides/02-angular-21-core/) — resolvers follow the same functional pattern as guards
- [40. Functional interceptors: HttpInterceptorFn](guides/02-angular-21-core/) — interceptors share the functional inject-based pattern
