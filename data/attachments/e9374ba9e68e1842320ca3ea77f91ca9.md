# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: patients.spec.ts >> Patient Registration >> should display the patients page with header and actions
- Location: e2e/patients.spec.ts:102:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('button', { name: 'Quick Register' })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('button', { name: 'Quick Register' }) with timeout 10000ms
  - waiting for getByRole('button', { name: 'Quick Register' })

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to light mode" [checked]
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Super Admin mx1ofur0
  - paragraph: super admin
- navigation:
  - paragraph: Core
  - link "Dashboard Pin to favorites":
    - /url: /dashboard
    - text: Dashboard
    - button "Pin to favorites":
      - img
  - link "Approvals Pin to favorites":
    - /url: /approvals
    - img
    - text: Approvals
    - button "Pin to favorites":
      - img
  - link "My Earnings Pin to favorites":
    - /url: /my-earnings
    - text: My Earnings
    - button "Pin to favorites":
      - img
  - link "Health Pulse Pin to favorites":
    - /url: /health-pulse
    - text: Health Pulse
    - button "Pin to favorites":
      - img
  - link "Health intelligence Pin to favorites":
    - /url: /health-intel
    - text: Health intelligence
    - button "Pin to favorites":
      - img
  - link "Token Board Pin to favorites":
    - /url: /token-board
    - text: Token Board
    - button "Pin to favorites":
      - img
  - link "Token Console Pin to favorites":
    - /url: /token-console
    - text: Token Console
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Clinical
  - link "Patients Pin to favorites":
    - /url: /patients
    - text: Patients
    - button "Pin to favorites":
      - img
  - link "Immunisation clinic Pin to favorites":
    - /url: /immunization-clinic
    - text: Immunisation clinic
    - button "Pin to favorites":
      - img
  - link "OPD Queue Pin to favorites":
    - /url: /opd
    - text: OPD Queue
    - button "Pin to favorites":
      - img
  - link "Appointments Pin to favorites":
    - /url: /opd/appointments
    - text: Appointments
    - button "Pin to favorites":
      - img
  - link "Telemedicine Pin to favorites":
    - /url: /telemedicine
    - text: Telemedicine
    - button "Pin to favorites":
      - img
  - link "Doctor Sign-offs Pin to favorites":
    - /url: /doctor/signoffs
    - text: Doctor Sign-offs
    - button "Pin to favorites":
      - img
  - link "Emergency Pin to favorites":
    - /url: /emergency
    - text: Emergency
    - button "Pin to favorites":
      - img
  - link "Order Sets Pin to favorites":
    - /url: /order-sets
    - text: Order Sets
    - button "Pin to favorites":
      - img
  - link "Chronic Care Pin to favorites":
    - /url: /chronic-care
    - text: Chronic Care
    - button "Pin to favorites":
      - img
  - link "Home healthcare Pin to favorites":
    - /url: /home-healthcare
    - img
    - text: Home healthcare
    - button "Pin to favorites":
      - img
  - link "Home visits Pin to favorites":
    - /url: /home-visits
    - img
    - text: Home visits
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Diagnostics
  - link "Lab Pin to favorites":
    - /url: /lab
    - text: Lab
    - button "Pin to favorites":
      - img
  - link "Radiology Pin to favorites":
    - /url: /radiology
    - text: Radiology
    - button "Pin to favorites":
      - img
  - link "Ward Stock Pin to favorites":
    - /url: /ward-stock
    - img
    - text: Ward Stock
    - button "Pin to favorites":
      - img
  - link "Pharmacy Pin to favorites":
    - /url: /pharmacy
    - text: Pharmacy
    - button "Pin to favorites":
      - img
  - link "Pharmacy Finance Pin to favorites":
    - /url: /pharmacy/finance
    - text: Pharmacy Finance
    - button "Pin to favorites":
      - img
  - link "Fulfilment Queue Pin to favorites":
    - /url: /pharmacy/fulfilment
    - text: Fulfilment Queue
    - button "Pin to favorites":
      - img
  - link "Home Deliveries Pin to favorites":
    - /url: /pharmacy/deliveries
    - text: Home Deliveries
    - button "Pin to favorites":
      - img
  - link "Online orders Pin to favorites":
    - /url: /pharmacy/online-orders
    - text: Online orders
    - button "Pin to favorites":
      - img
  - link "H1 register Pin to favorites":
    - /url: /pharmacy/h1-register
    - text: H1 register
    - button "Pin to favorites":
      - img
  - link "Returns quarantine Pin to favorites":
    - /url: /pharmacy/quarantine
    - text: Returns quarantine
    - button "Pin to favorites":
      - img
  - link "NPPA ceilings Pin to favorites":
    - /url: /pharmacy/nppa-ceilings
    - text: NPPA ceilings
    - button "Pin to favorites":
      - img
  - link "Collection Counter Pin to favorites":
    - /url: /pharmacy/dispatch
    - text: Collection Counter
    - button "Pin to favorites":
      - img
  - link "Blood Bank Pin to favorites":
    - /url: /blood-bank
    - text: Blood Bank
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Inpatient
  - link "IPD Pin to favorites":
    - /url: /ipd
    - text: IPD
    - button "Pin to favorites":
      - img
  - link "Care View Pin to favorites":
    - /url: /care-view
    - text: Care View
    - button "Pin to favorites":
      - img
  - link "Case sheet review Pin to favorites":
    - /url: /case-sheet-review
    - img
    - text: Case sheet review
    - button "Pin to favorites":
      - img
  - link "ICU Pin to favorites":
    - /url: /icu
    - text: ICU
    - button "Pin to favorites":
      - img
  - link "Nurse Activities Pin to favorites":
    - /url: /nurse
    - text: Nurse Activities
    - button "Pin to favorites":
      - img
  - link "Operation Theatre Pin to favorites":
    - /url: /ot
    - text: Operation Theatre
    - button "Pin to favorites":
      - img
  - link "Diet & Kitchen Pin to favorites":
    - /url: /diet-kitchen
    - text: Diet & Kitchen
    - button "Pin to favorites":
      - img
  - link "Bedside Portal Pin to favorites":
    - /url: /bedside-portal
    - text: Bedside Portal
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Finance
  - link "Billing Pin to favorites":
    - /url: /billing
    - text: Billing
    - button "Pin to favorites":
      - img
  - link "Doctor Payouts Pin to favorites":
    - /url: /billing/doctor-payouts
    - text: Doctor Payouts
    - button "Pin to favorites":
      - img
  - link "Insurance & TPA Pin to favorites":
    - /url: /insurance
    - text: Insurance & TPA
    - button "Pin to favorites":
      - img
  - link "Procurement Pin to favorites":
    - /url: /procurement
    - text: Procurement
    - button "Pin to favorites":
      - img
  - link "Indent & Store Pin to favorites":
    - /url: /indent
    - text: Indent & Store
    - button "Pin to favorites":
      - img
  - link "Materials Pin to favorites":
    - /url: /materials
    - text: Materials
    - button "Pin to favorites":
      - img
  - link "Payroll Pin to favorites":
    - /url: /hr/payroll
    - img
    - text: Payroll
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Operations
  - link "Front Office Pin to favorites":
    - /url: /front-office
    - text: Front Office
    - button "Pin to favorites":
      - img
  - link "Smart Scheduling Pin to favorites":
    - /url: /scheduling
    - text: Smart Scheduling
    - button "Pin to favorites":
      - img
  - link "Command Center Pin to favorites":
    - /url: /command-center
    - text: Command Center
    - button "Pin to favorites":
      - img
  - link "Communications Pin to favorites":
    - /url: /communications
    - text: Communications
    - button "Pin to favorites":
      - img
  - link "Camp Management Pin to favorites":
    - /url: /camp
    - text: Camp Management
    - button "Pin to favorites":
      - img
  - link "Ambulance Pin to favorites":
    - /url: /ambulance
    - text: Ambulance
    - button "Pin to favorites":
      - img
  - link "Housekeeping Pin to favorites":
    - /url: /housekeeping
    - text: Housekeeping
    - button "Pin to favorites":
      - img
  - link "CSSD Pin to favorites":
    - /url: /cssd
    - text: CSSD
    - button "Pin to favorites":
      - img
  - link "Facilities Management Pin to favorites":
    - /url: /facilities
    - text: Facilities Management
    - button "Pin to favorites":
      - img
  - link "Biomedical Engineering Pin to favorites":
    - /url: /bme
    - text: Biomedical Engineering
    - button "Pin to favorites":
      - img
  - link "Security Pin to favorites":
    - /url: /security
    - text: Security
    - button "Pin to favorites":
      - img
  - link "Security intelligence Pin to favorites":
    - /url: /security/intelligence
    - img
    - text: Security intelligence
    - button "Pin to favorites":
      - img
  - link "MedBrains access Pin to favorites":
    - /url: /security/medbrains-access
    - img
    - text: MedBrains access
    - button "Pin to favorites":
      - img
  - link "HR & Staffing Pin to favorites":
    - /url: /hr
    - text: HR & Staffing
    - button "Pin to favorites":
      - img
  - link "Learning (LMS) Pin to favorites":
    - /url: /lms
    - text: Learning (LMS)
    - button "Pin to favorites":
      - img
  - link "Medical Records Pin to favorites":
    - /url: /mrd
    - text: Medical Records
    - button "Pin to favorites":
      - img
  - link "Clinical Knowledge Pin to favorites":
    - /url: /clinical-kb
    - text: Clinical Knowledge
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Network
  - link "Directory Pin to favorites":
    - /url: /directory
    - img
    - text: Directory
    - button "Pin to favorites":
      - img
  - link "Hospital groups Pin to favorites":
    - /url: /hospital-groups
    - img
    - text: Hospital groups
    - button "Pin to favorites":
      - img
  - link "Inter-hospital transfers Pin to favorites":
    - /url: /inter-hospital-transfers
    - img
    - text: Inter-hospital transfers
    - button "Pin to favorites":
      - img
  - link "Inter-hospital stock Pin to favorites":
    - /url: /inter-hospital-stock
    - img
    - text: Inter-hospital stock
    - button "Pin to favorites":
      - img
  - link "UHI requests Pin to favorites":
    - /url: /uhi-requests
    - img
    - text: UHI requests
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Marketing & Web
  - link "Marketing Pin to favorites":
    - /url: /marketing
    - img
    - text: Marketing
    - button "Pin to favorites":
      - img
  - link "Health packages Pin to favorites":
    - /url: /health-packages
    - img
    - text: Health packages
    - button "Pin to favorites":
      - img
  - link "Testimonials Pin to favorites":
    - /url: /testimonials
    - img
    - text: Testimonials
    - button "Pin to favorites":
      - img
  - link "Micro-site settings Pin to favorites":
    - /url: /microsite-settings
    - img
    - text: Micro-site settings
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Compliance
  - link "Quality Pin to favorites":
    - /url: /quality
    - text: Quality
    - button "Pin to favorites":
      - img
  - link "Infection Control Pin to favorites":
    - /url: /infection-control
    - text: Infection Control
    - button "Pin to favorites":
      - img
  - link "Consent Management Pin to favorites":
    - /url: /consent
    - text: Consent Management
    - button "Pin to favorites":
      - img
  - link "Regulatory Compliance Pin to favorites":
    - /url: /regulatory
    - text: Regulatory Compliance
    - button "Pin to favorites":
      - img
  - link "Privacy & CERT-In Pin to favorites":
    - /url: /privacy-compliance
    - text: Privacy & CERT-In
    - button "Pin to favorites":
      - img
  - link "ABDM dashboard Pin to favorites":
    - /url: /abdm/dashboard
    - img
    - text: ABDM dashboard
    - button "Pin to favorites":
      - img
  - link "Analytics & Dashboards Pin to favorites":
    - /url: /analytics
    - text: Analytics & Dashboards
    - button "Pin to favorites":
      - img
  - link "Paperless meter Pin to favorites":
    - /url: /analytics/paperless
    - text: Paperless meter
    - button "Pin to favorites":
      - img
  - link "Reports Center Pin to favorites":
    - /url: /reports
    - text: Reports Center
    - button "Pin to favorites":
      - img
  - link "Audit Trail Pin to favorites":
    - /url: /audit
    - text: Audit Trail
    - button "Pin to favorites":
      - img
  - link "SNOMED CT Pin to favorites":
    - /url: /terminology/snomed
    - img
    - text: SNOMED CT
    - button "Pin to favorites":
      - img
  - link "Utilization Review Pin to favorites":
    - /url: /utilization-review
    - text: Utilization Review
    - button "Pin to favorites":
      - img
  - link "Case Management Pin to favorites":
    - /url: /case-management
    - text: Case Management
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Specialty
  - link "Ophthalmology Pin to favorites":
    - /url: /specialty/ophthalmology
    - text: Ophthalmology
    - button "Pin to favorites":
      - img
  - link "Dental Pin to favorites":
    - /url: /specialty/dental
    - text: Dental
    - button "Pin to favorites":
      - img
  - link "Cath Lab Pin to favorites":
    - /url: /specialty/cath-lab
    - text: Cath Lab
    - button "Pin to favorites":
      - img
  - link "Endoscopy Pin to favorites":
    - /url: /specialty/endoscopy
    - text: Endoscopy
    - button "Pin to favorites":
      - img
  - link "Psychiatry Pin to favorites":
    - /url: /specialty/psychiatry
    - text: Psychiatry
    - button "Pin to favorites":
      - img
  - link "Physical Medicine Pin to favorites":
    - /url: /specialty/pmr
    - text: Physical Medicine
    - button "Pin to favorites":
      - img
  - link "Palliative Care Pin to favorites":
    - /url: /specialty/palliative
    - text: Palliative Care
    - button "Pin to favorites":
      - img
  - link "Maternity Pin to favorites":
    - /url: /specialty/maternity
    - text: Maternity
    - button "Pin to favorites":
      - img
  - link "Other Specialties Pin to favorites":
    - /url: /specialty/other
    - text: Other Specialties
    - button "Pin to favorites":
      - img
  - link "Cancer registry Pin to favorites":
    - /url: /specialty/cancer-registry
    - text: Cancer registry
    - button "Pin to favorites":
      - img
  - link "Clinical trials Pin to favorites":
    - /url: /clinical-trials
    - img
    - text: Clinical trials
    - button "Pin to favorites":
      - img
  - link "Long-term care Pin to favorites":
    - /url: /long-term-care
    - img
    - text: Long-term care
    - button "Pin to favorites":
      - img
  - link "Occupational Health Pin to favorites":
    - /url: /occupational-health
    - text: Occupational Health
    - button "Pin to favorites":
      - img
  - separator
  - paragraph: Administration
  - button "Admin":
    - text: Admin
    - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.33.2 · bd8151a · Nov 29, 2026
