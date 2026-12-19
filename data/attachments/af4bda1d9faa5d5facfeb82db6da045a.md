# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/payments-guard.spec.ts >> Razorpay refuses the order: the reason is shown, no checkout opens, nothing posts
- Location: e2e/journeys/payments-guard.spec.ts:46:1

# Error details

```
Error: invoice detail: WCAG 2.2 AA violations
[
  {
    "id": "aria-prohibited-attr",
    "impact": "serious",
    "help": "Elements must only use permitted ARIA attributes",
    "nodes": [
      {
        "target": ":root",
        "html": "<div class=\"m_18320242 mantine-Skeleton-root\" data-visible=\"true\" data-animate=\"true\" aria-label=\"Reading payment links\" style=\"--skeleton-height: calc(5rem * v",
        "why": "aria-label attribute cannot be used on a div with no valid role attribute."
      }
    ]
  }
]

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 14

- Array []
+ Array [
+   Object {
+     "help": "Elements must only use permitted ARIA attributes",
+     "id": "aria-prohibited-attr",
+     "impact": "serious",
+     "nodes": Array [
+       Object {
+         "html": "<div class=\"m_18320242 mantine-Skeleton-root\" data-visible=\"true\" data-animate=\"true\" aria-label=\"Reading payment links\" style=\"--skeleton-height: calc(5rem * v",
+         "target": ":root",
+         "why": "aria-label attribute cannot be used on a div with no valid role attribute.",
+       },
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
          - generic [ref=f1e58]: K
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: Kaya Cashier
            - paragraph [ref=f1e62]: billing clerk
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Billing & Finance" [level=2] [ref=f1e72]
        - link "All apps" [ref=f1e73] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e81]
      - generic [ref=f1e82]:
        - link [ref=f1e83] [cursor=pointer]:
          - /url: /billing
          - generic [aria-hidden] [ref=f1e86]: Bil
          - generic [ref=f1e87]: Billing
          - button "Add to favourites" [ref=f1e89]
        - link [ref=f1e93] [cursor=pointer]:
          - /url: /billing/doctor-payouts
          - generic [aria-hidden] [ref=f1e96]: DPy
          - generic [ref=f1e97]: Doctor Payouts
          - button "Add to favourites" [ref=f1e99]
        - link [ref=f1e103] [cursor=pointer]:
          - /url: /insurance
          - generic [aria-hidden] [ref=f1e106]: Ins
          - generic [ref=f1e107]: Insurance & TPA
          - button "Add to favourites" [ref=f1e109]
    - generic [ref=f1e113]:
      - separator
      - button "Collapse" [ref=f1e115] [cursor=pointer]:
        - paragraph [ref=f1e120]: Collapse
      - paragraph [ref=f1e122]: v3.36.1 · 43b8f32 · Dec 19, 2026
  - main [ref=f1e123]:
    - navigation "Breadcrumb" [ref=f1e125]:
      - list [ref=f1e126]:
        - listitem [ref=f1e127]:
          - link "Billing" [ref=f1e128] [cursor=pointer]:
            - /url: /billing
          - generic [aria-hidden] [ref=f1e129]: /
        - listitem [ref=f1e130]:
          - link "Invoice" [ref=f1e131] [cursor=pointer]:
            - /url: /billing/invoices
          - generic [aria-hidden] [ref=f1e132]: /
        - listitem [ref=f1e133]:
          - generic [ref=f1e134]: Record
    - generic [ref=f1e136]:
      - generic [ref=f1e138]:
        - generic [ref=f1e139]:
          - generic [aria-hidden] [ref=f1e140]: Bil
          - generic [ref=f1e141]:
            - heading "Invoice detail" [level=1] [ref=f1e142]
            - paragraph [ref=f1e143]: Charges, discounts, copay, payments, receipts, and audit context.
        - button "Back to Billing" [ref=f1e145] [cursor=pointer]
      - generic [ref=f1e148]:
        - generic [ref=f1e150]:
          - generic [ref=f1e151]:
            - generic [ref=f1e152]:
              - generic [aria-hidden] [ref=f1e153]: EP
              - generic [ref=f1e154]:
                - generic [ref=f1e155]: E2E1797667556789 Patient1797667556789
                - generic [ref=f1e156]: UHID-00009 · 41y · male
            - button "₹500.00 due · Collect" [ref=f1e159] [cursor=pointer]
          - generic [ref=f1e168]:
            - generic [ref=f1e169]:
              - button "Patient" [ref=f1e171] [cursor=pointer]
              - button "Billing" [ref=f1e179] [cursor=pointer]
            - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e187]': 2/2 ready
          - generic [ref=f1e190]:
            - generic [ref=f1e191]:
              - generic [ref=f1e192]:
                - paragraph [ref=f1e193]: INV-000018
                - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e194]': Issued
              - generic [ref=f1e197]:
                - paragraph [ref=f1e198]: "Total: ₹500.00"
                - paragraph [ref=f1e199]: "Paid: ₹0.00"
                - paragraph [ref=f1e200]: "Balance: ₹500.00"
              - button "Actions" [ref=f1e201] [cursor=pointer]
            - generic [ref=f1e207]:
              - button "Print packet" [ref=f1e208] [cursor=pointer]
              - button "PDF" [ref=f1e216] [cursor=pointer]
              - generic [ref=f1e226]:
                - paragraph [ref=f1e227]: Print
                - button "GST bill" [ref=f1e228] [cursor=pointer]
                - button "Estimate" [ref=f1e236] [cursor=pointer]
                - button "IPD final bill" [ref=f1e244] [cursor=pointer]
                - button "OPD bill" [ref=f1e252] [cursor=pointer]
              - button "Collect" [ref=f1e260] [cursor=pointer]
        - generic [ref=f1e269]:
          - generic [ref=f1e271]:
            - generic [ref=f1e274]:
              - paragraph [ref=f1e275]: Invoice summary
              - generic [ref=f1e276]:
                - generic [ref=f1e277]: Customer copy · Billing A4 / receipt counter
                - generic [ref=f1e279]: Office copy · Billing A4 / accounts printer
            - generic [ref=f1e282]:
              - paragraph [ref=f1e284]: Items
              - table [ref=f1e285]:
                - rowgroup [ref=f1e286]:
                  - row [ref=f1e287]:
                    - columnheader "Description" [ref=f1e288]
                    - columnheader "Qty" [ref=f1e289]
                    - columnheader "Price" [ref=f1e290]
                    - columnheader "Tax" [ref=f1e291]
                    - columnheader "Total" [ref=f1e292]
                - rowgroup [ref=f1e293]:
                  - row [ref=f1e294]:
                    - cell "Consultation" [ref=f1e295]
                    - cell "1" [ref=f1e296]
                    - cell "₹500.00" [ref=f1e297]
                    - cell "0%" [ref=f1e298]
                    - cell "₹500.00" [ref=f1e299]
            - generic [ref=f1e301]:
              - generic [ref=f1e302]:
                - paragraph [ref=f1e303]: Payments
                - button "Collect" [ref=f1e304] [cursor=pointer]
              - table [ref=f1e312]:
                - rowgroup [ref=f1e313]:
                  - row [ref=f1e314]:
                    - columnheader "Amount" [ref=f1e315]
                    - columnheader "Mode" [ref=f1e316]
                    - columnheader "Reference" [ref=f1e317]
                    - columnheader "Date" [ref=f1e318]
                    - columnheader [ref=f1e319]
                    - columnheader [ref=f1e320]
                - rowgroup
            - generic [ref=f1e322]:
              - paragraph [ref=f1e324]: Discounts
              - paragraph [ref=f1e325]: No discounts applied
          - generic [ref=f1e328]:
            - generic [ref=f1e329]:
              - paragraph [ref=f1e330]: Billing workspace
              - paragraph [ref=f1e331]: INV-000018
            - generic [ref=f1e332]:
              - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e333]': Issued
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e336]': Balance due
            - separator [ref=f1e339]
            - generic [ref=f1e340]:
              - generic [ref=f1e341]:
                - paragraph [ref=f1e342]: Total
                - paragraph [ref=f1e343]: ₹500.00
              - generic [ref=f1e344]:
                - paragraph [ref=f1e345]: Paid
                - paragraph [ref=f1e346]: ₹0.00
              - generic [ref=f1e347]:
                - paragraph [ref=f1e348]: Balance
                - paragraph [ref=f1e349]: ₹500.00
            - separator [ref=f1e350]
            - generic [ref=f1e351]:
              - paragraph [ref=f1e352]: Navigate
              - link "Summary" [ref=f1e353] [cursor=pointer]:
                - /url: "#billing-summary"
              - link "Items" [ref=f1e360] [cursor=pointer]:
                - /url: "#billing-items"
              - link "Payments" [ref=f1e367] [cursor=pointer]:
                - /url: "#billing-payments"
              - link "Discounts" [ref=f1e373] [cursor=pointer]:
                - /url: "#billing-discounts"
            - separator [ref=f1e382]
            - generic [ref=f1e383]:
              - paragraph [ref=f1e384]: Actions
              - button "Payer split" [ref=f1e385] [cursor=pointer]
              - button "Patient Ledger" [ref=f1e392] [cursor=pointer]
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
     |                                                                                         ^ Error: invoice detail: WCAG 2.2 AA violations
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