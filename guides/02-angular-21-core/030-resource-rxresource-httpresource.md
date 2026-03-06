# 30. `resource()`, `rxResource()`, `httpResource()` — Async Signal-Native Data Loading

> **Domain:** Angular 21 Core | **Stack:** Angular 21, NX 22, TypeScript, HttpClient | **Last verified:** Angular 21 / NX 22

## Overview

The Resource API provides three functions — `resource()`, `rxResource()`, and `httpResource()` — that bridge asynchronous data fetching with Angular's synchronous signal system. Each creates a reactive data source with built-in loading, error, and resolved states exposed as signals. When the parameters change (e.g. a bot ID from the URL), the resource automatically re-fetches, cancels in-flight requests, and updates its signals. In an MFE workspace where remotes fetch bot-specific data based on route parameters controlled by the shell, the Resource API replaces manual `subscribe` → `signal.set()` patterns with a declarative approach.

## Core Concepts

### The Async Gap in Signals

Signals are synchronous. `signal()`, `computed()`, and `linkedSignal()` all produce values synchronously. But real applications load data from APIs — an inherently asynchronous operation. Before the Resource API, bridging this gap required subscribing to an observable and manually pushing values into a signal:

```typescript
// Before Resource API — manual bridge (avoid this)
readonly bots = signal<Bot[]>([]);
readonly loading = signal(false);

constructor() {
  this.loading.set(true);
  this.http.get<Bot[]>('/api/bots').subscribe({
    next: (data) => { this.bots.set(data); this.loading.set(false); },
    error: () => this.loading.set(false),
  });
}
```

The Resource API replaces this with a single declaration that handles loading state, error state, cancellation, and reactive re-fetching.

### Three Resource Functions

**`resource()`** — the most general form. Uses the browser's native `fetch` API (via the loader function) or any Promise-based data source. Does not require `HttpClient`.

**`rxResource()`** — the RxJS variant. The loader returns an Observable instead of a Promise. Useful when you need RxJS operators in the data pipeline (retry, debounce, switchMap) or when integrating with existing Observable-based services.

**`httpResource()`** — a specialised wrapper around `HttpClient`. Pass a URL or request options, and it handles the HTTP call internally. Supports interceptors, response parsing, and all `HttpClient` features.

### ResourceStatus Lifecycle

Every resource goes through a status lifecycle exposed via the `status()` signal:

| Status | `value()` | Meaning |
|--------|-----------|---------|
| `'idle'` | `undefined` | Params returned `undefined`; loader has not run |
| `'loading'` | `undefined` | Loader is running (first load or params change) |
| `'reloading'` | Previous value | Loader is running via `reload()` — previous value stays available |
| `'resolved'` | Fetched value | Loader completed successfully |
| `'error'` | `undefined` | Loader threw an error |
| `'local'` | Locally set value | Value was set via `.set()` or `.update()` |

The distinction between `'loading'` and `'reloading'` matters for UX: during `'reloading'`, the previous value remains in `value()`, allowing the template to show stale data with a loading indicator instead of a blank screen.

### Reactive Parameters

The `params` function (for `resource()` / `rxResource()`) or the URL function (for `httpResource()`) runs in a reactive context. Signal reads inside it become dependencies. When any dependency changes, the resource:

1. Aborts the in-flight request (via `AbortSignal`)
2. Runs the loader with new parameters
3. Transitions to `'loading'` status

If the params function returns `undefined`, the loader does not run and the status becomes `'idle'`. This is useful for conditional fetching — do not fetch until a required parameter is available.

### Cancellation with AbortSignal

The loader function receives an `abortSignal` parameter. When the resource cancels a request (because params changed or the component was destroyed), this signal fires. Pass it to `fetch()` or any cancellable API:

```typescript
resource({
  params: () => ({ id: this.botId() }),
  loader: ({ params, abortSignal }) =>
    fetch(`/api/bots/${params.id}`, { signal: abortSignal }).then((r) => r.json()),
});
```

### Local Updates with set() and update()

Resources are writable. You can optimistically update the value without re-fetching:

```typescript
botResource.update((current) =>
  current ? { ...current, name: 'Updated Bot' } : current
);
```

This transitions the status to `'local'`. The next params change or `reload()` call overwrites the local value with fresh data.

## Implementation

### httpResource — Simple GET Request

