# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ai-dictation.spec.ts >> a doctor dictates by upload and only the accepted sections reach the note
- Location: e2e/journeys/ai-dictation.spec.ts:67:1

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('textbox', { name: 'Assessment', exact: true })
Expected substring: "Acute viral bronchitis"
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toContainText" getByRole('textbox', { name: 'Assessment', exact: true }) with timeout 15000ms
  - waiting for getByRole('textbox', { name: 'Assessment', exact: true })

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
  - paragraph: E2E Doctor mxa9vq47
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
  - text: E2E1796466847637 Patient1796466847637 UHID-00002 · 41y · male No vitals on record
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
    - paragraph: E2E Doctor mxa9vq47 · doctor · Reg E2E-mxa9vq47-w1 · General Medicine · for care at Dec 5, 2026, 10:34 AM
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
      - tab "Assessment Written":
        - paragraph: Assessment
        - paragraph: Written
      - tab "Plan Written":
        - paragraph: Plan
        - paragraph: Written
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
  35  |       res.writeHead(200, { "content-type": "application/json" });
  36  |       res.end(JSON.stringify(body(req.url ?? "")));
  37  |     });
  38  |   });
  39  |   await new Promise<void>((resolve) => server.listen(0, "127.0.0.1", resolve));
  40  |   const { port } = server.address() as AddressInfo;
  41  |   return { url: `http://127.0.0.1:${port}`, server };
  42  | }
  43  | 
  44  | const whisperReply = () => ({ text: TRANSCRIPT });
  45  | const modelReply = () => ({
  46  |   id: "chatcmpl-1",
  47  |   object: "chat.completion",
  48  |   created: 0,
  49  |   model: "llama3.2",
  50  |   choices: [
  51  |     {
  52  |       index: 0,
  53  |       finish_reason: "tool_calls",
  54  |       message: {
  55  |         role: "assistant",
  56  |         content: "",
  57  |         tool_calls: [
  58  |           { id: "call_1", index: 0, type: "function",
  59  |             function: { name: "submit", arguments: JSON.stringify(DRAFT) } },
  60  |         ],
  61  |       },
  62  |     },
  63  |   ],
  64  |   usage: { prompt_tokens: 1, completion_tokens: 1, total_tokens: 2 },
  65  | });
  66  | 
  67  | test("a doctor dictates by upload and only the accepted sections reach the note", async ({
  68  |   hospital,
  69  |   request,
  70  | }) => {
  71  |   test.setTimeout(120_000);
  72  |   const whisper = await fake(whisperReply);
  73  |   const model = await fake(modelReply);
  74  |   const restore: Array<() => Promise<unknown>> = [];
  75  |   try {
  76  |     // A hospital's AI is off until an admin switches it on (#6388); off, dictation
  77  |     // transcribes but drafts nothing. Switch it on as the AI settings card does.
  78  |     const ai = await api<{ assistant_enabled: boolean }>(hospital.admin, "GET", "/api/admin/ai-settings");
  79  |     await api(hospital.admin, "PUT", "/api/admin/ai-settings", { assistant_enabled: true });
  80  |     restore.push(() =>
  81  |       api(hospital.admin, "PUT", "/api/admin/ai-settings", { assistant_enabled: ai.assistant_enabled }),
  82  |     );
  83  |     // Dictation settings have their own endpoint (validated and audited); the
  84  |     // generic settings route refuses them. Put the hospital's back after.
  85  |     const before = await api<Record<string, unknown>>(hospital.admin, "GET", "/api/admin/dictation/settings");
  86  |     await api(hospital.admin, "PUT", "/api/admin/dictation/settings", {
  87  |       ...before,
  88  |       stt_url: whisper.url,
  89  |       llm_url: model.url,
  90  |     });
  91  |     restore.push(() => api(hospital.admin, "PUT", "/api/admin/dictation/settings", before));
  92  |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  93  |     const patient = await createPatientApi(hospital.admin);
  94  |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  95  |       departmentId: (await getOpdDept(doctorCtx)).id,
  96  |     });
  97  | 
  98  |     const page = await hospital.as("doctor");
  99  |     await page.goto(`/opd/encounters/${encounterId}`);
  100 |     await page.getByRole("tab", { name: "Consultation" }).click();
  101 |     const panel = page.getByLabel("Dictation");
  102 |     await expect(panel.getByRole("button", { name: "Dictate" })).toBeVisible();
  103 | 
  104 |     await panel.locator('input[type="file"]').setInputFiles({
  105 |       name: "consultation.webm",
  106 |       mimeType: "audio/webm",
  107 |       buffer: Buffer.from([0x1a, 0x45, 0xdf, 0xa3, 1, 2, 3, 4]),
  108 |     });
  109 | 
  110 |     // The draft sits beside what was said, labelled, and nothing is saved yet.
  111 |     await expect(panel.getByTestId("dictation-transcript")).toHaveText(TRANSCRIPT, {
  112 |       timeout: 20_000,
  113 |     });
  114 |     await expect(panel.getByLabel("AI-drafted from your dictation")).toBeVisible();
  115 |     // The fake model writes J20.9; codes come only from the terminology (MB-219).
  116 |     const drafted = panel.getByLabel("Assessment as drafted");
  117 |     await expect(drafted).toHaveValue(/^Acute bronchitis/);
  118 |     await expect(drafted).not.toHaveValue(/J20\.9/);
  119 |     await expect(panel.getByRole("button", { name: "Save to note" })).toBeDisabled();
  120 |     // The review screen meets WCAG 2.2 AA (labelled controls, contrast, names).
  121 |     await expectScreenAccessible(page, "opd-dictation-review");
  122 | 
  123 |     // The doctor corrects the assessment, keeps the plan, drops the rest.
  124 |     const assessment = panel.getByLabel("Assessment as drafted");
  125 |     await assessment.fill("Acute viral bronchitis");
  126 |     await panel.getByRole("button", { name: "Accept: Assessment" }).click();
  127 |     await panel.getByRole("button", { name: "Accept: Plan" }).click();
  128 |     await panel.getByRole("button", { name: "Reject: Subjective" }).click();
  129 |     await panel.getByRole("button", { name: "Reject: Objective" }).click();
  130 |     await panel.getByRole("button", { name: "Add to prescription pad: Cetirizine" }).click();
  131 |     await panel.getByRole("button", { name: "Save to note" }).click();
  132 |     await expect(page.getByText("Saved to your note")).toBeVisible({ timeout: 15_000 });
  133 | 
  134 |     // The note holds exactly what was accepted, marked AI-assisted.
> 135 |     await expect(page.getByRole("textbox", { name: "Assessment", exact: true })).toContainText(
      |                                                                                  ^ Error: expect(locator).toContainText(expected) failed
  136 |       "Acute viral bronchitis",
  137 |       { timeout: 15_000 },
  138 |     );
  139 |     await expect(page.getByRole("textbox", { name: "Plan", exact: true })).toContainText(
  140 |       "Steam inhalation, review in a week",
  141 |     );
  142 |     await expect(page.getByRole("textbox", { name: "Subjective", exact: true })).not.toContainText(
  143 |       "Cough for a week",
  144 |     );
  145 |     await expect(page.getByLabel("Plan includes accepted AI text")).toBeVisible();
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