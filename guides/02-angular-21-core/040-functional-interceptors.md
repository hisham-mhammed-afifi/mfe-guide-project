# 40. Functional Interceptors: `HttpInterceptorFn` with `withInterceptors([fn])`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript, RxJS | **Last verified:** Angular 21 / NX 22

## Overview

`HttpInterceptorFn` is a function type that intercepts HTTP requests and responses flowing through `HttpClient`. Functional interceptors replace class-based `HttpInterceptor` and are registered via `withInterceptors([fn])` in `provideHttpClient()`. In an MFE platform, interceptors handle auth token injection, tenant headers, brand-specific API routing, error normalisation, and retry logic — all as composable functions shared across shell and remotes through the `EnvironmentInjector` chain.

## Core Concepts

### `HttpInterceptorFn` Signature

```typescript
type HttpInterceptorFn = (
  req: HttpRequest<unknown>,
  next: HttpHandlerFn,
) => Observable<HttpEvent<unknown>>;
```

- **`req`** — the outgoing `HttpRequest`. It is immutable — to modify it, call `req.clone()` with the desired changes.
- **`next`** — the next handler in the interceptor chain. Calling `next(req)` forwards the (potentially modified) request to the next interceptor or to the HTTP backend.
- **Return value** — an `Observable<HttpEvent<unknown>>` representing the response stream. You can transform, retry, or replace responses using RxJS operators.

### How Chaining Works

Interceptors are configured as an ordered array in `withInterceptors([a, b, c])`. The request flows through them left-to-right: `a → b → c → backend`. The response unwinds right-to-left: `backend → c → b → a`. The first interceptor listed is the outermost — it sees the original request and the final response.

```
Request:   a(req) → b(req) → c(req) → HTTP backend
Response:  a(res) ← b(res) ← c(res) ← HTTP backend
```

### Injection Context

Interceptor functions execute in the injection context of the injector that registered them. This means `inject()` works directly inside the function body:

```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AUTH_SERVICE);
  // ...
};
```

### Request Immutability

`HttpRequest` and `HttpResponse` are immutable. To add a header, you clone the request:

```typescript
const cloned = req.clone({
  setHeaders: { Authorization: `Bearer ${token}` },
});
return next(cloned);
```

This immutability ensures interceptors are idempotent — safe to retry or replay.

### `withInterceptors` vs `withInterceptorsFromDi`

| | `withInterceptors([fn])` | `withInterceptorsFromDi()` |
|---|---|---|
| Format | Functional `HttpInterceptorFn` | Class implementing `HttpInterceptor` |
| Registration | Array in `provideHttpClient()` | `HTTP_INTERCEPTORS` multi-provider |
| Ordering | Explicit — array order | Implicit — DI registration order |
| Status | **Current** — recommended | **Legacy bridge** — may be removed |
| Testing | Simple — call the function | Requires `TestBed` + class instantiation |

Angular's recommendation: "Use functional interceptors because they have more predictable behavior, especially in complex setups." `withInterceptorsFromDi()` exists only as a migration bridge.

### `HttpContextToken`

Interceptors can communicate metadata through `HttpContext` without sending it to the backend:

```typescript
export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);
```

A request opts out of auth by setting the context:

```typescript
http.get('/public-api', { context: new HttpContext().set(SKIP_AUTH, true) });
```

The interceptor checks the context:

```typescript
if (req.context.get(SKIP_AUTH)) {
  return next(req);
}
```

## Implementation

### Auth Token Interceptor

Adds the Bearer token to every API request, skipping requests marked with `SKIP_AUTH`.

```typescript
// libs/shared/util-auth-interceptor/src/lib/auth.interceptor.ts
import { inject } from '@angular/core';
import { HttpInterceptorFn, HttpContextToken, HttpContext } from '@angular/common/http';
import { AUTH_SERVICE } from '@mfe/shared/types';

export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_AUTH)) {
    return next(req);
  }

  const auth = inject(AUTH_SERVICE);
  const token = auth.accessToken();

  if (!token) {
    return next(req);
  }

  const cloned = req.clone({
    setHeaders: { Authorization: `Bearer ${token}` },
  });

  return next(cloned);
};
```

