# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-rx-journey.spec.ts >> a documented allergy stops the dispense until the pharmacist records why, and the override is filed
- Location: e2e/journeys/pharmacy-rx-journey.spec.ts:433:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('dialog', { name: 'Dispense unpaid?' })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('dialog', { name: 'Dispense unpaid?' }) with timeout 15000ms
  - waiting for getByRole('dialog', { name: 'Dispense unpaid?' })

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: W
  - paragraph: Ward Pharmacist
  - paragraph: pharmacist
- navigation:
  - heading "Pharmacy" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Pharmacy Add to favourites":
    - /url: /pharmacy
    - text: Pharmacy
    - button "Add to favourites":
      - img
  - link "Ward Stock Add to favourites":
    - /url: /ward-stock
    - img
    - text: Ward Stock
    - button "Add to favourites":
      - img
  - link "Pharmacy Finance Add to favourites":
    - /url: /pharmacy/finance
    - text: Pharmacy Finance
    - button "Add to favourites":
      - img
  - link "Fulfilment Queue Add to favourites":
    - /url: /pharmacy/fulfilment
    - text: Fulfilment Queue
    - button "Add to favourites":
      - img
  - link "Home Deliveries Add to favourites":
    - /url: /pharmacy/deliveries
    - text: Home Deliveries
    - button "Add to favourites":
      - img
  - link "Online orders Add to favourites":
    - /url: /pharmacy/online-orders
    - text: Online orders
    - button "Add to favourites":
      - img
  - link "H1 register Add to favourites":
    - /url: /pharmacy/h1-register
    - text: H1 register
    - button "Add to favourites":
      - img
  - link "Returns quarantine Add to favourites":
    - /url: /pharmacy/quarantine
    - text: Returns quarantine
    - button "Add to favourites":
      - img
  - link "NPPA ceilings Add to favourites":
    - /url: /pharmacy/nppa-ceilings
    - text: NPPA ceilings
    - button "Add to favourites":
      - img
  - link "Collection Counter Add to favourites":
    - /url: /pharmacy/dispatch
    - text: Collection Counter
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.0 · 49a89b4 · Dec 13, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Pharmacy":
          - /url: /pharmacy
      - listitem:
        - link "Orders":
          - /url: /pharmacy/orders
      - listitem: Record
  - heading "Pharmacy Order" [level=1]
  - paragraph: Dispensing detail, FEFO hints, labels, and synchronized billing lines.
  - button "Orders":
    - img
    - text: Orders
  - button "New Order":
    - img
    - text: New Order
  - paragraph: "Order: dd0352d7..."
  - button "Dispense":
    - img
    - text: Dispense
  - text: ordered Prescription
  - button "Arrange home delivery":
    - img
    - text: Arrange home delivery
  - region "Safety record":
    - paragraph: Safety record
    - table:
      - rowgroup:
        - row "Outcome Finding Checked":
          - columnheader "Outcome"
          - columnheader "Finding"
          - columnheader "Checked"
      - rowgroup:
        - 'row "Refused Schedule H/H1/X gate failed: the prescription is not signed by the doctor (a verbal or telephone order counts only once countersigned) Ward Pharmacist · 12/13/2026, 4:01:58 PM"':
          - cell "Refused"
          - 'cell "Schedule H/H1/X gate failed: the prescription is not signed by the doctor (a verbal or telephone order counts only once countersigned)"':
            - paragraph: "Schedule H/H1/X gate failed: the prescription is not signed by the doctor (a verbal or telephone order counts only once countersigned)"
          - cell "Ward Pharmacist · 12/13/2026, 4:01:58 PM":
            - paragraph: Ward Pharmacist · 12/13/2026, 4:01:58 PM
        - 'row "Overridden Cotrimoxazole mxm16uz8311 — documented allergy to Cotrimoxazole mxm16uz8311 Reason: Prescriber confirmed: tolerated a full course in March Ward Pharmacist · 12/13/2026, 4:01:52 PM"':
          - cell "Overridden"
          - 'cell "Cotrimoxazole mxm16uz8311 — documented allergy to Cotrimoxazole mxm16uz8311 Reason: Prescriber confirmed: tolerated a full course in March"':
            - paragraph: Cotrimoxazole mxm16uz8311 — documented allergy to Cotrimoxazole mxm16uz8311
            - paragraph: "Reason: Prescriber confirmed: tolerated a full course in March"
          - cell "Ward Pharmacist · 12/13/2026, 4:01:52 PM":
            - paragraph: Ward Pharmacist · 12/13/2026, 4:01:52 PM
  - alert:
    - img
    - text: Edit or remove medicines before dispense. Draft billing lines stay synchronized.
  - region "Patient for this order":
    - paragraph: Rishan Modevni · UHID-00005
    - paragraph: "Drug allergies:"
    - text: Cotrimoxazole mxm16uz8311 (moderate)
  - button "Patient":
    - img
    - text: Patient
  - button "Pharmacy":
    - img
    - text: Pharmacy
  - text: 2/2 ready
  - paragraph: Patient handoff
  - paragraph: Move from dispensing to clinical context, billing, or follow-up without re-searching.
  - button "Actions":
    - text: Actions
    - img
  - table:
    - rowgroup:
      - row "Drug Batch Expiry Qty Unit Price Total Returned Actions":
        - columnheader "Drug"
        - columnheader "Batch"
        - columnheader "Expiry"
        - columnheader "Qty"
        - columnheader "Unit Price"
        - columnheader "Total"
        - columnheader "Returned"
        - columnheader "Actions"
    - rowgroup:
      - row "Cotrimoxazole mxm16uz8311 — — 12 Save Cotrimoxazole mxm16uz8311 quantity ₹10.00 ₹120.00 — Substitute Cotrimoxazole mxm16uz8311 Remove Cotrimoxazole mxm16uz8311":
        - cell "Cotrimoxazole mxm16uz8311":
          - paragraph: Cotrimoxazole mxm16uz8311
        - cell "—"
        - cell "—"
        - cell "12 Save Cotrimoxazole mxm16uz8311 quantity":
          - textbox "Cotrimoxazole mxm16uz8311 quantity": "12"
          - button "Save Cotrimoxazole mxm16uz8311 quantity" [disabled]:
            - img
        - cell "₹10.00"
        - cell "₹120.00"
        - cell "—"
        - cell "Substitute Cotrimoxazole mxm16uz8311 Remove Cotrimoxazole mxm16uz8311":
          - button "Substitute Cotrimoxazole mxm16uz8311":
            - img
          - button "Remove Cotrimoxazole mxm16uz8311" [disabled]:
            - img
  - button "Show Prescription Audit Trail":
    - img
    - text: Show Prescription Audit Trail
