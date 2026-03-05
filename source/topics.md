# MFE with NX Monorepo + Angular 21 — Topic Reference

**Stack:** Angular 21 · NX 22 · Module Federation (Webpack / Rspack) · Native Federation · Storybook 10 · Vitest · Playwright
**32 domains · 401 topics**

---

## 1. NX 22 Workspace

1. Workspace structure: `apps/`, `libs/`, `nx.json`, `project.json`, `tsconfig.base.json`
2. Project graph and dependency tracking
3. Inferred tasks — automatic target detection without explicit config
4. Task pipelines: `dependsOn`, `inputs`, `outputs`, `namedInputs`
5. `nx affected` — running only impacted tasks on a code change
6. Continuous tasks — long-lived tasks with `dependsOn` pipelines (NX 21+)
7. Terminal UI (TUI) — multi-task log viewer introduced in NX 21
8. Local DB cache — NX 22 default (replaces legacy file cache)
9. NX Cloud — remote distributed cache, workspace token setup
10. NX Agents — distributing CI task execution across ephemeral machines
11. Built-in executors: `@nx/angular:build`, `@nx/webpack:webpack`, `@nx/esbuild:esbuild`, `@nx/rspack`
12. Bundler selection per app — esbuild (Angular 21 default), Webpack (MF legacy), Rspack (NX MF default) configured in `project.json`
13. Custom executors and generators
14. Crystal plugin system — inference API for smart custom plugins
15. Module boundary rules — NX tags + `@nx/eslint-plugin` enforcement
16. `nx release` — semantic versioning, changelog, and npm publish
17. TypeScript Project References — NX 22 default for monorepo TS resolution
18. `nx migrate` — automated migration between NX versions
19. Migrate UI in NX Console — visual migration workflow (NX 21+)
20. `nx graph` — interactive dependency explorer
21. `nx import` — importing existing projects into an NX workspace
22. `nx sync` — keeping generated configs in sync (tsconfig, eslint)
23. NX Console VS Code / JetBrains plugin — CI integration and fix suggestions

---

## 2. Angular 21 Core

24. Standalone components — fully NgModule-free architecture
25. `signal()`, `computed()`, `effect()` — reactive primitives
26. `untracked()` — escaping signal tracking inside computeds and effects
27. `input()`, `output()`, `model()` — signal-based component API
28. `viewChild()`, `viewChildren()`, `contentChild()`, `contentChildren()` — signal queries
29. `linkedSignal()` — derived writable signal that resets on source change
30. `resource()`, `rxResource()`, `httpResource()` — async signal-native data loading
31. `@if`, `@else if`, `@for` (with `track`), `@switch`, `@empty` — built-in control flow
32. `@defer` — lazy rendering with `on idle`, `on viewport`, `on interaction`, `when`
33. `@defer` sub-blocks: `@placeholder`, `@loading`, `@error`
34. `@let` — template-local variable declaration
35. `inject()`, `DestroyRef`, `takeUntilDestroyed()`, `runInInjectionContext()`
36. `EnvironmentInjector` — running code in an injection context outside the component tree
37. `provideRouter()`, `provideHttpClient()` — functional bootstrap (no NgModule)
38. Functional guards: `CanActivateFn`, `CanMatchFn`, `CanDeactivateFn` — `CanLoadFn` is removed, use `CanMatchFn`
39. Functional resolvers: `ResolveFn<T>`
40. Functional interceptors: `HttpInterceptorFn` with `withInterceptors([fn])` — avoid legacy `withInterceptorsFromDi()`
41. `provideZonelessChangeDetection()` — stable since v20.2; `provideExperimentalZonelessChangeDetection()` is deprecated
42. Zoneless as Angular 21 default — new apps exclude zone.js; `onpush_zoneless_migration` schematic
43. Zone.js migration path — handling third-party libraries that still patch Zone in a zoneless app
44. `toSignal()` and `toObservable()` — RxJS / signal interop
45. `afterRender()`, `afterNextRender()` — post-render DOM hooks
46. `@angular/aria` — developer preview: headless WAI-ARIA directive patterns
47. `Router.currentNavigation` signal — `Router.getCurrentNavigation()` is deprecated
48. Built-in HMR — component reload without full page refresh (Angular 19+)

