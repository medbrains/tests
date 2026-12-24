# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/registration-desk-journey.spec.ts >> the desk registers a patient, prints the card, and the next shift finds and reprints it
- Location: e2e/journeys/registration-desk-journey.spec.ts:43:1

# Error details

```
Error: patient-record: WCAG 2.2 AA violations
[
  {
    "id": "color-contrast",
    "impact": "serious",
    "help": "Elements must meet minimum color contrast ratio thresholds",
    "nodes": [
      {
        "target": "._mark_x5fog_31:nth-child(9)",
        "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
        "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1"
      },
      {
        "target": "._mark_x5fog_31:nth-child(10)",
        "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
        "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1"
      },
      {
        "target": "._mark_x5fog_31:nth-child(11)",
        "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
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
+         "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(9)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+       Object {
+         "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(10)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+       Object {
+         "html": "<span class=\"_mark_x5fog_31\">Morning Desk · 12/24/26, 8:49 AM</span>",
+         "target": "._mark_x5fog_31:nth-child(11)",
+         "why": "Element has insufficient color contrast of 1.15 (foreground color: #eeeeef, background color: #ffffff, font size: 8.3pt (11px), font weight: normal). Expected contrast ratio of 4.5:1",
+       },
+     ],
+   },
+ ]
```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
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
            - generic [ref=f1e58]: M
            - generic [ref=f1e60]:
              - paragraph [ref=f1e61]: Morning Desk
              - paragraph [ref=f1e62]: receptionist
    - navigation [ref=f1e63]:
      - generic [ref=f1e66]:
        - generic [ref=f1e67]:
          - heading "Patient Registration" [level=2] [ref=f1e75]
          - link "All apps" [ref=f1e76] [cursor=pointer]:
            - /url: /home
          - separator [ref=f1e84]
        - generic [ref=f1e85]:
          - link [ref=f1e86] [cursor=pointer]:
            - /url: /patients
            - generic [aria-hidden] [ref=f1e89]: Pt
            - generic [ref=f1e90]: Patients
            - button "Add to favourites" [ref=f1e92]
          - link [ref=f1e96] [cursor=pointer]:
            - /url: /token-board
            - generic [aria-hidden] [ref=f1e99]: TB
            - generic [ref=f1e100]: Token Board
            - button "Add to favourites" [ref=f1e102]
          - link [ref=f1e106] [cursor=pointer]:
            - /url: /token-console
            - generic [aria-hidden] [ref=f1e109]: TC
            - generic [ref=f1e110]: Token Console
            - button "Add to favourites" [ref=f1e112]
          - link [ref=f1e116] [cursor=pointer]:
            - /url: /front-office
            - generic [aria-hidden] [ref=f1e119]: FO
            - generic [ref=f1e120]: Front Office
            - button "Add to favourites" [ref=f1e122]
          - link [ref=f1e126] [cursor=pointer]:
            - /url: /admin/queues
            - generic [ref=f1e132]: Queues
            - button "Add to favourites" [ref=f1e134]
      - generic [ref=f1e138]:
        - separator
        - button "Collapse" [ref=f1e140] [cursor=pointer]:
          - paragraph [ref=f1e145]: Collapse
        - paragraph [ref=f1e147]: v3.36.1 · d1567a4 · Dec 24, 2026
    - main [ref=f1e148]:
      - navigation "Breadcrumb" [ref=f1e150]:
        - list [ref=f1e151]:
          - listitem [ref=f1e152]:
            - link "Patients" [ref=f1e153] [cursor=pointer]:
              - /url: /patients
            - generic [aria-hidden] [ref=f1e154]: /
          - listitem [ref=f1e155]:
            - generic [ref=f1e156]: Ludev Kakaka · UHID-00006
      - generic [ref=f1e158]:
        - generic [aria-hidden]:
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
          - generic: Morning Desk · 12/24/26, 8:49 AM
        - generic [ref=f1e160]:
          - generic [ref=f1e162]:
            - generic [ref=f1e163]:
              - generic [aria-hidden] [ref=f1e164]: Pt
              - heading "Ludev Kakaka" [level=1] [ref=f1e166]
            - generic [ref=f1e168]:
              - button "Print" [ref=f1e169] [cursor=pointer]
              - button "Patient Ledger" [ref=f1e177] [cursor=pointer]
              - button "Patient Directory" [ref=f1e183] [cursor=pointer]
          - region "Safety alerts" [ref=f1e186]:
            - generic [ref=f1e187]: Allergy status not asked
          - generic [ref=f1e194]:
            - generic [ref=f1e196]:
              - generic [ref=f1e198]:
                - generic [ref=f1e199]:
                  - button "Patient" [ref=f1e201] [cursor=pointer]
                  - button "OPD" [ref=f1e209] [cursor=pointer]
                  - button "ER" [ref=f1e218] [cursor=pointer]
                  - button "Camp" [ref=f1e226] [cursor=pointer]
                  - button "Billing" [ref=f1e234] [cursor=pointer]
                - generic [ref=f1e241]:
                  - button "Actions" [ref=f1e242] [cursor=pointer]
                  - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e248]': 5/5 ready
              - generic [ref=f1e252]:
                - generic [ref=f1e253]:
                  - generic [ref=f1e254]: Active OPD
                  - generic [ref=f1e256]: General
                  - generic [ref=f1e258]: Self Pay
                  - generic [ref=f1e260]: 1 pending bill
                - generic [ref=f1e262]:
                  - generic [ref=f1e263]: UHID UHID-00006
                  - generic [ref=f1e265]: Female
                  - generic [ref=f1e267]: 23y
                  - generic [ref=f1e269]: +91 9552419788
              - generic [ref=f1e271]:
                - tablist [ref=f1e272]:
                  - tab "Overview" [selected] [ref=f1e273] [cursor=pointer]
                  - tab "Allergies" [ref=f1e279] [cursor=pointer]
                  - tab "Immunisations" [ref=f1e284] [cursor=pointer]
                  - tab "Timeline" [ref=f1e295] [cursor=pointer]
                  - tab "Visits" [ref=f1e304] [cursor=pointer]
                - button "More (9)" [ref=f1e312] [cursor=pointer]
            - tabpanel "Overview" [ref=f1e322]:
              - generic [ref=f1e323]:
                - generic [ref=f1e325]:
                  - generic [ref=f1e326]:
                    - heading "Recent Visits & Active Care" [level=5] [ref=f1e331]
                    - generic [ref=f1e332]: 1 encounter
                  - generic [ref=f1e335]:
                    - generic [ref=f1e336]:
                      - generic [ref=f1e337]:
                        - generic [ref=f1e338]: OPD
                        - paragraph [ref=f1e340]: open
                      - link "Open" [ref=f1e341] [cursor=pointer]:
                        - /url: /opd/encounters/4174f03b-3a86-4c44-90ee-92e03fcc5482
                    - paragraph [ref=f1e347]: 24 Dec 2026 · open
                - generic [ref=f1e348]:
                  - generic [ref=f1e349]:
                    - heading "Demographics" [level=5] [ref=f1e350]
                    - generic [ref=f1e351]:
                      - generic [ref=f1e352]:
                        - paragraph [ref=f1e353]: UHID
                        - paragraph [ref=f1e354]: UHID-00006
                      - generic [ref=f1e355]:
                        - paragraph [ref=f1e356]: Name
                        - paragraph [ref=f1e357]: Ludev Kakaka
                      - generic [ref=f1e358]:
                        - paragraph [ref=f1e359]: Gender
                        - paragraph [ref=f1e360]: Female
                      - generic [ref=f1e361]:
                        - paragraph [ref=f1e362]: Date of Birth
                        - paragraph [ref=f1e363]: 1 Jan 2003 (23y)
                      - generic [ref=f1e364]:
                        - paragraph [ref=f1e365]: Blood Group
                        - paragraph [ref=f1e366]: —
                      - generic [ref=f1e367]:
                        - paragraph [ref=f1e368]: Marital Status
                        - paragraph [ref=f1e369]: "-"
                      - generic [ref=f1e370]:
                        - paragraph [ref=f1e371]: Phone
                        - paragraph [ref=f1e372]: +91 9552419788
                      - generic [ref=f1e373]:
                        - paragraph [ref=f1e374]: Email
                        - paragraph [ref=f1e375]: —
                      - generic [ref=f1e376]:
                        - paragraph [ref=f1e377]: Category
                        - paragraph [ref=f1e378]: General
                      - generic [ref=f1e379]:
                        - paragraph [ref=f1e380]: Financial Class
                        - paragraph [ref=f1e381]: Self Pay
                  - generic [ref=f1e382]:
                    - generic [ref=f1e383]:
                      - heading "Visit Summary" [level=5] [ref=f1e384]
                      - generic [ref=f1e385]:
                        - generic [ref=f1e386]:
                          - paragraph [ref=f1e387]: Total Visits
                          - paragraph [ref=f1e388]: "1"
                        - generic [ref=f1e389]:
                          - paragraph [ref=f1e390]: Last Visit
                          - paragraph [ref=f1e391]: 24 Dec 2026
                        - generic [ref=f1e392]:
                          - paragraph [ref=f1e393]: Registration
                          - paragraph [ref=f1e394]: new
                        - generic [ref=f1e395]:
                          - paragraph [ref=f1e396]: Registered
                          - paragraph [ref=f1e397]: 24 Dec 2026
                    - generic [ref=f1e398]:
                      - heading "Messaging consent" [level=5] [ref=f1e399]
                      - generic [ref=f1e400]:
                        - generic [ref=f1e401]:
                          - generic [ref=f1e402]:
                            - paragraph [ref=f1e403]: Hospital updates on WhatsApp
                            - paragraph [ref=f1e404]: Never asked
                          - generic [ref=f1e406]:
                            - switch "Hospital updates on WhatsApp" [ref=f1e407]
                            - generic [aria-hidden] [ref=f1e408] [cursor=pointer]
                        - generic [ref=f1e411]:
                          - generic [ref=f1e412]:
                            - paragraph [ref=f1e413]: Hospital updates by email
                            - paragraph [ref=f1e414]: No email address on file
                          - switch "Hospital updates by email" [disabled] [ref=f1e417]
                        - generic [ref=f1e421]:
                          - generic [ref=f1e422]:
                            - paragraph [ref=f1e423]: Optional texts, such as “your token is called”
                            - paragraph [ref=f1e424]: Allowed — never withdrawn
                          - generic [ref=f1e426]:
                            - switch "Optional texts, such as “your token is called”" [checked] [ref=f1e427]
                            - generic [aria-hidden] [ref=f1e428] [cursor=pointer]
                        - paragraph [ref=f1e431]: Texts about registration and the visit itself need no agreement.
                    - generic [ref=f1e432]:
                      - generic [ref=f1e433]:
                        - heading "Privacy consent (DPDP)" [level=5] [ref=f1e434]
                        - button "Record notice" [ref=f1e435] [cursor=pointer]
                      - paragraph [ref=f1e438]: The privacy notice has not been recorded for this patient.
                    - generic [ref=f1e439]:
                      - generic [ref=f1e440]:
                        - heading "Privacy requests (DPDP)" [level=5] [ref=f1e441]
                        - generic [ref=f1e442]:
                          - button "What we hold" [ref=f1e443] [cursor=pointer]
                          - button "New request" [ref=f1e446] [cursor=pointer]
                      - paragraph [ref=f1e449]: No privacy requests.
                    - generic [ref=f1e450]:
                      - generic [ref=f1e451]:
                        - heading "Came through" [level=5] [ref=f1e452]
                        - button "Change campaign" [ref=f1e453] [cursor=pointer]
                      - generic [ref=f1e456]:
                        - paragraph [ref=f1e457]: "Source: Walk-in"
                        - paragraph [ref=f1e458]: No campaign recorded
  - alert [ref=f1e461]:
    - generic [ref=f1e462]:
      - generic [ref=f1e463]: Patient registered
      - generic [ref=f1e465]:
        - paragraph [ref=f1e466]: "UHID: UHID-00006 · token R-006"
        - button "Print" [ref=f1e468] [cursor=pointer]
    - button "Dismiss notification" [ref=f1e476] [cursor=pointer]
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
     |                                                                                         ^ Error: patient-record: WCAG 2.2 AA violations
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