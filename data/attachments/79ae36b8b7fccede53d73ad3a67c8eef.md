# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/rx-repeat-last.spec.ts >> a doctor repeats the last visit's prescription
- Location: e2e/journeys/rx-repeat-last.spec.ts:19:1

# Error details

```
Test timeout of 120000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('button', { name: 'Repeat last prescription' })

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
            - paragraph [ref=f1e60]: E2E Doctor mx8f1vzs
            - paragraph [ref=f1e61]: doctor
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - link "All apps" [ref=f1e67] [cursor=pointer]:
          - /url: /home
        - separator
      - generic [ref=f1e73]:
        - link "OPD Queue" [ref=f1e74] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f1e76]: OPD
        - link "Telemedicine" [ref=f1e77] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f1e79]: Tel
        - link "Doctor Sign-offs" [ref=f1e80] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f1e82]: Sig
        - link "Chronic Care" [ref=f1e83] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f1e85]: CC
        - link "Doctor Schedules" [ref=f1e86] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f1e88]: DS
    - generic [ref=f1e89]:
      - separator
      - button "Expand" [ref=f1e91] [cursor=pointer]
      - paragraph [ref=f1e97]: v3.35.7
  - main [ref=f1e98]:
    - navigation "Breadcrumb" [ref=f1e100]:
      - list [ref=f1e101]:
        - listitem [ref=f1e102]:
          - link "OPD Queue" [ref=f1e103] [cursor=pointer]:
            - /url: /opd
          - generic [aria-hidden] [ref=f1e104]: /
        - listitem [ref=f1e105]:
          - link "Encounters" [ref=f1e106] [cursor=pointer]:
            - /url: /opd/encounters
          - generic [aria-hidden] [ref=f1e107]: /
        - listitem [ref=f1e108]:
          - generic [ref=f1e109]: OPD Visit
    - generic [ref=f1e111]:
      - generic [ref=f1e112]:
        - generic [ref=f1e113]:
          - paragraph [ref=f1e114]: OPD Visit
          - generic [ref=f1e115]: open
        - generic [ref=f1e117]:
          - button "Print visit documents" [ref=f1e118] [cursor=pointer]
          - button "Back to Queue" [ref=f1e124] [cursor=pointer]
      - generic [ref=f1e131]:
        - generic [ref=f1e132]:
          - generic [ref=f1e133]:
            - generic [aria-hidden] [ref=f1e134]: EP
            - generic [ref=f1e135]:
              - generic [ref=f1e136]: E2E1796355664242 Patient1796355664242
              - generic [ref=f1e137]: UHID-00007 · 41y · male
          - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e140]': No vitals on record
        - region "Visit summary" [ref=f1e147]:
          - generic [ref=f1e148]:
            - paragraph [ref=f1e152]: Allergies
            - paragraph [ref=f1e153]: None recorded
          - generic [ref=f1e154]:
            - paragraph [ref=f1e159]: Vitals
            - paragraph [ref=f1e160]: No vitals yet
          - generic [ref=f1e161]:
            - paragraph [ref=f1e167]: Diagnoses
            - paragraph [ref=f1e168]: None
          - generic [ref=f1e169]:
            - paragraph [ref=f1e174]: Current medicines
            - paragraph [ref=f1e175]: Aceclofenac 100mg + Paracetamol 325mg 1 tab OD
        - generic [ref=f1e177]:
          - generic [ref=f1e178]:
            - button "Patient" [ref=f1e180] [cursor=pointer]
            - button "OPD" [ref=f1e188] [cursor=pointer]
            - button "IPD" [ref=f1e197] [cursor=pointer]
            - generic [ref=f1e205]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e206]': Waiting on event
              - button "Pharmacy" [disabled] [ref=f1e209]
          - generic [ref=f1e216]:
            - button "Order Basket" [ref=f1e217] [cursor=pointer]
            - button "Lab" [ref=f1e226] [cursor=pointer]
            - button "Imaging" [ref=f1e232] [cursor=pointer]
            - button "Actions" [ref=f1e239] [cursor=pointer]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e250]': 3/4 ready
        - generic [ref=f1e253]:
          - generic [ref=f1e255]:
            - generic [ref=f1e256]:
              - paragraph [ref=f1e257]: Workup
              - tablist [ref=f1e258]:
                - tab "Vitals" [ref=f1e259] [cursor=pointer]
                - tab "Consultation" [ref=f1e265] [cursor=pointer]
                - tab "History" [ref=f1e270] [cursor=pointer]
                - tab "ROS" [ref=f1e276] [cursor=pointer]
                - tab "Physical Exam" [ref=f1e282] [cursor=pointer]
            - generic [ref=f1e289]:
              - paragraph [ref=f1e290]: Assessment & orders
              - tablist [ref=f1e291]:
                - tab "Diagnoses" [ref=f1e292] [cursor=pointer]
                - tab "Investigations" [ref=f1e297] [cursor=pointer]
                - tab "Procedures" [ref=f1e302] [cursor=pointer]
                - tab "Prescriptions" [active] [selected] [ref=f1e307] [cursor=pointer]
                - tab "Referrals" [ref=f1e313] [cursor=pointer]
                - tab "Specialty" [ref=f1e319] [cursor=pointer]
            - generic [ref=f1e326]:
              - paragraph [ref=f1e327]: Close the visit
              - tablist [ref=f1e328]:
                - tab "Follow-up" [ref=f1e329] [cursor=pointer]
                - tab "Certificates" [ref=f1e334] [cursor=pointer]
            - button "More (7)" [ref=f1e342] [cursor=pointer]
          - tabpanel "Prescriptions" [ref=f1e349]:
            - generic [ref=f1e350]:
              - radiogroup "Prescription view" [ref=f1e351]:
                - generic [ref=f1e353]:
                  - radio "This visit" [checked]
                  - generic [ref=f1e354] [cursor=pointer]: This visit
                - generic [ref=f1e355]:
                  - radio "Past"
                  - generic [ref=f1e356] [cursor=pointer]: Past
                - generic [ref=f1e357]:
                  - radio "Pharmacy"
                  - generic [ref=f1e358] [cursor=pointer]: Pharmacy
              - generic [ref=f1e359]:
                - generic [ref=f1e361]:
                  - generic [ref=f1e362]:
                    - generic [ref=f1e363]: Refills
                    - paragraph [ref=f1e364]: Issued without a new visit
                    - generic [ref=f1e365]:
                      - textbox "Refills" [ref=f1e366]: "0"
                      - generic [ref=f1e368]:
                        - button [aria-hidden] [ref=f1e369] [cursor=pointer]
                        - button [disabled] [aria-hidden] [ref=f1e372]
                  - generic [ref=f1e375]:
                    - generic [ref=f1e376]: Valid until
                    - paragraph [ref=f1e377]: Not dispensed after this day
                    - textbox "Valid until" [ref=f1e379]: 03 Jan 2027
                - generic [ref=f1e381]:
                  - generic [ref=f1e382]:
                    - radiogroup [ref=f1e383]:
                      - generic [ref=f1e385]:
                        - radio "Doctor full prescribing rights" [checked]
                        - generic [ref=f1e388] [cursor=pointer]:
                          - text: Doctor
                          - generic [ref=f1e389]: full prescribing rights
                      - generic [ref=f1e390]:
                        - radio "Nurse OTC / protocol · MD countersign"
                        - generic [ref=f1e393] [cursor=pointer]:
                          - text: Nurse
                          - generic [ref=f1e394]: OTC / protocol · MD countersign
                    - generic [ref=f1e395]:
                      - button [ref=f1e396] [cursor=pointer]:
                        - generic [ref=f1e402]:
                          - text: Safety
                          - generic [ref=f1e403]: clear
                      - button "Order sets" [ref=f1e405] [cursor=pointer]
                      - button "Print" [ref=f1e412] [cursor=pointer]
                      - button "Sign & save" [disabled] [ref=f1e415]
                  - generic [ref=f1e419]:
                    - generic [ref=f1e420]:
                      - paragraph [ref=f1e421]: Last Rx · Dr. E2E Doctor mx8f1vzs · Dec 4, 2026
                      - generic [ref=f1e422]:
                        - button "Repeat all" [ref=f1e423] [cursor=pointer]
                        - button "Pick" [ref=f1e430] [cursor=pointer]
                    - paragraph [ref=f1e433]: Aceclofenac 100mg + Paracetamol 325mg 1 tab · OD · 30 days
                  - generic [ref=f1e434]:
                    - generic [ref=f1e435]:
                      - generic [ref=f1e436]: ℞
                      - generic [ref=f1e437]: Prescription
                      - generic [ref=f1e440]:
                        - generic [ref=f1e441]: +
                        - textbox "Search formulary" [ref=f1e443]:
                          - /placeholder: Search a drug, press Enter to add — name, salt, or brand…
                      - generic [ref=f1e444]: 0 medications
                    - generic [ref=f1e445]: No medications yet — search above to add the first.
                    - generic [ref=f1e447]:
                      - generic [ref=f1e449]: E2E Doctor mx8f1vzs
                      - text: doctor
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e450]
```

