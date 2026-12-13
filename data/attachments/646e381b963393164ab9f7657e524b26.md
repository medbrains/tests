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
  - waiting for getByRole('tab', { name: /^Referrals$/i }).first()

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
            - paragraph [ref=e61]: E2E Super Admin mxm0uvxn
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good afternoon, E2E Super Admin mxm0uvxn
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Sun, Dec 13, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - paragraph [ref=e95]: Nothing waiting for you.
      - region "Favourites" [ref=e96]:
        - generic [ref=e98]:
          - heading "Favourites" [level=2] [ref=e99]
          - paragraph [ref=e100]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e101]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e102]:
        - generic [ref=e103]:
          - heading "Your apps" [level=2] [ref=e105]
          - generic [ref=e106]:
            - button "All" [ref=e107] [cursor=pointer]
            - button "Clinical" [ref=e110] [cursor=pointer]
            - button "Diagnostics" [ref=e113] [cursor=pointer]
            - button "Operations" [ref=e116] [cursor=pointer]
        - generic [ref=e119]:
          - link [ref=e121] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e128]: Patient Registration
          - link [ref=e130] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e136]: Billing & Finance
          - link [ref=e138] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e144]: OPD / Outpatient
          - link [ref=e146] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e152]: IPD / Inpatient
          - link [ref=e154] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e158]: Laboratory (LIS)
          - link [ref=e160] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e165]: Pharmacy
          - link [ref=e167] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e174]: Operation Theatre
          - link [ref=e176] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e182]: Emergency / Casualty
          - link [ref=e184] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e190]: Nursing Station
          - link [ref=e192] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e197]: Human Resources
          - link [ref=e199] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e205]: Inventory & Stores
          - link [ref=e207] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e215]: Reports & Analytics
          - link [ref=e217] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e225]: Maternity
          - link [ref=e227] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e232]: Ophthalmology
          - link [ref=e234] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e239]: Dental
          - link [ref=e241] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e246]: Cath Lab
          - link [ref=e248] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e255]: Endoscopy
          - link [ref=e257] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e266]: Psychiatry
          - link [ref=e268] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e275]: Palliative Care
          - link [ref=e277] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e284]: Physical Medicine & Rehabilitation
          - link [ref=e286] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e292]: Other Specialties
          - link [ref=e294] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e299]: Admin
        - paragraph [ref=e300]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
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