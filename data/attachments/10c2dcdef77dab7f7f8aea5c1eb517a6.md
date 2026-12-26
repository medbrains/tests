# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/opd-one-consultation.spec.ts >> a draft typed and left is still the author's draft
- Location: e2e/journeys/opd-one-consultation.spec.ts:55:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tab', { name: 'Consultation' })

```

# Page snapshot

```yaml
- generic [ref=f2e3]:
  - banner [ref=f2e4]:
    - generic [ref=f2e5]:
      - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f2e10]:
        - separator [ref=f2e11]
        - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
          - generic [ref=f2e13]:
            - paragraph [ref=f2e19]: Search...
            - generic [ref=f2e20]: ⌘K
        - button "Help" [ref=f2e21] [cursor=pointer]
        - button "Notes" [ref=f2e26] [cursor=pointer]
        - button "Notifications" [ref=f2e32] [cursor=pointer]
        - generic [ref=f2e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f2e48] [cursor=pointer]
        - separator [ref=f2e56]
        - generic [ref=f2e57] [cursor=pointer]:
          - generic [ref=f2e58]: E
          - generic [ref=f2e60]:
            - paragraph [ref=f2e61]: E2E Doctor my46hf3e
            - paragraph [ref=f2e62]: doctor
  - navigation [ref=f2e63]:
    - generic [ref=f2e66]:
      - generic [ref=f2e67]:
        - link "All apps" [ref=f2e68] [cursor=pointer]:
          - /url: /home
        - separator
      - generic [ref=f2e74]:
        - link "OPD Queue" [ref=f2e75] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f2e77]: OPD
        - link "Telemedicine" [ref=f2e78] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f2e80]: Tel
        - link "Doctor Sign-offs" [ref=f2e81] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f2e83]: Sig
        - link "Chronic Care" [ref=f2e84] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f2e86]: CC
        - link "Doctor Schedules" [ref=f2e87] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f2e89]: DS
    - generic [ref=f2e90]:
      - separator
      - button "Expand" [ref=f2e92] [cursor=pointer]
      - paragraph [ref=f2e98]: v3.36.1
  - main [ref=f2e99]:
    - navigation "Breadcrumb" [ref=f2e101]:
      - list [ref=f2e102]:
        - listitem [ref=f2e103]:
          - link "OPD Queue" [ref=f2e104] [cursor=pointer]:
            - /url: /opd
          - generic [aria-hidden] [ref=f2e105]: /
        - listitem [ref=f2e106]:
          - link "Encounters" [ref=f2e107] [cursor=pointer]:
            - /url: /opd/encounters
          - generic [aria-hidden] [ref=f2e108]: /
        - listitem [ref=f2e109]:
          - generic [ref=f2e110]: OPD Visit
    - generic [ref=f2e112]:
      - generic [ref=f2e113]:
        - generic [ref=f2e114]:
          - paragraph [ref=f2e115]: OPD Visit
          - generic [ref=f2e116]: open
          - generic [ref=f2e118]: Facility not recorded
        - generic [ref=f2e120]:
          - button "Print visit documents" [ref=f2e121] [cursor=pointer]
          - button "Back to Queue" [ref=f2e127] [cursor=pointer]
      - generic [ref=f2e134]:
        - region "Visit summary" [ref=f2e136]:
          - paragraph [ref=f2e141]: Allergies
          - paragraph [ref=f2e148]: Vitals
          - paragraph [ref=f2e156]: Diagnoses
          - paragraph [ref=f2e163]: Current medicines
        - generic [ref=f2e166]:
          - generic [ref=f2e167]:
            - button "Patient" [ref=f2e169] [cursor=pointer]
            - button "OPD" [ref=f2e177] [cursor=pointer]
            - button "IPD" [ref=f2e186] [cursor=pointer]
            - generic [ref=f2e194]:
              - 'generic "operationalShapes.token.label: operationalShapes.token.description" [ref=f2e195]': Waiting on event
              - button "Pharmacy" [disabled] [ref=f2e198]
          - generic [ref=f2e205]:
            - button "Order Basket" [ref=f2e206] [cursor=pointer]
            - button "Lab" [ref=f2e215] [cursor=pointer]
            - button "Imaging" [ref=f2e221] [cursor=pointer]
            - button "Actions" [ref=f2e228] [cursor=pointer]
            - 'generic "operationalShapes.diamond.label: operationalShapes.diamond.description" [ref=f2e239]': patientJourney.flow.readySummary
        - generic [ref=f2e242]:
          - generic [ref=f2e244]:
            - tablist [ref=f2e245]:
              - tab "Consultation" [selected] [ref=f2e246] [cursor=pointer]
              - tab "Vitals" [ref=f2e251] [cursor=pointer]
              - tab "Prescriptions" [ref=f2e257] [cursor=pointer]
              - tab "Diagnoses" [ref=f2e263] [cursor=pointer]
              - tab "Investigations" [ref=f2e268] [cursor=pointer]
              - tab "History" [ref=f2e273] [cursor=pointer]
              - tab "Physical Exam" [ref=f2e279] [cursor=pointer]
            - button "More (13)" [ref=f2e287] [cursor=pointer]
          - tabpanel "Consultation" [ref=f2e294]:
            - generic [ref=f2e295]:
              - paragraph [ref=f2e299]: From the digital record
              - img "Loading" [ref=f2e301]
              - generic [ref=f2e307]:
                - paragraph [ref=f2e308]: Earlier notes
                - img "Loading earlier notes" [ref=f2e309]