---

## 3. MFE Architecture Patterns

49. Shell / orchestrator responsibilities: routing, auth, layout, global state
50. What the shell must NOT own — anti-patterns
51. When NOT to use MFE — team size threshold, complexity overhead, and over-engineering risk for smaller products
52. Vertical slice decomposition — one MFE per bounded context
53. Page-level vs widget-level federation — granularity decision framework
54. Independent deployability — contract checklist before shipping a remote
55. Remote version contract enforcement — versioned interface contracts, schema validation on load, and rollback triggers
56. Strangler Fig migration — replacing a monolith incrementally
57. Orchestration vs choreography — centralized shell vs event-driven autonomy
58. Feature flags per MFE — OpenFeature standard (LaunchDarkly, Unleash)
59. Multi-framework MFEs — React/Vue remote inside Angular shell
60. Micro-frontend composition at the CDN edge (ESI pattern)
61. MFE versioning — shipping breaking interface changes without cross-team lock-step

---

## 4. Module Federation — Webpack and Rspack

62. Core concepts: host, remote, `exposes`, `remotes`, `shared`
63. `ModuleFederationPlugin` configuration in `webpack.config.ts`
64. `withModuleFederation()` — NX Angular-aware wrapper
65. Static vs dynamic remotes — `loadRemoteModule()` at runtime
66. `manifest.json` pattern — environment-specific remote URL registry
67. `shareAll()` vs fine-grained `shared` config
68. Shared dep options: `singleton`, `eager`, `requiredVersion`, `strictVersion`
69. Version mismatch resolution strategies
70. `@module-federation/enhanced` — MF 2.0 runtime API for Webpack
71. MF 2.0 runtime plugins: `init`, `beforeInit`, `resolve`, `load` hooks
72. `@module-federation/typescript` — federated types for cross-remote type safety
73. Remote entry file anatomy: chunk graph, shared scope init
74. Chunk naming to prevent hash collisions across remotes
75. `@nx/angular:federate-module` generator
76. Rspack vs Webpack MF — build speed, ESM output, and NX integration trade-offs
77. `@nx/rspack-angular` — Angular Rspack build support (NX default for new MFE workspaces)
78. `NxModuleFederationPlugin` — Rspack plugin for NX workspaces
79. `NxModuleFederationDevServerPlugin` and `NxModuleFederationSSRDevServerPlugin`
80. Continuous tasks + Rspack MF — `nx serve remote` serving shell automatically
81. ESM output support with Rspack MF + Angular

---

## 5. Native Federation

82. Native Federation vs Webpack/Rspack MF — esbuild, import maps, trade-offs
83. `@angular-architects/native-federation` setup and NX integration
84. `initFederation()` and `loadRemoteModule()` API
85. Import maps — browser-native ESM loading mechanism
86. `es-module-shims` — import map polyfill for legacy browsers
87. Native Federation with non-Angular remotes (React, Vue, Vite)
88. Sharing Angular as singleton — the version pitfall and solution

---

## 6. NX Library Architecture

89. Library types: `feature`, `ui`, `data-access`, `util`, `shell`, `types`
90. Domain grouping convention: `libs/<domain>/<type>/`
91. Public API discipline — `index.ts` barrel as the only export surface
92. ESLint module boundary rules — preventing cross-domain layer violations
93. Deciding what becomes shared vs stays local — the "three strikes" rule
94. Circular dependency prevention — `import/no-cycle` + NX boundary rules
95. `buildable` vs `publishable` libraries — incremental compilation vs npm-ready output
96. Secondary entry points — `@scope/lib/testing` harnesses without polluting the main bundle
97. Lazy-loaded library strategy — `loadChildren` pointing to a lib, not only a remote
98. Library versioning within the monorepo — when to version a shared lib vs rely on monorepo consistency

---

## 7. Shell Bootstrap and Initialization

