# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-pharmacy-dispense.spec.ts >> Pharmacy Dispensing — UI >> pharmacist dispenses a pending order from the Orders tab
- Location: e2e/scenarios/ui-pharmacy-dispense.spec.ts:80:3

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('dialog', { name: 'Dispense unpaid?' })
Expected substring: "outstanding balance"
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toContainText" getByRole('dialog', { name: 'Dispense unpaid?' }) with timeout 10000ms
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
  - text: E
  - paragraph: E2E Pharmacist mxx1d4y4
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
  - paragraph: v3.36.1 · 781d226 · Dec 21, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Pharmacy
  - heading "Pharmacy" [level=1]
  - paragraph: Drug inventory & dispensing
  - tablist:
    - tab "Rx Queue":
      - img
      - text: Rx Queue
    - tab "POS Counter":
      - img
      - text: POS Counter
    - tab "Orders" [selected]
    - tab "Drug Catalog"
    - tab "Stock"
    - tab "NDPS Register"
  - button "More (5)"
  - button "1 Select Rx"
  - button "2 Safety & FEFO Check"
  - button "3 Dispense & Label"
  - button "4 Bill & Handover"
  - button "Drug Interactions":
    - img
    - text: Drug Interactions
  - button "Formulary Check":
    - img
    - text: Formulary Check
  - paragraph: FEFO · LIVE
  - tabpanel "Orders":
    - combobox "Filter by status"
    - img
    - switch "Camp exceptions to review Camp dispenses the schedule gate refused at sync"
    - text: Camp exceptions to review
    - paragraph: Camp dispenses the schedule gate refused at sync
    - button "Drug Interactions":
      - img
      - text: Drug Interactions
    - button "Formulary Check":
      - img
      - text: Formulary Check
    - button "New Order":
      - img
      - text: New Order
    - button "OTC Sale":
      - img
      - text: OTC Sale
    - alert "Patient alerts couldn't load. Check allergies before prescribing":
      - img
      - text: Patient alerts couldn't load. Check allergies before prescribing
      - button "Try again"
    - table:
      - rowgroup:
        - row "Patient Type Sort by Status Date Actions":
          - columnheader "Patient"
          - columnheader "Type"
          - columnheader "Sort by Status":
            - button "Sort by Status": Status
          - columnheader "Date"
          - columnheader "Actions"
      - rowgroup:
        - row "E2E1797843996387 Patient1797843996387 UHID-00009 Prescription ordered 12/21/2026 View pharmacy order Dispense pharmacy order Cancel pharmacy order":
          - cell "E2E1797843996387 Patient1797843996387 UHID-00009":
            - paragraph: E2E1797843996387 Patient1797843996387
            - paragraph: UHID-00009
          - cell "Prescription":
            - img
            - text: Prescription
          - cell "ordered":
            - img
            - text: ordered
          - cell "12/21/2026":
            - paragraph: 12/21/2026
          - cell "View pharmacy order Dispense pharmacy order Cancel pharmacy order":
            - button "View pharmacy order":
              - img
            - button "Dispense pharmacy order":
              - img
            - button "Cancel pharmacy order":
              - img
    - separator
    - paragraph: Showing 1–1 of 1 items
