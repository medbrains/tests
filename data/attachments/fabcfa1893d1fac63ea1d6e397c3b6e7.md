# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/ophtho-spectacle-rx.spec.ts >> the doctor records a refraction, signs it and prints the spectacle prescription
- Location: e2e/journeys/ophtho-spectacle-rx.spec.ts:13:1

# Error details

```
Test timeout of 120000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tab', { name: /^Specialty$/i }).first()

```

# Page snapshot

```yaml
- generic [ref=f1e1]:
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
              - paragraph [ref=f1e61]: E2E Doctor mxu43010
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
            - generic [ref=f1e118]: Facility not recorded
          - generic [ref=f1e120]:
            - button "Print visit documents" [ref=f1e121] [cursor=pointer]
            - button "Back to Queue" [ref=f1e127] [cursor=pointer]
        - generic [ref=f1e134]:
          - generic [ref=f1e135]:
            - generic [ref=f1e136]:
              - generic [aria-hidden] [ref=f1e137]: EP
              - generic [ref=f1e138]:
                - generic [ref=f1e139]: E2E1797666528967 Patient1797666528967
                - generic [ref=f1e140]: UHID-00003 · 41y · male
            - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e143]': No vitals on record
          - region "Visit summary" [ref=f1e150]:
            - generic [ref=f1e151]:
              - paragraph [ref=f1e155]: Allergies
              - paragraph [ref=f1e156]: None recorded
            - generic [ref=f1e157]:
              - paragraph [ref=f1e162]: Vitals
              - paragraph [ref=f1e163]: No vitals yet
            - generic [ref=f1e164]:
              - paragraph [ref=f1e170]: Diagnoses
              - paragraph [ref=f1e171]: None
            - generic [ref=f1e172]:
              - paragraph [ref=f1e177]: Current medicines
              - paragraph [ref=f1e178]: None in 90 days
          - generic [ref=f1e180]:
            - generic [ref=f1e181]:
              - button "Patient" [ref=f1e183] [cursor=pointer]
              - button "OPD" [ref=f1e191] [cursor=pointer]
              - button "IPD" [ref=f1e200] [cursor=pointer]
              - generic [ref=f1e208]:
                - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e209]': Waiting on event
                - button "Pharmacy" [disabled] [ref=f1e212]
            - generic [ref=f1e219]:
              - button "Order Basket" [ref=f1e220] [cursor=pointer]
              - button "Lab" [ref=f1e229] [cursor=pointer]
              - button "Imaging" [ref=f1e235] [cursor=pointer]
              - button "Actions" [ref=f1e242] [cursor=pointer]
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e253]': 3/4 ready
          - generic [ref=f1e256]:
            - generic [ref=f1e258]:
              - tablist [ref=f1e259]:
                - tab "Consultation" [selected] [ref=f1e260] [cursor=pointer]
                - tab "Vitals" [ref=f1e265] [cursor=pointer]
                - tab "Prescriptions" [ref=f1e271] [cursor=pointer]
                - tab "Diagnoses" [ref=f1e277] [cursor=pointer]
                - tab "Investigations" [ref=f1e282] [cursor=pointer]
                - tab "History" [ref=f1e287] [cursor=pointer]
                - tab "Physical Exam" [ref=f1e293] [cursor=pointer]
              - button "More (13)" [expanded] [ref=f1e301] [cursor=pointer]
            - tabpanel "Consultation" [ref=f1e308]:
              - generic [ref=f1e309]:
                - generic [ref=f1e311]:
                  - paragraph [ref=f1e313]: From the digital record
                  - generic [ref=f1e314]:
                    - generic [ref=f1e315]:
                      - paragraph [ref=f1e316]: Allergies
                      - paragraph [ref=f1e317]: None recorded
                    - generic [ref=f1e318]:
                      - paragraph [ref=f1e319]: Recent diagnoses
                      - paragraph [ref=f1e320]: None recorded
                    - generic [ref=f1e321]:
                      - paragraph [ref=f1e322]: Current medicines
                      - paragraph [ref=f1e323]: None in the last 90 days
                    - generic [ref=f1e324]:
                      - paragraph [ref=f1e325]: Abnormal results
                      - paragraph [ref=f1e326]: None in the last 90 days
                - generic [ref=f1e328]:
                  - generic [ref=f1e329]:
                    - paragraph [ref=f1e330]: Case sheet
                    - button "New note" [ref=f1e332] [cursor=pointer]
                  - paragraph [ref=f1e340]: No notes on this visit yet.
                - generic [ref=f1e342]:
                  - paragraph [ref=f1e343]: Earlier notes
                  - paragraph [ref=f1e344]: No earlier notes for this patient.
  - menu "More (13)" [ref=f1e345]:
    - generic [ref=f1e346]: Assessment & orders
    - menuitem "Procedures" [ref=f1e347] [cursor=pointer]
    - menuitem "Referrals" [ref=f1e352] [cursor=pointer]
    - menuitem "Specialty" [ref=f1e358] [cursor=pointer]
    - generic [ref=f1e366]: Close the visit
    - menuitem "Follow-up" [ref=f1e367] [cursor=pointer]
    - menuitem "Certificates" [ref=f1e372] [cursor=pointer]
    - generic [ref=f1e380]: Workup
    - menuitem "ROS" [ref=f1e381] [cursor=pointer]
    - generic [ref=f1e388]: Reference
    - menuitem "Charts" [ref=f1e389] [cursor=pointer]
    - menuitem "Timeline" [ref=f1e394] [cursor=pointer]
    - menuitem "Reminders" [ref=f1e403] [cursor=pointer]
    - menuitem "Consents" [ref=f1e408] [cursor=pointer]
    - menuitem "Pre-Auth" [ref=f1e415] [cursor=pointer]
    - menuitem "Docket" [ref=f1e421] [cursor=pointer]
    - menuitem "Feedback" [ref=f1e426] [cursor=pointer]
```

# Test source

```ts
  1  | import type { Page } from "@playwright/test";
  2  | 
  3  | /** `name` as a whole-label, case-insensitive pattern, so "Physical exam" matches "Physical Exam". */
  4  | function wholeLabel(name: string | RegExp): RegExp {
  5  |   if (name instanceof RegExp) return name;
  6  |   return new RegExp(`^${name.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")}$`, "i");
  7  | }
  8  | 
  9  | /**
  10 |  * Opens a section of the OPD visit by its tab name, whether the section has a
  11 |  * tab of its own or sits under "More". The visit keeps four tabs in front and
  12 |  * the rest under More (#6289); a journey names the section it wants and is not
  13 |  * rewritten each time one moves.
  14 |  */
  15 | export async function openVisitSection(page: Page, name: string | RegExp): Promise<void> {
  16 |   await page.getByRole("tab", { name: "Consultation" }).first().waitFor();
  17 |   const tab = page.getByRole("tab", { name: wholeLabel(name) }).first();
  18 |   if (!(await tab.isVisible())) {
  19 |     await page
  20 |       .getByRole("tab", { name: "More", exact: true })
  21 |       .or(page.getByRole("button", { name: /^More \(\d+\)$/ }))
  22 |       .first()
  23 |       .click();
  24 |   }
> 25 |   await tab.click();
     |             ^ Error: locator.click: Target page, context or browser has been closed
  26 | }
  27 | 
```