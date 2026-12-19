# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ai-dictation.spec.ts >> a doctor dictates by upload and only the accepted sections reach the note
- Location: e2e/journeys/ai-dictation.spec.ts:68:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByLabel('Dictation').getByRole('button', { name: 'Dictate' })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByLabel('Dictation').getByRole('button', { name: 'Dictate' }) with timeout 10000ms
  - waiting for getByLabel('Dictation').getByRole('button', { name: 'Dictate' })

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
  - paragraph: E2E Doctor mxu43012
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
  - paragraph: v3.36.1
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
  - text: open Facility not recorded
  - button "Print visit documents":
    - img
  - button "Back to Queue":
    - img
    - text: Back to Queue
  - text: E2E1797666434530 Patient1797666434530 UHID-00004 · 41y · male No vitals on record
  - region "Visit summary":
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Vitals
    - paragraph: No vitals yet
    - paragraph: Diagnoses
    - paragraph: None
    - paragraph: Current medicines
    - paragraph: None in 90 days
    - button "15-sec AI Brief":
      - text: 15-sec AI Brief
      - img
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
  - tablist:
    - tab "Consultation" [selected]:
      - img
      - text: Consultation
    - tab "Vitals":
      - img
      - text: Vitals
    - tab "Prescriptions":
      - img
      - text: Prescriptions
    - tab "Diagnoses":
      - img
      - text: Diagnoses
    - tab "Investigations":
      - img
      - text: Investigations
    - tab "History":
      - img
      - text: History
    - tab "Physical Exam":
      - img
      - text: Physical Exam
  - button "More (13)"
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
    - text: 1. Converse 2. Transcribe & Draft 3. Review & Convert 4. Sign & Prescribe
    - combobox "Conversation language": Tamil + English (Auto)
    - img
    - combobox "Target note type": "Convert to: Consultation"
    - img
    - text: "Target: New Consultation draft"
    - switch "Hands-free"
    - text: Hands-free
    - button "Start conversing"
    - button "Upload recording"
    - paragraph: Full Doctor-Patient conversations in Tamil + English (Auto) are transcribed, drafted into Consultation, and kept alongside the original verbatim transcript. You review every section before anything is saved.
    - paragraph: Case sheet
    - button "New note":
      - img
      - text: New note
      - img
    - paragraph: No notes on this visit yet.
    - paragraph: Earlier notes
    - paragraph: No earlier notes for this patient.
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  3   |  * A doctor uploads a recording on the consultation, reviews the draft beside
  4   |  * the transcript section by section, and only what they accept reaches their
  5   |  * note, marked AI-assisted; an accepted medicine waits on the prescription
  6   |  * pad and is prescribed there.
  7   |  *
  8   |  * The hospital's two machines are the only things faked: a whisper.cpp
  9   |  * server and a local model (Ollama's OpenAI-compatible chat), both small
  10  |  * HTTP servers started here and named in the hospital's dictation setting.
  11  |  */
  12  | import { createServer, type Server } from "node:http";
  13  | import type { AddressInfo } from "node:net";
  14  | import { api, loginAsRoleApi } from "../helpers/api";
  15  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  16  | import { getOpdDept } from "../helpers/seed-resolvers";
  17  | import { expectScreenAccessible } from "./support/a11y";
  18  | import { aiMark, noteSection, openNoteSection } from "./support/soap";
  19  | import { expect, test } from "./support/world";
  20  | 
  21  | const TRANSCRIPT = "Cough for a week. Chest clear. Viral bronchitis. Steam inhalation, review in a week.";
  22  | const DRAFT = {
  23  |   complaint: "Cough for a week",
  24  |   history: "",
  25  |   examination: "Chest clear",
  26  |   diagnoses: [{ description: "Acute bronchitis", icd10_code: "J20.9" }],
  27  |   plan: "Steam inhalation, review in a week",
  28  |   medicines: [{ name: "Cetirizine", dose: "10 mg", frequency: "at night", duration: "5 days", route: "oral" }],
  29  | };
  30  | 
  31  | /** Answer every POST with `body`; the server's address. */
  32  | async function fake(body: (path: string) => unknown): Promise<{ url: string; server: Server }> {
  33  |   const server = createServer((req, res) => {
  34  |     req.resume();
  35  |     req.on("end", () => {
  36  |       res.writeHead(200, { "content-type": "application/json" });
  37  |       res.end(JSON.stringify(body(req.url ?? "")));
  38  |     });
  39  |   });
  40  |   await new Promise<void>((resolve) => server.listen(0, "127.0.0.1", resolve));
  41  |   const { port } = server.address() as AddressInfo;
  42  |   return { url: `http://127.0.0.1:${port}`, server };
  43  | }
  44  | 
  45  | const whisperReply = () => ({ text: TRANSCRIPT });
  46  | const modelReply = () => ({
  47  |   id: "chatcmpl-1",
  48  |   object: "chat.completion",
  49  |   created: 0,
  50  |   model: "llama3.2",
  51  |   choices: [
  52  |     {
  53  |       index: 0,
  54  |       finish_reason: "tool_calls",
  55  |       message: {
  56  |         role: "assistant",
  57  |         content: "",
  58  |         tool_calls: [
  59  |           { id: "call_1", index: 0, type: "function",
  60  |             function: { name: "submit", arguments: JSON.stringify(DRAFT) } },
  61  |         ],
  62  |       },
  63  |     },
  64  |   ],
  65  |   usage: { prompt_tokens: 1, completion_tokens: 1, total_tokens: 2 },
  66  | });
  67  | 
  68  | test("a doctor dictates by upload and only the accepted sections reach the note", async ({
  69  |   hospital,
  70  |   request,
  71  | }) => {
  72  |   test.setTimeout(120_000);
  73  |   const whisper = await fake(whisperReply);
  74  |   const model = await fake(modelReply);
  75  |   const restore: Array<() => Promise<unknown>> = [];
  76  |   try {
  77  |     // A hospital's AI is off until an admin switches it on (#6388); off, dictation
  78  |     // transcribes but drafts nothing. Switch it on as the AI settings card does.
  79  |     const ai = await api<{ assistant_enabled: boolean }>(hospital.admin, "GET", "/api/admin/ai-settings");
  80  |     await api(hospital.admin, "PUT", "/api/admin/ai-settings", { assistant_enabled: true });
  81  |     restore.push(() =>
  82  |       api(hospital.admin, "PUT", "/api/admin/ai-settings", { assistant_enabled: ai.assistant_enabled }),
  83  |     );
  84  |     // Dictation settings have their own endpoint (validated and audited); the
  85  |     // generic settings route refuses them. Put the hospital's back after.
  86  |     const before = await api<Record<string, unknown>>(hospital.admin, "GET", "/api/admin/dictation/settings");
  87  |     await api(hospital.admin, "PUT", "/api/admin/dictation/settings", {
  88  |       ...before,
  89  |       stt_url: whisper.url,
  90  |       llm_url: model.url,
  91  |     });
  92  |     restore.push(() => api(hospital.admin, "PUT", "/api/admin/dictation/settings", before));
  93  |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  94  |     const patient = await createPatientApi(hospital.admin);
  95  |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  96  |       departmentId: (await getOpdDept(doctorCtx)).id,
  97  |     });
  98  | 
  99  |     const page = await hospital.as("doctor");
  100 |     await page.goto(`/opd/encounters/${encounterId}`);
  101 |     await page.getByRole("tab", { name: "Consultation" }).click();
  102 |     const panel = page.getByLabel("Dictation");
> 103 |     await expect(panel.getByRole("button", { name: "Dictate" })).toBeVisible();
      |                                                                  ^ Error: expect(locator).toBeVisible() failed
  104 | 
  105 |     await panel.locator('input[type="file"]').setInputFiles({
  106 |       name: "consultation.webm",
  107 |       mimeType: "audio/webm",
  108 |       buffer: Buffer.from([0x1a, 0x45, 0xdf, 0xa3, 1, 2, 3, 4]),
  109 |     });
  110 | 
  111 |     // The draft sits beside what was said, labelled, and nothing is saved yet.
  112 |     await expect(panel.getByTestId("dictation-transcript")).toHaveText(TRANSCRIPT, {
  113 |       timeout: 20_000,
  114 |     });
  115 |     await expect(panel.getByLabel("AI-drafted from your dictation")).toBeVisible();
  116 |     // The fake model writes J20.9; codes come only from the terminology (MB-219).
  117 |     const drafted = panel.getByLabel("Assessment as drafted");
  118 |     await expect(drafted).toHaveValue(/^Acute bronchitis/);
  119 |     await expect(drafted).not.toHaveValue(/J20\.9/);
  120 |     await expect(panel.getByRole("button", { name: "Save to note" })).toBeDisabled();
  121 |     // The review screen meets WCAG 2.2 AA (labelled controls, contrast, names).
  122 |     await expectScreenAccessible(page, "opd-dictation-review");
  123 | 
  124 |     // The doctor corrects the assessment, keeps the plan, drops the rest.
  125 |     const assessment = panel.getByLabel("Assessment as drafted");
  126 |     await assessment.fill("Acute viral bronchitis");
  127 |     await panel.getByRole("button", { name: "Accept: Assessment" }).click();
  128 |     await panel.getByRole("button", { name: "Accept: Plan" }).click();
  129 |     await panel.getByRole("button", { name: "Reject: Subjective" }).click();
  130 |     await panel.getByRole("button", { name: "Reject: Objective" }).click();
  131 |     await panel.getByRole("button", { name: "Add to prescription pad: Cetirizine" }).click();
  132 |     await panel.getByRole("button", { name: "Save to note" }).click();
  133 |     await expect(page.getByText("Saved to your note")).toBeVisible({ timeout: 15_000 });
  134 | 
  135 |     // The note holds exactly what was accepted, marked AI-assisted.
  136 |     // Only the front tab's section is on screen, so each is brought forward to be read.
  137 |     await openNoteSection(page, "Assessment");
  138 |     await expect(noteSection(page, "Assessment")).toContainText("Acute viral bronchitis", {
  139 |       timeout: 15_000,
  140 |     });
  141 |     await openNoteSection(page, "Plan");
  142 |     await expect(noteSection(page, "Plan")).toContainText("Steam inhalation, review in a week");
  143 |     await expect(aiMark(page, "Plan")).toBeVisible();
  144 |     await openNoteSection(page, "Subjective");
  145 |     await expect(noteSection(page, "Subjective")).not.toContainText("Cough for a week");
  146 | 
  147 |     // The medicine is a suggestion, not a prescription. This hospital's
  148 |     // formulary has no drug by the spoken name, so the doctor is asked to pick
  149 |     // one, with what they said read back; nothing is guessed for them.
  150 |     await page.getByRole("tab", { name: "Prescriptions" }).click();
  151 |     await expect(page.getByText("Pick the drug for these dictated medicines")).toBeVisible();
  152 |     await expect(page.getByText("Cetirizine 10 mg at night 5 days oral")).toBeVisible();
  153 |     await expect(page.getByRole("textbox", { name: "Drug for Cetirizine" })).toBeVisible();
  154 |   } finally {
  155 |     for (const undo of restore.reverse()) await undo();
  156 |     whisper.server.close();
  157 |     model.server.close();
  158 |   }
  159 | });
  160 | 
```