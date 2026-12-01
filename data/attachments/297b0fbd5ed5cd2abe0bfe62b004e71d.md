# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ai-draft-accept.spec.ts >> an AI draft reaches the note only when the doctor accepts it
- Location: e2e/journeys/ai-draft-accept.spec.ts:16:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('dialog').getByText('Paracetamol 500 mg if fever above 38.5 C')
Expected: visible
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('dialog').getByText('Paracetamol 500 mg if fever above 38.5 C') with timeout 10000ms
  - waiting for getByRole('dialog').getByText('Paracetamol 500 mg if fever above 38.5 C')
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
  - paragraph: E2E Doctor mx52gjw0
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
  - paragraph: v3.35.6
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
  - text: E2E1796152092708 Patient1796152092708 UHID-00005 · 41y · male No vitals on record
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
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Recent diagnoses
    - paragraph: None recorded
    - paragraph: Current medicines
    - paragraph: None in the last 90 days
    - paragraph: Abnormal results
    - paragraph: None in the last 90 days
    - paragraph: Dictate this consultation
    - button "Dictate"
    - button "Upload recording"
    - paragraph: Your voice is transcribed on this hospital's own server and drafted into the note. You accept, edit or reject every section before anything is saved.
    - paragraph: Case sheet
    - button "PDF":
      - img
      - text: PDF
    - button "FHIR":
      - img
      - text: FHIR
    - button "New note":
      - img
      - text: New note
      - img
    - paragraph: Consultation
    - paragraph: E2E Doctor mx52gjw0 · doctor · Reg E2E-mx52gjw0-w2 · General Medicine · for care at Dec 1, 2026, 7:08 PM
    - text: Draft — not signed
    - paragraph: Subjective
    - button "Bold":
      - img
    - button "Italic":
      - img
    - button "Bullet list":
      - img
    - button "Ordered list":
      - img
    - textbox "Subjective":
      - paragraph
    - paragraph: History
    - paragraph: Not recorded. Edit on the History tab.
    - paragraph: Review of systems
    - paragraph: Not recorded. Edit on the ROS tab.
    - paragraph: Objective
    - button "Bold":
      - img
    - button "Italic":
      - img
    - button "Bullet list":
      - img
    - button "Ordered list":
      - img
    - textbox "Objective":
      - paragraph
    - paragraph: Examination
    - paragraph: Not recorded. Edit on the Physical Exam tab.
    - paragraph: Assessment
    - button "Bold":
      - img
    - button "Italic":
      - img
    - button "Bullet list":
      - img
    - button "Ordered list":
      - img
    - textbox "Assessment":
      - paragraph
    - paragraph: Plan
    - button "Bold":
      - img
    - button "Italic":
      - img
    - button "Bullet list":
      - img
    - button "Ordered list":
      - img
    - textbox "Plan":
      - paragraph
    - button "Sign"
    - button "Discard draft"
    - img
    - paragraph: Earlier notes
    - tablist:
      - tab "S" [selected]:
        - img
        - text: S
      - tab "O":
        - img
        - text: O
      - tab "A":
        - img
        - text: A
      - tab "P":
        - img
        - text: P
    - tabpanel "S":
      - paragraph: No prior subjective note has been captured.
- dialog:
  - paragraph: MedBrains Assistant
  - button "About AI support": AI
  - paragraph: online
  - button "Open full-screen assistant":
    - img
  - button "New chat":
    - img
  - button "Conversation history":
    - img
  - paragraph: Draft a plan
  - text: AI generated
  - status: Assistant is thinking
  - textbox "Message the assistant":
    - /placeholder: Ask MedBrains…
  - button "Send message" [disabled]:
    - img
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
  12 | import { expect, test } from "./support/world";
  13 | 
  14 | const AI_PLAN = "Paracetamol 500 mg if fever above 38.5 C";
  15 | 
  16 | test("an AI draft reaches the note only when the doctor accepts it", async ({
  17 |   hospital,
  18 |   request,
  19 | }) => {
  20 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  21 |   const patient = await createPatientApi(hospital.admin);
  22 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  23 |     departmentId: (await getOpdDept(doctorCtx)).id,
  24 |   });
  25 | 
  26 |   const page = await hospital.as("doctor");
  27 |   await page.route("**/api/ai/chat", (route) =>
  28 |     route.fulfill({
  29 |       status: 200,
  30 |       headers: { "content-type": "text/event-stream" },
  31 |       body: `data: ${JSON.stringify({ type: "text", text: AI_PLAN })}\n\ndata: {"type":"done"}\n\n`,
  32 |     }),
  33 |   );
  34 | 
  35 |   await page.goto(`/opd/encounters/${encounterId}`);
  36 |   await page.getByRole("tab", { name: "Consultation" }).click();
  37 |   await page.getByRole("button", { name: "New note" }).click();
  38 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  39 |   const plan = page.getByRole("textbox", { name: "Plan", exact: true });
  40 |   await expect(plan).toBeVisible();
  41 |   // Nothing is offered before the assistant has said anything.
  42 |   await expect(page.getByRole("button", { name: "Insert AI draft into Plan" })).toHaveCount(0);
  43 | 
  44 |   await page.getByRole("button", { name: /Open MedBrains assistant/ }).click();
  45 |   const assistant = page.getByRole("dialog");
  46 |   await assistant.getByRole("textbox", { name: "Message the assistant" }).fill("Draft a plan");
  47 |   await assistant.getByRole("button", { name: "Send message" }).click();
> 48 |   await expect(assistant.getByText(AI_PLAN)).toBeVisible();
     |                                              ^ Error: expect(locator).toBeVisible() failed
  49 |   await expect(assistant.getByLabel("AI-generated answer")).toBeVisible();
  50 |   await assistant.getByRole("button", { name: "Use in note" }).click();
  51 |   await page.keyboard.press("Escape");
  52 | 
  53 |   // Offered, not applied: the plan is still empty until the doctor accepts.
  54 |   await expect(plan).not.toContainText(AI_PLAN);
  55 |   await page.getByRole("button", { name: "Insert AI draft into Plan" }).click();
  56 |   const review = page.getByRole("dialog", { name: "AI draft for Plan" });
  57 |   await expect(review.getByLabel("AI-generated draft")).toBeVisible();
  58 |   await expect(plan).not.toContainText(AI_PLAN);
  59 |   await review.getByRole("button", { name: "Accept and insert" }).click();
  60 | 
  61 |   await expect(plan).toContainText(AI_PLAN);
  62 |   await expect(page.getByLabel("Plan includes accepted AI text")).toBeVisible();
  63 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  64 | 
  65 |   // The mark is the server's record, not the screen's memory.
  66 |   await page.reload();
  67 |   await page.getByRole("tab", { name: "Consultation" }).click();
  68 |   await expect(page.getByRole("textbox", { name: "Plan", exact: true })).toContainText(AI_PLAN, {
  69 |     timeout: 15_000,
  70 |   });
  71 |   await expect(page.getByLabel("Plan includes accepted AI text")).toBeVisible();
  72 | });
  73 | 
```