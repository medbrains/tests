# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: accessibility/wcag-aaa-ui-journeys.spec.ts >> WCAG 2 AAA UI journeys >> patient directory and registration surfaces pass WCAG 2 AAA machine gates
- Location: e2e/accessibility/wcag-aaa-ui-journeys.spec.ts:104:3

# Error details

```
Error: WCAG 2 AAA automated violations:
color-contrast-enhanced [serious]: Elements must meet enhanced color contrast ratio thresholds
    .m_4081bf90.mantine-Group-root > ._badge_n1j16_1[title="Patients"][aria-hidden="true"] Fix any of the following: Element has insufficient color contrast of 5.01 (foreground color: #ffffff, background color: #198038, font size: 13.3pt (17.68px), font weight: bold). Expected contrast ratio of 7:1
    https://dequeuniversity.com/rules/axe/4.11/color-contrast-enhanced?application=axeAPI

empty-table-header [minor]: Table header text should not be empty
    th:nth-child(10) Fix any of the following: Element does not have text that is visible to screen readers
    https://dequeuniversity.com/rules/axe/4.11/empty-table-header?application=axeAPI

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 87

- Array []
+ Array [
+   Object {
+     "description": "Ensure the contrast between foreground and background colors meets WCAG 2 AAA enhanced contrast ratio thresholds",
+     "help": "Elements must meet enhanced color contrast ratio thresholds",
+     "helpUrl": "https://dequeuniversity.com/rules/axe/4.11/color-contrast-enhanced?application=axeAPI",
+     "id": "color-contrast-enhanced",
+     "impact": "serious",
+     "nodes": Array [
+       Object {
+         "all": Array [],
+         "any": Array [
+           Object {
+             "data": Object {
+               "bgColor": "#198038",
+               "colorParse": undefined,
+               "contrastRatio": 5.01,
+               "expectedContrastRatio": "7:1",
+               "fgColor": "#ffffff",
+               "fontSize": "13.3pt (17.68px)",
+               "fontWeight": "bold",
+               "messageKey": null,
+               "shadowColor": undefined,
+             },
+             "id": "color-contrast-enhanced",
+             "impact": "serious",
+             "message": "Element has insufficient color contrast of 5.01 (foreground color: #ffffff, background color: #198038, font size: 13.3pt (17.68px), font weight: bold). Expected contrast ratio of 7:1",
+             "relatedNodes": Array [
+               Object {
+                 "html": "<div class=\"_badge_n1j16_1\" title=\"Patients\" aria-hidden=\"true\" style=\"--badge-color: #198038; --badge-size: 34px; --badge-font-scale: 0.52;\">Pt</div>",
+                 "target": Array [
+                   ".m_4081bf90.mantine-Group-root > ._badge_n1j16_1[title=\"Patients\"][aria-hidden=\"true\"]",
+                 ],
+               },
+             ],
+           },
+         ],
+         "failureSummary": "Fix any of the following:
+   Element has insufficient color contrast of 5.01 (foreground color: #ffffff, background color: #198038, font size: 13.3pt (17.68px), font weight: bold). Expected contrast ratio of 7:1",
+         "html": "<div class=\"_badge_n1j16_1\" title=\"Patients\" aria-hidden=\"true\" style=\"--badge-color: #198038; --badge-size: 34px; --badge-font-scale: 0.52;\">Pt</div>",
+         "impact": "serious",
+         "none": Array [],
+         "target": Array [
+           ".m_4081bf90.mantine-Group-root > ._badge_n1j16_1[title=\"Patients\"][aria-hidden=\"true\"]",
+         ],
+       },
+     ],
+     "tags": Array [
+       "cat.color",
+       "wcag2aaa",
+       "wcag146",
+       "ACT",
+     ],
+   },
+   Object {
+     "description": "Ensure table headers have discernible text",
+     "help": "Table header text should not be empty",
+     "helpUrl": "https://dequeuniversity.com/rules/axe/4.11/empty-table-header?application=axeAPI",
+     "id": "empty-table-header",
+     "impact": "minor",
+     "nodes": Array [
+       Object {
+         "all": Array [],
+         "any": Array [
+           Object {
+             "data": null,
+             "id": "has-visible-text",
+             "impact": "minor",
+             "message": "Element does not have text that is visible to screen readers",
+             "relatedNodes": Array [],
+           },
+         ],
+         "failureSummary": "Fix any of the following:
+   Element does not have text that is visible to screen readers",
+         "html": "<th class=\"m_4e7aa4f3 mantine-Table-th\" scope=\"col\"><span class=\"_columnHeader_atj22_63\"></span></th>",
+         "impact": "minor",
+         "none": Array [],
+         "target": Array [
+           "th:nth-child(10)",
+         ],
+       },
+     ],
+     "tags": Array [
+       "cat.name-role-value",
+       "best-practice",
+     ],
+   },
+ ]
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
            - paragraph [ref=f1e60]: E2E Super Admin mxa9vwb8
            - paragraph [ref=f1e61]: super admin
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Patient Registration" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e88]: Pt
          - generic [ref=f1e89]: Patients
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e98]: TB
          - generic [ref=f1e99]: Token Board
          - button "Add to favourites" [ref=f1e101]
        - link [ref=f1e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e108]: TC
          - generic [ref=f1e109]: Token Console
          - button "Add to favourites" [ref=f1e111]
        - link [ref=f1e115] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e118]: Imm
          - generic [ref=f1e119]: Immunisation clinic
          - button "Add to favourites" [ref=f1e121]
        - link [ref=f1e125] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e128]: FO
          - generic [ref=f1e129]: Front Office
          - button "Add to favourites" [ref=f1e131]
        - link [ref=f1e135] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e138]: Cns
          - generic [ref=f1e139]: Consent Management
          - button "Add to favourites" [ref=f1e141]
        - link [ref=f1e145] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e151]: Queues
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e163]: Import history
          - button "Add to favourites" [ref=f1e165]
    - generic [ref=f1e169]:
      - separator
      - button "Collapse" [ref=f1e171] [cursor=pointer]:
        - paragraph [ref=f1e176]: Collapse
      - paragraph [ref=f1e178]: v3.35.7 · d3864a7 · Dec 5, 2026
  - main [ref=f1e179]:
    - navigation "Breadcrumb" [ref=f1e181]:
      - list [ref=f1e182]:
        - listitem [ref=f1e183]:
          - generic [ref=f1e184]: Patients
    - generic [ref=f1e186]:
      - generic [ref=f1e189]:
        - generic [aria-hidden] [ref=f1e190]: Pt
        - generic [ref=f1e191]:
          - heading "Patients" [level=1] [ref=f1e192]
          - paragraph [ref=f1e193]: Registration & records
      - generic [ref=f1e195]:
        - generic [ref=f1e196]:
          - paragraph [ref=f1e197]: Patient directory
          - generic [ref=f1e198]: 12 records
        - generic [ref=f1e200]:
          - generic [ref=f1e201]:
            - combobox "Search by" [ref=f1e204] [cursor=pointer]: All
            - textbox "Search patients by name, phone, UHID or Aadhaar" [ref=f1e211]:
              - /placeholder: Search by name, phone, UHID or Aadhaar
          - button "Register Patient" [active] [ref=f1e212] [cursor=pointer]
      - generic [ref=f1e219]:
        - table [ref=f1e221]:
          - rowgroup [ref=f1e222]:
            - row [ref=f1e223]:
              - columnheader [ref=f1e224] [cursor=pointer]:
                - button "Sort by UHID" [ref=f1e225]:
                  - generic [ref=f1e226]: UHID
              - columnheader [ref=f1e230] [cursor=pointer]:
                - button "Sort by Name" [ref=f1e231]:
                  - generic [ref=f1e232]: Name
              - columnheader "Age / sex" [ref=f1e236]
              - columnheader [ref=f1e238] [cursor=pointer]:
                - button "Sort by Phone" [ref=f1e239]:
                  - generic [ref=f1e240]: Phone
              - columnheader [ref=f1e244] [cursor=pointer]:
                - button "Sort by Blood Group" [ref=f1e245]:
                  - generic [ref=f1e246]: Blood Group
              - columnheader [ref=f1e250] [cursor=pointer]:
                - button "Sort by Category" [ref=f1e251]:
                  - generic [ref=f1e252]: Category
              - columnheader [ref=f1e256] [cursor=pointer]:
                - button "Sort by Status" [ref=f1e257]:
                  - generic [ref=f1e258]: Status
              - columnheader "Payment" [ref=f1e262]
              - columnheader "Next Actions" [ref=f1e264]
              - columnheader [ref=f1e266]
          - rowgroup [ref=f1e267]:
            - row [ref=f1e268] [cursor=pointer]:
              - cell [ref=f1e269]:
                - paragraph [ref=f1e270]: UHID-00011
              - cell [ref=f1e271]:
                - paragraph [ref=f1e273]: E2E1796468051136 Patient1796468051136
              - cell [ref=f1e274]:
                - generic [ref=f1e275]:
                  - paragraph [ref=f1e276]: 41y · M
                  - paragraph [ref=f1e277]: Jun 15, 1985
              - cell "9868051136" [ref=f1e278]
              - cell [ref=f1e279]:
                - paragraph [ref=f1e280]: "-"
              - cell "General" [ref=f1e281]
              - cell "Registered" [ref=f1e287]
              - cell "₹300.00 pending" [ref=f1e293]
              - cell [ref=f1e301]:
                - button "Actions" [ref=f1e302]
              - cell [ref=f1e308]:
                - generic [ref=f1e309]:
                  - button "Print ID card for UHID-00011" [ref=f1e310]
                  - button "Full profile" [ref=f1e315]
            - row [ref=f1e322] [cursor=pointer]:
              - cell [ref=f1e323]:
                - paragraph [ref=f1e324]: UHID-00010
              - cell [ref=f1e325]:
                - paragraph [ref=f1e327]: E2E1796467984560 Patient1796467984560
              - cell [ref=f1e328]:
                - generic [ref=f1e329]:
                  - paragraph [ref=f1e330]: 41y · M
                  - paragraph [ref=f1e331]: Jun 15, 1985
              - cell "9867984560" [ref=f1e332]
              - cell [ref=f1e333]:
                - paragraph [ref=f1e334]: "-"
              - cell "General" [ref=f1e335]
              - cell "Registered" [ref=f1e341]
              - cell "₹1,000.00 pending" [ref=f1e347]
              - cell [ref=f1e355]:
                - button "Actions" [ref=f1e356]
              - cell [ref=f1e362]:
                - generic [ref=f1e363]:
                  - button "Print ID card for UHID-00010" [ref=f1e364]
                  - button "Full profile" [ref=f1e369]
            - row [ref=f1e376] [cursor=pointer]:
              - cell [ref=f1e377]:
                - paragraph [ref=f1e378]: UHID-00009
              - cell [ref=f1e379]:
                - paragraph [ref=f1e381]: E2E1796467843048 Patient1796467843048
              - cell [ref=f1e382]:
                - generic [ref=f1e383]:
                  - paragraph [ref=f1e384]: 41y · M
                  - paragraph [ref=f1e385]: Jun 15, 1985
              - cell "9867843048" [ref=f1e386]
              - cell [ref=f1e387]:
                - paragraph [ref=f1e388]: "-"
              - cell "General" [ref=f1e389]
              - cell "Registered" [ref=f1e395]
              - cell [ref=f1e401]:
                - paragraph [ref=f1e402]: "-"
              - cell [ref=f1e403]:
                - button "Actions" [ref=f1e404]
              - cell [ref=f1e410]:
                - generic [ref=f1e411]:
                  - button "Print ID card for UHID-00009" [ref=f1e412]
                  - button "Full profile" [ref=f1e417]
            - row [ref=f1e424] [cursor=pointer]:
              - cell [ref=f1e425]:
                - paragraph [ref=f1e426]: UHID-00008
              - cell [ref=f1e427]:
                - paragraph [ref=f1e429]: E2E1796467692753 Patient1796467692753
              - cell [ref=f1e430]:
                - generic [ref=f1e431]:
                  - paragraph [ref=f1e432]: 41y · M
                  - paragraph [ref=f1e433]: Jun 15, 1985
              - cell "9867692753" [ref=f1e434]
              - cell [ref=f1e435]:
                - paragraph [ref=f1e436]: "-"
              - cell "General" [ref=f1e437]
              - cell "Registered" [ref=f1e443]
              - cell "₹78.75 pending" [ref=f1e449]
              - cell [ref=f1e457]:
                - button "Actions" [ref=f1e458]
              - cell [ref=f1e464]:
                - generic [ref=f1e465]:
                  - button "Print ID card for UHID-00008" [ref=f1e466]
                  - button "Full profile" [ref=f1e471]
            - row [ref=f1e478] [cursor=pointer]:
              - cell [ref=f1e479]:
                - paragraph [ref=f1e480]: UHID-00007
              - cell [ref=f1e481]:
                - paragraph [ref=f1e483]: E2E1796467543853 Patient1796467543853
              - cell [ref=f1e484]:
                - generic [ref=f1e485]:
                  - paragraph [ref=f1e486]: 41y · M
                  - paragraph [ref=f1e487]: Jun 15, 1985
              - cell "9867543853" [ref=f1e488]
              - cell [ref=f1e489]:
                - paragraph [ref=f1e490]: "-"
              - cell "General" [ref=f1e491]
              - cell "Registered" [ref=f1e497]
              - cell [ref=f1e503]:
                - paragraph [ref=f1e504]: "-"
              - cell [ref=f1e505]:
                - button "Actions" [ref=f1e506]
              - cell [ref=f1e512]:
                - generic [ref=f1e513]:
                  - button "Print ID card for UHID-00007" [ref=f1e514]
                  - button "Full profile" [ref=f1e519]
            - row [ref=f1e526] [cursor=pointer]:
              - cell [ref=f1e527]:
                - paragraph [ref=f1e528]: UHID-00006
              - cell [ref=f1e529]:
                - paragraph [ref=f1e531]: E2E1796467103071 Patient1796467103071
              - cell [ref=f1e532]:
                - generic [ref=f1e533]:
                  - paragraph [ref=f1e534]: 41y · M
                  - paragraph [ref=f1e535]: Jun 15, 1985
              - cell "9867103071" [ref=f1e536]
              - cell [ref=f1e537]:
                - paragraph [ref=f1e538]: "-"
              - cell "General" [ref=f1e539]
              - cell "Registered" [ref=f1e545]
              - cell [ref=f1e551]:
                - paragraph [ref=f1e552]: "-"
              - cell [ref=f1e553]:
                - button "Actions" [ref=f1e554]
              - cell [ref=f1e560]:
                - generic [ref=f1e561]:
                  - button "Print ID card for UHID-00006" [ref=f1e562]
                  - button "Full profile" [ref=f1e567]
            - row [ref=f1e574] [cursor=pointer]:
              - cell [ref=f1e575]:
                - paragraph [ref=f1e576]: UHID-00005
              - cell [ref=f1e577]:
                - paragraph [ref=f1e579]: E2E1796466978853 Patient1796466978853
              - cell [ref=f1e580]:
                - generic [ref=f1e581]:
                  - paragraph [ref=f1e582]: 41y · M
                  - paragraph [ref=f1e583]: Jun 15, 1985
              - cell "9866978853" [ref=f1e584]
              - cell [ref=f1e585]:
                - paragraph [ref=f1e586]: "-"
              - cell "General" [ref=f1e587]
              - cell "Registered" [ref=f1e593]
              - cell [ref=f1e599]:
                - paragraph [ref=f1e600]: "-"
              - cell [ref=f1e601]:
                - button "Actions" [ref=f1e602]
              - cell [ref=f1e608]:
                - generic [ref=f1e609]:
                  - button "Print ID card for UHID-00005" [ref=f1e610]
                  - button "Full profile" [ref=f1e615]
            - row [ref=f1e622] [cursor=pointer]:
              - cell [ref=f1e623]:
                - paragraph [ref=f1e624]: UHID-00004
              - cell [ref=f1e625]:
                - paragraph [ref=f1e627]: E2E1796466949145 Patient1796466949145
              - cell [ref=f1e628]:
                - generic [ref=f1e629]:
                  - paragraph [ref=f1e630]: 41y · M
                  - paragraph [ref=f1e631]: Jun 15, 1985
              - cell "9866949145" [ref=f1e632]
              - cell [ref=f1e633]:
                - paragraph [ref=f1e634]: "-"
              - cell "General" [ref=f1e635]
              - cell "Registered" [ref=f1e641]
              - cell [ref=f1e647]:
                - paragraph [ref=f1e648]: "-"
              - cell [ref=f1e649]:
                - button "Actions" [ref=f1e650]
              - cell [ref=f1e656]:
                - generic [ref=f1e657]:
                  - button "Print ID card for UHID-00004" [ref=f1e658]
                  - button "Full profile" [ref=f1e663]
            - row [ref=f1e670] [cursor=pointer]:
              - cell [ref=f1e671]:
                - paragraph [ref=f1e672]: UHID-00003
              - cell [ref=f1e673]:
                - paragraph [ref=f1e675]: E2E1796466742749 Patient1796466742749
              - cell [ref=f1e676]:
                - generic [ref=f1e677]:
                  - paragraph [ref=f1e678]: 41y · M
                  - paragraph [ref=f1e679]: Jun 15, 1985
              - cell "9866742749" [ref=f1e680]
              - cell [ref=f1e681]:
                - paragraph [ref=f1e682]: "-"
              - cell "General" [ref=f1e683]
              - cell "Registered" [ref=f1e689]
              - cell [ref=f1e695]:
                - paragraph [ref=f1e696]: "-"
              - cell [ref=f1e697]:
                - button "Actions" [ref=f1e698]
              - cell [ref=f1e704]:
                - generic [ref=f1e705]:
                  - button "Print ID card for UHID-00003" [ref=f1e706]
                  - button "Full profile" [ref=f1e711]
            - row [ref=f1e718] [cursor=pointer]:
              - cell [ref=f1e719]:
                - paragraph [ref=f1e720]: UHID-00002
              - cell [ref=f1e721]:
                - paragraph [ref=f1e723]: E2E1796466741749 Patient1796466741749
              - cell [ref=f1e724]:
                - generic [ref=f1e725]:
                  - paragraph [ref=f1e726]: 41y · M
                  - paragraph [ref=f1e727]: Jun 15, 1985
              - cell "9866741749" [ref=f1e728]
              - cell [ref=f1e729]:
                - paragraph [ref=f1e730]: "-"
              - cell "General" [ref=f1e731]
              - cell "Registered" [ref=f1e737]
              - cell "₹700.00 pending" [ref=f1e743]
              - cell [ref=f1e751]:
                - button "Actions" [ref=f1e752]
              - cell [ref=f1e758]:
                - generic [ref=f1e759]:
                  - button "Print ID card for UHID-00002" [ref=f1e760]
                  - button "Full profile" [ref=f1e765]
            - row [ref=f1e772] [cursor=pointer]:
              - cell [ref=f1e773]:
                - paragraph [ref=f1e774]: UHID-00001
              - cell [ref=f1e775]:
                - paragraph [ref=f1e777]: E2E1796466740936 Patient1796466740936
              - cell [ref=f1e778]:
                - generic [ref=f1e779]:
                  - paragraph [ref=f1e780]: 41y · M
                  - paragraph [ref=f1e781]: Jun 15, 1985
              - cell "9866740936" [ref=f1e782]
              - cell [ref=f1e783]:
                - paragraph [ref=f1e784]: "-"
              - cell "General" [ref=f1e785]
              - cell "Registered" [ref=f1e791]
              - cell [ref=f1e797]:
                - paragraph [ref=f1e798]: "-"
              - cell [ref=f1e799]:
                - button "Actions" [ref=f1e800]
              - cell [ref=f1e806]:
                - generic [ref=f1e807]:
                  - button "Print ID card for UHID-00001" [ref=f1e808]
                  - button "Full profile" [ref=f1e813]
            - row [ref=f1e820] [cursor=pointer]:
              - cell [ref=f1e821]:
                - paragraph [ref=f1e822]: UH-CANONICAL-1
              - cell [ref=f1e823]:
                - paragraph [ref=f1e825]: Smoke Patient
              - cell [ref=f1e826]:
                - generic [ref=f1e827]:
                  - paragraph [ref=f1e828]: 40y · F
                  - paragraph [ref=f1e829]: Mar 14, 1986
              - cell "9000000010" [ref=f1e830]
              - cell [ref=f1e831]:
                - paragraph [ref=f1e832]: "-"
              - cell "General" [ref=f1e833]
              - cell "Registered" [ref=f1e839]
              - cell [ref=f1e845]:
                - paragraph [ref=f1e846]: "-"
              - cell [ref=f1e847]:
                - button "Actions" [ref=f1e848]
              - cell [ref=f1e854]:
                - generic [ref=f1e855]:
                  - button "Print ID card for UH-CANONICAL-1" [ref=f1e856]
                  - button "Full profile" [ref=f1e861]
        - separator [ref=f1e868]
        - paragraph [ref=f1e870]: Showing 1–12 of 12 items
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e871]
```

