# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-journeys.spec.ts >> UI journeys and action surfaces >> front office registers a patient from the directory into the profile workspace
- Location: e2e/scenarios/ui-journeys.spec.ts:98:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByLabel('Age years')

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=e10]:
        - separator [ref=e11]
        - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
          - generic [ref=e13]:
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin mybcnat2
            - paragraph [ref=e62]: super admin
  - navigation [ref=e63]:
    - generic [ref=e66]:
      - generic [ref=e67]:
        - heading "Patient Registration" [level=2] [ref=e75]
        - link "All apps" [ref=e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=e84]
      - generic [ref=e85]:
        - link [ref=e86] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=e89]: Pt
          - generic [ref=e90]: Patients
          - button "Add to favourites" [ref=e92]
        - link [ref=e96] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=e99]: TB
          - generic [ref=e100]: Token Board
          - button "Add to favourites" [ref=e102]
        - link [ref=e106] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=e109]: TC
          - generic [ref=e110]: Token Console
          - button "Add to favourites" [ref=e112]
        - link [ref=e116] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=e119]: Imm
          - generic [ref=e120]: Immunisation clinic
          - button "Add to favourites" [ref=e122]
        - link [ref=e126] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=e129]: FO
          - generic [ref=e130]: Front Office
          - button "Add to favourites" [ref=e132]
        - link [ref=e136] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=e139]: Cns
          - generic [ref=e140]: Consent Management
          - button "Add to favourites" [ref=e142]
        - link [ref=e146] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=e152]: Queues
          - button "Add to favourites" [ref=e154]
        - link [ref=e158] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=e164]: Import history
          - button "Add to favourites" [ref=e166]
    - generic [ref=e170]:
      - separator
      - button "Collapse" [ref=e172] [cursor=pointer]:
        - paragraph [ref=e177]: Collapse
      - paragraph [ref=e179]: v3.36.1 · 7bf8315 · Dec 31, 2026
  - main [ref=e180]:
    - navigation "Breadcrumb" [ref=e182]:
      - list [ref=e183]:
        - listitem [ref=e184]:
          - link "Patients" [ref=e185] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=e186]: /
        - listitem [ref=e187]:
          - generic [ref=e188]: Register Patient
    - generic [ref=e190]:
      - generic [ref=e192]:
        - generic [ref=e193]:
          - generic [aria-hidden] [ref=e194]: Pt
          - generic [ref=e195]:
            - heading "Register Patient" [level=1] [ref=e196]
            - paragraph [ref=e197]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=e199] [cursor=pointer]
      - generic [ref=e206]:
        - button "Hide checklist 3" [pressed] [ref=e208] [cursor=pointer]:
          - generic [ref=e209]:
            - generic [ref=e215]: Hide checklist
            - generic [ref=e216]: "3"
        - generic [ref=e220]:
          - generic [ref=e223]:
            - generic [ref=e224]:
              - generic [ref=e225]:
                - heading [level=3] [ref=e226]:
                  - text: Patient registration
                  - emphasis [ref=e227]: — OPD
                - generic [ref=e228]: New patient intake
              - generic [ref=e229]:
                - generic [ref=e230]:
                  - generic [ref=e231]: "01"
                  - generic [ref=e232]: Required details
                - generic [ref=e233]:
                  - generic [ref=e234]: Unknown / unidentified patient
                  - generic [ref=e237]:
                    - checkbox "Unknown patient" [ref=e239] [cursor=pointer]
                    - generic [ref=e240] [cursor=pointer]:
                      - generic [ref=e241]: Unknown / unidentified patient — skip name and use UHID only
                      - paragraph [ref=e242]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
                - generic [ref=e243]:
                  - generic [ref=e244]: Name
                  - generic [ref=e247]:
                    - generic [ref=e249]:
                      - generic [ref=e250]: First name *
                      - textbox "First name" [ref=e252]: UiFirst1798709313294
                    - generic [ref=e254]:
                      - generic [ref=e255]: Last name
                      - textbox "Last name" [active] [ref=e257]: Journey
                - generic [ref=e258]:
                  - generic [ref=e259]: Sex · age
                  - generic [ref=e262]:
                    - generic [ref=e264]:
                      - generic [ref=e265]: Sex *
                      - combobox "Sex" [ref=e267] [cursor=pointer]
                    - generic [ref=e269]:
                      - generic [ref=e270]: Age (years) *
                      - generic [ref=e271]:
                        - textbox "Age (years)" [ref=e272]:
                          - /placeholder: Age in years
                        - generic [ref=e274]:
                          - button [aria-hidden] [ref=e275] [cursor=pointer]
                          - button [aria-hidden] [ref=e278] [cursor=pointer]
                    - generic [ref=e282]:
                      - generic [ref=e283]: Or date of birth
                      - button "Or date of birth" [ref=e288] [cursor=pointer]: Select exact date of birth
                    - paragraph [ref=e290]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
                - generic [ref=e291]:
                  - generic [ref=e292]: Phone
                  - generic [ref=e293]:
                    - generic [ref=e294]:
                      - generic [ref=e295]: Phone *
                      - generic [ref=e297]:
                        - generic [ref=e298]:
                          - combobox "Primary phone country" [ref=e301]: IN +91
                          - textbox "Phone (primary) Phone Primary" [ref=e304]:
                            - /placeholder: xxxxxxxxxx
                        - paragraph [ref=e305]: India +91
                    - generic [ref=e307]:
                      - checkbox "Has no phone" [ref=e309] [cursor=pointer]
                      - generic [ref=e310] [cursor=pointer]:
                        - generic [ref=e311]: Has no phone
                        - paragraph [ref=e312]: Many elderly patients have none; the record says so rather than a made-up number.
                - generic [ref=e313]:
                  - generic [ref=e314]: Visit
                  - generic [ref=e317]:
                    - generic [ref=e319]:
                      - generic [ref=e320]: Department *
                      - combobox "Department" [ref=e322]
                    - generic [ref=e324]:
                      - generic [ref=e325]: Doctor
                      - combobox "Doctor" [ref=e327]
                    - generic [ref=e328]:
                      - generic [ref=e330]:
                        - checkbox "Send to OPD queue" [checked] [ref=e332] [cursor=pointer]
                        - generic [ref=e333] [cursor=pointer]: Send to OPD queue after registration
                      - generic [ref=e336]:
                        - checkbox "Open OPD after registration" [ref=e338] [cursor=pointer]
                        - generic [ref=e339] [cursor=pointer]: Open OPD visit after queue entry
              - generic [ref=e341]:
                - generic [ref=e342]:
                  - generic [ref=e343]: "02"
                  - generic [ref=e344]: More details (optional)
                - generic [ref=e345]:
                  - generic [ref=e346]: Prefix · middle name
                  - generic [ref=e349]:
                    - combobox "Prefix" [ref=e353]
                    - textbox "Middle name" [ref=e357]:
                      - /placeholder: Middle
                - generic [ref=e358]:
                  - generic [ref=e359]: Name in own script
                  - generic [ref=e362]:
                    - generic [ref=e364]:
                      - generic [ref=e365]: Script
                      - combobox "Script" [ref=e367] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                    - generic [ref=e369]:
                      - generic [ref=e370]: Name in the patient's script
                      - paragraph [ref=e371]: Optional. Search finds the patient from either spelling.
                      - textbox "Name in the patient's script" [ref=e373]
                    - generic [ref=e375]:
                      - paragraph [ref=e376]: "Suggested:"
                      - button "Use उइफिर्स्त1798709313294 जौर्नेय" [ref=e377] [cursor=pointer]:
                        - generic [ref=e378]: उइफिर्स्त1798709313294 जौर्नेय
                      - button "Use उईफीर्स्त1798709313294 जौर्नेय" [ref=e380] [cursor=pointer]:
                        - generic [ref=e381]: उईफीर्स्त1798709313294 जौर्नेय
                - generic [ref=e383]:
                  - generic [ref=e384]: Blood group
                  - combobox "Blood group" [ref=e388] [cursor=pointer]
                - generic [ref=e389]:
                  - generic [ref=e390]: Second phone
                  - generic [ref=e393]:
                    - generic [ref=e394]:
                      - combobox "Alternate phone country" [ref=e397]: IN +91
                      - textbox "Phone (alternate) Phone Alternate" [ref=e400]:
                        - /placeholder: Alternate phone
                    - paragraph [ref=e401]: India +91
              - generic [ref=e402]:
                - generic [ref=e403]:
                  - generic [ref=e404]: "04"
                  - generic [ref=e405]: Registration context
                - generic [ref=e406]:
                  - generic [ref=e407]: Patient type · source
                  - generic [ref=e408]:
                    - generic [ref=e410]:
                      - generic [ref=e413]:
                        - combobox "Registration type" [ref=e414] [cursor=pointer]: New
                        - button [aria-hidden] [ref=e415] [cursor=pointer]
                      - generic [ref=e420]:
                        - combobox "Registration source" [ref=e421] [cursor=pointer]: Walk-in
                        - button [aria-hidden] [ref=e422] [cursor=pointer]
                    - generic [ref=e425]:
                      - generic [ref=e426]: Came through campaign
                      - combobox "Came through campaign" [ref=e428]
                - generic [ref=e429]:
                  - generic [ref=e430]: Camp reference
                  - generic [ref=e433]:
                    - combobox "Camp reference" [ref=e437]
                    - combobox "Camp name" [ref=e441]
              - generic [ref=e442]:
                - generic [ref=e443]:
                  - generic [ref=e444]: "05"
                  - generic [ref=e445]: Clinical ownership
                - generic [ref=e446]:
                  - generic [ref=e447]: Clinical unit
                  - textbox "Clinical unit" [ref=e451]:
                    - /placeholder: Unit
                - generic [ref=e452]:
                  - generic [ref=e453]: Provisional diagnosis
                  - generic [ref=e456]:
                    - textbox "Initial diagnosis" [ref=e460]:
                      - /placeholder: Clinical impression at registration
                    - combobox "ICD-11 code" [ref=e464]
              - generic [ref=e465]:
                - generic [ref=e466]:
                  - generic [ref=e467]: "06"
                  - generic [ref=e468]: Allergy status
                - generic [ref=e469]:
                  - generic [ref=e470]: Allergy state*
                  - combobox "Allergy status" [ref=e474] [cursor=pointer]: Not asked yet
              - generic [ref=e475]:
                - generic [ref=e476]: Save now creates a minimum-fields patient; Register complete saves the full record.
                - generic [ref=e477]:
                  - button "Cancel" [ref=e478] [cursor=pointer]
                  - button "Save now" [ref=e481] [cursor=pointer]
                  - button "Next" [ref=e484] [cursor=pointer]
            - generic [ref=e489]:
              - button "1 Intake" [ref=e490]:
                - generic [ref=e491]: "1"
                - generic [ref=e494]: Intake
              - button "2 Contact & identity" [ref=e497]:
                - generic [ref=e498]: "2"
                - generic [ref=e501]: Contact & identity
              - button "3 Family · address · safety" [ref=e504]:
                - generic [ref=e505]: "3"
                - generic [ref=e508]: Family · address · safety
              - button "4 Prefs & billing" [ref=e511]:
                - generic [ref=e512]: "4"
                - generic [ref=e515]: Prefs & billing
              - button "5 Review" [ref=e518]:
                - generic [ref=e519]: "5"
                - generic [ref=e522]: Review
          - generic [ref=e526]:
            - generic [ref=e527]: Hospital registration
            - separator [ref=e530]
            - paragraph [ref=e531]: Intake checklist
            - generic [ref=e532]:
              - paragraph [ref=e533]
              - generic [ref=e538]:
                - paragraph [ref=e539]: Minimum-fields save
                - paragraph [ref=e540]: Identity, age/DOB, phone, department, and allergy state are checked before save.
            - generic [ref=e541]:
              - paragraph [ref=e542]
              - generic [ref=e546]:
                - paragraph [ref=e547]: Duplicate guard
                - paragraph [ref=e548]: MPI matching runs before the record is created and routes matches to full profile review.
            - generic [ref=e549]:
              - paragraph [ref=e550]
              - generic [ref=e555]:
                - paragraph [ref=e556]: OPD handoff
                - paragraph [ref=e557]: Registration can create and open the first OPD queue entry when department is selected.
