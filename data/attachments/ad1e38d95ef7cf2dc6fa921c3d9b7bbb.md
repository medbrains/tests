# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/chart-review.spec.ts >> a doctor reviews the patient's notes across the record
- Location: e2e/journeys/chart-review.spec.ts:11:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('tabpanel', { name: 'Notes' }).getByText('Fever for three days')
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('tabpanel', { name: 'Notes' }).getByText('Fever for three days') with timeout 15000ms
  - waiting for getByRole('tabpanel', { name: 'Notes' }).getByText('Fever for three days')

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
  - paragraph: E2E Doctor mxnj2ock
  - paragraph: doctor
- navigation:
  - heading "Patient Registration" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Patients Add to favourites":
    - /url: /patients
    - text: Patients
    - button "Add to favourites":
      - img
  - link "Immunisation clinic Add to favourites":
    - /url: /immunization-clinic
    - text: Immunisation clinic
    - button "Add to favourites":
      - img
  - link "Front Office Add to favourites":
    - /url: /front-office
    - text: Front Office
    - button "Add to favourites":
      - img
  - link "Consent Management Add to favourites":
    - /url: /consent
    - text: Consent Management
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · db73ce2 · Dec 14, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Patients":
          - /url: /patients
      - listitem: E2E1797268293440 Patient1797268293440 · UHID-00009
  - heading "E2E1797268293440 Patient1797268293440" [level=1]
  - button "Print":
    - img
    - text: Print
  - button "Patient Directory"
  - region "Safety alerts":
    - img
    - text: Allergy status not asked
  - button "Patient":
    - img
    - text: Patient
  - button "OPD":
    - img
    - text: OPD
  - button "IPD":
    - img
    - text: IPD
  - text: Context needed
  - button "Lab" [disabled]:
    - img
    - text: Lab
  - text: Waiting on event
  - button "Pharmacy" [disabled]:
    - img
    - text: Pharmacy
  - button "Actions":
    - text: Actions
    - img
  - text: 3/5 ready Active OPD General Self Pay 1 pending bill UHID UHID-00009 Male 41y 9868293440
  - tablist:
    - tab "Overview":
      - img
      - text: Overview
    - tab "Allergies":
      - img
      - text: Allergies
    - tab "Immunisations":
      - img
      - text: Immunisations
    - tab "Timeline":
      - img
      - text: Timeline
    - tab "Visits":
      - img
      - text: Visits
  - button "Notes"
  - tabpanel:
    - paragraph: Clinical notes
    - text: Note type
    - combobox "Note type"
    - img
    - text: Author
    - combobox "Author"
    - img
    - text: Department
    - combobox "Department"
    - img
    - text: Status
    - combobox "Status"
    - img
    - text: Care between
    - button "Care between": Any date
    - paragraph: OPD visit · Dec 14, 2026
    - link "Open case sheet":
      - /url: /opd/encounters/bd798bb7-0dfb-4b62-8c78-0ac522953efb#consultation
    - paragraph: Consultation
    - paragraph: E2E Doctor mxnj2ock · doctor · Reg E2E-mxnj2ock-w2 · General Medicine · for care at Dec 14, 2026, 5:11 PM
    - text: Signed Dec 14, 2026, 5:11 PM
    - paragraph: Subjective
    - textbox:
      - paragraph: Fever for three days
```

# Test source

```ts
  1  | /**
  2  |  * The patient's notes across visits, read as one record: newest care first,
  3  |  * the struck note only when asked for, each opening on its case sheet
  4  |  * (RFC-MODULE-clinical-notes, phase 4).
  5  |  */
  6  | import { api, loginAsRoleApi, withStepUp } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { expect, test } from "./support/world";
  10 | 
  11 | test("a doctor reviews the patient's notes across the record", async ({ hospital, request }) => {
  12 |   // Signing a note asks for the password again (step-up).
  13 |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  14 |   const patient = await createPatientApi(hospital.admin);
  15 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  16 |     departmentId: (await getOpdDept(doctorCtx)).id,
  17 |   });
  18 |   const write = async (text: string) => {
  19 |     const note = await api<{ id: string }>(
  20 |       doctorCtx,
  21 |       "POST",
  22 |       `/api/encounters/${encounterId}/clinical-notes`,
  23 |       { note_type_code: "consultation", sections: [{ code: "subjective", text }] },
  24 |     );
  25 |     await api(doctorCtx, "POST", `/api/clinical-notes/${note.id}/sign`, {});
  26 |     return note.id;
  27 |   };
  28 |   await write("Fever for three days");
  29 |   const struck = await write("History of the wrong patient");
  30 |   await api(doctorCtx, "POST", `/api/clinical-notes/${struck}/entered-in-error`, {
  31 |     reason: "Wrong patient",
  32 |   });
  33 | 
  34 |   const page = await hospital.as("doctor");
  35 |   await page.goto(`/patients/${patient.id}#notes`);
  36 |   const panel = page.getByRole("tabpanel", { name: "Notes" });
> 37 |   await expect(panel.getByText("Fever for three days")).toBeVisible({ timeout: 15_000 });
     |                                                         ^ Error: expect(locator).toBeVisible() failed
  38 |   await expect(panel.getByText("History of the wrong patient")).toHaveCount(0);
  39 | 
  40 |   await panel.getByRole("combobox", { name: "Status" }).click();
  41 |   await page.getByRole("option", { name: "Entered in error" }).click();
  42 |   await expect(panel.getByText("Entered in error: Wrong patient")).toBeVisible();
  43 |   await expect(panel.getByText("Fever for three days")).toHaveCount(0);
  44 | 
  45 |   await panel.getByRole("link", { name: "Open case sheet" }).first().click();
  46 |   await expect(page).toHaveURL(new RegExp(`/opd/encounters/${encounterId}`));
  47 | });
  48 | 
```