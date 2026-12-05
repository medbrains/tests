# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: robustness/crawl.spec.ts >> super_admin: every page in their sidebar opens and works
- Location: e2e/robustness/crawl.spec.ts:80:3

# Error details

```
Error: super_admin: problems a user would meet

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 6

- Array []
+ Array [
+   Object {
+     "page": "/admin/message-simulator",
+     "what": "console error: Failed to load resource: the server responded with a status of 404 (Not Found)",
+   },
+ ]
```

# Page snapshot

```yaml
- generic [ref=f60e3]:
  - banner [ref=f60e4]:
    - generic [ref=f60e5]:
      - paragraph [ref=f60e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f60e10]:
        - separator [ref=f60e11]
        - button "Search... ⌘K" [ref=f60e12] [cursor=pointer]:
          - generic [ref=f60e13]:
            - paragraph [ref=f60e18]: Search...
            - generic [ref=f60e19]: ⌘K
        - button "Help" [ref=f60e20] [cursor=pointer]
        - button "Notes" [ref=f60e25] [cursor=pointer]
        - button "Notifications" [ref=f60e31] [cursor=pointer]
        - generic [ref=f60e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f60e47] [cursor=pointer]
        - separator [ref=f60e55]
        - generic [ref=f60e56] [cursor=pointer]:
          - generic [ref=f60e57]: E
          - generic [ref=f60e59]:
            - paragraph [ref=f60e60]: E2E Super Admin mxa9vq46
            - paragraph [ref=f60e61]: super admin
  - navigation [ref=f60e62]:
    - generic [ref=f60e65]:
      - generic [ref=f60e66]:
        - heading "Core" [level=2] [ref=f60e73]
        - link "All apps" [ref=f60e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f60e82]
      - generic [ref=f60e83]:
        - link [ref=f60e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f60e87]: DB
          - generic [ref=f60e88]: Dashboard
          - button "Add to favourites" [ref=f60e90]
        - link [ref=f60e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f60e100]: Approvals
          - button "Add to favourites" [ref=f60e102]
        - link [ref=f60e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f60e109]: HP
          - generic [ref=f60e110]: Health Pulse
          - button "Add to favourites" [ref=f60e112]
        - link [ref=f60e116] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f60e119]: HI
          - generic [ref=f60e120]: Health intelligence
          - button "Add to favourites" [ref=f60e122]
        - link [ref=f60e126] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f60e129]: OS
          - generic [ref=f60e130]: Order Sets
          - button "Add to favourites" [ref=f60e132]
        - link [ref=f60e136] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=f60e144]: Home healthcare
          - button "Add to favourites" [ref=f60e146]
        - link [ref=f60e150] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=f60e156]: Home visits
          - button "Add to favourites" [ref=f60e158]
        - link [ref=f60e162] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=f60e165]: CV
          - generic [ref=f60e166]: Care View
          - button "Add to favourites" [ref=f60e168]
        - link [ref=f60e172] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=f60e175]: Com
          - generic [ref=f60e176]: Communications
          - button "Add to favourites" [ref=f60e178]
        - link [ref=f60e182] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=f60e185]: Cmp
          - generic [ref=f60e186]: Camp Management
          - button "Add to favourites" [ref=f60e188]
        - link [ref=f60e192] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=f60e195]: HK
          - generic [ref=f60e196]: Housekeeping
          - button "Add to favourites" [ref=f60e198]
        - link [ref=f60e202] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=f60e205]: Fac
          - generic [ref=f60e206]: Facilities Management
          - button "Add to favourites" [ref=f60e208]
        - link [ref=f60e212] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=f60e215]: Sec
          - generic [ref=f60e216]: Security
          - button "Add to favourites" [ref=f60e218]
        - link [ref=f60e222] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=f60e228]: Security intelligence
          - button "Add to favourites" [ref=f60e230]
        - link [ref=f60e234] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=f60e240]: MedBrains access
          - button "Add to favourites" [ref=f60e242]
        - link [ref=f60e246] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=f60e249]: MRD
          - generic [ref=f60e250]: Medical Records
          - button "Add to favourites" [ref=f60e252]
        - link [ref=f60e256] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=f60e259]: KB
          - generic [ref=f60e260]: Clinical Knowledge
          - button "Add to favourites" [ref=f60e262]
        - link [ref=f60e266] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=f60e272]: UHI requests
          - button "Add to favourites" [ref=f60e274]
        - link [ref=f60e278] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=f60e285]: Marketing
          - button "Add to favourites" [ref=f60e287]
        - link [ref=f60e291] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f60e294]: QA
          - generic [ref=f60e295]: Quality
          - button "Add to favourites" [ref=f60e297]
        - link [ref=f60e301] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=f60e304]: IC
          - generic [ref=f60e305]: Infection Control
          - button "Add to favourites" [ref=f60e307]
        - link [ref=f60e311] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f60e314]: Reg
          - generic [ref=f60e315]: Regulatory Compliance
          - button "Add to favourites" [ref=f60e317]
        - link [ref=f60e321] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f60e324]: DP
          - generic [ref=f60e325]: Privacy & CERT-In
          - button "Add to favourites" [ref=f60e327]
        - link [ref=f60e331] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f60e338]: ABDM dashboard
          - button "Add to favourites" [ref=f60e340]
        - link [ref=f60e344] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=f60e347]: Aud
          - generic [ref=f60e348]: Audit Trail
          - button "Add to favourites" [ref=f60e350]
        - link [ref=f60e354] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=f60e367]: SNOMED CT
          - button "Add to favourites" [ref=f60e369]
        - link [ref=f60e373] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=f60e376]: OH
          - generic [ref=f60e377]: Occupational Health
          - button "Add to favourites" [ref=f60e379]
      - generic [ref=f60e383]:
        - separator [ref=f60e384]
        - generic [ref=f60e385]:
          - button "Admin" [expanded] [ref=f60e386] [cursor=pointer]:
            - generic [aria-hidden] [ref=f60e389]: Usr
          - generic [ref=f60e395]:
            - link "Users" [ref=f60e396] [cursor=pointer]:
              - /url: /admin/users
              - generic [aria-hidden] [ref=f60e399]: Usr
            - link "Doctors" [ref=f60e401] [cursor=pointer]:
              - /url: /admin/doctors
              - generic [aria-hidden] [ref=f60e404]: Doc
            - link "Roles & Permissions" [ref=f60e406] [cursor=pointer]:
              - /url: /admin/roles
              - generic [aria-hidden] [ref=f60e409]: Rol
            - link "Access Groups" [ref=f60e411] [cursor=pointer]:
              - /url: /admin/groups
              - generic [aria-hidden] [ref=f60e414]: Grp
            - link "Setup Center" [ref=f60e416] [cursor=pointer]:
              - /url: /setup
              - generic [aria-hidden] [ref=f60e419]: Set
            - link "Kernel" [ref=f60e421] [cursor=pointer]:
              - /url: /admin/kernel
            - link "Settings" [ref=f60e428] [cursor=pointer]:
              - /url: /admin/settings
              - generic [aria-hidden] [ref=f60e431]: Cfg
            - link "Document Templates" [ref=f60e433] [cursor=pointer]:
              - /url: /admin/document-templates
              - generic [aria-hidden] [ref=f60e436]: DT
            - link "Test cycles" [ref=f60e438] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "Documents & Printing" [ref=f60e445] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=f60e448]: Dcs
            - link "Message Simulator" [ref=f60e450] [cursor=pointer]:
              - /url: /admin/message-simulator
            - link "Queues" [ref=f60e457] [cursor=pointer]:
              - /url: /admin/queues
            - link "Import history" [ref=f60e464] [cursor=pointer]:
              - /url: /admin/history-import
            - link "Doctor Schedules" [ref=f60e471] [cursor=pointer]:
              - /url: /admin/doctor-schedules
              - generic [aria-hidden] [ref=f60e474]: DS
            - link "NABH Indicators" [ref=f60e476] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f60e479]: NB
            - button "Advanced" [expanded] [ref=f60e481] [cursor=pointer]
            - generic [ref=f60e493]:
              - link "Directory" [ref=f60e494] [cursor=pointer]:
                - /url: /directory
              - link "Hospital groups" [ref=f60e501] [cursor=pointer]:
                - /url: /hospital-groups
              - link "Single Sign-On" [ref=f60e508] [cursor=pointer]:
                - /url: /admin/sso
                - generic [aria-hidden] [ref=f60e511]: SSO
              - link "Access Requests" [ref=f60e513] [cursor=pointer]:
                - /url: /admin/access-requests
                - generic [aria-hidden] [ref=f60e516]: AR
              - link "Onboarding workbook" [ref=f60e518] [cursor=pointer]:
                - /url: /admin/workbook
              - link "Research data exports" [ref=f60e526] [cursor=pointer]:
                - /url: /admin/research-exports
              - link "Knowledge changes" [ref=f60e533] [cursor=pointer]:
                - /url: /admin/knowledge-changes
              - link "Built-in Pipelines" [ref=f60e544] [cursor=pointer]:
                - /url: /admin/integration-hub
                - generic [aria-hidden] [ref=f60e547]: IH
              - link "Forms" [ref=f60e549] [cursor=pointer]:
                - /url: /admin/forms
                - generic [aria-hidden] [ref=f60e552]: Frm
              - link "API keys" [ref=f60e554] [cursor=pointer]:
                - /url: /admin/api-keys
                - generic [aria-hidden] [ref=f60e557]: Key
              - link "Connected apps" [ref=f60e559] [cursor=pointer]:
                - /url: /admin/connected-apps
                - generic [aria-hidden] [ref=f60e562]: App
              - link "Webhooks" [ref=f60e564] [cursor=pointer]:
                - /url: /admin/webhooks
                - generic [aria-hidden] [ref=f60e567]: WH
              - link "Device Integration" [ref=f60e569] [cursor=pointer]:
                - /url: /admin/devices
                - generic [aria-hidden] [ref=f60e572]: Dev
              - link "Paired Devices" [ref=f60e574] [cursor=pointer]:
                - /url: /admin/paired-devices
                - generic [aria-hidden] [ref=f60e577]: PD
              - link "Machines" [ref=f60e579] [cursor=pointer]:
                - /url: /admin/machines
                - generic [aria-hidden] [ref=f60e582]: MC
              - link "Hospital Binding" [ref=f60e584] [cursor=pointer]:
                - /url: /admin/hospital-binding
                - generic [aria-hidden] [ref=f60e587]: HB
    - generic [ref=f60e589]:
      - separator
      - button "Collapse" [ref=f60e591] [cursor=pointer]:
        - paragraph [ref=f60e596]: Collapse
      - paragraph [ref=f60e598]: v3.35.7 · d3864a7 · Dec 5, 2026
  - main [ref=f60e599]:
    - navigation "Breadcrumb" [ref=f60e601]:
      - list [ref=f60e602]:
        - listitem [ref=f60e603]:
          - link "Administration" [ref=f60e604] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f60e605]: /
        - listitem [ref=f60e606]:
          - generic [ref=f60e607]: Hospital Binding
    - generic [ref=f60e608]:
      - generic [ref=f60e611]:
        - generic [aria-hidden] [ref=f60e612]: HB
        - generic [ref=f60e613]:
          - heading "Hospital binding" [level=1] [ref=f60e614]
          - paragraph [ref=f60e615]: Print a signed QR that binds the MedBrains staff or patient app to this hospital.
      - generic [ref=f60e617]:
        - generic [ref=f60e620]:
          - paragraph [ref=f60e621]: New binding QR
          - generic [ref=f60e622]:
            - generic [ref=f60e623]:
              - generic [ref=f60e624]: Label *
              - paragraph [ref=f60e625]: Who or what it is for, e.g. “Ward 3 nurse phones”.
              - textbox "Label" [ref=f60e627]
            - generic [ref=f60e628]:
              - generic [ref=f60e629]: Valid for
              - combobox "Valid for" [ref=f60e631] [cursor=pointer]: 1 day
            - generic [ref=f60e632]:
              - generic [ref=f60e633]: Devices it may bind
              - paragraph [ref=f60e634]: 1 for a single phone. More for a ward's shared devices.
              - generic [ref=f60e635]:
                - textbox "Devices it may bind" [ref=f60e636]: "1"
                - generic [ref=f60e638]:
                  - button [aria-hidden] [ref=f60e639] [cursor=pointer]
                  - button [disabled] [aria-hidden] [ref=f60e642]
            - button "Generate QR" [ref=f60e645] [cursor=pointer]
        - paragraph [ref=f60e649]: No binding codes issued yet.
  - button "Open MedBrains assistant (drag to reposition)" [ref=f60e650]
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
      |                                                             ^ Error: super_admin: problems a user would meet
  124 |   });
  125 | }
  126 | 
```