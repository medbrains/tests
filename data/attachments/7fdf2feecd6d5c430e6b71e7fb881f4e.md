# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/opd-visit-journey.spec.ts >> a patient is registered, has vitals taken, is seen, prescribed and tested, and the visit closes
- Location: e2e/journeys/opd-visit-journey.spec.ts:40:1

# Error details

```
Error: opd-visit-desk: WCAG 2.2 AA violations
[
  {
    "id": "color-contrast",
    "impact": "serious",
    "help": "Elements must meet minimum color contrast ratio thresholds",
    "nodes": [
      {
        "target": "._mark_x5fog_31:nth-child(9)",
        "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
        "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1"
      },
      {
        "target": "._mark_x5fog_31:nth-child(10)",
        "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
        "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1"
      },
      {
        "target": "._mark_x5fog_31:nth-child(11)",
        "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
        "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1"
      }
    ]
  }
]

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 24

- Array []
+ Array [
+   Object {
+     "help": "Elements must meet minimum color contrast ratio thresholds",
+     "id": "color-contrast",
+     "impact": "serious",
+     "nodes": Array [
+       Object {
+         "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(9)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+       Object {
+         "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(10)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+       Object {
+         "html": "<span class=\"_mark_x5fog_31\">Front Desk · 12/26/26, 8:48 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(11)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+     ],
+   },
+ ]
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
            - generic [ref=f1e58]: "N"
            - generic [ref=f1e60]:
              - paragraph [ref=f1e61]: Niya Rinidev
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
            - generic [ref=f1e116]: in progress
            - generic [ref=f1e118]: Facility not recorded
          - generic [ref=f1e120]:
            - button "Print visit documents" [ref=f1e121] [cursor=pointer]
            - button "Back to Queue" [ref=f1e127] [cursor=pointer]
        - generic [ref=f1e134]:
          - generic [ref=f1e136]:
            - generic [aria-hidden] [ref=f1e137]: NN
            - generic [ref=f1e138]:
              - generic [ref=f1e139]: Nilu Nirilu
              - generic [ref=f1e140]: UHID-00005 · 41y · male
          - region "Visit summary" [ref=f1e142]:
            - generic [ref=f1e143]:
              - paragraph [ref=f1e147]: Allergies
              - paragraph [ref=f1e148]: None recorded
            - generic [ref=f1e149]:
              - paragraph [ref=f1e154]: Vitals
              - paragraph [ref=f1e155]: All in range
              - paragraph [ref=f1e156]: at 08:47 AM
            - generic [ref=f1e157]:
              - paragraph [ref=f1e163]: Diagnoses
              - paragraph [ref=f1e164]: None
            - generic [ref=f1e165]:
              - paragraph [ref=f1e170]: Current medicines
              - paragraph [ref=f1e171]: None in 90 days
          - generic [ref=f1e173]:
            - generic [ref=f1e174]:
              - button "Patient" [ref=f1e176] [cursor=pointer]
              - button "OPD" [ref=f1e184] [cursor=pointer]
              - button "IPD" [ref=f1e193] [cursor=pointer]
              - button "Pharmacy" [ref=f1e202] [cursor=pointer]
            - generic [ref=f1e209]:
              - button "Order Basket" [ref=f1e210] [cursor=pointer]
              - button "Lab" [ref=f1e219] [cursor=pointer]
              - button "Imaging" [ref=f1e225] [cursor=pointer]
              - button "Actions" [ref=f1e232] [cursor=pointer]
              - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e243]': 4/4 ready
          - generic [ref=f1e246]:
            - generic [ref=f1e248]:
              - tablist [ref=f1e249]:
                - tab "Consultation" [ref=f1e250] [cursor=pointer]
                - tab "Vitals" [ref=f1e255] [cursor=pointer]
                - tab "Prescriptions" [ref=f1e261] [cursor=pointer]
                - tab "Diagnoses" [ref=f1e267] [cursor=pointer]
                - tab "Investigations" [selected] [ref=f1e272] [cursor=pointer]
                - tab "History" [ref=f1e277] [cursor=pointer]
                - tab "Physical Exam" [ref=f1e283] [cursor=pointer]
              - button "More (13)" [ref=f1e291] [cursor=pointer]
            - tabpanel "Investigations" [ref=f1e298]:
              - generic [ref=f1e299]:
                - button "Order Investigation" [active] [ref=f1e301] [cursor=pointer]
                - generic [ref=f1e306]:
                  - generic [ref=f1e307]:
                    - generic [ref=f1e308]:
                      - paragraph [ref=f1e309]: Earlier and direct orders for this patient
                      - paragraph [ref=f1e310]: Lab and imaging results from earlier visits and from orders placed directly at the lab or radiology desk.
                    - generic [ref=f1e311]: Patient history
                  - generic [ref=f1e314]:
                    - generic [ref=f1e315]:
                      - paragraph [ref=f1e316]: Lab results
                      - generic [ref=f1e317]: "0"
                    - paragraph [ref=f1e319]: No other lab orders for this patient.
                  - generic [ref=f1e320]:
                    - generic [ref=f1e322]:
                      - paragraph [ref=f1e323]: Radiology reports
                      - paragraph [ref=f1e324]: You do not have permission to see this patient's radiology reports. This is not the same as having none.
                    - generic [ref=f1e326]:
                      - generic [ref=f1e327]:
                        - paragraph [ref=f1e328]: Imaging
                        - generic [ref=f1e329]: —
                      - paragraph [ref=f1e331]: You do not have permission to see this patient's imaging history. This is not the same as having none.
                - paragraph [ref=f1e332]: Ordered in this visit
                - table [ref=f1e333]:
                  - rowgroup [ref=f1e334]:
                    - row [ref=f1e335]:
                      - columnheader "Test" [ref=f1e336]
                      - columnheader "Priority" [ref=f1e337]
                      - columnheader "Status" [ref=f1e338]
                      - columnheader "Ordered" [ref=f1e339]
                      - columnheader "Results" [ref=f1e340]
                      - columnheader [ref=f1e341]
                  - rowgroup [ref=f1e342]:
                    - row [ref=f1e343]:
                      - cell [ref=f1e344]:
                        - paragraph [ref=f1e345]: CBC — Complete Blood Count
                      - cell "ROUTINE" [ref=f1e346]
                      - cell "ordered" [ref=f1e349]
                      - cell [ref=f1e352]:
                        - paragraph [ref=f1e353]: 12/26/2026, 8:48:12 AM
                      - cell [ref=f1e354]:
                        - paragraph [ref=f1e355]: Awaiting result
                      - cell [ref=f1e356]:
                        - button "Cancel order" [ref=f1e357] [cursor=pointer]
  - generic [ref=f1e364]:
    - button "Check Auto-Finish" [ref=f1e365] [cursor=pointer]
    - button "Finish visit" [ref=f1e371] [cursor=pointer]
```

