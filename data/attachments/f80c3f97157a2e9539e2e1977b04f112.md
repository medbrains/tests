# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: patients.spec.ts >> Patient Registration >> should open the full registration drawer with form fields
- Location: e2e/patients.spec.ts:119:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Registration & records')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Registration & records') with timeout 10000ms
  - waiting for getByText('Registration & records')

```

```yaml
- complementary "About MedBrains":
  - paragraph: MedBrains
  - paragraph: For Indian hospitals · NABH · ABDM
  - heading "The whole hospital. One system." [level=2]
  - paragraph: From the front desk to the discharge summary — OPD, wards, lab, pharmacy and billing, with every rule built in.
  - list:
    - listitem:
      - paragraph: One patient, one record
      - paragraph: A UHID at the front desk and the same chart in OPD, wards, lab, pharmacy and billing.
    - listitem:
      - paragraph: The rules are in the screens
      - paragraph: NABH workflows, Schedule H and NDPS at the counter, and every access on record.
    - listitem:
      - paragraph: Web and native apps
      - paragraph: Staff and patient apps for iPhone and Android, token boards for the waiting room.
    - listitem:
      - paragraph: Your hospital's data, sealed
      - paragraph: Each hospital is isolated in the database itself, and its data is kept in India.
  - region "Health tips":
    - paragraph: Health tip
    - paragraph: Move 30 minutes a day
    - paragraph: At least 150 minutes of moderate activity a week lowers heart-disease, diabetes and stroke risk.
    - paragraph: "Source: World Health Organization"
    - button "Pause health tips":
      - img
    - tablist "Choose a health tip":
      - tab "Tip 1 of 6" [selected]
      - tab "Tip 2 of 6"
      - tab "Tip 3 of 6"
      - tab "Tip 4 of 6"
      - tab "Tip 5 of 6"
      - tab "Tip 6 of 6"
    - button "Previous tip":
      - img
    - button "Next tip":
      - img
- main:
  - heading "Sign in" [level=1]
  - paragraph: Start with your hospital
  - text: Hospital code
  - paragraph: The code your hospital gave you, e.g. CITYHOSP.
  - img
  - textbox "Hospital code"
  - button "Continue" [disabled]
  - button "Dev credentials"
  - text: MedBrains v3.36.1
  - paragraph:
    - link "Terms":
      - /url: /terms
    - text: ·
    - link "Privacy":
      - /url: /privacy
