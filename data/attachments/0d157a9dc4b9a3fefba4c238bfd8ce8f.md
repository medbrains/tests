# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/referral-lifecycle.spec.ts >> a referral is accepted, answered, and the patient comes back
- Location: e2e/journeys/referral-lifecycle.spec.ts:16:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('button', { name: 'New Referral' })

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=e10]:
        - separator [ref=e11]
        - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
          - generic [ref=e13]:
            - paragraph [ref=e18]: Search...
            - generic [ref=e19]: ⌘K
        - button "Help" [ref=e20] [cursor=pointer]
        - button "Notes" [ref=e25] [cursor=pointer]
        - button "Notifications" [ref=e31] [cursor=pointer]
        - generic [ref=e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=e47] [cursor=pointer]
        - separator [ref=e55]
        - generic [ref=e56] [cursor=pointer]:
          - generic [ref=e57]: E
          - generic [ref=e59]:
            - paragraph [ref=e60]: E2E Super Admin mxd6h46b
            - paragraph [ref=e61]: super admin
  - main [ref=e62]:
    - generic [ref=e64]:
      - region "Waiting for you" [ref=e65]:
        - generic [ref=e66]:
          - heading "Waiting for you" [level=1] [ref=e67]
          - paragraph [ref=e68]: Across your apps · updated a moment ago
        - paragraph [ref=e69]: Nothing waiting for you.
      - region "Favourites" [ref=e70]:
        - generic [ref=e71]:
          - heading "Favourites" [level=2] [ref=e72]
          - paragraph [ref=e73]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e74]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e75]:
        - heading "Your apps" [level=2] [ref=e77]
        - generic [ref=e78]:
          - link [ref=e80] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e87]: Patient Registration
          - link [ref=e89] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e95]: Billing & Finance
          - link [ref=e97] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e103]: OPD / Outpatient
          - link [ref=e105] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e111]: IPD / Inpatient
          - link [ref=e113] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e117]: Laboratory (LIS)
          - link [ref=e119] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e124]: Pharmacy
          - link [ref=e126] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e133]: Operation Theatre
          - link [ref=e135] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e141]: Emergency / Casualty
          - link [ref=e143] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e149]: Nursing Station
          - link [ref=e151] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e156]: Human Resources
          - link [ref=e158] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e164]: Inventory & Stores
          - link [ref=e166] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e174]: Reports & Analytics
          - link [ref=e176] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e184]: Maternity
          - link [ref=e186] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e191]: Ophthalmology
          - link [ref=e193] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e198]: Dental
          - link [ref=e200] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e205]: Cath Lab
          - link [ref=e207] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e214]: Endoscopy
          - link [ref=e216] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e225]: Psychiatry
          - link [ref=e227] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e234]: Palliative Care
          - link [ref=e236] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e243]: Physical Medicine & Rehabilitation
          - link [ref=e245] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e251]: Other Specialties
          - link [ref=e253] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e258]: Admin
        - paragraph [ref=e259]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
  - button "Open MedBrains assistant (drag to reposition)" [ref=e260]
```

# Test source

```ts
  1   | /**
  2   |  * Dr A asks a named cardiologist for an opinion. The cardiologist accepts it
  3   |  * from "Referrals for me", finds the patient in their own queue, gives the
  4   |  * opinion, and the patient is back in Dr A's queue with the answer on the
  5   |  * visit (RFC-MODULE-opd-referral-journey, slice 1).
  6   |  */
  7   | import { loginAsRoleApi } from "../helpers/api";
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
> 33  |   await a.getByRole("button", { name: "New Referral" }).click();
      |                                                         ^ Error: locator.click: Target page, context or browser has been closed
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
  108 |   await b.getByRole("tab", { name: "Referral Tracking" }).click();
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