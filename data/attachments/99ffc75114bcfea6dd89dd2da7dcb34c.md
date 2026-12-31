# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/lab-bench-worklist.spec.ts >> lab bench worklist >> an unlabelled tube is called out, not left blank
- Location: e2e/crud/lab-bench-worklist.spec.ts:23:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Not labelled').first().or(getByRole('table')).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Not labelled').first().or(getByRole('table')).first() with timeout 15000ms
  - waiting for getByText('Not labelled').first().or(getByRole('table')).first()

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
  - paragraph: E2E Super Admin mybcocje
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
  - paragraph: v3.36.1 · 7bf8315 · Dec 31, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Laboratory
  - heading "Laboratory" [level=1]
  - paragraph: Lab orders, results, QC & compliance
  - tablist:
    - tab "Orders"
    - tab "Phlebotomy"
    - tab "Sample Mgmt" [selected]
    - tab "Analyser review"
    - tab "Dispatch"
  - button "More (7)"
  - tabpanel "Sample Mgmt":
    - tablist:
      - tab "Bench Worklist" [selected]
      - tab "Home Collections"
      - tab "Collection Centers"
      - tab "Sample Archive"
    - tabpanel "Bench Worklist":
      - paragraph: Orders awaiting a result, most urgent first. Samples with no barcode are called out — an unlabelled tube cannot be matched to a patient by the analyser.
      - heading "Nothing waiting at the bench" [level=4]
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | 
  4  | /**
  5  |  * What is waiting to be run.
  6  |  *
  7  |  * `/lab/analyzer-worklist` was routed, permission-checked, and blanks the
  8  |  * patient name for a reader without patients.view — and no screen consumed
  9  |  * it. The analyser interface was configured in Settings and read by nobody,
  10 |  * so the bench worked from the general orders list, which is not ordered by
  11 |  * priority and does not carry the barcode.
  12 |  */
  13 | test.describe("lab bench worklist", () => {
  14 |   test("the bench can see what is waiting, with barcodes", async ({ page }) => {
  15 |     await navigateTo(page, "/lab");
  16 |     await page.getByRole("tab", { name: "Sample Mgmt" }).click();
  17 |     await expect(page.getByRole("tab", { name: /bench worklist/i })).toBeVisible({
  18 |       timeout: 15000,
  19 |     });
  20 |     await expect(page.getByText(/most urgent first/i)).toBeVisible();
  21 |   });
  22 | 
  23 |   test("an unlabelled tube is called out, not left blank", async ({ page }) => {
  24 |     // An unlabelled tube cannot be matched to a patient by the analyser, so a
  25 |     // silent empty cell is the wrong way to show it.
  26 |     await navigateTo(page, "/lab");
  27 |     await page.getByRole("tab", { name: "Sample Mgmt" }).click();
  28 |     await expect(
  29 |       page.getByText("Not labelled").first().or(page.getByRole("table")).first(),
> 30 |     ).toBeVisible({ timeout: 15000 });
     |       ^ Error: expect(locator).toBeVisible() failed
  31 |   });
  32 | });
  33 | 
```