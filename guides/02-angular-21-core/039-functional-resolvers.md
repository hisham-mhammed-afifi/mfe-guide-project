# 39. Functional Resolvers: `ResolveFn<T>`

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript | **Last verified:** Angular 21 / NX 22

## Overview

`ResolveFn<T>` is a function type that fetches data before a route activates, making it available to the routed component through `ActivatedRoute.data` or — with `withComponentInputBinding()` — directly as signal `input()` properties. In an MFE platform where every route depends on bot context, tenant configuration, or permission data, functional resolvers centralise the data-fetching logic in the route config instead of scattering it across component lifecycle hooks.

## Core Concepts

### What a Resolver Does

A resolver runs after guards succeed and before the route's component is created. The router blocks navigation until every resolver on the route completes (returns a value, completes an Observable, or resolves a Promise). Once all resolvers finish, Angular creates the component with the resolved data already available — no loading spinners for the initial data.

### `ResolveFn<T>` Signature

```typescript
type ResolveFn<T> = (
  route: ActivatedRouteSnapshot,
  state: RouterStateSnapshot,
) => T | Observable<T> | Promise<T> | RedirectCommand;
```

- **`route`** — the activated route snapshot containing params, query params, data, and parent route info.
- **`state`** — the full router state snapshot.
- **Return value** — the resolved data of type `T`. Can be synchronous, a Promise, or an Observable (the router takes the first emission and unsubscribes). Can also return a `RedirectCommand` to abort and redirect.

### Injection Context

Functional resolvers execute in an injection context, so `inject()` works directly:

```typescript
export const botResolver: ResolveFn<Bot> = (route) => {
  const botService = inject(BotService);
  return botService.getBot(route.params['botId']);
};
```

No class, no constructor, no `providers` registration needed. The resolver function is referenced directly in the route config.

### Registering in Route Config

Resolvers are declared in the `resolve` property of a `Route`. Each key becomes a property on `ActivatedRoute.data`:

```typescript
{
  path: ':botId/settings',
  resolve: {
    bot: botResolver,
    permissions: permissionsResolver,
  },
  loadComponent: () => import('./settings.component').then(m => m.SettingsComponent),
}
```

Multiple resolvers on the same route run in parallel. The router waits for all of them before activating the route.

### Accessing Resolved Data

There are two ways to consume resolved data in the target component:

**1. `ActivatedRoute.data` (traditional)**

```typescript
readonly route = inject(ActivatedRoute);
readonly bot = toSignal(this.route.data.pipe(map(d => d['bot'] as Bot)));
```

This requires injecting `ActivatedRoute`, subscribing to `data`, and casting. It works but is verbose.

**2. `withComponentInputBinding()` (recommended)**

When `provideRouter(routes, withComponentInputBinding())` is enabled, resolved data keys are automatically bound to matching component `input()` signals:

```typescript
export class SettingsComponent {
  readonly bot = input.required<Bot>();
  readonly permissions = input.required<string[]>();
}
```

The input name must match the resolver key. This is the preferred pattern — type-safe, no `ActivatedRoute` dependency, and works seamlessly with signals.

### `RedirectCommand`

If a resolver detects invalid data (e.g., a bot that does not exist), it can redirect instead of returning data:

```typescript
export const botResolver: ResolveFn<Bot> = async (route) => {
  const botService = inject(BotService);
  const router = inject(Router);

  const bot = await botService.getBot(route.params['botId']);
  if (!bot) {
    return new RedirectCommand(router.parseUrl('/not-found'));
  }
  return bot;
};
```

`RedirectCommand` was added in Angular 18.1 as the standard way for resolvers to redirect without throwing or returning `EMPTY`.

### `runGuardsAndResolvers`

By default, resolvers re-run only when route parameters change. The `runGuardsAndResolvers` option on a route controls when they re-execute:

