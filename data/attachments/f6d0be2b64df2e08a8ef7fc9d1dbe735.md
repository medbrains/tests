# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> pharmacist: the menu, its screens and its refusals match its permissions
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
            - paragraph [ref=f1e18]: Search...
            - generic [ref=f1e19]: ⌘K
        - button "Help" [ref=f1e20] [cursor=pointer]
        - button "Notes" [ref=f1e25] [cursor=pointer]
        - button "Notifications" [ref=f1e31] [cursor=pointer]
        - generic [ref=f1e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f1e47] [cursor=pointer]
        - separator [ref=f1e55]
        - generic [ref=f1e56] [cursor=pointer]:
          - generic [ref=f1e57]: R
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Role check Pharmacist
            - paragraph [ref=f1e61]: pharmacist
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Core" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - generic [ref=f1e83]:
        - link [ref=f1e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e87]: DB
          - generic [ref=f1e88]: Dashboard
          - button "Add to favourites" [ref=f1e90]
        - link [ref=f1e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f1e100]: Approvals
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e109]: HP
          - generic [ref=f1e110]: Health Pulse
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e119]: Reg
          - generic [ref=f1e120]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e122]
      - generic [ref=f1e126]:
        - separator [ref=f1e127]
        - generic [ref=f1e128]:
          - button "Admin" [expanded] [active] [ref=f1e129] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e132]: Usr
          - generic [ref=f1e138]:
            - link "Documents & Printing" [ref=f1e139] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=f1e142]: Dcs
            - button "Advanced" [ref=f1e144] [cursor=pointer]
    - generic [ref=f1e155]:
      - separator
      - button "Collapse" [ref=f1e157] [cursor=pointer]:
        - paragraph [ref=f1e162]: Collapse
      - paragraph [ref=f1e164]: v3.35.8 · a2e5c8d · Dec 7, 2026
  - main [ref=f1e165]:
    - navigation "Breadcrumb" [ref=f1e167]:
      - list [ref=f1e168]:
        - listitem [ref=f1e169]:
          - generic [ref=f1e170]: Dashboard
    - generic [ref=f1e172]:
      - generic [ref=f1e174]:
        - generic [ref=f1e175]:
          - generic [aria-hidden] [ref=f1e176]: DB
          - generic [ref=f1e177]:
            - heading "Pharmacist Dashboard" [level=1] [ref=f1e178]
            - paragraph [ref=f1e179]: Pharmacy — pending prescriptions, stock alerts, NDPS register
        - button "Choose dashboard widgets" [ref=f1e182] [cursor=pointer]
      - generic [ref=f1e189]:
        - button "Expand Pending Rx" [ref=f1e191] [cursor=pointer]:
          - generic [ref=f1e192]:
            - paragraph [ref=f1e194]: Pending Rx
            - paragraph [ref=f1e200]: "2"
        - button "Expand Dispensed Today" [ref=f1e202] [cursor=pointer]:
          - generic [ref=f1e203]:
            - paragraph [ref=f1e205]: Dispensed Today
            - paragraph [ref=f1e209]: "5"
        - button "Expand Total Patients" [ref=f1e211] [cursor=pointer]:
          - generic [ref=f1e212]:
            - paragraph [ref=f1e214]: Total Patients
            - paragraph [ref=f1e221]: "12"
        - button "Expand Pending Lab" [ref=f1e223] [cursor=pointer]:
          - generic [ref=f1e224]:
            - paragraph [ref=f1e226]: Pending Lab
            - paragraph [ref=f1e230]: "2"
        - generic [ref=f1e232]:
          - generic [ref=f1e233]:
            - generic [ref=f1e237]:
              - paragraph [ref=f1e238]: Stock Alerts
              - paragraph [ref=f1e239]: Low stock and near-expiry drugs
            - button "Expand Stock Alerts" [ref=f1e240] [cursor=pointer]
          - generic [ref=f1e251]:
            - paragraph [ref=f1e252]: Paracetamol
            - paragraph [ref=f1e253]: Ibuprofen
            - paragraph [ref=f1e254]: Diclofenac Sodium
            - paragraph [ref=f1e255]: Aceclofenac
            - paragraph [ref=f1e256]: Tramadol HCl
            - paragraph [ref=f1e257]: Amoxicillin
            - paragraph [ref=f1e258]: Amoxicillin-Clavulanic Acid
            - paragraph [ref=f1e259]: Azithromycin
        - generic [ref=f1e261]:
          - generic [ref=f1e262]:
            - generic [ref=f1e266]:
              - paragraph [ref=f1e267]: NDPS Register
              - paragraph [ref=f1e268]: Recent controlled substance entries
            - button "Expand NDPS Register" [ref=f1e269] [cursor=pointer]
          - paragraph [ref=f1e280]: Nothing to show
        - generic [ref=f1e282]:
          - generic [ref=f1e289]:
            - paragraph [ref=f1e290]: Quick Actions
            - paragraph [ref=f1e291]: Pharmacy shortcuts
          - generic [ref=f1e292]:
            - button "Dispense" [ref=f1e293] [cursor=pointer]
            - button "Stock Check" [ref=f1e300] [cursor=pointer]
            - button "NDPS Entry" [ref=f1e309] [cursor=pointer]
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