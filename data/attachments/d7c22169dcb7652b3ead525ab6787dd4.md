# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-journeys.spec.ts >> UI journeys and action surfaces >> store keeper uses the same procurement screen for receiving and stock review only
- Location: e2e/scenarios/ui-journeys.spec.ts:203:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('dialog').filter({ hasText: 'Create GRN' }).getByRole('button', { name: 'Create GRN', exact: true })

```

# Page snapshot

```yaml
- generic [ref=f3e1]:
  - generic [ref=f3e3]:
    - banner [ref=f3e4]:
      - generic [ref=f3e5]:
        - paragraph [ref=f3e9] [cursor=pointer]: MedBrains HMS
        - generic [ref=f3e10]:
          - separator [ref=f3e11]
          - button "Search... ⌘K" [ref=f3e12] [cursor=pointer]:
            - generic [ref=f3e13]:
              - paragraph [ref=f3e19]: Search...
              - generic [ref=f3e20]: ⌘K
          - button "Help" [ref=f3e21] [cursor=pointer]
          - button "Notes" [ref=f3e26] [cursor=pointer]
          - button "Notifications" [ref=f3e32] [cursor=pointer]
          - generic [ref=f3e37] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=f3e48] [cursor=pointer]
          - separator [ref=f3e56]
          - generic [ref=f3e57] [cursor=pointer]:
            - generic [ref=f3e58]: E
            - generic [ref=f3e60]:
              - paragraph [ref=f3e61]: E2E Store Keeper mxp7vs5l
              - paragraph [ref=f3e62]: store keeper
    - navigation [ref=f3e63]:
      - generic [ref=f3e66]:
        - generic [ref=f3e67]:
          - heading "Inventory & Stores" [level=2] [ref=f3e74]
          - link "All apps" [ref=f3e75] [cursor=pointer]:
            - /url: /home
          - separator [ref=f3e83]
        - generic [ref=f3e84]:
          - link [ref=f3e85] [cursor=pointer]:
            - /url: /materials
            - generic [aria-hidden] [ref=f3e88]: Mat
            - generic [ref=f3e89]: Materials
            - button "Add to favourites" [ref=f3e91]
          - link [ref=f3e95] [cursor=pointer]:
            - /url: /indent
            - generic [aria-hidden] [ref=f3e98]: Ind
            - generic [ref=f3e99]: Indent & Store
            - button "Add to favourites" [ref=f3e101]
      - generic [ref=f3e105]:
        - separator
        - button "Collapse" [ref=f3e107] [cursor=pointer]:
          - paragraph [ref=f3e112]: Collapse
        - paragraph [ref=f3e114]: v3.36.1 · 02bc896 · Dec 15, 2026
    - main [ref=f3e115]:
      - navigation "Breadcrumb" [ref=f3e117]:
        - list [ref=f3e118]:
          - listitem [ref=f3e119]:
            - generic [ref=f3e120]: Materials
      - generic [ref=f3e122]:
        - complementary [ref=f3e123]:
          - generic [ref=f3e125]:
            - paragraph [ref=f3e126]: Materials
            - tablist [ref=f3e127]:
              - tab "Requisitions" [ref=f3e128] [cursor=pointer]
              - tab "Inventory" [ref=f3e134] [cursor=pointer]
              - tab "Stores & Indents" [ref=f3e146] [cursor=pointer]
              - tab "Procurement" [selected] [ref=f3e152] [cursor=pointer]
              - tab "Analytics" [ref=f3e160] [cursor=pointer]
        - tabpanel "Procurement" [ref=f3e168]:
          - generic [ref=f3e169]:
            - generic [ref=f3e172]:
              - generic [aria-hidden] [ref=f3e173]: Mat
              - generic [ref=f3e174]:
                - heading "Procurement" [level=1] [ref=f3e175]
                - paragraph [ref=f3e176]: Vendors, purchase orders, GRN, rate contracts, and batch stock
            - generic [ref=f3e177]:
              - tablist [ref=f3e178]:
                - tab "Purchase Orders" [ref=f3e179] [cursor=pointer]
                - tab "GRN" [selected] [ref=f3e185] [cursor=pointer]
                - tab "Bill scans" [ref=f3e193] [cursor=pointer]
                - tab "Batch Stock" [ref=f3e201] [cursor=pointer]
                - tab "Consignment" [ref=f3e208] [cursor=pointer]
                - tab "Store Locations" [ref=f3e213] [cursor=pointer]
              - tabpanel "GRN" [ref=f3e220]:
                - button "New GRN" [ref=f3e222] [cursor=pointer]
                - heading "No goods receipt notes" [level=4] [ref=f3e231]
  - dialog [ref=f3e233]:
    - banner [ref=f3e234]:
      - heading "Create GRN" [level=2] [ref=f3e235]
      - button "Close Create GRN" [active] [ref=f3e236] [cursor=pointer]
    - generic [ref=f3e240]:
      - generic [ref=f3e241]:
        - generic [ref=f3e242]: Purchase Order *
        - combobox "Purchase Order" [ref=f3e244]
      - generic [ref=f3e245]:
        - generic [ref=f3e246]: Receive into store
        - combobox "Receive into store" [disabled] [ref=f3e248]
      - generic [ref=f3e249]:
        - generic [ref=f3e250]:
          - generic [ref=f3e251]: Invoice Number
          - textbox "Invoice Number" [ref=f3e253]
        - generic [ref=f3e254]:
          - generic [ref=f3e255]: Invoice date
          - textbox "Invoice date" [ref=f3e257]
        - generic [ref=f3e258]:
          - generic [ref=f3e259]: Bill total (₹)
          - paragraph [ref=f3e260]: The lines must add up to it
          - generic [ref=f3e261]:
            - textbox "Bill total (₹)" [ref=f3e262]
            - generic [ref=f3e264]:
              - button [aria-hidden] [ref=f3e265] [cursor=pointer]
              - button [aria-hidden] [ref=f3e268] [cursor=pointer]
      - generic [ref=f3e271]:
        - generic [ref=f3e272]: Notes
        - textbox "Notes" [ref=f3e274]
      - paragraph [ref=f3e275]: Items
      - table [ref=f3e276]:
        - rowgroup [ref=f3e277]:
          - row [ref=f3e278]:
            - columnheader "Item" [ref=f3e279]
            - columnheader "Received" [ref=f3e280]
            - columnheader "Accepted" [ref=f3e281]
            - columnheader "Free" [ref=f3e282]
            - columnheader "Batch" [ref=f3e283]
            - columnheader "Expiry" [ref=f3e284]
            - columnheader "Rate" [ref=f3e285]
            - columnheader "MRP" [ref=f3e286]
            - columnheader "GST %" [ref=f3e287]
            - columnheader "HSN" [ref=f3e288]
        - rowgroup [ref=f3e289]:
          - row [ref=f3e290]:
            - cell [ref=f3e291]:
              - paragraph [ref=f3e292]: line 1
            - cell [ref=f3e293]:
              - generic [ref=f3e295]:
                - textbox "Received — line 1" [ref=f3e296]: "1"
                - generic [ref=f3e298]:
                  - button [aria-hidden] [ref=f3e299] [cursor=pointer]
                  - button [aria-hidden] [ref=f3e302] [cursor=pointer]
            - cell [ref=f3e305]:
              - generic [ref=f3e307]:
                - textbox "Accepted — line 1" [ref=f3e308]: "1"
                - generic [ref=f3e310]:
                  - button [aria-hidden] [ref=f3e311] [cursor=pointer]
                  - button [aria-hidden] [ref=f3e314] [cursor=pointer]
            - cell [ref=f3e317]:
              - generic [ref=f3e319]:
                - textbox "Free — line 1" [ref=f3e320]
                - generic [ref=f3e322]:
                  - button [aria-hidden] [ref=f3e323] [cursor=pointer]
                  - button [aria-hidden] [ref=f3e326] [cursor=pointer]
            - cell [ref=f3e329]:
              - textbox "Batch — line 1" [ref=f3e332]:
                - /placeholder: "Batch #"
            - cell [ref=f3e333]:
              - textbox "Expiry — line 1" [ref=f3e336]:
                - /placeholder: YYYY-MM-DD
            - cell [ref=f3e337]:
              - generic [ref=f3e339]:
                - textbox "Rate — line 1" [ref=f3e340]: "0"
                - generic [ref=f3e342]:
                  - button [aria-hidden] [ref=f3e343] [cursor=pointer]
                  - button [disabled] [aria-hidden] [ref=f3e346]
            - cell [ref=f3e349]:
              - generic [ref=f3e351]:
                - textbox "MRP — line 1" [ref=f3e352]
                - generic [ref=f3e354]:
                  - button [aria-hidden] [ref=f3e355] [cursor=pointer]
                  - button [aria-hidden] [ref=f3e358] [cursor=pointer]
            - cell [ref=f3e361]:
              - generic [ref=f3e363]:
                - textbox "GST % — line 1" [ref=f3e364]
                - generic [ref=f3e366]:
                  - button [aria-hidden] [ref=f3e367] [cursor=pointer]
                  - button [aria-hidden] [ref=f3e370] [cursor=pointer]
            - cell [ref=f3e373]:
              - textbox "HSN — line 1" [ref=f3e376]
      - button "Save draft GRN" [ref=f3e377] [cursor=pointer]
