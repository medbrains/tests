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
            - paragraph [ref=f1e19]: Search...
            - generic [ref=f1e20]: ⌘K
        - button "Help" [ref=f1e21] [cursor=pointer]
        - button "Notes" [ref=f1e26] [cursor=pointer]
        - generic [ref=f1e31]:
          - generic [ref=f1e32]: "1"
          - button "Notifications" [ref=f1e33] [cursor=pointer]
        - generic [ref=f1e38] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f1e49] [cursor=pointer]
        - separator [ref=f1e57]
        - generic [ref=f1e58] [cursor=pointer]:
          - generic [ref=f1e59]: E
          - generic [ref=f1e61]:
            - paragraph [ref=f1e62]: E2E Super Admin mxzvtgsa
            - paragraph [ref=f1e63]: super admin
  - navigation [ref=f1e64]:
    - generic [ref=f1e67]:
      - generic [ref=f1e68]:
        - heading "Patient Registration" [level=2] [ref=f1e76]
        - link "All apps" [ref=f1e77] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e85]
      - generic [ref=f1e86]:
        - link [ref=f1e87] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e90]: Pt
          - generic [ref=f1e91]: Patients
          - button "Add to favourites" [ref=f1e93]
        - link [ref=f1e97] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e100]: TB
          - generic [ref=f1e101]: Token Board
          - button "Add to favourites" [ref=f1e103]
        - link [ref=f1e107] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e110]: TC
          - generic [ref=f1e111]: Token Console
          - button "Add to favourites" [ref=f1e113]
        - link [ref=f1e117] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e120]: Imm
          - generic [ref=f1e121]: Immunisation clinic
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e130]: FO
          - generic [ref=f1e131]: Front Office
          - button "Add to favourites" [ref=f1e133]
        - link [ref=f1e137] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e140]: Cns
          - generic [ref=f1e141]: Consent Management
          - button "Add to favourites" [ref=f1e143]
        - link [ref=f1e147] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e153]: Queues
          - button "Add to favourites" [ref=f1e155]
        - link [ref=f1e159] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e165]: Import history
          - button "Add to favourites" [ref=f1e167]
    - generic [ref=f1e171]:
      - separator
      - button "Collapse" [ref=f1e173] [cursor=pointer]:
        - paragraph [ref=f1e178]: Collapse
      - paragraph [ref=f1e180]: v3.36.1 · 9d0d3fe · Dec 23, 2026
  - main [ref=f1e181]:
    - navigation "Breadcrumb" [ref=f1e183]:
      - list [ref=f1e184]:
        - listitem [ref=f1e185]:
          - link "Patients" [ref=f1e186] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e187]: /
        - listitem [ref=f1e188]:
          - generic [ref=f1e189]: Register Patient
    - generic [ref=f1e191]:
      - generic [ref=f1e193]:
        - generic [ref=f1e194]:
          - generic [aria-hidden] [ref=f1e195]: Pt
          - generic [ref=f1e196]:
            - heading "Register Patient" [level=1] [ref=f1e197]
            - paragraph [ref=f1e198]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=f1e200] [cursor=pointer]
      - generic [ref=f1e207]:
        - button "Show checklist 3" [ref=f1e209] [cursor=pointer]:
          - generic [ref=f1e210]:
            - generic [ref=f1e216]: Show checklist
            - generic [ref=f1e217]: "3"
        - generic [ref=f1e224]:
          - generic [ref=f1e225]:
            - generic [ref=f1e226]:
              - heading [level=3] [ref=f1e227]:
                - text: Patient registration
                - emphasis [ref=f1e228]: — OPD
              - generic [ref=f1e229]: New patient intake
            - generic [ref=f1e230]:
              - generic [ref=f1e231]:
                - generic [ref=f1e232]: "01"
                - generic [ref=f1e233]: Required details
              - generic [ref=f1e234]:
                - generic [ref=f1e235]: Unknown / unidentified patient
                - generic [ref=f1e238]:
                  - checkbox "Unknown patient" [ref=f1e240] [cursor=pointer]
                  - generic [ref=f1e241] [cursor=pointer]:
                    - generic [ref=f1e242]: Unknown / unidentified patient — skip name and use UHID only
                    - paragraph [ref=f1e243]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
              - generic [ref=f1e244]:
                - generic [ref=f1e245]: Name
                - generic [ref=f1e248]:
                  - generic [ref=f1e250]:
                    - generic [ref=f1e251]: First name *
                    - textbox "First name" [ref=f1e253]: AaaFirst1798016310183
                  - generic [ref=f1e255]:
                    - generic [ref=f1e256]: Last name
                    - textbox "Last name" [active] [ref=f1e258]: Keyboard
              - generic [ref=f1e259]:
                - generic [ref=f1e260]: Sex · age
                - generic [ref=f1e263]:
                  - generic [ref=f1e265]:
                    - generic [ref=f1e266]: Sex *
                    - combobox "Sex" [ref=f1e268] [cursor=pointer]
                  - generic [ref=f1e270]:
                    - generic [ref=f1e271]: Age (years) *
                    - generic [ref=f1e272]:
                      - textbox "Age (years)" [ref=f1e273]:
                        - /placeholder: Age in years
                      - generic [ref=f1e275]:
                        - button [aria-hidden] [ref=f1e276] [cursor=pointer]
                        - button [aria-hidden] [ref=f1e279] [cursor=pointer]
                  - generic [ref=f1e283]:
                    - generic [ref=f1e284]: Or date of birth
                    - button "Or date of birth" [ref=f1e289] [cursor=pointer]: Select exact date of birth
                  - paragraph [ref=f1e291]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
              - generic [ref=f1e292]:
                - generic [ref=f1e293]: Phone
                - generic [ref=f1e294]:
                  - generic [ref=f1e295]:
                    - generic [ref=f1e296]: Phone *
                    - generic [ref=f1e298]:
                      - generic [ref=f1e299]:
                        - combobox "Primary phone country" [ref=f1e302]: IN +91
                        - textbox "Phone (primary) Phone Primary" [ref=f1e305]:
                          - /placeholder: xxxxxxxxxx
                      - paragraph [ref=f1e306]: India +91
                  - generic [ref=f1e308]:
                    - checkbox "Has no phone" [ref=f1e310] [cursor=pointer]
                    - generic [ref=f1e311] [cursor=pointer]:
                      - generic [ref=f1e312]: Has no phone
                      - paragraph [ref=f1e313]: Many elderly patients have none; the record says so rather than a made-up number.
              - generic [ref=f1e314]:
                - generic [ref=f1e315]: Visit
                - generic [ref=f1e318]:
                  - generic [ref=f1e320]:
                    - generic [ref=f1e321]: Department *
                    - combobox "Department" [ref=f1e323]
                  - generic [ref=f1e325]:
                    - generic [ref=f1e326]: Doctor
                    - combobox "Doctor" [ref=f1e328]
                  - generic [ref=f1e329]:
                    - generic [ref=f1e331]:
                      - checkbox "Send to OPD queue" [checked] [ref=f1e333] [cursor=pointer]
                      - generic [ref=f1e334] [cursor=pointer]: Send to OPD queue after registration
                    - generic [ref=f1e337]:
                      - checkbox "Open OPD after registration" [ref=f1e339] [cursor=pointer]
                      - generic [ref=f1e340] [cursor=pointer]: Open OPD visit after queue entry
            - generic [ref=f1e342]:
              - generic [ref=f1e343]:
                - generic [ref=f1e344]: "02"
                - generic [ref=f1e345]: More details (optional)
              - generic [ref=f1e346]:
                - generic [ref=f1e347]: Prefix · middle name
                - generic [ref=f1e350]:
                  - combobox "Prefix" [ref=f1e354]
                  - textbox "Middle name" [ref=f1e358]:
                    - /placeholder: Middle
              - generic [ref=f1e359]:
                - generic [ref=f1e360]: Name in own script
                - generic [ref=f1e363]:
                  - generic [ref=f1e365]:
                    - generic [ref=f1e366]: Script
                    - combobox "Script" [ref=f1e368] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                  - generic [ref=f1e370]:
                    - generic [ref=f1e371]: Name in the patient's script
                    - paragraph [ref=f1e372]: Optional. Search finds the patient from either spelling.
                    - textbox "Name in the patient's script" [ref=f1e374]
                  - generic [ref=f1e376]:
                    - paragraph [ref=f1e377]: "Suggested:"
                    - button "Use आअफिर्स्त1798016310183 केय्बोअर्द" [ref=f1e378] [cursor=pointer]:
                      - generic [ref=f1e379]: आअफिर्स्त1798016310183 केय्बोअर्द
                    - button "Use आअफीर्स्त1798016310183 केय्बोअर्द" [ref=f1e381] [cursor=pointer]:
                      - generic [ref=f1e382]: आअफीर्स्त1798016310183 केय्बोअर्द
              - generic [ref=f1e384]:
                - generic [ref=f1e385]: Blood group
                - combobox "Blood group" [ref=f1e389] [cursor=pointer]
              - generic [ref=f1e390]:
                - generic [ref=f1e391]: Second phone
                - generic [ref=f1e394]:
                  - generic [ref=f1e395]:
                    - combobox "Alternate phone country" [ref=f1e398]: IN +91
                    - textbox "Phone (alternate) Phone Alternate" [ref=f1e401]:
                      - /placeholder: Alternate phone
                  - paragraph [ref=f1e402]: India +91
            - generic [ref=f1e403]:
              - generic [ref=f1e404]:
                - generic [ref=f1e405]: "04"
                - generic [ref=f1e406]: Registration context
              - generic [ref=f1e407]:
                - generic [ref=f1e408]: Patient type · source
                - generic [ref=f1e409]:
                  - generic [ref=f1e411]:
                    - generic [ref=f1e414]:
                      - combobox "Registration type" [ref=f1e415] [cursor=pointer]: New
                      - button [aria-hidden] [ref=f1e416] [cursor=pointer]
                    - generic [ref=f1e421]:
                      - combobox "Registration source" [ref=f1e422] [cursor=pointer]: Walk-in
                      - button [aria-hidden] [ref=f1e423] [cursor=pointer]
                  - generic [ref=f1e426]:
                    - generic [ref=f1e427]: Came through campaign
                    - combobox "Came through campaign" [ref=f1e429]
              - generic [ref=f1e430]:
                - generic [ref=f1e431]: Camp reference
                - generic [ref=f1e434]:
                  - combobox "Camp reference" [ref=f1e438]
                  - combobox "Camp name" [ref=f1e442]
            - generic [ref=f1e443]:
              - generic [ref=f1e444]:
                - generic [ref=f1e445]: "05"
                - generic [ref=f1e446]: Clinical ownership
              - generic [ref=f1e447]:
                - generic [ref=f1e448]: Clinical unit
                - textbox "Clinical unit" [ref=f1e452]:
                  - /placeholder: Unit
              - generic [ref=f1e453]:
                - generic [ref=f1e454]: Provisional diagnosis
                - generic [ref=f1e457]:
                  - textbox "Initial diagnosis" [ref=f1e461]:
                    - /placeholder: Clinical impression at registration
                  - combobox "ICD-11 code" [ref=f1e465]
            - generic [ref=f1e466]:
              - generic [ref=f1e467]:
                - generic [ref=f1e468]: "06"
                - generic [ref=f1e469]: Allergy status
              - generic [ref=f1e470]:
                - generic [ref=f1e471]: Allergy state*
                - combobox "Allergy status" [ref=f1e475] [cursor=pointer]: Not asked yet
            - generic [ref=f1e476]:
              - generic [ref=f1e477]: Save now creates a minimum-fields patient; Register complete saves the full record.
              - generic [ref=f1e478]:
                - button "Cancel" [ref=f1e479] [cursor=pointer]
                - button "Save now" [ref=f1e482] [cursor=pointer]
                - button "Next" [ref=f1e485] [cursor=pointer]
          - generic [ref=f1e490]:
            - button "1 Intake" [ref=f1e491]:
              - generic [ref=f1e492]: "1"
              - generic [ref=f1e495]: Intake
            - button "2 Contact & identity" [ref=f1e498]:
              - generic [ref=f1e499]: "2"
              - generic [ref=f1e502]: Contact & identity
            - button "3 Family · address · safety" [ref=f1e505]:
              - generic [ref=f1e506]: "3"
              - generic [ref=f1e509]: Family · address · safety
            - button "4 Prefs & billing" [ref=f1e512]:
              - generic [ref=f1e513]: "4"
              - generic [ref=f1e516]: Prefs & billing
            - button "5 Review" [ref=f1e519]:
              - generic [ref=f1e520]: "5"
              - generic [ref=f1e523]: Review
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