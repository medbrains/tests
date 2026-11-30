# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: forms/module-pages-smoke.spec.ts >> Module pages smoke (128 nav routes) >> /procurement renders authenticated app content
- Location: e2e/forms/module-pages-smoke.spec.ts:62:5

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /\/procurement(?:[?#].*)?$/
Received string:  "http://localhost:5173/materials"
Timeout: 10000ms

Call log:
  - Expect "toHaveURL" with timeout 10000ms
    21 × locator resolved to <html lang="en" data-mantine-color-scheme="dark">…</html>
       - unexpected value "http://localhost:5173/materials"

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
  - paragraph: E2E Super Admin mx36o3o2
  - paragraph: super admin
- navigation:
  - heading "Inventory & Stores" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Materials Add to favourites":
    - /url: /materials
    - text: Materials
    - button "Add to favourites":
      - img
  - link "Procurement Add to favourites":
    - /url: /procurement
    - text: Procurement
    - button "Add to favourites":
      - img
  - link "Indent & Store Add to favourites":
    - /url: /indent
    - text: Indent & Store
    - button "Add to favourites":
      - img
  - link "Biomedical Engineering Add to favourites":
    - /url: /bme
    - text: Biomedical Engineering
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.35.6 · 8f5c7a7 · Nov 30, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Materials
  - complementary:
    - paragraph: Materials
    - tablist:
      - tab "Requisitions" [selected]:
        - img
        - text: Requisitions
      - tab "Inventory":
        - img
        - text: Inventory
      - tab "Stores & Indents":
        - img
        - text: Stores & Indents
      - tab "Assets & Movement":
        - img
        - text: Assets & Movement
      - tab "Procurement":
        - img
        - text: Procurement
      - tab "Analytics":
        - img
        - text: Analytics
  - tabpanel "Requisitions":
    - heading "Requisitions" [level=1]
    - paragraph: 0 open · 0 total — store indents and asset requests
    - img
    - textbox "Search table":
      - /placeholder: Search request, reference, department, requester
    - combobox "Type"
    - img
    - combobox "State"
    - img
    - button "Export CSV":
      - img
    - separator
    - img
    - heading "No requisitions" [level=4]
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  1  | /**
  2  |  * UI smoke for every navigable module page: navigate, require the
  3  |  * authenticated app shell, and require non-empty routed page content.
  4  |  *
  5  |  * This catches broken routes, pages missing from App.tsx, accidental
  6  |  * public-landing redirects, and completely blank renders. Per-tab and
  7  |  * per-action behavior is covered by the generated screen checklists and
  8  |  * deeper module specs.
  9  |  */
  10 | 
  11 | import { expect, test } from "@playwright/test";
  12 | import { NAV_GROUPS, type NavItemConfig } from "@/config/navigation";
  13 | import { navigateTo, routeApiDirect } from "../helpers";
  14 | 
  15 | // Each test stands alone (its own page, sign-in and data), so workers and shards may split them.
  16 | test.describe.configure({ mode: "parallel" });
  17 | 
  18 | interface PageCase {
  19 |   path: string;
  20 |   label: string;
  21 | }
  22 | 
  23 | function collectNavItems(items: NavItemConfig[], out: PageCase[]) {
  24 |   for (const item of items) {
  25 |     out.push({ path: item.path, label: item.i18nKey });
  26 |     if (item.children) collectNavItems(item.children, out);
  27 |   }
  28 | }
  29 | 
  30 | function navPages(): PageCase[] {
  31 |   const collected: PageCase[] = [];
  32 |   for (const group of NAV_GROUPS) {
  33 |     collectNavItems(group.items, collected);
  34 |   }
  35 | 
  36 |   const seen = new Set<string>();
  37 |   return collected
  38 |     .filter((item) => !item.path.includes(":"))
  39 |     .filter((item) => {
  40 |       if (seen.has(item.path)) return false;
  41 |       seen.add(item.path);
  42 |       return true;
  43 |     })
  44 |     .sort((a, b) => a.path.localeCompare(b.path));
  45 | }
  46 | 
  47 | const PAGES = navPages();
  48 | 
  49 | function pathRegex(path: string): RegExp {
  50 |   return new RegExp(`${path.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")}(?:[?#].*)?$`);
  51 | }
  52 | 
  53 | test.describe(`Module pages smoke (${PAGES.length} nav routes)`, () => {
  54 |   test.beforeEach(async ({ page }) => {
  55 |     await routeApiDirect(page);
  56 |   });
  57 |   test.afterEach(async ({ page }) => {
  58 |     await page.unrouteAll({ behavior: "ignoreErrors" });
  59 |   });
  60 | 
  61 |   for (const c of PAGES) {
  62 |     test(`${c.path} renders authenticated app content`, async ({ page }) => {
  63 |       const serverFailures: string[] = [];
  64 |       page.on("response", (response) => {
  65 |         const url = new URL(response.url());
  66 |         if (url.pathname.startsWith("/api/") && response.status() >= 500) {
  67 |           serverFailures.push(`${response.status()} ${url.pathname}${url.search}`);
  68 |         }
  69 |       });
  70 | 
  71 |       await navigateTo(page, c.path);
  72 | 
  73 |       await expect(page.getByRole("button", { name: /^sign in$/i })).toHaveCount(0);
> 74 |       await expect(page).toHaveURL(pathRegex(c.path));
     |                          ^ Error: expect(page).toHaveURL(expected) failed
  75 |       await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  76 |       await expect(page.locator("main")).toBeVisible();
  77 | 
  78 |       const pageContent = page.locator(".page-content");
  79 |       await expect(pageContent).toBeVisible();
  80 |       await expect(pageContent).not.toBeEmpty({ timeout: 10_000 });
  81 |       await expect(pageContent).not.toContainText(/hospital operating system built for everyone/i);
  82 |       expect(serverFailures, "page must not trigger API 5xx responses").toEqual([]);
  83 |     });
  84 |   }
  85 | });
  86 | 
```