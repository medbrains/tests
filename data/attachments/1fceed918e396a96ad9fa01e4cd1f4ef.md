# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ai-draft-accept.spec.ts >> an AI draft reaches the note only when the doctor accepts it
- Location: e2e/journeys/ai-draft-accept.spec.ts:17:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('button', { name: /Open MedBrains assistant/ })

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
            - paragraph [ref=f1e61]: E2E Doctor mxx1ec6j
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
              - generic [ref=f1e139]: E2E1797843406344 Patient1797843406344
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
                - generic "Consultation by E2E Doctor mxx1ec6j" [ref=f1e357]:
                  - generic [ref=f1e358]:
                    - generic [ref=f1e359]:
                      - generic [ref=f1e360]:
                        - paragraph [ref=f1e361]: Consultation
                        - paragraph [ref=f1e362]: E2E Doctor mxx1ec6j · doctor · Reg E2E-mxx1ec6j-w2 · General Medicine · for care at Dec 21, 2026, 8:57 AM
                      - generic [ref=f1e363]: Draft — not signed
                    - generic [ref=f1e367]:
                      - generic [ref=f1e368]:
                        - paragraph [ref=f1e369]: History
                        - paragraph [ref=f1e370]: Not recorded. Edit on the History tab.
                      - generic [ref=f1e371]:
                        - paragraph [ref=f1e372]: Review of systems
                        - paragraph [ref=f1e373]: Not recorded. Edit on the ROS tab.
                      - generic [ref=f1e374]:
                        - paragraph [ref=f1e375]: Examination
                        - paragraph [ref=f1e376]: Not recorded. Edit on the Physical Exam tab.
                      - generic [ref=f1e377]:
                        - tablist "Note sections" [ref=f1e378]:
                          - tab [ref=f1e379] [cursor=pointer]:
                            - generic [ref=f1e381]:
                              - paragraph [ref=f1e382]: Subjective
                              - paragraph [ref=f1e383]: Empty
                          - tab [ref=f1e384] [cursor=pointer]:
                            - generic [ref=f1e386]:
                              - paragraph [ref=f1e387]: Objective
                              - paragraph [ref=f1e388]: Empty
                          - tab [ref=f1e389] [cursor=pointer]:
                            - generic [ref=f1e391]:
                              - paragraph [ref=f1e392]: Assessment
                              - paragraph [ref=f1e393]: Empty
                          - tab [active] [selected] [ref=f1e394] [cursor=pointer]:
                            - generic [ref=f1e396]:
                              - paragraph [ref=f1e397]: Plan
                              - paragraph [ref=f1e398]: Empty
                        - tabpanel "Plan Empty" [ref=f1e399]:
                          - generic [ref=f1e400]:
                            - generic [ref=f1e401]:
                              - paragraph [ref=f1e402]: Plan (treatment, advice, follow-up)
                              - button "Insert clinical dot phrase" [ref=f1e403] [cursor=pointer]:
                                - generic [ref=f1e404]: .Phrases
                            - generic [ref=f1e409]:
                              - generic [ref=f1e411]:
                                - button "Bold" [ref=f1e412] [cursor=pointer]
                                - button "Italic" [ref=f1e417] [cursor=pointer]
                                - button "Bullet list" [ref=f1e421] [cursor=pointer]
                                - button "Ordered list" [ref=f1e424] [cursor=pointer]
                              - textbox "Plan (treatment, advice, follow-up)" [ref=f1e431]:
                                - paragraph [ref=f1e432]
                      - generic [ref=f1e433]:
                        - paragraph [ref=f1e435]: Draft, not signed · saves as you type
                        - generic [ref=f1e436]:
                          - paragraph [ref=f1e437]: Ctrl+Enter saves now
                          - button "Sign note" [ref=f1e438] [cursor=pointer]
                    - button "Discard draft" [ref=f1e442] [cursor=pointer]
              - generic [ref=f1e446]:
                - paragraph [ref=f1e447]: Earlier notes
                - paragraph [ref=f1e448]: No earlier notes for this patient.
