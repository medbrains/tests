# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-journeys.spec.ts >> UI journeys and action surfaces >> hr_officer can reach HR & Staffing workspace and see actionable UI
- Location: e2e/scenarios/ui-journeys.spec.ts:381:5

# Error details

```
Error: workspace must not trigger console errors or API 4xx/5xx

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 3

- Array []
+ Array [
+   "403 /api/setup/departments",
+ ]
```

# Page snapshot

```yaml
- generic [ref=f2e3]:
  - banner [ref=f2e4]:
    - generic [ref=f2e5]:
      - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f2e10]:
        - separator [ref=f2e11]
        - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
          - generic [ref=f2e13]:
            - paragraph [ref=f2e19]: Search...
            - generic [ref=f2e20]: ⌘K
        - button "Help" [ref=f2e21] [cursor=pointer]
        - button "Notes" [ref=f2e26] [cursor=pointer]
        - button "Notifications" [ref=f2e32] [cursor=pointer]
        - generic [ref=f2e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f2e48] [cursor=pointer]
        - separator [ref=f2e56]
        - generic [ref=f2e57] [cursor=pointer]:
          - generic [ref=f2e58]: E
          - generic [ref=f2e60]:
            - paragraph [ref=f2e61]: E2E HR Officer mybcnat2
            - paragraph [ref=f2e62]: hr officer
  - navigation [ref=f2e63]:
    - generic [ref=f2e66]:
      - generic [ref=f2e67]:
        - heading "Human Resources" [level=2] [ref=f2e74]
        - link "All apps" [ref=f2e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f2e83]
      - generic [ref=f2e84]:
        - link [active] [ref=f2e85] [cursor=pointer]:
          - /url: /hr
          - generic [aria-hidden] [ref=f2e88]: HR
          - generic [ref=f2e89]: HR & Staffing
          - button "Add to favourites" [ref=f2e91]
        - link [ref=f2e95] [cursor=pointer]:
          - /url: /hr/payroll
          - generic [ref=f2e100]: Payroll
          - button "Add to favourites" [ref=f2e102]
    - generic [ref=f2e106]:
      - separator
      - button "Collapse" [ref=f2e108] [cursor=pointer]:
        - paragraph [ref=f2e113]: Collapse
      - paragraph [ref=f2e115]: v3.36.1 · 7bf8315 · Dec 31, 2026
  - main [ref=f2e116]:
    - navigation "Breadcrumb" [ref=f2e118]:
      - list [ref=f2e119]:
        - listitem [ref=f2e120]:
          - generic [ref=f2e121]: HR & Staffing
    - generic [ref=f2e123]:
      - generic [ref=f2e126]:
        - generic [aria-hidden] [ref=f2e127]: HR
        - generic [ref=f2e128]:
          - heading "HR & Staff Management" [level=1] [ref=f2e129]
          - paragraph [ref=f2e130]: Employee directory, attendance, leave, roster, training, and compliance
      - generic [ref=f2e131]:
        - generic [ref=f2e132]:
          - tablist [ref=f2e133]:
            - tab "Calendar" [selected] [ref=f2e134] [cursor=pointer]
            - tab "Employees" [ref=f2e139] [cursor=pointer]
            - tab "Attendance" [ref=f2e147] [cursor=pointer]
            - tab "Duty Hours" [ref=f2e153] [cursor=pointer]
            - tab "Leave" [ref=f2e159] [cursor=pointer]
            - tab "Duty Roster" [ref=f2e164] [cursor=pointer]
          - button "More (4)" [ref=f2e170] [cursor=pointer]
        - tabpanel "Calendar" [ref=f2e176]:
          - generic [ref=f2e177]:
            - generic [ref=f2e178]:
              - generic [ref=f2e179]:
                - generic [ref=f2e180]: Department
                - textbox "Department" [invalid] [ref=f2e185]:
                  - /placeholder: All departments
                - paragraph [ref=f2e186]: Departments did not load. You don't have access to this. Ask your administrator.
              - generic [ref=f2e187]:
                - generic [ref=f2e188]: Staff
                - textbox "Staff" [ref=f2e194]:
                  - /placeholder: Search staff by name or code
            - generic [ref=f2e196]:
              - generic [ref=f2e198]:
                - generic [ref=f2e199]:
                  - generic [ref=f2e200]:
                    - button "Today" [ref=f2e201] [cursor=pointer]
                    - button "Previous month" [ref=f2e204] [cursor=pointer]
                    - button "Next month" [ref=f2e208] [cursor=pointer]
                    - paragraph [ref=f2e212]: December 2026
                  - radiogroup "Calendar view" [ref=f2e213]:
                    - generic [ref=f2e215]:
                      - radio "Day"
                      - generic [ref=f2e216] [cursor=pointer]: Day
                    - generic [ref=f2e217]:
                      - radio "Week"
                      - generic [ref=f2e218] [cursor=pointer]: Week
                    - generic [ref=f2e219]:
                      - radio "Month" [checked]
                      - generic [ref=f2e220] [cursor=pointer]: Month
                - generic [ref=f2e225]:
                  - generic [ref=f2e226]:
                    - generic [ref=f2e227]: Mon
                    - generic [ref=f2e228]: Tue
                    - generic [ref=f2e229]: Wed
                    - generic [ref=f2e230]: Thu
                    - generic [ref=f2e231]: Fri
                    - generic [ref=f2e232]: Sat
                    - generic [ref=f2e233]: Sun
                  - generic [ref=f2e234]:
                    - button "November 30, 2026" [ref=f2e235] [cursor=pointer]:
                      - generic [ref=f2e236]: "30"
                    - button "December 1, 2026" [ref=f2e237] [cursor=pointer]:
                      - generic [ref=f2e238]: "1"
                    - button "December 2, 2026" [ref=f2e239] [cursor=pointer]:
                      - generic [ref=f2e240]: "2"
                    - button "December 3, 2026" [ref=f2e241] [cursor=pointer]:
                      - generic [ref=f2e242]: "3"
                    - button "December 4, 2026" [ref=f2e243] [cursor=pointer]:
                      - generic [ref=f2e244]: "4"
                    - button "December 5, 2026" [ref=f2e245] [cursor=pointer]:
                      - generic [ref=f2e246]: "5"
                    - button "December 6, 2026" [ref=f2e247] [cursor=pointer]:
                      - generic [ref=f2e248]: "6"
                  - generic [ref=f2e249]:
                    - button "December 7, 2026" [ref=f2e250] [cursor=pointer]:
                      - generic [ref=f2e251]: "7"
                    - button "December 8, 2026" [ref=f2e252] [cursor=pointer]:
                      - generic [ref=f2e253]: "8"
                    - button "December 9, 2026" [ref=f2e254] [cursor=pointer]:
                      - generic [ref=f2e255]: "9"
                    - button "December 10, 2026" [ref=f2e256] [cursor=pointer]:
                      - generic [ref=f2e257]: "10"
                    - button "December 11, 2026" [ref=f2e258] [cursor=pointer]:
                      - generic [ref=f2e259]: "11"
                    - button "December 12, 2026" [ref=f2e260] [cursor=pointer]:
                      - generic [ref=f2e261]: "12"
                    - button "December 13, 2026" [ref=f2e262] [cursor=pointer]:
                      - generic [ref=f2e263]: "13"
                  - generic [ref=f2e264]:
                    - button "December 14, 2026" [ref=f2e265] [cursor=pointer]:
                      - generic [ref=f2e266]: "14"
                    - button "December 15, 2026" [ref=f2e267] [cursor=pointer]:
                      - generic [ref=f2e268]: "15"
                    - button "December 16, 2026" [ref=f2e269] [cursor=pointer]:
                      - generic [ref=f2e270]: "16"
                    - button "December 17, 2026" [ref=f2e271] [cursor=pointer]:
                      - generic [ref=f2e272]: "17"
                    - button "December 18, 2026" [ref=f2e273] [cursor=pointer]:
                      - generic [ref=f2e274]: "18"
                    - button "December 19, 2026" [ref=f2e275] [cursor=pointer]:
                      - generic [ref=f2e276]: "19"
                    - button "December 20, 2026" [ref=f2e277] [cursor=pointer]:
                      - generic [ref=f2e278]: "20"
                  - generic [ref=f2e279]:
                    - button "December 21, 2026" [ref=f2e280] [cursor=pointer]:
                      - generic [ref=f2e281]: "21"
                    - button "December 22, 2026" [ref=f2e282] [cursor=pointer]:
                      - generic [ref=f2e283]: "22"
                    - button "December 23, 2026" [ref=f2e284] [cursor=pointer]:
                      - generic [ref=f2e285]: "23"
                    - button "December 24, 2026" [ref=f2e286] [cursor=pointer]:
                      - generic [ref=f2e287]: "24"
                    - button "December 25, 2026" [ref=f2e288] [cursor=pointer]:
                      - generic [ref=f2e289]: "25"
                    - button "December 26, 2026" [ref=f2e290] [cursor=pointer]:
                      - generic [ref=f2e291]: "26"
                    - button "December 27, 2026" [ref=f2e292] [cursor=pointer]:
                      - generic [ref=f2e293]: "27"
                  - generic [ref=f2e294]:
                    - button "December 28, 2026" [ref=f2e295] [cursor=pointer]:
                      - generic [ref=f2e296]: "28"
                    - button "December 29, 2026" [ref=f2e297] [cursor=pointer]:
                      - generic [ref=f2e298]: "29"
                    - button "December 30, 2026" [ref=f2e299] [cursor=pointer]:
                      - generic [ref=f2e300]: "30"
                    - button "December 31, 2026" [ref=f2e301] [cursor=pointer]:
                      - generic [ref=f2e302]: "31"
                    - button "January 1, 2027" [ref=f2e303] [cursor=pointer]:
                      - generic [ref=f2e304]: "1"
                    - button "January 2, 2027" [ref=f2e305] [cursor=pointer]:
                      - generic [ref=f2e306]: "2"
                    - button "January 3, 2027" [ref=f2e307] [cursor=pointer]:
                      - generic [ref=f2e308]: "3"
                  - generic [ref=f2e309]:
                    - button "January 4, 2027" [ref=f2e310] [cursor=pointer]:
                      - generic [ref=f2e311]: "4"
                    - button "January 5, 2027" [ref=f2e312] [cursor=pointer]:
                      - generic [ref=f2e313]: "5"
                    - button "January 6, 2027" [ref=f2e314] [cursor=pointer]:
                      - generic [ref=f2e315]: "6"
                    - button "January 7, 2027" [ref=f2e316] [cursor=pointer]:
                      - generic [ref=f2e317]: "7"
                    - button "January 8, 2027" [ref=f2e318] [cursor=pointer]:
                      - generic [ref=f2e319]: "8"
                    - button "January 9, 2027" [ref=f2e320] [cursor=pointer]:
                      - generic [ref=f2e321]: "9"
                    - button "January 10, 2027" [ref=f2e322] [cursor=pointer]:
                      - generic [ref=f2e323]: "10"
                - paragraph [ref=f2e324]: No leave in this period. Choose a day to request leave.
                - paragraph [ref=f2e325]: "Solid border: approved · Dashed border: pending · Flag: holiday"
              - generic [ref=f2e328]:
                - generic [ref=f2e329]:
                  - paragraph [ref=f2e330]: On leave today
                  - paragraph [ref=f2e331]: "0"
                - generic [ref=f2e332]:
                  - paragraph [ref=f2e333]: Approvals waiting
                  - paragraph [ref=f2e334]: "0"
            - heading "No data found" [level=4] [ref=f2e339]
```

