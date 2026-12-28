# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/message-simulator.spec.ts >> message simulator — the patient's phone >> a patient called from the console receives the token SMS
- Location: e2e/journeys/message-simulator.spec.ts:16:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: apiRequestContext.fetch: Target page, context or browser has been closed
```

# Page snapshot

```yaml
- generic [ref=f1e1]:
  - generic [ref=f1e3]:
    - banner [ref=f1e4]:
      - generic [ref=f1e5]:
        - paragraph [ref=f1e9] [cursor=pointer]: MedBrains HMS
        - generic [ref=f1e10]:
          - separator [ref=f1e11]
          - button "Search... ⌘K" [ref=f1e12] [cursor=pointer]:
            - generic [ref=f1e13]:
              - paragraph [ref=f1e19]: Search...
              - generic [ref=f1e20]: ⌘K
          - button "Help" [ref=f1e21] [cursor=pointer]
          - button "Notes" [ref=f1e26] [cursor=pointer]
          - button "Notifications" [ref=f1e32] [cursor=pointer]
          - generic [ref=f1e37] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=f1e48] [cursor=pointer]
          - separator [ref=f1e56]
          - generic [ref=f1e57] [cursor=pointer]:
            - generic [ref=f1e58]: E
            - generic [ref=f1e60]:
              - paragraph [ref=f1e61]: E2E Super Admin my735ojt
              - paragraph [ref=f1e62]: super admin
    - navigation [ref=f1e63]:
      - generic [ref=f1e66]:
        - generic [ref=f1e67]:
          - heading "Core" [level=2] [ref=f1e74]
          - link "All apps" [ref=f1e75] [cursor=pointer]:
            - /url: /home
          - separator [ref=f1e83]
        - generic [ref=f1e84]:
          - link [ref=f1e85] [cursor=pointer]:
            - /url: /dashboard
            - generic [aria-hidden] [ref=f1e88]: DB
            - generic [ref=f1e89]: Dashboard
            - button "Add to favourites" [ref=f1e91]
          - link [ref=f1e95] [cursor=pointer]:
            - /url: /approvals
            - generic [ref=f1e101]: Approvals
            - button "Add to favourites" [ref=f1e103]
          - link [ref=f1e107] [cursor=pointer]:
            - /url: /backups
            - generic [aria-hidden] [ref=f1e110]: Bkp
            - generic [ref=f1e111]: Backups & Sync
            - button "Add to favourites" [ref=f1e113]
          - link [ref=f1e117] [cursor=pointer]:
            - /url: /health-pulse
            - generic [aria-hidden] [ref=f1e120]: HP
            - generic [ref=f1e121]: Health Pulse
            - button "Add to favourites" [ref=f1e123]
          - link [ref=f1e127] [cursor=pointer]:
            - /url: /health-intel
            - generic [aria-hidden] [ref=f1e130]: HI
            - generic [ref=f1e131]: Health intelligence
            - button "Add to favourites" [ref=f1e133]
          - link [ref=f1e137] [cursor=pointer]:
            - /url: /order-sets
            - generic [aria-hidden] [ref=f1e140]: OS
            - generic [ref=f1e141]: Order Sets
            - button "Add to favourites" [ref=f1e143]
          - link [ref=f1e147] [cursor=pointer]:
            - /url: /home-healthcare
            - generic [ref=f1e155]: Home healthcare
            - button "Add to favourites" [ref=f1e157]
          - link [ref=f1e161] [cursor=pointer]:
            - /url: /home-visits
            - generic [ref=f1e167]: Home visits
            - button "Add to favourites" [ref=f1e169]
          - link [ref=f1e173] [cursor=pointer]:
            - /url: /care-view
            - generic [aria-hidden] [ref=f1e176]: CV
            - generic [ref=f1e177]: Care View
            - button "Add to favourites" [ref=f1e179]
          - link [ref=f1e183] [cursor=pointer]:
            - /url: /communications
            - generic [aria-hidden] [ref=f1e186]: Com
            - generic [ref=f1e187]: Communications
            - button "Add to favourites" [ref=f1e189]
          - link [ref=f1e193] [cursor=pointer]:
            - /url: /camp
            - generic [aria-hidden] [ref=f1e196]: Cmp
            - generic [ref=f1e197]: Camp Management
            - button "Add to favourites" [ref=f1e199]
          - link [ref=f1e203] [cursor=pointer]:
            - /url: /housekeeping
            - generic [aria-hidden] [ref=f1e206]: HK
            - generic [ref=f1e207]: Housekeeping
            - button "Add to favourites" [ref=f1e209]
          - link [ref=f1e213] [cursor=pointer]:
            - /url: /facilities
            - generic [aria-hidden] [ref=f1e216]: Fac
            - generic [ref=f1e217]: Facilities Management
            - button "Add to favourites" [ref=f1e219]
          - link [ref=f1e223] [cursor=pointer]:
            - /url: /security
            - generic [aria-hidden] [ref=f1e226]: Sec
            - generic [ref=f1e227]: Security
            - button "Add to favourites" [ref=f1e229]
          - link [ref=f1e233] [cursor=pointer]:
            - /url: /security/intelligence
            - generic [ref=f1e239]: Security intelligence
            - button "Add to favourites" [ref=f1e241]
          - link [ref=f1e245] [cursor=pointer]:
            - /url: /security/medbrains-access
            - generic [ref=f1e251]: MedBrains access
            - button "Add to favourites" [ref=f1e253]
          - link [ref=f1e257] [cursor=pointer]:
            - /url: /mrd
            - generic [aria-hidden] [ref=f1e260]: MRD
            - generic [ref=f1e261]: Medical Records
            - button "Add to favourites" [ref=f1e263]
          - link [ref=f1e267] [cursor=pointer]:
            - /url: /clinical-kb
            - generic [aria-hidden] [ref=f1e270]: KB
            - generic [ref=f1e271]: Clinical Knowledge
            - button "Add to favourites" [ref=f1e273]
          - link [ref=f1e277] [cursor=pointer]:
            - /url: /uhi-requests
            - generic [ref=f1e283]: UHI requests
            - button "Add to favourites" [ref=f1e285]
          - link [ref=f1e289] [cursor=pointer]:
            - /url: /marketing
            - generic [ref=f1e296]: Marketing
            - button "Add to favourites" [ref=f1e298]
          - link [ref=f1e302] [cursor=pointer]:
            - /url: /quality
            - generic [aria-hidden] [ref=f1e305]: QA
            - generic [ref=f1e306]: Quality
            - button "Add to favourites" [ref=f1e308]
          - link [ref=f1e312] [cursor=pointer]:
            - /url: /infection-control
            - generic [aria-hidden] [ref=f1e315]: IC
            - generic [ref=f1e316]: Infection Control
            - button "Add to favourites" [ref=f1e318]
          - link [ref=f1e322] [cursor=pointer]:
            - /url: /regulatory
            - generic [aria-hidden] [ref=f1e325]: Reg
            - generic [ref=f1e326]: Regulatory Compliance
            - button "Add to favourites" [ref=f1e328]
          - link [ref=f1e332] [cursor=pointer]:
            - /url: /privacy-compliance
            - generic [aria-hidden] [ref=f1e335]: DP
            - generic [ref=f1e336]: Privacy & CERT-In
            - button "Add to favourites" [ref=f1e338]
          - link [ref=f1e342] [cursor=pointer]:
            - /url: /abdm/dashboard
            - generic [ref=f1e349]: ABDM dashboard
            - button "Add to favourites" [ref=f1e351]
          - link [ref=f1e355] [cursor=pointer]:
            - /url: /audit
            - generic [aria-hidden] [ref=f1e358]: Aud
            - generic [ref=f1e359]: Audit Trail
            - button "Add to favourites" [ref=f1e361]
          - link [ref=f1e365] [cursor=pointer]:
            - /url: /terminology/snomed
            - generic [ref=f1e378]: SNOMED CT
            - button "Add to favourites" [ref=f1e380]
          - link [ref=f1e384] [cursor=pointer]:
            - /url: /occupational-health
            - generic [aria-hidden] [ref=f1e387]: OH
            - generic [ref=f1e388]: Occupational Health
            - button "Add to favourites" [ref=f1e390]
        - generic [ref=f1e394]:
          - separator [ref=f1e395]
          - generic [ref=f1e396]:
            - button "Admin" [expanded] [ref=f1e397] [cursor=pointer]:
              - generic [aria-hidden] [ref=f1e400]: Usr
            - generic [ref=f1e406]:
              - link "Users" [ref=f1e407] [cursor=pointer]:
                - /url: /admin/users
                - generic [aria-hidden] [ref=f1e410]: Usr
              - link "Doctors" [ref=f1e412] [cursor=pointer]:
                - /url: /admin/doctors
                - generic [aria-hidden] [ref=f1e415]: Doc
              - link "Roles & Permissions" [ref=f1e417] [cursor=pointer]:
                - /url: /admin/roles
                - generic [aria-hidden] [ref=f1e420]: Rol
              - link "Access Groups" [ref=f1e422] [cursor=pointer]:
                - /url: /admin/groups
                - generic [aria-hidden] [ref=f1e425]: Grp
              - link "Setup Center" [ref=f1e427] [cursor=pointer]:
                - /url: /setup
                - generic [aria-hidden] [ref=f1e430]: Set
              - link "Kernel" [ref=f1e432] [cursor=pointer]:
                - /url: /admin/kernel
              - link "Settings" [ref=f1e439] [cursor=pointer]:
                - /url: /admin/settings
                - generic [aria-hidden] [ref=f1e442]: Cfg
              - link "Document Templates" [ref=f1e444] [cursor=pointer]:
                - /url: /admin/document-templates
                - generic [aria-hidden] [ref=f1e447]: DT
              - link "Test cycles" [ref=f1e449] [cursor=pointer]:
                - /url: /admin/test-cycles
              - link "Documents & Printing" [ref=f1e456] [cursor=pointer]:
                - /url: /admin/documents
                - generic [aria-hidden] [ref=f1e459]: Dcs
              - link "Message Simulator" [ref=f1e461] [cursor=pointer]:
                - /url: /admin/message-simulator
              - link "Queues" [ref=f1e469] [cursor=pointer]:
                - /url: /admin/queues
              - link "Import history" [ref=f1e476] [cursor=pointer]:
                - /url: /admin/history-import
              - link "Doctor Schedules" [ref=f1e483] [cursor=pointer]:
                - /url: /admin/doctor-schedules
                - generic [aria-hidden] [ref=f1e486]: DS
              - link "NABH Indicators" [ref=f1e488] [cursor=pointer]:
                - /url: /admin/nabh-indicators
                - generic [aria-hidden] [ref=f1e491]: NB
              - button "Advanced" [ref=f1e493] [cursor=pointer]
      - generic [ref=f1e504]:
        - separator
        - button "Collapse" [ref=f1e506] [cursor=pointer]:
          - paragraph [ref=f1e511]: Collapse
        - paragraph [ref=f1e513]: v3.36.1 · 293cee2 · Dec 28, 2026
    - main [ref=f1e514]:
      - navigation "Breadcrumb" [ref=f1e516]:
        - list [ref=f1e517]:
          - listitem [ref=f1e518]:
            - link "Administration" [ref=f1e519] [cursor=pointer]:
              - /url: /admin
            - generic [aria-hidden] [ref=f1e520]: /
          - listitem [ref=f1e521]:
            - generic [ref=f1e522]: Message Simulator
      - generic [ref=f1e524]:
        - generic [ref=f1e528]:
          - heading "Message simulator" [level=1] [ref=f1e529]
          - paragraph [ref=f1e530]: What a patient's phone would have received — dev and test only, nothing is sent.
        - generic [ref=f1e531]:
          - generic [ref=f1e532]:
            - radiogroup "Whose phone" [ref=f1e533]:
              - generic [ref=f1e535]:
                - radio "Patient" [checked]
                - generic [ref=f1e536] [cursor=pointer]: Patient
              - generic [ref=f1e537]:
                - radio "Number or email"
                - generic [ref=f1e538] [cursor=pointer]: Number or email
            - generic [ref=f1e539]:
              - generic [ref=f1e540]: Patient
              - textbox "Patient" [active] [ref=f1e546]:
                - /placeholder: Search by name, phone, UHID or Aadhaar
                - text: UHID-00007
          - paragraph [ref=f1e547]: Pick a patient, or type a number or email, to see their phone.
  - listbox [ref=f1e548]:
    - generic [ref=f1e549]: Searching…