99. Shell bootstrap sequence — ordered init chain: env config → brand resolution → auth check → tenant resolution → permission matrix → remote activation
100. `APP_INITIALIZER` ordering and dependency chaining — executing initializers in the correct sequence with `multi: true`
101. Synchronous brand fallback — resolving brand from a bundled hostname map before any network call; the API call is validation only, never the primary resolution path
102. Bootstrap timeout strategy — per-phase timeout with defined fallback behavior and error reporting
103. Initialization `ReadyState` signal — remotes subscribe before first render to prevent premature slot activation
104. Race condition guard — concurrent remote init calls to the shared signal store require an initialization lock pattern
105. Blank screen prevention — shell skeleton rendered immediately, before any `APP_INITIALIZER` completes
106. Bootstrap failure recovery — defined behavior for when env config, brand, or auth phase fails: offline mode, redirect, or error page

---

## 8. Design System and Tokens

107. Design token three-layer hierarchy: primitive → semantic → component
108. CSS custom properties as the runtime token delivery mechanism
109. `data-brand` + `data-theme` attribute-driven runtime token switching
110. Multi-brand token sets — isolated token files merged via SCSS maps
111. Dark/light mode — `prefers-color-scheme` + manual signal override
112. Fluid typography with `clamp()` and token-driven scale
113. 8-point spacing grid — `--space-*` vs `--gap-*` separation
114. Style Dictionary v4 — transforms, formatters, multi-platform output
115. Figma Variables → Style Dictionary → CSS/SCSS/JSON pipeline
116. Tailwind CSS v4 in NX — CSS-first config (`@import "tailwindcss"`), shared presets
117. RTL/LTR support — logical CSS properties, Angular CDK `Directionality`
118. Motion tokens: `--duration-*`, `--easing-*` for consistent animation timing
119. `prefers-reduced-motion` — disabling animations at OS-level (a11y requirement)
120. Animations: `animate.enter` / `animate.leave` + native CSS — `@angular/animations` package is deprecated (v20.2, removed v23)
121. `@starting-style` — initial styles for DOM-entering elements (replaces `:enter` DSL)
122. CSS isolation strategy per remote — Shadow DOM, CSS Modules, BEM namespacing, `ViewEncapsulation.ShadowDom` trade-offs
123. Global style leakage prevention — scoping reset/normalize CSS to shell only; remote root element scoping
124. Remote CSS namespace convention — `[data-mfe="feature-name"]` root attribute scoping per remote
125. `ViewEncapsulation` at the remote boundary — trade-offs of `None` vs `Emulated` vs `ShadowDom` for federated components
126. CSS custom property inheritance across Shadow DOM boundaries — using `@property` and inheritance rules

---

## 9. Angular CDK

127. `OverlayModule` — positioning engine, scroll strategies, backdrop
128. `Portal` + `PortalOutlet` — projecting components/templates into arbitrary DOM
129. `FocusTrap` + `FocusMonitor` — keyboard focus management for overlays
130. `CdkListbox` / `CdkCombobox` — accessible custom select and autocomplete
131. `CdkMenu` / `CdkMenuBar` — accessible navigation and context menus
132. `CdkVirtualScrollViewport` — virtual scrolling for large lists
133. `DragDropModule` — sortable lists, kanban, multi-container drag-and-drop
134. Compound component pattern — parent/child coordination via `contentChildren()` + signals

---

## 10. Routing Across MFEs

135. Shell route config with `loadChildren` pointing to a remote's routes array
136. `loadRemoteModule()` inside `loadComponent` and `loadChildren`
137. Route guards split — shell owns auth, remote owns feature permission (`CanMatchFn`)
138. Deep linking into a remote — direct URL entry without pre-loading
139. Single `Router` instance — remotes must use the shell's router
140. `TitleStrategy` — dynamic page title across shell and remote routes
141. `ViewportScroller` + `scrollPositionRestoration`
142. Auxiliary routes — named outlets for side sheets and drawers
143. `Router.currentNavigation` signal — replaces deprecated `getCurrentNavigation()`
144. Router events for shell-level loading indicators and analytics
145. Route-based feature flag gating — `CanMatchFn` reading a feature flag signal before activating a remote route
146. Shell-owned vs remote-owned 404 handling — wildcard fallback strategy per layer
147. Lazy route preloading across MFE boundaries — custom `PreloadingStrategy` per remote
148. `withComponentInputBinding()` — binding route params directly to signal `input()` in federated components
149. Per-remote route error boundary — catching chunk load failures and showing inline fallback
150. NgRx Router Store (`@ngrx/router-store`) — serializing router state for cross-MFE tracking and time-travel debugging
151. Breadcrumb reconstruction across MFE route boundaries via shared breadcrumb signal

