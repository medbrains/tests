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
    ._text_1rxey_54 Fix any of the following: Element has insufficient color contrast of 5.4 (foreground color: #8e949b, background color: #1c1f23, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 7:1
    https://dequeuniversity.com/rules/axe/4.11/color-contrast-enhanced?application=axeAPI

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 54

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
+               "bgColor": "#1c1f23",
+               "colorParse": undefined,
+               "contrastRatio": 5.4,
+               "expectedContrastRatio": "7:1",
+               "fgColor": "#8e949b",
+               "fontSize": "9.0pt (12px)",
+               "fontWeight": "normal",
+               "messageKey": null,
+               "shadowColor": undefined,
+             },
+             "id": "color-contrast-enhanced",
+             "impact": "serious",
+             "message": "Element has insufficient color contrast of 5.4 (foreground color: #8e949b, background color: #1c1f23, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 7:1",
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
+   Element has insufficient color contrast of 5.4 (foreground color: #8e949b, background color: #1c1f23, font size: 9.0pt (12px), font weight: normal). Expected contrast ratio of 7:1",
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
+       "wcag2aaa",
+       "wcag146",
+       "ACT",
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
            - paragraph [ref=f1e60]: E2E Super Admin mxbomb7j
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
      - paragraph [ref=f1e178]: v3.35.8 · e05b055 · Dec 6, 2026
  - main [ref=f1e179]:
    - navigation "Breadcrumb" [ref=f1e181]:
      - list [ref=f1e182]:
        - listitem [ref=f1e183]:
          - generic [ref=f1e184]: Patients
    - status "Loading page" [ref=f1e185]:
      - generic [aria-hidden] [ref=f1e190]: MedBrains
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e191]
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