```

# Test source

```ts
  27  |   page.on("console", (message) => {
  28  |     if (
  29  |       message.type() === "error" &&
  30  |       !/favicon|Failed to load resource|vite-hmr|\[vite\]|WebSocket closed without opened/i.test(
  31  |         message.text(),
  32  |       )
  33  |     ) {
  34  |       failures.push(`console: ${message.text()}`);
  35  |     }
  36  |   });
  37  |   page.on("response", (response) => {
  38  |     const url = new URL(response.url());
  39  |     const apiPath = `${url.pathname}${url.search}`;
  40  |     if (
  41  |       url.pathname.startsWith("/api/") &&
  42  |       response.status() >= 400 &&
  43  |       !ignored.some((pattern) => pattern.test(apiPath))
  44  |     ) {
  45  |       failures.push(`${response.status()} ${url.pathname}${url.search}`);
  46  |     }
  47  |   });
  48  | 
  49  |   return failures;
  50  | }
  51  | 
  52  | async function chooseOption(page: Page, label: string | RegExp, option: string | RegExp) {
  53  |   await page.getByRole("combobox", { name: label }).click();
  54  |   await page.getByRole("option", { name: option }).click();
  55  | }
  56  | 
  57  | async function loginAndNavigate(page: Page, role: string, path: string) {
  58  |   const identity = getE2EIdentity(role);
  59  |   await loginAsRole(page, identity.username, identity.password);
  60  |   await navigateTo(page, path);
  61  | }
  62  | 
  63  | async function expectSidebarEntry(page: Page, label: string) {
  64  |   const sidebar = page.locator('[data-testid="app-sidebar"]');
  65  |   await expect(sidebar.getByText(label, { exact: true }).first()).toBeVisible({ timeout: 10_000 });
  66  | }
  67  | 
  68  | /** A screen typed by address that the role may not open lands on the refusal screen. */
  69  | async function expectDirectRouteDenied(page: Page, path: string) {
  70  |   await page.goto(path);
  71  |   await page.waitForLoadState("networkidle", { timeout: 10_000 }).catch(() => {});
  72  |   // useRequirePermission sends a refused person to the /forbidden screen; it no longer sends
  73  |   // them home to /dashboard.
  74  |   await expect(page).toHaveURL(/\/forbidden(?:[?#].*)?$/, { timeout: 10_000 });
  75  | }
  76  | 
  77  | /**
  78  |  * The side panel lists the screens of the app the person is in (the launcher
  79  |  * offers the apps); collapsed to the icon rail it shows no labels, so open it.
  80  |  */
  81  | async function openSidebar(page: Page) {
  82  |   const sidebar = page.locator('[data-testid="app-sidebar"]');
  83  |   if ((await sidebar.getAttribute("data-mode")) === "rail") {
  84  |     await sidebar.getByRole("button", { name: "Expand" }).click();
  85  |   }
  86  |   await expect(sidebar).toHaveAttribute("data-mode", "expanded");
  87  | }
  88  | 
  89  | test.describe("UI journeys and action surfaces", () => {
  90  |   test.beforeEach(async ({ page }) => {
  91  |     await routeApiDirect(page);
  92  |   });
  93  | 
  94  |   test.afterEach(async ({ page }) => {
  95  |     await page.unrouteAll({ behavior: "ignoreErrors" });
  96  |   });
  97  | 
  98  |   test("front office registers a patient from the directory into the profile workspace", async ({
  99  |     page,
  100 |     request,
  101 |   }) => {
  102 |     const runtimeFailures = monitorRuntimeFailures(page);
  103 |     const ctx = await getAuthContextFromCookies(request);
  104 |     const department = await getOpdDept(ctx);
  105 |     const patient = uniquePatient({
  106 |       firstName: `UiFirst${Date.now()}`,
  107 |       lastName: "Journey",
  108 |     });
  109 | 
  110 |     await navigateTo(page, "/patients");
  111 |     await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  112 |     await expect(page.getByRole("heading", { name: "Patients" })).toBeVisible();
  113 |     await expect(page.getByPlaceholder("Search by name, phone, UHID or Aadhaar")).toBeVisible();
  114 | 
  115 |     const registerButton = page.getByRole("button", { name: "Register Patient" }).first();
  116 |     await expectKeyboardFocusable(registerButton, "Register Patient");
  117 |     await page.keyboard.press("Enter");
  118 | 
  119 |     await expect(page).toHaveURL(/\/patients\/register(?:[?#].*)?$/);
  120 |     await expect(page.getByRole("heading", { name: "Register Patient" })).toBeVisible();
  121 |     // The intake checklist folds away behind a toggle.
  122 |     await page.getByRole("button", { name: "Show checklist" }).click();
  123 |     await expect(page.getByText("Intake checklist")).toBeVisible();
  124 | 
  125 |     await page.getByLabel("First Name").fill(patient.firstName);
  126 |     await page.getByLabel("Last Name").fill(patient.lastName);
> 127 |     await page.getByLabel("Age years").fill("35");
      |                                        ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  128 |     await chooseOption(page, "Gender", "Female");
  129 |     await page.getByLabel(/Phone \(primary\)/).fill(patient.phone);
  130 |     await chooseOption(
  131 |       page,
  132 |       "Department",
  133 |       new RegExp(`${escapeRegExp(department.name)}.*${escapeRegExp(department.code)}`),
  134 |     );
  135 | 
  136 |     const sendToOpd = page.getByLabel("Send to OPD queue");
  137 |     if (await sendToOpd.isChecked().catch(() => false)) {
  138 |       await sendToOpd.uncheck();
  139 |     }
  140 |     await chooseOption(page, "Allergy status", "No known allergies");
  141 | 
  142 |     await page.getByRole("button", { name: "Save now" }).click();
  143 |     const duplicateDialog = page.getByRole("dialog", { name: "Potential Duplicates Found" });
  144 |     if (
  145 |       await duplicateDialog
  146 |         .waitFor({ state: "visible", timeout: 5_000 })
  147 |         .then(() => true)
  148 |         .catch(() => false)
  149 |     ) {
  150 |       await duplicateDialog.getByRole("button", { name: "Create Anyway" }).click();
  151 |       await duplicateDialog.getByLabel("Why is this a different person?").fill("New patient, checked at the desk");
  152 |       await duplicateDialog.getByRole("button", { name: "Register as a new patient" }).click();
  153 |       await expect(duplicateDialog).toBeHidden({ timeout: 10_000 });
  154 |     }
  155 |     await expect(page).toHaveURL(/\/patients\/[0-9a-f-]{36}(?:[?#].*)?$/, {
  156 |       timeout: 15_000,
  157 |     });
  158 |     await expect(page.getByRole("tab", { name: "Overview" })).toBeVisible();
  159 |     await expect(
  160 |       page.getByRole("heading", { name: `${patient.firstName} ${patient.lastName}` }),
  161 |     ).toBeVisible();
  162 |     expect(runtimeFailures, "journey must not trigger console errors or API 4xx/5xx").toEqual([]);
  163 |   });
  164 | 
  165 |   test("procurement officer reaches vendor and purchase-order action drawers", async ({ page }) => {
  166 |     const runtimeFailures = monitorRuntimeFailures(page);
  167 |     const stamp = String(Date.now()).slice(-9);
  168 |     const vendorCode = `UIV${stamp.slice(-6)}`;
  169 |     const vendorName = `UI Journey Vendor ${stamp}`;
  170 | 
  171 |     await loginAndNavigate(page, "procurement_officer", "/procurement");
  172 |     await expect(page.getByRole("heading", { name: "Procurement" })).toBeVisible();
  173 |     await expect(page.getByRole("tab", { name: "Vendors" })).toBeVisible();
  174 |     await expect(page.getByRole("tab", { name: "Purchase Orders" })).toBeVisible();
  175 |     await expect(page.getByRole("tab", { name: "GRN" })).toBeVisible();
  176 |     await expect(page.getByRole("tab", { name: "Supplier Payments" })).toBeVisible();
  177 |     await expect(page.getByRole("tab", { name: "Vendor Performance" })).toBeVisible();
  178 | 
  179 |     const addVendorButton = page.getByRole("button", { name: "Add Vendor" });
  180 |     await expectKeyboardFocusable(addVendorButton, "Add Vendor");
  181 |     await page.keyboard.press("Enter");
  182 | 
  183 |     const vendorDrawer = page.getByRole("dialog").filter({ hasText: "Register New Vendor" });
  184 |     await expect(vendorDrawer).toBeVisible();
  185 |     await vendorDrawer.getByLabel("Vendor Code").fill(vendorCode);
  186 |     await vendorDrawer.getByLabel("Name").fill(vendorName);
  187 |     await vendorDrawer.getByRole("button", { name: "Register Vendor" }).click();
  188 | 
  189 |     const vendorRow = page.locator("tr", { hasText: vendorCode });
  190 |     await expect(vendorRow).toContainText(vendorName, { timeout: 10_000 });
  191 |     await vendorRow.getByRole("button", { name: "View details" }).click();
  192 |     await expect(page.getByRole("dialog").filter({ hasText: "Vendor Details" })).toBeVisible();
  193 |     await page.keyboard.press("Escape");
  194 | 
  195 |     await page.getByRole("tab", { name: "Purchase Orders" }).click();
  196 |     const newPoButton = page.getByRole("button", { name: "New PO" });
  197 |     await expectKeyboardFocusable(newPoButton, "New PO");
  198 |     await page.keyboard.press("Enter");
  199 |     await expect(page.getByRole("dialog").filter({ hasText: "Create Purchase Order" })).toBeVisible();
  200 |     expect(runtimeFailures, "journey must not trigger console errors or API 4xx/5xx").toEqual([]);
  201 |   });
  202 | 
  203 |   test("store keeper uses the same procurement screen for receiving and stock review only", async ({
  204 |     page,
  205 |   }) => {
  206 |     const runtimeFailures = monitorRuntimeFailures(page);
  207 | 
  208 |     await loginAndNavigate(page, "store_keeper", "/dashboard");
  209 |     // Procurement is a section of the Materials workspace, in the stores app.
  210 |     expect(await launcherAppNames(page)).toContain("Inventory & Stores");
  211 |     await navigateTo(page, "/materials");
  212 |     await page.getByRole("tab", { name: "Procurement" }).click();
  213 |     await expect(page.getByRole("tab", { name: "Purchase Orders" })).toBeVisible();
  214 |     await expect(page.getByRole("tab", { name: "GRN" })).toBeVisible();
  215 |     await expect(page.getByRole("tab", { name: "Batch Stock" })).toBeVisible();
  216 |     await expect(page.getByRole("tab", { name: "Store Locations" })).toBeVisible();
  217 |     await expect(page.getByRole("tab", { name: "Vendors" })).toHaveCount(0);
  218 |     await expect(page.getByRole("tab", { name: "Supplier Payments" })).toHaveCount(0);
  219 |     await expect(page.getByRole("tab", { name: "Vendor Performance" })).toHaveCount(0);
  220 |     await expect(page.getByRole("button", { name: "Add Vendor" })).toHaveCount(0);
  221 |     await expect(page.getByRole("button", { name: "New PO" })).toHaveCount(0);
  222 | 
  223 |     await page.getByRole("tab", { name: "GRN" }).click();
  224 |     const newGrnButton = page.getByRole("button", { name: "New GRN" });
  225 |     await expectKeyboardFocusable(newGrnButton, "New GRN");
  226 |     await page.keyboard.press("Enter");
  227 |     const grnDrawer = page.getByRole("dialog").filter({ hasText: "Create GRN" });
```