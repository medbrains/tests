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
color-contrast [serious]: Elements must meet minimum color contrast ratio thresholds
    ._text_1rxey_54 Fix any of the following: Element has insufficient color contrast of 1.71 (foreground color: #b4b9c2, background color: #eceff5, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 4.5:1
    https://dequeuniversity.com/rules/axe/4.11/color-contrast?application=axeAPI

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 60

- Array []
+ Array [
+   Object {
+     "description": "Ensure the contrast between foreground and background colors meets WCAG 2 AA minimum contrast ratio thresholds",
+     "help": "Elements must meet minimum color contrast ratio thresholds",
+     "helpUrl": "https://dequeuniversity.com/rules/axe/4.11/color-contrast?application=axeAPI",
+     "id": "color-contrast",
+     "impact": "serious",
+     "nodes": Array [
+       Object {
+         "all": Array [],
+         "any": Array [
+           Object {
+             "data": Object {
+               "bgColor": "#eceff5",
+               "colorParse": undefined,
+               "contrastRatio": 1.71,
+               "expectedContrastRatio": "4.5:1",
+               "fgColor": "#b4b9c2",
+               "fontSize": "9.0pt (12px)",
+               "fontWeight": "normal",
+               "messageKey": null,
+               "shadowColor": undefined,
+             },
+             "id": "color-contrast",
+             "impact": "serious",
+             "message": "Element has insufficient color contrast of 1.71 (foreground color: #b4b9c2, background color: #eceff5, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 4.5:1",
+             "relatedNodes": Array [
+               Object {
+                 "html": "<div class=\"_wrapper_1rxey_1 m_4451eb3a mantine-Center-root\" role=\"status\" aria-label=\"Loading page\" style=\"height: 100vh;\">",
+                 "target": Array [
+                   "._wrapper_1rxey_1",
+                 ],
+               },
+             ],
+           },
+         ],
+         "failureSummary": "Fix any of the following:
+   Element has insufficient color contrast of 1.71 (foreground color: #b4b9c2, background color: #eceff5, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 4.5:1",
+         "html": "<span class=\"_text_1rxey_54\" aria-hidden=\"true\">MedBrains</span>",
+         "impact": "serious",
+         "none": Array [],
+         "target": Array [
+           "._text_1rxey_54",
+         ],
+       },
+     ],
+     "tags": Array [
+       "cat.color",
+       "wcag2aa",
+       "wcag143",
+       "TTv5",
+       "TT13.c",
+       "EN-301-549",
+       "EN-9.1.4.3",
+       "ACT",
+       "RGAAv4",
+       "RGAA-3.2.1",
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
            - paragraph [ref=f1e61]: E2E Super Admin mxu43010
            - paragraph [ref=f1e62]: super admin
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
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e119]: Imm
          - generic [ref=f1e120]: Immunisation clinic
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e129]: FO
          - generic [ref=f1e130]: Front Office
          - button "Add to favourites" [ref=f1e132]
        - link [ref=f1e136] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e139]: Cns
          - generic [ref=f1e140]: Consent Management
          - button "Add to favourites" [ref=f1e142]
        - link [ref=f1e146] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e152]: Queues
          - button "Add to favourites" [ref=f1e154]
        - link [ref=f1e158] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e164]: Import history
          - button "Add to favourites" [ref=f1e166]
    - generic [ref=f1e170]:
      - separator
      - button "Collapse" [ref=f1e172] [cursor=pointer]:
        - paragraph [ref=f1e177]: Collapse
      - paragraph [ref=f1e179]: v3.36.1 · 43b8f32 · Dec 19, 2026
  - main [ref=f1e180]:
    - navigation "Breadcrumb" [ref=f1e182]:
      - list [ref=f1e183]:
        - listitem [ref=f1e184]:
          - generic [ref=f1e185]: Patients
    - generic [ref=f1e187]:
      - generic [ref=f1e190]:
        - generic [aria-hidden] [ref=f1e191]: Pt
        - generic [ref=f1e192]:
          - heading "Patients" [level=1] [ref=f1e193]
          - paragraph [ref=f1e194]: Registration & records
      - generic [ref=f1e196]:
        - generic [ref=f1e197]:
          - paragraph [ref=f1e198]: Patient directory
          - generic [ref=f1e199]: 9 records
        - generic [ref=f1e201]:
          - generic [ref=f1e202]:
            - combobox "Search by" [ref=f1e205] [cursor=pointer]: All
            - textbox "Search patients by name, phone, UHID or Aadhaar" [ref=f1e212]:
              - /placeholder: Search by name, phone, UHID or Aadhaar
          - button "Register Patient" [ref=f1e213] [cursor=pointer]
      - generic [ref=f1e220]:
        - table [ref=f1e222]:
          - rowgroup [ref=f1e223]:
            - row [ref=f1e224]:
              - columnheader [ref=f1e225] [cursor=pointer]:
                - button "Sort by UHID" [ref=f1e226]:
                  - generic [ref=f1e227]: UHID
              - columnheader [ref=f1e231] [cursor=pointer]:
                - button "Sort by Name" [ref=f1e232]:
                  - generic [ref=f1e233]: Name
              - columnheader "Age / sex" [ref=f1e237]
              - columnheader [ref=f1e239] [cursor=pointer]:
                - button "Sort by Phone" [ref=f1e240]:
                  - generic [ref=f1e241]: Phone
              - columnheader [ref=f1e245] [cursor=pointer]:
                - button "Sort by Blood Group" [ref=f1e246]:
                  - generic [ref=f1e247]: Blood Group
              - columnheader [ref=f1e251] [cursor=pointer]:
                - button "Sort by Category" [ref=f1e252]:
                  - generic [ref=f1e253]: Category
              - columnheader [ref=f1e257] [cursor=pointer]:
                - button "Sort by Status" [ref=f1e258]:
                  - generic [ref=f1e259]: Status
              - columnheader "Payment" [ref=f1e263]
              - columnheader "Next Actions" [ref=f1e265]
              - columnheader [ref=f1e267]
          - rowgroup [ref=f1e268]:
            - row [ref=f1e269] [cursor=pointer]:
              - cell [ref=f1e270]:
                - paragraph [ref=f1e271]: UHID-00009
              - cell [ref=f1e272]:
                - paragraph [ref=f1e274]: E2E1797667177692 Patient1797667177692
              - cell [ref=f1e275]:
                - generic [ref=f1e276]:
                  - paragraph [ref=f1e277]: 41y · M
                  - paragraph [ref=f1e278]: Jun 15, 1985
              - cell "9867177692" [ref=f1e279]
              - cell [ref=f1e280]:
                - paragraph [ref=f1e281]: "-"
              - cell "General" [ref=f1e282]
              - cell "Registered" [ref=f1e288]
              - cell "₹300.00 pending" [ref=f1e294]
              - cell [ref=f1e302]:
                - button "Actions" [ref=f1e303]
              - cell [ref=f1e309]:
                - generic [ref=f1e310]:
                  - button "Print ID card for UHID-00009" [ref=f1e311]
                  - button "Full profile" [ref=f1e316]
            - row [ref=f1e323] [cursor=pointer]:
              - cell [ref=f1e324]:
                - paragraph [ref=f1e325]: UHID-00008
              - cell [ref=f1e326]:
                - paragraph [ref=f1e328]: E2E1797667122398 Patient1797667122398
              - cell [ref=f1e329]:
                - generic [ref=f1e330]:
                  - paragraph [ref=f1e331]: 41y · M
                  - paragraph [ref=f1e332]: Jun 15, 1985
              - cell "9867122398" [ref=f1e333]
              - cell [ref=f1e334]:
                - paragraph [ref=f1e335]: "-"
              - cell "General" [ref=f1e336]
              - cell "Registered" [ref=f1e342]
              - cell "₹1,000.00 pending" [ref=f1e348]
              - cell [ref=f1e356]:
                - button "Actions" [ref=f1e357]
              - cell [ref=f1e363]:
                - generic [ref=f1e364]:
                  - button "Print ID card for UHID-00008" [ref=f1e365]
                  - button "Full profile" [ref=f1e370]
            - row [ref=f1e377] [cursor=pointer]:
              - cell [ref=f1e378]:
                - paragraph [ref=f1e379]: UHID-00007
              - cell [ref=f1e380]:
                - paragraph [ref=f1e382]: E2E1797667055371 Patient1797667055371
              - cell [ref=f1e383]:
                - generic [ref=f1e384]:
                  - paragraph [ref=f1e385]: 41y · M
                  - paragraph [ref=f1e386]: Jun 15, 1985
              - cell "9867055371" [ref=f1e387]
              - cell [ref=f1e388]:
                - paragraph [ref=f1e389]: "-"
              - cell "General" [ref=f1e390]
              - cell "Registered" [ref=f1e396]
              - cell [ref=f1e402]:
                - paragraph [ref=f1e403]: "-"
              - cell [ref=f1e404]:
                - button "Actions" [ref=f1e405]
              - cell [ref=f1e411]:
                - generic [ref=f1e412]:
                  - button "Print ID card for UHID-00007" [ref=f1e413]
                  - button "Full profile" [ref=f1e418]
            - row [ref=f1e425] [cursor=pointer]:
              - cell [ref=f1e426]:
                - paragraph [ref=f1e427]: UHID-00006
              - cell [ref=f1e428]:
                - paragraph [ref=f1e430]: E2E1797667051681 Patient1797667051681
              - cell [ref=f1e431]:
                - generic [ref=f1e432]:
                  - paragraph [ref=f1e433]: 41y · M
                  - paragraph [ref=f1e434]: Jun 15, 1985
              - cell "9867051681" [ref=f1e435]
              - cell [ref=f1e436]:
                - paragraph [ref=f1e437]: "-"
              - cell "General" [ref=f1e438]
              - cell "Registered" [ref=f1e444]
              - cell [ref=f1e450]:
                - paragraph [ref=f1e451]: "-"
              - cell [ref=f1e452]:
                - button "Actions" [ref=f1e453]
              - cell [ref=f1e459]:
                - generic [ref=f1e460]:
                  - button "Print ID card for UHID-00006" [ref=f1e461]
                  - button "Full profile" [ref=f1e466]
            - row [ref=f1e473] [cursor=pointer]:
              - cell [ref=f1e474]:
                - paragraph [ref=f1e475]: UHID-00005
              - cell [ref=f1e476]:
                - paragraph [ref=f1e478]: E2E1797667048307 Patient1797667048307
              - cell [ref=f1e479]:
                - generic [ref=f1e480]:
                  - paragraph [ref=f1e481]: 41y · M
                  - paragraph [ref=f1e482]: Jun 15, 1985
              - cell "9867048307" [ref=f1e483]
              - cell [ref=f1e484]:
                - paragraph [ref=f1e485]: "-"
              - cell "General" [ref=f1e486]
              - cell "Registered" [ref=f1e492]
              - cell [ref=f1e498]:
                - paragraph [ref=f1e499]: "-"
              - cell [ref=f1e500]:
                - button "Actions" [ref=f1e501]
              - cell [ref=f1e507]:
                - generic [ref=f1e508]:
                  - button "Print ID card for UHID-00005" [ref=f1e509]
                  - button "Full profile" [ref=f1e514]
            - row [ref=f1e521] [cursor=pointer]:
              - cell [ref=f1e522]:
                - paragraph [ref=f1e523]: UHID-00004
              - cell [ref=f1e524]:
                - paragraph [ref=f1e526]: E2E1797666651372 Patient1797666651372
              - cell [ref=f1e527]:
                - generic [ref=f1e528]:
                  - paragraph [ref=f1e529]: 41y · M
                  - paragraph [ref=f1e530]: Jun 15, 1985
              - cell "9866651372" [ref=f1e531]
              - cell [ref=f1e532]:
                - paragraph [ref=f1e533]: "-"
              - cell "General" [ref=f1e534]
              - cell "Registered" [ref=f1e540]
              - cell [ref=f1e546]:
                - paragraph [ref=f1e547]: "-"
              - cell [ref=f1e548]:
                - button "Actions" [ref=f1e549]
              - cell [ref=f1e555]:
                - generic [ref=f1e556]:
                  - button "Print ID card for UHID-00004" [ref=f1e557]
                  - button "Full profile" [ref=f1e562]
            - row [ref=f1e569] [cursor=pointer]:
              - cell [ref=f1e570]:
                - paragraph [ref=f1e571]: UHID-00003
              - cell [ref=f1e572]:
                - paragraph [ref=f1e574]: E2E1797666528967 Patient1797666528967
              - cell [ref=f1e575]:
                - generic [ref=f1e576]:
                  - paragraph [ref=f1e577]: 41y · M
                  - paragraph [ref=f1e578]: Jun 15, 1985
              - cell "9866528967" [ref=f1e579]
              - cell [ref=f1e580]:
                - paragraph [ref=f1e581]: "-"
              - cell "General" [ref=f1e582]
              - cell "Registered" [ref=f1e588]
              - cell [ref=f1e594]:
                - paragraph [ref=f1e595]: "-"
              - cell [ref=f1e596]:
                - button "Actions" [ref=f1e597]
              - cell [ref=f1e603]:
                - generic [ref=f1e604]:
                  - button "Print ID card for UHID-00003" [ref=f1e605]
                  - button "Full profile" [ref=f1e610]
            - row [ref=f1e617] [cursor=pointer]:
              - cell [ref=f1e618]:
                - paragraph [ref=f1e619]: UHID-00002
              - cell [ref=f1e620]:
                - paragraph [ref=f1e622]: E2E1797666494815 Patient1797666494815
              - cell [ref=f1e623]:
                - generic [ref=f1e624]:
                  - paragraph [ref=f1e625]: 41y · M
                  - paragraph [ref=f1e626]: Jun 15, 1985
              - cell "9866494815" [ref=f1e627]
              - cell [ref=f1e628]:
                - paragraph [ref=f1e629]: "-"
              - cell "General" [ref=f1e630]
              - cell "Registered" [ref=f1e636]
              - cell "₹4,500.00 pending" [ref=f1e642]
              - cell [ref=f1e650]:
                - button "Actions" [ref=f1e651]
              - cell [ref=f1e657]:
                - generic [ref=f1e658]:
                  - button "Print ID card for UHID-00002" [ref=f1e659]
                  - button "Full profile" [ref=f1e664]
            - row [ref=f1e671] [cursor=pointer]:
              - cell [ref=f1e672]:
                - paragraph [ref=f1e673]: UHID-00001
              - cell [ref=f1e674]:
                - paragraph [ref=f1e676]: Smoke Patient
              - cell [ref=f1e677]:
                - generic [ref=f1e678]:
                  - paragraph [ref=f1e679]: 36y · M
                  - paragraph [ref=f1e680]: Jan 01, 1990
              - cell "9000000010" [ref=f1e681]
              - cell [ref=f1e682]:
                - paragraph [ref=f1e683]: "-"
              - cell "General" [ref=f1e684]
              - cell "Registered" [ref=f1e690]
              - cell [ref=f1e696]:
                - paragraph [ref=f1e697]: "-"
              - cell [ref=f1e698]:
                - button "Actions" [ref=f1e699]
              - cell [ref=f1e705]:
                - generic [ref=f1e706]:
                  - button "Print ID card for UHID-00001" [ref=f1e707]
                  - button "Full profile" [ref=f1e712]
        - separator [ref=f1e719]
        - paragraph [ref=f1e721]: Showing 1–9 of 9 items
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