### Tenant Header Interceptor

Adds `X-Bot-Id` and `X-Tenant-Id` headers to API requests.

```typescript
// libs/shared/util-tenant-interceptor/src/lib/tenant.interceptor.ts
import { inject } from '@angular/core';
import { HttpInterceptorFn } from '@angular/common/http';
import { TENANT_SERVICE } from '@mfe/shared/types';

export const tenantInterceptor: HttpInterceptorFn = (req, next) => {
  const tenant = inject(TENANT_SERVICE);
  const botId = tenant.activeBotId();
  const tenantId = tenant.activeTenantId();

  if (!botId || !req.url.startsWith('/api/')) {
    return next(req);
  }

  const cloned = req.clone({
    setHeaders: {
      'X-Bot-Id': botId,
      'X-Tenant-Id': tenantId,
    },
  });

  return next(cloned);
};
```

### Error Normalisation Interceptor

Catches HTTP errors and transforms them into a consistent error shape for the platform.

```typescript
// libs/shared/util-error-interceptor/src/lib/error.interceptor.ts
import { inject } from '@angular/core';
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';
import { ErrorReporterService } from '@mfe/shared/util-error-reporter';

export interface NormalisedHttpError {
  readonly status: number;
  readonly message: string;
  readonly correlationId: string | null;
}

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const reporter = inject(ErrorReporterService);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      const normalised: NormalisedHttpError = {
        status: error.status,
        message: error.error?.message ?? error.statusText,
        correlationId: error.headers.get('X-Correlation-Id'),
      };

      reporter.report(normalised, req.url);

      return throwError(() => normalised);
    }),
  );
};
```

### Retry Interceptor with Exponential Backoff

Retries 5xx errors up to 3 times with exponential backoff.

```typescript
// libs/shared/util-retry-interceptor/src/lib/retry.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { retry, timer } from 'rxjs';

export const retryInterceptor: HttpInterceptorFn = (req, next) => {
  // Only retry idempotent methods
  if (req.method !== 'GET' && req.method !== 'HEAD') {
    return next(req);
  }

  return next(req).pipe(
    retry({
      count: 3,
      delay: (error, retryCount) => {
        if (error instanceof HttpErrorResponse && error.status >= 500) {
          return timer(Math.pow(2, retryCount) * 500);
        }
        throw error; // Don't retry client errors
      },
    }),
  );
};
```

### Registering All Interceptors

```typescript
// apps/shell/src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient, withFetch, withInterceptors } from '@angular/common/http';
import { authInterceptor } from '@mfe/shared/util-auth-interceptor';
import { tenantInterceptor } from '@mfe/shared/util-tenant-interceptor';
import { errorInterceptor } from '@mfe/shared/util-error-interceptor';
import { retryInterceptor } from '@mfe/shared/util-retry-interceptor';
import { SHELL_ROUTES } from './shell.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideRouter(SHELL_ROUTES, withComponentInputBinding()),
    provideHttpClient(
      withFetch(),
      withInterceptors([
        authInterceptor,     // 1. Add auth token
        tenantInterceptor,   // 2. Add tenant headers
        retryInterceptor,    // 3. Retry 5xx errors
        errorInterceptor,    // 4. Normalise errors (outermost response handler)
      ]),
    ),
  ],
};
```

Order matters: auth and tenant headers are added first (innermost request), retry happens before error normalisation (so retried requests have the correct headers), and the error interceptor is last (catches errors after retries are exhausted).

## NX Monorepo Integration

Each interceptor lives in its own utility library:

