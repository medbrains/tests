# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/print-consent-forms.spec.ts >> consent forms print from the admission >> the patient chart offers its patient-scoped consents
- Location: e2e/crud/print-consent-forms.spec.ts:24:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('tab', { name: 'Documents' })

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
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin mxx1gf1h
            - paragraph [ref=e62]: super admin
  - navigation [ref=e63]:
    - generic [ref=e66]:
      - generic [ref=e67]:
        - heading "Patient Registration" [level=2] [ref=e75]
        - link "All apps" [ref=e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=e84]
      - generic [ref=e85]:
        - link [ref=e86] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=e89]: Pt
          - generic [ref=e90]: Patients
          - button "Add to favourites" [ref=e92]
        - link [ref=e96] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=e99]: TB
          - generic [ref=e100]: Token Board
          - button "Add to favourites" [ref=e102]
        - link [ref=e106] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=e109]: TC
          - generic [ref=e110]: Token Console
          - button "Add to favourites" [ref=e112]
        - link [ref=e116] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=e119]: Imm
          - generic [ref=e120]: Immunisation clinic
          - button "Add to favourites" [ref=e122]
        - link [ref=e126] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=e129]: FO
          - generic [ref=e130]: Front Office
          - button "Add to favourites" [ref=e132]
        - link [ref=e136] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=e139]: Cns
          - generic [ref=e140]: Consent Management
          - button "Add to favourites" [ref=e142]
        - link [ref=e146] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=e152]: Queues
          - button "Add to favourites" [ref=e154]
        - link [ref=e158] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=e164]: Import history
          - button "Add to favourites" [ref=e166]
    - generic [ref=e170]:
      - separator
      - button "Collapse" [ref=e172] [cursor=pointer]:
        - paragraph [ref=e177]: Collapse
      - paragraph [ref=e179]: v3.36.1 · 781d226 · Dec 21, 2026
  - main [ref=e180]:
    - navigation "Breadcrumb" [ref=e182]:
      - list [ref=e183]:
        - listitem [ref=e184]:
          - link "Patients" [ref=e185] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=e186]: /
        - listitem [ref=e187]:
          - generic [ref=e188]: E2E1797843310709 Patient1797843310709 · UHID-00003
    - generic [ref=e190]:
      - generic [aria-hidden]:
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
        - generic: E2E Super Admin mxx1gf1h · 12/21/26, 8:55 AM
      - generic [ref=e192]:
        - generic [ref=e194]:
          - generic [ref=e195]:
            - generic [aria-hidden] [ref=e196]: Pt
            - heading "E2E1797843310709 Patient1797843310709" [level=1] [ref=e198]
          - generic [ref=e200]:
            - button "Print" [ref=e201] [cursor=pointer]
            - button "Patient Ledger" [ref=e209] [cursor=pointer]
            - button "Patient Directory" [ref=e215] [cursor=pointer]
        - region "Safety alerts" [ref=e218]:
          - generic [ref=e219]: Allergy status not asked
        - generic [ref=e226]:
          - generic [ref=e228]:
            - generic [ref=e230]:
              - generic [ref=e231]:
                - button "Patient" [ref=e233] [cursor=pointer]
                - button "OPD" [ref=e241] [cursor=pointer]
                - button "IPD" [ref=e250] [cursor=pointer]
                - button "ER" [ref=e259] [cursor=pointer]
                - button "Camp" [ref=e267] [cursor=pointer]
                - generic [ref=e274]:
                  - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=e275]': Context needed
                  - button "Lab" [disabled] [ref=e278]
                - generic [ref=e284]:
                  - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=e285]': Context needed
                  - button "Radiology" [disabled] [ref=e288]
                - generic [ref=e296]:
                  - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=e297]': Waiting on event
                  - button "Pharmacy" [disabled] [ref=e300]
                - button "Billing" [ref=e308] [cursor=pointer]
              - generic [ref=e315]:
                - button "Actions" [ref=e316] [cursor=pointer]
                - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=e322]': 6/9 ready
            - generic [ref=e326]:
              - generic [ref=e327]:
                - generic [ref=e328]: General
                - generic [ref=e330]: Self Pay
              - generic [ref=e332]:
                - generic [ref=e333]: UHID UHID-00003
                - generic [ref=e335]: Male
                - generic [ref=e337]: 41y
                - generic [ref=e339]: "9843310709"
            - generic [ref=e341]:
              - tablist [ref=e342]:
                - tab "Overview" [selected] [ref=e343] [cursor=pointer]
                - tab "Allergies" [ref=e349] [cursor=pointer]
                - tab "Immunisations" [ref=e354] [cursor=pointer]
                - tab "Timeline" [ref=e365] [cursor=pointer]
                - tab "Visits" [ref=e374] [cursor=pointer]
              - button "More (12)" [ref=e382] [cursor=pointer]
          - tabpanel "Overview" [ref=e392]:
            - generic [ref=e393]:
              - generic [ref=e394]:
                - generic [ref=e395]:
                  - generic [ref=e396]:
                    - heading "Recent Visits & Active Care" [level=5] [ref=e401]
                    - generic [ref=e402]: 0 encounters
                  - paragraph [ref=e404]: No visits recorded yet.
                - generic [ref=e405]:
                  - heading "Latest Vitals" [level=5] [ref=e411]
                  - paragraph [ref=e412]: No vitals recorded yet.
              - generic [ref=e413]:
                - generic [ref=e414]:
                  - heading "Demographics" [level=5] [ref=e415]
                  - generic [ref=e416]:
                    - generic [ref=e417]:
                      - paragraph [ref=e418]: UHID
                      - paragraph [ref=e419]: UHID-00003
                    - generic [ref=e420]:
                      - paragraph [ref=e421]: Name
                      - paragraph [ref=e422]: E2E1797843310709 Patient1797843310709
                    - generic [ref=e423]:
                      - paragraph [ref=e424]: Gender
                      - paragraph [ref=e425]: Male
                    - generic [ref=e426]:
                      - paragraph [ref=e427]: Date of Birth
                      - paragraph [ref=e428]: 15 Jun 1985 (41y)
                    - generic [ref=e429]:
                      - paragraph [ref=e430]: Blood Group
                      - paragraph [ref=e431]: —
                    - generic [ref=e432]:
                      - paragraph [ref=e433]: Marital Status
                      - paragraph [ref=e434]: "-"
                    - generic [ref=e435]:
                      - paragraph [ref=e436]: Phone
                      - paragraph [ref=e437]: "9843310709"
                    - generic [ref=e438]:
                      - paragraph [ref=e439]: Email
                      - paragraph [ref=e440]: —
                    - generic [ref=e441]:
                      - paragraph [ref=e442]: Category
                      - paragraph [ref=e443]: General
                    - generic [ref=e444]:
                      - paragraph [ref=e445]: Financial Class
                      - paragraph [ref=e446]: Self Pay
                - generic [ref=e447]:
                  - generic [ref=e448]:
                    - heading "Visit Summary" [level=5] [ref=e449]
                    - generic [ref=e450]:
                      - generic [ref=e451]:
                        - paragraph [ref=e452]: Total Visits
                        - paragraph [ref=e453]: "0"
                      - generic [ref=e454]:
                        - paragraph [ref=e455]: Last Visit
                        - paragraph [ref=e456]: "-"
                      - generic [ref=e457]:
                        - paragraph [ref=e458]: Registration
                        - paragraph [ref=e459]: new
                      - generic [ref=e460]:
                        - paragraph [ref=e461]: Registered
                        - paragraph [ref=e462]: 21 Dec 2026
                  - generic [ref=e463]:
                    - heading "Messaging consent" [level=5] [ref=e464]
                    - generic [ref=e465]:
                      - generic [ref=e466]:
                        - generic [ref=e467]:
                          - paragraph [ref=e468]: Hospital updates on WhatsApp
                          - paragraph [ref=e469]: Never asked
                        - generic [ref=e471]:
                          - switch "Hospital updates on WhatsApp" [ref=e472]
                          - generic [aria-hidden] [ref=e473] [cursor=pointer]
                      - generic [ref=e476]:
                        - generic [ref=e477]:
                          - paragraph [ref=e478]: Hospital updates by email
                          - paragraph [ref=e479]: No email address on file
                        - switch "Hospital updates by email" [disabled] [ref=e482]
                      - generic [ref=e486]:
                        - generic [ref=e487]:
                          - paragraph [ref=e488]: Optional texts, such as “your token is called”
                          - paragraph [ref=e489]: Allowed — never withdrawn
                        - generic [ref=e491]:
                          - switch "Optional texts, such as “your token is called”" [checked] [ref=e492]
                          - generic [aria-hidden] [ref=e493] [cursor=pointer]
                      - paragraph [ref=e496]: Texts about registration and the visit itself need no agreement.
                  - generic [ref=e497]:
                    - generic [ref=e498]:
                      - heading "Privacy consent (DPDP)" [level=5] [ref=e499]
                      - button "Record notice" [ref=e500] [cursor=pointer]
                    - paragraph [ref=e503]: The privacy notice has not been recorded for this patient.
                  - generic [ref=e504]:
                    - generic [ref=e505]:
                      - heading "Privacy requests (DPDP)" [level=5] [ref=e506]
                      - generic [ref=e507]:
                        - button "What we hold" [ref=e508] [cursor=pointer]
                        - button "New request" [ref=e511] [cursor=pointer]
                    - paragraph [ref=e514]: No privacy requests.
                  - generic [ref=e515]:
                    - generic [ref=e516]:
                      - heading "Came through" [level=5] [ref=e517]
                      - button "Change campaign" [ref=e518] [cursor=pointer]
                    - generic [ref=e521]:
                      - paragraph [ref=e522]: "Source: Not recorded"
                      - paragraph [ref=e523]: No campaign recorded
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | import { getAuthContextFromCookies } from "../helpers/api";
  4  | import { admitPatientToOpen, createPatientApi } from "../helpers/journey-steps";
  5  | 
  6  | /**
  7  |  * The statutory consent forms, reachable at last.
  8  |  *
  9  |  * Fourteen of these had a print-data endpoint and no renderer of any kind —
  10 |  * for a consent form that means the paper a hospital is required to hold
  11 |  * could not be produced by the system holding the consent.
  12 |  */
  13 | test.describe("consent forms print from the admission", () => {
  14 |   test("the admission offers its statutory consent forms", async ({ page, request }) => {
  15 |     const { admissionId } = await admitPatientToOpen(await getAuthContextFromCookies(request));
  16 |     await navigateTo(page, `/ipd/admissions/${admissionId}`);
  17 |     await expect(page.getByRole("button", { name: /general consent/i })).toBeVisible({
  18 |       timeout: 15000,
  19 |     });
  20 |     await expect(page.getByRole("button", { name: /blood transfusion consent/i })).toBeVisible();
  21 |     await expect(page.getByRole("button", { name: /DNR/i })).toBeVisible();
  22 |   });
  23 | 
  24 |   test("the patient chart offers its patient-scoped consents", async ({ page, request }) => {
  25 |     const patient = await createPatientApi(await getAuthContextFromCookies(request));
  26 |     await navigateTo(page, `/patients/${patient.id}`);
> 27 |     await page.getByRole("tab", { name: "Documents" }).click();
     |                                                        ^ Error: locator.click: Test timeout of 30000ms exceeded.
  28 |     await expect(page.getByRole("button", { name: /HIV testing consent/i })).toBeVisible({
  29 |       timeout: 15000,
  30 |     });
  31 |     await expect(page.getByRole("button", { name: /organ donation consent/i })).toBeVisible();
  32 |   });
  33 | });
  34 | 
```