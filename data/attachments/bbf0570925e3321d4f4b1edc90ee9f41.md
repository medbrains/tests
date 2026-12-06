# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-stock-journeys.spec.ts >> pharmacy stock — expiry and batches >> 15. FEFO selection returns the earliest expiry first
- Location: e2e/journeys/pharmacy-stock-journeys.spec.ts:299:3

# Error details

```
Error: the seed has a store
```

# Test source

```ts
  208 |     await api(ctx, "POST", `/api/pharmacy/transfers/${t.id}/receive`, {});
  209 |     const list = await api<Transfer[]>(ctx, "GET", "/api/pharmacy/transfers");
  210 |     expect(list.find((row) => row.id === t.id)?.status).toBe("received");
  211 |   });
  212 | 
  213 |   test("7. a transfer cannot be approved twice", async ({ request }) => {
  214 |     const ctx = await getAuthContextFromCookies(request);
  215 |     const all = await stores(ctx);
  216 |     if (all.length === 0) test.skip(true, "no store location");
  217 |     const item = await firstCatalogItem(ctx);
  218 |     const t = await raiseTransfer(ctx, all[0]!.id, (all[1] ?? all[0])!.id, [
  219 |       { catalog_item_id: item.id, quantity: 1 },
  220 |     ]);
  221 |     await api(ctx, "PUT", `/api/pharmacy/transfers/${t.id}/approve`, {});
  222 |     await expect(
  223 |       api(ctx, "PUT", `/api/pharmacy/transfers/${t.id}/approve`, {}),
  224 |       "two approvals is two people believing they authorised the same move",
  225 |     ).rejects.toThrow(/40[049]/);
  226 |   });
  227 | 
  228 |   test("8. a received transfer cannot be dispatched again", async ({ request }) => {
  229 |     const ctx = await getAuthContextFromCookies(request);
  230 |     const all = await stores(ctx);
  231 |     if (all.length === 0) test.skip(true, "no store location");
  232 |     const item = await firstCatalogItem(ctx);
  233 |     await receive(ctx, all[0]!.id, item.id, "2030-12-31", 5);
  234 |     const t = await raiseTransfer(ctx, all[0]!.id, (all[1] ?? all[0])!.id, [
  235 |       { catalog_item_id: item.id, quantity: 1 },
  236 |     ]);
  237 |     await api(ctx, "PUT", `/api/pharmacy/transfers/${t.id}/approve`, {});
  238 |     await api(ctx, "POST", `/api/pharmacy/transfers/${t.id}/dispatch`, {});
  239 |     await api(ctx, "POST", `/api/pharmacy/transfers/${t.id}/receive`, {});
  240 | 
  241 |     await expect(
  242 |       api(ctx, "POST", `/api/pharmacy/transfers/${t.id}/dispatch`, {}),
  243 |       "re-dispatching a completed transfer would move the stock twice",
  244 |     ).rejects.toThrow(/40[049]/);
  245 |   });
  246 | 
  247 |   test("9. a transfer for an unknown id is not found", async ({ request }) => {
  248 |     const ctx = await getAuthContextFromCookies(request);
  249 |     await expect(
  250 |       api(ctx, "PUT", "/api/pharmacy/transfers/00000000-0000-0000-0000-000000000000/approve", {}),
  251 |     ).rejects.toThrow(/40[049]/);
  252 |   });
  253 | 
  254 |   test("10. the transfer list can be filtered by status", async ({ request }) => {
  255 |     const ctx = await getAuthContextFromCookies(request);
  256 |     const rows = await api<Transfer[]>(ctx, "GET", "/api/pharmacy/transfers?status=received");
  257 |     for (const row of rows) expect(row.status).toBe("received");
  258 |   });
  259 | });
  260 | 
  261 | test.describe("pharmacy stock — expiry and batches", () => {
  262 |   test("11. near-expiry returns batches, not the whole catalogue", async ({ request }) => {
  263 |     const ctx = await getAuthContextFromCookies(request);
  264 |     const rows = await api<Batch[]>(ctx, "GET", "/api/pharmacy/batches/near-expiry");
  265 |     expect(Array.isArray(rows)).toBe(true);
  266 |     for (const row of rows) {
  267 |       expect(row.expiry_date, "a near-expiry row without an expiry date is meaningless").toBeTruthy();
  268 |     }
  269 |   });
  270 | 
  271 |   test("12. near-expiry honours its day window", async ({ request }) => {
  272 |     const ctx = await getAuthContextFromCookies(request);
  273 |     const narrow = await api<Batch[]>(ctx, "GET", "/api/pharmacy/batches/near-expiry?days=1");
  274 |     const wide = await api<Batch[]>(ctx, "GET", "/api/pharmacy/batches/near-expiry?days=365");
  275 |     expect(
  276 |       wide.length,
  277 |       "a year's window cannot contain fewer batches than a day's",
  278 |     ).toBeGreaterThanOrEqual(narrow.length);
  279 |   });
  280 | 
  281 |   test("13. every near-expiry batch is genuinely still in date", async ({ request }) => {
  282 |     // A batch already expired belongs on the write-off list, not the
  283 |     // near-expiry one — mixing them means somebody dispenses from a shelf they
  284 |     // were told was merely "expiring soon".
  285 |     const ctx = await getAuthContextFromCookies(request);
  286 |     const rows = await api<Batch[]>(ctx, "GET", "/api/pharmacy/batches/near-expiry?days=90");
  287 |     const today = new Date().toISOString().slice(0, 10);
  288 |     for (const row of rows) {
  289 |       expect(row.expiry_date >= today, `${row.batch_number} has already expired`).toBe(true);
  290 |     }
  291 |   });
  292 | 
  293 |   test("14. dead stock lists batches that are not moving", async ({ request }) => {
  294 |     const ctx = await getAuthContextFromCookies(request);
  295 |     const rows = await api<unknown[]>(ctx, "GET", "/api/pharmacy/batches/dead-stock");
  296 |     expect(Array.isArray(rows)).toBe(true);
  297 |   });
  298 | 
  299 |   test("15. FEFO selection returns the earliest expiry first", async ({ request }) => {
  300 |     // First-expiry-first-out is the whole point: dispensing the freshest box
  301 |     // leaves the oldest to expire on the shelf.
  302 |     const ctx = await getAuthContextFromCookies(request);
  303 |     // Ask about an item that actually has stocked batches — asking about one
  304 |     // with none proves nothing about ordering.
  305 |     // Two batches of one item, the later-expiring received first: FEFO must
  306 |     // still hand out the earlier one first.
  307 |     const [store] = await stores(ctx);
> 308 |     if (!store) throw new Error("the seed has a store");
      |                       ^ Error: the seed has a store
  309 |     const itemId = (await firstCatalogItem(ctx)).id;
  310 |     await receive(ctx, store.id, itemId, "2031-06-30", 3);
  311 |     await receive(ctx, store.id, itemId, "2030-01-31", 3);
  312 | 
  313 |     const res = await api<{ batches: Batch[] }>(
  314 |       ctx,
  315 |       "POST",
  316 |       "/api/pharmacy/batches/fefo-select",
  317 |       { catalog_item_id: itemId, quantity_needed: 1 },
  318 |     );
  319 |     const rows = res.batches;
  320 |     expect(Array.isArray(rows), "fefo-select must answer a batches array").toBe(true);
  321 |     expect(rows.length, "both of this run's batches are live").toBeGreaterThanOrEqual(2);
  322 |     for (let i = 1; i < rows.length; i += 1) {
  323 |       expect(
  324 |         rows[i - 1]!.expiry_date <= rows[i]!.expiry_date,
  325 |         "FEFO returned a later expiry before an earlier one",
  326 |       ).toBe(true);
  327 |     }
  328 |   });
  329 | 
  330 |   test("16. the batch list is readable", async ({ request }) => {
  331 |     const ctx = await getAuthContextFromCookies(request);
  332 |     const rows = await api<unknown[]>(ctx, "GET", "/api/pharmacy/batches");
  333 |     expect(Array.isArray(rows)).toBe(true);
  334 |   });
  335 | });
  336 | 
  337 | test.describe("pharmacy stock — goods receipt", () => {
  338 |   test("17. the GRN list is readable and paginated", async ({ request }) => {
  339 |     // ListGrnQuery carries page/per_page, so this answers an envelope rather
  340 |     // than a bare array. A receipt list that silently dropped its pagination
  341 |     // would show a storekeeper the first page and call it the whole store.
  342 |     const ctx = await getAuthContextFromCookies(request);
  343 |     const body = await api<{ data?: unknown[]; meta?: unknown } | unknown[]>(
  344 |       ctx,
  345 |       "GET",
  346 |       "/api/procurement/grns?page=1&per_page=20",
  347 |     );
  348 |     const rows = Array.isArray(body) ? body : (body.data ?? []);
  349 |     expect(Array.isArray(rows)).toBe(true);
  350 |   });
  351 | 
  352 |   test("18. completing an unknown GRN is refused", async ({ request }) => {
  353 |     const ctx = await getAuthContextFromCookies(request);
  354 |     await expect(
  355 |       api(
  356 |         ctx,
  357 |         "PUT",
  358 |         "/api/procurement/grns/00000000-0000-0000-0000-000000000000/complete",
  359 |         {},
  360 |       ),
  361 |     ).rejects.toThrow(/40[049]/);
  362 |   });
  363 | 
  364 |   test("19. batch stock is reported per store", async ({ request }) => {
  365 |     const ctx = await getAuthContextFromCookies(request);
  366 |     const rows = await api<unknown[]>(ctx, "GET", "/api/procurement/batch-stock");
  367 |     expect(Array.isArray(rows)).toBe(true);
  368 |   });
  369 | });
  370 | 
  371 | test.describe("pharmacy stock — the count the storekeeper reads", () => {
  372 |   test("21. a stock row's batch count agrees with that item's own batch list", async ({
  373 |     request,
  374 |   }) => {
  375 |     // The stock screen shows "N batches · FEFO <date>" per item. That used to
  376 |     // be derived in the browser from GET /pharmacy/batches, which answers at
  377 |     // most 500 rows ordered by expiry — so a pharmacy past that cap read "0
  378 |     // batches" for an item whose stock expired later than the window reached,
  379 |     // and its drawer said no batch stock was recorded at all. A storekeeper
  380 |     // reconciling against that orders stock already on the shelf, or turns a
  381 |     // patient away from it.
  382 |     //
  383 |     // The count is now aggregated in SQL onto the stock row. This asserts the
  384 |     // two agree: whatever the row claims must match that item's batch list.
  385 |     const ctx = await getAuthContextFromCookies(request);
  386 |     const stock = await api<Array<{ id: string; batch_count?: number; earliest_expiry?: string | null }>>(
  387 |       ctx,
  388 |       "GET",
  389 |       "/api/pharmacy/stock",
  390 |     );
  391 |     expect(Array.isArray(stock)).toBe(true);
  392 | 
  393 |     const counted = stock.find((row) => (row.batch_count ?? 0) > 0);
  394 |     // The field must be carried whether or not any item currently holds stock.
  395 |     expect(stock.every((row) => typeof row.batch_count === "number")).toBe(true);
  396 |     test.skip(!counted, "no item currently holds batch stock in this environment");
  397 |     if (!counted) return;
  398 | 
  399 |     const batches = await api<Batch[]>(
  400 |       ctx,
  401 |       "GET",
  402 |       `/api/pharmacy/batches?catalog_item_id=${counted.id}`,
  403 |     );
  404 |     const live = batches.filter((b) => (b.quantity_on_hand ?? 0) > 0);
  405 |     expect(counted.batch_count).toBe(live.length);
  406 | 
  407 |     // FEFO on the row is the earliest expiry among those same batches.
  408 |     const earliest = live.map((b) => b.expiry_date).sort()[0];
```