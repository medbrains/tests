# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/payment-links.spec.ts >> a link from the drawer, part paid by the patient, the rest in cash, then closed
- Location: e2e/journeys/payment-links.spec.ts:41:1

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
        "target": ".m_18320242",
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
+         "target": ".m_18320242",
+         "why": "aria-label attribute cannot be used on a div with no valid role attribute.",
+       },
+     ],
+   },
+ ]
```

# Page snapshot

```yaml
- generic [ref=f2e3]:
  - banner [ref=f2e4]:
    - generic [ref=f2e5]:
      - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f2e10]:
        - separator [ref=f2e11]
        - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
          - generic [ref=f2e13]:
            - paragraph [ref=f2e19]: Search...
            - generic [ref=f2e20]: ⌘K
        - button "Help" [ref=f2e21] [cursor=pointer]
        - button "Notes" [ref=f2e26] [cursor=pointer]
        - button "Notifications" [ref=f2e32] [cursor=pointer]
        - generic [ref=f2e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f2e48] [cursor=pointer]
        - separator [ref=f2e56]
        - generic [ref=f2e57] [cursor=pointer]:
          - generic [ref=f2e58]: "Y"
          - generic [ref=f2e60]:
            - paragraph [ref=f2e61]: Yalu Cashier
            - paragraph [ref=f2e62]: billing clerk
  - navigation [ref=f2e63]:
    - generic [ref=f2e66]:
      - generic [ref=f2e67]:
        - heading "Billing & Finance" [level=2] [ref=f2e72]
        - link "All apps" [ref=f2e73] [cursor=pointer]:
          - /url: /home
        - separator [ref=f2e81]
      - generic [ref=f2e82]:
        - link [ref=f2e83] [cursor=pointer]:
          - /url: /billing
          - generic [aria-hidden] [ref=f2e86]: Bil
          - generic [ref=f2e87]: Billing
          - button "Add to favourites" [ref=f2e89]
        - link [ref=f2e93] [cursor=pointer]:
          - /url: /billing/doctor-payouts
          - generic [aria-hidden] [ref=f2e96]: DPy
          - generic [ref=f2e97]: Doctor Payouts
          - button "Add to favourites" [ref=f2e99]
        - link [ref=f2e103] [cursor=pointer]:
          - /url: /insurance
          - generic [aria-hidden] [ref=f2e106]: Ins
          - generic [ref=f2e107]: Insurance & TPA
          - button "Add to favourites" [ref=f2e109]
    - generic [ref=f2e113]:
      - separator
      - button "Collapse" [ref=f2e115] [cursor=pointer]:
        - paragraph [ref=f2e120]: Collapse
      - paragraph [ref=f2e122]: v3.36.0 · e738499 · Dec 11, 2026
  - main [ref=f2e123]:
    - navigation "Breadcrumb" [ref=f2e125]:
      - list [ref=f2e126]:
        - listitem [ref=f2e127]:
          - link "Billing" [ref=f2e128] [cursor=pointer]:
            - /url: /billing
          - generic [aria-hidden] [ref=f2e129]: /
        - listitem [ref=f2e130]:
          - link "Invoice" [ref=f2e131] [cursor=pointer]:
            - /url: /billing/invoices
          - generic [aria-hidden] [ref=f2e132]: /
        - listitem [ref=f2e133]:
          - generic [ref=f2e134]: Record
    - generic [ref=f2e136]:
      - generic [ref=f2e138]:
        - generic [ref=f2e139]:
          - generic [aria-hidden] [ref=f2e140]: Bil
          - generic [ref=f2e141]:
            - heading "Invoice detail" [level=1] [ref=f2e142]
            - paragraph [ref=f2e143]: Charges, discounts, copay, payments, receipts, and audit context.
        - button "Back to Billing" [ref=f2e145] [cursor=pointer]
      - generic [ref=f2e148]:
        - generic [ref=f2e150]:
          - generic [ref=f2e151]:
            - generic [ref=f2e152]:
              - generic [aria-hidden] [ref=f2e153]: EP
              - generic [ref=f2e154]:
                - generic [ref=f2e155]: E2E1796983754819 Patient1796983754819
                - generic [ref=f2e156]: UHID-00010 · 41y · male
            - button "₹600.00 due · Collect" [ref=f2e159] [cursor=pointer]
          - generic [ref=f2e168]:
            - generic [ref=f2e169]:
              - button "Patient" [ref=f2e171] [cursor=pointer]
              - button "Billing" [ref=f2e179] [cursor=pointer]
            - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f2e187]': 2/2 ready
          - generic [ref=f2e190]:
            - generic [ref=f2e191]:
              - generic [ref=f2e192]:
                - paragraph [ref=f2e193]: INV-000010
                - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f2e194]': Partially paid
              - generic [ref=f2e197]:
                - paragraph [ref=f2e198]: "Total: ₹1,000.00"
                - paragraph [ref=f2e199]: "Paid: ₹400.00"
                - paragraph [ref=f2e200]: "Balance: ₹600.00"
              - button "Actions" [ref=f2e201] [cursor=pointer]
            - generic [ref=f2e207]:
              - button "Print packet" [ref=f2e208] [cursor=pointer]
              - button "PDF" [ref=f2e216] [cursor=pointer]
              - generic [ref=f2e226]:
                - paragraph [ref=f2e227]: Print
                - button "GST bill" [ref=f2e228] [cursor=pointer]
                - button "Estimate" [ref=f2e236] [cursor=pointer]
                - button "IPD final bill" [ref=f2e244] [cursor=pointer]
                - button "OPD bill" [ref=f2e252] [cursor=pointer]
              - button "Collect" [ref=f2e260] [cursor=pointer]
        - generic [ref=f2e269]:
          - generic [ref=f2e271]:
            - generic [ref=f2e274]:
              - paragraph [ref=f2e275]: Invoice summary
              - generic [ref=f2e276]:
                - generic [ref=f2e277]: Customer copy · Billing A4 / receipt counter
                - generic [ref=f2e279]: Office copy · Billing A4 / accounts printer
            - generic [ref=f2e282]:
              - paragraph [ref=f2e284]: Items
              - table [ref=f2e285]:
                - rowgroup [ref=f2e286]:
                  - row [ref=f2e287]:
                    - columnheader "Description" [ref=f2e288]
                    - columnheader "Qty" [ref=f2e289]
                    - columnheader "Price" [ref=f2e290]
                    - columnheader "Tax" [ref=f2e291]
                    - columnheader "Total" [ref=f2e292]
                - rowgroup [ref=f2e293]:
                  - row [ref=f2e294]:
                    - cell "Consultation" [ref=f2e295]
                    - cell "1" [ref=f2e296]
                    - cell "₹1,000.00" [ref=f2e297]
                    - cell "0%" [ref=f2e298]
                    - cell "₹1,000.00" [ref=f2e299]
            - generic [ref=f2e301]:
              - generic [ref=f2e302]:
                - paragraph [ref=f2e303]: Payments
                - button "Collect" [ref=f2e304] [cursor=pointer]
              - table [ref=f2e312]:
                - rowgroup [ref=f2e313]:
                  - row [ref=f2e314]:
                    - columnheader "Amount" [ref=f2e315]
                    - columnheader "Mode" [ref=f2e316]
                    - columnheader "Reference" [ref=f2e317]
                    - columnheader "Date" [ref=f2e318]
                    - columnheader [ref=f2e319]
                    - columnheader [ref=f2e320]
                - rowgroup [ref=f2e321]:
                  - row [ref=f2e322]:
                    - cell "₹400.00" [ref=f2e323]
                    - cell "upi" [ref=f2e324]
                    - cell "pay_a4d567905a4148" [ref=f2e325]
                    - cell "12/11/2026, 10:09:44 AM" [ref=f2e326]
                    - cell [ref=f2e327]:
                      - button "Generate + print receipt packet" [ref=f2e328] [cursor=pointer]
                    - cell [ref=f2e332]:
                      - button "Refund online payment" [ref=f2e333] [cursor=pointer]
              - generic [ref=f2e338]:
                - paragraph [ref=f2e339]: Payment links
                - generic [ref=f2e341]:
                  - generic [ref=f2e342]:
                    - generic [ref=f2e343]: Part paid
                    - paragraph [ref=f2e345]: ₹400.00 of ₹1,000.00 paid
                  - generic [ref=f2e346]:
                    - paragraph [ref=f2e347]: https://rzp.io/l/plink_c0e6d6ff6cae4b
                    - button "Copy the link" [ref=f2e348] [cursor=pointer]
                  - paragraph [ref=f2e354]: Open till 18/12/2026, 10:09:43 am · sent 1× by sms · part payments allowed
                  - generic [ref=f2e355]:
                    - button "Resend" [ref=f2e356] [cursor=pointer]
                    - button "Cancel link" [ref=f2e363] [cursor=pointer]
            - generic [ref=f2e371]:
              - paragraph [ref=f2e373]: Discounts
              - paragraph [ref=f2e374]: No discounts applied
          - generic [ref=f2e377]:
            - generic [ref=f2e378]:
              - paragraph [ref=f2e379]: Billing workspace
              - paragraph [ref=f2e380]: INV-000010
            - generic [ref=f2e381]:
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f2e382]': Partially paid
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f2e385]': Balance due
            - separator [ref=f2e388]
            - generic [ref=f2e389]:
              - generic [ref=f2e390]:
                - paragraph [ref=f2e391]: Total
                - paragraph [ref=f2e392]: ₹1,000.00
              - generic [ref=f2e393]:
                - paragraph [ref=f2e394]: Paid
                - paragraph [ref=f2e395]: ₹400.00
              - generic [ref=f2e396]:
                - paragraph [ref=f2e397]: Balance
                - paragraph [ref=f2e398]: ₹600.00
            - separator [ref=f2e399]
            - generic [ref=f2e400]:
              - paragraph [ref=f2e401]: Navigate
              - link "Summary" [ref=f2e402] [cursor=pointer]:
                - /url: "#billing-summary"
              - link "Items" [ref=f2e409] [cursor=pointer]:
                - /url: "#billing-items"
              - link "Payments" [ref=f2e416] [cursor=pointer]:
                - /url: "#billing-payments"
              - link "Discounts" [ref=f2e422] [cursor=pointer]:
                - /url: "#billing-discounts"
            - separator [ref=f2e431]
            - generic [ref=f2e432]:
              - paragraph [ref=f2e433]: Actions
              - button "Payer split" [ref=f2e434] [cursor=pointer]
              - button "Patient Ledger" [ref=f2e441] [cursor=pointer]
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