# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> medical_superintendent: the menu, its screens and its refusals match its permissions
- Location: e2e/journeys/role-access.spec.ts:82:3

# Error details

```
Test timeout of 600000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByTestId('app-sidebar').locator('button[aria-expanded=\'false\']').nth(1)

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
          - generic [ref=f1e58]: R
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: Role check Medical Superintendent
            - paragraph [ref=f1e62]: medical superintendent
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
          - /url: /health-intel
          - generic [aria-hidden] [ref=f1e120]: HI
          - generic [ref=f1e121]: Health intelligence
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=f1e133]: MedBrains access
          - button "Add to favourites" [ref=f1e135]
        - link [ref=f1e139] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f1e142]: QA
          - generic [ref=f1e143]: Quality
          - button "Add to favourites" [ref=f1e145]
      - generic [ref=f1e149]:
        - separator [ref=f1e150]
        - generic [ref=f1e151]:
          - button "Admin" [expanded] [active] [ref=f1e152] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e155]: Usr
          - generic [ref=f1e161]:
            - link "NABH Indicators" [ref=f1e162] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f1e165]: NB
            - button "Advanced" [ref=f1e167] [cursor=pointer]
    - generic [ref=f1e178]:
      - separator
      - button "Collapse" [ref=f1e180] [cursor=pointer]:
        - paragraph [ref=f1e185]: Collapse
      - paragraph [ref=f1e187]: v3.36.1 · db73ce2 · Dec 14, 2026
  - main [ref=f1e188]:
    - navigation "Breadcrumb" [ref=f1e190]:
      - list [ref=f1e191]:
        - listitem [ref=f1e192]:
          - generic [ref=f1e193]: Dashboard
    - generic [ref=f1e195]:
      - generic [ref=f1e197]:
        - generic [ref=f1e198]:
          - generic [aria-hidden] [ref=f1e199]: DB
          - generic [ref=f1e200]:
            - heading "Hospital Overview" [level=1] [ref=f1e201]
            - paragraph [ref=f1e202]: Default dashboard for all staff — key metrics at a glance
        - button "Choose dashboard widgets" [ref=f1e205] [cursor=pointer]
      - generic [ref=f1e212]:
        - button "Expand Active Admissions" [ref=f1e214] [cursor=pointer]:
          - generic [ref=f1e215]:
            - paragraph [ref=f1e217]: Active Admissions
            - paragraph [ref=f1e223]: "2"
        - generic [ref=f1e225]:
          - generic [ref=f1e226]:
            - generic [ref=f1e232]:
              - paragraph [ref=f1e233]: Recent Admissions
              - paragraph [ref=f1e234]: Last 10 IPD admissions
            - button "Expand Recent Admissions" [ref=f1e235] [cursor=pointer]
          - table [ref=f1e246]:
            - rowgroup [ref=f1e247]:
              - row [ref=f1e248]:
                - columnheader "patient name" [ref=f1e249]
                - columnheader "department" [ref=f1e250]
                - columnheader "bed" [ref=f1e251]
                - columnheader "admitted at" [ref=f1e252]
            - rowgroup [ref=f1e253]:
              - row [ref=f1e254]:
                - cell "E2E1797268716735 Patient1797268716735" [ref=f1e255]
                - cell "Emergency Medicine" [ref=f1e256]
                - cell "ER Obs Bed 2" [ref=f1e257]
                - cell "Dec 14, 2026, 05:18 PM" [ref=f1e258]
              - row [ref=f1e259]:
                - cell "E2E1797268685141 Patient1797268685141" [ref=f1e260]
                - cell "Emergency Medicine" [ref=f1e261]
                - cell "ER Obs Bed 1" [ref=f1e262]
                - cell "Dec 14, 2026, 05:18 PM" [ref=f1e263]
              - row [ref=f1e264]:
                - cell "E2E1797268202055 Patient1797268202055" [ref=f1e265]
                - cell "Emergency Medicine" [ref=f1e266]
                - cell "ER Obs Bed 1" [ref=f1e267]
                - cell "Dec 14, 2026, 05:10 PM" [ref=f1e268]
              - row [ref=f1e269]:
                - cell "Smoke Patient" [ref=f1e270]
                - cell "General Medicine" [ref=f1e271]
                - cell "—" [ref=f1e272]
                - cell "Dec 14, 2026, 05:09 PM" [ref=f1e273]
        - generic [ref=f1e275]:
          - generic [ref=f1e282]:
            - paragraph [ref=f1e283]: Quick Actions
            - paragraph [ref=f1e284]: Frequently used actions
          - paragraph [ref=f1e286]: No actions available
```