# Test source

```ts
  1   | import { expect, type Locator, type Page } from "@playwright/test";
  2   | import axe from "axe-core";
  3   | 
  4   | declare global {
  5   |   interface Window {
  6   |     axe: typeof axe;
  7   |   }
  8   | }
  9   | 
  10  | const WCAG_2_AAA_AXE_TAGS = [
  11  |   "wcag2a",
  12  |   "wcag2aa",
  13  |   "wcag2aaa",
  14  |   "wcag21a",
  15  |   "wcag21aa",
  16  |   "wcag22aa",
  17  |   "best-practice",
  18  | ];
  19  | 
  20  | interface WcagAaaOptions {
  21  |   include?: string;
  22  | }
  23  | 
  24  | export interface AxeViolationSummary {
  25  |   id: string;
  26  |   impact?: string;
  27  |   help: string;
  28  |   helpUrl: string;
  29  |   nodes: Array<{ target: string[]; failureSummary?: string }>;
  30  | }
  31  | 
  32  | interface UiTargetGap {
  33  |   label: string;
  34  |   role: string;
  35  |   selector: string;
  36  |   width: number;
  37  |   height: number;
  38  | }
  39  | 
  40  | /** Puts axe-core into the page once; later calls on the same document reuse it. */
  41  | async function injectAxe(page: Page) {
  42  |   if (await page.evaluate(() => typeof window.axe !== "undefined")) return;
  43  |   await page.addScriptTag({ content: axe.source });
  44  | }
  45  | 
  46  | function formatAxeViolations(violations: AxeViolationSummary[]): string {
  47  |   return violations
  48  |     .map((violation) => {
  49  |       const nodes = violation.nodes
  50  |         .slice(0, 4)
  51  |         .map((node) => {
  52  |           const summary = node.failureSummary ? ` ${node.failureSummary.replace(/\s+/g, " ")}` : "";
  53  |           return `    ${node.target.join(" ")}${summary}`;
  54  |         })
  55  |         .join("\n");
  56  |       return `${violation.id} [${violation.impact ?? "unknown"}]: ${violation.help}\n${nodes}\n    ${violation.helpUrl}`;
  57  |     })
  58  |     .join("\n\n");
  59  | }
  60  | 
  61  | /** Runs only the named axe rules on the page and returns their violations, for a ratchet. */
  62  | export async function collectAxeViolations(
  63  |   page: Page,
  64  |   rules: string[],
  65  | ): Promise<AxeViolationSummary[]> {
  66  |   await injectAxe(page);
  67  |   const results = await page.evaluate(
  68  |     (ids) =>
  69  |       window.axe.run(document, {
  70  |         runOnly: { type: "rule", values: ids },
  71  |         resultTypes: ["violations"],
  72  |       }),
  73  |     rules,
  74  |   );
  75  |   return results.violations as AxeViolationSummary[];
  76  | }
  77  | 
  78  | export async function expectWcag2AaaMachineChecks(page: Page, options: WcagAaaOptions = {}) {
  79  |   await injectAxe(page);
  80  | 
  81  |   const results = await page.evaluate(
  82  |     async ({ include, tags }) => {
  83  |       const root = include ? document.querySelector(include) : document;
  84  |       return window.axe.run(root ?? document, {
  85  |         runOnly: { type: "tag", values: tags },
  86  |         resultTypes: ["violations"],
  87  |       });
  88  |     },
  89  |     { include: options.include, tags: WCAG_2_AAA_AXE_TAGS },
  90  |   );
  91  | 
  92  |   const violations = results.violations as AxeViolationSummary[];
  93  |   expect(
  94  |     violations,
  95  |     violations.length > 0
  96  |       ? `WCAG 2 AAA automated violations:\n${formatAxeViolations(violations)}`
  97  |       : "WCAG 2 AAA automated violations",
> 98  |   ).toEqual([]);
      |     ^ Error: WCAG 2 AAA automated violations:
  99  | }
  100 | 
  101 | /** The visible, enabled interactive controls under `include` that have no accessible name. */
  102 | export async function collectUnnamedControls(page: Page, include = "main") {
  103 |   return page.evaluate((selector) => {
  104 |     const root = document.querySelector(selector) ?? document;
  105 |     const candidates = [
  106 |       ...root.querySelectorAll<HTMLElement>(
  107 |         'button, a[href], input, select, textarea, [role="button"], [role="link"], [role="menuitem"]',
  108 |       ),
  109 |     ];
  110 | 
  111 |     return candidates
  112 |       .filter((el) => {
  113 |         const style = window.getComputedStyle(el);
  114 |         const rect = el.getBoundingClientRect();
  115 |         if (style.display === "none" || style.visibility === "hidden") return false;
  116 |         if (rect.width === 0 || rect.height === 0) return false;
  117 |         if (el.hasAttribute("disabled") || el.getAttribute("aria-hidden") === "true") return false;
  118 | 
  119 |         const hasName = Boolean(
  120 |           el.getAttribute("aria-label")?.trim() ||
  121 |             el.getAttribute("aria-labelledby")?.trim() ||
  122 |             el.getAttribute("title")?.trim() ||
  123 |             el.textContent?.trim(),
  124 |         );
  125 |         return !hasName;
  126 |       })
  127 |       .map((el) => ({
  128 |         role: el.getAttribute("role") ?? el.tagName.toLowerCase(),
  129 |         selector: cssPath(el),
  130 |         width: Math.round(el.getBoundingClientRect().width),
  131 |         height: Math.round(el.getBoundingClientRect().height),
  132 |       }));
  133 | 
  134 |     function cssPath(el: Element): string {
  135 |       const parts: string[] = [];
  136 |       let current: Element | null = el;
  137 |       while (current && current.nodeType === Node.ELEMENT_NODE && parts.length < 5) {
  138 |         let part = current.tagName.toLowerCase();
  139 |         if (current.id) {
  140 |           part += `#${current.id}`;
  141 |           parts.unshift(part);
  142 |           break;
  143 |         }
  144 |         const testId = current.getAttribute("data-testid");
  145 |         if (testId) part += `[data-testid="${testId}"]`;
  146 |         const parent: Element | null = current.parentElement;
  147 |         if (parent) {
  148 |           const siblings = [...parent.children].filter((sibling) => sibling.tagName === current?.tagName);
  149 |           if (siblings.length > 1) part += `:nth-of-type(${siblings.indexOf(current) + 1})`;
  150 |         }
  151 |         parts.unshift(part);
  152 |         current = parent;
  153 |       }
  154 |       return parts.join(" > ");
  155 |     }
  156 |   }, include);
  157 | }
  158 | 
  159 | /** Fails when any interactive control under `include` has no accessible name (SC 4.1.2). */
  160 | export async function expectNamedInteractiveControls(page: Page, include = "main") {
  161 |   const unnamed = await collectUnnamedControls(page, include);
  162 |   expect(unnamed, "Interactive controls must have an accessible name").toEqual([]);
  163 | }
  164 | 
  165 | /** The visible, enabled interactive controls under `include` smaller than 44x44 CSS px. */
  166 | export async function collectTargetGaps(page: Page, include = "main"): Promise<UiTargetGap[]> {
  167 |   return page.evaluate((selector) => {
  168 |     const root = document.querySelector(selector) ?? document;
  169 |     const candidates = [
  170 |       ...root.querySelectorAll<HTMLElement>(
  171 |         'button, a[href], input:not([type="hidden"]), select, textarea, [role="button"], [role="link"], [role="menuitem"], [tabindex]:not([tabindex="-1"])',
  172 |       ),
  173 |     ];
  174 | 
  175 |     return candidates
  176 |       .filter((el) => {
  177 |         const style = window.getComputedStyle(el);
  178 |         const rect = el.getBoundingClientRect();
  179 |         if (style.display === "none" || style.visibility === "hidden") return false;
  180 |         if (rect.width === 0 || rect.height === 0) return false;
  181 |         if (el.hasAttribute("disabled") || el.getAttribute("aria-disabled") === "true") return false;
  182 |         return rect.width < 44 || rect.height < 44;
  183 |       })
  184 |       .map((el) => ({
  185 |         label:
  186 |           el.getAttribute("aria-label") ??
  187 |           el.getAttribute("title") ??
  188 |           el.textContent?.trim().replace(/\s+/g, " ").slice(0, 80) ??
  189 |           "",
  190 |         role: el.getAttribute("role") ?? el.tagName.toLowerCase(),
  191 |         selector: cssPath(el),
  192 |         width: Math.round(el.getBoundingClientRect().width),
  193 |         height: Math.round(el.getBoundingClientRect().height),
  194 |       }));
  195 | 
  196 |     function cssPath(el: Element): string {
  197 |       const parts: string[] = [];
  198 |       let current: Element | null = el;
```