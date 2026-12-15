# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-rx-journey.spec.ts >> a prescription is reviewed, dispensed from the earliest-expiring batch, billed and the day closed
- Location: e2e/journeys/pharmacy-rx-journey.spec.ts:213:1

# Error details

```
Test timeout of 300000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('dialog', { name: 'Dispense order' }).getByRole('button', { name: 'Dispense', exact: true })
    - locator resolved to <button disabled type="button" data-size="sm" data-disabled="true" justify="flex-start" data-variant="filled" class="mantine-focus-auto m_77c9d27d mantine-Button-root m_87cf2631 mantine-UnstyledButton-root">…</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
      - waiting 100ms
    431 × waiting for element to be visible, enabled and stable
        - element is not enabled
      - retrying click action
        - waiting 500ms
    - waiting for element to be visible, enabled and stable

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=e10]:
        - separator [ref=e11]
        - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
          - generic [ref=e13]:
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin mxp7vrnf
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good evening, E2E Super Admin mxp7vrnf
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Tue, Dec 15, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - link [ref=e98] [cursor=pointer]:
          - /url: /opd
          - paragraph [ref=e100]: "1"
          - generic [ref=e107]:
            - paragraph [ref=e109]: OPD queue
            - paragraph [ref=e114]: Longest wait 4 min
      - region "Favourites" [ref=e115]:
        - generic [ref=e117]:
          - heading "Favourites" [level=2] [ref=e118]
          - paragraph [ref=e119]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e120]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e121]:
        - generic [ref=e122]:
          - heading "Your apps" [level=2] [ref=e124]
          - generic [ref=e125]:
            - button "All" [ref=e126] [cursor=pointer]
            - button "Clinical" [ref=e129] [cursor=pointer]
            - button "Diagnostics" [ref=e132] [cursor=pointer]
            - button "Operations" [ref=e135] [cursor=pointer]
        - generic [ref=e138]:
          - link [ref=e140] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e147]: Patient Registration
          - link [ref=e149] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e155]: Billing & Finance
          - link [ref=e157] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e163]: OPD / Outpatient
          - link [ref=e165] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e171]: IPD / Inpatient
          - link [ref=e173] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e177]: Laboratory (LIS)
          - link [ref=e179] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e184]: Pharmacy
          - link [ref=e186] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e193]: Operation Theatre
          - link [ref=e195] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e201]: Emergency / Casualty
          - link [ref=e203] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e209]: Nursing Station
          - link [ref=e211] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e216]: Human Resources
          - link [ref=e218] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e224]: Inventory & Stores
          - link [ref=e226] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e234]: Reports & Analytics
          - link [ref=e236] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e244]: Maternity
          - link [ref=e246] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e251]: Ophthalmology
          - link [ref=e253] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e258]: Dental
          - link [ref=e260] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e265]: Cath Lab
          - link [ref=e267] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e274]: Endoscopy
          - link [ref=e276] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e285]: Psychiatry
          - link [ref=e287] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e294]: Palliative Care
          - link [ref=e296] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e303]: Physical Medicine & Rehabilitation
          - link [ref=e305] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e311]: Other Specialties
          - link [ref=e313] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e318]: Admin
        - paragraph [ref=e319]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
```

# Test source