# Test source

```ts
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
  330 |     {
  331 |       role: "front_office_staff",
  332 |       navLabel: "Front Office",
  333 |       path: "/front-office",
  334 |     },
  335 |     { role: "security_guard", navLabel: "Security", path: "/security" },
  336 |     {
  337 |       role: "canteen_staff",
  338 |       navLabel: "Diet & Kitchen",
  339 |       path: "/diet-kitchen",
  340 |     },
  341 |     { role: "dietitian", navLabel: "Diet & Kitchen", path: "/diet-kitchen" },
  342 |     {
  343 |       role: "ambulance_driver",
  344 |       navLabel: "Ambulance",
  345 |       path: "/ambulance",
  346 |     },
  347 |     { role: "radiology_tech", navLabel: "Radiology", path: "/radiology" },
  348 |     { role: "cssd_technician", navLabel: "CSSD", path: "/cssd" },
  349 |     { role: "blood_bank_tech", navLabel: "Blood Bank", path: "/blood-bank" },
  350 |     {
  351 |       role: "mrd_officer",
  352 |       navLabel: "Medical Records",
  353 |       path: "/mrd",
  354 |     },
  355 |     { role: "audit_officer", navLabel: "Audit Trail", path: "/audit" },
  356 |     {
  357 |       role: "infection_control_officer",
  358 |       navLabel: "Infection Control",
  359 |       path: "/infection-control",
  360 |     },
  361 |     {
  362 |       role: "biomed_engineer",
  363 |       navLabel: "Biomedical Engineering",
  364 |       path: "/bme",
  365 |     },
  366 |     { role: "hr_officer", navLabel: "HR & Staffing", path: "/hr" },
  367 |     {
  368 |       role: "camp_coordinator",
  369 |       navLabel: "Camp Management",
  370 |       path: "/camp",
  371 |     },
  372 |     {
  373 |       role: "insurance_officer",
  374 |       navLabel: "Insurance & TPA",
  375 |       path: "/insurance",
  376 |     },
  377 |     { role: "ot_staff", navLabel: "Operation Theatre", path: "/ot" },
  378 |   ];
  379 | 
  380 |   for (const c of roleWorkspaceCases) {
  381 |     test(`${c.role} can reach ${c.navLabel} workspace and see actionable UI`, async ({ page }) => {
  382 |       const runtimeFailures = monitorRuntimeFailures(page, {
  383 |         ignoredApiFailures: [/^\/api\/patients\/[0-9a-f-]{36}$/],
  384 |       });
  385 |       await loginAndNavigate(page, c.role, "/dashboard");
  386 |       // An app's screens are in its own panel, entered by its launcher tile; a core
  387 |       // screen (no app) is in the panel on the dashboard.
  388 |       const app = appOfPath(c.path);
  389 |       if (app) await openLauncherApp(page, app);
  390 |       await openSidebar(page);
  391 | 
  392 |       const sidebar = page.locator('[data-testid="app-sidebar"]');
  393 |       const link = sidebar.getByText(c.navLabel, { exact: true }).first();
  394 |       await expect(link).toBeVisible({ timeout: 10_000 });
  395 |       await link.click();
  396 | 
  397 |       await expect(page).toHaveURL(new RegExp(`${escapeRegExp(c.path)}(?:[?#].*)?$`));
  398 |       const pageContent = page.locator(".page-content");
  399 |       await expect(pageContent).toBeVisible();
  400 |       await expect(pageContent).not.toBeEmpty({ timeout: 10_000 });
  401 | 
  402 |       const actionCount =
  403 |         (await page.locator("main").getByRole("button").count()) +
  404 |         (await page.locator("main").getByRole("tab").count());
  405 |       expect(actionCount, `${c.navLabel} workspace should expose buttons or tabs`).toBeGreaterThan(0);
> 406 |       expect(runtimeFailures, "workspace must not trigger console errors or API 4xx/5xx").toEqual([]);
      |                                                                                           ^ Error: workspace must not trigger console errors or API 4xx/5xx
  407 |     });
  408 |   }
  409 | });
  410 | 
```