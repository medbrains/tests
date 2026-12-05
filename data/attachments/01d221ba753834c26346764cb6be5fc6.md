# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: screens/nav-screens-by-role.spec.ts >> Screens by role (126 gated, 2 ungated) >> /long-term-care refuses a role lacking ipd.nursing_assessment.list
- Location: e2e/screens/nav-screens-by-role.spec.ts:152:5

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('ipd.nursing_assessment.list', { exact: true })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('ipd.nursing_assessment.list', { exact: true }) with timeout 10000ms
  - waiting for getByText('ipd.nursing_assessment.list', { exact: true })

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
  - checkbox "Switch to light mode" [checked]
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Doctor mxa9vx3s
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
      - listitem: Forbidden
  - paragraph: 403 · access denied
  - heading "You don't have access to this page" [level=1]
  - paragraph: Signed in as E2E Doctor mxa9vx3s (Doctor). Your account does not include the permission this page needs. Nothing was opened or changed.
  - paragraph:
    - text: "Page:"
    - code: /long-term-care
  - paragraph: Needs
  - paragraph: View MDS assessments
  - paragraph: specialty.ltc.mds.list
  - button "Request access":
    - img
    - text: Request access
  - button "Go back":
    - img
    - text: Go back
  - button "Go to dashboard":
    - img
    - text: Go to dashboard
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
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
  160 |       await expect(page).toHaveURL(/\/forbidden(?:[?#].*)?$/, { timeout: 15_000 });
  161 |       await expect(
  162 |         page.getByRole("heading", { name: "You don't have access to this page" }),
  163 |       ).toBeVisible();
> 164 |       await expect(page.getByText(screen.permissions[0] ?? "", { exact: true })).toBeVisible();
      |                                                                                  ^ Error: expect(locator).toBeVisible() failed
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