- dialog "Dispense order":
  - banner:
    - heading "Dispense order" [level=2]
    - button "Close":
      - img
  - table:
    - rowgroup:
      - row "Medication Batch (FEFO) Dispense qty":
        - columnheader "Medication"
        - columnheader "Batch (FEFO)"
        - columnheader "Dispense qty"
    - rowgroup:
      - row "Cotrimoxazole mxm16uz8311 ordered 12 12":
        - cell "Cotrimoxazole mxm16uz8311 ordered 12":
          - paragraph: Cotrimoxazole mxm16uz8311
          - paragraph: ordered 12
        - cell:
          - combobox "FEFO (auto)"
          - img
        - cell "12":
          - textbox "Dispense quantity for Cotrimoxazole mxm16uz8311": "12"
  - alert "Documented drug allergy":
    - img
    - text: Documented drug allergy
    - paragraph: Cotrimoxazole mxm16uz8311 — patient allergic to Cotrimoxazole mxm16uz8311
    - text: Override reason
    - textbox "Override reason":
      - /placeholder: e.g. Prior documented tolerance; prescriber confirmed; no alternative
      - text: Patient tolerated this course in March; prescriber confirmed
  - alert:
    - img
    - text: No allergy, interaction, stewardship or formulary issues found.
  - button "Cancel"
  - button "Dispense"