# Test source

```ts
  1  | /**
  2  |  * A patient on regular medicine comes back. The doctor repeats the last
  3  |  * visit's prescription in one action instead of typing it again — and a drug
  4  |  * the doctor took off that prescription is not quietly restarted.
  5  |  */
  6  | import { api, loginAsRoleApi, withStepUp } from "../helpers/api";
  7  | import { getE2EIdentity } from "../helpers/e2e-identities";
  8  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  9  | import { expect, test } from "./support/world";
  10 | 
  11 | interface CatalogRow {
  12 |   id: string;
  13 |   name: string;
  14 |   is_active: boolean;
  15 |   is_controlled: boolean;
  16 |   drug_schedule: string | null;
  17 | }
  18 | 
  19 | test("a doctor repeats the last visit's prescription", async ({ hospital, request }) => {
  20 |   test.setTimeout(120_000);
  21 |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  22 |   const patient = await createPatientApi(hospital.admin);
  23 |   const catalog = await api<CatalogRow[]>(hospital.admin, "GET", "/api/pharmacy/catalog");
  24 |   const [kept, stopped] = catalog.filter(
  25 |     (c) => c.is_active && !c.is_controlled && !["X", "H1", "NDPS"].includes(c.drug_schedule ?? ""),
  26 |   );
  27 |   if (!kept || !stopped) throw new Error("two uncontrolled formulary drugs");
  28 | 
  29 |   // Last visit: two drugs, then the doctor edits one of them off.
  30 |   const lastVisit = await createEncounter(doctorCtx, patient.id);
  31 |   const line = (c: CatalogRow) => ({
  32 |     drug_name: c.name,
  33 |     catalog_item_id: c.id,
  34 |     dosage: "1 tab",
  35 |     frequency: "OD",
  36 |     duration: "30 days",
  37 |     route: "oral",
  38 |   });
  39 |   const rx = await api<{ prescription: { id: string } }>(
  40 |     doctorCtx,
  41 |     "POST",
  42 |     `/api/opd/encounters/${lastVisit}/prescriptions`,
  43 |     { items: [line(kept), line(stopped)] },
  44 |   );
  45 |   await api(doctorCtx, "PUT", `/api/opd/prescriptions/${rx.prescription.id}`, {
  46 |     items: [line(kept)],
  47 |   });
  48 |   const today = await createEncounter(doctorCtx, patient.id);
  49 | 
  50 |   const page = await hospital.as("doctor");
  51 |   await page.goto(`/opd/encounters/${today}`);
  52 |   await page.getByRole("tab", { name: "Prescriptions" }).click();
> 53 |   await page.getByRole("button", { name: "Repeat last prescription" }).click();
     |                                                                        ^ Error: locator.click: Target page, context or browser has been closed
  54 | 
  55 |   // The save that lands after the doctor confirms (the first asks for it).
  56 |   const saved = page.waitForResponse(
  57 |     (r) =>
  58 |       r.url().endsWith(`/api/opd/encounters/${today}/prescriptions`) &&
  59 |       r.request().method() === "POST" &&
  60 |       r.status() !== 403,
  61 |   );
  62 |   // Prescribing asks the doctor to confirm it's them.
  63 |   await page.getByRole("button", { name: "Sign & save" }).click();
  64 |   const confirm = page.getByRole("dialog", { name: "Confirm it's you" });
  65 |   await confirm.getByLabel("Password").fill(getE2EIdentity("doctor").password);
  66 |   await confirm.getByRole("button", { name: "Confirm" }).click();
  67 |   const response = await saved;
  68 |   expect(response.status(), await response.text()).toBe(200);
  69 |   const body = (await response.json()) as {
  70 |     items: { catalog_item_id: string; duration: string; frequency: string }[];
  71 |   };
  72 |   expect(body.items.map((i) => i.catalog_item_id)).toEqual([kept.id]);
  73 |   expect(body.items[0]?.duration, "repeated as written, not re-defaulted").toContain("30");
  74 |   expect(body.items[0]?.frequency).toBe("OD");
  75 | });
  76 | 
```