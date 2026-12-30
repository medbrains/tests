# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/print-documents.spec.ts >> a nurse prints an admission's treatment chart, and is not offered its bill
- Location: e2e/journeys/print-documents.spec.ts:38:1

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
            - paragraph [ref=f1e61]: E2E Nurse my9x3vbl
            - paragraph [ref=f1e62]: nurse
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "IPD / Inpatient" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /ipd
          - generic [aria-hidden] [ref=f1e88]: IPD
          - generic [ref=f1e89]: IPD
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /icu
          - generic [aria-hidden] [ref=f1e98]: ICU
          - generic [ref=f1e99]: ICU
          - button "Add to favourites" [ref=f1e101]
        - link [ref=f1e105] [cursor=pointer]:
          - /url: /bedside-portal
          - generic [aria-hidden] [ref=f1e108]: BP
          - generic [ref=f1e109]: Bedside Portal
          - button "Add to favourites" [ref=f1e111]
        - link [ref=f1e115] [cursor=pointer]:
          - /url: /inter-hospital-transfers
          - generic [ref=f1e123]: Inter-hospital transfers
          - button "Add to favourites" [ref=f1e125]
        - link [ref=f1e129] [cursor=pointer]:
          - /url: /inter-hospital-stock
          - generic [ref=f1e137]: Inter-hospital stock
          - button "Add to favourites" [ref=f1e139]
        - link [ref=f1e143] [cursor=pointer]:
          - /url: /long-term-care
          - generic [ref=f1e149]: Long-term care
          - button "Add to favourites" [ref=f1e151]
    - generic [ref=f1e155]:
      - separator
      - button "Collapse" [ref=f1e157] [cursor=pointer]:
        - paragraph [ref=f1e162]: Collapse
      - paragraph [ref=f1e164]: v3.36.1 · 3c58219 · Dec 30, 2026
  - main [ref=f1e165]:
    - navigation "Breadcrumb" [ref=f1e167]:
      - list [ref=f1e168]:
        - listitem [ref=f1e169]:
          - link "IPD" [ref=f1e170] [cursor=pointer]:
            - /url: /ipd
          - generic [aria-hidden] [ref=f1e171]: /
        - listitem [ref=f1e172]:
          - link "Admission" [ref=f1e173] [cursor=pointer]:
            - /url: /ipd/admissions
          - generic [aria-hidden] [ref=f1e174]: /
        - listitem [ref=f1e175]:
          - generic [ref=f1e176]: Record
    - generic [ref=f1e178]:
      - generic [ref=f1e180]:
        - generic [ref=f1e181]:
          - generic [aria-hidden] [ref=f1e182]: IPD
          - generic [ref=f1e183]:
            - heading "IPD admission" [level=1] [ref=f1e184]
            - paragraph [ref=f1e185]: Patient, orders, nursing, discharge, billing, and documentation workspace.
        - button "Back to IPD" [ref=f1e187] [cursor=pointer]
      - generic [ref=f1e190]:
        - generic [ref=f1e192]:
          - generic [ref=f1e193]:
            - generic [ref=f1e194]:
              - generic [aria-hidden] [ref=f1e195]: EP
              - generic [ref=f1e196]:
                - generic [ref=f1e197]: E2E1798622537120 Patient1798622537120
                - generic [ref=f1e198]: UHID-00010 · 41y · male
            - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e201]': No vitals on record
          - generic [ref=f1e208]:
            - generic [ref=f1e209]:
              - button "Patient" [ref=f1e211] [cursor=pointer]
              - button "IPD" [ref=f1e219] [cursor=pointer]
              - button "ER" [ref=f1e228] [cursor=pointer]
              - generic [ref=f1e235]:
                - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e236]': Waiting on event
                - button "Pharmacy" [disabled] [ref=f1e239]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e247]': 3/4 ready
          - generic [ref=f1e250]:
            - generic [ref=f1e251]:
              - generic [ref=f1e252]:
                - paragraph [ref=f1e253]: IP no. IP-000002
                - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e254]': Admitted
                - 'generic "Bed state: Bed, ward, assignment, or inpatient census state." [ref=f1e257]': Bed assigned
              - generic [ref=f1e264]:
                - generic [ref=f1e265]: Admitted 12/30/2026
                - generic [ref=f1e267]: Source opd
            - generic [ref=f1e269]:
              - button "Actions" [ref=f1e270] [cursor=pointer]
              - generic [ref=f1e276]:
                - button "Print Slip" [ref=f1e277] [cursor=pointer]
                - button "Print admission documents" [ref=f1e285] [cursor=pointer]
              - button "Transfer Bed" [ref=f1e291] [cursor=pointer]
              - button "Quick actions" [ref=f1e298] [cursor=pointer]
        - generic [ref=f1e305]:
          - generic [ref=f1e306]:
            - tablist [ref=f1e307]:
              - tab "Overview 2" [selected] [ref=f1e308] [cursor=pointer]:
                - generic [ref=f1e309]: Overview
                - generic [ref=f1e310]: "2"
              - tab "Progress Notes 2" [ref=f1e313] [cursor=pointer]:
                - generic [ref=f1e314]: Progress Notes
                - generic [ref=f1e315]: "2"
              - tab "Clinical 2" [ref=f1e318] [cursor=pointer]:
                - generic [ref=f1e319]: Clinical
                - generic [ref=f1e320]: "2"
              - tab "Scores 2" [ref=f1e323] [cursor=pointer]:
                - generic [ref=f1e324]: Scores
                - generic [ref=f1e325]: "2"
              - tab "MAR" [ref=f1e328] [cursor=pointer]
              - tab "Prescriptions" [ref=f1e330] [cursor=pointer]
            - button "More (20)" [ref=f1e333] [cursor=pointer]
          - tabpanel "Overview 2" [ref=f1e342]:
            - generic [ref=f1e343]:
              - generic [ref=f1e344]:
                - generic [ref=f1e346]:
                  - generic [ref=f1e347]:
                    - paragraph [ref=f1e352]: Nursing Tasks
                    - generic [ref=f1e353]: Clear
                  - paragraph [ref=f1e355]: 0 pending
                  - paragraph [ref=f1e356]: 0 completed of 0 total
                - generic [ref=f1e358]:
                  - generic [ref=f1e359]:
                    - paragraph [ref=f1e364]: MAR Schedule
                    - generic [ref=f1e365]: On track
                  - paragraph [ref=f1e367]: 0 overdue · 0 due
                  - paragraph [ref=f1e368]: 0 scheduled records
                - generic [ref=f1e370]:
                  - generic [ref=f1e371]:
                    - paragraph [ref=f1e375]: Investigations
                    - generic [ref=f1e376]: Active
                  - paragraph [ref=f1e378]: 0 orders
                  - paragraph [ref=f1e379]: 0 lab · 0 radiology
              - button "Add Task" [ref=f1e381] [cursor=pointer]
              - heading "No data found" [level=4] [ref=f1e390]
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