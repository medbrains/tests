# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/multi-role-journeys.spec.ts >> UI journey — nurse >> redirected away from forbidden /admin/users
- Location: e2e/scenarios/multi-role-journeys.spec.ts:132:7

# Error details

```
Error: expected redirect away from /admin/users, but on http://localhost:5173/admin/users

expect(received).toBe(expected) // Object.is equality

Expected: true
Received: false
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
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Nurse my464j1f
            - paragraph [ref=f1e62]: nurse
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Core" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e88]: DB
          - generic [ref=f1e89]: Dashboard
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f1e101]: Approvals
          - button "Add to favourites" [ref=f1e103]
        - link [ref=f1e107] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e110]: HP
          - generic [ref=f1e111]: Health Pulse
          - button "Add to favourites" [ref=f1e113]
        - link [ref=f1e117] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=f1e125]: Home healthcare
          - button "Add to favourites" [ref=f1e127]
        - link [ref=f1e131] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=f1e137]: Home visits
          - button "Add to favourites" [ref=f1e139]
        - link [ref=f1e143] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=f1e146]: CV
          - generic [ref=f1e147]: Care View
          - button "Add to favourites" [ref=f1e149]
        - link [ref=f1e153] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e156]: Reg
          - generic [ref=f1e157]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e159]
      - generic [ref=f1e163]:
        - separator [ref=f1e164]
        - generic [ref=f1e165]:
          - button "Admin" [expanded] [ref=f1e166] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e169]: Usr
          - link "Documents & Printing" [ref=f1e176] [cursor=pointer]:
            - /url: /admin/documents
            - generic [aria-hidden] [ref=f1e179]: Dcs
    - generic [ref=f1e181]:
      - separator
      - button "Collapse" [ref=f1e183] [cursor=pointer]:
        - paragraph [ref=f1e188]: Collapse
      - paragraph [ref=f1e190]: v3.36.1 · fb4193d · Dec 26, 2026
  - main [ref=f1e191]:
    - navigation "Breadcrumb" [ref=f1e193]:
      - list [ref=f1e194]:
        - listitem [ref=f1e195]:
          - link "Administration" [ref=f1e196] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f1e197]: /
        - listitem [ref=f1e198]:
          - generic [ref=f1e199]: Users
    - status "Loading page" [ref=f1e200]:
      - generic [aria-hidden] [ref=f1e205]: MedBrains
```

# Test source

