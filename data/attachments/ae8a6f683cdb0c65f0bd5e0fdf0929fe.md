# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/referral-lifecycle.spec.ts >> a referral can be declined with a reason, and withdrawn only by its sender
- Location: e2e/journeys/referral-lifecycle.spec.ts:79:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tab', { name: 'Referral Tracking' })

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
          - generic [ref=f1e57]: T
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Thalu Raraya
            - paragraph [ref=f1e61]: doctor
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "OPD / Outpatient" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - generic [ref=f1e83]:
        - link [ref=f1e84] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f1e87]: OPD
          - generic [ref=f1e88]: OPD Queue
          - button "Add to favourites" [ref=f1e90]
        - link [ref=f1e94] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f1e97]: Tel
          - generic [ref=f1e98]: Telemedicine
          - button "Add to favourites" [ref=f1e100]
        - link [ref=f1e104] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f1e107]: Sig
          - generic [ref=f1e108]: Doctor Sign-offs
          - button "Add to favourites" [ref=f1e110]
        - link [ref=f1e114] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f1e117]: CC
          - generic [ref=f1e118]: Chronic Care
          - button "Add to favourites" [ref=f1e120]
        - link [ref=f1e124] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f1e127]: DS
          - generic [ref=f1e128]: Doctor Schedules
          - button "Add to favourites" [ref=f1e130]
    - generic [ref=f1e134]:
      - separator
      - button "Collapse" [ref=f1e136] [cursor=pointer]:
        - paragraph [ref=f1e141]: Collapse
      - paragraph [ref=f1e143]: v3.35.7 · d3864a7 · Dec 5, 2026
  - main [ref=f1e144]:
    - navigation "Breadcrumb" [ref=f1e146]:
      - list [ref=f1e147]:
        - listitem [ref=f1e148]:
          - generic [ref=f1e149]: OPD Queue
    - status "Loading page" [ref=f1e150]:
      - generic [aria-hidden] [ref=f1e155]: MedBrains
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e156]
```

# Test source

```ts
  8   | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  9   | import { getOpdDept } from "../helpers/seed-resolvers";
  10  | import { openVisitSection } from "../helpers/visit-sections";
  11  | import { expect, test } from "./support/world";
  12  | 
  13  | const REASON = "Exertional chest pain, ST depression on ECG";
  14  | const OPINION = "Stable angina: aspirin and statin, treadmill test next week";
  15  | 
  16  | test("a referral is accepted, answered, and the patient comes back", async ({
  17  |   hospital,
  18  |   request,
  19  | }) => {
  20  |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  21  |   const patient = await createPatientApi(hospital.admin);
  22  |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  23  |     departmentId: (await getOpdDept(doctorCtx)).id,
  24  |   });
  25  |   const drA = await hospital.doctor();
  26  |   const cardiology = await hospital.department("Cardiology");
  27  |   const drB = await hospital.colleague(cardiology);
  28  | 
  29  |   // Dr A refers from the visit.
  30  |   const a = await hospital.as("doctor");
  31  |   await a.goto(`/opd/encounters/${encounterId}`);
  32  |   await openVisitSection(a, "Referrals");
  33  |   await a.getByRole("button", { name: "New Referral" }).click();
  34  |   const form = a.getByRole("dialog", { name: "New Referral" });
  35  |   await form.getByRole("combobox", { name: "Refer to Department" }).click();
  36  |   await a.getByRole("option", { name: cardiology.name, exact: true }).click();
  37  |   await form.getByRole("textbox", { name: "Refer to doctor" }).click();
  38  |   await a.getByRole("option", { name: new RegExp(drB.fullName) }).click();
  39  |   await form.getByLabel("Reason for Referral").fill(REASON);
  40  |   await form.getByRole("button", { name: "Create Referral" }).click();
  41  |   await expect(form).toBeHidden();
  42  | 
  43  |   // Dr B accepts it from what is waiting for them.
  44  |   const b = drB.page;
  45  |   await b.goto("/opd#referrals");
  46  |   await b.getByRole("tab", { name: "Referral Tracking" }).click();
  47  |   const incoming = b.getByRole("row", { name: new RegExp(REASON) });
  48  |   await expect(incoming).toBeVisible({ timeout: 10_000 });
  49  |   await incoming.getByRole("button", { name: "Accept" }).click();
  50  |   await expect(incoming.getByRole("button", { name: "Give opinion" })).toBeVisible();
  51  | 
  52  |   // The patient is in Dr B's own queue, saying who asked and why.
  53  |   await b.getByRole("tab", { name: "Queue", exact: true }).click();
  54  |   await b.getByRole("switch", { name: "My Patients" }).check();
  55  |   const consult = b.getByRole("row", { name: new RegExp(patient.uhid) });
  56  |   await expect(consult).toContainText("Opinion requested", { timeout: 10_000 });
  57  |   await expect(consult).toContainText(`Dr. ${drA.fullName}`);
  58  | 
  59  |   // Dr B answers and sends the patient back.
  60  |   await b.getByRole("tab", { name: "Referral Tracking" }).click();
  61  |   await incoming.getByRole("button", { name: "Give opinion" }).click();
  62  |   const answer = b.getByRole("dialog", { name: "Give opinion" });
  63  |   await answer.getByLabel("Your opinion").fill(OPINION);
  64  |   await expect(answer.getByRole("checkbox", { name: /Send the patient back/ })).toBeChecked();
  65  |   await answer.getByRole("button", { name: "Send opinion" }).click();
  66  |   await expect(answer).toBeHidden();
  67  | 
  68  |   // Back with Dr A: in the queue, and the answer is on the visit.
  69  |   await a.goto("/opd");
  70  |   await a.getByRole("switch", { name: "My Patients" }).check();
  71  |   await expect(a.getByRole("row", { name: new RegExp(patient.uhid) }).filter({
  72  |     hasText: "Back with opinion",
  73  |   })).toBeVisible({ timeout: 10_000 });
  74  |   await a.goto(`/opd/encounters/${encounterId}`);
  75  |   await openVisitSection(a, "Referrals");
  76  |   await expect(a.getByText(OPINION)).toBeVisible();
  77  | });
  78  | 
  79  | test("a referral can be declined with a reason, and withdrawn only by its sender", async ({
  80  |   hospital,
  81  |   request,
  82  | }) => {
  83  |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  84  |   const patient = await createPatientApi(hospital.admin);
  85  |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  86  |     departmentId: (await getOpdDept(doctorCtx)).id,
  87  |   });
  88  |   const ortho = await hospital.department("Orthopaedics");
  89  |   const drB = await hospital.colleague(ortho);
  90  | 
  91  |   const a = await hospital.as("doctor");
  92  |   await a.goto(`/opd/encounters/${encounterId}`);
  93  |   await openVisitSection(a, "Referrals");
  94  |   await a.getByRole("button", { name: "New Referral" }).click();
  95  |   const form = a.getByRole("dialog", { name: "New Referral" });
  96  |   await form.getByRole("combobox", { name: "Refer to Department" }).click();
  97  |   await a.getByRole("option", { name: ortho.name, exact: true }).click();
  98  |   await form.getByLabel("Reason for Referral").fill("Knee pain on stairs");
  99  |   await form.getByRole("button", { name: "Create Referral" }).click();
  100 |   await expect(form).toBeHidden();
  101 |   // The sender sees Withdraw, not Accept.
  102 |   await expect(a.getByRole("button", { name: "Withdraw" })).toBeVisible();
  103 |   await expect(a.getByRole("button", { name: "Accept" })).toHaveCount(0);
  104 | 
  105 |   // Any orthopaedic doctor may answer a referral to the department.
  106 |   const b = drB.page;
  107 |   await b.goto("/opd");
> 108 |   await b.getByRole("tab", { name: "Referral Tracking" }).click();
      |                                                           ^ Error: locator.click: Target page, context or browser has been closed
  109 |   const incoming = b.getByRole("row", { name: /Knee pain on stairs/ });
  110 |   await incoming.getByRole("button", { name: "Decline" }).click();
  111 |   const decline = b.getByRole("dialog", { name: "Decline referral" });
  112 |   await expect(decline.getByRole("button", { name: "Decline" })).toBeDisabled();
  113 |   await decline.getByLabel("Why you are declining").fill("Mechanical pain; physiotherapy first");
  114 |   await decline.getByRole("button", { name: "Decline" }).click();
  115 |   await expect(decline).toBeHidden();
  116 | 
  117 |   await a.reload();
  118 |   await openVisitSection(a, "Referrals");
  119 |   await expect(a.getByText("Mechanical pain; physiotherapy first")).toBeVisible();
  120 |   await expect(a.getByRole("button", { name: "Withdraw" })).toHaveCount(0);
  121 | });
  122 | 
```