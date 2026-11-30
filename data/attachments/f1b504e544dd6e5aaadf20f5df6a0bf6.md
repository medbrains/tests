# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: robustness/crawl.spec.ts >> receptionist: every page in their sidebar opens and works
- Location: e2e/robustness/crawl.spec.ts:80:3

# Error details

```
Error: receptionist: problems a user would meet

expect(received).toEqual(expected) // deep equality

- Expected  -  1
+ Received  + 18

- Array []
+ Array [
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "403 GET /api/documents/outputs",
+   },
+   Object {
+     "page": "/admin/documents › Generated Documents",
+     "what": "console error: Failed to load resource: the server responded with a status of 403 (Forbidden)",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "403 GET /api/documents/review-schedule",
+   },
+   Object {
+     "page": "/admin/documents › Review Schedule",
+     "what": "console error: Failed to load resource: the server responded with a status of 403 (Forbidden)",
+   },
+ ]
```

# Page snapshot

```yaml
- generic [ref=f10e3]:
  - banner [ref=f10e4]:
    - generic [ref=f10e5]:
      - paragraph [ref=f10e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f10e10]:
        - separator [ref=f10e11]
        - button "Search... ⌘K" [ref=f10e12] [cursor=pointer]:
          - generic [ref=f10e13]:
            - paragraph [ref=f10e18]: Search...
            - generic [ref=f10e19]: ⌘K
        - button "Help" [ref=f10e20] [cursor=pointer]
        - button "Notes" [ref=f10e25] [cursor=pointer]
        - button "Notifications" [ref=f10e31] [cursor=pointer]
        - generic [ref=f10e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f10e47] [cursor=pointer]
        - separator [ref=f10e55]
        - generic [ref=f10e56] [cursor=pointer]:
          - generic [ref=f10e57]: E
          - generic [ref=f10e59]:
            - paragraph [ref=f10e60]: E2E Receptionist mx36oa1b
            - paragraph [ref=f10e61]: receptionist
  - navigation [ref=f10e62]:
    - generic [ref=f10e65]:
      - generic [ref=f10e66]:
        - heading "Patient Registration" [level=2] [ref=f10e74]
        - link "All apps" [ref=f10e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f10e83]
      - generic [ref=f10e84]:
        - link [ref=f10e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f10e88]: Pt
          - generic [ref=f10e89]: Patients
          - button "Add to favourites" [ref=f10e91]
        - link [ref=f10e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f10e98]: TB
          - generic [ref=f10e99]: Token Board
          - button "Add to favourites" [ref=f10e101]
        - link [ref=f10e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f10e108]: TC
          - generic [ref=f10e109]: Token Console
          - button "Add to favourites" [ref=f10e111]
        - link [ref=f10e115] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f10e118]: FO
          - generic [ref=f10e119]: Front Office
          - button "Add to favourites" [ref=f10e121]
        - link [ref=f10e125] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f10e135]: Queues
          - button "Add to favourites" [ref=f10e137]
    - generic [ref=f10e141]:
      - separator
      - button "Collapse" [ref=f10e143] [cursor=pointer]:
        - paragraph [ref=f10e148]: Collapse
      - paragraph [ref=f10e150]: v3.35.6 · 8f5c7a7 · Nov 30, 2026
  - main [ref=f10e151]:
    - navigation "Breadcrumb" [ref=f10e153]:
      - list [ref=f10e154]:
        - listitem [ref=f10e155]:
          - link "Administration" [ref=f10e156] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f10e157]: /
        - listitem [ref=f10e158]:
          - generic [ref=f10e159]: Queues
    - generic [ref=f10e161]:
      - generic [ref=f10e165]:
        - heading "Queues" [level=1] [ref=f10e166]
        - paragraph [ref=f10e167]: How each desk, room and camp numbers and admits tokens.
      - generic [ref=f10e168]:
        - textbox "Search table" [ref=f10e178]:
          - /placeholder: Find a queue or place
        - separator [ref=f10e179]
        - generic [ref=f10e182]:
          - heading "No queues set up yet" [level=4] [ref=f10e183]
          - paragraph [ref=f10e184]: Every place uses the standard numbering (T-001, P-001…) until you set up a queue for it.
      - paragraph [ref=f10e185]: Only a hospital administrator can change queues.
  - button "Open MedBrains assistant (drag to reposition)" [ref=f10e186]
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
      |                                                             ^ Error: receptionist: problems a user would meet
  124 |   });
  125 | }
  126 | 
```