```

# Test source

```ts
  1  | /**
  2  |  * The consultation note and the history taken in the same visit belong
  3  |  * together: signing the note keeps the history, and a draft typed and left
  4  |  * is still the author's draft when they come back.
  5  |  */
  6  | import { api, loginAsRoleApi } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { openVisitSection } from "../helpers/visit-sections";
  10 | import { getE2EIdentity } from "../helpers/e2e-identities";
  11 | import { noteSection, writeNoteSection } from "./support/soap";
  12 | import { confirmItsYou, expect, test } from "./support/world";
  13 | 
  14 | const HPI = "Dry cough for three weeks, worse at night";
  15 | 
  16 | test("signing the consultation note keeps the history taken in the same visit", async ({
  17 |   hospital,
  18 |   request,
  19 | }) => {
  20 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  21 |   const patient = await createPatientApi(hospital.admin);
  22 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  23 |     departmentId: (await getOpdDept(doctorCtx)).id,
  24 |   });
  25 |   // The History tab already took the history of present illness: it writes
  26 |   // into the doctor's own Consultation draft, as the tab does.
  27 |   await api(doctorCtx, "POST", `/api/encounters/${encounterId}/clinical-notes`, {
  28 |     note_type_code: "consultation",
  29 |     sections: [{ code: "history", data: { hpi: HPI } }],
  30 |   });
  31 | 
  32 |   const page = await hospital.as("doctor");
  33 |   await page.goto(`/opd/encounters/${encounterId}`);
  34 |   await page.getByRole("tab", { name: "Consultation" }).click();
  35 |   await writeNoteSection(page, "Plan", "Chest X-ray, review in one week");
  36 |   await page.getByRole("button", { name: "Sign note", exact: true }).click();
  37 |   await confirmItsYou(page, getE2EIdentity("doctor").password);
  38 |   await expect(page.getByText(/Signed \w+ \d/).first()).toBeVisible({ timeout: 15_000 });
  39 | 
  40 |   await page.reload();
  41 |   await openVisitSection(page, "History");
  42 |   await expect(
  43 |     page.getByPlaceholder("Describe the history of the present illness in detail..."),
  44 |   ).toHaveValue(HPI, { timeout: 10_000 });
  45 |   const read = await api<{ plan: string }>(
  46 |     doctorCtx,
  47 |     "GET",
  48 |     `/api/opd/encounters/${encounterId}/consultation`,
  49 |   );
  50 |   expect(read.plan, "screens that read the visit's consultation see the signed plan").toContain(
  51 |     "Chest X-ray, review in one week",
  52 |   );
  53 | });
  54 | 
  55 | test("a draft typed and left is still the author's draft", async ({ hospital, request }) => {
  56 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  57 |   const patient = await createPatientApi(hospital.admin);
  58 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  59 |     departmentId: (await getOpdDept(doctorCtx)).id,
  60 |   });
  61 | 
  62 |   const page = await hospital.as("doctor");
  63 |   await page.goto(`/opd/encounters/${encounterId}`);
  64 |   await page.getByRole("tab", { name: "Consultation" }).click();
  65 |   await page.getByRole("button", { name: "New note" }).click();
  66 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  67 |   const subjective = noteSection(page, "Subjective");
  68 |   await subjective.click();
  69 |   await page.keyboard.type("Fever for two days");
  70 |   // Straight to another tab and back, before the pause that would save it.
  71 |   await page.getByRole("tab", { name: "Diagnoses" }).click();
  72 |   await page.getByRole("tab", { name: "Consultation" }).click();
  73 |   await expect(subjective).toContainText("Fever for two days");
  74 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  75 | 
  76 |   await page.reload();
> 77 |   await page.getByRole("tab", { name: "Consultation" }).click();
     |                                                         ^ Error: locator.click: Target page, context or browser has been closed
  78 |   await expect(noteSection(page, "Subjective")).toContainText(
  79 |     "Fever for two days",
  80 |     { timeout: 10_000 },
  81 |   );
  82 |   await expect(page.getByText("Draft — not signed")).toBeVisible();
  83 | });
  84 | 
```