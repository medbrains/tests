# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/note-countersign.spec.ts >> a resident's signed note is countersigned by their consultant
- Location: e2e/journeys/note-countersign.spec.ts:10:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toContainText(expected) failed

Locator: getByLabel(/^Consultation by /)
Expected substring: "Awaiting countersign by Raan Nimodev"
Error: Target page, context or browser has been closed

Call log:
  - Expect "toContainText" getByLabel(/^Consultation by /) with timeout 15000ms
  - waiting for getByLabel(/^Consultation by /)
  - Target page, context or browser has been closed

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
          - generic [ref=f1e58]: A
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: Andev Yadevtha
            - paragraph [ref=f1e62]: doctor
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - link "All apps" [ref=f1e68] [cursor=pointer]:
          - /url: /home
        - separator
      - generic [ref=f1e74]:
        - link "OPD Queue" [ref=f1e75] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f1e77]: OPD
        - link "Telemedicine" [ref=f1e78] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f1e80]: Tel
        - link "Doctor Sign-offs" [ref=f1e81] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f1e83]: Sig
        - link "Chronic Care" [ref=f1e84] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f1e86]: CC
        - link "Doctor Schedules" [ref=f1e87] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f1e89]: DS
    - generic [ref=f1e90]:
      - separator
      - button "Expand" [ref=f1e92] [cursor=pointer]
      - paragraph [ref=f1e98]: v3.36.1
  - main [ref=f1e99]:
    - navigation "Breadcrumb" [ref=f1e101]:
      - list [ref=f1e102]:
        - listitem [ref=f1e103]:
          - link "OPD Queue" [ref=f1e104] [cursor=pointer]:
            - /url: /opd
          - generic [aria-hidden] [ref=f1e105]: /
        - listitem [ref=f1e106]:
          - link "Encounters" [ref=f1e107] [cursor=pointer]:
            - /url: /opd/encounters
          - generic [aria-hidden] [ref=f1e108]: /
        - listitem [ref=f1e109]:
          - generic [ref=f1e110]: OPD Visit
    - generic [ref=f1e112]:
      - generic [ref=f1e113]:
        - generic [ref=f1e114]:
          - paragraph [ref=f1e115]: OPD Visit
          - generic [ref=f1e116]: open
          - generic [ref=f1e118]: Facility not recorded
        - generic [ref=f1e120]:
          - button "Print visit documents" [ref=f1e121] [cursor=pointer]
          - button "Back to Queue" [ref=f1e127] [cursor=pointer]
      - generic [ref=f1e134]:
        - generic [ref=f1e135]:
          - generic [ref=f1e136]:
            - generic [aria-hidden] [ref=f1e137]: EP
            - generic [ref=f1e138]:
              - generic [ref=f1e139]: E2E1798360934672 Patient1798360934672
              - generic [ref=f1e140]: UHID-00005 · 41y · male
          - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e143]': No vitals on record
        - region "Visit summary" [ref=f1e150]:
          - generic [ref=f1e151]:
            - paragraph [ref=f1e155]: Allergies
            - paragraph [ref=f1e156]: None recorded
          - generic [ref=f1e157]:
            - paragraph [ref=f1e162]: Vitals
            - paragraph [ref=f1e163]: No vitals yet
          - generic [ref=f1e164]:
            - paragraph [ref=f1e170]: Diagnoses
            - paragraph [ref=f1e171]: None
          - generic [ref=f1e172]:
            - paragraph [ref=f1e177]: Current medicines
            - paragraph [ref=f1e178]: None in 90 days
        - generic [ref=f1e180]:
          - generic [ref=f1e181]:
            - button "Patient" [ref=f1e183] [cursor=pointer]
            - button "OPD" [ref=f1e191] [cursor=pointer]
            - button "IPD" [ref=f1e200] [cursor=pointer]
            - generic [ref=f1e208]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e209]': Waiting on event
              - button "Pharmacy" [disabled] [ref=f1e212]
          - generic [ref=f1e219]:
            - button "Order Basket" [ref=f1e220] [cursor=pointer]
            - button "Lab" [ref=f1e229] [cursor=pointer]
            - button "Imaging" [ref=f1e235] [cursor=pointer]
            - button "Actions" [ref=f1e242] [cursor=pointer]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e253]': 3/4 ready
        - generic [ref=f1e256]:
          - generic [ref=f1e258]:
            - tablist [ref=f1e259]:
              - tab "Consultation" [selected] [ref=f1e260] [cursor=pointer]
              - tab "Vitals" [ref=f1e265] [cursor=pointer]
              - tab "Prescriptions" [ref=f1e271] [cursor=pointer]
              - tab "Diagnoses" [ref=f1e277] [cursor=pointer]
              - tab "Investigations" [ref=f1e282] [cursor=pointer]
              - tab "History" [ref=f1e287] [cursor=pointer]
              - tab "Physical Exam" [ref=f1e293] [cursor=pointer]
            - button "More (13)" [ref=f1e301] [cursor=pointer]
          - tabpanel "Consultation" [ref=f1e308]:
            - generic [ref=f1e309]:
              - generic [ref=f1e311]:
                - paragraph [ref=f1e313]: From the digital record
                - generic [ref=f1e314]:
                  - generic [ref=f1e315]:
                    - paragraph [ref=f1e316]: Allergies
                    - paragraph [ref=f1e317]: None recorded
                  - generic [ref=f1e318]:
                    - paragraph [ref=f1e319]: Recent diagnoses
                    - paragraph [ref=f1e320]: None recorded
                  - generic [ref=f1e321]:
                    - paragraph [ref=f1e322]: Current medicines
                    - paragraph [ref=f1e323]: None in the last 90 days
                  - generic [ref=f1e324]:
                    - paragraph [ref=f1e325]: Abnormal results
                    - paragraph [ref=f1e326]: None in the last 90 days
              - generic [ref=f1e328]:
                - generic [ref=f1e329]:
                  - paragraph [ref=f1e330]: Case sheet
                  - generic [ref=f1e331]:
                    - button "PDF" [ref=f1e332] [cursor=pointer]
                    - button "FHIR" [ref=f1e342] [cursor=pointer]
                    - button "New note" [ref=f1e349] [cursor=pointer]
                - generic "Consultation by Andev Yadevtha" [ref=f1e357]:
                  - generic [ref=f1e358]:
                    - generic [ref=f1e359]:
                      - generic [ref=f1e360]:
                        - paragraph [ref=f1e361]: Consultation
                        - paragraph [ref=f1e362]: Andev Yadevtha · doctor · Reg E2E-COL-5bca9757 · Countersign DE1F7925 · for care at Dec 27, 2026, 8:42 AM
                      - generic [ref=f1e363]: Signed Dec 27, 2026, 8:42 AM
                    - paragraph [ref=f1e366]: Awaiting countersign by Raan Nimodev
                    - generic [ref=f1e369]:
                      - paragraph [ref=f1e371]: Subjective
                      - textbox [ref=f1e375]:
                        - paragraph [ref=f1e376]: Fever for three days
                    - generic [ref=f1e377]:
                      - button "Revise" [ref=f1e378] [cursor=pointer]
                      - button "Add addendum" [ref=f1e381] [cursor=pointer]
                      - button "Entered in error" [ref=f1e384] [cursor=pointer]
              - generic [ref=f1e388]:
                - paragraph [ref=f1e389]: Earlier notes
                - paragraph [ref=f1e390]: No earlier notes for this patient.