- `'paramsChange'` (default) — re-run when path params change.
- `'paramsOrQueryParamsChange'` — also re-run on query param changes.
- `'pathParamsChange'` — only when the path portion of the URL changes.
- `'pathParamsOrQueryParamsChange'` — path or query changes.
- `'always'` — re-run on every navigation to this route, including same-URL navigations.
- Custom function — `(from, to) => boolean` for fine-grained control.

### Resolver Execution Order

1. All `canMatch` guards evaluate.
2. The router selects the matching route.
3. All `canActivate` guards evaluate in order.
4. All resolvers execute **in parallel**.
5. The component is created with resolved data.

Guards and resolvers use the same injection context — `inject()` works in both.

## Implementation

### Bot Context Resolver

A resolver that loads bot configuration from the API and makes it available to every component under the `:botId` route.

```typescript
// libs/shared/util-bot-resolver/src/lib/bot.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn, Router, RedirectCommand } from '@angular/router';
import { BotService, Bot } from '@mfe/shared/data-access-bot';

export const botResolver: ResolveFn<Bot> = async (route) => {
  const botService = inject(BotService);
  const router = inject(Router);

  const botId = route.params['botId'];
  if (!botId) {
    return new RedirectCommand(router.parseUrl('/'));
  }

  try {
    return await botService.getBot(botId);
  } catch {
    return new RedirectCommand(router.parseUrl('/not-found'));
  }
};
```

### Permissions Resolver

A resolver that loads the permission matrix for the current user and bot.

```typescript
// libs/shared/util-permission-resolver/src/lib/permissions.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { PERMISSION_SERVICE } from '@mfe/shared/types';

export const permissionsResolver: ResolveFn<readonly string[]> = async (route) => {
  const permService = inject(PERMISSION_SERVICE);
  const botId = route.params['botId'];
  return permService.loadPermissions(botId);
};
```

### Route Config with Resolvers and Component Input Binding

```typescript
// apps/shell/src/app/shell.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from '@mfe/shared/util-auth-guard';
import { botResolver } from '@mfe/shared/util-bot-resolver';
import { permissionsResolver } from '@mfe/shared/util-permission-resolver';

export const SHELL_ROUTES: Routes = [
  {
    path: ':botId',
    canActivate: [authGuard],
    resolve: {
      bot: botResolver,
      permissions: permissionsResolver,
    },
    children: [
      {
        path: 'settings',
        loadComponent: () =>
          import('@mfe/settings/feature-shell').then(m => m.SettingsShellComponent),
      },
      {
        path: 'inbox',
        loadComponent: () =>
          import('@mfe/inbox/feature-shell').then(m => m.InboxShellComponent),
      },
    ],
  },
];
```

### Component Consuming Resolved Data via Input Signals

```typescript
// apps/settings-remote/src/app/settings-shell.component.ts
import { Component, ChangeDetectionStrategy, input, computed } from '@angular/core';
import { Bot } from '@mfe/shared/data-access-bot';

@Component({
  selector: 'mfe-settings-shell',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <header>
      <h1>{{ bot().name }} — Settings</h1>
      <span class="bot-id">{{ bot().id }}</span>
    </header>

    @if (canManageIntegrations()) {
      <mfe-integrations-panel [botId]="bot().id" />
    }

    <router-outlet />
  `,
})
export class SettingsShellComponent {
  readonly bot = input.required<Bot>();
  readonly permissions = input.required<readonly string[]>();

  readonly canManageIntegrations = computed(() =>
    this.permissions().includes('integrations:manage'),
  );
}
```

The `bot` and `permissions` inputs are populated by the router from the resolver results — no `ActivatedRoute` subscription, no `ngOnInit`, no loading state.

### Child Routes Accessing Parent Resolved Data

Child route resolvers can access parent-resolved data through `route.parent`:

```typescript
// libs/inbox/util-conversations-resolver/src/lib/conversations.resolver.ts
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';
import { ConversationService, Conversation } from '@mfe/shared/data-access-conversations';
import { Bot } from '@mfe/shared/data-access-bot';

