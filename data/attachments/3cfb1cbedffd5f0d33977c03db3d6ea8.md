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
        - generic [ref=f1e30]:
          - generic [ref=f1e31]: "2"
          - button "Notifications" [ref=f1e32] [cursor=pointer]
        - generic [ref=f1e37] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f1e48] [cursor=pointer]
        - separator [ref=f1e56]
        - generic [ref=f1e57] [cursor=pointer]:
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Super Admin mxd6gkfd
            - paragraph [ref=f1e62]: super admin
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Patient Registration" [level=2] [ref=f1e75]
        - link "All apps" [ref=f1e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e84]
      - generic [ref=f1e85]:
        - link [ref=f1e86] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e89]: Pt
          - generic [ref=f1e90]: Patients
          - button "Add to favourites" [ref=f1e92]
        - link [ref=f1e96] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e99]: TB
          - generic [ref=f1e100]: Token Board
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e109]: TC
          - generic [ref=f1e110]: Token Console
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e119]: Imm
          - generic [ref=f1e120]: Immunisation clinic
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e129]: FO
          - generic [ref=f1e130]: Front Office
          - button "Add to favourites" [ref=f1e132]
        - link [ref=f1e136] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e139]: Cns
          - generic [ref=f1e140]: Consent Management
          - button "Add to favourites" [ref=f1e142]
        - link [ref=f1e146] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e152]: Queues
          - button "Add to favourites" [ref=f1e154]
        - link [ref=f1e158] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e164]: Import history
          - button "Add to favourites" [ref=f1e166]
    - generic [ref=f1e170]:
      - separator
      - button "Collapse" [ref=f1e172] [cursor=pointer]:
        - paragraph [ref=f1e177]: Collapse
      - paragraph [ref=f1e179]: v3.35.8 · a2e5c8d · Dec 7, 2026
  - main [ref=f1e180]:
    - navigation "Breadcrumb" [ref=f1e182]:
      - list [ref=f1e183]:
        - listitem [ref=f1e184]:
          - link "Patients" [ref=f1e185] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e186]: /
        - listitem [ref=f1e187]:
          - generic [ref=f1e188]: Register Patient
    - generic [ref=f1e190]:
      - generic [ref=f1e192]:
        - generic [ref=f1e193]:
          - generic [aria-hidden] [ref=f1e194]: Pt
          - generic [ref=f1e195]:
            - heading "Register Patient" [level=1] [ref=f1e196]
            - paragraph [ref=f1e197]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=f1e199] [cursor=pointer]
      - generic [ref=f1e206]:
        - button "Hide checklist 3" [pressed] [ref=f1e208] [cursor=pointer]:
          - generic [ref=f1e209]:
            - generic [ref=f1e215]: Hide checklist
            - generic [ref=f1e216]: "3"
        - generic [ref=f1e220]:
          - generic [ref=f1e223]:
            - generic [ref=f1e224]:
              - generic [ref=f1e225]:
                - heading [level=3] [ref=f1e226]:
                  - text: Patient registration
                  - emphasis [ref=f1e227]: — OPD
                - generic [ref=f1e228]: New patient intake
              - generic [ref=f1e229]:
                - generic [ref=f1e230]:
                  - generic [ref=f1e231]: "01"
                  - generic [ref=f1e232]: Required details
                - generic [ref=f1e233]:
                  - generic [ref=f1e234]: Unknown / unidentified patient
                  - generic [ref=f1e237]:
                    - checkbox "Unknown patient" [ref=f1e239] [cursor=pointer]
                    - generic [ref=f1e240] [cursor=pointer]:
                      - generic [ref=f1e241]: Unknown / unidentified patient — skip name and use UHID only
                      - paragraph [ref=f1e242]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
                - generic [ref=f1e243]:
                  - generic [ref=f1e244]: Name
                  - generic [ref=f1e247]:
                    - generic [ref=f1e249]:
                      - generic [ref=f1e250]: First name *
                      - textbox "First name" [ref=f1e252]: UiFirst1796643520350
                    - generic [ref=f1e254]:
                      - generic [ref=f1e255]: Last name
                      - textbox "Last name" [active] [ref=f1e257]: Journey
                - generic [ref=f1e258]:
                  - generic [ref=f1e259]: Sex · age
                  - generic [ref=f1e262]:
                    - generic [ref=f1e264]:
                      - generic [ref=f1e265]: Sex *
                      - combobox "Sex" [ref=f1e267] [cursor=pointer]
                    - generic [ref=f1e269]:
                      - generic [ref=f1e270]: Age (years) *
                      - generic [ref=f1e271]:
                        - textbox "Age (years)" [ref=f1e272]:
                          - /placeholder: Age in years
                        - generic [ref=f1e274]:
                          - button [aria-hidden] [ref=f1e275] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e278] [cursor=pointer]
                    - generic [ref=f1e282]:
                      - generic [ref=f1e283]: Or date of birth
                      - button "Or date of birth" [ref=f1e288] [cursor=pointer]: Select exact date of birth
                    - paragraph [ref=f1e290]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
                - generic [ref=f1e291]:
                  - generic [ref=f1e292]: Phone
                  - generic [ref=f1e293]:
                    - generic [ref=f1e294]:
                      - generic [ref=f1e295]: Phone *
                      - generic [ref=f1e297]:
                        - generic [ref=f1e298]:
                          - combobox "Primary phone country" [ref=f1e301]: IN +91
                          - textbox "Phone (primary) Phone Primary" [ref=f1e304]:
                            - /placeholder: xxxxxxxxxx
                        - paragraph [ref=f1e305]: India +91
                    - generic [ref=f1e307]:
                      - checkbox "Has no phone" [ref=f1e309] [cursor=pointer]
                      - generic [ref=f1e310] [cursor=pointer]:
                        - generic [ref=f1e311]: Has no phone
                        - paragraph [ref=f1e312]: Many elderly patients have none; the record says so rather than a made-up number.
                - generic [ref=f1e313]:
                  - generic [ref=f1e314]: Visit
                  - generic [ref=f1e317]:
                    - generic [ref=f1e319]:
                      - generic [ref=f1e320]: Department *
                      - combobox "Department" [ref=f1e322]
                    - generic [ref=f1e324]:
                      - generic [ref=f1e325]: Doctor
                      - combobox "Doctor" [ref=f1e327]
                    - generic [ref=f1e328]:
                      - generic [ref=f1e330]:
                        - checkbox "Send to OPD queue" [checked] [ref=f1e332] [cursor=pointer]
                        - generic [ref=f1e333] [cursor=pointer]: Send to OPD queue after registration
                      - generic [ref=f1e336]:
                        - checkbox "Open OPD after registration" [ref=f1e338] [cursor=pointer]
                        - generic [ref=f1e339] [cursor=pointer]: Open OPD visit after queue entry
              - generic [ref=f1e341]:
                - generic [ref=f1e342]:
                  - generic [ref=f1e343]: "02"
                  - generic [ref=f1e344]: More details (optional)
                - generic [ref=f1e345]:
                  - generic [ref=f1e346]: Prefix · middle name
                  - generic [ref=f1e349]:
                    - combobox "Prefix" [ref=f1e353]
                    - textbox "Middle name" [ref=f1e357]:
                      - /placeholder: Middle
                - generic [ref=f1e358]:
                  - generic [ref=f1e359]: Name in own script
                  - generic [ref=f1e362]:
                    - generic [ref=f1e364]:
                      - generic [ref=f1e365]: Script
                      - combobox "Script" [ref=f1e367] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                    - generic [ref=f1e369]:
                      - generic [ref=f1e370]: Name in the patient's script
                      - paragraph [ref=f1e371]: Optional. Search finds the patient from either spelling.
                      - textbox "Name in the patient's script" [ref=f1e373]
                    - generic [ref=f1e375]:
                      - paragraph [ref=f1e376]: "Suggested:"
                      - button "Use उइफिर्स्त1796643520350 जौर्नेय" [ref=f1e377] [cursor=pointer]:
                        - generic [ref=f1e378]: उइफिर्स्त1796643520350 जौर्नेय
                      - button "Use उईफीर्स्त1796643520350 जौर्नेय" [ref=f1e380] [cursor=pointer]:
                        - generic [ref=f1e381]: उईफीर्स्त1796643520350 जौर्नेय
                - generic [ref=f1e383]:
                  - generic [ref=f1e384]: Blood group
                  - combobox "Blood group" [ref=f1e388] [cursor=pointer]
                - generic [ref=f1e389]:
                  - generic [ref=f1e390]: Second phone
                  - generic [ref=f1e393]:
                    - generic [ref=f1e394]:
                      - combobox "Alternate phone country" [ref=f1e397]: IN +91
                      - textbox "Phone (alternate) Phone Alternate" [ref=f1e400]:
                        - /placeholder: Alternate phone
                    - paragraph [ref=f1e401]: India +91
              - generic [ref=f1e402]:
                - generic [ref=f1e403]:
                  - generic [ref=f1e404]: "04"
                  - generic [ref=f1e405]: Registration context
                - generic [ref=f1e406]:
                  - generic [ref=f1e407]: Patient type · source
                  - generic [ref=f1e408]:
                    - generic [ref=f1e410]:
                      - generic [ref=f1e413]:
                        - combobox "Registration type" [ref=f1e414] [cursor=pointer]: New
                        - button [aria-hidden] [ref=f1e415] [cursor=pointer]
                      - generic [ref=f1e420]:
                        - combobox "Registration source" [ref=f1e421] [cursor=pointer]: Walk-in
                        - button [aria-hidden] [ref=f1e422] [cursor=pointer]
                    - generic [ref=f1e425]:
                      - generic [ref=f1e426]: Came through campaign
                      - combobox "Came through campaign" [ref=f1e428]
                - generic [ref=f1e429]:
                  - generic [ref=f1e430]: Camp reference
                  - generic [ref=f1e433]:
                    - combobox "Camp reference" [ref=f1e437]
                    - combobox "Camp name" [ref=f1e441]
              - generic [ref=f1e442]:
                - generic [ref=f1e443]:
                  - generic [ref=f1e444]: "05"
                  - generic [ref=f1e445]: Clinical ownership
                - generic [ref=f1e446]:
                  - generic [ref=f1e447]: Clinical unit
                  - textbox "Clinical unit" [ref=f1e451]:
                    - /placeholder: Unit
                - generic [ref=f1e452]:
                  - generic [ref=f1e453]: Provisional diagnosis
                  - generic [ref=f1e456]:
                    - textbox "Initial diagnosis" [ref=f1e460]:
                      - /placeholder: Clinical impression at registration
                    - combobox "ICD-11 code" [ref=f1e464]
              - generic [ref=f1e465]:
                - generic [ref=f1e466]:
                  - generic [ref=f1e467]: "06"
                  - generic [ref=f1e468]: Allergy status
                - generic [ref=f1e469]:
                  - generic [ref=f1e470]: Allergy state*
                  - combobox "Allergy status" [ref=f1e474] [cursor=pointer]: Not asked yet
              - generic [ref=f1e475]:
                - generic [ref=f1e476]: Save now creates a minimum-fields patient; Register complete saves the full record.
                - generic [ref=f1e477]:
                  - button "Cancel" [ref=f1e478] [cursor=pointer]
                  - button "Save now" [ref=f1e481] [cursor=pointer]
                  - button "Next" [ref=f1e484] [cursor=pointer]
            - generic [ref=f1e489]:
              - button "1 Intake" [ref=f1e490]:
                - generic [ref=f1e491]: "1"
                - generic [ref=f1e494]: Intake
              - button "2 Contact & identity" [ref=f1e497]:
                - generic [ref=f1e498]: "2"
                - generic [ref=f1e501]: Contact & identity
              - button "3 Family · address · safety" [ref=f1e504]:
                - generic [ref=f1e505]: "3"
                - generic [ref=f1e508]: Family · address · safety
              - button "4 Prefs & billing" [ref=f1e511]:
                - generic [ref=f1e512]: "4"
                - generic [ref=f1e515]: Prefs & billing
              - button "5 Review" [ref=f1e518]:
                - generic [ref=f1e519]: "5"
                - generic [ref=f1e522]: Review
          - generic [ref=f1e526]:
            - generic [ref=f1e527]: Hospital registration
            - separator [ref=f1e530]
            - paragraph [ref=f1e531]: Intake checklist
            - generic [ref=f1e532]:
              - paragraph [ref=f1e533]
              - generic [ref=f1e538]:
                - paragraph [ref=f1e539]: Minimum-fields save
                - paragraph [ref=f1e540]: Identity, age/DOB, phone, department, and allergy state are checked before save.
            - generic [ref=f1e541]:
              - paragraph [ref=f1e542]
              - generic [ref=f1e546]:
                - paragraph [ref=f1e547]: Duplicate guard
                - paragraph [ref=f1e548]: MPI matching runs before the record is created and routes matches to full profile review.
            - generic [ref=f1e549]:
              - paragraph [ref=f1e550]
              - generic [ref=f1e555]:
                - paragraph [ref=f1e556]: OPD handoff
                - paragraph [ref=f1e557]: Registration can create and open the first OPD queue entry when department is selected.
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e558]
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