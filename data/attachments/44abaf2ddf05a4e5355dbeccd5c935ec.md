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
            - paragraph [ref=f2e18]: Search...
            - generic [ref=f2e19]: ⌘K
        - button "Help" [ref=f2e20] [cursor=pointer]
        - button "Notes" [ref=f2e25] [cursor=pointer]
        - button "Notifications" [ref=f2e31] [cursor=pointer]
        - generic [ref=f2e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f2e47] [cursor=pointer]
        - separator [ref=f2e55]
        - generic [ref=f2e56] [cursor=pointer]:
          - generic [ref=f2e57]: E
          - generic [ref=f2e59]:
            - paragraph [ref=f2e60]: E2E HR Officer mxa9vwb4
            - paragraph [ref=f2e61]: hr officer
  - navigation [ref=f2e62]:
    - generic [ref=f2e65]:
      - generic [ref=f2e66]:
        - heading "Human Resources" [level=2] [ref=f2e73]
        - link "All apps" [ref=f2e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f2e82]
      - generic [ref=f2e83]:
        - link [active] [ref=f2e84] [cursor=pointer]:
          - /url: /hr
          - generic [aria-hidden] [ref=f2e87]: HR
          - generic [ref=f2e88]: HR & Staffing
          - button "Add to favourites" [ref=f2e90]
        - link [ref=f2e94] [cursor=pointer]:
          - /url: /hr/payroll
          - generic [ref=f2e99]: Payroll
          - button "Add to favourites" [ref=f2e101]
    - generic [ref=f2e105]:
      - separator
      - button "Collapse" [ref=f2e107] [cursor=pointer]:
        - paragraph [ref=f2e112]: Collapse
      - paragraph [ref=f2e114]: v3.35.7 · d3864a7 · Dec 5, 2026
  - main [ref=f2e115]:
    - navigation "Breadcrumb" [ref=f2e117]:
      - list [ref=f2e118]:
        - listitem [ref=f2e119]:
          - generic [ref=f2e120]: HR & Staffing
    - generic [ref=f2e122]:
      - generic [ref=f2e125]:
        - generic [aria-hidden] [ref=f2e126]: HR
        - generic [ref=f2e127]:
          - heading "HR & Staff Management" [level=1] [ref=f2e128]
          - paragraph [ref=f2e129]: Employee directory, attendance, leave, roster, training, and compliance
      - generic [ref=f2e130]:
        - tablist [ref=f2e131]:
          - tab "Calendar" [selected] [ref=f2e132] [cursor=pointer]
          - tab "Employees" [ref=f2e137] [cursor=pointer]
          - tab "Attendance" [ref=f2e145] [cursor=pointer]
          - tab "Duty Hours" [ref=f2e151] [cursor=pointer]
          - tab "Leave" [ref=f2e157] [cursor=pointer]
          - tab "Holidays" [ref=f2e162] [cursor=pointer]
          - tab "Duty Roster" [ref=f2e167] [cursor=pointer]
          - tab "Training" [ref=f2e172] [cursor=pointer]
          - tab "Geofence" [ref=f2e178] [cursor=pointer]
          - tab "Compliance" [ref=f2e184] [cursor=pointer]
        - tabpanel "Calendar" [ref=f2e190]:
          - generic [ref=f2e191]:
            - generic [ref=f2e192]:
              - generic [ref=f2e193]:
                - generic [ref=f2e194]: Department
                - textbox "Department" [ref=f2e199]:
                  - /placeholder: All departments
              - generic [ref=f2e200]:
                - generic [ref=f2e201]: Staff
                - textbox "Staff" [ref=f2e207]:
                  - /placeholder: Search staff by name or code
            - generic [ref=f2e209]:
              - generic [ref=f2e211]:
                - generic [ref=f2e212]:
                  - generic [ref=f2e213]:
                    - button "Today" [ref=f2e214] [cursor=pointer]
                    - button "Previous month" [ref=f2e217] [cursor=pointer]
                    - button "Next month" [ref=f2e221] [cursor=pointer]
                    - paragraph [ref=f2e225]: December 2026
                  - radiogroup "Calendar view" [ref=f2e226]:
                    - generic [ref=f2e228]:
                      - radio "Day"
                      - generic [ref=f2e229] [cursor=pointer]: Day
                    - generic [ref=f2e230]:
                      - radio "Week"
                      - generic [ref=f2e231] [cursor=pointer]: Week
                    - generic [ref=f2e232]:
                      - radio "Month" [checked]
                      - generic [ref=f2e233] [cursor=pointer]: Month
                - generic [ref=f2e238]:
                  - generic [ref=f2e239]:
                    - generic [ref=f2e240]: Mon
                    - generic [ref=f2e241]: Tue
                    - generic [ref=f2e242]: Wed
                    - generic [ref=f2e243]: Thu
                    - generic [ref=f2e244]: Fri
                    - generic [ref=f2e245]: Sat
                    - generic [ref=f2e246]: Sun
                  - generic [ref=f2e247]:
                    - button "November 30, 2026" [ref=f2e248] [cursor=pointer]:
                      - generic [ref=f2e249]: "30"
                    - button "December 1, 2026" [ref=f2e250] [cursor=pointer]:
                      - generic [ref=f2e251]: "1"
                    - button "December 2, 2026" [ref=f2e252] [cursor=pointer]:
                      - generic [ref=f2e253]: "2"
                    - button "December 3, 2026" [ref=f2e254] [cursor=pointer]:
                      - generic [ref=f2e255]: "3"
                    - button "December 4, 2026" [ref=f2e256] [cursor=pointer]:
                      - generic [ref=f2e257]: "4"
                    - button "December 5, 2026" [ref=f2e258] [cursor=pointer]:
                      - generic [ref=f2e259]: "5"
                    - button "December 6, 2026" [ref=f2e260] [cursor=pointer]:
                      - generic [ref=f2e261]: "6"
                  - generic [ref=f2e262]:
                    - button "December 7, 2026" [ref=f2e263] [cursor=pointer]:
                      - generic [ref=f2e264]: "7"
                    - button "December 8, 2026" [ref=f2e265] [cursor=pointer]:
                      - generic [ref=f2e266]: "8"
                    - button "December 9, 2026" [ref=f2e267] [cursor=pointer]:
                      - generic [ref=f2e268]: "9"
                    - button "December 10, 2026" [ref=f2e269] [cursor=pointer]:
                      - generic [ref=f2e270]: "10"
                    - button "December 11, 2026" [ref=f2e271] [cursor=pointer]:
                      - generic [ref=f2e272]: "11"
                    - button "December 12, 2026" [ref=f2e273] [cursor=pointer]:
                      - generic [ref=f2e274]: "12"
                    - button "December 13, 2026" [ref=f2e275] [cursor=pointer]:
                      - generic [ref=f2e276]: "13"
                  - generic [ref=f2e277]:
                    - button "December 14, 2026" [ref=f2e278] [cursor=pointer]:
                      - generic [ref=f2e279]: "14"
                    - button "December 15, 2026" [ref=f2e280] [cursor=pointer]:
                      - generic [ref=f2e281]: "15"
                    - button "December 16, 2026" [ref=f2e282] [cursor=pointer]:
                      - generic [ref=f2e283]: "16"
                    - button "December 17, 2026" [ref=f2e284] [cursor=pointer]:
                      - generic [ref=f2e285]: "17"
                    - button "December 18, 2026" [ref=f2e286] [cursor=pointer]:
                      - generic [ref=f2e287]: "18"
                    - button "December 19, 2026" [ref=f2e288] [cursor=pointer]:
                      - generic [ref=f2e289]: "19"
                    - button "December 20, 2026" [ref=f2e290] [cursor=pointer]:
                      - generic [ref=f2e291]: "20"
                  - generic [ref=f2e292]:
                    - button "December 21, 2026" [ref=f2e293] [cursor=pointer]:
                      - generic [ref=f2e294]: "21"
                    - button "December 22, 2026" [ref=f2e295] [cursor=pointer]:
                      - generic [ref=f2e296]: "22"
                    - button "December 23, 2026" [ref=f2e297] [cursor=pointer]:
                      - generic [ref=f2e298]: "23"
                    - button "December 24, 2026" [ref=f2e299] [cursor=pointer]:
                      - generic [ref=f2e300]: "24"
                    - button "December 25, 2026" [ref=f2e301] [cursor=pointer]:
                      - generic [ref=f2e302]: "25"
                    - button "December 26, 2026" [ref=f2e303] [cursor=pointer]:
                      - generic [ref=f2e304]: "26"
                    - button "December 27, 2026" [ref=f2e305] [cursor=pointer]:
                      - generic [ref=f2e306]: "27"
                  - generic [ref=f2e307]:
                    - button "December 28, 2026" [ref=f2e308] [cursor=pointer]:
                      - generic [ref=f2e309]: "28"
                    - button "December 29, 2026" [ref=f2e310] [cursor=pointer]:
                      - generic [ref=f2e311]: "29"
                    - button "December 30, 2026" [ref=f2e312] [cursor=pointer]:
                      - generic [ref=f2e313]: "30"
                    - button "December 31, 2026" [ref=f2e314] [cursor=pointer]:
                      - generic [ref=f2e315]: "31"
                    - button "January 1, 2027" [ref=f2e316] [cursor=pointer]:
                      - generic [ref=f2e317]: "1"
                    - button "January 2, 2027" [ref=f2e318] [cursor=pointer]:
                      - generic [ref=f2e319]: "2"
                    - button "January 3, 2027" [ref=f2e320] [cursor=pointer]:
                      - generic [ref=f2e321]: "3"
                  - generic [ref=f2e322]:
                    - button "January 4, 2027" [ref=f2e323] [cursor=pointer]:
                      - generic [ref=f2e324]: "4"
                    - button "January 5, 2027" [ref=f2e325] [cursor=pointer]:
                      - generic [ref=f2e326]: "5"
                    - button "January 6, 2027" [ref=f2e327] [cursor=pointer]:
                      - generic [ref=f2e328]: "6"
                    - button "January 7, 2027" [ref=f2e329] [cursor=pointer]:
                      - generic [ref=f2e330]: "7"
                    - button "January 8, 2027" [ref=f2e331] [cursor=pointer]:
                      - generic [ref=f2e332]: "8"
                    - button "January 9, 2027" [ref=f2e333] [cursor=pointer]:
                      - generic [ref=f2e334]: "9"
                    - button "January 10, 2027" [ref=f2e335] [cursor=pointer]:
                      - generic [ref=f2e336]: "10"
                - paragraph [ref=f2e337]: No leave in this period. Choose a day to request leave.
                - paragraph [ref=f2e338]: "Solid border: approved · Dashed border: pending · Flag: holiday"
              - generic [ref=f2e341]:
                - generic [ref=f2e342]:
                  - paragraph [ref=f2e343]: On leave today
                  - paragraph [ref=f2e344]: "0"
                - generic [ref=f2e345]:
                  - paragraph [ref=f2e346]: Approvals waiting
                  - paragraph [ref=f2e347]: "0"
            - heading "No data found" [level=4] [ref=f2e352]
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