```
libs/
  shared/
    util-auth-interceptor/
      src/lib/
        auth.interceptor.ts
        auth.interceptor.spec.ts
      src/index.ts
    util-tenant-interceptor/
      src/lib/
        tenant.interceptor.ts
    util-error-interceptor/
      src/lib/
        error.interceptor.ts
    util-retry-interceptor/
      src/lib/
        retry.interceptor.ts
    util-error-reporter/
      src/lib/
        error-reporter.service.ts
```

Generate:

```bash
nx g @nx/angular:library shared-util-auth-interceptor \
  --directory=libs/shared/util-auth-interceptor \
  --prefix=mfe \
  --standalone \
  --skipModule

nx g @nx/angular:library shared-util-retry-interceptor \
  --directory=libs/shared/util-retry-interceptor \
  --prefix=mfe \
  --standalone \
  --skipModule
```

Module boundary rules ensure interceptors depend only on types and other utilities:

```json
{
  "sourceTag": "type:util",
  "onlyDependOnLibsWithTags": ["type:types", "type:util"]
}
```

Interceptors are registered in the shell's `app.config.ts`. Remotes do **not** re-register interceptors — they inherit the shell's `HttpClient` configuration through the shared `EnvironmentInjector` (as long as `@angular/common` is shared as a singleton in Module Federation).

For standalone remote development, the remote's own `app.config.ts` registers the same interceptors:

```typescript
// apps/inbox-remote/src/app/app.config.ts
provideHttpClient(
  withFetch(),
  withInterceptors([authInterceptor, tenantInterceptor, retryInterceptor, errorInterceptor]),
),
```

## Multi-Brand Considerations

The auth interceptor is brand-agnostic — it adds the same Bearer token regardless of brand. Brand-specific API routing is handled by a dedicated interceptor:

```typescript
// libs/shared/util-brand-interceptor/src/lib/brand-api.interceptor.ts
import { inject } from '@angular/core';
import { HttpInterceptorFn } from '@angular/common/http';
import { BRAND_SERVICE } from '@mfe/shared/types';

const API_BASES: Record<string, string> = {
  widebot: 'https://api.widebot.io',
  hulul: 'https://api.hulul.io',
  aql: 'https://api.aql.io',
};

export const brandApiInterceptor: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith('/api/')) {
    return next(req);
  }

  const brand = inject(BRAND_SERVICE).activeBrand();
  const base = API_BASES[brand.key] ?? API_BASES['widebot'];

  const cloned = req.clone({
    url: `${base}${req.url}`,
    setHeaders: { 'X-Brand': brand.key },
  });

  return next(cloned);
};
```

| Brand | API Base | `X-Brand` Header |
|-------|----------|------------------|
| WideBot (`#ff5200`) | `https://api.widebot.io` | `widebot` |
| Hulul (`#3434ff`) | `https://api.hulul.io` | `hulul` |
| AQL (`#9900ff`) | `https://api.aql.io` | `aql` |

Place this interceptor first in the chain so all subsequent interceptors and the backend see the fully qualified URL:

```typescript
withInterceptors([
  brandApiInterceptor,  // Rewrite /api/ to brand-specific base
  authInterceptor,
  tenantInterceptor,
  retryInterceptor,
  errorInterceptor,
]),
```

## Common Pitfalls

### 1. Mutating `req` Instead of Cloning

**Wrong:**

```typescript
export const badInterceptor: HttpInterceptorFn = (req, next) => {
  (req.headers as any).set('X-Custom', 'value'); // Throws — headers are immutable
  return next(req);
};
```

`HttpRequest` and its `HttpHeaders` are immutable. Direct mutation throws at runtime.

**Fix:** Always use `req.clone()`:

```typescript
export const goodInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req.clone({ setHeaders: { 'X-Custom': 'value' } }));
};
```

### 2. Route-Level Interceptors Replacing Root Interceptors

**Wrong:**

```typescript
// Route config
{
  path: ':botId/analytics',
  providers: [
    provideHttpClient(withInterceptors([analyticsInterceptor])),
  ],
}
```

This creates a child `HttpClient` that only has `analyticsInterceptor` — the auth, tenant, and error interceptors from the root are lost. API calls from this route go out unauthenticated.

