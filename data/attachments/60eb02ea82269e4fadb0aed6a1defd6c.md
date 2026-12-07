# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/unsigned-notes.spec.ts >> an unsigned note waits on the doctor's list until it is signed
- Location: e2e/journeys/unsigned-notes.spec.ts:13:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toContainText(expected) failed

Locator: getByLabel(/^Consultation by /)
Expected substring: "Draft — not signed"
Error: element(s) not found

Call log:
  - Expect "toContainText" getByLabel(/^Consultation by /) with timeout 15000ms
  - waiting for getByLabel(/^Consultation by /)
  - Target page, context or browser has been closed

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
  - checkbox "Switch to light mode" [checked]
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Doctor mxd6fzzj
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
  - paragraph: v3.35.8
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
  - region "Visit summary":
    - paragraph: Allergies
    - paragraph: Vitals
    - paragraph: Diagnoses
    - paragraph: Current medicines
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
  - text: patientJourney.flow.readySummary
  - paragraph: Workup
  - tablist:
    - tab "Vitals":
      - img
      - text: Vitals
    - tab "Consultation" [selected]:
      - img
      - text: Consultation
    - tab "History":
      - img
      - text: History
    - tab "ROS":
      - img
      - text: ROS
    - tab "Physical Exam":
      - img
      - text: Physical Exam
  - paragraph: Assessment & orders
  - tablist:
    - tab "Diagnoses":
      - img
      - text: Diagnoses
    - tab "Investigations":
      - img
      - text: Investigations
    - tab "Procedures":
      - img
      - text: Procedures
    - tab "Prescriptions":
      - img
      - text: Prescriptions
    - tab "Referrals":
      - img
      - text: Referrals
    - tab "Specialty":
      - img
      - text: Specialty
  - paragraph: Close the visit
  - tablist:
    - tab "Follow-up":
      - img
      - text: Follow-up
    - tab "Certificates":
      - img
      - text: Certificates
  - button "More (7)":
    - img
    - text: More (7)
  - tabpanel "Consultation":
    - paragraph: From the digital record
    - paragraph: Dictate this consultation
    - button "Dictate"
    - button "Upload recording"
    - paragraph: Your voice is transcribed on this hospital's own server and drafted into the note. You accept, edit or reject every section before anything is saved.
    - img "Loading"
    - paragraph: Earlier notes
    - img "Loading earlier notes"
- button "Open MedBrains assistant (drag to reposition)"
- tooltip "Available after order created or pharmacy prescription reviewed or pharmacy order dispensed patientJourney.tooltip.blockedBy patientJourney.badges.afterEvent patientJourney.badges.afterEvent patientJourney.badges.afterEvent patientJourney.tooltip.permissions":
  - paragraph: Available after order created or pharmacy prescription reviewed or pharmacy order dispensed
  - text: patientJourney.tooltip.blockedBy patientJourney.badges.afterEvent patientJourney.badges.afterEvent patientJourney.badges.afterEvent
  - paragraph: patientJourney.tooltip.permissions
```

# Test source

```ts
  1  | /**
  2  |  * A note left unsigned waits on the author's own list until they sign it,
  3  |  * and opens straight back onto its case sheet (RFC-MODULE-clinical-notes,
  4  |  * phase 3a).
  5  |  */
  6  | import { loginAsRoleApi } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { getE2EIdentity } from "../helpers/e2e-identities";
  10 | import { writeNoteSection } from "./support/soap";
  11 | import { confirmItsYou, expect, test } from "./support/world";
  12 | 
  13 | test("an unsigned note waits on the doctor's list until it is signed", async ({
  14 |   hospital,
  15 |   request,
  16 | }) => {
  17 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  18 |   const patient = await createPatientApi(hospital.admin);
  19 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  20 |     departmentId: (await getOpdDept(doctorCtx)).id,
  21 |   });
  22 | 
  23 |   const page = await hospital.as("doctor");
  24 |   await page.goto(`/opd/encounters/${encounterId}`);
  25 |   await page.getByRole("tab", { name: "Consultation" }).click();
  26 |   await page.getByRole("button", { name: "New note" }).click();
  27 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  28 |   await writeNoteSection(page, "Subjective", "Headache for two days");
  29 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  30 | 
  31 |   await page.goto("/doctor/signoffs");
  32 |   const card = page.getByLabel("My unsigned notes");
  33 |   const entry = card.getByRole("link", { name: new RegExp(patient.uhid) });
  34 |   await expect(entry).toBeVisible({ timeout: 10_000 });
  35 |   await entry.click();
  36 | 
  37 |   await expect(page).toHaveURL(new RegExp(`/opd/encounters/${encounterId}`));
  38 |   // The note opens on its case sheet, still a draft, ready to sign.
  39 |   const note = page.getByLabel(/^Consultation by /);
> 40 |   await expect(note).toContainText("Draft — not signed", { timeout: 15_000 });
     |                      ^ Error: expect(locator).toContainText(expected) failed
  41 |   await note.getByRole("button", { name: "Sign note", exact: true }).click();
  42 |   await confirmItsYou(page, getE2EIdentity("doctor").password);
  43 |   await expect(page.getByText(/Signed \w+ \d/).first()).toBeVisible({ timeout: 15_000 });
  44 | 
  45 |   await page.goto("/doctor/signoffs");
  46 |   await expect(card.getByRole("link", { name: new RegExp(patient.uhid) })).toHaveCount(0, {
  47 |     timeout: 10_000,
  48 |   });
  49 | });
  50 | 
```