```typescript
// libs/shared/data-access-bot/src/lib/bot-detail.store.ts
import { Injectable, signal, computed } from '@angular/core';
import { httpResource } from '@angular/common/http';

export interface Bot {
  id: string;
  name: string;
  status: 'active' | 'paused' | 'archived';
  tenantId: string;
}

@Injectable()
export class BotDetailStore {
  readonly botId = signal<string | undefined>(undefined);

  /** httpResource: reactive GET that re-fetches when botId changes */
  readonly botResource = httpResource<Bot>(() =>
    this.botId() ? `/api/bots/${this.botId()}` : undefined
  );

  /** Convenience signals derived from the resource */
  readonly bot = computed(() => this.botResource.value());
  readonly loading = computed(() => this.botResource.isLoading());
  readonly error = computed(() => this.botResource.error());

  selectBot(id: string): void {
    this.botId.set(id);
  }

  refresh(): void {
    this.botResource.reload();
  }
}
```

When `botId` is `undefined`, the URL function returns `undefined` and the resource stays `'idle'`. When `botId` is set, the resource fetches `/api/bots/{id}`. If `botId` changes while a request is in flight, the previous request is cancelled.

### httpResource — Request with Headers and Params

```typescript
// libs/analytics/data-access/src/lib/analytics.store.ts
import { Injectable, signal, computed, inject } from '@angular/core';
import { httpResource } from '@angular/common/http';
import { BRAND_TOKEN } from '@mfe/shared/types';

interface AnalyticsData {
  totalConversations: number;
  activeUsers: number;
  avgResponseTime: number;
}

@Injectable()
export class AnalyticsStore {
  private readonly brand = inject(BRAND_TOKEN);
  readonly botId = signal<string | undefined>(undefined);
  readonly dateRange = signal<'7d' | '30d' | '90d'>('7d');

  readonly analyticsResource = httpResource<AnalyticsData>(() => {
    const id = this.botId();
    if (!id) return undefined;

    return {
      url: `/api/analytics/${id}`,
      params: { range: this.dateRange() },
      headers: { 'X-Brand': this.brand().id },
    };
  });

  readonly data = computed(() => this.analyticsResource.value());
  readonly isLoading = computed(() => this.analyticsResource.isLoading());

  setDateRange(range: '7d' | '30d' | '90d'): void {
    this.dateRange.set(range);
    // No manual re-fetch needed — httpResource reacts to dateRange change
  }
}
```

### resource() — Custom Loader with Native Fetch

```typescript
// libs/shared/data-access-bot/src/lib/bot-conversations.store.ts
import { Injectable, signal, computed } from '@angular/core';
import { resource } from '@angular/core';

interface Conversation {
  id: string;
  userId: string;
  lastMessage: string;
  timestamp: number;
}

@Injectable()
export class BotConversationsStore {
  readonly botId = signal<string | undefined>(undefined);
  readonly page = signal(0);

  readonly conversationsResource = resource({
    params: () => {
      const id = this.botId();
      if (!id) return undefined;
      return { id, page: this.page() };
    },
    loader: async ({ params, abortSignal }) => {
      const response = await fetch(
        `/api/bots/${params.id}/conversations?page=${params.page}&limit=20`,
        { signal: abortSignal }
      );
      if (!response.ok) {
        throw new Error(`Failed to load conversations: ${response.status}`);
      }
      return response.json() as Promise<Conversation[]>;
    },
  });

  readonly conversations = computed(() => this.conversationsResource.value() ?? []);
  readonly loading = computed(() => this.conversationsResource.isLoading());
}
```

### rxResource() — Observable-Based Loader

```typescript
// libs/shared/data-access-bot/src/lib/bot-search.store.ts
import { Injectable, signal, computed, inject } from '@angular/core';
import { rxResource } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';
import { retry, map } from 'rxjs';

interface BotSearchResult {
  id: string;
  name: string;
  score: number;
}

@Injectable()
export class BotSearchStore {
  private readonly http = inject(HttpClient);

  readonly query = signal('');

  readonly searchResource = rxResource({
    params: () => {
      const q = this.query();
      return q.length >= 2 ? { q } : undefined;
    },
    loader: ({ params }) =>
      this.http.get<BotSearchResult[]>('/api/bots/search', {
        params: { q: params.q },
      }).pipe(
        retry({ count: 2, delay: 1000 }),
        map((results) => results.sort((a, b) => b.score - a.score))
      ),
  });

  readonly results = computed(() => this.searchResource.value() ?? []);
  readonly isSearching = computed(() => this.searchResource.isLoading());
}
```