```

# Test source

```ts
  215 |   options: ApiCallOptions = {},
  216 | ): Promise<T> {
  217 |   const result = await tryApi<T>(ctx, method, path, body, options);
  218 |   if (result.ok) return result.data;
  219 | 
  220 |   if (options.variants && options.variants.length > 0) {
  221 |     for (const variant of options.variants) {
  222 |       const r = await tryApi<T>(ctx, method, variant, body, options);
  223 |       if (r.ok) {
  224 |         // eslint-disable-next-line no-console
  225 |         console.warn(
  226 |           `[e2e/api] ${method} ${path} failed; variant ${variant} succeeded — update the spec`,
  227 |         );
  228 |         return r.data;
  229 |       }
  230 |     }
  231 |   }
  232 | 
  233 |   throw new Error(
  234 |     `${method} ${path} → ${result.status}\nbody: ${result.bodyText}` +
  235 |       (options.variants
  236 |         ? `\nvariants tried: ${options.variants.join(", ")}`
  237 |         : "") +
  238 |       (result.status === 401 ? `\n${describeSession(ctx)}` : ""),
  239 |   );
  240 | }
  241 | 
  242 | /**
  243 |  * What the refused session was, for a 401: the access token's issue and
  244 |  * expiry times, user and permission version, against the time of the call.
  245 |  * The body only says "unauthorized"; this tells an expired token from a
  246 |  * revoked one.
  247 |  */
  248 | function describeSession(ctx: AuthContext): string {
  249 |   const token = /(?:^|;\s*)access_token=([^;]+)/.exec(ctx.cookieHeader)?.[1];
  250 |   if (!token) return `session: no access_token cookie sent (at ${new Date().toISOString()})`;
  251 |   try {
  252 |     const claims = JSON.parse(Buffer.from(token.split(".")[1] ?? "", "base64url").toString("utf8"));
  253 |     const at = (seconds: number) => new Date(seconds * 1000).toISOString();
  254 |     return `session: iat=${at(claims.iat)} exp=${at(claims.exp)} now=${new Date().toISOString()} sub=${claims.sub} perm_version=${claims.perm_version}`;
  255 |   } catch {
  256 |     return "session: access_token is not a readable JWT";
  257 |   }
  258 | }
  259 | 
  260 | /** Make an unauthenticated public API call. */
  261 | export async function publicApi<T = unknown>(
  262 |   request: APIRequestContext,
  263 |   method: ApiMethod,
  264 |   path: string,
  265 |   body?: unknown,
  266 |   options: PublicApiOptions = {},
  267 | ): Promise<T> {
  268 |   const headers: Record<string, string> = {};
  269 |   if (body !== undefined) headers["content-type"] = "application/json";
  270 | 
  271 |   const resp = await request.fetch(`${E2E_BACKEND_URL}${path}`, {
  272 |     method,
  273 |     headers,
  274 |     data: body !== undefined ? JSON.stringify(body) : undefined,
  275 |   });
  276 | 
  277 |   if (!statusOk(resp.status(), options.expectStatus)) {
  278 |     throw new Error(
  279 |       `${method} ${path} → ${resp.status()}\nbody: ${await resp.text()}`,
  280 |     );
  281 |   }
  282 |   if (resp.status() === 204) return undefined as T;
  283 |   const text = await resp.text();
  284 |   if (!text) return undefined as T;
  285 |   try {
  286 |     return JSON.parse(text) as T;
  287 |   } catch {
  288 |     return text as unknown as T;
  289 |   }
  290 | }
  291 | 
  292 | /** Alias for unauthenticated machine-to-machine integration endpoints. */
  293 | export async function externalApi<T = unknown>(
  294 |   request: APIRequestContext,
  295 |   method: ApiMethod,
  296 |   path: string,
  297 |   body?: unknown,
  298 |   options: PublicApiOptions = {},
  299 | ): Promise<T> {
  300 |   return publicApi<T>(request, method, path, body, options);
  301 | }
  302 | 
  303 | async function tryApi<T>(
  304 |   ctx: AuthContext,
  305 |   method: string,
  306 |   path: string,
  307 |   body: unknown,
  308 |   options: ApiCallOptions,
  309 | ): Promise<ApiResult<T>> {
  310 |   const headers: Record<string, string> = {};
  311 |   if (ctx.cookieHeader) headers.cookie = ctx.cookieHeader;
  312 |   if (!options.skipCsrf) headers["x-csrf-token"] = ctx.csrfToken;
  313 |   if (body !== undefined) headers["content-type"] = "application/json";
  314 | 
> 315 |   const resp = await ctx.request.fetch(`${E2E_BACKEND_URL}${path}`, {
      |                                  ^ Error: apiRequestContext.fetch: Target page, context or browser has been closed
  316 |     method,
  317 |     headers,
  318 |     data: body !== undefined ? JSON.stringify(body) : undefined,
  319 |   });
  320 | 
  321 |   if (!statusOk(resp.status(), options.expectStatus)) {
  322 |     const bodyText = await resp.text();
  323 |     return { ok: false, status: resp.status(), bodyText };
  324 |   }
  325 |   if (resp.status() === 204) return { ok: true, data: undefined as T };
  326 |   const text = await resp.text();
  327 |   if (!text) return { ok: true, data: undefined as T };
  328 |   try {
  329 |     return { ok: true, data: JSON.parse(text) as T };
  330 |   } catch {
  331 |     return { ok: true, data: text as unknown as T };
  332 |   }
  333 | }
  334 | 
  335 | function cookieHeaderFromResponse(resp: {
  336 |   headersArray: () => Array<{ name: string; value: string }>;
  337 | }): string {
  338 |   return resp
  339 |     .headersArray()
  340 |     .filter((h) => h.name.toLowerCase() === "set-cookie")
  341 |     .map((h) => h.value.split(";")[0])
  342 |     .filter(Boolean)
  343 |     .join("; ");
  344 | }
  345 | 
  346 | function cookieHeaderFromStorageState(cookies: Array<{ name: string; value: string }>): string {
  347 |   return cookies
  348 |     .map((cookie) => `${cookie.name}=${cookie.value}`)
  349 |     .filter(Boolean)
  350 |     .join("; ");
  351 | }
  352 | 
  353 | /** Build a query string from an object, dropping undefined/null. */
  354 | export function qs(params: Record<string, unknown>): string {
  355 |   const search = new URLSearchParams();
  356 |   for (const [k, v] of Object.entries(params)) {
  357 |     if (v === undefined || v === null) continue;
  358 |     search.set(k, String(v));
  359 |   }
  360 |   const s = search.toString();
  361 |   return s ? `?${s}` : "";
  362 | }
  363 | 
  364 | // ─── Async effects ───────────────────────────────────────────────────
  365 | //
  366 | // Pipelines run after the request returns: the handler writes an outbox row,
  367 | // the worker polls every 2 s and hands the event to the subscriber, which
  368 | // opens its own transaction. An effect in another module therefore appears
  369 | // 0–3 s later, and a test that reads it immediately learns nothing.
  370 | 
  371 | /**
  372 |  * Re-read until `pred` holds. Throws with the last value when it never does,
  373 |  * and says the one thing worth checking first when nothing ever arrives.
  374 |  */
  375 | export async function pollUntil<T>(
  376 |   fn: () => Promise<T>,
  377 |   pred: (value: T) => boolean,
  378 |   opts: { timeoutMs?: number; everyMs?: number; label?: string } = {},
  379 | ): Promise<T> {
  380 |   const timeoutMs = opts.timeoutMs ?? 20_000;
  381 |   const everyMs = opts.everyMs ?? 1_000;
  382 |   const deadline = Date.now() + timeoutMs;
  383 |   let last: T | undefined;
  384 |   for (;;) {
  385 |     last = await fn();
  386 |     if (pred(last)) return last;
  387 |     if (Date.now() >= deadline) break;
  388 |     await new Promise((r) => setTimeout(r, everyMs));
  389 |   }
  390 |   throw new Error(
  391 |     `${opts.label ?? "effect"}: not observed within ${timeoutMs}ms — if nothing ever arrives, ` +
  392 |       `check the outbox worker is running (MEDBRAINS_DISABLE_OUTBOX_WORKER unset). Last value: ` +
  393 |       JSON.stringify(last).slice(0, 800),
  394 |   );
  395 | }
  396 | 
  397 | /**
  398 |  * The negative half: keep reading for `forMs` (three worker cycles by default)
  399 |  * and pass only if `pred` NEVER held. A negative that reads once proves
  400 |  * nothing about an effect that arrives two seconds later.
  401 |  */
  402 | export async function expectAbsent<T>(
  403 |   fn: () => Promise<T>,
  404 |   pred: (value: T) => boolean,
  405 |   opts: { forMs?: number; everyMs?: number; label?: string } = {},
  406 | ): Promise<void> {
  407 |   const forMs = opts.forMs ?? 6_000;
  408 |   const everyMs = opts.everyMs ?? 1_000;
  409 |   const deadline = Date.now() + forMs;
  410 |   for (;;) {
  411 |     const value = await fn();
  412 |     if (pred(value)) {
  413 |       throw new Error(
  414 |         `${opts.label ?? "effect"}: must not happen, but it did: ${JSON.stringify(value).slice(0, 800)}`,
  415 |       );
```