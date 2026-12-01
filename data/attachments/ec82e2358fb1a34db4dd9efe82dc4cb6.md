# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/dashboard-kpi-compare.spec.ts >> each KPI tile keeps its own comparison
- Location: e2e/journeys/dashboard-kpi-compare.spec.ts:8:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toHaveAccessibleName(expected) failed

Locator: getByRole('button', { name: /^Compare Today.s OPD with/ })
Expected pattern: /Last 7 days$/
Error: element(s) not found

Call log:
  - Expect "toHaveAccessibleName" getByRole('button', { name: /^Compare Today.s OPD with/ }) with timeout 15000ms
  - waiting for getByRole('button', { name: /^Compare Today.s OPD with/ })
  - Target page, context or browser has been closed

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
  - paragraph: E2E Super Admin mx52gkt2
  - paragraph: super admin
- navigation:
  - heading "Core" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Dashboard Add to favourites":
    - /url: /dashboard
    - text: Dashboard
    - button "Add to favourites":
      - img
  - link "Approvals Add to favourites":
    - /url: /approvals
    - img
    - text: Approvals
    - button "Add to favourites":
      - img
  - link "Health Pulse Add to favourites":
    - /url: /health-pulse
    - text: Health Pulse
    - button "Add to favourites":
      - img
  - link "Health intelligence Add to favourites":
    - /url: /health-intel
    - text: Health intelligence
    - button "Add to favourites":
      - img
  - link "Order Sets Add to favourites":
    - /url: /order-sets
    - text: Order Sets
    - button "Add to favourites":
      - img
  - link "Home healthcare Add to favourites":
    - /url: /home-healthcare
    - img
    - text: Home healthcare
    - button "Add to favourites":
      - img
  - link "Home visits Add to favourites":
    - /url: /home-visits
    - img
    - text: Home visits
    - button "Add to favourites":
      - img
  - link "Care View Add to favourites":
    - /url: /care-view
    - text: Care View
    - button "Add to favourites":
      - img
  - link "Communications Add to favourites":
    - /url: /communications
    - text: Communications
    - button "Add to favourites":
      - img
  - link "Camp Management Add to favourites":
    - /url: /camp
    - text: Camp Management
    - button "Add to favourites":
      - img
  - link "Housekeeping Add to favourites":
    - /url: /housekeeping
    - text: Housekeeping
    - button "Add to favourites":
      - img
  - link "Facilities Management Add to favourites":
    - /url: /facilities
    - text: Facilities Management
    - button "Add to favourites":
      - img
  - link "Security Add to favourites":
    - /url: /security
    - text: Security
    - button "Add to favourites":
      - img
  - link "Security intelligence Add to favourites":
    - /url: /security/intelligence
    - img
    - text: Security intelligence
    - button "Add to favourites":
      - img
  - link "MedBrains access Add to favourites":
    - /url: /security/medbrains-access
    - img
    - text: MedBrains access
    - button "Add to favourites":
      - img
  - link "Medical Records Add to favourites":
    - /url: /mrd
    - text: Medical Records
    - button "Add to favourites":
      - img
  - link "Clinical Knowledge Add to favourites":
    - /url: /clinical-kb
    - text: Clinical Knowledge
    - button "Add to favourites":
      - img
  - link "UHI requests Add to favourites":
    - /url: /uhi-requests
    - img
    - text: UHI requests
    - button "Add to favourites":
      - img
  - link "Marketing Add to favourites":
    - /url: /marketing
    - img
    - text: Marketing
    - button "Add to favourites":
      - img
  - link "Quality Add to favourites":
    - /url: /quality
    - text: Quality
    - button "Add to favourites":
      - img
  - link "Infection Control Add to favourites":
    - /url: /infection-control
    - text: Infection Control
    - button "Add to favourites":
      - img
  - link "Regulatory Compliance Add to favourites":
    - /url: /regulatory
    - text: Regulatory Compliance
    - button "Add to favourites":
      - img
  - link "Privacy & CERT-In Add to favourites":
    - /url: /privacy-compliance
    - text: Privacy & CERT-In
    - button "Add to favourites":
      - img
  - link "ABDM dashboard Add to favourites":
    - /url: /abdm/dashboard
    - img
    - text: ABDM dashboard
    - button "Add to favourites":
      - img
  - link "Audit Trail Add to favourites":
    - /url: /audit
    - text: Audit Trail
    - button "Add to favourites":
      - img
  - link "SNOMED CT Add to favourites":
    - /url: /terminology/snomed
    - img
    - text: SNOMED CT
    - button "Add to favourites":
      - img
  - link "Occupational Health Add to favourites":
    - /url: /occupational-health
    - text: Occupational Health
    - button "Add to favourites":
      - img
  - separator
  - button "Admin":
    - text: Admin
    - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.35.6 · e89b185 · Dec 1, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Dashboard
  - status "Loading page"
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  1  | /**
  2  |  * A KPI tile is set against what its reader chooses — the usual weekday,
  3  |  * yesterday or the last seven days — on the tile itself, and that choice is
  4  |  * the tile's alone and survives a reload. Its expanded view follows it.
  5  |  */
  6  | import { expect, test } from "./support/world";
  7  | 
  8  | test("each KPI tile keeps its own comparison", async ({ hospital }) => {
  9  |   const page = await hospital.asAdmin();
  10 |   await page.goto("/dashboard");
  11 |   const opd = page.getByRole("button", { name: /^Compare Today.s OPD with/ });
  12 |   const patients = page.getByRole("button", { name: /^Compare New patients with/ });
  13 |   await expect(opd).toBeVisible({ timeout: 15_000 });
  14 | 
  15 |   await opd.click();
  16 |   await page.getByRole("menuitem", { name: "Last 7 days" }).click();
  17 |   await expect(opd).toHaveAccessibleName(/Last 7 days$/);
  18 |   await expect(patients).toHaveAccessibleName(/Usual weekday$/);
  19 | 
  20 |   await page.reload();
> 21 |   await expect(opd).toHaveAccessibleName(/Last 7 days$/, { timeout: 15_000 });
     |                     ^ Error: expect(locator).toHaveAccessibleName(expected) failed
  22 | 
  23 |   await page.getByRole("button", { name: "Expand Today's OPD" }).click();
  24 |   const dialog = page.getByRole("dialog", { name: "Today's OPD" });
  25 |   await expect(dialog.getByText(/than the last 7 days/)).toBeVisible();
  26 |   await dialog.getByRole("radiogroup", { name: "Compare with" }).getByText("Yesterday").click();
  27 |   await page.keyboard.press("Escape");
  28 |   await expect(opd).toHaveAccessibleName(/Yesterday$/);
  29 | });
  30 | 
```