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
            - paragraph [ref=f1e61]: E2E Doctor mxm0uwct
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
      - paragraph [ref=f1e98]: v3.36.0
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
        - generic [ref=f1e118]:
          - button "Print visit documents" [ref=f1e119] [cursor=pointer]
          - button "Back to Queue" [ref=f1e125] [cursor=pointer]
      - generic [ref=f1e132]:
        - generic [ref=f1e133]:
          - generic [ref=f1e134]:
            - generic [aria-hidden] [ref=f1e135]: EP
            - generic [ref=f1e136]:
              - generic [ref=f1e137]: E2E1797177264468 Patient1797177264468
              - generic [ref=f1e138]: UHID-00006 · 41y · male
          - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e141]': No vitals on record
        - region "Visit summary" [ref=f1e148]:
          - generic [ref=f1e149]:
            - paragraph [ref=f1e153]: Allergies
            - paragraph [ref=f1e154]: None recorded
          - generic [ref=f1e155]:
            - paragraph [ref=f1e160]: Vitals
            - paragraph [ref=f1e161]: No vitals yet
          - generic [ref=f1e162]:
            - paragraph [ref=f1e168]: Diagnoses
            - paragraph [ref=f1e169]: None
          - generic [ref=f1e170]:
            - paragraph [ref=f1e175]: Current medicines
            - paragraph [ref=f1e176]: None in 90 days
        - generic [ref=f1e178]:
          - generic [ref=f1e179]:
            - button "Patient" [ref=f1e181] [cursor=pointer]
            - button "OPD" [ref=f1e189] [cursor=pointer]
            - button "IPD" [ref=f1e198] [cursor=pointer]
            - generic [ref=f1e206]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e207]': Waiting on event
              - button "Pharmacy" [disabled] [ref=f1e210]
          - generic [ref=f1e217]:
            - button "Order Basket" [ref=f1e218] [cursor=pointer]
            - button "Lab" [ref=f1e227] [cursor=pointer]
            - button "Imaging" [ref=f1e233] [cursor=pointer]
            - button "Actions" [ref=f1e240] [cursor=pointer]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e251]': 3/4 ready
        - generic [ref=f1e254]:
          - generic [ref=f1e256]:
            - tablist [ref=f1e257]:
              - tab "Consultation" [selected] [ref=f1e258] [cursor=pointer]
              - tab "Vitals" [ref=f1e263] [cursor=pointer]
              - tab "Prescriptions" [ref=f1e269] [cursor=pointer]
              - tab "Diagnoses" [ref=f1e275] [cursor=pointer]
              - tab "Investigations" [ref=f1e280] [cursor=pointer]
              - tab "History" [ref=f1e285] [cursor=pointer]
              - tab "Physical Exam" [ref=f1e291] [cursor=pointer]
            - button "More (13)" [ref=f1e299] [cursor=pointer]
          - tabpanel "Consultation" [ref=f1e306]:
            - generic [ref=f1e307]:
              - generic [ref=f1e309]:
                - paragraph [ref=f1e311]: From the digital record
                - generic [ref=f1e312]:
                  - generic [ref=f1e313]:
                    - paragraph [ref=f1e314]: Allergies
                    - paragraph [ref=f1e315]: None recorded
                  - generic [ref=f1e316]:
                    - paragraph [ref=f1e317]: Recent diagnoses
                    - paragraph [ref=f1e318]: None recorded
                  - generic [ref=f1e319]:
                    - paragraph [ref=f1e320]: Current medicines
                    - paragraph [ref=f1e321]: None in the last 90 days
                  - generic [ref=f1e322]:
                    - paragraph [ref=f1e323]: Abnormal results
                    - paragraph [ref=f1e324]: None in the last 90 days
              - generic [ref=f1e326]:
                - generic [ref=f1e327]:
                  - paragraph [ref=f1e328]: Case sheet
                  - generic [ref=f1e329]:
                    - button "PDF" [ref=f1e330] [cursor=pointer]
                    - button "FHIR" [ref=f1e340] [cursor=pointer]
                    - button "New note" [ref=f1e347] [cursor=pointer]
                - generic "Consultation by E2E Doctor mxm0uwct" [ref=f1e355]:
                  - generic [ref=f1e356]:
                    - generic [ref=f1e357]:
                      - generic [ref=f1e358]:
                        - paragraph [ref=f1e359]: Consultation
                        - paragraph [ref=f1e360]: E2E Doctor mxm0uwct · doctor · Reg E2E-mxm0uwct-w1 · General Medicine · for care at Dec 13, 2026, 3:54 PM
                      - generic [ref=f1e361]: Draft — not signed
                    - generic [ref=f1e365]:
                      - generic [ref=f1e366]:
                        - paragraph [ref=f1e367]: History
                        - paragraph [ref=f1e368]: Not recorded. Edit on the History tab.
                      - generic [ref=f1e369]:
                        - paragraph [ref=f1e370]: Review of systems
                        - paragraph [ref=f1e371]: Not recorded. Edit on the ROS tab.
                      - generic [ref=f1e372]:
                        - paragraph [ref=f1e373]: Examination
                        - paragraph [ref=f1e374]: Not recorded. Edit on the Physical Exam tab.
                      - generic [ref=f1e375]:
                        - tablist "Note sections" [ref=f1e376]:
                          - tab [ref=f1e377] [cursor=pointer]:
                            - generic [ref=f1e379]:
                              - paragraph [ref=f1e380]: Subjective
                              - paragraph [ref=f1e381]: Empty
                          - tab [ref=f1e382] [cursor=pointer]:
                            - generic [ref=f1e384]:
                              - paragraph [ref=f1e385]: Objective
                              - paragraph [ref=f1e386]: Empty
                          - tab [ref=f1e387] [cursor=pointer]:
                            - generic [ref=f1e389]:
                              - paragraph [ref=f1e390]: Assessment
                              - paragraph [ref=f1e391]: Empty
                          - tab [active] [selected] [ref=f1e392] [cursor=pointer]:
                            - generic [ref=f1e394]:
                              - paragraph [ref=f1e395]: Plan
                              - paragraph [ref=f1e396]: Empty
                        - tabpanel "Plan Empty" [ref=f1e397]:
                          - generic [ref=f1e398]:
                            - generic [ref=f1e399]:
                              - paragraph [ref=f1e400]: Plan (treatment, advice, follow-up)
                              - button "Insert clinical dot phrase" [ref=f1e401] [cursor=pointer]:
                                - generic [ref=f1e402]: .Phrases
                            - generic [ref=f1e407]:
                              - generic [ref=f1e409]:
                                - button "Bold" [ref=f1e410] [cursor=pointer]
                                - button "Italic" [ref=f1e415] [cursor=pointer]
                                - button "Bullet list" [ref=f1e419] [cursor=pointer]
                                - button "Ordered list" [ref=f1e422] [cursor=pointer]
                              - textbox "Plan (treatment, advice, follow-up)" [ref=f1e429]:
                                - paragraph [ref=f1e430]
                      - generic [ref=f1e431]:
                        - paragraph [ref=f1e433]: Draft, not signed · saves as you type
                        - generic [ref=f1e434]:
                          - paragraph [ref=f1e435]: Ctrl+Enter saves now
                          - button "Sign note" [ref=f1e436] [cursor=pointer]
                    - button "Discard draft" [ref=f1e440] [cursor=pointer]
              - generic [ref=f1e444]:
                - paragraph [ref=f1e445]: Earlier notes
                - paragraph [ref=f1e446]: No earlier notes for this patient.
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