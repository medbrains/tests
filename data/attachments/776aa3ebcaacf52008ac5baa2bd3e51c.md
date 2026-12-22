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
            - paragraph [ref=f1e61]: E2E Super Admin mxygovwk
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
      - paragraph [ref=f1e179]: v3.36.1 · 815701a · Dec 22, 2026
  - main [ref=f1e180]:
    - navigation "Breadcrumb" [ref=f1e182]:
      - list [ref=f1e183]:
        - listitem [ref=f1e184]:
          - link "Patients" [ref=f1e185] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e186]: /
        - listitem [ref=f1e187]:
          - generic [ref=f1e188]: Register Patient
    - generic [ref=f1e190]:
      - generic [ref=f1e192]:
        - generic [ref=f1e193]:
          - generic [aria-hidden] [ref=f1e194]: Pt
          - generic [ref=f1e195]:
            - heading "Register Patient" [level=1] [ref=f1e196]
            - paragraph [ref=f1e197]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=f1e199] [cursor=pointer]
      - generic [ref=f1e206]:
        - button "Show checklist 3" [ref=f1e208] [cursor=pointer]:
          - generic [ref=f1e209]:
            - generic [ref=f1e215]: Show checklist
            - generic [ref=f1e216]: "3"
        - generic [ref=f1e223]:
          - generic [ref=f1e224]:
            - generic [ref=f1e225]:
              - heading [level=3] [ref=f1e226]:
                - text: Patient registration
                - emphasis [ref=f1e227]: — OPD
              - generic [ref=f1e228]: New patient intake
            - generic [ref=f1e229]:
              - generic [ref=f1e230]:
                - generic [ref=f1e231]: "01"
                - generic [ref=f1e232]: Required details
              - generic [ref=f1e233]:
                - generic [ref=f1e234]: Unknown / unidentified patient
                - generic [ref=f1e237]:
                  - checkbox "Unknown patient" [ref=f1e239] [cursor=pointer]
                  - generic [ref=f1e240] [cursor=pointer]:
                    - generic [ref=f1e241]: Unknown / unidentified patient — skip name and use UHID only
                    - paragraph [ref=f1e242]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
              - generic [ref=f1e243]:
                - generic [ref=f1e244]: Name
                - generic [ref=f1e247]:
                  - generic [ref=f1e249]:
                    - generic [ref=f1e250]: First name *
                    - textbox "First name" [ref=f1e252]
                  - generic [ref=f1e254]:
                    - generic [ref=f1e255]: Last name
                    - textbox "Last name" [ref=f1e257]
              - generic [ref=f1e258]:
                - generic [ref=f1e259]: Sex · age
                - generic [ref=f1e262]:
                  - generic [ref=f1e264]:
                    - generic [ref=f1e265]: Sex *
                    - combobox "Sex" [ref=f1e267] [cursor=pointer]
                  - generic [ref=f1e269]:
                    - generic [ref=f1e270]: Age (years) *
                    - generic [ref=f1e271]:
                      - textbox "Age (years)" [ref=f1e272]:
                        - /placeholder: Age in years
                      - generic [ref=f1e274]:
                        - button [aria-hidden] [ref=f1e275] [cursor=pointer]
                        - button [aria-hidden] [ref=f1e278] [cursor=pointer]
                  - generic [ref=f1e282]:
                    - generic [ref=f1e283]: Or date of birth
                    - button "Or date of birth" [ref=f1e288] [cursor=pointer]: Select exact date of birth
                  - paragraph [ref=f1e290]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
              - generic [ref=f1e291]:
                - generic [ref=f1e292]: Phone
                - generic [ref=f1e293]:
                  - generic [ref=f1e294]:
                    - generic [ref=f1e295]: Phone *
                    - generic [ref=f1e297]:
                      - generic [ref=f1e298]:
                        - combobox "Primary phone country" [ref=f1e301]: IN +91
                        - textbox "Phone (primary) Phone Primary" [ref=f1e304]:
                          - /placeholder: xxxxxxxxxx
                      - paragraph [ref=f1e305]: India +91
                  - generic [ref=f1e307]:
                    - checkbox "Has no phone" [ref=f1e309] [cursor=pointer]
                    - generic [ref=f1e310] [cursor=pointer]:
                      - generic [ref=f1e311]: Has no phone
                      - paragraph [ref=f1e312]: Many elderly patients have none; the record says so rather than a made-up number.
              - generic [ref=f1e313]:
                - generic [ref=f1e314]: Visit
                - generic [ref=f1e317]:
                  - generic [ref=f1e319]:
                    - generic [ref=f1e320]: Department *
                    - combobox "Department" [ref=f1e322]
                  - generic [ref=f1e324]:
                    - generic [ref=f1e325]: Doctor
                    - combobox "Doctor" [ref=f1e327]
                  - generic [ref=f1e328]:
                    - generic [ref=f1e330]:
                      - checkbox "Send to OPD queue" [checked] [ref=f1e332] [cursor=pointer]
                      - generic [ref=f1e333] [cursor=pointer]: Send to OPD queue after registration
                    - generic [ref=f1e336]:
                      - checkbox "Open OPD after registration" [ref=f1e338] [cursor=pointer]
                      - generic [ref=f1e339] [cursor=pointer]: Open OPD visit after queue entry
            - generic [ref=f1e341]:
              - generic [ref=f1e342]:
                - generic [ref=f1e343]: "02"
                - generic [ref=f1e344]: More details (optional)
              - generic [ref=f1e345]:
                - generic [ref=f1e346]: Prefix · middle name
                - generic [ref=f1e349]:
                  - combobox "Prefix" [ref=f1e353]
                  - textbox "Middle name" [ref=f1e357]:
                    - /placeholder: Middle
              - generic [ref=f1e358]:
                - generic [ref=f1e359]: Name in own script
                - generic [ref=f1e362]:
                  - generic [ref=f1e364]:
                    - generic [ref=f1e365]: Script
                    - combobox "Script" [ref=f1e367] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                  - generic [ref=f1e369]:
                    - generic [ref=f1e370]: Name in the patient's script
                    - paragraph [ref=f1e371]: Optional. Search finds the patient from either spelling.
                    - textbox "Name in the patient's script" [ref=f1e373]
              - generic [ref=f1e374]:
                - generic [ref=f1e375]: Blood group
                - combobox "Blood group" [ref=f1e379] [cursor=pointer]
              - generic [ref=f1e380]:
                - generic [ref=f1e381]: Second phone
                - generic [ref=f1e384]:
                  - generic [ref=f1e385]:
                    - combobox "Alternate phone country" [ref=f1e388]: IN +91
                    - textbox "Phone (alternate) Phone Alternate" [ref=f1e391]:
                      - /placeholder: Alternate phone
                  - paragraph [ref=f1e392]: India +91
            - generic [ref=f1e393]:
              - generic [ref=f1e394]:
                - generic [ref=f1e395]: "04"
                - generic [ref=f1e396]: Registration context
              - generic [ref=f1e397]:
                - generic [ref=f1e398]: Patient type · source
                - generic [ref=f1e399]:
                  - generic [ref=f1e401]:
                    - generic [ref=f1e404]:
                      - combobox "Registration type" [ref=f1e405] [cursor=pointer]: New
                      - button [aria-hidden] [ref=f1e406] [cursor=pointer]
                    - generic [ref=f1e411]:
                      - combobox "Registration source" [ref=f1e412] [cursor=pointer]: Walk-in
                      - button [aria-hidden] [ref=f1e413] [cursor=pointer]
                  - generic [ref=f1e416]:
                    - generic [ref=f1e417]: Came through campaign
                    - combobox "Came through campaign" [ref=f1e419]
              - generic [ref=f1e420]:
                - generic [ref=f1e421]: Camp reference
                - generic [ref=f1e424]:
                  - combobox "Camp reference" [ref=f1e428]
                  - combobox "Camp name" [ref=f1e432]
            - generic [ref=f1e433]:
              - generic [ref=f1e434]:
                - generic [ref=f1e435]: "05"
                - generic [ref=f1e436]: Clinical ownership
              - generic [ref=f1e437]:
                - generic [ref=f1e438]: Clinical unit
                - textbox "Clinical unit" [ref=f1e442]:
                  - /placeholder: Unit
              - generic [ref=f1e443]:
                - generic [ref=f1e444]: Provisional diagnosis
                - generic [ref=f1e447]:
                  - textbox "Initial diagnosis" [ref=f1e451]:
                    - /placeholder: Clinical impression at registration
                  - combobox "ICD-11 code" [ref=f1e455]
            - generic [ref=f1e456]:
              - generic [ref=f1e457]:
                - generic [ref=f1e458]: "06"
                - generic [ref=f1e459]: Allergy status
              - generic [ref=f1e460]:
                - generic [ref=f1e461]: Allergy state*
                - combobox "Allergy status" [ref=f1e465] [cursor=pointer]: Not asked yet
            - generic [ref=f1e466]:
              - generic [ref=f1e467]: Save now creates a minimum-fields patient; Register complete saves the full record.
              - generic [ref=f1e468]:
                - button "Cancel" [ref=f1e469] [cursor=pointer]
                - button "Save now" [ref=f1e472] [cursor=pointer]
                - button "Next" [ref=f1e475] [cursor=pointer]
          - generic [ref=f1e480]:
            - button "1 Intake" [ref=f1e481]:
              - generic [ref=f1e482]: "1"
              - generic [ref=f1e485]: Intake
            - button "2 Contact & identity" [ref=f1e488]:
              - generic [ref=f1e489]: "2"
              - generic [ref=f1e492]: Contact & identity
            - button "3 Family · address · safety" [ref=f1e495]:
              - generic [ref=f1e496]: "3"
              - generic [ref=f1e499]: Family · address · safety
            - button "4 Prefs & billing" [ref=f1e502]:
              - generic [ref=f1e503]: "4"
              - generic [ref=f1e506]: Prefs & billing
            - button "5 Review" [ref=f1e509]:
              - generic [ref=f1e510]: "5"
              - generic [ref=f1e513]: Review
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