```

# Test source

```ts
  1   | import { test, expect, type Page } from "@playwright/test";
  2   | import { uniquePatient, type PatientFormData } from "./fixtures/patients";
  3   | import {
  4   |   browserCookiesFromLogin,
  5   |   getE2EIdentity,
  6   |   loginForSession,
  7   | } from "./helpers/e2e-identities";
  8   | 
  9   | const BACKEND_URL = process.env.E2E_BACKEND_URL ?? "http://127.0.0.1:3000";
  10  | 
  11  | /**
  12  |  * Intercept /api/* requests at the Playwright network layer and forward
  13  |  * them directly to the backend, bypassing Vite proxy issues in Playwright.
  14  |  */
  15  | async function routeApiDirect(page: Page) {
  16  |   await page.route(
  17  |     (url) => url.pathname.startsWith("/api/") || url.pathname === "/api",
  18  |     async (route) => {
  19  |       const url = new URL(route.request().url());
  20  |       const backendUrl = `${BACKEND_URL}${url.pathname}${url.search}`;
  21  |       try {
  22  |         const response = await route.fetch({ url: backendUrl });
  23  |         await route.fulfill({ response });
  24  |       } catch {
  25  |         // Page navigated away while request was in flight
  26  |       }
  27  |     },
  28  |   );
  29  | }
  30  | 
  31  | /** Navigate to /patients, re-authenticating inline if the session expired. */
  32  | async function ensureOnPatientsPage(page: Page) {
  33  |   await page.goto("/patients");
  34  | 
  35  |   if (page.url().includes("/login")) {
  36  |     const admin = getE2EIdentity("super_admin");
  37  |     const session = await loginForSession(
  38  |       page.request,
  39  |       admin.username,
  40  |       admin.password,
  41  |     );
  42  |     await page.evaluate(
  43  |       (user) => {
  44  |         localStorage.setItem(
  45  |           "auth-storage",
  46  |           JSON.stringify({ state: { user }, version: 0 }),
  47  |         );
  48  |       },
  49  |       session.user,
  50  |     );
  51  |     const cookies = browserCookiesFromLogin(session);
  52  |     if (cookies.length > 0) {
  53  |       await page.context().addCookies(cookies);
  54  |     }
  55  |     await page.goto("/patients");
  56  |   }
  57  | 
> 58  |   await expect(page.getByText("Registration & records")).toBeVisible({
      |                                                          ^ Error: expect(locator).toBeVisible() failed
  59  |     timeout: 10_000,
  60  |   });
  61  | }
  62  | 
  63  | /** Open the registration drawer (full or quick) via the header button. */
  64  | async function openRegisterDrawer(page: Page, quick = false) {
  65  |   if (quick) {
  66  |     await page.getByRole("button", { name: "Quick Register" }).click();
  67  |   } else {
  68  |     await page
  69  |       .getByRole("button", { name: "Register Patient" })
  70  |       .first()
  71  |       .click();
  72  |   }
  73  | 
  74  |   const drawer = page.locator('[role="dialog"]');
  75  |   await expect(drawer).toBeVisible();
  76  |   await expect(
  77  |     drawer.getByRole("button", { name: "Register" }),
  78  |   ).toBeVisible({ timeout: 10_000 });
  79  |   return drawer;
  80  | }
  81  | 
  82  | /** Fill the registration form with patient data. */
  83  | async function fillRegistrationForm(
  84  |   drawer: ReturnType<Page["locator"]>,
  85  |   patient: PatientFormData,
  86  | ) {
  87  |   await drawer.getByLabel("First Name").fill(patient.firstName);
  88  |   await drawer.getByLabel(/Last Name/).fill(patient.lastName);
  89  |   await drawer.getByLabel(/Phone Primary/).fill(patient.phone);
  90  | }
  91  | 
  92  | test.describe("Patient Registration", () => {
  93  |   test.beforeEach(async ({ page }) => {
  94  |     await routeApiDirect(page);
  95  |     await ensureOnPatientsPage(page);
  96  |   });
  97  | 
  98  |   test.afterEach(async ({ page }) => {
  99  |     await page.unrouteAll({ behavior: "ignoreErrors" });
  100 |   });
  101 | 
  102 |   test("should display the patients page with header and actions", async ({
  103 |     page,
  104 |   }) => {
  105 |     await expect(page.getByText("Registration & records")).toBeVisible();
  106 | 
  107 |     await expect(
  108 |       page.getByRole("button", { name: "Register Patient" }).first(),
  109 |     ).toBeVisible();
  110 |     await expect(
  111 |       page.getByRole("button", { name: "Quick Register" }),
  112 |     ).toBeVisible();
  113 | 
  114 |     await expect(
  115 |       page.getByPlaceholder("Search by name, phone, UHID or Aadhaar"),
  116 |     ).toBeVisible();
  117 |   });
  118 | 
  119 |   test("should open the full registration drawer with form fields", async ({
  120 |     page,
  121 |   }) => {
  122 |     const drawer = await openRegisterDrawer(page);
  123 | 
  124 |     await expect(drawer.getByText("Register Patient")).toBeVisible();
  125 | 
  126 |     await expect(drawer.getByLabel("First Name")).toBeVisible();
  127 |     await expect(drawer.getByLabel(/Last Name/)).toBeVisible();
  128 |     await expect(drawer.getByLabel(/Phone Primary/)).toBeVisible();
  129 | 
  130 |     await expect(
  131 |       drawer.getByRole("button", { name: "Register" }),
  132 |     ).toBeVisible();
  133 |     await expect(
  134 |       drawer.getByRole("button", { name: "Cancel" }),
  135 |     ).toBeVisible();
  136 |   });
  137 | 
  138 |   test("should open the quick registration drawer", async ({ page }) => {
  139 |     const drawer = await openRegisterDrawer(page, true);
  140 |     await expect(drawer.getByText("Quick Registration")).toBeVisible();
  141 |     await expect(drawer.getByLabel("First Name")).toBeVisible();
  142 |   });
  143 | 
  144 |   test("should close registration drawer on cancel", async ({ page }) => {
  145 |     const drawer = await openRegisterDrawer(page);
  146 |     await drawer.getByRole("button", { name: "Cancel" }).click();
  147 |     await expect(drawer).not.toBeVisible({ timeout: 5_000 });
  148 |   });
  149 | 
  150 |   test("should register a patient via form fill and show in list", async ({
  151 |     page,
  152 |   }) => {
  153 |     const patient = uniquePatient();
  154 |     const drawer = await openRegisterDrawer(page);
  155 | 
  156 |     await fillRegistrationForm(drawer, patient);
  157 |     await drawer.getByRole("button", { name: "Register" }).click();
  158 | 
```