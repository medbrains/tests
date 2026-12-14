# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/rx-refills.spec.ts >> a doctor authorises refills and the pharmacy holds them to the dates
- Location: e2e/journeys/rx-refills.spec.ts:18:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('1 medication', { exact: true })
Expected: visible
Timeout: 1000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('1 medication', { exact: true }) with timeout 1000ms
  - waiting for getByText('1 medication', { exact: true })


Call Log:
- Test timeout of 150000ms exceeded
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
            - paragraph [ref=f1e61]: E2E Doctor mxnj21a0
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
        - generic [ref=f1e118]:
          - button "Print visit documents" [ref=f1e119] [cursor=pointer]
          - button "Back to Queue" [ref=f1e125] [cursor=pointer]
      - generic [ref=f1e132]:
        - generic [ref=f1e133]:
          - generic [ref=f1e134]:
            - generic [aria-hidden] [ref=f1e135]: EP
            - generic [ref=f1e136]:
              - generic [ref=f1e137]: E2E1797269011158 Patient1797269011158
              - generic [ref=f1e138]: UHID-00009 · 41y · male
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
              - tab "Consultation" [ref=f1e258] [cursor=pointer]
              - tab "Vitals" [ref=f1e263] [cursor=pointer]
              - tab "Prescriptions" [selected] [ref=f1e269] [cursor=pointer]
              - tab "Diagnoses" [ref=f1e275] [cursor=pointer]
              - tab "Investigations" [ref=f1e280] [cursor=pointer]
              - tab "History" [ref=f1e285] [cursor=pointer]
              - tab "Physical Exam" [ref=f1e291] [cursor=pointer]
            - button "More (13)" [ref=f1e299] [cursor=pointer]
          - tabpanel "Prescriptions" [ref=f1e306]:
            - generic [ref=f1e307]:
              - radiogroup "Prescription view" [ref=f1e308]:
                - generic [ref=f1e310]:
                  - radio "This visit" [checked]
                  - generic [ref=f1e311] [cursor=pointer]: This visit
                - generic [ref=f1e312]:
                  - radio "Past"
                  - generic [ref=f1e313] [cursor=pointer]: Past
                - generic [ref=f1e314]:
                  - radio "Pharmacy"
                  - generic [ref=f1e315] [cursor=pointer]: Pharmacy
              - generic [ref=f1e316]:
                - generic [ref=f1e318]:
                  - generic [ref=f1e319]:
                    - generic [ref=f1e320]: Refills
                    - paragraph [ref=f1e321]: Issued without a new visit
                    - generic [ref=f1e322]:
                      - textbox "Refills" [ref=f1e323]: "0"
                      - generic [ref=f1e325]:
                        - button [aria-hidden] [ref=f1e326] [cursor=pointer]
                        - button [disabled] [aria-hidden] [ref=f1e329]
                  - generic [ref=f1e332]:
                    - generic [ref=f1e333]: Valid until
                    - paragraph [ref=f1e334]: Not dispensed after this day
                    - textbox "Valid until" [ref=f1e336]: 13 Jan 2027
                - generic [ref=f1e338]:
                  - generic [ref=f1e339]:
                    - radiogroup [ref=f1e340]:
                      - generic [ref=f1e342]:
                        - radio "Doctor full prescribing rights" [checked]
                        - generic [ref=f1e345] [cursor=pointer]:
                          - text: Doctor
                          - generic [ref=f1e346]: full prescribing rights
                      - generic [ref=f1e347]:
                        - radio "Nurse OTC / protocol · MD countersign"
                        - generic [ref=f1e350] [cursor=pointer]:
                          - text: Nurse
                          - generic [ref=f1e351]: OTC / protocol · MD countersign
                    - generic [ref=f1e352]:
                      - button [ref=f1e353] [cursor=pointer]:
                        - generic [ref=f1e359]:
                          - text: Safety
                          - generic [ref=f1e360]: clear
                      - button "Order sets" [ref=f1e362] [cursor=pointer]
                      - button "Print" [ref=f1e369] [cursor=pointer]
                      - button "Sign & save" [disabled] [ref=f1e372]
                  - paragraph [ref=f1e375]: No earlier OPD prescription for this patient.
                  - generic [ref=f1e376]:
                    - generic [ref=f1e377]:
                      - generic [ref=f1e378]: ℞
                      - generic [ref=f1e379]: Prescription
                      - generic [ref=f1e380]:
                        - generic [ref=f1e382]:
                          - generic [ref=f1e383]: +
                          - textbox "Search formulary" [active] [ref=f1e385]:
                            - /placeholder: Search a drug, press Enter to add — name, salt, or brand…
                            - text: Counter Cetirizine mxnjkcdg527
                        - listbox "Formulary matches" [ref=f1e386]:
                          - option "Counter Cetirizine mxnjkcdg527 Cetirizine · tablet Rx" [ref=f1e387] [cursor=pointer]:
                            - generic [ref=f1e388]:
                              - generic [ref=f1e389]: Counter Cetirizine mxnjkcdg527
                              - generic [ref=f1e390]: Cetirizine · tablet
                            - generic [ref=f1e391]: Rx
                          - 'option "Buy outside: “Counter Cetirizine mxnjkcdg527” Not stocked here. Prints as “Buy from outside the hospital”." [ref=f1e392] [cursor=pointer]':
                            - generic [ref=f1e393]:
                              - generic [ref=f1e394]: "Buy outside: “Counter Cetirizine mxnjkcdg527”"
                              - generic [ref=f1e395]: Not stocked here. Prints as “Buy from outside the hospital”.
                      - generic [ref=f1e396]: 0 medications
                    - generic [ref=f1e397]: No medications yet — search above to add the first.
                    - generic [ref=f1e399]:
                      - generic [ref=f1e401]: E2E Doctor mxnj21a0
                      - text: doctor
