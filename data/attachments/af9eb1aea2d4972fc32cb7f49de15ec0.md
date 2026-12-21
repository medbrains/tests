# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> admission_team: the menu, its screens and its refusals match its permissions
- Location: e2e/journeys/role-access.spec.ts:82:3

# Error details

```
Error: admission_team's menu

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 5

  Object {
    "extra": Array [],
-   "missing": Array [],
+   "missing": Array [
+     "/insurance",
+     "/lms",
+     "/reports",
+   ],
  }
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
            - paragraph [ref=f1e61]: Role check Admission Team
            - paragraph [ref=f1e62]: admission team
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - link "All apps" [ref=f1e68] [cursor=pointer]:
          - /url: /home
        - separator
      - link "Reports Center" [ref=f1e75] [cursor=pointer]:
        - /url: /reports
        - generic [aria-hidden] [ref=f1e77]: Rep
    - generic [ref=f1e78]:
      - separator
      - button "Expand" [ref=f1e80] [cursor=pointer]
      - paragraph [ref=f1e86]: v3.36.1
  - main [ref=f1e87]:
    - navigation "Breadcrumb" [ref=f1e89]:
      - list [ref=f1e90]:
        - listitem [ref=f1e91]:
          - generic [ref=f1e92]: Reports Center
    - generic [ref=f1e94]:
      - generic [ref=f1e97]:
        - generic [aria-hidden] [ref=f1e98]: Rep
        - generic [ref=f1e99]:
          - heading "Reporting Command Center" [level=1] [ref=f1e100]
          - paragraph [ref=f1e101]: Native MedBrains reports for hospital operations, NABH evidence, finance, outreach, security, body maps, and predictive workbenches
      - generic [ref=f1e103]:
        - generic [ref=f1e104]:
          - textbox "Search chart, module, source table, KPI, NABH, ABHA, NDPS, DICOM, camp, village..." [ref=f1e111]
          - generic [ref=f1e112]:
            - button "All priority" [ref=f1e113] [cursor=pointer]
            - button "P1" [ref=f1e116] [cursor=pointer]
            - button "P2" [ref=f1e119] [cursor=pointer]
            - button "P3" [ref=f1e122] [cursor=pointer]
        - generic [ref=f1e125]:
          - button "All readiness" [ref=f1e126] [cursor=pointer]
          - button "Live API" [ref=f1e129] [cursor=pointer]
          - button "Query buildable" [ref=f1e132] [cursor=pointer]
          - button "Derived view" [ref=f1e135] [cursor=pointer]
          - button "Predictive" [ref=f1e138] [cursor=pointer]
          - button "Capture needed" [ref=f1e141] [cursor=pointer]
        - paragraph [ref=f1e144]: Showing 1 of 12 report surfaces. Backend registry returned 12 permission-visible reports with source tables, drilldowns, export mode, and readiness.
      - generic [ref=f1e145]:
        - generic [ref=f1e147]:
          - generic [ref=f1e155] [cursor=pointer]:
            - text: Executive Command
            - generic [ref=f1e156]: Hospital operating board · 1 charts
          - generic [ref=f1e163] [cursor=pointer]:
            - text: IPD
            - generic [ref=f1e164]: Inpatient capacity and care flow · 4 charts
          - generic [ref=f1e172] [cursor=pointer]:
            - text: Body and Clinical Maps
            - generic [ref=f1e173]: Anatomy-aware clinical burden · 2 charts
          - generic [ref=f1e180] [cursor=pointer]:
            - text: ICU / Critical Care
            - generic [ref=f1e181]: High-acuity capacity and deterioration signals · 1 charts
          - generic [ref=f1e188] [cursor=pointer]:
            - text: MRD / Medical Records
            - generic [ref=f1e189]: Record completion, coding, and legal readiness · 1 charts
          - generic [ref=f1e197] [cursor=pointer]:
            - text: Security and Data Quality
            - generic [ref=f1e198]: Trust, identity, and digital governance · 1 charts
          - generic [ref=f1e205] [cursor=pointer]:
            - text: Predictive Models
            - generic [ref=f1e206]: Decision-support forecasts · 1 charts
          - generic [ref=f1e214] [cursor=pointer]:
            - text: NMC Overlay
            - generic [ref=f1e215]: Teaching hospital evidence · 1 charts
        - generic [ref=f1e218]:
          - generic [ref=f1e219]:
            - generic [ref=f1e226]:
              - paragraph [ref=f1e227]: Hospital operating board
              - heading "Executive Command" [level=3] [ref=f1e228]
              - paragraph [ref=f1e229]: Leadership view of capacity, queues, money, diagnostics, and safety red flags.
            - generic [ref=f1e230]:
              - generic [ref=f1e231]: 1 charts
              - generic [ref=f1e233]: 1 P1
          - generic [ref=f1e238]:
            - paragraph [ref=f1e239]: Occupancy and queue pressure
            - alert "This report didn't load" [ref=f1e240]:
              - generic [ref=f1e246]:
                - generic [ref=f1e247]: This report didn't load
                - generic [ref=f1e249]:
                  - text: You don't have access to this. Ask your administrator.
                  - button "Retry" [ref=f1e250] [cursor=pointer]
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
  49  |     for (const toggle of await panel.locator("button[aria-expanded='false']").all()) await toggle.click();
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
> 96  |     expect({ missing, extra }, `${role}'s menu`).toEqual({ missing: [], extra: [] });
      |                                                  ^ Error: admission_team's menu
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