```

# Test source

```ts
  1  | /**
  2  |  * AI proposes, a clinician accepts (#4895). An assistant answer is labelled
  3  |  * as AI, reaches a note only through an explicit Accept on the case sheet,
  4  |  * and the accepted section stays marked AI-assisted after a reload.
  5  |  *
  6  |  * The language model is the one external system mocked here: `/api/ai/chat`
  7  |  * answers a canned stream, because no model runs in the test environment.
  8  |  */
  9  | import { loginAsRoleApi } from "../helpers/api";
  10 | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  11 | import { getOpdDept } from "../helpers/seed-resolvers";
  12 | import { aiMark, noteSection, openNoteSection } from "./support/soap";
  13 | import { expect, test } from "./support/world";
  14 | 
  15 | const AI_PLAN = "Paracetamol 500 mg if fever above 38.5 C";
  16 | 
  17 | test("an AI draft reaches the note only when the doctor accepts it", async ({
  18 |   hospital,
  19 |   request,
  20 | }) => {
  21 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  22 |   const patient = await createPatientApi(hospital.admin);
  23 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  24 |     departmentId: (await getOpdDept(doctorCtx)).id,
  25 |   });
  26 | 
  27 |   const page = await hospital.as("doctor");
  28 |   await page.route("**/api/ai/chat", (route) =>
  29 |     route.fulfill({
  30 |       status: 200,
  31 |       headers: { "content-type": "text/event-stream" },
  32 |       body: `data: ${JSON.stringify({ type: "text", text: AI_PLAN })}\n\ndata: {"type":"done"}\n\n`,
  33 |     }),
  34 |   );
  35 | 
  36 |   await page.goto(`/opd/encounters/${encounterId}`);
  37 |   await page.getByRole("tab", { name: "Consultation" }).click();
  38 |   await page.getByRole("button", { name: "New note" }).click();
  39 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  40 |   await openNoteSection(page, "Plan");
  41 |   const plan = noteSection(page, "Plan");
  42 |   await expect(plan).toBeVisible();
  43 |   // Nothing is offered before the assistant has said anything.
  44 |   await expect(page.getByRole("button", { name: "Insert AI draft into Plan" })).toHaveCount(0);
  45 | 
> 46 |   await page.getByRole("button", { name: /Open MedBrains assistant/ }).click();
     |                                                                        ^ Error: locator.click: Target page, context or browser has been closed
  47 |   const assistant = page.getByRole("dialog");
  48 |   await assistant.getByRole("textbox", { name: "Message the assistant" }).fill("Draft a plan");
  49 |   await assistant.getByRole("button", { name: "Send message" }).click();
  50 |   await expect(assistant.getByText(AI_PLAN)).toBeVisible();
  51 |   await expect(assistant.getByLabel("AI-generated answer")).toBeVisible();
  52 |   await assistant.getByRole("button", { name: "Use in note" }).click();
  53 |   await page.keyboard.press("Escape");
  54 | 
  55 |   // Offered, not applied: the plan is still empty until the doctor accepts.
  56 |   await expect(plan).not.toContainText(AI_PLAN);
  57 |   await page.getByRole("button", { name: "Insert AI draft into Plan" }).click();
  58 |   const review = page.getByRole("dialog", { name: "AI draft for Plan" });
  59 |   await expect(review.getByLabel("AI-generated draft")).toBeVisible();
  60 |   await expect(plan).not.toContainText(AI_PLAN);
  61 |   await review.getByRole("button", { name: "Accept and insert" }).click();
  62 | 
  63 |   await expect(plan).toContainText(AI_PLAN);
  64 |   await expect(aiMark(page, "Plan")).toBeVisible();
  65 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  66 | 
  67 |   // The mark is the server's record, not the screen's memory.
  68 |   await page.reload();
  69 |   await page.getByRole("tab", { name: "Consultation" }).click();
  70 |   await openNoteSection(page, "Plan");
  71 |   await expect(noteSection(page, "Plan")).toContainText(AI_PLAN, { timeout: 15_000 });
  72 |   await expect(aiMark(page, "Plan")).toBeVisible();
  73 | });
  74 | 
```