`rxResource` is ideal when you need RxJS operators like `retry`, `debounceTime`, or `switchMap` in the loader pipeline. The loader returns an Observable; the resource subscribes, cancels on params change, and populates signals.

### Template Usage

```typescript
// apps/remote-analytics/src/app/dashboard/dashboard.component.ts
import { Component, ChangeDetectionStrategy, inject } from '@angular/core';
import { AnalyticsStore } from '@mfe/analytics/data-access';

@Component({
  selector: 'mfe-dashboard',
  changeDetection: ChangeDetectionStrategy.OnPush,
  providers: [AnalyticsStore],
  template: `
    @if (store.analyticsResource.hasValue()) {
      <div class="metrics">
        <mfe-metric label="Conversations" [value]="store.data()!.totalConversations" />
        <mfe-metric label="Active Users" [value]="store.data()!.activeUsers" />
        <mfe-metric label="Avg Response" [value]="store.data()!.avgResponseTime" unit="ms" />
      </div>
    } @else if (store.analyticsResource.error()) {
      <div class="error" role="alert">
        Failed to load analytics.
        <button (click)="store.analyticsResource.reload()">Retry</button>
      </div>
    } @else if (store.isLoading()) {
      <div class="skeleton" aria-busy="true">Loading analytics...</div>
    }

    <div class="controls">
      <select (change)="store.setDateRange(asRange($event))">
        <option value="7d">Last 7 days</option>
        <option value="30d">Last 30 days</option>
        <option value="90d">Last 90 days</option>
      </select>
    </div>
  `,
})
export class DashboardComponent {
  readonly store = inject(AnalyticsStore);

  asRange(event: Event): '7d' | '30d' | '90d' {
    return (event.target as HTMLSelectElement).value as '7d' | '30d' | '90d';
  }
}
```

The `hasValue()` check acts as a type guard — after it passes, `value()` is guaranteed to be non-null.

## NX Monorepo Integration

Resources live in data-access libraries following NX conventions:

```
libs/
├── shared/
│   └── data-access-bot/
│       ├── src/
│       │   ├── lib/
│       │   │   ├── bot-detail.store.ts         ← httpResource
│       │   │   ├── bot-conversations.store.ts  ← resource()
│       │   │   └── bot-search.store.ts         ← rxResource()
│       │   └── index.ts
│       └── project.json
├── analytics/
│   └── data-access/
│       ├── src/
│       │   ├── lib/
│       │   │   └── analytics.store.ts          ← httpResource with params
│       │   └── index.ts
│       └── project.json
```

Generate a data-access library:

```bash
nx g @nx/angular:library analytics-data-access \
  --directory=libs/analytics/data-access \
  --tags="scope:analytics,type:data-access" \
  --skipModule
```

Resources require `provideHttpClient()` in the application config (for `httpResource` and `rxResource` with `HttpClient`):

```typescript
// apps/remote-analytics/src/app/remote.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors, withFetch } from '@angular/common/http';
import { provideZonelessChangeDetection } from '@angular/core';
import { authInterceptor } from '@mfe/shared/auth';

export const remoteConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),
    provideHttpClient(withFetch(), withInterceptors([authInterceptor])),
  ],
};
```

## Multi-Brand Considerations

Resources include brand context through interceptors or explicit headers:

**Brand header via httpResource** — pass the brand ID in request options:

```typescript
readonly botsResource = httpResource<Bot[]>(() => ({
  url: '/api/bots',
  headers: { 'X-Brand': this.brand().id },
}));
```

For WideBot, the header sends `X-Brand: widebot`. For Hulul, `X-Brand: hulul`. For AQL, `X-Brand: aql`. The API returns brand-scoped data.

**Brand via interceptor** — a shared `HttpInterceptorFn` adds the brand header to all requests, so `httpResource` calls do not need to include it explicitly:

```typescript
// libs/shared/auth/src/lib/brand.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { BRAND_TOKEN } from '@mfe/shared/types';

export const brandInterceptor: HttpInterceptorFn = (req, next) => {
  const brand = inject(BRAND_TOKEN);
  const cloned = req.clone({
    setHeaders: { 'X-Brand': brand().id },
  });
  return next(cloned);
};
```