---

## 11. Authentication and Authorization

152. Centralized auth in shell — token storage strategy (memory vs `sessionStorage`)
153. Passing auth context to remotes via shared singleton service
154. `angular-auth-oidc-client` v21 — OpenID Foundation certified, standalone-ready
155. PKCE flow (Proof Key for Code Exchange) — mandatory for browser SPAs
156. Silent token refresh — single coordinated refresh across all remotes
157. Role-based route guards using shell-provided permissions signal
158. Fine-grained numeric permission model per MFE domain
159. Session expiry broadcast — shell signals logout, all remotes clear and redirect
160. Multi-tenant auth — resolving tenant from hostname before any remote loads
161. Token storage security — `httpOnly` cookies vs in-memory (never `localStorage` for tokens)
162. Refresh token rotation — server-side reuse detection

---

## 12. State Management

163. Signals-first state — `signal()` + `computed()` as a zero-dependency store
164. NgRx Signals Store — `signalStore()`, `withState()`, `withMethods()`, `withComputed()`
165. NgRx Signals Store `withEntities()` — normalized entity collections
166. NgRx Signals Store custom features — `signalStoreFeature()` for reusable mixins
167. NgRx Component Store — local state scoped to a component tree
168. State isolation — each MFE owns its domain slice; shell owns global slice only
169. Cross-MFE state sync — shared signals via singleton service
170. Optimistic updates — apply → confirm / rollback pattern
171. State persistence — `localStorage` adapter with `effect()` sync

---

## 13. Forms

172. Typed Reactive Forms — `FormControl<T>`, `NonNullableFormBuilder`
173. Signal integration with Reactive Forms — `toSignal(form.valueChanges)`
174. Signal Forms (`@angular/forms/signals`) — experimental Angular 21 API: `form()`, `Field` directive, signal-based validation
175. Cross-field validators — `ValidatorFn` at group level
176. Async validators — `AsyncValidatorFn` with debounce for server-side checks
177. Dynamic forms — building `FormGroup` from server-driven JSON schema
178. `ControlValueAccessor` — building reusable composite form controls
179. Multi-step wizard forms — state persistence across routes
180. Large form performance — `updateOn: 'blur'` / `'submit'`

---

## 14. HTTP and Real-time

181. `provideHttpClient(withInterceptors([...]))` — functional interceptor registration
182. Interceptor chain design — auth → logging → retry → error → cache order
183. `HttpContext` tokens — per-request metadata without coupling
184. Backend-for-Frontend (BFF) pattern — one BFF per MFE domain for contract isolation and query aggregation
185. OpenAPI codegen — `@openapitools/openapi-generator-cli` for typed services
186. `httpResource()` — signal-native HTTP with loading/error states
187. GraphQL with `apollo-angular` — query, mutation, subscription standalone setup
188. Apollo Federation — supergraph aligned with MFE domain boundaries
189. WebSockets — `RxWebsocketSubject` with reconnection logic
190. SignalR (`@microsoft/signalr`) — real-time server push
191. Server-Sent Events (SSE) — `EventSource` as RxJS Observable
192. Request cancellation — `AbortController` + `takeUntilDestroyed()`
193. `Cache-Control` strategy per resource type — API responses vs remote entry files vs static assets
194. Stale-while-revalidate for remote entry files — background refresh without blocking navigation
195. Cache invalidation coordination — busting shared cache entries when a remote deploys a new version

---

## 15. Cross-MFE Communication