- main:
  - alert "Verify your email":
    - img
    - text: Verify your email
    - paragraph: Confirm e2e_superadmin_mx1ofur0@e2e.medbrains.localhost to secure your account — check your inbox for the link.
    - button "Resend"
  - navigation "Breadcrumb":
    - list:
      - listitem: Patients
  - heading "Patients" [level=1]
  - paragraph: Registration & records
  - paragraph: Patient directory
  - text: 1 record Permissioned fields Paced search
  - img
  - textbox "Search patients by UHID, name or phone":
    - /placeholder: Search by UHID, name, or phone...
  - button "Register Patient":
    - img
    - text: Register Patient
  - table:
    - rowgroup:
      - row "Sort by UHID Sort by Name Sort by Phone Gender Sort by Blood Group Sort by Category Sort by Status Payment Next Actions":
        - columnheader "Sort by UHID":
          - button "Sort by UHID": UHID
        - columnheader "Sort by Name":
          - button "Sort by Name": Name
        - columnheader "Sort by Phone":
          - button "Sort by Phone": Phone
        - columnheader "Gender"
        - columnheader "Sort by Blood Group":
          - button "Sort by Blood Group": Blood Group
        - columnheader "Sort by Category":
          - button "Sort by Category": Category
        - columnheader "Sort by Status":
          - button "Sort by Status": Status
        - columnheader "Payment"
        - columnheader "Next Actions"
        - columnheader
    - rowgroup:
      - row "UH-CANONICAL-1 Smoke Patient 9000000010 Female - General Registered - Actions Full profile":
        - cell "UH-CANONICAL-1":
          - paragraph: UH-CANONICAL-1
        - cell "Smoke Patient":
          - paragraph: Smoke Patient
        - cell "9000000010"
        - cell "Female":
          - img
          - text: Female
        - cell "-":
          - paragraph: "-"
        - cell "General":
          - img
          - text: General
        - cell "Registered":
          - img
          - text: Registered
        - cell "-":
          - paragraph: "-"
        - cell "Actions":
          - button "Actions":
            - text: Actions
            - img
        - cell "Full profile":
          - button "Full profile":
            - img
  - separator
  - paragraph: Showing 1–1 of 1 items
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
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
  58  |   await expect(page.getByText("Registration & records")).toBeVisible({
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
> 112 |     ).toBeVisible();
      |       ^ Error: expect(locator).toBeVisible() failed
  113 | 
  114 |     await expect(
  115 |       page.getByPlaceholder("Search by UHID, name, or phone..."),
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
  159 |     // Drawer should close on success
  160 |     await expect(drawer).not.toBeVisible({ timeout: 10_000 });
  161 | 
  162 |     // Patient should appear in the list
  163 |     await expect(page.getByText(patient.firstName)).toBeVisible({
  164 |       timeout: 10_000,
  165 |     });
  166 |   });
  167 | 
  168 |   test("should search for a registered patient", async ({ page }) => {
  169 |     // Register a patient first
  170 |     const patient = uniquePatient();
  171 |     const drawer = await openRegisterDrawer(page);
  172 |     await fillRegistrationForm(drawer, patient);
  173 |     await drawer.getByRole("button", { name: "Register" }).click();
  174 |     await expect(drawer).not.toBeVisible({ timeout: 10_000 });
  175 | 
  176 |     // Search by name
  177 |     const searchInput = page.getByPlaceholder(
  178 |       "Search by UHID, name, or phone...",
  179 |     );
  180 |     await searchInput.fill(patient.firstName);
  181 | 
  182 |     await expect(page.getByText(patient.firstName)).toBeVisible({
  183 |       timeout: 10_000,
  184 |     });
  185 |     await expect(page.getByText(patient.lastName)).toBeVisible();
  186 |   });
  187 | 
  188 |   test("should view patient details in the detail drawer", async ({
  189 |     page,
  190 |   }) => {
  191 |     // Register a patient first
  192 |     const patient = uniquePatient();
  193 |     const drawer = await openRegisterDrawer(page);
  194 |     await fillRegistrationForm(drawer, patient);
  195 |     await drawer.getByRole("button", { name: "Register" }).click();
  196 |     await expect(drawer).not.toBeVisible({ timeout: 10_000 });
  197 | 
  198 |     // Wait for patient to appear in list
  199 |     await expect(page.getByText(patient.firstName)).toBeVisible({
  200 |       timeout: 10_000,
  201 |     });
  202 | 
  203 |     // Click the view action button
  204 |     const row = page.locator("tr", { hasText: patient.firstName });
  205 |     await row.locator("button").first().click();
  206 | 
  207 |     // Detail drawer should open
  208 |     const detailDrawer = page.locator('[role="dialog"]');
  209 |     await expect(detailDrawer).toBeVisible({ timeout: 5_000 });
  210 | 
  211 |     // Should show patient info
  212 |     await expect(detailDrawer.getByText(patient.phone)).toBeVisible({
```