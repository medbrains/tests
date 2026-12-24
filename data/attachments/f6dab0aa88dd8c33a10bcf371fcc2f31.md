# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/print-consent-forms.spec.ts >> consent forms print from the admission >> the admission offers its statutory consent forms
- Location: e2e/crud/print-consent-forms.spec.ts:14:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: /general consent/i })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('button', { name: /general consent/i }) with timeout 15000ms
  - waiting for getByRole('button', { name: /general consent/i })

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
  - paragraph: E2E Super Admin my1b6st1
  - paragraph: super admin
- navigation:
  - heading "IPD / Inpatient" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "IPD Add to favourites":
    - /url: /ipd
    - text: IPD
    - button "Add to favourites":
      - img
  - link "Case sheet review Add to favourites":
    - /url: /case-sheet-review
    - img
    - text: Case sheet review
    - button "Add to favourites":
      - img
  - link "ICU Add to favourites":
    - /url: /icu
    - text: ICU
    - button "Add to favourites":
      - img
  - link "Bedside Portal Add to favourites":
    - /url: /bedside-portal
    - text: Bedside Portal
    - button "Add to favourites":
      - img
  - link "Inter-hospital transfers Add to favourites":
    - /url: /inter-hospital-transfers
    - img
    - text: Inter-hospital transfers
    - button "Add to favourites":
      - img
  - link "Inter-hospital stock Add to favourites":
    - /url: /inter-hospital-stock
    - img
    - text: Inter-hospital stock
    - button "Add to favourites":
      - img
  - link "Utilization Review Add to favourites":
    - /url: /utilization-review
    - text: Utilization Review
    - button "Add to favourites":
      - img
  - link "Case Management Add to favourites":
    - /url: /case-management
    - text: Case Management
    - button "Add to favourites":
      - img
  - link "Long-term care Add to favourites":
    - /url: /long-term-care
    - img
    - text: Long-term care
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · d1567a4 · Dec 24, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "IPD":
          - /url: /ipd
      - listitem:
        - link "Admission":
          - /url: /ipd/admissions
      - listitem: Record
  - heading "IPD admission" [level=1]
  - paragraph: Patient, orders, nursing, discharge, billing, and documentation workspace.
  - button "Back to IPD"
  - text: E2E1798101510472 Patient1798101510472 UHID-00002 · 41y · male No vitals on record
  - button "Patient":
    - img
    - text: Patient
  - button "OPD":
    - img
    - text: OPD
  - button "IPD":
    - img
    - text: IPD
  - button "ER":
    - img
    - text: ER
  - button "Camp":
    - img
    - text: Camp
  - text: Waiting on event
  - button "Pharmacy" [disabled]:
    - img
    - text: Pharmacy
  - button "Billing":
    - img
    - text: Billing
  - text: 6/7 ready
  - paragraph: IP no. IP-000002
  - text: Admitted Bed assigned Admitted 12/24/2026 Source opd
  - button "Actions":
    - text: Actions
    - img
  - button "Print Slip":
    - img
    - text: Print Slip
  - button "Print admission documents":
    - img
  - button "Discharge Summary":
    - img
    - text: Discharge Summary
  - button "Transfer Bed":
    - img
    - text: Transfer Bed
  - button "Quick actions":
    - img
    - text: Quick actions
  - tablist:
    - tab "Overview 4" [selected]
    - tab "Progress Notes 4"
    - tab "Clinical 4"
    - tab "Scores 4"
    - tab "MAR 3"
    - tab "Prescriptions 3"
  - button "More (20)"
  - tabpanel "Overview 4":
    - paragraph: Nursing Tasks
    - text: Clear
    - paragraph: 0 pending
    - paragraph: 0 completed of 0 total
    - paragraph: MAR Schedule
    - text: On track
    - paragraph: 0 overdue · 0 due
    - paragraph: 0 scheduled records
    - paragraph: Investigations
    - text: Active
    - paragraph: 0 orders
    - paragraph: 0 lab · 0 radiology
    - paragraph: Running Bill
    - text: Covered
    - paragraph: "0"
    - paragraph: Paid 0 · Bal 0
    - button "Add Task":
      - img
      - text: Add Task
    - heading "No data found" [level=4]
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | import { getAuthContextFromCookies } from "../helpers/api";
  4  | import { admitPatientToOpen, createPatientApi } from "../helpers/journey-steps";
  5  | 
  6  | /**
  7  |  * The statutory consent forms, reachable at last.
  8  |  *
  9  |  * Fourteen of these had a print-data endpoint and no renderer of any kind —
  10 |  * for a consent form that means the paper a hospital is required to hold
  11 |  * could not be produced by the system holding the consent.
  12 |  */
  13 | test.describe("consent forms print from the admission", () => {
  14 |   test("the admission offers its statutory consent forms", async ({ page, request }) => {
  15 |     const { admissionId } = await admitPatientToOpen(await getAuthContextFromCookies(request));
  16 |     await navigateTo(page, `/ipd/admissions/${admissionId}`);
> 17 |     await expect(page.getByRole("button", { name: /general consent/i })).toBeVisible({
     |                                                                          ^ Error: expect(locator).toBeVisible() failed
  18 |       timeout: 15000,
  19 |     });
  20 |     await expect(page.getByRole("button", { name: /blood transfusion consent/i })).toBeVisible();
  21 |     await expect(page.getByRole("button", { name: /DNR/i })).toBeVisible();
  22 |   });
  23 | 
  24 |   test("the patient chart offers its patient-scoped consents", async ({ page, request }) => {
  25 |     const patient = await createPatientApi(await getAuthContextFromCookies(request));
  26 |     await navigateTo(page, `/patients/${patient.id}`);
  27 |     await page.getByRole("tab", { name: "Documents" }).click();
  28 |     await expect(page.getByRole("button", { name: /HIV testing consent/i })).toBeVisible({
  29 |       timeout: 15000,
  30 |     });
  31 |     await expect(page.getByRole("button", { name: /organ donation consent/i })).toBeVisible();
  32 |   });
  33 | });
  34 | 
```