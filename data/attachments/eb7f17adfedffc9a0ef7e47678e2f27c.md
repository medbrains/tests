# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-patient-registration.spec.ts >> Patient Registration — UI >> patient detail page opens after clicking a patient row
- Location: e2e/scenarios/ui-patient-registration.spec.ts:52:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: apiRequestContext.fetch: Target page, context or browser has been closed
```

# Page snapshot

```yaml
- generic [active] [ref=f2e1]:
  - generic [ref=f2e3]:
    - banner [ref=f2e4]:
      - generic [ref=f2e5]:
        - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
        - generic [ref=f2e10]:
          - separator [ref=f2e11]
          - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
            - generic [ref=f2e13]:
              - paragraph [ref=f2e19]: Search...
              - generic [ref=f2e20]: ⌘K
          - button "Help" [ref=f2e21] [cursor=pointer]
          - button "Notes" [ref=f2e26] [cursor=pointer]
          - button "Notifications" [ref=f2e32] [cursor=pointer]
          - generic [ref=f2e37] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=f2e48] [cursor=pointer]
          - separator [ref=f2e56]
          - generic [ref=f2e57] [cursor=pointer]:
            - generic [ref=f2e58]: E
            - generic [ref=f2e60]:
              - paragraph [ref=f2e61]: E2E Receptionist mxm0uza8
              - paragraph [ref=f2e62]: receptionist
    - navigation [ref=f2e63]:
      - generic [ref=f2e66]:
        - generic [ref=f2e67]:
          - heading "Patient Registration" [level=2] [ref=f2e75]
          - link "All apps" [ref=f2e76] [cursor=pointer]:
            - /url: /home
          - separator [ref=f2e84]
        - generic [ref=f2e85]:
          - link [ref=f2e86] [cursor=pointer]:
            - /url: /patients
            - generic [aria-hidden] [ref=f2e89]: Pt
            - generic [ref=f2e90]: Patients
            - button "Add to favourites" [ref=f2e92]
          - link [ref=f2e96] [cursor=pointer]:
            - /url: /token-board
            - generic [aria-hidden] [ref=f2e99]: TB
            - generic [ref=f2e100]: Token Board
            - button "Add to favourites" [ref=f2e102]
          - link [ref=f2e106] [cursor=pointer]:
            - /url: /token-console
            - generic [aria-hidden] [ref=f2e109]: TC
            - generic [ref=f2e110]: Token Console
            - button "Add to favourites" [ref=f2e112]
          - link [ref=f2e116] [cursor=pointer]:
            - /url: /front-office
            - generic [aria-hidden] [ref=f2e119]: FO
            - generic [ref=f2e120]: Front Office
            - button "Add to favourites" [ref=f2e122]
          - link [ref=f2e126] [cursor=pointer]:
            - /url: /admin/queues
            - generic [ref=f2e132]: Queues
            - button "Add to favourites" [ref=f2e134]
      - generic [ref=f2e138]:
        - separator
        - button "Collapse" [ref=f2e140] [cursor=pointer]:
          - paragraph [ref=f2e145]: Collapse
        - paragraph [ref=f2e147]: v3.36.0 · 49a89b4 · Dec 13, 2026
    - main [ref=f2e148]:
      - navigation "Breadcrumb" [ref=f2e150]:
        - list [ref=f2e151]:
          - listitem [ref=f2e152]:
            - link "Patients" [ref=f2e153] [cursor=pointer]:
              - /url: /patients
            - generic [aria-hidden] [ref=f2e154]: /
          - listitem [ref=f2e155]:
            - generic [ref=f2e156]: Register Patient
      - generic [ref=f2e158]:
        - generic [ref=f2e160]:
          - generic [ref=f2e161]:
            - generic [aria-hidden] [ref=f2e162]: Pt
            - generic [ref=f2e163]:
              - heading "Register Patient" [level=1] [ref=f2e164]
              - paragraph [ref=f2e165]: Create a patient record and link the first OPD workflow when required.
          - button "Back to Patients" [ref=f2e167] [cursor=pointer]
        - generic [ref=f2e174]:
          - button "Show checklist 3" [ref=f2e176] [cursor=pointer]:
            - generic [ref=f2e177]:
              - generic [ref=f2e183]: Show checklist
              - generic [ref=f2e184]: "3"
          - generic [ref=f2e191]:
            - generic [ref=f2e192]:
              - generic [ref=f2e193]:
                - heading [level=3] [ref=f2e194]:
                  - text: Patient registration
                  - emphasis [ref=f2e195]: — OPD
                - generic [ref=f2e196]: New patient intake
              - generic [ref=f2e197]:
                - generic [ref=f2e198]:
                  - generic [ref=f2e199]: "15"
                  - generic [ref=f2e200]: Review
                - generic [ref=f2e201]:
                  - generic [ref=f2e202]: Identity
                  - paragraph [ref=f2e204]: Lura Ninidev · Male · DOB 1991-01-01 (estimated)
                - generic [ref=f2e205]:
                  - generic [ref=f2e206]: Contact
                  - paragraph [ref=f2e208]: "9772948196"
                - generic [ref=f2e209]:
                  - generic [ref=f2e210]: Registration
                  - paragraph [ref=f2e212]: Type New · source Walk-in
                - generic [ref=f2e213]:
                  - generic [ref=f2e214]: Clinical
                  - paragraph [ref=f2e216]: Dept General Medicine (GEN-MEDICINE) · consultant — · queued to OPD
                - generic [ref=f2e217]:
                  - generic [ref=f2e218]: Allergies
                  - paragraph [ref=f2e220]: Not asked yet
                - alert [ref=f2e221]:
                  - generic [ref=f2e222]: Press Register complete to save the full record. Use Back to edit any step.
              - generic [ref=f2e225]:
                - generic [ref=f2e226]: Save now creates a minimum-fields patient; Register complete saves the full record.
                - generic [ref=f2e227]:
                  - button "Back" [ref=f2e228] [cursor=pointer]
                  - button "Register complete" [ref=f2e231] [cursor=pointer]
            - generic [ref=f2e236]:
              - button "Intake" [ref=f2e237] [cursor=pointer]
              - button "Contact & identity" [ref=f2e246] [cursor=pointer]
              - button "Family · address · safety" [ref=f2e255] [cursor=pointer]
              - button "Prefs & billing" [ref=f2e264] [cursor=pointer]
              - button "5 Review" [ref=f2e273]:
                - generic [ref=f2e274]: "5"
                - generic [ref=f2e277]: Review
  - alert [ref=f2e281]:
    - generic [ref=f2e282]:
      - generic [ref=f2e283]: Patient registered
      - generic [ref=f2e285]:
        - paragraph [ref=f2e286]: "UHID: UHID-00012 · token R-012"
        - button "Print" [ref=f2e288] [cursor=pointer]
    - button "Dismiss notification" [ref=f2e296] [cursor=pointer]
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