export const conversationsResolver: ResolveFn<readonly Conversation[]> = (route) => {
  const convService = inject(ConversationService);
  const bot = route.parent?.data['bot'] as Bot;
  return convService.getConversations(bot.id);
};
```

## NX Monorepo Integration

Resolvers belong in utility or data-access libraries:

```
libs/
  shared/
    util-bot-resolver/
      src/lib/
        bot.resolver.ts
    util-permission-resolver/
      src/lib/
        permissions.resolver.ts
    data-access-bot/
      src/lib/
        bot.service.ts
        bot.model.ts
  inbox/
    util-conversations-resolver/
      src/lib/
        conversations.resolver.ts
```

Generate:

```bash
nx g @nx/angular:library shared-util-bot-resolver \
  --directory=libs/shared/util-bot-resolver \
  --prefix=mfe \
  --standalone \
  --skipModule

nx g @nx/angular:library shared-util-permission-resolver \
  --directory=libs/shared/util-permission-resolver \
  --prefix=mfe \
  --standalone \
  --skipModule
```

Module boundary rules:

```json
{
  "sourceTag": "type:util",
  "onlyDependOnLibsWithTags": ["type:types", "type:data-access", "type:util"]
}
```

Resolver libraries import from `data-access` libraries (to call services) and `types` libraries (for interfaces and tokens). They should not import from `feature` or `ui` libraries.

Barrel exports in `libs/shared/util-bot-resolver/src/index.ts`:

```typescript
export { botResolver } from './lib/bot.resolver';
```

## Multi-Brand Considerations

Resolvers are brand-agnostic — they fetch data for the active bot regardless of brand. However, the brand signal can influence which API endpoint a resolver calls:

```typescript
export const botResolver: ResolveFn<Bot> = async (route) => {
  const botService = inject(BotService);
  const brand = inject(BRAND_SERVICE).activeBrand();

  const botId = route.params['botId'];

  // Different brands may use different API bases
  const apiBase = brand.key === 'widebot'
    ? 'https://api.widebot.io'
    : brand.key === 'hulul'
      ? 'https://api.hulul.io'
      : 'https://api.aql.io';

  return botService.getBot(botId, apiBase);
};
```

| Brand | API Base | Notes |
|-------|----------|-------|
| WideBot (`#ff5200`) | `https://api.widebot.io` | Primary product |
| Hulul (`#3434ff`) | `https://api.hulul.io` | Saudi market |
| AQL (`#9900ff`) | `https://api.aql.io` | Enterprise tier |

In practice, the API base is typically handled by the HTTP interceptor rather than the resolver, but the resolver is where brand-conditional data transformations or endpoint overrides happen if the APIs return different shapes per brand.

For RTL Arabic layouts, resolvers can include locale-specific data:

```typescript
export const localeDataResolver: ResolveFn<LocaleData> = () => {
  const locale = inject(LOCALE_SERVICE).activeLocale();
  return inject(LocaleDataService).load(locale());
};
```

## Common Pitfalls

### 1. Heavy Resolvers That Block Navigation

**Wrong:**

```typescript
export const dashboardResolver: ResolveFn<DashboardData> = async (route) => {
  const botId = route.params['botId'];
  const analytics = await inject(AnalyticsService).getFullReport(botId);
  const conversations = await inject(ConversationService).getAll(botId);
  const integrations = await inject(IntegrationService).getAll(botId);
  return { analytics, conversations, integrations };
};
```

Three sequential API calls block navigation. The user clicks "Dashboard" and waits 3+ seconds with no feedback — worse UX than a loading spinner.

**Fix:** Resolve only critical data (bot context, permissions). Load heavy data inside the component with `httpResource()` or `resource()` which show loading states:

```typescript
// Only resolve what's needed before rendering
export const dashboardResolver: ResolveFn<Bot> = (route) => {
  return inject(BotService).getBot(route.params['botId']);
};
```