```

# Test source

```ts
  243 |   await expectScreenAccessible(page, "pharmacy-rx-approve");
  244 |   await review.getByRole("button", { name: /Approve/ }).last().click();
  245 |   await expect(review).toBeHidden({ timeout: 15_000 });
  246 | 
  247 |   // Dispense from the order the approval made.
  248 |   await page.getByRole("tab", { name: "Orders" }).click();
  249 |   await expectScreenAccessible(page, "pharmacy-orders");
  250 |   const order = page.getByRole("row").filter({ hasText: rx.uhid });
  251 |   await order.getByRole("button", { name: "View pharmacy order" }).click();
  252 |   await expect(page.getByRole("heading", { name: "Pharmacy Order" })).toBeVisible();
  253 |   await expectScreenAccessible(page, "pharmacy-order");
  254 |   // FEFO: the earliest-expiring batch is the one suggested.
  255 |   await expect(page.getByRole("row").filter({ hasText: `Batch ${early}` })).toBeVisible();
  256 |   await page.getByRole("button", { name: "Dispense", exact: true }).click();
  257 |   const dispense = page.getByRole("dialog", { name: "Dispense order" });
  258 |   await expectScreenAccessible(page, "pharmacy-dispense");
  259 |   await expect(dispense.getByText(/look-alike sound-alike medicine \(group AMOX-AMOXAPINE\)/)).toBeVisible();
  260 |   await dispense.getByRole("button", { name: "Dispense", exact: true }).click();
  261 | 
  262 |   // The OPD bill is the cashier's; the pharmacist hands over against a reason.
  263 |   const unpaid = page.getByRole("dialog", { name: "Dispense unpaid?" });
  264 |   await expect(unpaid).toBeVisible({ timeout: 15_000 });
  265 |   await unpaid
  266 |     .getByRole("textbox", { name: "Why dispense before payment" })
  267 |     .fill("Paying at the main billing counter");
  268 |   await unpaid.getByRole("button", { name: "Dispense unpaid" }).click();
  269 |   await expect(page.getByText("dispensed", { exact: true }).first()).toBeVisible({ timeout: 15_000 });
  270 |   const handed = await api<{ items: Array<{ batch_number: string | null; quantity_dispensed: number }> }>(
  271 |     hospital.admin,
  272 |     "GET",
  273 |     `/api/pharmacy/orders/${new URL(page.url()).pathname.split("/").pop()}`,
  274 |   );
  275 |   expect(handed.items[0]?.batch_number, "FEFO: the earliest-expiring batch went out").toBe(early);
  276 |   expect(handed.items[0]?.quantity_dispensed).toBe(15);
  277 | 
  278 |   // The counter: a walk-in buys over the counter, and the day is closed.
  279 |   const counter = await newCounter(hospital.admin);
  280 |   const otc = await receiveStock(hospital.admin, {
  281 |     generic: "Cetirizine",
  282 |     schedule: "OTC",
  283 |     price: 12,
  284 |     quantity: 30,
  285 |   });
  286 |   await keepSheetsOpen(page);
  287 |   await openCounter(page);
  288 |   await expectScreenAccessible(page, "pharmacy-pos");
  289 |   await openDrawer(page, counter);
  290 |   await addByKeyboard(page, otc);
  291 |   await payCashForThree(page, otc);
  292 |   await page.getByRole("button", { name: "Close drawer and cash up" }).click();
  293 |   const cashUp = page.getByRole("dialog", { name: "Close cash drawer" });
  294 |   await cashUp.getByRole("textbox", { name: "Actual cash counted (₹)" }).fill("536");
  295 |   await cashUp.getByRole("button", { name: /Close/ }).last().click();
  296 |   await expect(cashUp).toBeHidden();
  297 | 
  298 |   await page.goto("/pharmacy/finance?tab=day-close");
  299 |   // A hospital with many counters finds its own by name.
  300 |   await page.getByRole("textbox", { name: "Find a counter" }).fill(counter);
  301 |   const day = page.getByRole("row").filter({ hasText: counter });
  302 |   await day.getByRole("button", { name: "Open day" }).click();
  303 |   const panel = page.getByRole("dialog", { name: new RegExp(counter) });
  304 |   await expect(panel.getByText("₹536.00").first()).toBeVisible();
  305 |   await expectScreenAccessible(page, "pharmacy-day-close");
  306 |   const count = (note: string, pieces: string) =>
  307 |     panel.getByRole("textbox", { name: `Number of ₹${note}`, exact: true }).fill(pieces);
  308 |   await count("500", "1");
  309 |   await count("20", "1");
  310 |   await count("10", "1");
  311 |   await count("5", "1");
  312 |   await count("1", "1");
  313 |   await expect(panel.getByTestId("day-variance")).toHaveText(/No difference|Balanced|₹0\.00/);
  314 |   await panel.getByRole("button", { name: "Close the day" }).click();
  315 |   await expect(panel.getByText(/Closed ·/)).toBeVisible();
  316 | });
  317 | 
  318 | /** Reviews the prescription in the Rx queue and opens the order it made. */
  319 | async function reviewAndOpen(page: Page, uhid: string, safetyReason?: string): Promise<void> {
  320 |   await openRxQueue(page);
  321 |   await page.getByRole("textbox", { name: /search/i }).first().fill(uhid);
  322 |   const row = page.getByRole("row").filter({ hasText: uhid });
  323 |   await row.getByRole("button", { name: "View prescription details" }).click();
  324 |   const detail = page.getByRole("dialog").last();
  325 |   await detail.getByRole("button", { name: "Approve & Create Billing" }).click();
  326 |   const review = page.getByRole("dialog").last();
  327 |   if (safetyReason) {
  328 |     await review.getByRole("textbox", { name: "Override reason", exact: true }).fill(safetyReason);
  329 |   }
  330 |   await review.getByRole("button", { name: /Approve/ }).last().click();
  331 |   await expect(review).toBeHidden({ timeout: 15_000 });
  332 |   await page.getByRole("tab", { name: "Orders" }).click();
  333 |   await page
  334 |     .getByRole("row")
  335 |     .filter({ hasText: uhid })
  336 |     .getByRole("button", { name: "View pharmacy order" })
  337 |     .click();
  338 |   await expect(page.getByRole("heading", { name: "Pharmacy Order" })).toBeVisible();
  339 | }
  340 | 
  341 | async function dispenseUnpaid(page: Page): Promise<void> {
  342 |   const unpaid = page.getByRole("dialog", { name: "Dispense unpaid?" });
> 343 |   await expect(unpaid).toBeVisible({ timeout: 15_000 });
      |                        ^ Error: expect(locator).toBeVisible() failed
  344 |   await unpaid
  345 |     .getByRole("textbox", { name: "Why dispense before payment" })
  346 |     .fill("Paying at the main billing counter");
  347 |   await unpaid.getByRole("button", { name: "Dispense unpaid" }).click();
  348 | }
  349 | 
  350 | test("a Schedule X controlled drug is refused without a witness, the refusal is filed, and the witnessed dispense reaches the NDPS register", async ({
  351 |   hospital,
  352 |   request,
  353 | }) => {
  354 |   test.setTimeout(300_000);
  355 |   const morphine = await addDrug(hospital.admin, { generic: "Morphine", schedule: "X", controlled: true });
  356 |   await receiveBatch(hospital.admin, morphine, { number: `NDPS-${stamp()}`, expiry: inDays(300), quantity: 20 });
  357 |   const rx = await prescribe(hospital, request, {
  358 |     lines: [{ drug: morphine, quantity: 6 }],
  359 |     scheduleX: true,
  360 |   });
  361 |   const pharmacist = await newPharmacist(hospital, "Charge Pharmacist");
  362 |   const witnessName = `Witness ${stamp()}`;
  363 |   const witness = await newPharmacist(hospital, witnessName);
  364 |   await witness.page.context().close();
  365 |   const page = pharmacist.page;
  366 |   await reviewAndOpen(page, rx.uhid);
  367 | 
  368 |   // The quick dispense from the order list sends no witness: refused, and filed.
  369 |   await page.getByRole("button", { name: "Orders", exact: true }).click();
  370 |   await page
  371 |     .getByRole("row")
  372 |     .filter({ hasText: rx.uhid })
  373 |     .getByRole("button", { name: "Dispense pharmacy order" })
  374 |     .click();
  375 |   await expect(page.getByText(/Schedule X dispense requires a witness/).first()).toBeVisible({
  376 |     timeout: 15_000,
  377 |   });
  378 |   await page
  379 |     .getByRole("row")
  380 |     .filter({ hasText: rx.uhid })
  381 |     .getByRole("button", { name: "View pharmacy order" })
  382 |     .click();
  383 |   const record = page.getByRole("region", { name: "Safety record" });
  384 |   await expect(record.getByRole("row").filter({ hasText: "Refused" })).toContainText(
  385 |     "Schedule X dispense requires a witness",
  386 |   );
  387 | 
  388 |   // The server checks the witness, not the screen: the dispenser cannot be
  389 |   // their own witness, and a wrong password is not a confirmation.
  390 |   const orderId = new URL(page.url()).pathname.split("/").pop() ?? "";
  391 |   const pharmacistApi = await signIn(request, pharmacist.username, pharmacist.password);
  392 |   const tryWitness = (witnessedBy: string, password: string) =>
  393 |     pharmacistApi.request.put(`${E2E_BACKEND_URL}/api/pharmacy/orders/${orderId}/dispense`, {
  394 |       headers: { Cookie: pharmacistApi.cookieHeader, "x-csrf-token": pharmacistApi.csrfToken },
  395 |       data: {
  396 |         witnessed_by: witnessedBy,
  397 |         witness_password: password,
  398 |         unpaid_override_reason: "Paying at the main billing counter",
  399 |       },
  400 |     });
  401 |   const self = await tryWitness(pharmacist.id, pharmacist.password);
  402 |   expect(self.status(), "the dispenser is not their own witness").toBe(400);
  403 |   expect(await self.text()).toContain("second person");
  404 |   const wrong = await tryWitness(witness.id, "not-their-password");
  405 |   expect(wrong.status(), "a wrong witness password is refused").toBe(400);
  406 |   expect(await wrong.text()).toContain("not the witness's password");
  407 | 
  408 |   // The dispense screen will not go without the second pharmacist.
  409 |   await page.getByRole("button", { name: "Dispense", exact: true }).click();
  410 |   const dispense = page.getByRole("dialog", { name: "Dispense order" });
  411 |   await expect(dispense.getByRole("button", { name: "Dispense", exact: true })).toBeDisabled();
  412 |   // The picker searches the server by name: a large team does not fit one list.
  413 |   await dispense.getByRole("combobox", { name: /Witness/ }).fill(witnessName);
  414 |   await page.getByRole("option", { name: witnessName, exact: true }).click();
  415 |   await expect(dispense.getByRole("button", { name: "Dispense", exact: true })).toBeDisabled();
  416 |   // The witness types their own password at this screen.
  417 |   await dispense.getByLabel("Witness's password").fill(witness.password);
  418 |   await expectScreenAccessible(page, "pharmacy-dispense-controlled");
  419 |   await dispense.getByRole("button", { name: "Dispense", exact: true }).click();
  420 |   await dispenseUnpaid(page);
  421 |   await expect(page.getByText("dispensed", { exact: true }).first()).toBeVisible({ timeout: 15_000 });
  422 | 
  423 |   // The NDPS register carries the receipt and the witnessed issue, and its
  424 |   // balance matches the shelf: 20 received, 6 dispensed.
  425 |   await page.goto("/pharmacy");
  426 |   await page.getByRole("tab", { name: "NDPS Register" }).click();
  427 |   await expectScreenAccessible(page, "pharmacy-ndps-register");
  428 |   const register = page.getByRole("tabpanel", { name: "NDPS Register" });
  429 |   await expect(register.getByText(`${morphine.name}: 14`)).toBeVisible({ timeout: 15_000 });
  430 |   await expect(register.getByRole("row").filter({ hasText: /Dispensed\s*6\s*14/ }).first()).toBeVisible();
  431 | });
  432 | 
  433 | test("a documented allergy stops the dispense until the pharmacist records why, and the override is filed", async ({
  434 |   hospital,
  435 |   request,
  436 | }) => {
  437 |   test.setTimeout(300_000);
  438 |   const cotrim = await addDrug(hospital.admin, { generic: "Cotrimoxazole", schedule: "H" });
  439 |   await receiveBatch(hospital.admin, cotrim, { number: `ALG-${stamp()}`, expiry: inDays(300), quantity: 30 });
  440 |   const rx = await prescribe(hospital, request, {
  441 |     lines: [{ drug: cotrim, quantity: 10 }],
  442 |     allergy: cotrim.name,
  443 |   });
```