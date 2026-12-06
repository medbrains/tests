# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/cssd-load-contents.spec.ts >> CSSD load contents >> a load offers its contents, which is the recall question
- Location: e2e/crud/cssd-load-contents.spec.ts:14:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: /view load contents/i }).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('button', { name: /view load contents/i }).first() with timeout 15000ms
  - waiting for getByRole('button', { name: /view load contents/i }).first()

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
  - checkbox "Switch to light mode" [checked]
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Super Admin mxbomb7j
  - paragraph: super admin
- navigation:
  - heading "Operation Theatre" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Operation Theatre Add to favourites":
    - /url: /ot
    - text: Operation Theatre
    - button "Add to favourites":
      - img
  - link "CSSD Add to favourites":
    - /url: /cssd
    - text: CSSD
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.35.8 · e05b055 · Dec 6, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: CSSD
  - heading "CSSD" [level=1]
  - paragraph: Central Sterile Supply Department — instruments, sterilization, issuance, equipment
  - tablist:
    - tab "Instruments":
      - img
      - text: Instruments
    - tab "Sterilization" [selected]:
      - img
      - text: Sterilization
    - tab "Issuance":
      - img
      - text: Issuance
    - tab "Equipment":
      - img
      - text: Equipment
  - tabpanel "Sterilization":
    - button "New Load":
      - img
      - text: New Load
    - heading "No sterilization loads" [level=4]
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | 
  4  | /**
  5  |  * The sterilisation recall query.
  6  |  *
  7  |  * When a cycle fails its biological indicator, the only question is which
  8  |  * trays were in it and therefore which patients they reached.
  9  |  * `cssd_load_items` had an INSERT and no SELECT anywhere in the codebase, so
  10 |  * the system held the answer and could not be asked; `addCssdLoadItem` had no
  11 |  * caller, so in practice it held nothing.
  12 |  */
  13 | test.describe("CSSD load contents", () => {
  14 |   test("a load offers its contents, which is the recall question", async ({ page }) => {
  15 |     await navigateTo(page, "/cssd");
  16 |     await page.getByRole("tab", { name: /steril/i }).first().click();
  17 | 
  18 |     const view = page.getByRole("button", { name: /view load contents/i }).first();
> 19 |     await expect(view).toBeVisible({ timeout: 15000 });
     |                        ^ Error: expect(locator).toBeVisible() failed
  20 |     await view.click();
  21 | 
  22 |     // Contents, an explicit "nothing recorded", or an explicit read failure —
  23 |     // never a blank panel, which during a recall reads as "nothing was in it".
  24 |     await expect(
  25 |       page
  26 |         .getByText(/Nothing has been recorded in this load|could not be read/i)
  27 |         .or(page.getByRole("table"))
  28 |         .first(),
  29 |     ).toBeVisible();
  30 |   });
  31 | });
  32 | 
```