```

# Test source

```ts
  25  |   test("pharmacist sees Pharmacy page with Rx Queue tab", async ({ page }) => {
  26  |     const identity = getE2EIdentity("pharmacist");
  27  |     await loginAsRole(page, identity.username, identity.password);
  28  |     await navigateTo(page, "/pharmacy");
  29  | 
  30  |     await expect(
  31  |       page.getByRole("heading", { name: /Pharmacy/i }),
  32  |     ).toBeVisible({ timeout: 10_000 });
  33  |     await expect(
  34  |       page.getByRole("tab", { name: /Rx Queue/i }),
  35  |     ).toBeVisible();
  36  |   });
  37  | 
  38  |   test("NDPS register tab is accessible to pharmacist", async ({ page }) => {
  39  |     const identity = getE2EIdentity("pharmacist");
  40  |     await loginAsRole(page, identity.username, identity.password);
  41  |     await navigateTo(page, "/pharmacy");
  42  | 
  43  |     await expect(
  44  |       page.getByRole("tab", { name: /NDPS/i }),
  45  |     ).toBeVisible({ timeout: 10_000 });
  46  |   });
  47  | 
  48  |   test("prescription created by doctor appears in Rx Queue", async ({
  49  |     page,
  50  |     request,
  51  |   }) => {
  52  |     const pharmacistIdentity = getE2EIdentity("pharmacist");
  53  |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  54  | 
  55  |     const patient = await createPatientApi(doctorCtx);
  56  |     const opdDept = await getOpdDept(doctorCtx);
  57  |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  58  |       departmentId: opdDept.id,
  59  |     });
  60  |     // The drug is picked by someone who manages stock; a doctor cannot see it.
  61  |     const drug = await getFirstDrug(await getAuthContextFromCookies(request));
  62  |     await createPrescription(doctorCtx, encounterId, { drugId: drug.id });
  63  | 
  64  |     await loginAsRole(page, pharmacistIdentity.username, pharmacistIdentity.password);
  65  |     // The queue shows the 50 oldest; a pharmacist reaches one patient's
  66  |     // prescriptions from that patient (search is the queued "search by" work).
  67  |     await navigateTo(page, `/pharmacy?patient_id=${patient.id}`);
  68  | 
  69  |     // Click Rx Queue tab
  70  |     await page.getByRole("tab", { name: /Rx Queue/i }).click();
  71  |     const rxPanel = page.getByRole("tabpanel");
  72  |     await expect(rxPanel).toBeVisible({ timeout: 8_000 });
  73  | 
  74  |     // Patient should surface in the prescription queue
  75  |     await expect(
  76  |       rxPanel.getByText(new RegExp(patient.first_name, "i")),
  77  |     ).toBeVisible({ timeout: 12_000 });
  78  |   });
  79  | 
  80  |   test("pharmacist dispenses a pending order from the Orders tab", async ({
  81  |     page,
  82  |     request,
  83  |   }) => {
  84  |     const pharmacistIdentity = getE2EIdentity("pharmacist");
  85  |     const pharmacistCtx = await loginAsRoleApi(request, "pharmacist");
  86  |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  87  | 
  88  |     const patient = await createPatientApi(doctorCtx);
  89  |     const opdDept = await getOpdDept(doctorCtx);
  90  |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  91  |       departmentId: opdDept.id,
  92  |     });
  93  |     const drug = await getFirstDrug(await getAuthContextFromCookies(request));
  94  |     const prescriptionId = await createPrescription(doctorCtx, encounterId, { drugId: drug.id });
  95  | 
  96  |     // Create a pharmacy order so it shows in the UI queue
  97  |     await createPharmacyOrder(pharmacistCtx, {
  98  |       patientId: patient.id,
  99  |       prescriptionId,
  100 |     });
  101 | 
  102 |     await loginAsRole(page, pharmacistIdentity.username, pharmacistIdentity.password);
  103 |     // The list itself names the patient: a pharmacist off the care team is
  104 |     // refused the patient's record, so a row that fetched it read "Unresolved".
  105 |     const recordFetches: string[] = [];
  106 |     page.on("request", (req) => {
  107 |       if (new URL(req.url()).pathname === `/api/patients/${patient.id}`) {
  108 |         recordFetches.push(req.url());
  109 |       }
  110 |     });
  111 |     // The queue shows the 50 oldest; a pharmacist reaches one patient's
  112 |     // prescriptions from that patient (search is the queued "search by" work).
  113 |     await navigateTo(page, `/pharmacy?patient_id=${patient.id}`);
  114 |     // An order made from the reviewed prescription waits on Orders.
  115 |     await page.getByRole("tab", { name: "Orders" }).click();
  116 |     const row = page.getByRole("row", { name: new RegExp(patient.first_name, "i") });
  117 |     await expect(row).toBeVisible({ timeout: 12_000 });
  118 |     await expect(row).toContainText(patient.uhid);
  119 |     expect(recordFetches, "the Orders row fetched the patient record").toEqual([]);
  120 | 
  121 |     await row.getByRole("button", { name: "Dispense pharmacy order" }).click();
  122 |     // The order's bill is unpaid: the pharmacist says why, rather than being
  123 |     // turned away or dispensing silently.
  124 |     const unpaid = page.getByRole("dialog", { name: "Dispense unpaid?" });
> 125 |     await expect(unpaid).toContainText("outstanding balance");
      |                          ^ Error: expect(locator).toContainText(expected) failed
  126 |     await unpaid.getByLabel("Why dispense before payment").fill("Credit patient — billed on account");
  127 |     await unpaid.getByRole("button", { name: "Dispense unpaid" }).click();
  128 |     await expect(unpaid).toBeHidden();
  129 |     await expect(row.getByRole("button", { name: "Dispense pharmacy order" })).toHaveCount(0, {
  130 |       timeout: 10_000,
  131 |     });
  132 |   });
  133 | });
  134 | 
```