# Test source

```ts
  1   | /**
  2   |  * Every role sees what its permissions allow — no more, no less (#4804).
  3   |  *
  4   |  * For each built-in role (administrators bypass every check, so they are left
  5   |  * out): a new member of staff in that role signs in; the side panel must list
  6   |  * exactly the screens the screen registry opens for their permissions (the
  7   |  * permissions come from the server, the screens from APP_SCREENS, which the
  8   |  * menu itself is built from); each of those screens must open without a
  9   |  * refusal or a crash; and typing the address of a sensitive screen they may
  10  |  * not use must be refused.
  11  |  *
  12  |  * The panel lists one app at a time (the launcher replaced the whole-menu
  13  |  * sidebar), so the menu is read panel by panel: the core one, then each app's.
  14  |  *
  15  |  *   npx playwright test e2e/journeys/role-access.spec.ts --workers=4
  16  |  *   ROLE=nurse npx playwright test e2e/journeys/role-access.spec.ts
  17  |  */
  18  | import { APP_SCREENS, type AppScreen, ROLE_TEMPLATES } from "@medbrains/types";
  19  | import type { Page } from "@playwright/test";
  20  | import { expect, test } from "./support/world";
  21  | 
  22  | /** The menu's screens. Developer screens are listed only by a development build, so they are left out. */
  23  | const MENU = APP_SCREENS.filter((s) => s.group !== "dev_only");
  24  | /** The screens a leak would hurt most, probed by address when not allowed. */
  25  | const SENSITIVE = ["/admin/users", "/audit", "/billing", "/mrd", "/pharmacy", "/lab", "/ipd", "/hr/payroll"];
  26  | const ADMINS = new Set(["super_admin", "hospital_admin"]);
  27  | const ROLES = Object.keys(ROLE_TEMPLATES).filter(
  28  |   (role) => !ADMINS.has(role) && (!process.env.ROLE || process.env.ROLE === role),
  29  | );
  30  | 
  31  | /** The menu's rule (launcherModel `isItemVisible`): the single code, any one of the list, the app on. */
  32  | function opens(screen: AppScreen, granted: Set<string>, off: Set<string>): boolean {
  33  |   if (screen.brick && off.has(screen.brick)) return false;
  34  |   return (
  35  |     (!screen.permission || granted.has(screen.permission)) &&
  36  |     (screen.anyOf.length === 0 || screen.anyOf.some((p) => granted.has(p)))
  37  |   );
  38  | }
  39  | 
  40  | /** The menu links in the side panel as it stands, with Administration and Advanced opened. */
  41  | async function panelPaths(page: Page): Promise<string[]> {
  42  |   const panel = page.getByTestId("app-sidebar");
  43  |   if ((await panel.getAttribute("data-mode")) === "rail") {
  44  |     await panel.getByRole("button", { name: "Expand" }).click();
  45  |   }
  46  |   await expect(panel.locator("a[href='/home']")).toBeVisible();
  47  |   // Administration holds its pages, and Advanced the rest: two levels, opened outermost first.
  48  |   for (let depth = 0; depth < 2; depth += 1) {
> 49  |     for (const toggle of await panel.locator("button[aria-expanded='false']").all()) await toggle.click();
      |                                                                                                   ^ Error: locator.click: Target page, context or browser has been closed
  50  |   }
  51  |   return panel.locator("a[href^='/']").evaluateAll((links) => links.map((a) => a.getAttribute("href") ?? ""));
  52  | }
  53  | 
  54  | /**
  55  |  * Every menu screen the person is shown: the core panel (on the dashboard), then the panel of
  56  |  * each app they have a screen in, entered at that app's first screen.
  57  |  */
  58  | async function menuPaths(page: Page, allowed: AppScreen[]): Promise<Set<string>> {
  59  |   const known = new Set(MENU.map((s) => s.path));
  60  |   const doors = new Map<string | null, string>([[null, "/dashboard"]]);
  61  |   for (const s of allowed) if (s.brick && !doors.has(s.brick)) doors.set(s.brick, s.path);
  62  |   const shown = new Set<string>();
  63  |   for (const door of doors.values()) {
  64  |     await visit(page, door);
  65  |     for (const href of await panelPaths(page)) if (known.has(href)) shown.add(href);
  66  |   }
  67  |   return shown;
  68  | }
  69  | 
  70  | /** Move inside the app (as a user does) rather than reloading it per screen. */
  71  | async function visit(page: Page, path: string): Promise<void> {
  72  |   await page.evaluate((to) => {
  73  |     window.history.pushState({}, "", to);
  74  |     window.dispatchEvent(new PopStateEvent("popstate"));
  75  |   }, path);
  76  |   await page.waitForTimeout(600);
  77  | }
  78  | 
  79  | test.describe.configure({ mode: "parallel" });
  80  | 
  81  | for (const role of ROLES) {
  82  |   test(`${role}: the menu, its screens and its refusals match its permissions`, async ({ hospital }) => {
  83  |     test.setTimeout(600_000);
  84  |     const { page } = await hospital.newStaff(role, `Role check ${ROLE_TEMPLATES[role].label}`);
  85  |     const me = await (await page.request.get("/api/auth/me")).json();
  86  |     const granted = new Set<string>(me.permissions ?? []);
  87  |     const off = new Set<string>(me.disabled_modules ?? []);
  88  |     const allowed = MENU.filter((m) => opens(m, granted, off));
  89  |     const expected = new Set(allowed.map((m) => m.path));
  90  | 
  91  |     // The menu: exactly the screens the role opens.
  92  |     await page.goto("/dashboard");
  93  |     const shown = await menuPaths(page, allowed);
  94  |     const missing = [...expected].filter((p) => !shown.has(p));
  95  |     const extra = [...shown].filter((p) => !expected.has(p));
  96  |     expect({ missing, extra }, `${role}'s menu`).toEqual({ missing: [], extra: [] });
  97  | 
  98  |     // Each of its screens opens: no refusal, no crash.
  99  |     const broken: string[] = [];
  100 |     for (const path of expected) {
  101 |       await visit(page, path);
  102 |       if (/\/forbidden/.test(page.url())) broken.push(`${path} refused`);
  103 |       else if (await page.getByText("Screen unavailable").isVisible()) broken.push(`${path} crashed`);
  104 |     }
  105 |     expect(broken, `${role}'s screens that should open`).toEqual([]);
  106 | 
  107 |     // Sensitive screens it may not use are refused even by address.
  108 |     const leaked: string[] = [];
  109 |     for (const path of SENSITIVE.filter((p) => MENU.some((m) => m.path === p) && !expected.has(p))) {
  110 |       await page.goto(path); // a typed address: a full load
  111 |       const refused = await page
  112 |         .waitForURL(/\/forbidden/, { timeout: 10_000 })
  113 |         .then(() => true)
  114 |         .catch(() => false);
  115 |       if (!refused) leaked.push(path);
  116 |     }
  117 |     expect(leaked, `${role} reached screens by address`).toEqual([]);
  118 |   });
  119 | }
  120 | 
```