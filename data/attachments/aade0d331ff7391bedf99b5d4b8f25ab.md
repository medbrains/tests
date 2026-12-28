# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/lab-return-leg.spec.ts >> lab order return leg >> a lab order offers named ways back into the patient's care
- Location: e2e/crud/lab-return-leg.spec.ts:19:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: /new opd visit|open .*visit/i }).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('button', { name: /new opd visit|open .*visit/i }).first() with timeout 15000ms
  - waiting for getByRole('button', { name: /new opd visit|open .*visit/i }).first()

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Super Admin my735sas
  - paragraph: super admin
- navigation:
  - heading "Laboratory (LIS)" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Laboratory Add to favourites":
    - /url: /lab
    - text: Laboratory
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · 293cee2 · Dec 28, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Laboratory":
          - /url: /lab
      - listitem:
        - link "Orders":
          - /url: /lab/orders
      - listitem: Record
  - heading "Lab Order Detail" [level=1]
  - button "Laboratory":
    - img
    - text: Laboratory
  - text: ROUTINE sample collected
  - paragraph: "#59e4b19a"
  - img
  - text: urine
  - paragraph: E2E1798450816532 Patient1798450816532
  - img
  - text: M
  - paragraph: UHID-00002
  - paragraph: 41 y
  - paragraph: 24-Hour Urine Protein
  - paragraph: UR_24HR_P
  - paragraph: Print
  - button "Histopath report":
    - img
    - text: Histopath report
  - button "Investigation requisition":
    - img
    - text: Investigation requisition
  - button "Patient actions":
    - text: Patient actions
    - img
  - text: E2E1798450816532 Patient1798450816532 UHID-00002 · 41y · male
  - button "₹350.00 due · Collect":
    - img
    - text: ₹350.00 due · Collect
  - text: No vitals on record
  - paragraph: Ordered
  - text: "2"
  - paragraph: Collected
  - text: "3"
  - paragraph: Processing & Results
  - text: "4"
  - paragraph: Verified & Released
  - paragraph: Next step
  - paragraph: "Next: start bench processing or record results below."
  - button "Start Processing"
  - button "Reject sample"
  - paragraph: Results
  - text: "0"
  - button "Add Results":
    - img
    - text: Add Results
  - button "View trend"
  - button "Print Report" [disabled]:
    - img
    - text: Print Report
  - button "Record dispatch" [disabled]:
    - img
    - text: Record dispatch
  - heading "No data found" [level=4]
  - textbox "Test ID for add-on"
  - button "Add-on Test" [disabled]
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | import { getAuthContextFromCookies } from "../helpers/api";
  4  | import { createLabOrderToOpen } from "../helpers/journey-steps";
  5  | 
  6  | /**
  7  |  * The way back from a result to the patient waiting on it.
  8  |  *
  9  |  * The audit's headline gap in the outpatient pipeline: a verified result had
  10 |  * no route to the encounter that ordered it, so whoever read it here went and
  11 |  * found the patient again in a list they had just come from.
  12 |  *
  13 |  * `rail` layout, not `inline`: inline collapses into a menu labelled
  14 |  * "Actions", and this page already has one from DocumentActions. Two
  15 |  * identically-named menus is worse than none — and it is what made me
  16 |  * misread the first attempt as broken and revert working code.
  17 |  */
  18 | test.describe("lab order return leg", () => {
  19 |   test("a lab order offers named ways back into the patient's care", async ({ page, request }) => {
  20 |     const order = await createLabOrderToOpen(await getAuthContextFromCookies(request), {
  21 |       collected: true,
  22 |     });
  23 |     await navigateTo(page, `/lab/orders/${order}`);
  24 |     await expect(page.getByRole("button", { name: /new opd visit|open .*visit/i }).first())
> 25 |       .toBeVisible({ timeout: 15000 });
     |        ^ Error: expect(locator).toBeVisible() failed
  26 |   });
  27 | 
  28 |   test("it does not offer a route back to the order already open", async ({ page, request }) => {
  29 |     const order = await createLabOrderToOpen(await getAuthContextFromCookies(request), {
  30 |       collected: true,
  31 |     });
  32 |     await navigateTo(page, `/lab/orders/${order}`);
  33 |     await expect(page.getByRole("button", { name: /^Open lab order$/i })).toHaveCount(0);
  34 |   });
  35 | });
  36 | 
```