# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/storefront-p2.spec.ts >> an out-of-stock medicine goes out as a substitute the doctor and the patient approved
- Location: e2e/journeys/storefront-p2.spec.ts:122:1

# Error details

```
Test timeout of 240000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tabpanel').locator('.mantine-Card-root').filter({ hasText: 'UHID-00010' }).getByRole('button', { name: 'Decide substitute' })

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
            - paragraph [ref=e61]: E2E Super Admin mxitchi6
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good morning, E2E Super Admin mxitchi6
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Fri, Dec 11, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - paragraph [ref=e95]: Nothing waiting for you.
      - region "Favourites" [ref=e96]:
        - generic [ref=e98]:
          - heading "Favourites" [level=2] [ref=e99]
          - paragraph [ref=e100]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e101]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e102]:
        - heading "Your apps" [level=2] [ref=e105]
        - generic [ref=e106]:
          - link [ref=e108] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e113]: Pharmacy
          - link [ref=e115] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e120]: Human Resources
          - link [ref=e122] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e128]: Inventory & Stores
          - link [ref=e130] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e138]: Reports & Analytics
          - link [ref=e140] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e145]: Admin
        - paragraph [ref=e146]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
```

# Test source

```ts
  51  |     phone: "9000000099",
  52  |   });
  53  |   const tenant = await api<{ code: string }>(hospital.admin, "GET", "/api/setup/tenant");
  54  |   return tenant.code;
  55  | }
  56  | 
  57  | /** A medicine listed online with `stock` units (none: out of stock). */
  58  | async function medicine(
  59  |   admin: AuthContext,
  60  |   name: string,
  61  |   inn: string,
  62  |   opts: { schedule?: string; stock: number },
  63  | ): Promise<string> {
  64  |   const item = await api<{ id: string }>(admin, "POST", "/api/pharmacy/catalog", {
  65  |     code: `P2${tag()}`,
  66  |     name,
  67  |     generic_name: inn,
  68  |     inn_name: inn,
  69  |     base_price: 10,
  70  |     tax_percent: 5,
  71  |     reorder_level: 0,
  72  |     drug_schedule: opts.schedule ?? "OTC",
  73  |   });
  74  |   await api(admin, "PUT", `/api/pharmacy/storefront/catalog/${item.id}`, {
  75  |     sold_online: true,
  76  |     online_reserve_floor: 0,
  77  |   });
  78  |   if (opts.stock > 0) {
  79  |     await api(admin, "POST", "/api/pharmacy/batches", {
  80  |       catalog_item_id: item.id,
  81  |       batch_number: `B${tag()}`,
  82  |       expiry_date: `${new Date().getFullYear() + 2}-12-31`,
  83  |       quantity_received: opts.stock,
  84  |       selling_rate: 10,
  85  |       mrp: 12,
  86  |     });
  87  |   }
  88  |   return item.id;
  89  | }
  90  | 
  91  | /** The patient signs in to the store with the code texted to them. */
  92  | async function signIn(hospital: Hospital, code: string, phone: string): Promise<Page> {
  93  |   const store = await hospital.asPublic();
  94  |   await store.goto(`/store/${code}`);
  95  |   await store.getByRole("textbox", { name: "Mobile number" }).fill(phone);
  96  |   await store.getByRole("button", { name: "Send code" }).click();
  97  |   await store.getByRole("textbox", { name: "Code" }).fill(await latestPortalCode(phone));
  98  |   await store.getByRole("button", { name: "Sign in" }).click();
  99  |   return store;
  100 | }
  101 | 
  102 | /** A patient with a prescription for `drug` written by the doctor. */
  103 | async function prescribed(hospital: Hospital, request: Parameters<typeof loginAsRoleApi>[0], drug: string, name: string) {
  104 |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  105 |   const phone = `9${String(Date.now()).slice(-9)}`;
  106 |   const patient = await createPatientApi(hospital.admin, { phone });
  107 |   const visit = await createEncounter(doctorCtx, patient.id);
  108 |   await api(doctorCtx, "POST", `/api/opd/encounters/${visit}/prescriptions`, {
  109 |     items: [{ drug_name: name, catalog_item_id: drug, dosage: "1 tab", frequency: "OD", duration: "10 days", route: "oral" }],
  110 |   });
  111 |   return { patient, phone };
  112 | }
  113 | 
  114 | /** Order the prescription from the store's "My prescriptions" and place it. */
  115 | async function orderPrescription(store: Page) {
  116 |   await store.getByRole("tab", { name: "My prescriptions" }).click();
  117 |   await store.getByRole("button", { name: "Order these medicines" }).first().click();
  118 |   await store.getByRole("button", { name: "Place order" }).click();
  119 |   await expect(store.getByText("Order placed")).toBeVisible();
  120 | }
  121 | 
  122 | test("an out-of-stock medicine goes out as a substitute the doctor and the patient approved", async ({
  123 |   hospital,
  124 |   request,
  125 | }) => {
  126 |   test.setTimeout(240_000);
  127 |   const code = await openStore(hospital);
  128 |   const inn = `amoxicillin ${tag().toLowerCase()}`;
  129 |   const prescribedName = `Amoxone ${tag()}`;
  130 |   const substituteName = `Amoxtwo ${tag()}`;
  131 |   const drug = await medicine(hospital.admin, prescribedName, inn, { schedule: "H", stock: 0 });
  132 |   await medicine(hospital.admin, substituteName, inn, { schedule: "H", stock: 100 });
  133 |   const { patient, phone } = await prescribed(hospital, request, drug, prescribedName);
  134 |   const store = await signIn(hospital, code, phone);
  135 |   await orderPrescription(store);
  136 | 
  137 |   const pharmacist = await hospital.as("pharmacist");
  138 |   await pharmacist.goto("/pharmacy/online-orders");
  139 |   await pharmacist.getByRole("row").filter({ hasText: patient.first_name }).getByRole("button", { name: "Verify" }).click();
  140 |   await pharmacist.getByRole("button", { name: "Find a substitute" }).click();
  141 |   const panel = pharmacist.getByRole("dialog", { name: "Find a substitute" });
  142 |   await panel.getByRole("combobox", { name: "Substitute" }).click();
  143 |   await pharmacist.getByRole("option", { name: new RegExp(substituteName) }).click();
  144 |   await panel.getByRole("button", { name: "Propose substitute" }).click();
  145 |   await expect(pharmacist.getByText("Substitute proposed")).toBeVisible();
  146 | 
  147 |   const doctor = await hospital.as("doctor");
  148 |   await doctor.goto("/doctor/signoffs");
  149 |   await doctor.getByRole("tab", { name: /Substitute/ }).click();
  150 |   const entry = doctor.getByRole("tabpanel").locator(".mantine-Card-root").filter({ hasText: patient.uhid });
> 151 |   await entry.getByRole("button", { name: "Decide substitute" }).click();
      |                                                                  ^ Error: locator.click: Target page, context or browser has been closed
  152 |   await doctor.getByRole("dialog").getByRole("button", { name: "Approve" }).click();
  153 |   await expect(doctor.getByText("Substitute approved")).toBeVisible();
  154 | 
  155 |   await store.getByRole("tab", { name: "Orders" }).click();
  156 |   await store.getByRole("button", { name: "Accept substitute" }).click();
  157 |   await expect(store.getByText(`${substituteName} ×`)).toBeVisible();
  158 | 
  159 |   await pharmacist.reload();
  160 |   await pharmacist.getByRole("row").filter({ hasText: patient.first_name }).getByRole("button", { name: "Verify" }).click();
  161 |   await pharmacist.getByRole("button", { name: "Save verdict" }).click();
  162 |   await expect(pharmacist.getByText("Sent to fulfilment")).toBeVisible();
  163 | 
  164 |   expect(
  165 |     db(
  166 |       `SELECT s.prescriber_consent_method || '|' || s.patient_consent_method || '|' || c.name \
  167 |          FROM pharmacy_substitutions s JOIN pharmacy_catalog c ON c.id = s.substituted_drug_id \
  168 |         WHERE s.original_drug_id = '${uuid(drug)}'`,
  169 |     ),
  170 |   ).toBe(`sign_off|portal|${substituteName}`);
  171 | });
  172 | 
  173 | test("an out-of-stock medicine is printed for the patient's own choice of pharmacy", async ({
  174 |   hospital,
  175 |   request,
  176 | }) => {
  177 |   test.setTimeout(180_000);
  178 |   const code = await openStore(hospital);
  179 |   const name = `Outsidamol ${tag()}`;
  180 |   const drug = await medicine(hospital.admin, name, `outsidamol ${tag().toLowerCase()}`, {
  181 |     schedule: "H",
  182 |     stock: 0,
  183 |   });
  184 |   const { phone } = await prescribed(hospital, request, drug, name);
  185 |   const store = await signIn(hospital, code, phone);
  186 |   await orderPrescription(store);
  187 | 
  188 |   await store.getByRole("tab", { name: "Orders" }).click();
  189 |   await store.getByRole("button", { name: "Buy elsewhere: print my prescription" }).click();
  190 |   const sheet = store.getByRole("dialog", { name: "Prescription for another pharmacy" });
  191 |   await expect(sheet).toContainText(name);
  192 |   await expect(sheet).toContainText("any licensed pharmacy of your choice");
  193 |   await expect(sheet).not.toContainText("partner pharmacy");
  194 | 
  195 |   expect(
  196 |     db(
  197 |       `SELECT p.requested_by_patient::text || '|' || (p.partner IS NULL)::text || '|' || o.status \
  198 |          FROM prescription_outside_prints p JOIN pharmacy_store_orders o ON o.id = p.store_order_id \
  199 |          JOIN pharmacy_store_order_lines l ON l.store_order_id = o.id \
  200 |         WHERE l.catalog_item_id = '${uuid(drug)}'`,
  201 |     ),
  202 |   ).toBe("true|true|closed");
  203 | });
  204 | 
  205 | test("a returned sealed pack goes back to stock and an opened one to quarantine", async ({
  206 |   hospital,
  207 | }) => {
  208 |   test.setTimeout(240_000);
  209 |   const code = await openStore(hospital);
  210 |   const sealedName = `Sealamol ${tag()}`;
  211 |   const openedName = `Openamol ${tag()}`;
  212 |   const sealed = await medicine(hospital.admin, sealedName, "cetirizine", { stock: 50 });
  213 |   const opened = await medicine(hospital.admin, openedName, "loratadine", { stock: 50 });
  214 |   const phone = `9${String(Date.now()).slice(-9)}`;
  215 |   await createPatientApi(hospital.admin, { phone });
  216 |   const store = await signIn(hospital, code, phone);
  217 |   for (const name of [sealedName, openedName]) {
  218 |     await store.getByRole("tab", { name: "Shop" }).click();
  219 |     await store.getByRole("textbox", { name: "Search medicines" }).fill(name);
  220 |     // The card named for it, not the first card: until the search answers, the
  221 |     // list still shows every medicine, and a prescription-only one cannot be bought.
  222 |     await store
  223 |       .locator(".mantine-Card-root")
  224 |       .filter({ hasText: name })
  225 |       .getByRole("button", { name: "Add to cart" })
  226 |       .click();
  227 |   }
  228 |   await store.getByRole("tab", { name: "Cart" }).click();
  229 |   await store.getByRole("button", { name: "Place order" }).click();
  230 |   await expect(store.getByText("Order placed")).toBeVisible();
  231 |   const order = db(
  232 |     `SELECT s.pharmacy_order_id FROM pharmacy_store_orders s JOIN pharmacy_store_order_lines l \
  233 |        ON l.store_order_id = s.id WHERE l.catalog_item_id = '${uuid(sealed)}'`,
  234 |   );
  235 |   // Dispensed at the counter (dispensing has its own journeys).
  236 |   await dispensePharmacyOrder(hospital.admin, uuid(order), {
  237 |     unpaidOverrideReason: "Paid at collection",
  238 |   });
  239 | 
  240 |   await store.reload();
  241 |   await store.getByRole("tab", { name: "Orders" }).click();
  242 |   await store.getByRole("button", { name: "Return medicines" }).click();
  243 |   const form = store.getByRole("dialog", { name: "Return medicines" });
  244 |   await form.getByRole("textbox", { name: sealedName }).fill("1");
  245 |   await form.getByRole("textbox", { name: openedName }).fill("1");
  246 |   await form.getByRole("button", { name: "Ask to return" }).click();
  247 |   await expect(store.getByText("Return requested")).toBeVisible();
  248 | 
  249 |   const pharmacist = await hospital.as("pharmacist");
  250 |   await pharmacist.goto("/pharmacy/online-orders");
  251 |   await pharmacist.getByRole("tab", { name: "Returns" }).click();
```