# Test source

```ts
  1  | /**
  2  |  * Accessibility and reachability checks every journey runs on the screens it
  3  |  * visits (WCAG 2.2 AA — medbrains/docs/WCAG-2.2-RULES.md).
  4  |  */
  5  | import { expect, type Locator, type Page } from "@playwright/test";
  6  | import axe from "axe-core";
  7  | 
  8  | const AA_TAGS = ["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"];
  9  | 
  10 | /**
  11 |  * Violations already present on a screen before this work, by axe rule id.
  12 |  * A journey fails on anything new; an entry here is debt with a name, to be
  13 |  * removed when fixed — never a place to hide a new finding.
  14 |  */
  15 | const KNOWN: Record<string, readonly string[]> = {};
  16 | 
  17 | /** axe WCAG 2.2 AA on the page's main region; fails on any unrecorded violation. */
  18 | export async function expectScreenAccessible(page: Page, screen: string): Promise<void> {
  19 |   await waitForSettledScreen(page);
  20 |   await page.addScriptTag({ content: axe.source });
  21 |   const violations = await page.evaluate(async (tags) => {
  22 |     const root = document.querySelector("main") ?? document;
  23 |     const result = await (window as unknown as { axe: typeof axe }).axe.run(root, {
  24 |       runOnly: { type: "tag", values: tags },
  25 |       resultTypes: ["violations"],
  26 |     });
  27 |     return result.violations.map((v) => ({
  28 |       id: v.id,
  29 |       impact: v.impact,
  30 |       help: v.help,
  31 |       nodes: v.nodes.slice(0, 3).map((n) => ({
  32 |         target: n.target.join(" "),
  33 |         html: n.html.slice(0, 160),
  34 |         why: n.failureSummary?.split("\n").slice(1, 2).join(" ").trim(),
  35 |       })),
  36 |     }));
  37 |   }, AA_TAGS);
  38 |   const known = new Set(KNOWN[screen] ?? []);
  39 |   const fresh = violations.filter((v) => !known.has(v.id));
> 40 |   expect(fresh, `${screen}: WCAG 2.2 AA violations\n${JSON.stringify(fresh, null, 2)}`).toEqual([]);
     |                                                                                         ^ Error: opd-visit-desk: WCAG 2.2 AA violations
  41 | }
  42 | 
  43 | /**
  44 |  * The control is there, enabled, reachable by keyboard, and nothing covers it:
  45 |  * a trial click fails when another element (a floating launcher, an overlay)
  46 |  * would receive the click instead.
  47 |  */
  48 | export async function expectUsable(control: Locator, name: string): Promise<void> {
  49 |   await expect(control, `${name} is visible`).toBeVisible();
  50 |   await expect(control, `${name} is enabled`).toBeEnabled();
  51 |   // A live list re-renders its rows on every poll, which can steal focus
  52 |   // between focus() and the check; retry until focus holds.
  53 |   await expect(async () => {
  54 |     await control.focus();
  55 |     await expect(control, `${name} is keyboard focusable`).toBeFocused({ timeout: 1_000 });
  56 |   }).toPass({ timeout: 10_000 });
  57 |   await control.click({ trial: true, timeout: 5_000 });
  58 | }
  59 | 
  60 | /**
  61 |  * The screen has settled: the loading skeleton is gone and every finite
  62 |  * animation (page fade-in, drawer slide) has finished. Scanning earlier caught
  63 |  * text half-way through a fade and reported contrast the user never sees.
  64 |  * Infinite decorative loops are ignored. No fixed sleeps.
  65 |  */
  66 | export async function waitForSettledScreen(page: Page): Promise<void> {
  67 |   await expect(page.getByRole("status", { name: "Loading page" })).toHaveCount(0, {
  68 |     timeout: 20_000,
  69 |   });
  70 |   await page.waitForFunction(
  71 |     () =>
  72 |       document
  73 |         .getAnimations()
  74 |         .every(
  75 |           (a) =>
  76 |             a.playState !== "running" ||
  77 |             a.effect?.getComputedTiming().iterations === Number.POSITIVE_INFINITY,
  78 |         ),
  79 |     undefined,
  80 |     { timeout: 10_000 },
  81 |   );
  82 | }
  83 | 
```