196. Typed event bus — `EventBus<T>` service with per-event `Subject<T>` channels
197. Custom DOM events — `CustomEvent` with typed `detail` payload
198. Angular signals as shared reactive state across shell and remotes
199. URL / query params — the most durable cross-MFE communication channel
200. `BroadcastChannel` API — cross-tab, cross-worker state sync
201. Shell context provider — auth, locale, theme, tenant signals injected into remotes
202. `postMessage` — sandboxed iframe-based legacy MFE communication
203. Shell service contract — `InjectionToken<ServiceInterface>` in a shared `types` lib, never a direct import from the shell app
204. Service locator anti-pattern — why direct shell service import from a remote breaks independent deployability
205. Singleton enforcement in shared scope — ensuring one service instance across the module federation shared scope

---

## 16. Performance

206. Shared chunk deduplication — `singleton: true` prevents double-loading Angular
207. Preloading remote entry files — `<link rel="modulepreload">` in shell's `index.html`
208. Bundle analysis — `webpack-bundle-analyzer`, `source-map-explorer`, `esbuild-visualizer`
209. `@defer` for below-the-fold MFE widget loading
210. Signals + `OnPush` = zoneless-compatible minimal-render components
211. `track` in `@for` — identity-based list reconciliation
212. Route-level code splitting inside remote MFEs
213. Core Web Vitals budgets per MFE route — LCP, INP, CLS targets
214. `NgOptimizedImage` — CLS-safe image loading with automatic `srcset`
215. `requestIdleCallback` — deferring non-critical MFE initialization

---

## 17. Storybook 10

216. Storybook 10 — ESM-only, 29% lighter install, Vitest 4 compatible
217. `@nx/storybook` setup and NX affected integration
218. CSF3 — `meta` default export + named story exports (current standard)
219. CSF Factories (preview in v10) — TypeScript-first, type-safe story authoring
220. `sb.mock` — module automocking for isolated component testing (v10)
221. Writing stories for Angular standalone components — no NgModule needed
222. `applicationConfig` decorator — injecting providers into stories
223. `moduleMetadata` decorator — providing directives, pipes, services
224. Args, ArgTypes, Controls — interactive props driven by TypeScript types
225. Actions addon — capturing `output()` events
226. Docs addon — auto-generating API docs from JSDoc and component metadata
227. MDX pages — design system guidelines, token showcases, usage examples
228. Storybook Test widget — running all story tests (interaction, a11y, visual) in one go
229. `play` function — interaction testing with `userEvent` + `within` assertions
230. `@storybook/addon-a11y` — per-story WCAG audit
231. Chromatic — visual regression CI with per-story baselines
232. Storybook composition — embedding multiple Storybook instances (one per MFE team)
233. Tag filtering and exclusion (v10) — hiding experimental or WIP stories from sidebar
234. Multi-brand toolbar — `argType` for `data-brand` / `data-theme` switching

---

## 18. Unit Testing — Vitest (Angular 21 Default)

235. Vitest as Angular 21 stable default — `@angular/build:unit-test` native integration
236. Vitest vs Analog setup (`vitest-analog`) — choosing the right Vitest integration in NX
237. Jest deprecated in Angular 21 (removed v22) — community path: `jest-preset-angular` + NX Jest plugin
238. Karma deprecated since Angular 17 — Vitest migration schematic
239. `TestBed` for standalone components — minimal focused setup
240. Testing `signal()`, `computed()`, `effect()` — `TestBed.flushEffects()`
241. Testing `resource()` / `httpResource()` — loading, resolved, error states
242. `provideHttpClientTesting()` + `HttpTestingController`
243. Testing `HttpInterceptorFn` in isolation
244. Testing functional guards and resolvers with minimal router harness
245. Testing `@defer` blocks — `DeferBlockFixture` API
246. Mocking `loadRemoteModule()` — `vi.mock()` in host integration tests
247. Angular Component Harnesses (`ComponentHarness`) — DOM-resilient UI testing
248. NgRx Signals Store in tests — `patchState()` and mocked `withMethods()`
249. Code coverage — V8 provider (Vitest default) + per-library thresholds in NX
250. Mutation testing with Stryker — validating test suite quality
251. `nx affected --target=test` — test only what changed in CI

---

