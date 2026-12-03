# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: forms/patient-register.spec.ts >> PatientRegisterForm field validation >> DOB, age hint, calendar popover, and phone prefix stay usable
- Location: e2e/forms/patient-register.spec.ts:53:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for locator('input[aria-label="Age years"]')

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
            - paragraph [ref=e18]: Search...
            - generic [ref=e19]: ⌘K
        - button "Help" [ref=e20] [cursor=pointer]
        - button "Notes" [ref=e25] [cursor=pointer]
        - button "Notifications" [ref=e31] [cursor=pointer]
        - generic [ref=e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=e47] [cursor=pointer]
        - separator [ref=e55]
        - generic [ref=e56] [cursor=pointer]:
          - generic [ref=e57]: E
          - generic [ref=e59]:
            - paragraph [ref=e60]: E2E Super Admin mx6suaj6
            - paragraph [ref=e61]: super admin
  - navigation [ref=e62]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - heading "Patient Registration" [level=2] [ref=e74]
        - link "All apps" [ref=e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=e83]
      - generic [ref=e84]:
        - link [ref=e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=e88]: Pt
          - generic [ref=e89]: Patients
          - button "Add to favourites" [ref=e91]
        - link [ref=e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=e98]: TB
          - generic [ref=e99]: Token Board
          - button "Add to favourites" [ref=e101]
        - link [ref=e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=e108]: TC
          - generic [ref=e109]: Token Console
          - button "Add to favourites" [ref=e111]
        - link [ref=e115] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=e118]: Imm
          - generic [ref=e119]: Immunisation clinic
          - button "Add to favourites" [ref=e121]
        - link [ref=e125] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=e128]: FO
          - generic [ref=e129]: Front Office
          - button "Add to favourites" [ref=e131]
        - link [ref=e135] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=e138]: Cns
          - generic [ref=e139]: Consent Management
          - button "Add to favourites" [ref=e141]
        - link [ref=e145] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=e151]: Queues
          - button "Add to favourites" [ref=e153]
        - link [ref=e157] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=e163]: Import history
          - button "Add to favourites" [ref=e165]
    - generic [ref=e169]:
      - separator
      - button "Collapse" [ref=e171] [cursor=pointer]:
        - paragraph [ref=e176]: Collapse
      - paragraph [ref=e178]: v3.35.6 · d287e15 · Dec 3, 2026
  - main [ref=e179]:
    - navigation "Breadcrumb" [ref=e181]:
      - list [ref=e182]:
        - listitem [ref=e183]:
          - link "Patients" [ref=e184] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=e185]: /
        - listitem [ref=e186]:
          - generic [ref=e187]: Register Patient
    - generic [ref=e189]:
      - generic [ref=e191]:
        - generic [ref=e192]:
          - generic [aria-hidden] [ref=e193]: Pt
          - generic [ref=e194]:
            - heading "Register Patient" [level=1] [ref=e195]
            - paragraph [ref=e196]: Create a patient record and link the first OPD workflow when required.
        - button "Back to Patients" [ref=e198] [cursor=pointer]
      - generic [ref=e205]:
        - button "Show checklist 3" [ref=e207] [cursor=pointer]:
          - generic [ref=e208]:
            - generic [ref=e214]: Show checklist
            - generic [ref=e215]: "3"
        - generic [ref=e222]:
          - generic [ref=e223]:
            - generic [ref=e224]:
              - heading [level=3] [ref=e225]:
                - text: Patient registration
                - emphasis [ref=e226]: — OPD
              - generic [ref=e227]: New patient intake
            - generic [ref=e228]:
              - generic [ref=e229]:
                - generic [ref=e230]: "01"
                - generic [ref=e231]: Required details
              - generic [ref=e232]:
                - generic [ref=e233]: Unknown / unidentified patient
                - generic [ref=e236]:
                  - checkbox "Unknown patient" [ref=e238] [cursor=pointer]
                  - generic [ref=e239] [cursor=pointer]:
                    - generic [ref=e240]: Unknown / unidentified patient — skip name and use UHID only
                    - paragraph [ref=e241]: Name, sex, age and phone are then not needed. Use only when the patient cannot be identified.
              - generic [ref=e242]:
                - generic [ref=e243]: Name
                - generic [ref=e246]:
                  - generic [ref=e248]:
                    - generic [ref=e249]: First name *
                    - textbox "First name" [ref=e251]
                  - generic [ref=e253]:
                    - generic [ref=e254]: Last name
                    - textbox "Last name" [ref=e256]
              - generic [ref=e257]:
                - generic [ref=e258]: Sex · age
                - generic [ref=e261]:
                  - generic [ref=e263]:
                    - generic [ref=e264]: Sex *
                    - combobox "Sex" [ref=e266] [cursor=pointer]
                  - generic [ref=e268]:
                    - generic [ref=e269]: Age (years) *
                    - generic [ref=e270]:
                      - textbox "Age (years)" [ref=e271]:
                        - /placeholder: Age in years
                      - generic [ref=e273]:
                        - button [aria-hidden] [ref=e274] [cursor=pointer]
                        - button [aria-hidden] [ref=e277] [cursor=pointer]
                  - generic [ref=e281]:
                    - generic [ref=e282]: Or date of birth
                    - button "Or date of birth" [ref=e287] [cursor=pointer]: Select exact date of birth
                  - paragraph [ref=e289]: Select DOB to fill age automatically · Pick day in the calendar to set DOB, or type age to estimate DOB.
              - generic [ref=e290]:
                - generic [ref=e291]: Phone
                - generic [ref=e292]:
                  - generic [ref=e293]:
                    - generic [ref=e294]: Phone *
                    - generic [ref=e296]:
                      - generic [ref=e297]:
                        - combobox "Primary phone country" [ref=e300]: IN +91
                        - textbox "Phone (primary) Phone Primary" [ref=e303]:
                          - /placeholder: xxxxxxxxxx
                      - paragraph [ref=e304]: India +91
                  - generic [ref=e306]:
                    - checkbox "Has no phone" [ref=e308] [cursor=pointer]
                    - generic [ref=e309] [cursor=pointer]:
                      - generic [ref=e310]: Has no phone
                      - paragraph [ref=e311]: Many elderly patients have none; the record says so rather than a made-up number.
              - generic [ref=e312]:
                - generic [ref=e313]: Visit
                - generic [ref=e316]:
                  - generic [ref=e318]:
                    - generic [ref=e319]: Department *
                    - combobox "Department" [ref=e321]
                  - generic [ref=e323]:
                    - generic [ref=e324]: Doctor
                    - combobox "Doctor" [ref=e326]
                  - generic [ref=e327]:
                    - generic [ref=e329]:
                      - checkbox "Send to OPD queue" [checked] [ref=e331] [cursor=pointer]
                      - generic [ref=e332] [cursor=pointer]: Send to OPD queue after registration
                    - generic [ref=e335]:
                      - checkbox "Open OPD after registration" [ref=e337] [cursor=pointer]
                      - generic [ref=e338] [cursor=pointer]: Open OPD visit after queue entry
            - generic [ref=e340]:
              - generic [ref=e341]:
                - generic [ref=e342]: "02"
                - generic [ref=e343]: More details (optional)
              - generic [ref=e344]:
                - generic [ref=e345]: Prefix · middle name
                - generic [ref=e348]:
                  - combobox "Prefix" [ref=e352]
                  - textbox "Middle name" [ref=e356]:
                    - /placeholder: Middle
              - generic [ref=e357]:
                - generic [ref=e358]: Name in own script
                - generic [ref=e361]:
                  - generic [ref=e363]:
                    - generic [ref=e364]: Script
                    - combobox "Script" [ref=e366] [cursor=pointer]: Hindi / Marathi (देवनागरी)
                  - generic [ref=e368]:
                    - generic [ref=e369]: Name in the patient's script
                    - paragraph [ref=e370]: Optional. Search finds the patient from either spelling.
                    - textbox "Name in the patient's script" [ref=e372]
              - generic [ref=e373]:
                - generic [ref=e374]: Blood group
                - combobox "Blood group" [ref=e378] [cursor=pointer]
              - generic [ref=e379]:
                - generic [ref=e380]: Second phone
                - generic [ref=e383]:
                  - generic [ref=e384]:
                    - combobox "Alternate phone country" [ref=e387]: IN +91
                    - textbox "Phone (alternate) Phone Alternate" [ref=e390]:
                      - /placeholder: Alternate phone
                  - paragraph [ref=e391]: India +91
            - generic [ref=e392]:
              - generic [ref=e393]:
                - generic [ref=e394]: "04"
                - generic [ref=e395]: Registration context
              - generic [ref=e396]:
                - generic [ref=e397]: Patient type · source
                - generic [ref=e398]:
                  - generic [ref=e400]:
                    - generic [ref=e403]:
                      - combobox "Registration type" [ref=e404] [cursor=pointer]: New
                      - button [aria-hidden] [ref=e405] [cursor=pointer]
                    - generic [ref=e410]:
                      - combobox "Registration source" [ref=e411] [cursor=pointer]: Walk-in
                      - button [aria-hidden] [ref=e412] [cursor=pointer]
                  - generic [ref=e415]:
                    - generic [ref=e416]: Came through campaign
                    - combobox "Came through campaign" [ref=e418]
              - generic [ref=e419]:
                - generic [ref=e420]: Camp reference
                - generic [ref=e423]:
                  - combobox "Camp reference" [ref=e427]
                  - combobox "Camp name" [ref=e431]
            - generic [ref=e432]:
              - generic [ref=e433]:
                - generic [ref=e434]: "05"
                - generic [ref=e435]: Clinical ownership
              - generic [ref=e436]:
                - generic [ref=e437]: Clinical unit
                - textbox "Clinical unit" [ref=e441]:
                  - /placeholder: Unit
              - generic [ref=e442]:
                - generic [ref=e443]: Provisional diagnosis
                - generic [ref=e446]:
                  - textbox "Initial diagnosis" [ref=e450]:
                    - /placeholder: Clinical impression at registration
                  - combobox "ICD-11 code" [ref=e454]
            - generic [ref=e455]:
              - generic [ref=e456]:
                - generic [ref=e457]: "06"
                - generic [ref=e458]: Allergy status
              - generic [ref=e459]:
                - generic [ref=e460]: Allergy state*
                - combobox "Allergy status" [ref=e464] [cursor=pointer]: Not asked yet
            - generic [ref=e465]:
              - generic [ref=e466]: Save now creates a minimum-fields patient; Register complete saves the full record.
              - generic [ref=e467]:
                - button "Cancel" [ref=e468] [cursor=pointer]
                - button "Save now" [ref=e471] [cursor=pointer]
                - button "Next" [ref=e474] [cursor=pointer]
          - generic [ref=e479]:
            - button "1 Intake" [ref=e480]:
              - generic [ref=e481]: "1"
              - generic [ref=e484]: Intake
            - button "2 Contact & identity" [ref=e487]:
              - generic [ref=e488]: "2"
              - generic [ref=e491]: Contact & identity
            - button "3 Family · address · safety" [ref=e494]:
              - generic [ref=e495]: "3"
              - generic [ref=e498]: Family · address · safety
            - button "4 Prefs & billing" [ref=e501]:
              - generic [ref=e502]: "4"
              - generic [ref=e505]: Prefs & billing
            - button "5 Review" [ref=e508]:
              - generic [ref=e509]: "5"
              - generic [ref=e512]: Review
  - button "Open MedBrains assistant (drag to reposition)" [ref=e514]
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import type { Locator, Page } from "@playwright/test";
  3  | import { navigateTo, routeApiDirect } from "../helpers";
  4  | import { patientRegisterSchema } from "./schemas/patient-register";
  5  | 
  6  | test.describe("PatientRegisterForm field validation", () => {
  7  |   test.beforeEach(async ({ page }) => {
  8  |     await routeApiDirect(page);
  9  |     await navigateTo(page, patientRegisterSchema.navigatePath);
  10 |     await expect(page.getByText("Patient registration")).toBeVisible();
  11 |   });
  12 | 
  13 |   test.afterEach(async ({ page }) => {
  14 |     await page.unrouteAll({ behavior: "ignoreErrors" });
  15 |   });
  16 | 
  17 |   test("required fields reject blank submission", async ({ page }) => {
  18 |     await page.getByRole("button", { name: /Save now/i }).click();
  19 | 
  20 |     // The shared registration rules (#4668): a first name, a sex, and a phone
  21 |     // or "Has no phone". A last name is not required — one name is a whole name.
  22 |     await expect(page.getByText("First name is required")).toBeVisible();
  23 |     await expect(page.getByText("Choose the patient's sex")).toBeVisible();
  24 |     await expect(page.getByText("Enter a phone number, or tick Has no phone")).toBeVisible();
  25 |     await expect(page.getByText("Last name is required")).toHaveCount(0);
  26 |   });
  27 | 
  28 |   test("registration context exposes all canonical patient types and sources", async ({ page }) => {
  29 |     await expectSelectOptions(page, page.getByRole("combobox", { name: "Registration type" }), [
  30 |       "New",
  31 |       "Revisit",
  32 |       "Transfer in",
  33 |       "Referral",
  34 |       "Emergency",
  35 |       "Camp",
  36 |       "Telemedicine",
  37 |       "Pre-registration",
  38 |     ]);
  39 | 
  40 |     await expectSelectOptions(page, page.getByRole("combobox", { name: "Registration source" }), [
  41 |       "Walk-in",
  42 |       "Phone",
  43 |       "Online portal",
  44 |       "Mobile app",
  45 |       "Kiosk",
  46 |       "Referral",
  47 |       "Ambulance",
  48 |       "Camp",
  49 |       "Telemedicine",
  50 |     ]);
  51 |   });
  52 | 
  53 |   test("DOB, age hint, calendar popover, and phone prefix stay usable", async ({ page }) => {
  54 |     await expect(page.locator('input[aria-label="Primary phone country"]')).toHaveValue(/\+\d+/);
  55 |     await expect(page.locator('input[aria-label="Phone (primary) Phone Primary"]')).toBeVisible();
  56 | 
> 57 |     await page.locator('input[aria-label="Age years"]').fill("25");
     |                                                         ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  58 |     await expect(page.getByText(/As of today: 25 years/i)).toBeVisible();
  59 | 
  60 |     await page.getByLabel("Date of birth").click();
  61 |     await expect(page.getByRole("dialog")).toBeVisible();
  62 |   });
  63 | });
  64 | 
  65 | test.describe("PatientRegisterForm mobile viewport", () => {
  66 |   test.use({ viewport: { width: 390, height: 844 }, isMobile: true, hasTouch: true });
  67 | 
  68 |   test.beforeEach(async ({ page }) => {
  69 |     await routeApiDirect(page);
  70 |     await navigateTo(page, patientRegisterSchema.navigatePath);
  71 |     await expect(page.getByText("Patient registration")).toBeVisible();
  72 |   });
  73 | 
  74 |   test.afterEach(async ({ page }) => {
  75 |     await page.unrouteAll({ behavior: "ignoreErrors" });
  76 |   });
  77 | 
  78 |   test("keeps registration context usable on a mobile-sized device", async ({ page }) => {
  79 |     // Qualify by role. Mantine's Select renders the visible combobox *and* a
  80 |     // hidden input carrying the value for form submission, and both inherit
  81 |     // the label — so a bare getByLabel matches two elements and fails strict
  82 |     // mode. The field was visible the whole time; the locator was ambiguous.
  83 |     await expect(page.getByRole("combobox", { name: "Registration type" })).toBeVisible();
  84 |     await expect(page.getByRole("combobox", { name: "Registration source" })).toBeVisible();
  85 |     await expect(page.getByRole("combobox", { name: "Camp reference" })).toBeVisible();
  86 |     await expect(page.locator('input[aria-label="Primary phone country"]')).toBeVisible();
  87 |     await expect(page.locator('input[aria-label="Phone (primary) Phone Primary"]')).toBeVisible();
  88 |   });
  89 | });
  90 | 
  91 | async function expectSelectOptions(page: Page, trigger: Locator, labels: string[]) {
  92 |   await trigger.click();
  93 |   for (const label of labels) {
  94 |     await expect(page.getByRole("option", { name: label, exact: true })).toBeVisible();
  95 |   }
  96 |   await page.keyboard.press("Escape");
  97 | }
  98 | 
```