With the interceptor registered, all `httpResource` calls automatically include the brand header regardless of which remote initiates the request.

**Tenant-scoped resources** — resources that include `/:botId/` in the URL path are inherently tenant-scoped since each bot belongs to a tenant. The `botId` signal from the route drives the resource's params:

```typescript
readonly botId = signal<string | undefined>(undefined);
readonly settingsResource = httpResource<BotSettings>(() =>
  this.botId() ? `/api/bots/${this.botId()}/settings` : undefined
);
```

## Common Pitfalls

**1. Using `httpResource` for mutations (POST, PUT, DELETE)**

`httpResource` is designed for data fetching (GET requests). It re-executes the request whenever its dependencies change — not the behaviour you want for a mutation:

```typescript
// Wrong — creates a POST that fires whenever formData changes
const saveResource = httpResource(() => ({
  url: '/api/bots',
  method: 'POST',
  body: this.formData(),
}));

// Correct — use HttpClient directly for mutations
save(): void {
  this.http.post('/api/bots', this.formData()).subscribe({
    next: () => this.botsResource.reload(),
    error: (err) => this.error.set(err.message),
  });
}
```

**2. Not returning `undefined` from params to prevent premature fetching**

When a required parameter is not yet available, the resource fires with incomplete params:

```typescript
// Wrong — fetches with undefined botId, causing a 404
readonly botResource = httpResource<Bot>(
  () => `/api/bots/${this.botId()}`
);

// Correct — return undefined to keep resource in 'idle' state
readonly botResource = httpResource<Bot>(() =>
  this.botId() ? `/api/bots/${this.botId()}` : undefined
);
```

When the URL function returns `undefined`, the resource transitions to `'idle'` and the loader does not execute.

**3. Reading `value()` without checking `hasValue()`**

During loading or error states, `value()` is `undefined`. Accessing properties on it throws:

```typescript
// Wrong — crashes during loading
readonly botName = computed(() => this.botResource.value().name);

// Correct — guard with hasValue()
readonly botName = computed(() =>
  this.botResource.hasValue() ? this.botResource.value().name : ''
);
```

**4. Creating a resource in a service without an injection context**

`httpResource()` needs an injection context to access `HttpClient`. Creating it outside a constructor or `inject()` call fails:

```typescript
// Wrong — no injection context
initResource(): void {
  this.res = httpResource(() => `/api/data`); // Error
}

// Correct — create in field initializer or constructor
readonly res = httpResource(() => `/api/data`);
```

**5. Ignoring the `'reloading'` state for better UX**

When calling `reload()`, the status is `'reloading'` (not `'loading'`), and the previous value remains available. Treating both states the same way causes the UI to flash empty:

```typescript
// Wrong — shows spinner on reload, hiding existing data
@if (resource.isLoading()) {
  <spinner />
} @else if (resource.hasValue()) {
  <data-view [data]="resource.value()" />
}

// Correct — show data with a subtle indicator during reload
@if (resource.hasValue()) {
  <data-view [data]="resource.value()" />
  @if (resource.status() === 'reloading') {
    <small class="refreshing">Refreshing...</small>
  }
} @else if (resource.isLoading()) {
  <spinner />
} @else if (resource.error()) {
  <error-message />
}
```

## Advanced Patterns

### Combining httpResource with linkedSignal for Pagination

```typescript
import { Injectable, signal, computed, linkedSignal } from '@angular/core';
import { httpResource } from '@angular/common/http';

interface PagedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
}

@Injectable()
export class BotListStore {
  readonly filter = signal<'all' | 'active' | 'paused'>('all');
  readonly page = linkedSignal({ source: this.filter, computation: () => 0 });
  readonly pageSize = signal(20);

  readonly botsResource = httpResource<PagedResponse<Bot>>(() => ({
    url: '/api/bots',
    params: {
      status: this.filter() === 'all' ? '' : this.filter(),
      page: String(this.page()),
      limit: String(this.pageSize()),
    },
  }));

  readonly bots = computed(() => this.botsResource.value()?.items ?? []);
  readonly totalPages = computed(() => {
    const resp = this.botsResource.value();
    return resp ? Math.ceil(resp.total / resp.pageSize) : 0;
  });

  nextPage(): void {
    this.page.update((p) => Math.min(p + 1, this.totalPages() - 1));
  }

  prevPage(): void {
    this.page.update((p) => Math.max(p - 1, 0));
  }
}
```