**Fix:** Add `withRequestsMadeViaParent()` to chain through the root interceptors:

```typescript
providers: [
  provideHttpClient(
    withRequestsMadeViaParent(),
    withInterceptors([analyticsInterceptor]),
  ),
],
```

### 3. Using `inject()` Inside an Async Continuation

**Wrong:**

```typescript
export const lazyInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    switchMap(async (event) => {
      const logger = inject(LoggerService); // NG0203 — no injection context
      logger.log(event);
      return event;
    }),
  );
};
```

RxJS operators execute outside the injection context. `inject()` only works in the synchronous top-level body of the interceptor.

**Fix:** Capture dependencies before entering the RxJS pipeline:

```typescript
export const correctInterceptor: HttpInterceptorFn = (req, next) => {
  const logger = inject(LoggerService);

  return next(req).pipe(
    tap((event) => logger.log(event)),
  );
};
```

### 4. Mixing `withInterceptors` and `withInterceptorsFromDi`

**Wrong:**

```typescript
provideHttpClient(
  withInterceptors([authInterceptor]),
  withInterceptorsFromDi(), // Also registers legacy class interceptors
)
```

When both are used, the execution order between functional and DI-based interceptors is hard to predict. DI-based interceptors run after functional ones, which means the legacy interceptor cannot modify headers set by functional interceptors in the request phase.

**Fix:** Migrate all interceptors to `HttpInterceptorFn`. Use `withInterceptorsFromDi()` only as a temporary bridge during migration, and remove it as soon as all class interceptors are converted.

### 5. Forgetting to Forward the Request

**Wrong:**

```typescript
export const blockingInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.url.includes('/deprecated')) {
    return EMPTY; // No response ever emitted — HttpClient hangs
  }
  return next(req);
};
```

Returning `EMPTY` means no `HttpEvent` is ever emitted. The calling code's `subscribe` or `toSignal` never receives a value.

**Fix:** Return a proper error:

```typescript
import { throwError } from 'rxjs';

export const blockingInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.url.includes('/deprecated')) {
    return throwError(() => new Error('This endpoint is deprecated'));
  }
  return next(req);
};
```

## Advanced Patterns

### Interceptor Factory with Configuration

Create parameterised interceptors for different API scopes:

```typescript
// libs/shared/util-cache-interceptor/src/lib/cache.interceptor.ts
import { HttpInterceptorFn, HttpResponse } from '@angular/common/http';
import { of, tap } from 'rxjs';

export function cachingInterceptor(config: {
  ttlMs: number;
  urlPatterns: RegExp[];
}): HttpInterceptorFn {
  const cache = new Map<string, { response: HttpResponse<unknown>; expiry: number }>();

  return (req, next) => {
    if (req.method !== 'GET') {
      return next(req);
    }

    const matchesPattern = config.urlPatterns.some(p => p.test(req.urlWithParams));
    if (!matchesPattern) {
      return next(req);
    }

    const cached = cache.get(req.urlWithParams);
    if (cached && Date.now() < cached.expiry) {
      return of(cached.response.clone());
    }

    return next(req).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          cache.set(req.urlWithParams, {
            response: event.clone(),
            expiry: Date.now() + config.ttlMs,
          });
        }
      }),
    );
  };
}
```

```typescript
// Registration
withInterceptors([
  authInterceptor,
  cachingInterceptor({
    ttlMs: 30_000,
    urlPatterns: [/\/api\/bots\/[^/]+\/config$/],
  }),
]),
```

### Token Refresh with Queuing

When the auth token expires, queue all in-flight requests, refresh the token, then replay them:

