# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> pharmacist: the menu, its screens and its refusals match its permissions
- Location: e2e/journeys/role-access.spec.ts:82:3

# Error details

```
Error: pharmacist's menu

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 12

  Object {
    "extra": Array [],
-   "missing": Array [],
+   "missing": Array [
+     "/pharmacy",
+     "/ward-stock",
+     "/pharmacy/finance",
+     "/pharmacy/fulfilment",
+     "/pharmacy/deliveries",
+     "/pharmacy/online-orders",
+     "/pharmacy/h1-register",
+     "/pharmacy/quarantine",
+     "/pharmacy/nppa-ceilings",
+     "/pharmacy/dispatch",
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
            - paragraph [ref=f1e61]: Role check Pharmacist
            - paragraph [ref=f1e62]: pharmacist
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Reports & Analytics" [level=2] [ref=f1e76]
        - link "All apps" [ref=f1e77] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e85]
      - link [ref=f1e87] [cursor=pointer]:
        - /url: /reports
        - generic [aria-hidden] [ref=f1e90]: Rep
        - generic [ref=f1e91]: Reports Center
        - button "Add to favourites" [ref=f1e93]
    - generic [ref=f1e97]:
      - separator
      - button "Collapse" [ref=f1e99] [cursor=pointer]:
        - paragraph [ref=f1e104]: Collapse
      - paragraph [ref=f1e106]: v3.36.1 · 293cee2 · Dec 28, 2026
  - main [ref=f1e107]:
    - navigation "Breadcrumb" [ref=f1e109]:
      - list [ref=f1e110]:
        - listitem [ref=f1e111]:
          - generic [ref=f1e112]: Reports Center
    - generic [ref=f1e114]:
      - generic [ref=f1e117]:
        - generic [aria-hidden] [ref=f1e118]: Rep
        - generic [ref=f1e119]:
          - heading "Reporting Command Center" [level=1] [ref=f1e120]
          - paragraph [ref=f1e121]: Native MedBrains reports for hospital operations, NABH evidence, finance, outreach, security, body maps, and predictive workbenches
      - generic [ref=f1e123]:
        - generic [ref=f1e124]:
          - textbox "Search chart, module, source table, KPI, NABH, ABHA, NDPS, DICOM, camp, village..." [ref=f1e131]
          - generic [ref=f1e132]:
            - button "All priority" [ref=f1e133] [cursor=pointer]
            - button "P1" [ref=f1e136] [cursor=pointer]
            - button "P2" [ref=f1e139] [cursor=pointer]
            - button "P3" [ref=f1e142] [cursor=pointer]
        - generic [ref=f1e145]:
          - button "All readiness" [ref=f1e146] [cursor=pointer]
          - button "Live API" [ref=f1e149] [cursor=pointer]
          - button "Query buildable" [ref=f1e152] [cursor=pointer]
          - button "Derived view" [ref=f1e155] [cursor=pointer]
          - button "Predictive" [ref=f1e158] [cursor=pointer]
          - button "Capture needed" [ref=f1e161] [cursor=pointer]
        - paragraph [ref=f1e164]: Showing 4 of 9 report surfaces. Backend registry returned 9 permission-visible reports with source tables, drilldowns, export mode, and readiness.
      - generic [ref=f1e165]:
        - generic [ref=f1e167]:
          - generic [ref=f1e174] [cursor=pointer]:
            - text: Pharmacy
            - generic [ref=f1e175]: Medication continuity, safety, and stock control · 4 charts
          - generic [ref=f1e183] [cursor=pointer]:
            - text: Body and Clinical Maps
            - generic [ref=f1e184]: Anatomy-aware clinical burden · 2 charts
          - generic [ref=f1e191] [cursor=pointer]:
            - text: MRD / Medical Records
            - generic [ref=f1e192]: Record completion, coding, and legal readiness · 1 charts
          - generic [ref=f1e200] [cursor=pointer]:
            - text: Security and Data Quality
            - generic [ref=f1e201]: Trust, identity, and digital governance · 1 charts
          - generic [ref=f1e208] [cursor=pointer]:
            - text: Predictive Models
            - generic [ref=f1e209]: Decision-support forecasts · 1 charts
        - generic [ref=f1e212]:
          - generic [ref=f1e213]:
            - generic [ref=f1e219]:
              - paragraph [ref=f1e220]: Medication continuity, safety, and stock control
              - heading "Pharmacy" [level=3] [ref=f1e221]
              - paragraph [ref=f1e222]: Fulfillment, stockout risk, NDPS compliance, returns, ADRs, and leakage.
            - generic [ref=f1e223]:
              - generic [ref=f1e224]: 4 charts
              - generic [ref=f1e226]: 4 P1
          - generic [ref=f1e228]:
            - generic [ref=f1e231]:
              - generic [ref=f1e232]:
                - generic [ref=f1e233]:
                  - generic [ref=f1e234]:
                    - paragraph [ref=f1e235]: Prescription fulfillment and turnaround
                    - paragraph [ref=f1e236]: P1 daily · Query buildable · Source not wired
                  - paragraph [ref=f1e237]: Ordered vs dispensed, partial fills, substitutions, and dispense time.
                - generic [ref=f1e238]:
                  - button "Expand Prescription fulfillment and turnaround" [ref=f1e239] [cursor=pointer]
                  - button "Prescription fulfillment and turnaround actions" [ref=f1e250] [cursor=pointer]
              - generic [ref=f1e256]:
                - button "View details" [ref=f1e257] [cursor=pointer]
                - paragraph [ref=f1e268]: This report is not connected to data yet, so it has no chart. Its readiness above says what it needs.
            - generic [ref=f1e270]:
              - img "Loading" [ref=f1e272]
              - generic [ref=f1e278]:
                - generic [ref=f1e279]:
                  - generic [ref=f1e280]:
                    - generic [ref=f1e281]:
                      - paragraph [ref=f1e282]: Stockout risk, near-expiry, days on hand
                      - paragraph [ref=f1e283]: P1 daily · Live API
                    - paragraph [ref=f1e284]: At-risk SKUs, expiry exposure, and replenishment urgency.
                  - generic [ref=f1e285]:
                    - button "Expand Stockout risk, near-expiry, days on hand" [ref=f1e286] [cursor=pointer]
                    - button "Stockout risk, near-expiry, days on hand actions" [ref=f1e297] [cursor=pointer]
                - generic [ref=f1e303]:
                  - button "View details" [ref=f1e304] [cursor=pointer]
                  - paragraph [ref=f1e315]: Loading…
            - generic [ref=f1e318]:
              - generic [ref=f1e319]:
                - generic [ref=f1e320]:
                  - generic [ref=f1e321]:
                    - paragraph [ref=f1e322]: NDPS and high-risk medication compliance
                    - paragraph [ref=f1e323]: P1 daily · Live API · Source not wired
                  - paragraph [ref=f1e324]: Controlled-drug issue logs, dual-check completion, and variance.
                - generic [ref=f1e325]:
                  - button "Expand NDPS and high-risk medication compliance" [ref=f1e326] [cursor=pointer]
                  - button "NDPS and high-risk medication compliance actions" [ref=f1e337] [cursor=pointer]
              - generic [ref=f1e343]:
                - button "View details" [ref=f1e344] [cursor=pointer]
                - paragraph [ref=f1e355]: This report is not connected to data yet, so it has no chart. Its readiness above says what it needs.
            - generic [ref=f1e358]:
              - generic [ref=f1e359]:
                - generic [ref=f1e360]:
                  - generic [ref=f1e361]:
                    - paragraph [ref=f1e362]: Medication safety, ADRs, returns and margin leakage
                    - paragraph [ref=f1e363]: P1 daily · Live API · Source not wired
                  - paragraph [ref=f1e364]: High-risk alerts, error/ADR trend, returns, and credit leakage.
                - generic [ref=f1e365]:
                  - button "Expand Medication safety, ADRs, returns and margin leakage" [ref=f1e366] [cursor=pointer]
                  - button "Medication safety, ADRs, returns and margin leakage actions" [ref=f1e377] [cursor=pointer]
              - generic [ref=f1e383]:
                - button "View details" [ref=f1e384] [cursor=pointer]
                - paragraph [ref=f1e395]: This report is not connected to data yet, so it has no chart. Its readiness above says what it needs.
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
      |                                                  ^ Error: pharmacist's menu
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