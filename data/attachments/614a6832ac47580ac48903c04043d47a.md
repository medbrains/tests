# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/print-documents.spec.ts >> pharmacy prints the NDPS register for a month
- Location: e2e/journeys/print-documents.spec.ts:91:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: browserContext.waitForEvent: Target page, context or browser has been closed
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
              - paragraph [ref=f1e61]: E2E Pharmacist mxzvu5k7
              - paragraph [ref=f1e62]: pharmacist
    - navigation [ref=f1e63]:
      - generic [ref=f1e66]:
        - generic [ref=f1e67]:
          - heading "Pharmacy" [level=2] [ref=f1e73]
          - link "All apps" [ref=f1e74] [cursor=pointer]:
            - /url: /home
          - separator [ref=f1e82]
        - generic [ref=f1e83]:
          - link [ref=f1e84] [cursor=pointer]:
            - /url: /pharmacy
            - generic [aria-hidden] [ref=f1e87]: Rx
            - generic [ref=f1e88]: Pharmacy
            - button "Add to favourites" [ref=f1e90]
          - link [ref=f1e94] [cursor=pointer]:
            - /url: /ward-stock
            - generic [ref=f1e101]: Ward Stock
            - button "Add to favourites" [ref=f1e103]
          - link [ref=f1e107] [cursor=pointer]:
            - /url: /pharmacy/finance
            - generic [aria-hidden] [ref=f1e110]: PhF
            - generic [ref=f1e111]: Pharmacy Finance
            - button "Add to favourites" [ref=f1e113]
          - link [ref=f1e117] [cursor=pointer]:
            - /url: /pharmacy/fulfilment
            - generic [aria-hidden] [ref=f1e120]: Pck
            - generic [ref=f1e121]: Fulfilment Queue
            - button "Add to favourites" [ref=f1e123]
          - link [ref=f1e127] [cursor=pointer]:
            - /url: /pharmacy/deliveries
            - generic [aria-hidden] [ref=f1e130]: Del
            - generic [ref=f1e131]: Home Deliveries
            - button "Add to favourites" [ref=f1e133]
          - link [ref=f1e137] [cursor=pointer]:
            - /url: /pharmacy/online-orders
            - generic [aria-hidden] [ref=f1e140]: Onl
            - generic [ref=f1e141]: Online orders
            - button "Add to favourites" [ref=f1e143]
          - link [ref=f1e147] [cursor=pointer]:
            - /url: /pharmacy/h1-register
            - generic [aria-hidden] [ref=f1e150]: H1
            - generic [ref=f1e151]: H1 register
            - button "Add to favourites" [ref=f1e153]
          - link [ref=f1e157] [cursor=pointer]:
            - /url: /pharmacy/quarantine
            - generic [aria-hidden] [ref=f1e160]: Qtn
            - generic [ref=f1e161]: Returns quarantine
            - button "Add to favourites" [ref=f1e163]
          - link [ref=f1e167] [cursor=pointer]:
            - /url: /pharmacy/nppa-ceilings
            - generic [aria-hidden] [ref=f1e170]: NPPA
            - generic [ref=f1e171]: NPPA ceilings
            - button "Add to favourites" [ref=f1e173]
          - link [ref=f1e177] [cursor=pointer]:
            - /url: /pharmacy/dispatch
            - generic [aria-hidden] [ref=f1e180]: Col
            - generic [ref=f1e181]: Collection Counter
            - button "Add to favourites" [ref=f1e183]
      - generic [ref=f1e187]:
        - separator
        - button "Collapse" [ref=f1e189] [cursor=pointer]:
          - paragraph [ref=f1e194]: Collapse
        - paragraph [ref=f1e196]: v3.36.1 · 9d0d3fe · Dec 23, 2026
    - main [ref=f1e197]:
      - navigation "Breadcrumb" [ref=f1e199]:
        - list [ref=f1e200]:
          - listitem [ref=f1e201]:
            - generic [ref=f1e202]: Pharmacy
      - generic [ref=f1e204]:
        - generic [ref=f1e207]:
          - generic [aria-hidden] [ref=f1e208]: Rx
          - generic [ref=f1e209]:
            - heading "Pharmacy" [level=1] [ref=f1e210]
            - paragraph [ref=f1e211]: Drug inventory & dispensing
        - generic [ref=f1e212]:
          - generic [ref=f1e213]:
            - tablist [ref=f1e214]:
              - tab "Rx Queue" [ref=f1e215] [cursor=pointer]
              - tab "POS Counter" [ref=f1e222] [cursor=pointer]
              - tab "Orders" [ref=f1e229] [cursor=pointer]
              - tab "Drug Catalog" [ref=f1e231] [cursor=pointer]
              - tab "Stock" [ref=f1e233] [cursor=pointer]
              - tab "NDPS Register" [selected] [ref=f1e235] [cursor=pointer]
            - button "More (5)" [ref=f1e238] [cursor=pointer]
          - generic "Pharmacy dispensing workflow" [ref=f1e244]:
            - generic [ref=f1e245]:
              - button "1 Select Rx" [ref=f1e247] [cursor=pointer]:
                - generic [ref=f1e248]: "1"
                - generic [ref=f1e249]: Select Rx
              - button "2 Safety & FEFO Check" [ref=f1e253] [cursor=pointer]:
                - generic [ref=f1e254]: "2"
                - generic [ref=f1e255]: Safety & FEFO Check
              - button "3 Dispense & Label" [ref=f1e259] [cursor=pointer]:
                - generic [ref=f1e260]: "3"
                - generic [ref=f1e261]: Dispense & Label
              - button "4 Bill & Handover" [ref=f1e265] [cursor=pointer]:
                - generic [ref=f1e266]: "4"
                - generic [ref=f1e267]: Bill & Handover
            - generic [ref=f1e268]:
              - button "Drug Interactions" [ref=f1e269] [cursor=pointer]
              - button "Formulary Check" [ref=f1e275] [cursor=pointer]
              - paragraph [ref=f1e284]: FEFO · LIVE
          - tabpanel "NDPS Register" [ref=f1e285]:
            - generic [ref=f1e286]:
              - generic [ref=f1e287]:
                - button "Manual Entry" [ref=f1e288] [cursor=pointer]
                - button "NDPS register" [expanded] [ref=f1e293] [cursor=pointer]
              - generic [ref=f1e301]:
                - generic [ref=f1e303]:
                  - generic [ref=f1e304]:
                    - textbox "Search table" [ref=f1e311]:
                      - /placeholder: Search register
                    - combobox "Action" [ref=f1e314] [cursor=pointer]
                  - button "Export CSV" [ref=f1e316] [cursor=pointer]
                - separator [ref=f1e321]
                - heading "No data found" [level=4] [ref=f1e325]
  - dialog "NDPS register" [ref=f1e326]:
    - generic [ref=f1e327]:
      - generic "Month" [ref=f1e328]:
        - generic [ref=f1e330]:
          - generic [ref=f1e331]:
            - button [ref=f1e332] [cursor=pointer]
            - button "2026" [ref=f1e335] [cursor=pointer]
            - button [ref=f1e336] [cursor=pointer]
          - table [ref=f1e339] [cursor=pointer]:
            - rowgroup [ref=f1e340]:
              - row [ref=f1e341]:
                - cell [ref=f1e342]:
                  - button "Jan" [ref=f1e343]
                - cell [ref=f1e344]:
                  - button "Feb" [ref=f1e345]
                - cell [ref=f1e346]:
                  - button "Mar" [ref=f1e347]
              - row [ref=f1e348]:
                - cell [ref=f1e349]:
                  - button "Apr" [ref=f1e350]
                - cell [ref=f1e351]:
                  - button "May" [ref=f1e352]
                - cell [ref=f1e353]:
                  - button "Jun" [ref=f1e354]
              - row [ref=f1e355]:
                - cell [ref=f1e356]:
                  - button "Jul" [ref=f1e357]
                - cell [ref=f1e358]:
                  - button "Aug" [ref=f1e359]
                - cell [ref=f1e360]:
                  - button "Sep" [ref=f1e361]
              - row [ref=f1e362]:
                - cell [ref=f1e363]:
                  - button "Oct" [ref=f1e364]
                - cell [ref=f1e365]:
                  - button "Nov" [ref=f1e366]
                - cell [ref=f1e367]:
                  - button "Dec" [ref=f1e368]
      - button "Print" [ref=f1e369] [cursor=pointer]
