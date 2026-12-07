# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: accessibility/wcag-aaa-ui-journeys.spec.ts >> WCAG 2 AAA UI journeys >> front office can register a patient through keyboard-reachable UI
- Location: e2e/accessibility/wcag-aaa-ui-journeys.spec.ts:52:3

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
        - button "Notifications" [ref=f1e31] [cursor=pointer]
        - generic [ref=f1e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f1e47] [cursor=pointer]
        - separator [ref=f1e55]
        - generic [ref=f1e56] [cursor=pointer]:
          - generic [ref=f1e57]: E
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: E2E Super Admin mxd6gkf9
            - paragraph [ref=f1e61]: super admin
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Patient Registration" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e88]: Pt
          - generic [ref=f1e89]: Patients
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e98]: TB
          - generic [ref=f1e99]: Token Board
          - button "Add to favourites" [ref=f1e101]
        - link [ref=f1e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e108]: TC
          - generic [ref=f1e109]: Token Console
          - button "Add to favourites" [ref=f1e111]
        - link [ref=f1e115] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e118]: Imm
          - generic [ref=f1e119]: Immunisation clinic
          - button "Add to favourites" [ref=f1e121]
        - link [ref=f1e125] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e128]: FO
          - generic [ref=f1e129]: Front Office
          - button "Add to favourites" [ref=f1e131]
        - link [ref=f1e135] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e138]: Cns
          - generic [ref=f1e139]: Consent Management
          - button "Add to favourites" [ref=f1e141]
        - link [ref=f1e145] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e151]: Queues
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e163]: Import history
          - button "Add to favourites" [ref=f1e165]
    - generic [ref=f1e169]:
      - separator
      - button "Collapse" [ref=f1e171] [cursor=pointer]:
        - paragraph [ref=f1e176]: Collapse
      - paragraph [ref=f1e178]: v3.35.8 · a2e5c8d · Dec 7, 2026
  - main [ref=f1e179]:
    - navigation "Breadcrumb" [ref=f1e181]:
      - list [ref=f1e182]:
        - listitem [ref=f1e183]:
          - link "Patients" [ref=f1e184] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e185]: /
        - listitem [ref=f1e186]:
          - generic [ref=f1e187]: Register Patient
    - generic [ref=f1e189]:
      - generic [ref=f1e191]:
        - generic [ref=f1e192]:
          - generic [aria-hidden] [ref=f1e193]: Pt
          - generic [ref=f1e194]:
            - heading "Register Patient" [level=1] [ref=f1e195]
            - paragraph [ref=f1e196]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=f1e198] [cursor=pointer]
      - generic [ref=f1e205]:
        - button "Show checklist 3" [ref=f1e207] [cursor=pointer]:
          - generic [ref=f1e208]:
            - generic [ref=f1e214]: Show checklist
            - generic [ref=f1e215]: "3"
        - generic [ref=f1e222]:
          - generic [ref=f1e223]:
            - generic [ref=f1e224]:
              - heading [level=3] [ref=f1e225]:
                - text: Patient registration
                - emphasis [ref=f1e226]: — OPD
              - generic [ref=f1e227]: New patient intake
            - generic [ref=f1e228]:
              - generic [ref=f1e229]:
                - generic [ref=f1e230]: "01"
                - generic [ref=f1e231]: Required details
              - generic [ref=f1e232]:
                - generic [ref=f1e233]: Unknown / unidentified patient
                - generic [ref=f1e236]:
                  - checkbox "Unknown patient" [ref=f1e238] [cursor=pointer]
                  - generic [ref=f1e239] [cursor=pointer]:
                    - generic [ref=f1e240]: Unknown / unidentified patient — skip name and use UHID only
                    - paragraph [ref=f1e241]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
              - generic [ref=f1e242]:
                - generic [ref=f1e243]: Name
                - generic [ref=f1e246]:
                  - generic [ref=f1e248]:
                    - generic [ref=f1e249]: First name *
                    - textbox "First name" [ref=f1e251]: AaaFirst1796643587435
                  - generic [ref=f1e253]:
                    - generic [ref=f1e254]: Last name
                    - textbox "Last name" [active] [ref=f1e256]: Keyboard
              - generic [ref=f1e257]:
                - generic [ref=f1e258]: Sex · age
                - generic [ref=f1e261]:
                  - generic [ref=f1e263]:
                    - generic [ref=f1e264]: Sex *
                    - combobox "Sex" [ref=f1e266] [cursor=pointer]
                  - generic [ref=f1e268]:
                    - generic [ref=f1e269]: Age (years) *
                    - generic [ref=f1e270]:
                      - textbox "Age (years)" [ref=f1e271]:
                        - /placeholder: Age in years
                      - generic [ref=f1e273]:
                        - button [aria-hidden] [ref=f1e274] [cursor=pointer]
                        - button [aria-hidden] [ref=f1e277] [cursor=pointer]
                  - generic [ref=f1e281]:
                    - generic [ref=f1e282]: Or date of birth
                    - button "Or date of birth" [ref=f1e287] [cursor=pointer]: Select exact date of birth
                  - paragraph [ref=f1e289]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
              - generic [ref=f1e290]:
                - generic [ref=f1e291]: Phone
                - generic [ref=f1e292]:
                  - generic [ref=f1e293]:
                    - generic [ref=f1e294]: Phone *
                    - generic [ref=f1e296]:
                      - generic [ref=f1e297]:
                        - combobox "Primary phone country" [ref=f1e300]: IN +91
                        - textbox "Phone (primary) Phone Primary" [ref=f1e303]:
                          - /placeholder: xxxxxxxxxx
                      - paragraph [ref=f1e304]: India +91
                  - generic [ref=f1e306]:
                    - checkbox "Has no phone" [ref=f1e308] [cursor=pointer]
                    - generic [ref=f1e309] [cursor=pointer]:
                      - generic [ref=f1e310]: Has no phone
                      - paragraph [ref=f1e311]: Many elderly patients have none; the record says so rather than a made-up number.
              - generic [ref=f1e312]:
                - generic [ref=f1e313]: Visit
                - generic [ref=f1e316]:
                  - generic [ref=f1e318]:
                    - generic [ref=f1e319]: Department *
                    - combobox "Department" [ref=f1e321]
                  - generic [ref=f1e323]:
                    - generic [ref=f1e324]: Doctor
                    - combobox "Doctor" [ref=f1e326]
                  - generic [ref=f1e327]:
                    - generic [ref=f1e329]:
                      - checkbox "Send to OPD queue" [checked] [ref=f1e331] [cursor=pointer]
                      - generic [ref=f1e332] [cursor=pointer]: Send to OPD queue after registration
                    - generic [ref=f1e335]:
                      - checkbox "Open OPD after registration" [ref=f1e337] [cursor=pointer]
                      - generic [ref=f1e338] [cursor=pointer]: Open OPD visit after queue entry
            - generic [ref=f1e340]:
              - generic [ref=f1e341]:
                - generic [ref=f1e342]: "02"
                - generic [ref=f1e343]: More details (optional)
              - generic [ref=f1e344]:
                - generic [ref=f1e345]: Prefix · middle name
                - generic [ref=f1e348]:
                  - combobox "Prefix" [ref=f1e352]
                  - textbox "Middle name" [ref=f1e356]:
                    - /placeholder: Middle
              - generic [ref=f1e357]:
                - generic [ref=f1e358]: Name in own script
                - generic [ref=f1e361]:
                  - generic [ref=f1e363]:
                    - generic [ref=f1e364]: Script
                    - combobox "Script" [ref=f1e366] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                  - generic [ref=f1e368]:
                    - generic [ref=f1e369]: Name in the patient's script
                    - paragraph [ref=f1e370]: Optional. Search finds the patient from either spelling.
                    - textbox "Name in the patient's script" [ref=f1e372]
                  - generic [ref=f1e374]:
                    - paragraph [ref=f1e375]: "Suggested:"
                    - button "Use आअफिर्स्त1796643587435 केय्बोअर्द" [ref=f1e376] [cursor=pointer]:
                      - generic [ref=f1e377]: आअफिर्स्त1796643587435 केय्बोअर्द
                    - button "Use आअफीर्स्त1796643587435 केय्बोअर्द" [ref=f1e379] [cursor=pointer]:
                      - generic [ref=f1e380]: आअफीर्स्त1796643587435 केय्बोअर्द
              - generic [ref=f1e382]:
                - generic [ref=f1e383]: Blood group
                - combobox "Blood group" [ref=f1e387] [cursor=pointer]
              - generic [ref=f1e388]:
                - generic [ref=f1e389]: Second phone
                - generic [ref=f1e392]:
                  - generic [ref=f1e393]:
                    - combobox "Alternate phone country" [ref=f1e396]: IN +91
                    - textbox "Phone (alternate) Phone Alternate" [ref=f1e399]:
                      - /placeholder: Alternate phone
                  - paragraph [ref=f1e400]: India +91
            - generic [ref=f1e401]:
              - generic [ref=f1e402]:
                - generic [ref=f1e403]: "04"
                - generic [ref=f1e404]: Registration context
              - generic [ref=f1e405]:
                - generic [ref=f1e406]: Patient type · source
                - generic [ref=f1e407]:
                  - generic [ref=f1e409]:
                    - generic [ref=f1e412]:
                      - combobox "Registration type" [ref=f1e413] [cursor=pointer]: New
                      - button [aria-hidden] [ref=f1e414] [cursor=pointer]
                    - generic [ref=f1e419]:
                      - combobox "Registration source" [ref=f1e420] [cursor=pointer]: Walk-in
                      - button [aria-hidden] [ref=f1e421] [cursor=pointer]
                  - generic [ref=f1e424]:
                    - generic [ref=f1e425]: Came through campaign
                    - combobox "Came through campaign" [ref=f1e427]
              - generic [ref=f1e428]:
                - generic [ref=f1e429]: Camp reference
                - generic [ref=f1e432]:
                  - combobox "Camp reference" [ref=f1e436]
                  - combobox "Camp name" [ref=f1e440]
            - generic [ref=f1e441]:
              - generic [ref=f1e442]:
                - generic [ref=f1e443]: "05"
                - generic [ref=f1e444]: Clinical ownership
              - generic [ref=f1e445]:
                - generic [ref=f1e446]: Clinical unit
                - textbox "Clinical unit" [ref=f1e450]:
                  - /placeholder: Unit
              - generic [ref=f1e451]:
                - generic [ref=f1e452]: Provisional diagnosis
                - generic [ref=f1e455]:
                  - textbox "Initial diagnosis" [ref=f1e459]:
                    - /placeholder: Clinical impression at registration
                  - combobox "ICD-11 code" [ref=f1e463]
            - generic [ref=f1e464]:
              - generic [ref=f1e465]:
                - generic [ref=f1e466]: "06"
                - generic [ref=f1e467]: Allergy status
              - generic [ref=f1e468]:
                - generic [ref=f1e469]: Allergy state*
                - combobox "Allergy status" [ref=f1e473] [cursor=pointer]: Not asked yet
            - generic [ref=f1e474]:
              - generic [ref=f1e475]: Save now creates a minimum-fields patient; Register complete saves the full record.
              - generic [ref=f1e476]:
                - button "Cancel" [ref=f1e477] [cursor=pointer]
                - button "Save now" [ref=f1e480] [cursor=pointer]
                - button "Next" [ref=f1e483] [cursor=pointer]
          - generic [ref=f1e488]:
            - button "1 Intake" [ref=f1e489]:
              - generic [ref=f1e490]: "1"
              - generic [ref=f1e493]: Intake
            - button "2 Contact & identity" [ref=f1e496]:
              - generic [ref=f1e497]: "2"
              - generic [ref=f1e500]: Contact & identity
            - button "3 Family · address · safety" [ref=f1e503]:
              - generic [ref=f1e504]: "3"
              - generic [ref=f1e507]: Family · address · safety
            - button "4 Prefs & billing" [ref=f1e510]:
              - generic [ref=f1e511]: "4"
              - generic [ref=f1e514]: Prefs & billing
            - button "5 Review" [ref=f1e517]:
              - generic [ref=f1e518]: "5"
              - generic [ref=f1e521]: Review
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e523]
```

# Test source

```ts
  1   | import { expect, test, type Page } from "@playwright/test";
  2   | import { getE2EIdentity } from "../helpers/e2e-identities";
  3   | import { getAuthContextFromCookies } from "../helpers/api";
  4   | import { getOpdDept } from "../helpers/seed-resolvers";
  5   | import { loginAsRole, navigateTo, routeApiDirect } from "../helpers";
  6   | import { uniquePatient } from "../fixtures/patients";
  7   | import {
  8   |   expectCurrentFocusVisible,
  9   |   expectEnhancedTargetSizes,
  10  |   expectKeyboardFocusable,
  11  |   expectNamedInteractiveControls,
  12  |   expectWcag2AaaMachineChecks,
  13  | } from "../helpers/wcag";
  14  | 
  15  | function escapeRegExp(value: string): string {
  16  |   return value.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
  17  | }
  18  | 
  19  | function monitorCriticalUiFailures(page: Page): string[] {
  20  |   const failures: string[] = [];
  21  | 
  22  |   page.on("pageerror", (error) => failures.push(`pageerror: ${error.message}`));
  23  |   page.on("console", (message) => {
  24  |     if (message.type() === "error" && !/favicon|Failed to load resource/i.test(message.text())) {
  25  |       failures.push(`console: ${message.text()}`);
  26  |     }
  27  |   });
  28  |   page.on("response", (response) => {
  29  |     const url = new URL(response.url());
  30  |     if (url.pathname.startsWith("/api/") && response.status() >= 500) {
  31  |       failures.push(`${response.status()} ${url.pathname}${url.search}`);
  32  |     }
  33  |   });
  34  | 
  35  |   return failures;
  36  | }
  37  | 
  38  | async function chooseOption(page: Page, label: string | RegExp, option: string | RegExp) {
  39  |   await page.getByLabel(label).click();
  40  |   await page.getByRole("option", { name: option }).click();
  41  | }
  42  | 
  43  | test.describe("WCAG 2 AAA UI journeys", () => {
  44  |   test.beforeEach(async ({ page }) => {
  45  |     await routeApiDirect(page);
  46  |   });
  47  | 
  48  |   test.afterEach(async ({ page }) => {
  49  |     await page.unrouteAll({ behavior: "ignoreErrors" });
  50  |   });
  51  | 
  52  |   test("front office can register a patient through keyboard-reachable UI", async ({
  53  |     page,
  54  |     request,
  55  |   }) => {
  56  |     const runtimeFailures = monitorCriticalUiFailures(page);
  57  |     const ctx = await getAuthContextFromCookies(request);
  58  |     const department = await getOpdDept(ctx);
  59  |     const patient = uniquePatient({
  60  |       firstName: `AaaFirst${Date.now()}`,
  61  |       lastName: "Keyboard",
  62  |     });
  63  | 
  64  |     await navigateTo(page, "/patients");
  65  |     await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  66  |     await expect(page.locator("main")).toBeVisible();
  67  |     await expectNamedInteractiveControls(page);
  68  | 
  69  |     const registerButton = page.getByRole("button", { name: "Register Patient" });
  70  |     await expectKeyboardFocusable(registerButton, "Register Patient");
  71  |     await page.keyboard.press("Enter");
  72  | 
  73  |     await expect(page).toHaveURL(/\/patients\/register(?:[?#].*)?$/);
  74  |     await expect(page.getByRole("heading", { name: "Register Patient" })).toBeVisible();
  75  |     await page.keyboard.press("Tab");
  76  |     await expectCurrentFocusVisible(page, "registration workspace first tab stop");
  77  | 
  78  |     await page.getByLabel("First Name").fill(patient.firstName);
  79  |     await page.getByLabel("Last Name").fill(patient.lastName);
> 80  |     await page.getByLabel("Age years").fill("35");
      |                                        ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  81  |     await chooseOption(page, "Gender", "Female");
  82  |     await page.getByLabel(/Phone \(primary\)/).fill(patient.phone);
  83  |     await chooseOption(
  84  |       page,
  85  |       "Department",
  86  |       new RegExp(`${escapeRegExp(department.name)}.*${escapeRegExp(department.code)}`),
  87  |     );
  88  | 
  89  |     const sendToOpd = page.getByLabel("Send to OPD queue");
  90  |     if (await sendToOpd.isChecked().catch(() => false)) {
  91  |       await sendToOpd.uncheck();
  92  |     }
  93  | 
  94  |     await chooseOption(page, "Allergy status", "No known allergies");
  95  |     await page.getByRole("button", { name: "Save now" }).click();
  96  | 
  97  |     await expect(page).toHaveURL(/\/patients\/[0-9a-f-]{36}(?:[?#].*)?$/, {
  98  |       timeout: 15_000,
  99  |     });
  100 |     await expect(page.getByRole("tab", { name: "Overview" })).toBeVisible();
  101 |     expect(runtimeFailures, "journey must not trigger console errors or API 5xx").toEqual([]);
  102 |   });
  103 | 
  104 |   test("patient directory and registration surfaces pass WCAG 2 AAA machine gates", async ({
  105 |     page,
  106 |   }) => {
  107 |     await navigateTo(page, "/patients");
  108 |     await expect(page.locator("main")).toBeVisible();
  109 |     await expectWcag2AaaMachineChecks(page, { include: "main" });
  110 |     await expectNamedInteractiveControls(page);
  111 |     await expectEnhancedTargetSizes(page);
  112 | 
  113 |     await page.getByRole("button", { name: "Register Patient" }).click();
  114 |     await expect(page).toHaveURL(/\/patients\/register(?:[?#].*)?$/);
  115 |     await expectWcag2AaaMachineChecks(page, { include: "main" });
  116 |     await expectNamedInteractiveControls(page);
  117 |     await expectEnhancedTargetSizes(page);
  118 |   });
  119 | 
  120 |   test("procurement vendor and purchase-order action surfaces pass WCAG 2 AAA gates", async ({
  121 |     page,
  122 |   }) => {
  123 |     const runtimeFailures = monitorCriticalUiFailures(page);
  124 |     const identity = getE2EIdentity("procurement_officer");
  125 |     const stamp = String(Date.now()).slice(-9);
  126 |     const vendorCode = `AAAV${stamp.slice(-6)}`;
  127 |     const vendorName = `AAA UI Vendor ${stamp}`;
  128 | 
  129 |     await loginAsRole(page, identity.username, identity.password);
  130 |     await navigateTo(page, "/procurement");
  131 |     await expect(page.getByRole("heading", { name: "Procurement" })).toBeVisible();
  132 |     await expectWcag2AaaMachineChecks(page, { include: "main" });
  133 |     await expectNamedInteractiveControls(page);
  134 |     await expectEnhancedTargetSizes(page);
  135 | 
  136 |     const addVendorButton = page.getByRole("button", { name: "Add Vendor" });
  137 |     await expectKeyboardFocusable(addVendorButton, "Add Vendor");
  138 |     await page.keyboard.press("Enter");
  139 | 
  140 |     const vendorDrawer = page.getByRole("dialog").filter({ hasText: "Register New Vendor" });
  141 |     await expect(vendorDrawer).toBeVisible();
  142 |     await expectNamedInteractiveControls(page, '[role="dialog"]');
  143 |     await vendorDrawer.getByLabel("Vendor Code").fill(vendorCode);
  144 |     await vendorDrawer.getByLabel("Name").fill(vendorName);
  145 |     await vendorDrawer.getByRole("button", { name: "Register Vendor" }).click();
  146 | 
  147 |     const vendorRow = page.locator("tr", { hasText: vendorCode });
  148 |     await expect(vendorRow).toContainText(vendorName, { timeout: 10_000 });
  149 |     await vendorRow.getByRole("button", { name: "View details" }).click();
  150 |     await expect(page.getByRole("dialog").filter({ hasText: "Vendor Details" })).toBeVisible();
  151 |     await page.keyboard.press("Escape");
  152 | 
  153 |     await page.getByRole("tab", { name: "Purchase Orders" }).click();
  154 |     const newPoButton = page.getByRole("button", { name: "New PO" });
  155 |     await expectKeyboardFocusable(newPoButton, "New PO");
  156 |     await page.keyboard.press("Enter");
  157 |     await expect(page.getByRole("dialog").filter({ hasText: "Create Purchase Order" })).toBeVisible();
  158 |     await expectNamedInteractiveControls(page, '[role="dialog"]');
  159 |     await expectEnhancedTargetSizes(page, '[role="dialog"]');
  160 |     expect(runtimeFailures, "journey must not trigger console errors or API 5xx").toEqual([]);
  161 |   });
  162 | });
  163 | 
```