# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/case-sheet-print.spec.ts >> a printed case sheet is filed to the medical record
- Location: e2e/journeys/case-sheet-print.spec.ts:11:1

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
            - paragraph [ref=f1e61]: E2E Doctor mxu42yvg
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
              - generic [ref=f1e139]: E2E1797666414265 Patient1797666414265
              - generic [ref=f1e140]: UHID-00004 · 41y · male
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
                - generic [ref=f1e312]:
                  - paragraph [ref=f1e313]: From the digital record
                  - generic [ref=f1e314]:
                    - generic [ref=f1e315]: "File: not requested"
                    - button "Request file" [ref=f1e317] [cursor=pointer]
                - generic [ref=f1e326]:
                  - generic [ref=f1e327]:
                    - paragraph [ref=f1e328]: Allergies
                    - paragraph [ref=f1e329]: None recorded
                  - generic [ref=f1e330]:
                    - paragraph [ref=f1e331]: Recent diagnoses
                    - paragraph [ref=f1e332]: None recorded
                  - generic [ref=f1e333]:
                    - paragraph [ref=f1e334]: Current medicines
                    - paragraph [ref=f1e335]: None in the last 90 days
                  - generic [ref=f1e336]:
                    - paragraph [ref=f1e337]: Abnormal results
                    - paragraph [ref=f1e338]: None in the last 90 days
              - generic [ref=f1e340]:
                - generic [ref=f1e341]:
                  - paragraph [ref=f1e342]: Case sheet
                  - generic [ref=f1e343]:
                    - button "PDF" [ref=f1e344] [cursor=pointer]
                    - button "FHIR" [ref=f1e354] [cursor=pointer]
                    - button "New note" [ref=f1e361] [cursor=pointer]
                - generic "Consultation by E2E Doctor mxu42yvg" [ref=f1e369]:
                  - generic [ref=f1e370]:
                    - generic [ref=f1e371]:
                      - generic [ref=f1e372]:
                        - paragraph [ref=f1e373]: Consultation
                        - paragraph [ref=f1e374]: E2E Doctor mxu42yvg · doctor · Reg E2E-mxu42yvg-w2 · General Medicine · for care at Dec 19, 2026, 7:46 AM
                      - generic [ref=f1e375]: Signed Dec 19, 2026, 7:46 AM
                    - generic [ref=f1e380]:
                      - paragraph [ref=f1e382]: Subjective
                      - textbox [ref=f1e386]:
                        - paragraph [ref=f1e387]: Fever for three days
                    - generic [ref=f1e388]:
                      - button "Revise" [ref=f1e389] [cursor=pointer]
                      - button "Add addendum" [ref=f1e392] [cursor=pointer]
                      - button "Entered in error" [ref=f1e395] [cursor=pointer]
              - generic [ref=f1e399]:
                - paragraph [ref=f1e400]: Earlier notes
                - paragraph [ref=f1e401]: No earlier notes for this patient.
```

# Test source

```ts
  1  | /**
  2  |  * The doctor prints the visit's case sheet and the print files itself to
  3  |  * the medical record: the MRD officer finds it on the packet's notes page
  4  |  * (RFC-MODULE-clinical-notes, phase 4).
  5  |  */
  6  | import { api, loginAsRoleApi, withStepUp } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { expect, test } from "./support/world";
  10 | 
  11 | test("a printed case sheet is filed to the medical record", async ({ hospital, request }) => {
  12 |   // Signing a note asks for the password again (step-up).
  13 |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  14 |   const patient = await createPatientApi(hospital.admin);
  15 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  16 |     departmentId: (await getOpdDept(doctorCtx)).id,
  17 |   });
  18 |   const note = await api<{ id: string }>(
  19 |     doctorCtx,
  20 |     "POST",
  21 |     `/api/encounters/${encounterId}/clinical-notes`,
  22 |     { note_type_code: "consultation", sections: [{ code: "subjective", text: "Fever for three days" }] },
  23 |   );
  24 |   await api(doctorCtx, "POST", `/api/clinical-notes/${note.id}/sign`, {});
  25 |   await api(hospital.admin, "POST", `/api/mrd/case-sheets/from-opd/${encounterId}`, {});
  26 | 
  27 |   const page = await hospital.as("doctor");
  28 |   await page.goto(`/opd/encounters/${encounterId}`);
  29 |   await page.getByRole("tab", { name: "Consultation" }).click();
  30 |   const sheet = page.getByRole("tabpanel", { name: "Consultation" });
  31 |   await expect(sheet.getByText("Fever for three days").first()).toBeVisible({ timeout: 15_000 });
  32 |   await sheet.getByRole("button", { name: "PDF" }).click();
  33 |   const [rendered] = await Promise.all([
  34 |     page.waitForResponse((r) => r.url().includes("/api/documents/render")),
> 35 |     page.context().waitForEvent("page"),
     |                    ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
  36 |     page.getByRole("menuitem", { name: "Generate & open PDF" }).click(),
  37 |   ]);
  38 |   expect(rendered.status()).toBe(200);
  39 |   expect(await rendered.json()).toMatchObject({ filed_to_mrd: true });
  40 | 
  41 |   // Medical records hold every chart, not only those of patients they treat.
  42 |   const mrd = await hospital.as("mrd_officer");
  43 |   await mrd.goto(`/mrd?packet_type=opd&encounter_id=${encounterId}#case-sheets`);
  44 |   await mrd.getByRole("button", { name: "View page checklist" }).first().click();
  45 |   const notesPage = mrd.getByRole("row", { name: /Clinical notes, datewise/ });
  46 |   await expect(notesPage.getByText("printed")).toBeVisible({ timeout: 15_000 });
  47 |   await expect(notesPage.getByRole("link", { name: "Open filed print" })).toBeVisible();
  48 | });
  49 | 
```