```

# Test source

```ts
  1   | /**
  2   |  * Every printed document sits on the screen that holds its record, offers
  3   |  * only what the reader may print, and prints what the record says.
  4   |  *
  5   |  * Before this, 105 print documents existed and one screen could reach them;
  6   |  * 48 of their handlers read tables no migration creates and failed on every
  7   |  * call. A nurse could not print a treatment chart, quality could not print an
  8   |  * incident, pharmacy could not print the NDPS register.
  9   |  */
  10  | import type { Page } from "@playwright/test";
  11  | import { api } from "../helpers/api";
  12  | import { admitToIpd, createPatientApi } from "../helpers/journey-steps";
  13  | import { expect, test } from "./support/world";
  14  | 
  15  | /**
  16  |  * The sheet prints itself and closes on load; headless Chromium's print()
  17  |  * returns at once, so the sheet would be gone before anyone read it.
  18  |  */
  19  | async function keepSheetsOpen(page: Page) {
  20  |   await page.context().addInitScript(() => {
  21  |     window.print = () => undefined;
  22  |     window.close = () => undefined;
  23  |   });
  24  | }
  25  | 
  26  | /** Pick a document from a print menu and return the sheet it opened. */
  27  | async function printFrom(page: Page, menuLabel: string | RegExp, documentLabel: string) {
  28  |   await keepSheetsOpen(page);
  29  |   await page.getByRole("button", { name: menuLabel }).first().click();
  30  |   const [sheet] = await Promise.all([
  31  |     page.context().waitForEvent("page"),
  32  |     page.getByRole("menuitem", { name: documentLabel, exact: true }).click(),
  33  |   ]);
  34  |   await sheet.waitForLoadState();
  35  |   return sheet;
  36  | }
  37  | 
  38  | test("a nurse prints an admission's treatment chart, and is not offered its bill", async ({
  39  |   hospital,
  40  | }) => {
  41  |   const patient = await createPatientApi(hospital.admin);
  42  |   const admissionId = await admitToIpd(hospital.admin, { patientId: patient.id });
  43  | 
  44  |   const nurse = await hospital.as("nurse");
  45  |   await nurse.goto(`/ipd/admissions/${admissionId}`);
  46  |   await nurse.getByRole("button", { name: "Print admission documents" }).click();
  47  |   // The chart is ward work; the interim bill is billing's, and a nurse who
  48  |   // cannot read the invoice must not be handed a button that 403s.
  49  |   await expect(nurse.getByRole("menuitem", { name: "Treatment chart", exact: true })).toBeVisible();
  50  |   await expect(nurse.getByRole("menuitem", { name: "IPD interim bill" })).toHaveCount(0);
  51  |   await nurse.keyboard.press("Escape");
  52  | 
  53  |   const sheet = await printFrom(nurse, "Print admission documents", "Treatment chart");
  54  |   await expect(sheet.getByRole("heading", { name: "Treatment chart" })).toBeVisible();
  55  |   await expect(sheet.getByText(patient.uhid).first()).toBeVisible();
  56  | });
  57  | 
  58  | test("quality prints an incident from its row and the report carries what was filed", async ({
  59  |   hospital,
  60  | }) => {
  61  |   const title = `Fall near bed ${crypto.randomUUID().slice(0, 6)}`;
  62  |   const incident = await api<{ id: string; incident_number: string }>(
  63  |     hospital.admin,
  64  |     "POST",
  65  |     "/api/quality/incidents",
  66  |     {
  67  |       title,
  68  |       incident_type: "fall",
  69  |       severity: "minor",
  70  |       incident_date: new Date().toISOString().slice(0, 10),
  71  |       immediate_action: "Patient helped back to bed, vitals checked",
  72  |     },
  73  |   );
  74  | 
  75  |   const quality = await hospital.as("quality_officer");
  76  |   await quality.goto("/quality");
  77  |   await quality.getByRole("tab", { name: "Incidents" }).click();
  78  |   // A long register renders only the rows in view; scroll it, as the officer
  79  |   // would, until today's report is on screen.
  80  |   const printButton = quality.getByRole("button", { name: `Print ${incident.incident_number}` });
  81  |   await quality.getByRole("columnheader", { name: "Incident #" }).hover();
  82  |   await expect(async () => {
  83  |     if (!(await printButton.isVisible())) await quality.mouse.wheel(0, 300);
  84  |     await expect(printButton).toBeVisible({ timeout: 500 });
  85  |   }).toPass({ timeout: 20_000 });
  86  |   const sheet = await printFrom(quality, `Print ${incident.incident_number}`, "Incident report");
  87  |   await expect(sheet.getByText(incident.incident_number).first()).toBeVisible();
  88  |   await expect(sheet.getByText("Patient helped back to bed, vitals checked")).toBeVisible();
  89  | });
  90  | 
  91  | test("pharmacy prints the NDPS register for a month", async ({ hospital }) => {
  92  |   const pharmacist = await hospital.as("pharmacist");
  93  |   await pharmacist.goto("/pharmacy");
  94  |   await pharmacist.getByRole("tab", { name: "NDPS Register" }).click();
  95  |   await keepSheetsOpen(pharmacist);
  96  |   await pharmacist.getByRole("button", { name: "NDPS register" }).click();
  97  |   const month = new Date().toLocaleString("en-US", { month: "short" });
  98  |   await pharmacist.getByRole("dialog").getByRole("button", { name: month, exact: true }).click();
  99  |   const [sheet] = await Promise.all([
> 100 |     pharmacist.context().waitForEvent("page"),
      |                          ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
  101 |     pharmacist.getByRole("button", { name: "Print", exact: true }).click(),
  102 |   ]);
  103 |   await sheet.waitForLoadState();
  104 |   await expect(sheet.getByRole("heading", { name: "NDPS register" })).toBeVisible();
  105 | });
  106 | 
```