```

# Test source

```ts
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
  228 |     await expect(grnDrawer).toBeVisible();
> 229 |     await grnDrawer.getByRole("button", { name: "Create GRN", exact: true }).click();
      |                                                                              ^ Error: locator.click: Test timeout of 30000ms exceeded.
  230 |     await expect(grnDrawer.getByRole("combobox", { name: "Purchase Order" })).toBeVisible();
  231 |     await grnDrawer.getByRole("button", { name: "Close Create GRN" }).click();
  232 |     await expect(grnDrawer).toBeHidden();
  233 | 
  234 |     await page.getByRole("tab", { name: "Store Locations" }).click();
  235 |     await expect(page.getByRole("button", { name: "Add Location" })).toHaveCount(0);
  236 |     expect(runtimeFailures, "store keeper procurement journey must not trigger API 4xx/5xx").toEqual(
  237 |       [],
  238 |     );
  239 |   });
  240 | 
  241 |   test("lab technician is blocked from the procurement screen and navigation", async ({ page }) => {
  242 |     await loginAndNavigate(page, "lab_technician", "/dashboard");
  243 |     // Procurement lives in the stores app, which the launcher does not offer them.
  244 |     expect(await launcherAppNames(page)).not.toContain("Inventory & Stores");
  245 |     await expectDirectRouteDenied(page, "/procurement");
  246 |   });
  247 | 
  248 |   const patientDirectoryCases = [
  249 |     { role: "receptionist", canRegister: true },
  250 |     { role: "doctor", canRegister: true },
  251 |     { role: "nurse", canRegister: false },
  252 |     { role: "audit_officer", canRegister: false },
  253 |     { role: "mrd_officer", canRegister: false },
  254 |   ];
  255 | 
  256 |   for (const c of patientDirectoryCases) {
  257 |     test(`${c.role} patient directory journey reflects registration permission`, async ({ page }) => {
  258 |       const runtimeFailures = monitorRuntimeFailures(page);
  259 | 
  260 |       await loginAndNavigate(page, c.role, "/patients");
  261 |       await expect(page.getByRole("heading", { name: "Patients", exact: true })).toBeVisible();
  262 |       await expect(page.getByPlaceholder("Search by name, phone, UHID or Aadhaar")).toBeVisible();
  263 | 
  264 |       const registerButton = page.getByRole("button", { name: "Register Patient" }).first();
  265 |       if (c.canRegister) {
  266 |         await expectKeyboardFocusable(registerButton, "Register Patient");
  267 |       } else {
  268 |         await expect(registerButton).toHaveCount(0);
  269 |       }
  270 |       expect(runtimeFailures, `${c.role} patient directory must not trigger API 4xx/5xx`).toEqual(
  271 |         [],
  272 |       );
  273 |     });
  274 |   }
  275 | 
  276 |   test("security guard uses the same front-office screen for visitor/pass review only", async ({
  277 |     page,
  278 |   }) => {
  279 |     const runtimeFailures = monitorRuntimeFailures(page);
  280 | 
  281 |     await loginAndNavigate(page, "security_guard", "/dashboard");
  282 |     // Front Office is a screen of the registration app, their one app.
  283 |     await openLauncherApp(page, "Patient Registration");
  284 |     await openSidebar(page);
  285 |     await expectSidebarEntry(page, "Front Office");
  286 |     await navigateTo(page, "/front-office");
  287 | 
  288 |     await expect(page.getByRole("heading", { name: "Front Office" })).toBeVisible();
  289 |     await expect(page.getByRole("tab", { name: "Visitor Management" })).toBeVisible();
  290 |     await expect(page.getByRole("tab", { name: "Visitor Analytics" })).toBeVisible();
  291 |     await expect(page.getByRole("tab", { name: "Patient Flow" })).toHaveCount(0);
  292 |     await expect(page.getByRole("tab", { name: "Queue Dashboard" })).toHaveCount(0);
  293 |     await expect(page.getByRole("tab", { name: "Queue Configuration" })).toHaveCount(0);
  294 |     await expect(page.getByRole("tab", { name: "Queue Metrics" })).toHaveCount(0);
  295 |     await page.getByRole("tab", { name: "Visitor Management" }).click();
  296 |     await expect(page.getByText("Visitor Registrations")).toBeVisible();
  297 |     await expect(page.getByText(/Visitor Passes/)).toBeVisible();
  298 |     await expect(page.getByRole("button", { name: "Register Visitor" })).toHaveCount(0);
  299 |     expect(runtimeFailures, "security front-office journey must not trigger API 4xx/5xx").toEqual(
  300 |       [],
  301 |     );
  302 |   });
  303 | 
  304 |   test("front office staff can open visitor registration on the shared front-office screen", async ({
  305 |     page,
  306 |   }) => {
  307 |     const runtimeFailures = monitorRuntimeFailures(page);
  308 | 
  309 |     await loginAndNavigate(page, "front_office_staff", "/front-office");
  310 |     await expect(page.getByRole("heading", { name: "Front Office" })).toBeVisible();
  311 |     await page.getByRole("tab", { name: "Visitor Management" }).click();
  312 |     const registerVisitor = page.getByRole("button", { name: "Register Visitor" });
  313 |     await expectKeyboardFocusable(registerVisitor, "Register Visitor");
  314 |     await page.keyboard.press("Enter");
  315 |     await expect(page.getByRole("dialog").filter({ hasText: "Register Visitor" })).toBeVisible();
  316 |     expect(runtimeFailures, "front-office staff journey must not trigger API 4xx/5xx").toEqual([]);
  317 |   });
  318 | 
  319 |   const roleWorkspaceCases = [
  320 |     { role: "lab_technician", navLabel: "Lab", path: "/lab" },
  321 |     { role: "pharmacist", navLabel: "Pharmacy", path: "/pharmacy" },
  322 |     { role: "billing_clerk", navLabel: "Billing", path: "/billing" },
  323 |     {
  324 |       role: "procurement_officer",
  325 |       navLabel: "Procurement",
  326 |       path: "/procurement",
  327 |     },
  328 |     { role: "store_keeper", navLabel: "Indent & Store", path: "/indent" },
  329 |     { role: "nurse", navLabel: "Nurse Activities", path: "/nurse" },
```