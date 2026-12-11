# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/emr-encounter-rail.spec.ts >> the encounter rail leads with the visit and folds the rest under More
- Location: e2e/journeys/emr-encounter-rail.spec.ts:11:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('tab', { name: 'Follow-up', exact: true })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('tab', { name: 'Follow-up', exact: true }) with timeout 10000ms
  - waiting for getByRole('tab', { name: 'Follow-up', exact: true })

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
  - paragraph: E2E Doctor mxit2w55
  - paragraph: doctor
- navigation:
  - link "All apps":
    - /url: /home
    - img
  - separator
  - link "OPD Queue":
    - /url: /opd
  - link "Telemedicine":
    - /url: /telemedicine
  - link "Doctor Sign-offs":
    - /url: /doctor/signoffs
  - link "Chronic Care":
    - /url: /chronic-care
  - link "Doctor Schedules":
    - /url: /admin/doctor-schedules
  - separator
  - button "Expand"
  - paragraph: v3.36.0
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "OPD Queue":
          - /url: /opd
      - listitem:
        - link "Encounters":
          - /url: /opd/encounters
      - listitem: OPD Visit
  - paragraph: OPD Visit
  - text: open
  - button "Print visit documents":
    - img
  - button "Back to Queue":
    - img
    - text: Back to Queue
  - text: E2E1796983010980 Patient1796983010980 UHID-00003 · 41y · male No vitals on record
  - region "Visit summary":
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Vitals
    - paragraph: No vitals yet
    - paragraph: Diagnoses
    - paragraph: None
    - paragraph: Current medicines
    - paragraph: None in 90 days
  - button "Patient":
    - img
    - text: Patient
  - button "OPD":
    - img
    - text: OPD
  - button "IPD":
    - img
    - text: IPD
  - text: Waiting on event
  - button "Pharmacy" [disabled]:
    - img
    - text: Pharmacy
  - button "Order Basket":
    - img
    - text: Order Basket
  - button "Lab":
    - img
    - text: Lab
  - button "Imaging":
    - img
    - text: Imaging
  - button "Actions":
    - img
    - text: Actions
    - img
  - text: 3/4 ready
  - tablist:
    - tab "Consultation" [selected]:
      - img
      - text: Consultation
    - tab "Vitals":
      - img
      - text: Vitals
    - tab "Prescriptions":
      - img
      - text: Prescriptions
    - tab "Diagnoses":
      - img
      - text: Diagnoses
    - tab "Investigations":
      - img
      - text: Investigations
    - tab "History":
      - img
      - text: History
    - tab "Physical Exam":
      - img
      - text: Physical Exam
  - button "More (13)"
  - tabpanel "Consultation":
    - paragraph: From the digital record
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Recent diagnoses
    - paragraph: None recorded
    - paragraph: Current medicines
    - paragraph: None in the last 90 days
    - paragraph: Abnormal results
    - paragraph: None in the last 90 days
    - paragraph: Case sheet
    - button "New note":
      - img
      - text: New note
      - img
    - paragraph: No notes on this visit yet.
    - paragraph: Earlier notes
    - paragraph: No earlier notes for this patient.
```

# Test source

```ts
  1  | /**
  2  |  * The doctor's encounter rail shows the visit's work; desk and reference
  3  |  * tabs wait under "More", and journey steps the doctor may not take are not
  4  |  * offered at all.
  5  |  */
  6  | import { loginAsRoleApi } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { expect, test } from "./support/world";
  10 | 
  11 | test("the encounter rail leads with the visit and folds the rest under More", async ({
  12 |   hospital,
  13 |   request,
  14 | }) => {
  15 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  16 |   const patient = await createPatientApi(hospital.admin);
  17 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  18 |     departmentId: (await getOpdDept(doctorCtx)).id,
  19 |   });
  20 | 
  21 |   const page = await hospital.as("doctor");
  22 |   await page.goto(`/opd/encounters/${encounterId}`);
  23 |   for (const name of ["Consultation", "Diagnoses", "Prescriptions", "Follow-up"]) {
> 24 |     await expect(page.getByRole("tab", { name, exact: true })).toBeVisible();
     |                                                                ^ Error: expect(locator).toBeVisible() failed
  25 |   }
  26 |   const more = page.getByRole("button", { name: /^More \(\d+\)$/ });
  27 |   await expect(more).toHaveAttribute("aria-expanded", "false");
  28 |   await expect(page.getByRole("tab", { name: "Timeline", exact: true })).toBeHidden();
  29 | 
  30 |   await more.click();
  31 |   await expect(more).toHaveAttribute("aria-expanded", "true");
  32 |   await page.getByRole("tab", { name: "Timeline", exact: true }).click();
  33 | 
  34 |   // Opened from a link, a tab under More is shown with More open.
  35 |   await page.reload();
  36 |   await expect(page.getByRole("tab", { name: "Timeline", exact: true })).toHaveAttribute(
  37 |     "aria-selected",
  38 |     "true",
  39 |   );
  40 | 
  41 |   // No step is offered that the doctor would be refused.
  42 |   await expect(page.getByText(/^Permission/)).toHaveCount(0);
  43 | });
  44 | 
```