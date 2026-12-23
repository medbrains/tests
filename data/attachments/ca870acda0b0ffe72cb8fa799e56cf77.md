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
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Doctor mxzvu5ka
  - paragraph: doctor
- navigation:
  - heading "OPD / Outpatient" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "OPD Queue Add to favourites":
    - /url: /opd
    - text: OPD Queue
    - button "Add to favourites":
      - img
  - link "Telemedicine Add to favourites":
    - /url: /telemedicine
    - text: Telemedicine
    - button "Add to favourites":
      - img
  - link "Doctor Sign-offs Add to favourites":
    - /url: /doctor/signoffs
    - text: Doctor Sign-offs
    - button "Add to favourites":
      - img
  - link "Chronic Care Add to favourites":
    - /url: /chronic-care
    - text: Chronic Care
    - button "Add to favourites":
      - img
  - link "Doctor Schedules Add to favourites":
    - /url: /admin/doctor-schedules
    - text: Doctor Schedules
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · 9d0d3fe · Dec 23, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Doctor":
          - /url: /doctor
      - listitem: Doctor Sign-offs
  - heading "Sign-off queue" [level=1]
  - paragraph: 0 pending • 0 overdue medico-legal • 0 countersign overdue
  - button "Set up passkey":
    - img
    - text: Set up passkey
  - button "Refresh":
    - img
    - text: Refresh
  - paragraph: Pending sign-offs
  - paragraph: "0"
  - paragraph: Overdue medico-legal
  - paragraph: "0"
  - paragraph: Countersign overdue
  - paragraph: "0"
  - paragraph: Queue categories
  - paragraph: "0"
  - paragraph: My unsigned notes
  - text: "1"
  - link "Consultation · E2E1798016278411 Patient1798016278411 · UHID-00009":
    - /url: /opd/encounters/5e2c70bc-923f-421f-8d4a-db9ead4e5eda#consultation
  - paragraph: care Dec 23, 2026, 8:58 AM
  - paragraph: Notes to countersign
  - text: "0"
  - paragraph: No notes are waiting on your countersignature.
  - tablist:
    - tab "All" [selected]
    - tab "Critical values":
      - img
      - text: Critical values
    - tab "Verbal Order Register":
      - img
      - text: Verbal Order Register
  - tabpanel "All":
    - paragraph: Nothing pending. All caught up.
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