### 2. Resolver Key Doesn't Match Input Name

**Wrong:**

```typescript
// Route config
resolve: { botData: botResolver }

// Component
readonly bot = input.required<Bot>(); // Name mismatch — never populated!
```

With `withComponentInputBinding()`, the input name must exactly match the resolver key.

**Fix:** Use consistent naming:

```typescript
resolve: { bot: botResolver }
// Component
readonly bot = input.required<Bot>();
```

### 3. Observable Resolver That Never Completes

**Wrong:**

```typescript
export const liveDataResolver: ResolveFn<Message[]> = () => {
  return inject(WebSocketService).messages$; // Never completes!
};
```

The router waits for the Observable to complete. A WebSocket stream never completes — navigation hangs forever.

**Fix:** Use `take(1)` or `firstValueFrom` to emit once and complete:

```typescript
export const liveDataResolver: ResolveFn<Message[]> = () => {
  return inject(WebSocketService).messages$.pipe(take(1));
};
```

### 4. Accessing Resolved Data Before `withComponentInputBinding` Is Configured

**Wrong:**

```typescript
// app.config.ts
provideRouter(routes) // Missing withComponentInputBinding!

// Component
readonly bot = input.required<Bot>(); // Never receives data — NG0950 error
```

Without `withComponentInputBinding()`, the router does not bind resolved data to inputs. The required input throws because it's never set.

**Fix:** Always include `withComponentInputBinding()` in the router config:

```typescript
provideRouter(routes, withComponentInputBinding())
```

### 5. MFE Remote Missing Parent Route Resolved Data

In Module Federation, if a remote is loaded as a child route of the shell, its components can access parent-resolved data via `route.parent.data`. But if the remote is tested standalone (without the shell), `route.parent` is `null` and the resolver data is missing.

**Fix:** In standalone development, provide mock resolvers in the remote's own route config:

```typescript
// apps/inbox-remote/src/app/inbox.routes.ts (standalone dev only)
export const DEV_ROUTES: Routes = [
  {
    path: ':botId',
    resolve: { bot: mockBotResolver },
    children: [/* inbox child routes */],
  },
];
```

## Advanced Patterns

### Resolver Factory with Caching

A factory that creates resolvers with built-in caching to avoid refetching data on back-navigation:

```typescript
// libs/shared/util-resolver-cache/src/lib/cached-resolver.ts
import { inject, Signal } from '@angular/core';
import { ResolveFn, ActivatedRouteSnapshot } from '@angular/router';

interface ResolverCache<T> {
  readonly key: string;
  readonly data: T;
  readonly timestamp: number;
}

const cache = new Map<string, ResolverCache<unknown>>();
const TTL = 60_000; // 1 minute

export function cachedResolver<T>(
  keyFn: (route: ActivatedRouteSnapshot) => string,
  fetchFn: (route: ActivatedRouteSnapshot) => Promise<T>,
): ResolveFn<T> {
  return async (route) => {
    const key = keyFn(route);
    const cached = cache.get(key) as ResolverCache<T> | undefined;

    if (cached && Date.now() - cached.timestamp < TTL) {
      return cached.data;
    }

    const data = await fetchFn(route);
    cache.set(key, { key, data, timestamp: Date.now() });
    return data;
  };
}
```

```typescript
// Usage
import { BotService } from '@mfe/shared/data-access-bot';

export const botResolver = cachedResolver<Bot>(
  (route) => `bot:${route.params['botId']}`,
  (route) => inject(BotService).getBot(route.params['botId']),
);
```

On back-navigation, the cache returns the bot data immediately — no API call, no navigation delay. The TTL ensures stale data is refreshed after 60 seconds.

### Parallel Resolvers with Timeout Protection

Wrap a resolver with a timeout to prevent navigation from hanging indefinitely:

```typescript
// libs/shared/util-resolver-timeout/src/lib/with-timeout.ts
import { ResolveFn, Router, RedirectCommand } from '@angular/router';
import { inject } from '@angular/core';

export function withTimeout<T>(
  resolver: ResolveFn<T>,
  timeoutMs: number,
): ResolveFn<T | RedirectCommand> {
  return (route, state) => {
    const router = inject(Router);

    return Promise.race([
      Promise.resolve(resolver(route, state)),
      new Promise<RedirectCommand>((resolve) =>
        setTimeout(
          () => resolve(new RedirectCommand(router.parseUrl('/timeout'))),
          timeoutMs,
        ),
      ),
    ]);
  };
}
```

```typescript
// Usage in route config
resolve: {
  bot: withTimeout(botResolver, 5000), // Redirect to /timeout after 5s
}
```

## Testing

### Testing a Functional Resolver

```typescript
// libs/shared/util-bot-resolver/src/lib/bot.resolver.spec.ts
import { TestBed } from '@angular/core/testing';
import { ActivatedRouteSnapshot, RouterStateSnapshot, Router } from '@angular/router';
import { provideZonelessChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { botResolver } from './bot.resolver';
import { BotService, Bot } from '@mfe/shared/data-access-bot';

describe('botResolver', () => {
  const mockBot: Bot = {
    id: 'bot-123',
    name: 'Support Bot',
    tenantId: 'tenant-1',
  };

  const mockBotService = {
    getBot: vi.fn(),
  };

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideRouter([]),
        { provide: BotService, useValue: mockBotService },
      ],
    });
  });

  it('should resolve bot data from route params', async () => {
    mockBotService.getBot.mockResolvedValue(mockBot);

    const route = { params: { botId: 'bot-123' } } as unknown as ActivatedRouteSnapshot;
    const state = {} as RouterStateSnapshot;

    const result = await TestBed.runInInjectionContext(() =>
      botResolver(route, state),
    );

    expect(result).toEqual(mockBot);
    expect(mockBotService.getBot).toHaveBeenCalledWith('bot-123');
  });

  it('should redirect to /not-found when bot does not exist', async () => {
    mockBotService.getBot.mockRejectedValue(new Error('Not found'));

    const route = { params: { botId: 'invalid' } } as unknown as ActivatedRouteSnapshot;
    const state = {} as RouterStateSnapshot;

    const result = await TestBed.runInInjectionContext(() =>
      botResolver(route, state),
    );

    const router = TestBed.inject(Router);
    expect(result).toEqual(
      expect.objectContaining({ url: router.parseUrl('/not-found') }),
    );
  });

  it('should redirect to / when botId param is missing', async () => {
    const route = { params: {} } as unknown as ActivatedRouteSnapshot;
    const state = {} as RouterStateSnapshot;

    const result = await TestBed.runInInjectionContext(() =>
      botResolver(route, state),
    );

    const router = TestBed.inject(Router);
    expect(result).toEqual(
      expect.objectContaining({ url: router.parseUrl('/') }),
    );
  });
});
```

`TestBed.runInInjectionContext()` provides the injection context that `inject()` calls inside the resolver need. Mock the service, provide route snapshots with the expected params, and assert on the resolved value or `RedirectCommand`.

## Related Topics

- [38. Functional guards: CanActivateFn, CanMatchFn](guides/02-angular-21-core/038-functional-guards.md) — guards run before resolvers; both share the functional `inject()` pattern
- [37. provideRouter(), provideHttpClient()](guides/02-angular-21-core/037-providerouter-providehttpclient.md) — `withComponentInputBinding()` enables automatic binding of resolved data to component inputs
- [30. resource(), rxResource(), httpResource()](guides/02-angular-21-core/030-resource-rxresource-httpresource.md) — for in-component data fetching that shows loading states instead of blocking navigation
- [27. input(), output(), model()](guides/02-angular-21-core/027-input-output-model.md) — signal inputs receive resolved data when `withComponentInputBinding()` is enabled
