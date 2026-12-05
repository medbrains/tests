# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ai-draft-accept.spec.ts >> an AI draft reaches the note only when the doctor accepts it
- Location: e2e/journeys/ai-draft-accept.spec.ts:16:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('textbox', { name: 'Plan', exact: true })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('textbox', { name: 'Plan', exact: true }) with timeout 10000ms
  - waiting for getByRole('textbox', { name: 'Plan', exact: true })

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
  - paragraph: E2E Doctor mxa9vq49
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
  - paragraph: v3.35.7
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
  - text: E2E1796466863580 Patient1796466863580 UHID-00007 · 41y · male No vitals on record
  - region "Visit summary":
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Vitals
    - paragraph: No vitals yet
    - paragraph: Diagnoses
    - paragraph: None
    - paragraph: Current medicines
    - paragraph: None in 90 days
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
    - paragraph: E2E Doctor mxa9vq49 · doctor · Reg E2E-mxa9vq49-w2 · General Medicine · for care at Dec 5, 2026, 10:34 AM
    - text: Draft — not signed
    - paragraph: History
    - paragraph: Not recorded. Edit on the History tab.
    - paragraph: Review of systems
    - paragraph: Not recorded. Edit on the ROS tab.
    - paragraph: Examination
    - paragraph: Not recorded. Edit on the Physical Exam tab.
    - tablist "Note sections":
      - tab "Subjective Empty" [selected]:
        - paragraph: Subjective
        - paragraph: Empty
      - tab "Objective Empty":
        - paragraph: Objective
        - paragraph: Empty
      - tab "Assessment Empty":
        - paragraph: Assessment
        - paragraph: Empty
      - tab "Plan Empty":
        - paragraph: Plan
        - paragraph: Empty
    - tabpanel "Subjective Empty":
      - paragraph: Subjective (history, complaints)
      - button "Bold":
        - img
      - button "Italic":
        - img
      - button "Bullet list":
        - img
      - button "Ordered list":
        - img
      - textbox "Subjective (history, complaints)":
        - paragraph
    - paragraph: Draft, not signed · saves as you type
    - paragraph: Ctrl+Enter saves now
    - button "Sign note"
    - button "Discard draft"
    - paragraph: Earlier notes
    - paragraph: No earlier notes for this patient.
- button "Open MedBrains assistant (drag to reposition)"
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
> 40 |   await expect(plan).toBeVisible();
     |                      ^ Error: expect(locator).toBeVisible() failed
  41 |   // Nothing is offered before the assistant has said anything.
  42 |   await expect(page.getByRole("button", { name: "Insert AI draft into Plan" })).toHaveCount(0);
  43 | 
  44 |   await page.getByRole("button", { name: /Open MedBrains assistant/ }).click();
  45 |   const assistant = page.getByRole("dialog");
  46 |   await assistant.getByRole("textbox", { name: "Message the assistant" }).fill("Draft a plan");
  47 |   await assistant.getByRole("button", { name: "Send message" }).click();
  48 |   await expect(assistant.getByText(AI_PLAN)).toBeVisible();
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