```

# Test source

```ts
  1  | /**
  2  |  * A resident's signed note waits on their consultant: the administrator
  3  |  * names the consultant, the resident signs, and the consultant countersigns
  4  |  * from the sign-off queue (RFC-MODULE-clinical-notes, phase 3b).
  5  |  */
  6  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  7  | import { writeNoteSection } from "./support/soap";
  8  | import { confirmItsYou, expect, test } from "./support/world";
  9  | 
  10 | test("a resident's signed note is countersigned by their consultant", async ({ hospital }) => {
  11 |   const dept = await hospital.department("Countersign");
  12 |   const resident = await hospital.colleague(dept);
  13 |   const consultant = await hospital.colleague(dept);
  14 | 
  15 |   const admin = await hospital.asAdmin();
  16 |   await admin.goto("/admin/users");
  17 |   await admin.getByPlaceholder("Search name, username, email or role").fill(resident.fullName);
  18 |   await admin.getByRole("button", { name: "Edit" }).first().click();
  19 |   const picker = admin.getByLabel("Notes countersigned by");
  20 |   await picker.fill(consultant.fullName);
  21 |   await admin.getByRole("option", { name: new RegExp(consultant.fullName) }).click();
  22 |   await expect(admin.getByText("Countersigning consultant set")).toBeVisible();
  23 | 
  24 |   const patient = await createPatientApi(hospital.admin);
  25 |   const encounterId = await createEncounter(hospital.admin, patient.id, { departmentId: dept.id });
  26 |   const page = resident.page;
  27 |   await page.goto(`/opd/encounters/${encounterId}`);
  28 |   await page.getByRole("tab", { name: "Consultation" }).click();
  29 |   await page.getByRole("button", { name: "New note" }).click();
  30 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  31 |   await writeNoteSection(page, "Subjective", "Fever for three days");
  32 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  33 |   const note = page.getByLabel(/^Consultation by /);
  34 |   await note.getByRole("button", { name: "Sign note", exact: true }).click();
  35 |   await confirmItsYou(page, resident.password);
> 36 |   await expect(note).toContainText(`Awaiting countersign by ${consultant.fullName}`, {
     |                      ^ Error: expect(locator).toContainText(expected) failed
  37 |     timeout: 15_000,
  38 |   });
  39 |   await expect(note.getByRole("button", { name: "Countersign" })).toHaveCount(0);
  40 | 
  41 |   const review = consultant.page;
  42 |   await review.goto("/doctor/signoffs");
  43 |   const entry = review
  44 |     .getByLabel("Notes to countersign")
  45 |     .getByRole("link", { name: new RegExp(patient.uhid) });
  46 |   await expect(entry).toBeVisible({ timeout: 10_000 });
  47 |   await entry.click();
  48 |   const reviewed = review.getByLabel(/^Consultation by /);
  49 |   await reviewed.getByRole("button", { name: "Countersign" }).click();
  50 |   // A countersignature asks for the password again, as signing does.
  51 |   await confirmItsYou(review, consultant.password);
  52 |   await expect(reviewed).toContainText(`Countersigned by ${consultant.fullName}`, {
  53 |     timeout: 15_000,
  54 |   });
  55 | 
  56 |   await review.goto("/doctor/signoffs");
  57 |   await expect(
  58 |     review.getByLabel("Notes to countersign").getByRole("link", { name: new RegExp(patient.uhid) }),
  59 |   ).toHaveCount(0, { timeout: 10_000 });
  60 | });
  61 | 
```