The `page` linkedSignal resets to 0 when the filter changes. Both `filter` and `page` are dependencies of `httpResource`, so changing either triggers a new fetch.

### Response Validation with Zod

```typescript
import { httpResource } from '@angular/common/http';
import { z } from 'zod';

const BotSchema = z.object({
  id: z.string(),
  name: z.string(),
  status: z.enum(['active', 'paused', 'archived']),
  createdAt: z.string().datetime(),
});

type Bot = z.infer<typeof BotSchema>;

const BotListSchema = z.array(BotSchema);

@Injectable()
export class ValidatedBotStore {
  readonly botsResource = httpResource<Bot[]>(() => '/api/bots', {
    parse: BotListSchema.parse,
  });
}
```

The `parse` option validates the raw JSON response. If the API returns unexpected data, the resource transitions to `'error'` with a Zod validation error.

### Optimistic Updates with set()

```typescript
@Injectable()
export class BotSettingsStore {
  readonly botId = signal<string | undefined>(undefined);
  private readonly http = inject(HttpClient);

  readonly settingsResource = httpResource<BotSettings>(() =>
    this.botId() ? `/api/bots/${this.botId()}/settings` : undefined
  );

  updateName(name: string): void {
    const current = this.settingsResource.value();
    if (!current) return;

    // Optimistically update the UI
    this.settingsResource.set({ ...current, name });

    // Persist to server
    this.http
      .patch(`/api/bots/${this.botId()}/settings`, { name })
      .subscribe({
        error: () => {
          // Revert on failure
          this.settingsResource.set(current);
        },
      });
  }
}
```

## Testing

```typescript
// libs/shared/data-access-bot/src/lib/bot-detail.store.spec.ts
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { provideHttpClientTesting, HttpTestingController } from '@angular/common/http/testing';
import { provideZonelessChangeDetection } from '@angular/core';
import { describe, it, expect, beforeEach } from 'vitest';
import { BotDetailStore, Bot } from './bot-detail.store';

describe('BotDetailStore', () => {
  let store: BotDetailStore;
  let httpTesting: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideZonelessChangeDetection(),
        provideHttpClient(),
        provideHttpClientTesting(),
        BotDetailStore,
      ],
    });

    store = TestBed.inject(BotDetailStore);
    httpTesting = TestBed.inject(HttpTestingController);
  });

  it('stays idle when botId is undefined', () => {
    expect(store.botResource.status()).toBe('idle');
    expect(store.bot()).toBeUndefined();
  });

  it('fetches bot when botId is set', () => {
    const mockBot: Bot = {
      id: 'bot-1',
      name: 'Support Bot',
      status: 'active',
      tenantId: 'tenant-1',
    };

    store.selectBot('bot-1');
    TestBed.flushEffects();

    const req = httpTesting.expectOne('/api/bots/bot-1');
    expect(req.request.method).toBe('GET');
    req.flush(mockBot);

    expect(store.botResource.status()).toBe('resolved');
    expect(store.bot()?.name).toBe('Support Bot');
  });

  it('cancels previous request on botId change', () => {
    store.selectBot('bot-1');
    TestBed.flushEffects();

    store.selectBot('bot-2');
    TestBed.flushEffects();

    const requests = httpTesting.match((r) => r.url.startsWith('/api/bots/'));
    expect(requests.length).toBe(2);
    expect(requests[1].request.url).toBe('/api/bots/bot-2');
  });

  it('transitions to error on failed request', () => {
    store.selectBot('bot-1');
    TestBed.flushEffects();

    const req = httpTesting.expectOne('/api/bots/bot-1');
    req.flush('Not found', { status: 404, statusText: 'Not Found' });

    expect(store.botResource.status()).toBe('error');
    expect(store.error()).toBeTruthy();
  });
});
```

Run:

```bash
nx test shared-data-access-bot
```

## Related Topics

- [25. signal(), computed(), effect()](./025-signal-computed-effect.md) — the core primitives that resources build on
- [29. linkedSignal()](./029-linkedsignal.md) — resettable state commonly combined with resources for pagination
- [35. inject(), DestroyRef, takeUntilDestroyed()](./035-inject-destroyref-takeuntildestroyed.md) — injection context required by resource creation
- [26. untracked()](./026-untracked.md) — escaping tracking in resource params functions
- [27. input(), output(), model()](./027-input-output-model.md) — signal inputs that drive resource parameters