```ts
  160 |     });
  161 |   }
  162 |   const doctorCtx = await signIn(request, doctor.username, doctor.password);
  163 |   const visit = await api<{ encounter: { id: string } }>(doctorCtx, "POST", "/api/opd/encounters", {
  164 |     patient_id: patient.id,
  165 |     department_id: dept.id,
  166 |     doctor_id: doctor.id,
  167 |     visit_type: "walk_in",
  168 |   });
  169 |   const signed = await api<{ prescription: { id: string } }>(
  170 |     await withStepUp(doctorCtx),
  171 |     "POST",
  172 |     `/api/opd/encounters/${visit.encounter.id}/prescriptions`,
  173 |     {
  174 |     items: lines.map(({ drug, quantity }) => ({
  175 |       drug_name: drug.name,
  176 |       catalog_item_id: drug.id,
  177 |       dosage: "1 tab",
  178 |       frequency: "TID",
  179 |       duration: `${Math.ceil(quantity / 3)} days`,
  180 |       route: "oral",
  181 |       quantity,
  182 |     })),
  183 |     ...(allergy ? { allergy_override_reason: "Prescribed knowingly; pharmacist to confirm" } : {}),
  184 |     },
  185 |   );
  186 |   return {
  187 |     patientId: patient.id,
  188 |     encounterId: visit.encounter.id,
  189 |     prescriptionId: signed.prescription.id,
  190 |     uhid: patient.uhid,
  191 |     name: `${person.firstName} ${person.lastName}`,
  192 |   };
  193 | }
  194 | 
  195 | /** A pharmacist on the pharmacy's staff: orders reach the Pharmacy department. */
  196 | async function newPharmacist(hospital: Hospital, fullName: string) {
  197 |   const departments = await api<Array<{ id: string; code: string }>>(
  198 |     hospital.admin,
  199 |     "GET",
  200 |     "/api/setup/departments",
  201 |   );
  202 |   const pharmacy = departments.find((d) => d.code === "PHARMACY");
  203 |   if (!pharmacy) throw new Error("the hospital has no Pharmacy department");
  204 |   return hospital.newStaff("pharmacist", fullName, undefined, [pharmacy.id]);
  205 | }
  206 | 
  207 | async function openRxQueue(page: Page): Promise<void> {
  208 |   await page.goto("/pharmacy");
  209 |   await page.getByRole("tab", { name: /Rx queue/i }).click();
  210 |   await expectScreenAccessible(page, "pharmacy-rx-queue");
  211 | }
  212 | 
  213 | test("a prescription is reviewed, dispensed from the earliest-expiring batch, billed and the day closed", async ({
  214 |   hospital,
  215 |   request,
  216 | }) => {
  217 |   test.setTimeout(300_000);
  218 |   // Schedule H, and a look-alike of another drug on the shelf.
  219 |   const amox = await addDrug(hospital.admin, { generic: "Amoxicillin", schedule: "H", lasaGroup: "AMOX-AMOXAPINE" });
  220 |   await receiveBatch(hospital.admin, amox, { number: `LATE-${stamp()}`, expiry: inDays(400), quantity: 50 });
  221 |   const early = `EARLY-${stamp()}`;
  222 |   await receiveBatch(hospital.admin, amox, { number: early, expiry: inDays(90), quantity: 50 });
  223 |   const rx = await prescribe(hospital, request, { lines: [{ drug: amox, quantity: 15 }] });
  224 | 
  225 |   const pharmacist = await newPharmacist(hospital, "Counter Pharmacist");
  226 |   const page = pharmacist.page;
  227 |   await openRxQueue(page);
  228 |   await page.getByRole("textbox", { name: /search/i }).first().fill(rx.uhid);
  229 |   const row = page.getByRole("row").filter({ hasText: rx.uhid });
  230 |   await expect(row).toHaveCount(1, { timeout: 15_000 });
  231 | 
  232 |   // Review: the detail names the look-alike before the pharmacist approves.
  233 |   await row.getByRole("button", { name: "View prescription details" }).click();
  234 |   const detail = page.getByRole("dialog").last();
  235 |   await expect(detail.getByText(amox.name).first()).toBeVisible();
  236 |   await expect(
  237 |     detail.getByText(/look-alike sound-alike medicine \(group AMOX-AMOXAPINE\)/).first(),
  238 |     "the look-alike is named before approval",
  239 |   ).toBeVisible();
  240 |   await expectScreenAccessible(page, "pharmacy-rx-detail");
  241 |   await detail.getByRole("button", { name: "Approve & Create Billing" }).click();
  242 |   const review = page.getByRole("dialog").last();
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
> 260 |   await dispense.getByRole("button", { name: "Dispense", exact: true }).click();
      |                                                                         ^ Error: locator.click: Target page, context or browser has been closed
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
  343 |   await expect(unpaid).toBeVisible({ timeout: 15_000 });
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
```