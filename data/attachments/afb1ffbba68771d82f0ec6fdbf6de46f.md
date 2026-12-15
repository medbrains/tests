# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: robustness/crawl.spec.ts >> doctor: every page in their sidebar opens and works
- Location: e2e/robustness/crawl.spec.ts:80:3

# Error details

```
Error: doctor: problems a user would meet

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 18

- Array []
+ Array [
+   Object {
+     "page": "/mrd",
+     "what": "403 GET /api/mrd/storage-locations",
+   },
+   Object {
+     "page": "/mrd",
+     "what": "console error: Failed to load resource: the server responded with a status of 403 (Forbidden)",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "403 GET /api/mrd/storage-locations",
+   },
+   Object {
+     "page": "/mrd › Case Sheets",
+     "what": "console error: Failed to load resource: the server responded with a status of 403 (Forbidden)",
+   },
+ ]
```

# Page snapshot

```yaml
- generic [ref=f14e3]:
  - banner [ref=f14e4]:
    - generic [ref=f14e5]:
      - paragraph [ref=f14e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f14e10]:
        - separator [ref=f14e11]
        - button "Search... ⌘K" [ref=f14e12] [cursor=pointer]:
          - generic [ref=f14e13]:
            - paragraph [ref=f14e19]: Search...
            - generic [ref=f14e20]: ⌘K
        - button "Help" [ref=f14e21] [cursor=pointer]
        - button "Notes" [ref=f14e26] [cursor=pointer]
        - generic [ref=f14e31]:
          - generic [ref=f14e32]: "7"
          - button "Notifications" [ref=f14e33] [cursor=pointer]
        - generic [ref=f14e38] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f14e49] [cursor=pointer]
        - separator [ref=f14e57]
        - generic [ref=f14e58] [cursor=pointer]:
          - generic [ref=f14e59]: E
          - generic [ref=f14e61]:
            - paragraph [ref=f14e62]: E2E Doctor mxp7vp8e
            - paragraph [ref=f14e63]: doctor
  - navigation [ref=f14e64]:
    - generic [ref=f14e67]:
      - generic [ref=f14e68]:
        - heading "OPD / Outpatient" [level=2] [ref=f14e75]
        - link "All apps" [ref=f14e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=f14e84]
      - generic [ref=f14e85]:
        - link [ref=f14e86] [cursor=pointer]:
          - /url: /opd
          - generic [aria-hidden] [ref=f14e89]: OPD
          - generic [ref=f14e90]: OPD Queue
          - button "Add to favourites" [ref=f14e92]
        - link [ref=f14e96] [cursor=pointer]:
          - /url: /telemedicine
          - generic [aria-hidden] [ref=f14e99]: Tel
          - generic [ref=f14e100]: Telemedicine
          - button "Add to favourites" [ref=f14e102]
        - link [ref=f14e106] [cursor=pointer]:
          - /url: /doctor/signoffs
          - generic [aria-hidden] [ref=f14e109]: Sig
          - generic [ref=f14e110]: Doctor Sign-offs
          - button "Add to favourites" [ref=f14e112]
        - link [ref=f14e116] [cursor=pointer]:
          - /url: /chronic-care
          - generic [aria-hidden] [ref=f14e119]: CC
          - generic [ref=f14e120]: Chronic Care
          - button "Add to favourites" [ref=f14e122]
        - link [ref=f14e126] [cursor=pointer]:
          - /url: /admin/doctor-schedules
          - generic [aria-hidden] [ref=f14e129]: DS
          - generic [ref=f14e130]: Doctor Schedules
          - button "Add to favourites" [ref=f14e132]
    - generic [ref=f14e136]:
      - separator
      - button "Collapse" [ref=f14e138] [cursor=pointer]:
        - paragraph [ref=f14e143]: Collapse
      - paragraph [ref=f14e145]: v3.36.1 · 02bc896 · Dec 15, 2026
  - main [ref=f14e146]:
    - navigation "Breadcrumb" [ref=f14e148]:
      - list [ref=f14e149]:
        - listitem [ref=f14e150]:
          - link "Administration" [ref=f14e151] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f14e152]: /
        - listitem [ref=f14e153]:
          - generic [ref=f14e154]: Doctor Schedules
    - generic [ref=f14e156]:
      - generic [ref=f14e159]:
        - generic [aria-hidden] [ref=f14e160]: DS
        - generic [ref=f14e161]:
          - heading "Doctor Schedules" [level=1] [ref=f14e162]
          - paragraph [ref=f14e163]: Manage weekly schedules and availability for doctors
      - textbox "Search doctors..." [ref=f14e170]
      - generic [ref=f14e171]:
        - generic [ref=f14e173] [cursor=pointer]:
          - paragraph [ref=f14e174]: Dr Glass P80QBM
          - generic [ref=f14e175]: Active
        - generic [ref=f14e177] [cursor=pointer]:
          - generic [ref=f14e178]:
            - paragraph [ref=f14e179]: E2E Doctor mxp7vp8e
            - generic [ref=f14e180]: Active
          - paragraph [ref=f14e182]: General Medicine
          - generic [ref=f14e183]:
            - generic [ref=f14e184]: General Medicine
            - generic [ref=f14e186]: Emergency Medicine
        - generic [ref=f14e188] [cursor=pointer]:
          - generic [ref=f14e189]:
            - paragraph [ref=f14e190]: Yadev Moriri
            - generic [ref=f14e191]: Active
          - paragraph [ref=f14e193]: Rx OPD B1E3DC23
          - generic [ref=f14e194]: Rx OPD B1E3DC23
        - generic [ref=f14e197] [cursor=pointer]:
          - generic [ref=f14e198]:
            - paragraph [ref=f14e199]: Yamo Yakaka
            - generic [ref=f14e200]: Active
          - paragraph [ref=f14e202]: Rx OPD 6F510316
          - generic [ref=f14e203]: Rx OPD 6F510316
```