## 19. E2E Testing — Playwright

252. `@nx/playwright` setup — multi-project workspace config per app
253. Playwright project matrix — Chromium, Firefox, WebKit
254. Page Object Model — `BasePage` + per-feature page objects
255. `storageState` — serializing and reusing authenticated sessions
256. `page.route()` + `page.fulfill()` — API response mocking for deterministic tests
257. Testing across MFE boundaries — deep link entry, back/forward navigation
258. Visual comparison — `expect(page).toHaveScreenshot()` with baselines
259. `@axe-core/playwright` — accessibility audit on critical user flows
260. Playwright in CI — Docker, sharding across NX Agents
261. Trace viewer — replaying full test traces for flaky test debugging
262. Lighthouse CI — `@lhci/cli` for per-route Web Vitals regression
263. `nx affected --target=e2e`

---

## 20. TypeScript at Scale

264. Strict config: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`
265. TypeScript Project References — NX 22 default, speeds up type-checking at scale
266. Shared `tsconfig.base.json` with strict settings inherited by all projects
267. Template type-checking: `strictTemplates`, `strictInputTypes`
268. Utility types for MFE contracts: `DeepReadonly<T>`, `PartialBy<T, K>`, branded types
269. `satisfies` operator — type-checked object literals without widening
270. Discriminated unions for typed cross-MFE event payloads
271. `infer` in conditional types — type-safe response unwrappers for `resource()`
272. Advanced generics in shared component APIs — `<T extends object>` constraints
273. `tsgo` compiler (NX 22 experimental) — next-gen TypeScript compiler integration

---

## 21. RxJS in the Signals Era

274. When RxJS is still the right tool — multicasting, retries, complex orchestration
275. `switchMap` vs `concatMap` vs `exhaustMap` vs `mergeMap` — concurrency guide
276. Error handling — `catchError`, `EMPTY`, `throwError` — never letting streams die silently
277. Error recovery with exponential backoff — `retry({ delay })` for HTTP and WebSocket streams
278. Memory leak patterns in long-lived SPA shells — unreleased subscriptions that survive navigation
279. Subject lifecycle management — `Subject` vs `BehaviorSubject` vs `ReplaySubject` in shell services
280. Debounce vs throttle — `debounceTime` vs `auditTime` vs `throttleTime` in search and autocomplete
281. Custom RxJS operators in shared util libs — typed, tested, reusable
282. `shareReplay(1)` vs `share({ connector: () => new ReplaySubject(1) })`
283. Polling with RxJS — `timer(0, interval).pipe(switchMap(...))` + `takeUntilDestroyed()`
284. Hybrid signal + RxJS patterns — `toSignal` with `shareReplay`, avoiding multiple subscriptions from a single source

---

## 22. Security

285. CSP with Module Federation — `script-src` nonces and remote entry hashes
286. Subresource Integrity (SRI) — `integrity` on federated remote entry scripts
287. CORS per remote — allowing shell origins, environment-specific headers
288. XSS prevention — `DomSanitizer`, `bypassSecurityTrust*` audit
289. CSRF — `httpOnly` cookie + `SameSite=Strict` + double-submit cookie
290. Secrets management — runtime config injection, no secrets in build output
291. `npm audit` / Snyk / Socket.dev in CI pipeline
292. Dependency pinning — `npm ci` / `pnpm install --frozen-lockfile`
293. OWASP Top 10 applied to Angular SPA + MFE
294. Security headers — `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`
295. OWASP ZAP in CI — automated vulnerability scanning on every deploy

---

## 23. Observability

296. Structured logging — JSON format with `correlationId`, `mfeId` per event
297. Frontend logging service in shared lib — levels, remote transport adapter
298. Sentry per MFE — separate DSN, source maps upload, release tracking
299. OpenTelemetry — `@opentelemetry/sdk-trace-web` for distributed traces
300. W3C `traceparent` header propagation from Angular `HttpClient` to BFF
301. RUM (Real User Monitoring) — per MFE route field data
302. Synthetic monitoring — scheduled Playwright tests against production
303. SLOs and error budgets — uptime and latency targets per MFE
304. Core Web Vitals dashboard per MFE — Grafana / Datadog

---

## 24. Error Handling and Resilience

305. Global `ErrorHandler` — catching all unhandled errors, routing to Sentry
306. `@defer @error` block — declarative per-component load failure fallback
307. Circuit breaker for `loadRemoteModule()` — exponential backoff + max retries
308. Graceful degradation — shell renders fully with missing optional remotes
309. Remote health check — shell polls `/health` before loading a remote
310. Error classification — network vs chunk-load vs application errors
311. User-facing error UX patterns — toast vs inline vs full-page error by severity and recoverability
312. Error boundary split — shell-level handler vs per-remote boundary with independent recovery
313. HTTP error recovery by status code — 401 → token refresh, 403 → permission UI, 429 → retry with backoff
314. Dead letter strategy — failed cross-MFE events that could not be delivered are queued and replayed on reconnection

---

## 25. PWA and Offline

315. `@angular/pwa` — `ng add @angular/pwa` in NX app project
316. `ngsw-config.json` — asset groups, data groups, `freshness` vs `performance`
317. `SwUpdate` — `checkForUpdate()`, `activateUpdate()`, version events
318. IndexedDB via `idb` / Dexie.js — local data persistence
319. Background sync — queuing failed mutations and replaying on reconnection
320. Push notifications — Web Push API + `SwPush`
321. PWA in MFE — shell owns the Service Worker, remote assets are cached resources

---

## 26. CI/CD and Deployment

322. `nx affected -t build,test,lint,e2e` in GitHub Actions / Azure DevOps
323. NX Agents — distributing task graph across ephemeral CI runners
324. NX Cloud cache hit rate monitoring and analytics
325. Independent deployment pipelines per MFE
326. Preview deployments — ephemeral environments per PR with dynamic remote URLs
327. `manifest.json` swap — remote URLs swapped per environment at deploy time
328. Blue-green deployment — zero-downtime remote swap
329. Canary release — percentage-based traffic routing to new remote version
330. CDN deployment — remote entry + assets to S3 / Azure Blob / Cloudflare R2
331. Docker multi-stage builds — `node:alpine` build + `nginx:alpine` serve per MFE
332. Rollback — CDN cache purge + manifest rollback in under 60 seconds
333. Automated release notes — conventional commits + `nx release`
334. Infrastructure as Code — Terraform / Bicep for CDN, storage, DNS per MFE

---

## 27. Accessibility

335. Shell-managed focus restoration after MFE route transitions
336. Single `LiveAnnouncer` (Angular CDK) in shell — no duplicate ARIA announcements
337. Skip navigation links — shell-level, pointing to per-MFE main content
338. `CdkTrapFocus` — keyboard focus trap in all modals and drawers
339. Color contrast compliance — WCAG AA per brand token set
340. `@angular/aria` (developer preview) — headless WAI-ARIA: combobox, listbox, tabs
341. Automated a11y in unit tests — `axe-core` + `@axe-core/angular`
342. `@storybook/addon-a11y` — per-story WCAG audit
343. `@axe-core/playwright` — E2E a11y scans on critical flows
344. ARIA roles and landmarks — no duplicate `<main>`, one `<h1>` per composed page

---

## 28. Internationalization

345. Shell-managed locale signal — propagated to all remotes
346. Angular built-in i18n — `$localize` + `ng extract-i18n` for build-time translations
347. `@jsverse/transloco` (formerly `@ngneat/transloco` — use new npm scope) — runtime lazy-loading i18n
348. Transloco in NX — shared `TranslocoLoader`, per-MFE translation scope/namespace
349. RTL layout — `dir="rtl"` on `<html>`, CDK `Directionality`
350. Logical CSS properties — `margin-inline-start`, `padding-block-end` for automatic RTL
351. ICU message format — plural and gender rules via Transloco MessageFormat plugin
352. Locale-aware pipes — date, number, currency per remote using `LOCALE_ID` injection token
353. Switching locale at runtime without full app reload — Transloco `setActiveLang()` + shell signal sync
354. RTL testing strategy in Playwright — `page.evaluate()` setting `dir="rtl"`, visual regression per locale
355. Pseudo-localization in Storybook — detecting hardcoded strings before translation

---

## 29. Multi-Tenancy and Brand Resolution

356. Hostname-to-brand mapping — resolving brand from a bundled hostname map synchronously on app init; the API call is validation only, never the primary resolution path
357. Brand resolution as a blocking `APP_INITIALIZER` — only safe when a synchronous bundled fallback (topic 356) exists; a network-dependent initializer with no fallback causes a blank screen on API failure
358. Brand signal in shell — `signal<Brand>('widebot')` propagated to all remotes via shared service
359. Brand-scoped token injection — loading the correct CSS token set per brand before first render
360. Per-tenant config injection — bot ID from URL segment resolved to tenant config object
361. Tenant signal in shell — `signal<TenantConfig>(...)` shared across all MFE domains
362. Multi-tenant route structure — `/:botId/feature` convention with shell-level route prefix
363. Tenant-scoped feature flags — per-tenant OpenFeature evaluation context
364. Tenant-scoped permissions — role-permission matrix resolved per tenant, not globally
365. Brand-aware component library — components reading brand signal to apply correct token class
366. Brand + tenant isolation in Storybook — toolbar controls for brand, theme, and tenant context
367. Multi-tenant SSR — per-tenant pre-rendering with correct brand tokens and locale

---

## 30. Team Governance

368. CODEOWNERS — per-domain ownership enforced on every PR
369. Architecture Decision Records (ADRs) — `docs/adr/` in monorepo
370. Architecture fitness functions — automated tests for boundary rules, bundle budgets
371. Deprecation strategy — `@deprecated` JSDoc + `no-restricted-imports` ESLint rule
372. Inner-source model — shared lib contributions via PR + lib-owner review
373. Renovate Bot — automated dependency update PRs with `renovate.json`
374. RFC process for cross-team architectural decisions
375. Compodoc — Angular architecture docs from JSDoc and component metadata

---

## 31. Developer Experience

376. `nx run-many -t serve --parallel` — running all MFEs locally at once
377. Port assignment convention — shell 4200, remotes 4201+, Storybook 6006
378. Built-in HMR — instant component reload (Angular 19+)
379. ESLint flat config (`eslint.config.mjs`) — shared base, extended per project
380. Husky + lint-staged — pre-commit hooks on staged files only
381. Conventional Commits + commitlint — enforced format for automated changelogs
382. Custom NX workspace generator — full MFE scaffold in one command
383. `tsconfig.base.json` path aliases — `@<scope>/<domain>/<type>` convention
384. Runtime config injection — `APP_CONFIG` token loaded from `/assets/config.json`
385. `madge` — circular dependency visualization beyond NX graph
386. Angular DevTools — signal graph visualization and change detection profiling
387. Angular MCP Server (stable in v21) — 7 tools for AI-assisted Angular development in Claude Code
388. `tsgo` watch mode — faster incremental type feedback in VS Code with NX 22 experimental integration

---

## 32. Advanced Topics

389. Angular Elements — exporting Angular components as framework-agnostic Web Components
390. Web Components as MFE integration layer — wrapping remotes for non-Angular hosts
391. `<iframe>` sandboxing — `postMessage` protocol, `sandbox` attribute, CSP `frame-src`
392. Full + incremental hydration with SSR — `provideClientHydration()`, `withIncrementalHydration()`
393. SSR with Module Federation — `NxModuleFederationSSRDevServerPlugin`
394. Angular experimental server components — signal hydration
395. Edge-side rendering with MFEs — Cloudflare Workers composition
396. A/B testing at MFE level — swapping `manifest.json` remote URL via feature flag
397. Federated design tokens — publishing token CSS as a standalone federated remote
398. WASM in Angular MFEs — loading WebAssembly in a remote for compute-heavy features
399. Zephyr — cloud-based fast deployments with Module Federation integration
400. Angular Rspack (`@nx/rspack-angular`) — future-facing bundler for Angular MFE builds
401. Cross-remote observability correlation — tracing a user interaction across shell and multiple remote boundaries end-to-end
