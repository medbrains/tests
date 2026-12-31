# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/print-documents.spec.ts >> quality prints an incident from its row and the report carries what was filed
- Location: e2e/journeys/print-documents.spec.ts:58:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: browserContext.waitForEvent: Target page, context or browser has been closed
```

# Page snapshot

```yaml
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
            - paragraph [ref=f1e61]: E2E Quality Officer mybcm0nf
            - paragraph [ref=f1e62]: quality officer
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
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e110]: HP
          - generic [ref=f1e111]: Health Pulse
          - button "Add to favourites" [ref=f1e113]
        - link [ref=f1e117] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f1e120]: HI
          - generic [ref=f1e121]: Health intelligence
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f1e130]: OS
          - generic [ref=f1e131]: Order Sets
          - button "Add to favourites" [ref=f1e133]
        - link [ref=f1e137] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f1e140]: QA
          - generic [ref=f1e141]: Quality
          - button "Add to favourites" [ref=f1e143]
        - link [ref=f1e147] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e150]: Reg
          - generic [ref=f1e151]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f1e160]: DP
          - generic [ref=f1e161]: Privacy & CERT-In
          - button "Add to favourites" [ref=f1e163]
        - link [ref=f1e167] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f1e174]: ABDM dashboard
          - button "Add to favourites" [ref=f1e176]
      - generic [ref=f1e180]:
        - separator [ref=f1e181]
        - button "Admin" [ref=f1e183] [cursor=pointer]:
          - generic [aria-hidden] [ref=f1e186]: Usr
    - generic [ref=f1e191]:
      - separator
      - button "Collapse" [ref=f1e193] [cursor=pointer]:
        - paragraph [ref=f1e198]: Collapse
      - paragraph [ref=f1e200]: v3.36.1 · 7bf8315 · Dec 31, 2026
  - main [ref=f1e201]:
    - navigation "Breadcrumb" [ref=f1e203]:
      - list [ref=f1e204]:
        - listitem [ref=f1e205]:
          - generic [ref=f1e206]: Quality
    - generic [ref=f1e208]:
      - generic [ref=f1e211]:
        - generic [aria-hidden] [ref=f1e212]: QA
        - generic [ref=f1e213]:
          - heading "Quality Management" [level=1] [ref=f1e214]
          - paragraph [ref=f1e215]: Indicators, documents, incidents, committees, accreditation, and audits
      - generic [ref=f1e216]:
        - tablist [ref=f1e217]:
          - tab "Indicators" [ref=f1e218] [cursor=pointer]
          - tab "Documents" [ref=f1e225] [cursor=pointer]
          - tab "Incidents" [selected] [ref=f1e231] [cursor=pointer]
          - tab "Committees" [ref=f1e236] [cursor=pointer]
          - tab "Accreditation" [ref=f1e244] [cursor=pointer]
          - tab "Audits" [ref=f1e251] [cursor=pointer]
          - tab "Analytics & Reviews" [ref=f1e258] [cursor=pointer]
        - tabpanel "Incidents" [ref=f1e264]:
          - generic [ref=f1e265]:
            - generic [ref=f1e266]:
              - generic [ref=f1e267]:
                - combobox "Status" [ref=f1e270] [cursor=pointer]
                - combobox "Severity" [ref=f1e273] [cursor=pointer]
                - paragraph [ref=f1e274]: 2 incident(s)
              - generic [ref=f1e275]:
                - button "Mortality Review" [ref=f1e276] [cursor=pointer]
                - button "Report Near Miss" [ref=f1e283] [cursor=pointer]
                - button "Report Incident" [ref=f1e289] [cursor=pointer]
            - table [ref=f1e296]:
              - rowgroup [ref=f1e297]:
                - row [ref=f1e298]:
                  - 'columnheader "Incident #" [ref=f1e299]'
                  - columnheader "Title" [ref=f1e301]
                  - columnheader "Type" [ref=f1e303]
                  - columnheader "Severity" [ref=f1e305]
                  - columnheader "Status" [ref=f1e307]
                  - columnheader "Date" [ref=f1e309]
                  - columnheader "Anon" [ref=f1e311]
                  - columnheader "Actions" [ref=f1e313]
              - rowgroup [ref=f1e315]:
                - row [ref=f1e316]:
                  - cell [ref=f1e317]:
                    - paragraph [ref=f1e318]: INC-20261231092420-0861
                  - cell "Fall near bed 3d3db2" [ref=f1e319]
                  - cell "fall" [ref=f1e320]
                  - cell "minor" [ref=f1e321]
                  - cell "reported" [ref=f1e324]
                  - cell "12/31/2026" [ref=f1e327]
                  - cell "---" [ref=f1e328]
                  - cell [ref=f1e329]:
                    - generic [ref=f1e330]:
                      - button "View Details" [ref=f1e331] [cursor=pointer]
                      - button "Print INC-20261231092420-0861" [ref=f1e336] [cursor=pointer]
                - row [ref=f1e342]:
                  - cell [ref=f1e343]:
                    - paragraph [ref=f1e344]: INC-20261231092349-ad88
                  - cell "Fall near bed b6dc92" [ref=f1e345]
                  - cell "fall" [ref=f1e346]
                  - cell "minor" [ref=f1e347]
                  - cell "reported" [ref=f1e350]
                  - cell "12/31/2026" [ref=f1e353]
                  - cell "---" [ref=f1e354]
                  - cell [ref=f1e355]:
                    - generic [ref=f1e356]:
                      - button "View Details" [ref=f1e357] [cursor=pointer]
                      - button "Print INC-20261231092349-ad88" [ref=f1e362] [cursor=pointer]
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
> 31  |     page.context().waitForEvent("page"),
      |                    ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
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
  100 |     pharmacist.context().waitForEvent("page"),
  101 |     pharmacist.getByRole("button", { name: "Print", exact: true }).click(),
  102 |   ]);
  103 |   await sheet.waitForLoadState();
  104 |   await expect(sheet.getByRole("heading", { name: "NDPS register" })).toBeVisible();
  105 | });
  106 | 
```