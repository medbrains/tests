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
            - paragraph [ref=f1e18]: Search...
            - generic [ref=f1e19]: ⌘K
        - button "Help" [ref=f1e20] [cursor=pointer]
        - button "Notes" [ref=f1e25] [cursor=pointer]
        - button "Notifications" [ref=f1e31] [cursor=pointer]
        - generic [ref=f1e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f1e47] [cursor=pointer]
        - separator [ref=f1e55]
        - generic [ref=f1e56] [cursor=pointer]:
          - generic [ref=f1e57]: E
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: E2E Doctor mx1og7u0
            - paragraph [ref=f1e61]: doctor
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - link "Dashboard" [ref=f1e67] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e69]: DB
        - link "Approvals" [ref=f1e70] [cursor=pointer]:
          - /url: /approvals
        - link "My Earnings" [ref=f1e75] [cursor=pointer]:
          - /url: /my-earnings
          - generic [aria-hidden] [ref=f1e77]: Ern
        - link "Health Pulse" [ref=f1e78] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e80]: HP
        - link "Health intelligence" [ref=f1e81] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f1e83]: HI
      - generic [ref=f1e84]:
        - separator
        - link "Patients" [ref=f1e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e87]: Pt
        - link "Immunisation clinic" [ref=f1e88] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e90]: Imm
        - link "OPD Queue" [ref=f1e91] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f1e93]: OPD
        - link "Telemedicine" [ref=f1e94] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f1e96]: Tel
        - link "Doctor Sign-offs" [ref=f1e97] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f1e99]: Sig
        - link "Emergency" [ref=f1e100] [cursor=pointer]:
          - /url: /emergency
          - generic [aria-hidden] [ref=f1e102]: ER
        - link "Order Sets" [ref=f1e103] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f1e105]: OS
        - link "Chronic Care" [ref=f1e106] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f1e108]: CC
        - link "Home healthcare" [ref=f1e109] [cursor=pointer]:
          - /url: /home-healthcare
        - link "Home visits" [ref=f1e116] [cursor=pointer]:
          - /url: /home-visits
      - generic [ref=f1e121]:
        - separator
        - link "Lab" [ref=f1e122] [cursor=pointer]:
          - /url: /lab
          - generic [aria-hidden] [ref=f1e124]: Lab
        - link "Pharmacy" [ref=f1e125] [cursor=pointer]:
          - /url: /pharmacy
          - generic [aria-hidden] [ref=f1e127]: Rx
      - generic [ref=f1e128]:
        - separator
        - link "IPD" [ref=f1e129] [cursor=pointer]:
          - /url: /ipd
          - generic [aria-hidden] [ref=f1e131]: IPD
        - link "Care View" [ref=f1e132] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=f1e134]: CV
        - link "Case sheet review" [ref=f1e135] [cursor=pointer]:
          - /url: /case-sheet-review
        - link "ICU" [ref=f1e140] [cursor=pointer]:
          - /url: /icu
          - generic [aria-hidden] [ref=f1e142]: ICU
        - link "Nurse Activities" [ref=f1e143] [cursor=pointer]:
          - /url: /nurse
          - generic [aria-hidden] [ref=f1e145]: Nur
        - link "Operation Theatre" [ref=f1e146] [cursor=pointer]:
          - /url: /ot
          - generic [aria-hidden] [ref=f1e148]: OT
        - link "Bedside Portal" [ref=f1e149] [cursor=pointer]:
          - /url: /bedside-portal
          - generic [aria-hidden] [ref=f1e151]: BP
      - generic [ref=f1e152]:
        - separator
        - link "Insurance & TPA" [ref=f1e153] [cursor=pointer]:
          - /url: /insurance
          - generic [aria-hidden] [ref=f1e155]: Ins
        - link "Indent & Store" [ref=f1e156] [cursor=pointer]:
          - /url: /indent
          - generic [aria-hidden] [ref=f1e158]: Ind
        - link "Materials" [ref=f1e159] [cursor=pointer]:
          - /url: /materials
          - generic [aria-hidden] [ref=f1e161]: Mat
      - generic [ref=f1e162]:
        - separator
        - link "Front Office" [ref=f1e163] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e165]: FO
        - link "Learning (LMS)" [ref=f1e166] [cursor=pointer]:
          - /url: /lms
          - generic [aria-hidden] [ref=f1e168]: LMS
        - link "Medical Records" [ref=f1e169] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=f1e171]: MRD
      - generic [ref=f1e172]:
        - separator
        - link "Inter-hospital transfers" [ref=f1e173] [cursor=pointer]:
          - /url: /inter-hospital-transfers
        - link "Inter-hospital stock" [ref=f1e180] [cursor=pointer]:
          - /url: /inter-hospital-stock
      - generic [ref=f1e187]:
        - separator
        - link "Consent Management" [ref=f1e188] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e190]: Cns
        - link "Regulatory Compliance" [ref=f1e191] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e193]: Reg
        - link "Reports Center" [ref=f1e194] [cursor=pointer]:
          - /url: /reports
          - generic [aria-hidden] [ref=f1e196]: Rep
      - generic [ref=f1e197]:
        - separator
        - link "Ophthalmology" [ref=f1e198] [cursor=pointer]:
          - /url: /specialty/ophthalmology
          - generic [aria-hidden] [ref=f1e200]: Eye
        - link "Dental" [ref=f1e201] [cursor=pointer]:
          - /url: /specialty/dental
          - generic [aria-hidden] [ref=f1e203]: Dnt
        - link "Cath Lab" [ref=f1e204] [cursor=pointer]:
          - /url: /specialty/cath-lab
          - generic [aria-hidden] [ref=f1e206]: CL
        - link "Endoscopy" [ref=f1e207] [cursor=pointer]:
          - /url: /specialty/endoscopy
          - generic [aria-hidden] [ref=f1e209]: End
        - link "Psychiatry" [ref=f1e210] [cursor=pointer]:
          - /url: /specialty/psychiatry
          - generic [aria-hidden] [ref=f1e212]: Psy
        - link "Physical Medicine" [ref=f1e213] [cursor=pointer]:
          - /url: /specialty/pmr
          - generic [aria-hidden] [ref=f1e215]: PMR
        - link "Palliative Care" [ref=f1e216] [cursor=pointer]:
          - /url: /specialty/palliative
          - generic [aria-hidden] [ref=f1e218]: Pal
        - link "Maternity" [ref=f1e219] [cursor=pointer]:
          - /url: /specialty/maternity
          - generic [aria-hidden] [ref=f1e221]: Mat
        - link "Other Specialties" [ref=f1e222] [cursor=pointer]:
          - /url: /specialty/other
          - generic [aria-hidden] [ref=f1e224]: Spc
        - link "Cancer registry" [ref=f1e225] [cursor=pointer]:
          - /url: /specialty/cancer-registry
          - generic [aria-hidden] [ref=f1e227]: CR
        - link "Clinical trials" [ref=f1e228] [cursor=pointer]:
          - /url: /clinical-trials
      - generic [ref=f1e232]:
        - separator
        - link "Admin" [ref=f1e233] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f1e235]: Usr
    - generic [ref=f1e236]:
      - separator
      - button "Expand" [ref=f1e238] [cursor=pointer]
      - paragraph [ref=f1e244]: v3.33.2
  - main [ref=f1e245]:
    - alert "Verify your email" [ref=f1e246]:
      - generic [ref=f1e251]:
        - generic [ref=f1e252]: Verify your email
        - generic [ref=f1e255]:
          - paragraph [ref=f1e256]: Confirm e2e_doctor_mx1og7u0@e2e.medbrains.localhost to secure your account — check your inbox for the link.
          - button "Resend" [ref=f1e257] [cursor=pointer]
    - navigation "Breadcrumb" [ref=f1e261]:
      - list [ref=f1e262]:
        - listitem [ref=f1e263]:
          - link "OPD Queue" [ref=f1e264] [cursor=pointer]:
            - /url: /opd
          - generic [aria-hidden] [ref=f1e265]: /
        - listitem [ref=f1e266]:
          - link "Encounters" [ref=f1e267] [cursor=pointer]:
            - /url: /opd/encounters
          - generic [aria-hidden] [ref=f1e268]: /
        - listitem [ref=f1e269]:
          - generic [ref=f1e270]: OPD Visit
    - generic [ref=f1e272]:
      - generic [ref=f1e273]:
        - generic [ref=f1e274]:
          - paragraph [ref=f1e275]: OPD Visit
          - generic [ref=f1e276]: open
        - generic [ref=f1e278]:
          - button "Print visit documents" [ref=f1e279] [cursor=pointer]
          - button "Back to Queue" [ref=f1e285] [cursor=pointer]
      - generic [ref=f1e292]:
        - generic [ref=f1e293]:
          - generic [ref=f1e294]:
            - generic [aria-hidden] [ref=f1e295]: EP
            - generic [ref=f1e296]:
              - generic [ref=f1e297]: E2E1795947145306 Patient1795947145306
              - generic [ref=f1e298]: MB-00003 · 41y · male
          - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e301]': No vitals on record
        - generic [ref=f1e308]:
          - generic [ref=f1e309]:
            - button "Patient" [ref=f1e311] [cursor=pointer]
            - button "OPD" [ref=f1e319] [cursor=pointer]
            - button "IPD" [ref=f1e328] [cursor=pointer]
            - generic [ref=f1e336]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e337]': Waiting on event
              - button "Pharmacy" [disabled] [ref=f1e340]
          - generic [ref=f1e347]:
            - button "Order Basket" [ref=f1e348] [cursor=pointer]
            - button "Lab" [ref=f1e357] [cursor=pointer]
            - button "Imaging" [ref=f1e363] [cursor=pointer]
            - button "Actions" [ref=f1e370] [cursor=pointer]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e381]': 3/4 ready
        - generic [ref=f1e384]:
          - generic [ref=f1e386]:
            - generic [ref=f1e387]:
              - paragraph [ref=f1e388]: Workup
              - tablist [ref=f1e389]:
                - tab "Vitals" [ref=f1e390] [cursor=pointer]
                - tab "Consultation" [selected] [ref=f1e396] [cursor=pointer]
                - tab "History" [ref=f1e401] [cursor=pointer]
                - tab "ROS" [ref=f1e407] [cursor=pointer]
                - tab "Physical Exam" [ref=f1e413] [cursor=pointer]
            - generic [ref=f1e420]:
              - paragraph [ref=f1e421]: Assessment & orders
              - tablist [ref=f1e422]:
                - tab "Diagnoses" [ref=f1e423] [cursor=pointer]
                - tab "Investigations" [ref=f1e428] [cursor=pointer]
                - tab "Procedures" [ref=f1e433] [cursor=pointer]
                - tab "Prescriptions" [ref=f1e438] [cursor=pointer]
                - tab "Referrals" [ref=f1e444] [cursor=pointer]
                - tab "Specialty" [ref=f1e450] [cursor=pointer]
            - generic [ref=f1e457]:
              - paragraph [ref=f1e458]: Close the visit
              - tablist [ref=f1e459]:
                - tab "Follow-up" [ref=f1e460] [cursor=pointer]
                - tab "Certificates" [ref=f1e465] [cursor=pointer]
            - button "More (7)" [ref=f1e473] [cursor=pointer]
          - tabpanel "Consultation" [ref=f1e480]:
            - generic [ref=f1e481]:
              - generic [ref=f1e483]:
                - generic [ref=f1e484]:
                  - paragraph [ref=f1e485]: From the digital record
                  - generic [ref=f1e486]:
                    - generic [ref=f1e487]: "File: not requested"
                    - button "Request file" [ref=f1e489] [cursor=pointer]
                - generic [ref=f1e498]:
                  - generic [ref=f1e499]:
                    - paragraph [ref=f1e500]: Allergies
                    - paragraph [ref=f1e501]: None recorded
                  - generic [ref=f1e502]:
                    - paragraph [ref=f1e503]: Recent diagnoses
                    - paragraph [ref=f1e504]: None recorded
                  - generic [ref=f1e505]:
                    - paragraph [ref=f1e506]: Current medicines
                    - paragraph [ref=f1e507]: None in the last 90 days
                  - generic [ref=f1e508]:
                    - paragraph [ref=f1e509]: Abnormal results
                    - paragraph [ref=f1e510]: None in the last 90 days
              - generic "Dictation" [ref=f1e511]:
                - generic [ref=f1e512]:
                  - generic [ref=f1e513]:
                    - paragraph [ref=f1e514]: Dictate this consultation
                    - generic [ref=f1e515]:
                      - button "Dictate" [ref=f1e516] [cursor=pointer]
                      - button "Upload recording" [ref=f1e523] [cursor=pointer]
                  - paragraph [ref=f1e530]: Your voice is transcribed on this hospital's own server and drafted into the note. You accept, edit or reject every section before anything is saved.
              - generic [ref=f1e531]:
                - generic [ref=f1e532]:
                  - paragraph [ref=f1e533]: Case sheet
                  - generic [ref=f1e534]:
                    - button "PDF" [ref=f1e535] [cursor=pointer]
                    - button "FHIR" [ref=f1e545] [cursor=pointer]
                    - button "New note" [ref=f1e552] [cursor=pointer]
                - generic "Consultation by E2E Doctor mx1og7u0" [ref=f1e560]:
                  - generic [ref=f1e561]:
                    - generic [ref=f1e562]:
                      - generic [ref=f1e563]:
                        - paragraph [ref=f1e564]: Consultation
                        - paragraph [ref=f1e565]: E2E Doctor mx1og7u0 · doctor · Reg E2E-mx1og7u0 · General Medicine · for care at Nov 29, 2026, 10:12 AM
                      - generic [ref=f1e566]: Signed Nov 29, 2026, 10:12 AM
                    - generic [ref=f1e571]:
                      - paragraph [ref=f1e573]: Subjective
                      - textbox [ref=f1e577]:
                        - paragraph [ref=f1e578]: Fever for three days
                    - generic [ref=f1e579]:
                      - button "Revise" [ref=f1e580] [cursor=pointer]
                      - button "Add addendum" [ref=f1e583] [cursor=pointer]
                      - button "Entered in error" [ref=f1e586] [cursor=pointer]
              - generic [ref=f1e589]:
                - paragraph [ref=f1e596]: Earlier notes
                - generic [ref=f1e597]:
                  - tablist [ref=f1e598]:
                    - tab "S" [selected] [ref=f1e599] [cursor=pointer]
                    - tab "O" [ref=f1e604] [cursor=pointer]
                    - tab "A" [ref=f1e610] [cursor=pointer]
                    - tab "P" [ref=f1e620] [cursor=pointer]
                  - tabpanel "S" [ref=f1e626]:
                    - generic [ref=f1e632]:
                      - generic [ref=f1e634]:
                        - paragraph [ref=f1e635]: OPD visit - Nov 29, 2026
                        - generic [ref=f1e636]: open
                      - generic [ref=f1e638]:
                        - paragraph [ref=f1e639]: Nov 29, 2026, 10:12 AM - General Medicine - Dr. E2E Doctor mx1og7u0
                        - textbox [ref=f1e643]:
                          - paragraph [ref=f1e644]: Fever for three days
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e645]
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