```ts
  1   | /**
  2   |  * Multi-role UI journeys.
  3   |  *
  4   |  * Login as different seeded users, then walk module pages. Each spec
  5   |  * verifies that the SPA layers (page guard + sidebar visibility +
  6   |  * permission-gated buttons) match the role's actual permissions.
  7   |  *
  8   |  * Pattern per role:
  9   |  *   1. login → land on /dashboard
  10  |  *   2. own-module page loads (no redirect)
  11  |  *   3. forbidden module page redirects to /dashboard (page guard)
  12  |  *   4. sidebar surfaces own module entries; not forbidden ones
  13  |  */
  14  | 
  15  | import { test, expect, type Page } from "@playwright/test";
  16  | import { loginAsRole, routeApiDirect } from "../helpers";
  17  | import { getE2EIdentity } from "../helpers/e2e-identities";
  18  | 
  19  | interface RoleJourney {
  20  |   role: string;
  21  |   /** Pages this role should reach (module landing). */
  22  |   allowed: string[];
  23  |   /** Pages whose page-guard must redirect this role to /dashboard. */
  24  |   forbidden: string[];
  25  | }
  26  | 
  27  | const JOURNEYS: RoleJourney[] = [
  28  |   {
  29  |     role: "doctor",
  30  |     allowed: ["/dashboard", "/patients", "/opd", "/lab", "/pharmacy"],
  31  |     forbidden: ["/admin/users", "/hr", "/procurement", "/bme"],
  32  |   },
  33  |   {
  34  |     role: "nurse",
  35  |     allowed: ["/dashboard", "/patients", "/ipd"],
  36  |     forbidden: ["/admin/users", "/billing", "/procurement"],
  37  |   },
  38  |   {
  39  |     role: "lab_technician",
  40  |     allowed: ["/dashboard", "/lab"],
  41  |     forbidden: ["/admin/users", "/billing", "/pharmacy", "/hr"],
  42  |   },
  43  |   {
  44  |     role: "pharmacist",
  45  |     allowed: ["/dashboard", "/pharmacy"],
  46  |     forbidden: ["/admin/users", "/lab", "/billing", "/hr"],
  47  |   },
  48  |   {
  49  |     role: "billing_clerk",
  50  |     allowed: ["/dashboard", "/billing"],
  51  |     forbidden: ["/lab", "/pharmacy", "/admin/users"],
  52  |   },
  53  |   {
  54  |     role: "receptionist",
  55  |     allowed: ["/dashboard", "/patients", "/billing"],
  56  |     forbidden: ["/admin/users", "/lab", "/pharmacy", "/hr"],
  57  |   },
  58  |   {
  59  |     role: "hr_officer",
  60  |     allowed: ["/dashboard", "/hr"],
  61  |     forbidden: ["/patients", "/lab", "/pharmacy", "/billing"],
  62  |   },
  63  |   {
  64  |     role: "biomed_engineer",
  65  |     allowed: ["/dashboard", "/bme"],
  66  |     forbidden: ["/patients", "/lab", "/pharmacy", "/admin/users"],
  67  |   },
  68  |   {
  69  |     role: "procurement_officer",
  70  |     // Procurement lives in the Materials workspace; /procurement redirects there.
  71  |     allowed: ["/dashboard", "/materials"],
  72  |     forbidden: ["/patients", "/lab", "/pharmacy", "/hr"],
  73  |   },
  74  |   {
  75  |     role: "blood_bank_tech",
  76  |     allowed: ["/dashboard", "/blood-bank"],
  77  |     forbidden: ["/patients", "/lab", "/pharmacy", "/admin/users"],
  78  |   },
  79  |   {
  80  |     role: "super_admin",
  81  |     // bypass — every gated page reachable
  82  |     allowed: ["/dashboard", "/patients", "/opd", "/lab", "/pharmacy", "/billing", "/hr", "/admin/users"],
  83  |     forbidden: [],
  84  |   },
  85  | ];
  86  | 
  87  | async function expectOnPath(page: Page, path: string) {
  88  |   await page.waitForURL(new RegExp(`${path}(\\?.*)?$`), { timeout: 10_000 });
  89  |   expect(page.url()).toContain(path);
  90  | }
  91  | 
  92  | async function expectRedirectedFrom(page: Page, blockedPath: string) {
  93  |   await page.goto(blockedPath);
  94  |   // Page guard kicks in: should land on /dashboard (or stay on /login if claims missing)
  95  |   await page.waitForLoadState("networkidle", { timeout: 10_000 }).catch(() => {});
  96  |   const url = page.url();
  97  |   expect(
  98  |     url.includes("/dashboard") || url.includes("/login") || !url.includes(blockedPath),
  99  |     `expected redirect away from ${blockedPath}, but on ${url}`,
> 100 |   ).toBe(true);
      |     ^ Error: expected redirect away from /admin/users, but on http://localhost:5173/admin/users
  101 | }
  102 | 
  103 | for (const j of JOURNEYS) {
  104 |   test.describe(`UI journey — ${j.role}`, () => {
  105 |     test.beforeEach(async ({ page }) => {
  106 |       await routeApiDirect(page);
  107 |       const identity = getE2EIdentity(j.role);
  108 |       await loginAsRole(page, identity.username, identity.password);
  109 |     });
  110 | 
  111 |     test(`lands on /dashboard after login`, async ({ page }) => {
  112 |       await page.goto("/dashboard");
  113 |       await expectOnPath(page, "/dashboard");
  114 |       // Some indicator of the SPA shell loaded
  115 |       await expect(page.locator("body")).toBeVisible();
  116 |     });
  117 | 
  118 |     for (const path of j.allowed) {
  119 |       test(`can reach ${path}`, async ({ page }) => {
  120 |         await page.goto(path);
  121 |         // Allow either the path itself or a default sub-route
  122 |         await page.waitForLoadState("networkidle", { timeout: 15_000 }).catch(() => {});
  123 |         const url = page.url();
  124 |         expect(
  125 |           url.includes(path) || (path === "/dashboard" && url.includes("/dashboard")),
  126 |           `expected to reach ${path}, got ${url}`,
  127 |         ).toBe(true);
  128 |       });
  129 |     }
  130 | 
  131 |     for (const path of j.forbidden) {
  132 |       test(`redirected away from forbidden ${path}`, async ({ page }) => {
  133 |         await expectRedirectedFrom(page, path);
  134 |       });
  135 |     }
  136 |   });
  137 | }
  138 | 
```