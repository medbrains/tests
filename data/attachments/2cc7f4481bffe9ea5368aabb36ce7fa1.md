# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/dashboard-default-widgets.spec.ts >> the default dashboard's queue, admissions and revenue tiles load
- Location: e2e/journeys/dashboard-default-widgets.spec.ts:8:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator:  locator('.mantine-Card-root').filter({ hasText: 'Revenue, last 30 days' }).first().locator('.recharts-bar-rectangle').first()
Expected: visible
Received: hidden
Timeout:  10000ms

Call log:
  - Expect "toBeVisible" locator('.mantine-Card-root').filter({ hasText: 'Revenue, last 30 days' }).first().locator('.recharts-bar-rectangle').first() with timeout 10000ms
  - waiting for locator('.mantine-Card-root').filter({ hasText: 'Revenue, last 30 days' }).first().locator('.recharts-bar-rectangle').first()
    20 × locator resolved to <g class="recharts-layer recharts-bar-rectangle">…</g>
       - unexpected value "hidden"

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
  - paragraph: E2E Super Admin mxa9vuqt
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
  - paragraph: v3.35.7 · d3864a7 · Dec 5, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Dashboard
  - heading "Hospital Overview" [level=1]
  - paragraph: Default dashboard for all staff — key metrics at a glance
  - text: As of
  - paragraph: For the KPI tiles
  - textbox "As of":
    - /placeholder: Today
  - radiogroup "Compare with":
    - radio "Usual weekday" [checked]
    - text: Usual weekday
    - radio "Yesterday"
    - text: Yesterday
    - radio "Last 7 days"
    - text: Last 7 days
  - button "Choose dashboard widgets":
    - img
  - paragraph: New patients
  - img
  - paragraph: "5"
  - paragraph: 5 more than a usual Saturday by this time
  - 'button "Compare New patients with: Usual weekday"':
    - text: vs usual weekday
    - img
  - button "Expand New patients":
    - img
  - paragraph: Today's OPD
  - img
  - paragraph: "3"
  - paragraph: 3 more than a usual Saturday by this time
  - 'button "Department for Today''s OPD: All departments"':
    - text: All departments
    - img
  - 'button "Compare Today''s OPD with: Usual weekday"':
    - text: vs usual weekday
    - img
  - button "Expand Today's OPD":
    - img
  - button "Expand Active Admissions":
    - paragraph: Active Admissions
    - img
    - paragraph: "0"
  - button "Expand Pending Lab Orders":
    - paragraph: Pending Lab Orders
    - img
    - paragraph: "0"
  - img
  - paragraph: OPD Queue
  - paragraph: Current OPD waiting list
  - button "Expand OPD Queue":
    - img
  - table:
    - rowgroup:
      - row "token no patient name doctor name status":
        - columnheader "token no"
        - columnheader "patient name"
        - columnheader "doctor name"
        - columnheader "status"
    - rowgroup:
      - row "1 E2E1796466806844 Patient1796466806844 E2E Doctor mxa9vuqs Waiting":
        - cell "1"
        - cell "E2E1796466806844 Patient1796466806844"
        - cell "E2E Doctor mxa9vuqs"
        - cell "Waiting"
      - row "2 E2E1796466841874 Patient1796466841874 E2E Doctor mxa9vuqs Waiting":
        - cell "2"
        - cell "E2E1796466841874 Patient1796466841874"
        - cell "E2E Doctor mxa9vuqs"
        - cell "Waiting"
  - img
  - paragraph: Recent Admissions
  - paragraph: Last 10 IPD admissions
  - button "Expand Recent Admissions":
    - img
  - table:
    - rowgroup:
      - row "patient name department bed admitted at":
        - columnheader "patient name"
        - columnheader "department"
        - columnheader "bed"
        - columnheader "admitted at"
    - rowgroup:
      - row "Smoke Patient General Medicine — Dec 05, 2026, 10:31 AM":
        - cell "Smoke Patient"
        - cell "General Medicine"
        - cell "—"
        - cell "Dec 05, 2026, 10:31 AM"
  - img
  - paragraph: Revenue, last 30 days
  - paragraph: Billed per day
  - button "Expand Revenue, last 30 days":
    - img
  - paragraph: Latest
  - paragraph: "0"
  - paragraph: Average
  - paragraph: "0"
  - application: 5 Dec 0 1 2 3 4
  - img
  - paragraph: Quick Actions
  - paragraph: Frequently used actions
  - button "Register Patient":
    - img
    - text: Register Patient
  - button "New OPD Visit":
    - img
    - text: New OPD Visit
  - button "Create Invoice":
    - img
    - text: Create Invoice
  - button "Lab Order":
    - img
    - text: Lab Order
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  1  | /**
  2  |  * The default dashboard's OPD Queue, Recent Admissions and Revenue tiles load
  3  |  * — they were seeded with a source nothing resolved and read "Couldn't load"
  4  |  * on every tenant.
  5  |  */
  6  | import { expect, test } from "./support/world";
  7  | 
  8  | test("the default dashboard's queue, admissions and revenue tiles load", async ({ hospital }) => {
  9  |   const page = await hospital.asAdmin();
  10 |   const batch = page.waitForResponse((r) => r.url().includes("/api/dashboard/widget-data/batch"));
  11 |   await page.goto("/dashboard");
  12 |   expect((await batch).ok()).toBe(true);
  13 | 
  14 |   const tile = (title: string) =>
  15 |     page.locator(".mantine-Card-root").filter({ hasText: title }).first();
  16 |   for (const title of ["OPD Queue", "Recent Admissions"]) {
  17 |     // Either rows or an honest "nothing", never the failure.
  18 |     await expect(tile(title).getByRole("table").or(tile(title).getByText("Nothing to show"))).toBeVisible();
  19 |     await expect(tile(title).getByText("Couldn't load")).toHaveCount(0);
  20 |   }
  21 |   // The dev tenant has invoices in the last 30 days: the revenue tile draws bars.
> 22 |   await expect(tile("Revenue, last 30 days").locator(".recharts-bar-rectangle").first()).toBeVisible();
     |                                                                                          ^ Error: expect(locator).toBeVisible() failed
  23 |   await page.screenshot({ path: test.info().outputPath("dashboard.png"), fullPage: true });
  24 | });
  25 | 
```