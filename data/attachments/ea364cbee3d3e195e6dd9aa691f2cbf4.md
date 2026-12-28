# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: screens/nav-screens-by-role.spec.ts >> Screens by role (127 gated, 2 ungated) >> /admin/access-requests refuses a role lacking admin.access_requests.list
- Location: e2e/screens/nav-screens-by-role.spec.ts:152:5

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /\/forbidden(?:[?#].*)?$/
Received string:  "http://localhost:5173/admin/access-requests"
Timeout: 15000ms

Call log:
  - Expect "toHaveURL" with timeout 15000ms
    29 × locator resolved to <html lang="en" data-font-scale="100" data-density="comfortable" data-high-contrast="false" data-reduced-motion="false" data-mantine-color-scheme="light">…</html>
       - unexpected value "http://localhost:5173/admin/access-requests"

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
  - text: "2"
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Doctor my735sas
  - paragraph: doctor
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
  - link "Medical Records Add to favourites":
    - /url: /mrd
    - text: Medical Records
    - button "Add to favourites":
      - img
  - link "Regulatory Compliance Add to favourites":
    - /url: /regulatory
    - text: Regulatory Compliance
    - button "Add to favourites":
      - img
  - separator
  - button "Admin" [expanded]:
    - text: Admin
    - img
  - link "Documents & Printing":
    - /url: /admin/documents
  - link "Doctor Schedules":
    - /url: /admin/doctor-schedules
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · 293cee2 · Dec 28, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Administration":
          - /url: /admin
      - listitem: Access Requests
  - heading "IAM Access Requests" [level=1]
  - paragraph: Time-bound module permissions with approval, expiry, and audit trail. Record-level sharing remains Zanzibar/ReBAC.
  - button "Request access":
    - img
    - text: Request access
  - img
  - text: 0 pending
  - img
  - text: "0 active grants Default request window: 8 hours"
  - img
  - paragraph: Normal access
  - img
  - text: Self request Access manager
  - paragraph: Temporary module permissions for shift coverage and routine operations
  - img
  - paragraph: Elevated access
  - img
  - text: Doctor / nurse / staff Hospital admin or super admin
  - paragraph: Admin, security, HR, audit review, NDPS, write-off, concession, PCPNDT, mortality
  - img
  - paragraph: Break-glass
  - img
  - text: Doctor / nurse Audit reviewer
  - paragraph: Patient-scoped emergency access starts immediately and is reviewed after use
  - radiogroup:
    - radio "All"
    - text: All
    - radio "Pending" [checked]
    - text: Pending
    - radio "Approved"
    - text: Approved
    - radio "Rejected"
    - text: Rejected
    - radio "Revoked"
    - text: Revoked
    - radio "Expired"
    - text: Expired
  - table:
    - rowgroup:
      - row "Request Target Modules Permissions Expiry Status":
        - columnheader "Request"
        - columnheader "Target"
        - columnheader "Modules"
        - columnheader "Permissions"
        - columnheader "Expiry"
        - columnheader "Status"
        - columnheader
    - rowgroup
```

# Test source

```ts
  60  |       ...(item.requiredPermission ? [item.requiredPermission] : []),
  61  |       ...(item.requiredPermissions ?? []),
  62  |     ];
  63  |     const permissions = PAGE_GATES[item.path] ?? fromNav;
  64  |     out.push({ path: item.path, label: item.i18nKey, permissions });
  65  |     if (item.children) collect(item.children, out);
  66  |   }
  67  | }
  68  | 
  69  | function screens(): Screen[] {
  70  |   const all: Screen[] = [];
  71  |   for (const group of NAV_GROUPS) collect(group.items, all);
  72  |   const seen = new Set<string>();
  73  |   return all
  74  |     .filter((s) => !s.path.includes(":"))
  75  |     .filter((s) => (seen.has(s.path) ? false : (seen.add(s.path), true)))
  76  |     .sort((a, b) => a.path.localeCompare(b.path));
  77  | }
  78  | 
  79  | const SCREENS = screens();
  80  | const GATED = SCREENS.filter((s) => s.permissions.length > 0);
  81  | const UNGATED = SCREENS.filter((s) => s.permissions.length === 0);
  82  | const NON_BYPASS_ROLES = E2E_ROLE_DEFINITIONS.filter((r) => !r.bypass).map((r) => r.role);
  83  | 
  84  | let ROLE_PERMS = new Map<string, Set<string>>();
  85  | 
  86  | test.beforeAll(async ({ request }) => {
  87  |   const admin = getE2EIdentity("super_admin");
  88  |   const session = await loginForSession(request, admin.username, admin.password);
  89  |   const resp = await request.fetch(`${BASE}/api/setup/roles`, {
  90  |     headers: { cookie: session.cookieHeader, "x-csrf-token": session.csrf },
  91  |   });
  92  |   expect(resp.status(), "fetch roles").toBe(200);
  93  |   const roles: Array<{ code: string; permissions: string[] }> = await resp.json();
  94  |   // A custom role saved with no permission list has `permissions: {}`.
  95  |   ROLE_PERMS = new Map(
  96  |     roles.map((r) => [r.code, new Set(Array.isArray(r.permissions) ? r.permissions : [])]),
  97  |   );
  98  | });
  99  | 
  100 | function roleHolding(perms: string[]): string | undefined {
  101 |   return NON_BYPASS_ROLES.find((role) => perms.some((p) => ROLE_PERMS.get(role)?.has(p)));
  102 | }
  103 | function roleLacking(perms: string[]): string | undefined {
  104 |   return NON_BYPASS_ROLES.find((role) => !perms.some((p) => ROLE_PERMS.get(role)?.has(p)));
  105 | }
  106 | 
  107 | async function signInAs(page: Page, role: string) {
  108 |   const identity = getE2EIdentity(role);
  109 |   await loginAsRole(page, identity.username, identity.password);
  110 | }
  111 | 
  112 | function pathRegex(path: string): RegExp {
  113 |   return new RegExp(`${path.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")}(?:[?#].*)?$`);
  114 | }
  115 | 
  116 | test.describe(`Screens by role (${GATED.length} gated, ${UNGATED.length} ungated)`, () => {
  117 |   test.beforeEach(async ({ page }) => {
  118 |     await routeApiDirect(page);
  119 |   });
  120 |   test.afterEach(async ({ page }) => {
  121 |     await page.unrouteAll({ behavior: "ignoreErrors" });
  122 |   });
  123 | 
  124 |   for (const screen of GATED) {
  125 |     test(`${screen.path} renders for a role holding ${screen.permissions[0]}`, async ({ page }) => {
  126 |       const role = roleHolding(screen.permissions);
  127 |       test.skip(!role, `no non-bypass role holds ${screen.permissions.join(" | ")}`);
  128 |       const serverFailures: string[] = [];
  129 |       const pageErrors: string[] = [];
  130 |       page.on("response", (r) => {
  131 |         if (new URL(r.url()).pathname.startsWith("/api/") && r.status() >= 500) {
  132 |           serverFailures.push(`${r.status()} ${r.url()}`);
  133 |         }
  134 |       });
  135 |       // The notifications socket cannot be proxied by route interception and
  136 |       // closes with "WebSocket closed without opened" on every screen. That is
  137 |       // the harness, not the page.
  138 |       page.on("pageerror", (e) => {
  139 |         if (!/WebSocket closed/.test(e.message)) pageErrors.push(e.message);
  140 |       });
  141 | 
  142 |       await signInAs(page, role ?? "");
  143 |       await page.goto(screen.path);
  144 |       await expect(page).toHaveURL(pathRegex(ALIASES[screen.path] ?? screen.path));
  145 |       await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  146 |       await expect(page.locator("main")).toBeVisible();
  147 |       await expect(page.locator(".page-content")).not.toBeEmpty({ timeout: 10_000 });
  148 |       expect(serverFailures, "no API 5xx behind the screen").toEqual([]);
  149 |       expect(pageErrors, "no uncaught error on the screen").toEqual([]);
  150 |     });
  151 | 
  152 |     test(`${screen.path} refuses a role lacking ${screen.permissions[0]}`, async ({ page }) => {
  153 |       const role = roleLacking(screen.permissions);
  154 |       test.skip(!role, `every non-bypass role holds ${screen.permissions.join(" | ")}`);
  155 |       await signInAs(page, role ?? "");
  156 |       await page.goto(screen.path);
  157 |       // The gate shows the access-denied screen naming what was needed.
  158 |       // Landing anywhere else is a screen offered to someone the server
  159 |       // will refuse — or a refusal the user cannot read.
> 160 |       await expect(page).toHaveURL(/\/forbidden(?:[?#].*)?$/, { timeout: 15_000 });
      |                          ^ Error: expect(page).toHaveURL(expected) failed
  161 |       await expect(
  162 |         page.getByRole("heading", { name: "You don't have access to this page" }),
  163 |       ).toBeVisible();
  164 |       await expect(page.getByText(screen.permissions[0] ?? "", { exact: true })).toBeVisible();
  165 |     });
  166 |   }
  167 | 
  168 |   for (const screen of UNGATED) {
  169 |     test(`${screen.path} is reachable by nav but declares no permission`, async () => {
  170 |       // Recorded, not hidden: a nav entry without a permission is a screen
  171 |       // this matrix cannot judge. The link check owns the page's own gate.
  172 |       test.info().annotations.push({ type: "ungated", description: screen.path });
  173 |       expect(screen.permissions).toEqual([]);
  174 |     });
  175 |   }
  176 | });
  177 | 
```