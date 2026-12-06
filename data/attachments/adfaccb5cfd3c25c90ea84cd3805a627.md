# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/er-case-sheet.spec.ts >> the emergency doctor signs their note on the ER visit's case sheet
- Location: e2e/journeys/er-case-sheet.spec.ts:10:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for locator('#er-case-sheet').getByRole('textbox', { name: 'Subjective', exact: true })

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
          - generic [ref=f1e57]: V
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Velvel Thaanni
            - paragraph [ref=f1e61]: doctor
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Emergency / Casualty" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - link [ref=f1e84] [cursor=pointer]:
        - /url: /emergency
        - generic [aria-hidden] [ref=f1e87]: ER
        - generic [ref=f1e88]: Emergency
        - button "Add to favourites" [ref=f1e90]
    - generic [ref=f1e94]:
      - separator
      - button "Collapse" [ref=f1e96] [cursor=pointer]:
        - paragraph [ref=f1e101]: Collapse
      - paragraph [ref=f1e103]: v3.35.8 · e05b055 · Dec 6, 2026
  - main [ref=f1e104]:
    - navigation "Breadcrumb" [ref=f1e106]:
      - list [ref=f1e107]:
        - listitem [ref=f1e108]:
          - link "Emergency" [ref=f1e109] [cursor=pointer]:
            - /url: /emergency
          - generic [aria-hidden] [ref=f1e110]: /
        - listitem [ref=f1e111]:
          - link "Visits" [ref=f1e112] [cursor=pointer]:
            - /url: /emergency/visits
          - generic [aria-hidden] [ref=f1e113]: /
        - listitem [ref=f1e114]:
          - generic [ref=f1e115]: Record
    - generic [ref=f1e117]:
      - generic [ref=f1e119]:
        - generic [ref=f1e120]:
          - generic [aria-hidden] [ref=f1e121]: ER
          - generic [ref=f1e122]:
            - heading "ER Visit ER-20261206101712" [level=1] [ref=f1e123]
            - paragraph [ref=f1e124]: Triage, resuscitation, MLC status, and IPD admission context.
        - generic [ref=f1e126]:
          - button "ER Queue" [ref=f1e127] [cursor=pointer]
          - button "New Visit" [ref=f1e134] [cursor=pointer]
      - generic [ref=f1e141]:
        - generic [ref=f1e142]:
          - generic [ref=f1e143]:
            - generic [ref=f1e144]:
              - generic [aria-hidden] [ref=f1e145]: EP
              - generic [ref=f1e146]:
                - generic [ref=f1e147]: E2E1796552232354 Patient1796552232354
                - generic [ref=f1e148]: UHID-00006 · 41y · male
            - generic [ref=f1e149]:
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e151]':
                - generic [ref=f1e157]: ₹800
                - generic [ref=f1e158]: Outstanding
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e160]': No vitals on record
          - generic [ref=f1e167]:
            - generic [ref=f1e168]:
              - button "Patient" [ref=f1e170] [cursor=pointer]
              - button "OPD" [ref=f1e178] [cursor=pointer]
              - button "IPD" [ref=f1e187] [cursor=pointer]
              - generic [ref=f1e195]:
                - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e196]': Waiting on event
                - button "Pharmacy" [disabled] [ref=f1e199]
            - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e207]': 3/4 ready
          - button "Actions" [ref=f1e210] [cursor=pointer]
          - generic [ref=f1e216]:
            - paragraph [ref=f1e217]: Visit ER-20261206101712
            - generic [ref=f1e218]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e219]': Registered
              - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e225]': Unassigned
        - button "Admit to IPD" [ref=f1e231] [cursor=pointer]
      - generic [ref=f1e239]:
        - generic [ref=f1e241]:
          - generic [ref=f1e243]:
            - paragraph [ref=f1e248]: Triage
            - generic [ref=f1e249]:
              - form "Triage assessment" [ref=f1e250]:
                - generic [ref=f1e251]:
                  - generic [ref=f1e252]:
                    - generic [ref=f1e253]:
                      - generic [ref=f1e254]: Triage level (ESI) *
                      - combobox "Triage level (ESI)" [ref=f1e256] [cursor=pointer]
                    - generic [ref=f1e257]:
                      - generic [ref=f1e258]: Chief complaint
                      - textbox "Chief complaint" [ref=f1e260]
                  - group "Blood pressure" [ref=f1e261]:
                    - paragraph [ref=f1e262]: Blood pressure
                    - generic [ref=f1e263]:
                      - generic [ref=f1e264]:
                        - generic [ref=f1e265]: Systolic (high)
                        - generic [ref=f1e266]:
                          - textbox "Systolic (high)" [ref=f1e267]
                          - paragraph [ref=f1e269]: mmHg
                      - generic [ref=f1e270]:
                        - generic [ref=f1e271]: Diastolic (low)
                        - generic [ref=f1e272]:
                          - textbox "Diastolic (low)" [ref=f1e273]
                          - paragraph [ref=f1e275]: mmHg
                  - generic [ref=f1e276]:
                    - generic [ref=f1e277]:
                      - generic [ref=f1e278]: Pulse (bpm)
                      - generic [ref=f1e279]:
                        - textbox "Pulse (bpm)" [ref=f1e280]
                        - generic [ref=f1e282]:
                          - button [aria-hidden] [ref=f1e283] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e286] [cursor=pointer]
                    - generic [ref=f1e289]:
                      - generic [ref=f1e290]: Resp. rate (/min)
                      - generic [ref=f1e291]:
                        - textbox "Resp. rate (/min)" [ref=f1e292]
                        - generic [ref=f1e294]:
                          - button [aria-hidden] [ref=f1e295] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e298] [cursor=pointer]
                    - generic [ref=f1e301]:
                      - generic [ref=f1e302]: SpO₂ %
                      - generic [ref=f1e303]:
                        - textbox "SpO₂ %" [ref=f1e304]
                        - generic [ref=f1e306]:
                          - button [aria-hidden] [ref=f1e307] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e310] [cursor=pointer]
                    - generic [ref=f1e313]:
                      - generic [ref=f1e314]: GCS (3–15)
                      - generic [ref=f1e315]:
                        - textbox "GCS (3–15)" [ref=f1e316]
                        - generic [ref=f1e318]:
                          - button [aria-hidden] [ref=f1e319] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e322] [cursor=pointer]
                    - generic [ref=f1e325]:
                      - generic [ref=f1e326]: Pain (0–10)
                      - generic [ref=f1e327]:
                        - textbox "Pain (0–10)" [ref=f1e328]
                        - generic [ref=f1e330]:
                          - button [aria-hidden] [ref=f1e331] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e334] [cursor=pointer]
                  - generic [ref=f1e337]:
                    - generic [ref=f1e338]: Notes
                    - textbox "Notes" [ref=f1e340]
                  - button "Record triage" [ref=f1e342] [cursor=pointer]
              - paragraph [ref=f1e345]: No triage assessment recorded yet.
            - paragraph [ref=f1e346]: Triage log
            - generic [ref=f1e347]:
              - generic [ref=f1e348]:
                - paragraph [ref=f1e349]: Triage Log
                - generic [ref=f1e350]: online
              - generic [ref=f1e354]:
                - generic [ref=f1e355]:
                  - combobox [ref=f1e358] [cursor=pointer]: ESI-3 Urgent
                  - textbox "Chief complaint" [ref=f1e361]
                - generic [ref=f1e362]:
                  - textbox "Observation / vitals snippet" [ref=f1e365]
                  - button "Record" [disabled] [ref=f1e366]
              - paragraph [ref=f1e369]: No triage entries for this visit.
          - generic [ref=f1e372]:
            - paragraph [ref=f1e377]: Resuscitation
            - generic [ref=f1e379]:
              - generic [ref=f1e380]:
                - generic [ref=f1e381]: Entry type
                - combobox "Entry type" [ref=f1e383] [cursor=pointer]: Medication
              - generic [ref=f1e384]:
                - generic [ref=f1e385]:
                  - generic [ref=f1e386]: Medication *
                  - textbox "Medication" [ref=f1e388]
                - generic [ref=f1e389]:
                  - generic [ref=f1e390]: Dose *
                  - textbox "Dose" [ref=f1e392]
                - generic [ref=f1e393]:
                  - generic [ref=f1e394]: Route *
                  - textbox "Route" [ref=f1e396]
              - generic [ref=f1e397]:
                - generic [ref=f1e398]: Clinical notes
                - textbox "Clinical notes" [ref=f1e400]
              - button "Save Entry" [ref=f1e402] [cursor=pointer]
            - heading "No data found" [level=4] [ref=f1e411]
          - generic [ref=f1e413]:
            - generic [ref=f1e414]:
              - paragraph [ref=f1e415]: Case sheet
              - generic [ref=f1e416]:
                - button "PDF" [ref=f1e417] [cursor=pointer]
                - button "FHIR" [ref=f1e427] [cursor=pointer]
                - button "New note" [active] [ref=f1e434] [cursor=pointer]
            - generic "Consultation by Velvel Thaanni" [ref=f1e442]:
              - generic [ref=f1e443]:
                - generic [ref=f1e444]:
                  - generic [ref=f1e445]:
                    - paragraph [ref=f1e446]: Consultation
                    - paragraph [ref=f1e447]: Velvel Thaanni · doctor · Reg E2E-COL-97010883 · Emergency Medicine · for care at Dec 6, 2026, 10:17 AM
                  - generic [ref=f1e448]: Draft — not signed
                - generic [ref=f1e452]:
                  - generic [ref=f1e453]:
                    - paragraph [ref=f1e454]: History
                    - paragraph [ref=f1e455]: Not recorded. Edit on the History tab.
                  - generic [ref=f1e456]:
                    - paragraph [ref=f1e457]: Review of systems
                    - paragraph [ref=f1e458]: Not recorded. Edit on the ROS tab.
                  - generic [ref=f1e459]:
                    - paragraph [ref=f1e460]: Examination
                    - paragraph [ref=f1e461]: Not recorded. Edit on the Physical Exam tab.
                  - generic [ref=f1e462]:
                    - tablist "Note sections" [ref=f1e463]:
                      - tab [selected] [ref=f1e464] [cursor=pointer]:
                        - generic [ref=f1e466]:
                          - paragraph [ref=f1e467]: Subjective
                          - paragraph [ref=f1e468]: Empty
                      - tab [ref=f1e469] [cursor=pointer]:
                        - generic [ref=f1e471]:
                          - paragraph [ref=f1e472]: Objective
                          - paragraph [ref=f1e473]: Empty
                      - tab [ref=f1e474] [cursor=pointer]:
                        - generic [ref=f1e476]:
                          - paragraph [ref=f1e477]: Assessment
                          - paragraph [ref=f1e478]: Empty
                      - tab [ref=f1e479] [cursor=pointer]:
                        - generic [ref=f1e481]:
                          - paragraph [ref=f1e482]: Plan
                          - paragraph [ref=f1e483]: Empty
                    - tabpanel "Subjective Empty" [ref=f1e484]:
                      - generic [ref=f1e485]:
                        - paragraph [ref=f1e487]: Subjective (history, complaints)
                        - generic [ref=f1e488]:
                          - generic [ref=f1e490]:
                            - button "Bold" [ref=f1e491] [cursor=pointer]
                            - button "Italic" [ref=f1e496] [cursor=pointer]
                            - button "Bullet list" [ref=f1e500] [cursor=pointer]
                            - button "Ordered list" [ref=f1e503] [cursor=pointer]
                          - textbox "Subjective (history, complaints)" [ref=f1e510]:
                            - paragraph [ref=f1e511]
                  - generic [ref=f1e512]:
                    - paragraph [ref=f1e514]: Draft, not signed · saves as you type
                    - generic [ref=f1e515]:
                      - paragraph [ref=f1e516]: Ctrl+Enter saves now
                      - button "Sign note" [ref=f1e517] [cursor=pointer]
                - button "Discard draft" [ref=f1e521] [cursor=pointer]
          - generic [ref=f1e526]:
            - paragraph [ref=f1e530]: Observation chart
            - generic [ref=f1e532]:
              - group "Blood pressure" [ref=f1e533]:
                - paragraph [ref=f1e534]: Blood pressure
                - generic [ref=f1e535]:
                  - generic [ref=f1e536]:
                    - generic [ref=f1e537]: Systolic (high)
                    - generic [ref=f1e538]:
                      - textbox "Systolic (high)" [ref=f1e539]
                      - paragraph [ref=f1e541]: mmHg
                  - generic [ref=f1e542]:
                    - generic [ref=f1e543]: Diastolic (low)
                    - generic [ref=f1e544]:
                      - textbox "Diastolic (low)" [ref=f1e545]
                      - paragraph [ref=f1e547]: mmHg
              - generic [ref=f1e548]:
                - generic [ref=f1e549]:
                  - generic [ref=f1e550]: Pulse
                  - generic [ref=f1e551]:
                    - textbox "Pulse" [ref=f1e552]
                    - generic [ref=f1e554]:
                      - button [aria-hidden] [ref=f1e555] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e558] [cursor=pointer]
                - generic [ref=f1e561]:
                  - generic [ref=f1e562]: RR
                  - generic [ref=f1e563]:
                    - textbox "RR" [ref=f1e564]
                    - generic [ref=f1e566]:
                      - button [aria-hidden] [ref=f1e567] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e570] [cursor=pointer]
                - generic [ref=f1e573]:
                  - generic [ref=f1e574]: SpO₂ %
                  - generic [ref=f1e575]:
                    - textbox "SpO₂ %" [ref=f1e576]
                    - generic [ref=f1e578]:
                      - button [aria-hidden] [ref=f1e579] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e582] [cursor=pointer]
                - generic [ref=f1e585]:
                  - generic [ref=f1e586]: Temp °C
                  - generic [ref=f1e587]:
                    - textbox "Temp °C" [ref=f1e588]
                    - generic [ref=f1e590]:
                      - button [aria-hidden] [ref=f1e591] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e594] [cursor=pointer]
                - generic [ref=f1e597]:
                  - generic [ref=f1e598]: GCS
                  - generic [ref=f1e599]:
                    - textbox "GCS" [ref=f1e600]
                    - generic [ref=f1e602]:
                      - button [aria-hidden] [ref=f1e603] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e606] [cursor=pointer]
                - generic [ref=f1e609]:
                  - generic [ref=f1e610]: Pain
                  - generic [ref=f1e611]:
                    - textbox "Pain" [ref=f1e612]
                    - generic [ref=f1e614]:
                      - button [aria-hidden] [ref=f1e615] [cursor=pointer]
                      - button [aria-hidden] [ref=f1e618] [cursor=pointer]
              - generic [ref=f1e621]:
                - generic [ref=f1e622]: Note
                - textbox "Note" [ref=f1e624]
              - button "Add observation" [ref=f1e626] [cursor=pointer]
            - alert [ref=f1e631]:
              - generic [ref=f1e632]: No observations charted yet. Record serial vitals here while the patient is under observation.
          - generic [ref=f1e641]:
            - paragraph [ref=f1e647]: Discharge summary
            - generic [ref=f1e649]:
              - generic [ref=f1e650]:
                - generic [ref=f1e651]:
                  - generic [ref=f1e652]: Diagnosis
                  - textbox "Diagnosis" [ref=f1e654]
                - generic [ref=f1e655]:
                  - generic [ref=f1e656]: Condition at discharge
                  - textbox "Condition at discharge" [ref=f1e658]
                - generic [ref=f1e659]:
                  - generic [ref=f1e660]: Clinical course
                  - textbox "Clinical course" [ref=f1e662]
                - generic [ref=f1e663]:
                  - generic [ref=f1e664]: Treatment given
                  - textbox "Treatment given" [ref=f1e666]
                - generic [ref=f1e667]:
                  - generic [ref=f1e668]: Medications to continue
                  - textbox "Medications to continue" [ref=f1e670]
                - generic [ref=f1e671]:
                  - generic [ref=f1e672]: Follow-up instructions
                  - textbox "Follow-up instructions" [ref=f1e674]
              - generic [ref=f1e675]:
                - generic [ref=f1e676]: Follow-up by
                - button "Follow-up by" [ref=f1e678] [cursor=pointer]
              - generic [ref=f1e679]:
                - generic [ref=f1e680]: Return-immediately warning signs
                - textbox "Return-immediately warning signs" [ref=f1e682]
              - button "Save draft" [ref=f1e684] [cursor=pointer]
        - generic [ref=f1e689]:
          - generic [ref=f1e690]:
            - paragraph [ref=f1e691]: ER workspace
            - paragraph [ref=f1e692]: ER-20261206101712
          - generic [ref=f1e693]:
            - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e694]': Registered
            - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e700]': Unassigned
          - separator [ref=f1e706]
          - generic [ref=f1e707]:
            - paragraph [ref=f1e708]: Navigate
            - link "Triage" [ref=f1e709] [cursor=pointer]:
              - /url: "#er-triage"
            - link "Resuscitation" [ref=f1e716] [cursor=pointer]:
              - /url: "#er-resuscitation"
            - link "Case sheet" [ref=f1e723] [cursor=pointer]:
              - /url: "#er-case-sheet"
            - button "ER queue" [ref=f1e729] [cursor=pointer]
          - separator [ref=f1e737]
          - generic [ref=f1e738]:
            - generic [ref=f1e739]:
              - paragraph [ref=f1e740]: Arrival
              - paragraph [ref=f1e741]: 12/6/2026, 10:17:12 AM
            - generic [ref=f1e742]:
              - paragraph [ref=f1e743]: Mode
              - paragraph [ref=f1e744]: walk_in
            - generic [ref=f1e745]:
              - paragraph [ref=f1e746]: Bay
              - paragraph [ref=f1e747]: "---"
            - generic [ref=f1e748]:
              - paragraph [ref=f1e749]: Chief complaint
              - paragraph [ref=f1e750]: Chest pain for one hour
            - generic [ref=f1e751]:
              - paragraph [ref=f1e752]: Disposition
              - paragraph [ref=f1e753]: "---"
            - generic [ref=f1e754]:
              - paragraph [ref=f1e755]: Door to doctor
              - paragraph [ref=f1e756]: Pending
            - generic [ref=f1e757]:
              - paragraph [ref=f1e758]: Door to disposition
              - paragraph [ref=f1e759]: Pending
            - generic [ref=f1e760]:
              - paragraph [ref=f1e761]: Admission
              - paragraph [ref=f1e762]: "---"
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e763]
```

# Test source

```ts
  1  | /**
  2  |  * An ER visit has the same case sheet: the emergency doctor writes and signs
  3  |  * their note on the visit; an admission's discharge note is not offered here
  4  |  * (RFCs/RFC-MODULE-clinical-notes.md, phase 2b).
  5  |  */
  6  | import { api } from "../helpers/api";
  7  | import { createEmergencyVisit, createPatientApi } from "../helpers/journey-steps";
  8  | import { confirmItsYou, expect, test } from "./support/world";
  9  | 
  10 | test("the emergency doctor signs their note on the ER visit's case sheet", async ({
  11 |   hospital,
  12 | }) => {
  13 |   const patient = await createPatientApi(hospital.admin);
  14 |   // The desk registers the visit; the ER doctor belongs to Emergency Medicine.
  15 |   const visit = await createEmergencyVisit(hospital.admin, patient.id, {
  16 |     chiefComplaint: "Chest pain for one hour",
  17 |   });
  18 |   const departments = await api<Array<{ id: string; code: string; name: string }>>(
  19 |     hospital.admin,
  20 |     "GET",
  21 |     "/api/setup/departments",
  22 |   );
  23 |   const emergency = departments.find((d) => d.code === "EMERGENCY");
  24 |   if (!emergency) throw new Error("the hospital has no Emergency Medicine department");
  25 |   const drA = await hospital.colleague({ id: emergency.id, name: emergency.name });
  26 |   const page = drA.page;
  27 |   await page.goto(`/emergency/visits/${visit.id}`);
  28 |   await page.getByRole("link", { name: "Case sheet", exact: true }).click();
  29 |   const sheet = page.locator("#er-case-sheet");
  30 |   await sheet.getByRole("button", { name: "New note" }).click();
  31 |   const offered = await page.getByRole("menuitem").allInnerTexts();
  32 |   expect(offered).toContain("Consultation");
  33 |   expect(offered, "a discharge note belongs to an admission").not.toContain("Discharge note");
  34 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
> 35 |   await sheet.getByRole("textbox", { name: "Subjective", exact: true }).click();
     |                                                                         ^ Error: locator.click: Target page, context or browser has been closed
  36 |   await page.keyboard.type("Central chest pain, radiating to left arm, sweating");
  37 |   await sheet.getByRole("button", { name: "Sign", exact: true }).click();
  38 |   await confirmItsYou(page, drA.password);
  39 |   await expect(sheet.getByLabel(`Consultation by ${drA.fullName}`)).toContainText(
  40 |     /Signed \w+ \d/,
  41 |     { timeout: 15_000 },
  42 |   );
  43 | });
  44 | 
```