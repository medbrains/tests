# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/lab-critical-alerts.spec.ts >> Lab orders — result entry and critical value acknowledgement >> lab tech enters result; critical alert fires; doctor acknowledges within TAT
- Location: e2e/scenarios/lab-critical-alerts.spec.ts:26:3

# Error details

```
Error: PUT /api/lab/critical-alerts/39741680-e551-434f-accf-814fd1846769/acknowledge → 403
body: {"error":"forbidden","detail":"forbidden"}
```

# Test source

```ts
  133 |   const me = await request.get(`${E2E_BACKEND_URL}/api/auth/me`, {
  134 |     headers: { "x-csrf-token": csrf, cookie: cookieHeader },
  135 |   });
  136 |   if (!me.ok()) return freshSetupAdmin(request);
  137 |   const body = await me.json().catch(() => ({}));
  138 |   const userId = body.user?.id ?? body.id ?? "";
  139 | 
  140 |   // storageState holds the session global-setup logged in with, so the
  141 |   // password is recoverable from the identity manifest — which matters because
  142 |   // high-risk actions need a step-up, and a context that cannot re-prove
  143 |   // identity cannot sign a prescription.
  144 |   //
  145 |   // Only when the recovered user *is* that identity: step-up verifies the
  146 |   // password against the current user, so attaching somebody else's would turn
  147 |   // a working session into a confusing 401.
  148 |   let password: string | undefined;
  149 |   try {
  150 |     const admin = getE2EIdentity("super_admin");
  151 |     if (admin.id && admin.id === userId) password = admin.password;
  152 |   } catch {
  153 |     // No manifest (a spec run outside the usual setup). Leave it unset and let
  154 |     // any step-up refusal surface honestly.
  155 |   }
  156 | 
  157 |   return {
  158 |     csrfToken: csrf,
  159 |     cookieHeader,
  160 |     request,
  161 |     userId,
  162 |     tenantId: body.user?.tenant_id ?? body.tenant_id ?? "",
  163 |     password,
  164 |   };
  165 | }
  166 | 
  167 | /** A test needs at least this much session left, or it signs in again. */
  168 | const SESSION_MARGIN_MS = 6 * 60_000;
  169 | /** The server's access-token lifetime (`medbrains-auth`, 15 minutes). */
  170 | const ACCESS_TOKEN_LIFETIME_MS = 15 * 60_000;
  171 | 
  172 | /** When global setup saved the stored session; long ago when there is none. */
  173 | function storedSessionWrittenAt(): number {
  174 |   try {
  175 |     return statSync(authStatePath).mtimeMs;
  176 |   } catch {
  177 |     return 0;
  178 |   }
  179 | }
  180 | 
  181 | /** The setup admin, signed in again for a full session. */
  182 | async function freshSetupAdmin(request: APIRequestContext): Promise<AuthContext> {
  183 |   let identity: ReturnType<typeof getE2EIdentity>;
  184 |   try {
  185 |     identity = getE2EIdentity("super_admin");
  186 |   } catch {
  187 |     return loginAsAdmin(request);
  188 |   }
  189 |   const session = await login(request, identity.username, identity.password);
  190 |   return {
  191 |     csrfToken: session.csrf,
  192 |     cookieHeader: session.cookieHeader,
  193 |     request,
  194 |     userId: session.user?.id ?? "",
  195 |     tenantId: session.user?.tenant_id ?? "",
  196 |     password: identity.password,
  197 |   };
  198 | }
  199 | 
  200 | function statusOk(status: number, expected?: number | number[]): boolean {
  201 |   if (expected === undefined) return status >= 200 && status < 300;
  202 |   if (Array.isArray(expected)) return expected.includes(status);
  203 |   return status === expected;
  204 | }
  205 | 
  206 | /**
  207 |  * Make an authenticated REST call. On non-OK status, log diagnostics
  208 |  * and throw an Error with method + path + status + body.
  209 |  */
  210 | export async function api<T = unknown>(
  211 |   ctx: AuthContext,
  212 |   method: ApiMethod,
  213 |   path: string,
  214 |   body?: unknown,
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
> 233 |   throw new Error(
      |         ^ Error: PUT /api/lab/critical-alerts/39741680-e551-434f-accf-814fd1846769/acknowledge → 403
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
  315 |   const resp = await ctx.request.fetch(`${E2E_BACKEND_URL}${path}`, {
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
```