```typescript
// libs/shared/util-auth-interceptor/src/lib/token-refresh.interceptor.ts
import { inject } from '@angular/core';
import {
  HttpInterceptorFn,
  HttpErrorResponse,
  HttpRequest,
  HttpHandlerFn,
} from '@angular/common/http';
import { catchError, switchMap, Observable, Subject, filter, take, throwError } from 'rxjs';
import { AUTH_SERVICE } from '@mfe/shared/types';

let isRefreshing = false;
const refreshComplete$ = new Subject<boolean>();

export const tokenRefreshInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AUTH_SERVICE);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status !== 401 || req.url.includes('/auth/refresh')) {
        return throwError(() => error);
      }

      if (isRefreshing) {
        return refreshComplete$.pipe(
          filter(success => success),
          take(1),
          switchMap(() => next(addToken(req, auth.accessToken()))),
        );
      }

      isRefreshing = true;

      return auth.refreshToken().pipe(
        switchMap(() => {
          isRefreshing = false;
          refreshComplete$.next(true);
          return next(addToken(req, auth.accessToken()));
        }),
        catchError((refreshError) => {
          isRefreshing = false;
          refreshComplete$.next(false);
          auth.logout();
          return throwError(() => refreshError);
        }),
      );
    }),
  );
};

function addToken(req: HttpRequest<unknown>, token: string | null): HttpRequest<unknown> {
  return token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;
}
```

This pattern ensures only one refresh call is made even if multiple requests fail with 401 simultaneously. Queued requests replay once the new token is available.

## Testing

### Testing a Functional Interceptor

```typescript
// libs/shared/util-auth-interceptor/src/lib/auth.interceptor.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClient, provideHttpClient, withInterceptors } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { provideZonelessChangeDetection, signal } from '@angular/core';
import { authInterceptor, SKIP_AUTH } from './auth.interceptor';
import { AUTH_SERVICE } from '@mfe/shared/types';
import { HttpContext } from '@angular/common/http';

describe('authInterceptor', () => {
  let http: HttpClient;
  let httpTesting: HttpTestingController;

  const mockAuth = {
    accessToken: signal('test-token-123'),
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideHttpClient(withInterceptors([authInterceptor])),
        provideHttpClientTesting(),
        { provide: AUTH_SERVICE, useValue: mockAuth },
      ],
    });

    http = TestBed.inject(HttpClient);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpTesting.verify());

  it('should add Authorization header to requests', () => {
    http.get('/api/bots').subscribe();

    const req = httpTesting.expectOne('/api/bots');
    expect(req.request.headers.get('Authorization')).toBe('Bearer test-token-123');
    req.flush([]);
  });

  it('should skip auth when SKIP_AUTH context is set', () => {
    http.get('/public', {
      context: new HttpContext().set(SKIP_AUTH, true),
    }).subscribe();

    const req = httpTesting.expectOne('/public');
    expect(req.request.headers.has('Authorization')).toBe(false);
    req.flush({});
  });

  it('should not add header when token is null', () => {
    mockAuth.accessToken = signal(null as unknown as string);

    http.get('/api/bots').subscribe();

    const req = httpTesting.expectOne('/api/bots');
    expect(req.request.headers.has('Authorization')).toBe(false);
    req.flush([]);
  });
});
```

`provideHttpClientTesting()` replaces the HTTP backend with `HttpTestingController`, which lets you inspect outgoing requests — including headers set by interceptors — and flush mock responses. The interceptor runs in the same injection context as production because it is registered through `withInterceptors`.

## Related Topics

- [37. provideRouter(), provideHttpClient()](guides/02-angular-21-core/037-providerouter-providehttpclient.md) — `withInterceptors()` is a feature of `provideHttpClient()`
- [38. Functional guards](guides/02-angular-21-core/038-functional-guards.md) — guards and interceptors share the functional inject-based pattern
- [35. inject(), DestroyRef, takeUntilDestroyed()](guides/02-angular-21-core/035-inject-destroyref-takeuntildestroyed.md) — interceptors run in an injection context where `inject()` is available
- [36. EnvironmentInjector](guides/02-angular-21-core/036-environment-injector.md) — interceptors are scoped to the `EnvironmentInjector` that registered them
