# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> facilities_manager: the menu, its screens and its refusals match its permissions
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
            - paragraph [ref=f1e61]: Role check Facilities Manager
            - paragraph [ref=f1e62]: facilities manager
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
          - /url: /housekeeping
          - generic [aria-hidden] [ref=f1e120]: HK
          - generic [ref=f1e121]: Housekeeping
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=f1e130]: Fac
          - generic [ref=f1e131]: Facilities Management
          - button "Add to favourites" [ref=f1e133]
        - link [ref=f1e137] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e140]: Reg
          - generic [ref=f1e141]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e143]
      - generic [ref=f1e147]:
        - separator [ref=f1e148]
        - generic [ref=f1e149]:
          - button "Admin" [expanded] [active] [ref=f1e150] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e153]: Usr
          - generic [ref=f1e159]:
            - link "Documents & Printing" [ref=f1e160] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=f1e163]: Dcs
            - button "Advanced" [ref=f1e165] [cursor=pointer]
    - generic [ref=f1e176]:
      - separator
      - button "Collapse" [ref=f1e178] [cursor=pointer]:
        - paragraph [ref=f1e183]: Collapse
      - paragraph [ref=f1e185]: v3.36.1 · 9d0d3fe · Dec 23, 2026
  - main [ref=f1e186]:
    - navigation "Breadcrumb" [ref=f1e188]:
      - list [ref=f1e189]:
        - listitem [ref=f1e190]:
          - generic [ref=f1e191]: Dashboard
    - generic [ref=f1e193]:
      - generic [ref=f1e195]:
        - generic [ref=f1e196]:
          - generic [aria-hidden] [ref=f1e197]: DB
          - generic [ref=f1e198]:
            - heading "Facilities Manager Dashboard" [level=1] [ref=f1e199]
            - paragraph [ref=f1e200]: Facilities — work orders, equipment PM, indents, compliance
        - button "Choose dashboard widgets" [ref=f1e203] [cursor=pointer]
      - generic [ref=f1e210]:
        - button "Expand Open Work Orders" [ref=f1e212] [cursor=pointer]:
          - generic [ref=f1e213]:
            - paragraph [ref=f1e215]: Open Work Orders
            - paragraph [ref=f1e219]: "0"
        - button "Expand Pending Indents" [ref=f1e221] [cursor=pointer]:
          - generic [ref=f1e222]:
            - paragraph [ref=f1e224]: Pending Indents
            - paragraph [ref=f1e229]: "5"
        - button "Expand Patients admitted" [ref=f1e231] [cursor=pointer]:
          - generic [ref=f1e232]:
            - paragraph [ref=f1e234]: Patients admitted
            - paragraph [ref=f1e240]: "2"
        - button "Expand Staff on Duty" [ref=f1e242] [cursor=pointer]:
          - generic [ref=f1e243]:
            - paragraph [ref=f1e245]: Staff on Duty
            - paragraph [ref=f1e252]: "0"
        - generic [ref=f1e254]:
          - generic [ref=f1e260]:
            - paragraph [ref=f1e261]: Equipment PM Due
            - paragraph [ref=f1e262]: Preventive maintenance due within 7 days
          - generic [ref=f1e263]:
            - paragraph [ref=f1e267]: Couldn't load
            - paragraph [ref=f1e268]: This is a failed request, not an empty result. Refresh to try again.
        - generic [ref=f1e270]:
          - generic [ref=f1e275]:
            - paragraph [ref=f1e276]: Compliance Alerts
            - paragraph [ref=f1e277]: Expiring licenses and compliance items
          - generic [ref=f1e278]:
            - paragraph [ref=f1e282]: Couldn't load
            - paragraph [ref=f1e283]: This is a failed request, not an empty result. Refresh to try again.
        - generic [ref=f1e285]:
          - generic [ref=f1e292]:
            - paragraph [ref=f1e293]: Quick Actions
            - paragraph [ref=f1e294]: Facilities shortcuts
          - generic [ref=f1e295]:
            - button "New Work Order" [ref=f1e296] [cursor=pointer]
            - button "Approve Indent" [ref=f1e302] [cursor=pointer]
            - button "Equipment" [ref=f1e310] [cursor=pointer]
            - button "Fire Safety" [ref=f1e317] [cursor=pointer]
        - generic [ref=f1e324]:
          - generic [ref=f1e325]:
            - generic [ref=f1e331]:
              - paragraph [ref=f1e332]: Occupancy by Ward
              - paragraph [ref=f1e333]: Beds occupied against beds mapped, per ward
            - button "Expand Occupancy by Ward" [ref=f1e334] [cursor=pointer]
          - paragraph [ref=f1e345]: Nothing to show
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