# Test source

```ts
  23  |   "nurse",
  24  |   "pharmacist",
  25  |   "lab_technician",
  26  |   "billing_clerk",
  27  |   "camp_coordinator",
  28  |   "super_admin",
  29  | ];
  30  | 
  31  | /** Development noise, not something a user of the product would meet. */
  32  | const NOISE = [/\[vite\]/i, /WebSocket closed without opened/i, /Download the React DevTools/i];
  33  | 
  34  | interface Problem {
  35  |   page: string;
  36  |   what: string;
  37  | }
  38  | 
  39  | function watch(page: Page, problems: Problem[], current: () => string) {
  40  |   page.on("pageerror", (error) =>
  41  |     problems.push({ page: current(), what: `JS error: ${error.message.slice(0, 160)}` }),
  42  |   );
  43  |   page.on("console", (message) => {
  44  |     if (message.type() !== "error") return;
  45  |     const text = message.text();
  46  |     if (NOISE.some((pattern) => pattern.test(text))) return;
  47  |     problems.push({ page: current(), what: `console error: ${text.slice(0, 160)}` });
  48  |   });
  49  |   page.on("response", (response) => {
  50  |     const url = new URL(response.url());
  51  |     if (!url.pathname.startsWith("/api/")) return;
  52  |     const status = response.status();
  53  |     if (status >= 500 || status === 403) {
  54  |       problems.push({
  55  |         page: current(),
  56  |         what: `${status} ${response.request().method()} ${url.pathname}`,
  57  |       });
  58  |     }
  59  |   });
  60  | }
  61  | 
  62  | async function checkScreen(page: Page, problems: Problem[], where: string): Promise<void> {
  63  |   await waitForSettledScreen(page);
  64  |   if (await page.getByRole("heading", { name: "Screen unavailable" }).count()) {
  65  |     problems.push({ page: where, what: "error screen (Screen unavailable)" });
  66  |   }
  67  |   // Full-screen pages (the waiting-room display, kiosk) have no <main>.
  68  |   const region = (await page.locator("main").count()) > 0 ? page.locator("main") : page.locator("body");
  69  |   const text = ((await region.first().textContent({ timeout: 5_000 })) ?? "").trim();
  70  |   if (text.length < 20) problems.push({ page: where, what: "blank page" });
  71  |   const toasts = page.locator(
  72  |     '.mantine-Notification-root[style*="danger"], .mantine-Notification-root[style*="-red-"]',
  73  |   );
  74  |   for (const toast of await toasts.all()) {
  75  |     problems.push({ page: where, what: `error toast: ${(await toast.innerText()).slice(0, 120)}` });
  76  |   }
  77  | }
  78  | 
  79  | for (const role of ROLES) {
  80  |   test(`${role}: every page in their sidebar opens and works`, async ({ page }) => {
  81  |     test.setTimeout(600_000);
  82  |     const problems: Problem[] = [];
  83  |     let current = "(login)";
  84  |     watch(page, problems, () => current);
  85  |     await routeApiDirect(page);
  86  |     const identity = getE2EIdentity(role);
  87  |     await loginAsRole(page, identity.username, identity.password);
  88  |     await page.goto("/dashboard");
  89  |     await waitForSettledScreen(page);
  90  | 
  91  |     // Their sidebar is the list — collapsed groups included.
  92  |     const paths = await page.evaluate(() => [
  93  |       ...new Set(
  94  |         [...document.querySelectorAll("nav a[href]")]
  95  |           .map((a) => a.getAttribute("href") ?? "")
  96  |           .filter((href) => href.startsWith("/")),
  97  |       ),
  98  |     ]);
  99  |     expect(paths.length, `${role} sees a sidebar`).toBeGreaterThan(0);
  100 | 
  101 |     for (const path of paths) {
  102 |       current = path;
  103 |       const before = problems.length;
  104 |       await page.goto(path);
  105 |       await checkScreen(page, problems, path);
  106 |       const tabs = page.locator("main").getByRole("tab");
  107 |       const count = await tabs.count();
  108 |       for (let i = 0; i < count; i += 1) {
  109 |         const tab = tabs.nth(i);
  110 |         if (!(await tab.isVisible()) || (await tab.isDisabled())) continue;
  111 |         const name = ((await tab.innerText()) || `tab ${i + 1}`).trim().slice(0, 40);
  112 |         current = `${path} › ${name}`;
  113 |         await tab.click();
  114 |         await checkScreen(page, problems, current);
  115 |       }
  116 |       // One line per page as it goes, so a hang later loses nothing.
  117 |       // biome-ignore lint/suspicious/noConsole: report output
  118 |       console.log(`CRAWLED ${role} ${path} ${JSON.stringify(problems.slice(before))}`);
  119 |     }
  120 | 
  121 |     // biome-ignore lint/suspicious/noConsole: report output
  122 |     console.log(`ROBUSTNESS ${role} ${JSON.stringify({ pages: paths.length, problems })}`);
> 123 |     expect(problems, `${role}: problems a user would meet`).toEqual([]);
      |                                                             ^ Error: doctor: problems a user would meet
  124 |   });
  125 | }
  126 | 
```