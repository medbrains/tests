# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/nav-groups.spec.ts >> sidebar grouping >> website content has its own group instead of sitting under Inpatient
- Location: e2e/crud/nav-groups.spec.ts:22:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Marketing & Web', { exact: true }).first()
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Marketing & Web', { exact: true }).first() with timeout 15000ms
  - waiting for getByText('Marketing & Web', { exact: true }).first()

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
  - paragraph: E2E Super Admin mxygoe8r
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
  - paragraph: v3.36.1 · 815701a · Dec 22, 2026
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
  - paragraph: "8"
  - paragraph: 8 more than a usual Tuesday by this time
  - 'button "Compare New patients with: Usual weekday"':
    - text: vs usual weekday
    - img
  - button "Expand New patients":
    - img
  - paragraph: Today's OPD
  - img
  - paragraph: "6"
  - paragraph: 6 more than a usual Tuesday by this time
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
      - row "1 E2E1797929312747 Patient1797929312747 E2E Super Admin mxygoe8u Waiting":
        - cell "1"
        - cell "E2E1797929312747 Patient1797929312747"
        - cell "E2E Super Admin mxygoe8u"
        - cell "Waiting"
      - row "1 E2E1797929328168 Patient1797929328168 E2E Super Admin mxygoe8q Waiting":
        - cell "1"
        - cell "E2E1797929328168 Patient1797929328168"
        - cell "E2E Super Admin mxygoe8q"
        - cell "Waiting"
      - row "1 E2E1797929312728 Patient1797929312728 E2E Super Admin mxygoe8r Waiting":
        - cell "1"
        - cell "E2E1797929312728 Patient1797929312728"
        - cell "E2E Super Admin mxygoe8r"
        - cell "Waiting"
      - row "2 E2E1797929322089 Patient1797929322089 E2E Super Admin mxygoe8u Waiting":
        - cell "2"
        - cell "E2E1797929322089 Patient1797929322089"
        - cell "E2E Super Admin mxygoe8u"
        - cell "Waiting"
      - row "3 E2E1797929342619 Patient1797929342619 E2E Super Admin mxygoe8u Waiting":
        - cell "3"
        - cell "E2E1797929342619 Patient1797929342619"
        - cell "E2E Super Admin mxygoe8u"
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
      - row "Smoke Patient General Medicine — Dec 22, 2026, 08:48 AM":
        - cell "Smoke Patient"
        - cell "General Medicine"
        - cell "—"
        - cell "Dec 22, 2026, 08:48 AM"
  - img
  - paragraph: Revenue, last 30 days
  - paragraph: Billed per day
  - button "Expand Revenue, last 30 days":
    - img
  - paragraph: Latest
  - paragraph: 1,550
  - paragraph: Average
  - paragraph: 1,550
  - application: 22 Dec ₹0 ₹400 ₹800 ₹1.2K ₹1.6K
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
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | 
  4  | /**
  5  |  * The sidebar was 98 entries in 9 groups, badly balanced: Operations 23,
  6  |  * Inpatient 19, Finance 2. Worse, things were filed where they are not —
  7  |  * Testimonials, Microsite Settings and Health Packages sat under "Inpatient",
  8  |  * as did Home Healthcare and Home Visits, which are definitionally not
  9  |  * inpatient care.
  10 |  *
  11 |  * Regrouped by what things are, into eleven groups with no wall of 23.
  12 |  */
  13 | test.describe("sidebar grouping", () => {
  14 |   test("the new groups are rendered", async ({ page }) => {
  15 |     await navigateTo(page, "/dashboard");
  16 |     // Network and Marketing & Web did not exist before.
  17 |     await expect(page.getByText("Network", { exact: true }).first()).toBeVisible({
  18 |       timeout: 15000,
  19 |     });
  20 |   });
  21 | 
  22 |   test("website content has its own group instead of sitting under Inpatient", async ({ page }) => {
  23 |     await navigateTo(page, "/dashboard");
  24 |     // "Marketing & Web" did not exist before this change. Asserting that
  25 |     // "Inpatient" is still visible would have passed either way, which is no
  26 |     // test at all — this one is false unless the group was actually created.
> 27 |     await expect(page.getByText("Marketing & Web", { exact: true }).first()).toBeVisible({
     |                                                                              ^ Error: expect(locator).toBeVisible() failed
  28 |       timeout: 15000,
  29 |     });
  30 |   });
  31 | });
  32 | 
```