```

# Test source

```ts
  1  | /**
  2  |  * A doctor authorises refills on a regular medicine; the prescription carries
  3  |  * its expiry; the pharmacist sees both, and the refill panel says when the
  4  |  * next one is due rather than offering it early. Issuing a due refill into
  5  |  * the queue is covered by the server's `prescription_refills_test`, which can
  6  |  * move the clock.
  7  |  */
  8  | import { api, getAuthContextFromCookies, loginAsRoleApi, withStepUp } from "../helpers/api";
  9  | import { getE2EIdentity } from "../helpers/e2e-identities";
  10 | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  11 | import { receiveStock } from "./support/pos-counter";
  12 | import { expect, test } from "./support/world";
  13 | 
  14 | const DAY_MS = 86_400_000;
  15 | const isoDay = (offsetDays: number) =>
  16 |   new Date(Date.now() + offsetDays * DAY_MS).toISOString().slice(0, 10);
  17 | 
  18 | test("a doctor authorises refills and the pharmacy holds them to the dates", async ({
  19 |   hospital,
  20 |   request,
  21 | }) => {
  22 |   test.setTimeout(150_000);
  23 |   const admin = await getAuthContextFromCookies(request);
  24 |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  25 |   const patient = await createPatientApi(admin);
  26 |   const visit = await createEncounter(doctorCtx, patient.id);
  27 |   // Uncontrolled and on the shelf for three fills; a new hospital stocks nothing.
  28 |   const drug = await receiveStock(admin, { generic: "Cetirizine", schedule: "H", price: 15, quantity: 100 });
  29 | 
  30 |   // The doctor writes it with two refills a month apart.
  31 |   const doctor = await hospital.as("doctor");
  32 |   await doctor.goto(`/opd/encounters/${visit}`);
  33 |   await doctor.getByRole("tab", { name: "Prescriptions" }).click();
  34 |   await doctor.getByRole("textbox", { name: "Search formulary" }).fill(drug.name);
  35 |   // Enter adds the top match once the formulary search has answered.
  36 |   await expect(async () => {
  37 |     await doctor.getByRole("textbox", { name: "Search formulary" }).press("Enter");
  38 |     await expect(doctor.getByText("1 medication", { exact: true })).toBeVisible({ timeout: 1_000 });
> 39 |   }).toPass();
     |      ^ Error: expect(locator).toBeVisible() failed
  40 |   await doctor.getByRole("textbox", { name: "Refills" }).fill("2");
  41 |   await expect(doctor.getByText("2 refills, at least 30 days apart.")).toBeVisible();
  42 |   const saved = doctor.waitForResponse(
  43 |     (r) =>
  44 |       r.url().endsWith(`/api/opd/encounters/${visit}/prescriptions`) &&
  45 |       r.request().method() === "POST" &&
  46 |       r.status() !== 403,
  47 |   );
  48 |   await doctor.getByRole("button", { name: "Sign & save" }).click();
  49 |   const confirm = doctor.getByRole("dialog", { name: "Confirm it's you" });
  50 |   await confirm.getByLabel("Password").fill(getE2EIdentity("doctor").password);
  51 |   await confirm.getByRole("button", { name: "Confirm" }).click();
  52 |   const response = await saved;
  53 |   expect(response.status(), await response.text()).toBe(200);
  54 |   const rx = (await response.json()) as {
  55 |     prescription: { repeats_allowed: number; repeat_interval_days: number; valid_until: string };
  56 |   };
  57 |   expect(rx.prescription).toMatchObject({
  58 |     repeats_allowed: 2,
  59 |     repeat_interval_days: 30,
  60 |     // Long enough for both refills.
  61 |     valid_until: isoDay(60),
  62 |   });
  63 | 
  64 |   // The pharmacist approves the prescription itself.
  65 |   const pharmacist = await hospital.as("pharmacist");
  66 |   await pharmacist.goto("/pharmacy#rx-queue");
  67 |   await pharmacist.getByRole("textbox", { name: "Search prescriptions" }).fill(patient.first_name);
  68 |   const row = pharmacist.getByRole("row").filter({ hasText: patient.first_name });
  69 |   await row.getByRole("button", { name: "Approve prescription review" }).click();
  70 |   const dialog = pharmacist.getByRole("dialog", { name: "Approve and bill prescription" });
  71 |   const reviewed = pharmacist.waitForResponse((r) => /\/rx-queue\/[^/]+\/review$/.test(r.url()));
  72 |   await dialog.getByRole("button", { name: "Approve & Create Billing Indent" }).click();
  73 |   expect((await reviewed).status()).toBe(200);
  74 | 
  75 |   // On the order, the refills wait for their date.
  76 |   const orders = await api<{ orders: { id: string }[] }>(
  77 |     admin,
  78 |     "GET",
  79 |     `/api/pharmacy/orders?patient_id=${patient.id}`,
  80 |   );
  81 |   await pharmacist.goto(`/pharmacy/orders/${orders.orders[0]?.id}`);
  82 |   const refills = pharmacist.getByRole("region", { name: "Refills" });
  83 |   await expect(refills).toContainText("0 of 2 used");
  84 |   await expect(refills).toContainText("The next refill is due on");
  85 |   await expect(refills.getByRole("button", { name: "Issue refill" })).toBeDisabled();
  86 | });
  87 | 
```