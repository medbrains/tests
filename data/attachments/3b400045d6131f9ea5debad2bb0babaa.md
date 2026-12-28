# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/qa-test-cycle.spec.ts >> a tester records a failure from the panel and the cycle owner sees it
- Location: e2e/journeys/qa-test-cycle.spec.ts:10:1

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('button', { name: 'Test cases' })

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
        - button "Notifications" [ref=f1e32] [cursor=pointer]
        - generic [ref=f1e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f1e48] [cursor=pointer]
        - separator [ref=f1e56]
        - generic [ref=f1e57] [cursor=pointer]:
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Quality Officer my735p9y
            - paragraph [ref=f1e62]: quality officer
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Core" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e88]: DB
          - generic [ref=f1e89]: Dashboard
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f1e101]: Approvals
          - button "Add to favourites" [ref=f1e103]
        - link [ref=f1e107] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e110]: HP
          - generic [ref=f1e111]: Health Pulse
          - button "Add to favourites" [ref=f1e113]
        - link [ref=f1e117] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f1e120]: HI
          - generic [ref=f1e121]: Health intelligence
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f1e130]: OS
          - generic [ref=f1e131]: Order Sets
          - button "Add to favourites" [ref=f1e133]
        - link [ref=f1e137] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f1e140]: QA
          - generic [ref=f1e141]: Quality
          - button "Add to favourites" [ref=f1e143]
        - link [ref=f1e147] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e150]: Reg
          - generic [ref=f1e151]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f1e160]: DP
          - generic [ref=f1e161]: Privacy & CERT-In
          - button "Add to favourites" [ref=f1e163]
        - link [ref=f1e167] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f1e174]: ABDM dashboard
          - button "Add to favourites" [ref=f1e176]
      - generic [ref=f1e180]:
        - separator [ref=f1e181]
        - generic [ref=f1e182]:
          - button "Admin" [expanded] [ref=f1e183] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e186]: Usr
          - generic [ref=f1e192]:
            - link "Test cycles" [ref=f1e193] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "NABH Indicators" [ref=f1e202] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f1e205]: NB
            - button "Advanced" [ref=f1e207] [cursor=pointer]
    - generic [ref=f1e218]:
      - separator
      - button "Collapse" [ref=f1e220] [cursor=pointer]:
        - paragraph [ref=f1e225]: Collapse
      - paragraph [ref=f1e227]: v3.36.1 · 293cee2 · Dec 28, 2026
  - main [ref=f1e228]:
    - navigation "Breadcrumb" [ref=f1e230]:
      - list [ref=f1e231]:
        - listitem [ref=f1e232]:
          - link "Administration" [ref=f1e233] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f1e234]: /
        - listitem [ref=f1e235]:
          - generic [ref=f1e236]: Test cycles
    - generic [ref=f1e238]:
      - generic [ref=f1e242]:
        - heading "Test cycles" [level=1] [ref=f1e243]
        - paragraph [ref=f1e244]: "Role testing rounds: testers record results from the Test cases panel while signed in as test_<role>."
      - generic [ref=f1e246]:
        - paragraph [ref=f1e247]:
          - text: "Open:"
          - strong [ref=f1e248]: Round 3nob4
          - text: since 12/28/2026, 9:53:56 AM
        - button "Close cycle" [ref=f1e249] [cursor=pointer]
      - generic [ref=f1e252]:
        - generic [ref=f1e253]: Show cycle
        - combobox "Show cycle" [ref=f1e255] [cursor=pointer]: Round 3nob4 (open)
      - generic [ref=f1e256]:
        - table "Progress by role" [ref=f1e257]:
          - rowgroup [ref=f1e258]:
            - row [ref=f1e259]:
              - columnheader "Role" [ref=f1e260]
              - columnheader "Recorded" [ref=f1e261]
              - columnheader "Pass" [ref=f1e262]
              - columnheader "Fail" [ref=f1e263]
              - columnheader "Blocked" [ref=f1e264]
              - columnheader "Not run" [ref=f1e265]
          - rowgroup [ref=f1e266]:
            - row [ref=f1e267]:
              - cell "Doctor" [ref=f1e268]
              - cell "0 of 60" [ref=f1e269]
              - cell "0" [ref=f1e270]
              - cell "0" [ref=f1e271]
              - cell "0" [ref=f1e272]
              - cell "60" [ref=f1e273]
            - row [ref=f1e274]:
              - cell "Nurse" [ref=f1e275]
              - cell "0 of 49" [ref=f1e276]
              - cell "0" [ref=f1e277]
              - cell "0" [ref=f1e278]
              - cell "0" [ref=f1e279]
              - cell "49" [ref=f1e280]
            - row [ref=f1e281]:
              - cell "Receptionist" [ref=f1e282]
              - cell "0 of 33" [ref=f1e283]
              - cell "0" [ref=f1e284]
              - cell "0" [ref=f1e285]
              - cell "0" [ref=f1e286]
              - cell "33" [ref=f1e287]
            - row [ref=f1e288]:
              - cell "Lab Technician" [ref=f1e289]
              - cell "0 of 18" [ref=f1e290]
              - cell "0" [ref=f1e291]
              - cell "0" [ref=f1e292]
              - cell "0" [ref=f1e293]
              - cell "18" [ref=f1e294]
            - row [ref=f1e295]:
              - cell "Pharmacist" [ref=f1e296]
              - cell "0 of 29" [ref=f1e297]
              - cell "0" [ref=f1e298]
              - cell "0" [ref=f1e299]
              - cell "0" [ref=f1e300]
              - cell "29" [ref=f1e301]
            - row [ref=f1e302]:
              - cell "Billing Clerk" [ref=f1e303]
              - cell "0 of 25" [ref=f1e304]
              - cell "0" [ref=f1e305]
              - cell "0" [ref=f1e306]
              - cell "0" [ref=f1e307]
              - cell "25" [ref=f1e308]
            - row [ref=f1e309]:
              - cell "Housekeeping Staff" [ref=f1e310]
              - cell "0 of 12" [ref=f1e311]
              - cell "0" [ref=f1e312]
              - cell "0" [ref=f1e313]
              - cell "0" [ref=f1e314]
              - cell "12" [ref=f1e315]
            - row [ref=f1e316]:
              - cell "Facilities Manager" [ref=f1e317]
              - cell "0 of 21" [ref=f1e318]
              - cell "0" [ref=f1e319]
              - cell "0" [ref=f1e320]
              - cell "0" [ref=f1e321]
              - cell "21" [ref=f1e322]
            - row [ref=f1e323]:
              - cell "Audit Officer" [ref=f1e324]
              - cell "0 of 36" [ref=f1e325]
              - cell "0" [ref=f1e326]
              - cell "0" [ref=f1e327]
              - cell "0" [ref=f1e328]
              - cell "36" [ref=f1e329]
            - row [ref=f1e330]:
              - cell "Quality Officer" [ref=f1e331]
              - cell "0 of 26" [ref=f1e332]
              - cell "0" [ref=f1e333]
              - cell "0" [ref=f1e334]
              - cell "0" [ref=f1e335]
              - cell "26" [ref=f1e336]
            - row [ref=f1e337]:
              - cell "Occupational Health Officer" [ref=f1e338]
              - cell "0 of 11" [ref=f1e339]
              - cell "0" [ref=f1e340]
              - cell "0" [ref=f1e341]
              - cell "0" [ref=f1e342]
              - cell "11" [ref=f1e343]
            - row [ref=f1e344]:
              - cell "Utilization Reviewer" [ref=f1e345]
              - cell "0 of 11" [ref=f1e346]
              - cell "0" [ref=f1e347]
              - cell "0" [ref=f1e348]
              - cell "0" [ref=f1e349]
              - cell "11" [ref=f1e350]
            - row [ref=f1e351]:
              - cell "Case Manager" [ref=f1e352]
              - cell "0 of 11" [ref=f1e353]
              - cell "0" [ref=f1e354]
              - cell "0" [ref=f1e355]
              - cell "0" [ref=f1e356]
              - cell "11" [ref=f1e357]
            - row [ref=f1e358]:
              - cell "Scheduling Admin" [ref=f1e359]
              - cell "0 of 14" [ref=f1e360]
              - cell "0" [ref=f1e361]
              - cell "0" [ref=f1e362]
              - cell "0" [ref=f1e363]
              - cell "14" [ref=f1e364]
            - row [ref=f1e365]:
              - cell "MRD Officer" [ref=f1e366]
              - cell "0 of 20" [ref=f1e367]
              - cell "0" [ref=f1e368]
              - cell "0" [ref=f1e369]
              - cell "0" [ref=f1e370]
              - cell "20" [ref=f1e371]
            - row [ref=f1e372]:
              - cell "Canteen Staff" [ref=f1e373]
              - cell "0 of 11" [ref=f1e374]
              - cell "0" [ref=f1e375]
              - cell "0" [ref=f1e376]
              - cell "0" [ref=f1e377]
              - cell "11" [ref=f1e378]
            - row [ref=f1e379]:
              - cell "Dietitian" [ref=f1e380]
              - cell "0 of 11" [ref=f1e381]
              - cell "0" [ref=f1e382]
              - cell "0" [ref=f1e383]
              - cell "0" [ref=f1e384]
              - cell "11" [ref=f1e385]
            - row [ref=f1e386]:
              - cell "Security Guard" [ref=f1e387]
              - cell "0 of 12" [ref=f1e388]
              - cell "0" [ref=f1e389]
              - cell "0" [ref=f1e390]
              - cell "0" [ref=f1e391]
              - cell "12" [ref=f1e392]
            - row [ref=f1e393]:
              - cell "Biomedical Engineer" [ref=f1e394]
              - cell "0 of 16" [ref=f1e395]
              - cell "0" [ref=f1e396]
              - cell "0" [ref=f1e397]
              - cell "0" [ref=f1e398]
              - cell "16" [ref=f1e399]
            - row [ref=f1e400]:
              - cell "Ambulance Driver" [ref=f1e401]
              - cell "0 of 12" [ref=f1e402]
              - cell "0" [ref=f1e403]
              - cell "0" [ref=f1e404]
              - cell "0" [ref=f1e405]
              - cell "12" [ref=f1e406]
            - row [ref=f1e407]:
              - cell "Radiology Technician" [ref=f1e408]
              - cell "0 of 12" [ref=f1e409]
              - cell "0" [ref=f1e410]
              - cell "0" [ref=f1e411]
              - cell "0" [ref=f1e412]
              - cell "12" [ref=f1e413]
            - row [ref=f1e414]:
              - cell "CSSD Technician" [ref=f1e415]
              - cell "0 of 11" [ref=f1e416]
              - cell "0" [ref=f1e417]
              - cell "0" [ref=f1e418]
              - cell "0" [ref=f1e419]
              - cell "11" [ref=f1e420]
            - row [ref=f1e421]:
              - cell "Blood Bank Technician" [ref=f1e422]
              - cell "0 of 12" [ref=f1e423]
              - cell "0" [ref=f1e424]
              - cell "0" [ref=f1e425]
              - cell "0" [ref=f1e426]
              - cell "12" [ref=f1e427]
            - row [ref=f1e428]:
              - cell "Marketing Executive" [ref=f1e429]
              - cell "0 of 12" [ref=f1e430]
              - cell "0" [ref=f1e431]
              - cell "0" [ref=f1e432]
              - cell "0" [ref=f1e433]
              - cell "12" [ref=f1e434]
            - row [ref=f1e435]:
              - cell "Front Office Staff" [ref=f1e436]
              - cell "0 of 19" [ref=f1e437]
              - cell "0" [ref=f1e438]
              - cell "0" [ref=f1e439]
              - cell "0" [ref=f1e440]
              - cell "19" [ref=f1e441]
            - row [ref=f1e442]:
              - cell "Infection Control Officer" [ref=f1e443]
              - cell "0 of 13" [ref=f1e444]
              - cell "0" [ref=f1e445]
              - cell "0" [ref=f1e446]
              - cell "0" [ref=f1e447]
              - cell "13" [ref=f1e448]
            - row [ref=f1e449]:
              - cell "Procurement Officer" [ref=f1e450]
              - cell "0 of 12" [ref=f1e451]
              - cell "0" [ref=f1e452]
              - cell "0" [ref=f1e453]
              - cell "0" [ref=f1e454]
              - cell "12" [ref=f1e455]
            - row [ref=f1e456]:
              - cell "Store Keeper" [ref=f1e457]
              - cell "0 of 12" [ref=f1e458]
              - cell "0" [ref=f1e459]
              - cell "0" [ref=f1e460]
              - cell "0" [ref=f1e461]
              - cell "12" [ref=f1e462]
            - row [ref=f1e463]:
              - cell "HR Officer" [ref=f1e464]
              - cell "0 of 12" [ref=f1e465]
              - cell "0" [ref=f1e466]
              - cell "0" [ref=f1e467]
              - cell "0" [ref=f1e468]
              - cell "12" [ref=f1e469]
            - row [ref=f1e470]:
              - cell "Camp Coordinator" [ref=f1e471]
              - cell "0 of 12" [ref=f1e472]
              - cell "0" [ref=f1e473]
              - cell "0" [ref=f1e474]
              - cell "0" [ref=f1e475]
              - cell "12" [ref=f1e476]
            - row [ref=f1e477]:
              - cell "Medical Superintendent" [ref=f1e478]
              - cell "0 of 19" [ref=f1e479]
              - cell "0" [ref=f1e480]
              - cell "0" [ref=f1e481]
              - cell "0" [ref=f1e482]
              - cell "19" [ref=f1e483]
            - row [ref=f1e484]:
              - cell "IT Security Officer" [ref=f1e485]
              - cell "0 of 13" [ref=f1e486]
              - cell "0" [ref=f1e487]
              - cell "0" [ref=f1e488]
              - cell "0" [ref=f1e489]
              - cell "13" [ref=f1e490]
            - row [ref=f1e491]:
              - cell "Insurance Officer" [ref=f1e492]
              - cell "0 of 12" [ref=f1e493]
              - cell "0" [ref=f1e494]
              - cell "0" [ref=f1e495]
              - cell "0" [ref=f1e496]
              - cell "12" [ref=f1e497]
            - row [ref=f1e498]:
              - cell "Wall Display" [ref=f1e499]
              - cell "0 of 8" [ref=f1e500]
              - cell "0" [ref=f1e501]
              - cell "0" [ref=f1e502]
              - cell "0" [ref=f1e503]
              - cell "8" [ref=f1e504]
            - row [ref=f1e505]:
              - cell "OT Staff" [ref=f1e506]
              - cell "0 of 11" [ref=f1e507]
              - cell "0" [ref=f1e508]
              - cell "0" [ref=f1e509]
              - cell "0" [ref=f1e510]
              - cell "11" [ref=f1e511]
            - row [ref=f1e512]:
              - cell "Delivery runner" [ref=f1e513]
              - cell "0 of 11" [ref=f1e514]
              - cell "0" [ref=f1e515]
              - cell "0" [ref=f1e516]
              - cell "0" [ref=f1e517]
              - cell "11" [ref=f1e518]
            - row [ref=f1e519]:
              - cell "Ward Secretary" [ref=f1e520]
              - cell "0 of 16" [ref=f1e521]
              - cell "0" [ref=f1e522]
              - cell "0" [ref=f1e523]
              - cell "0" [ref=f1e524]
              - cell "16" [ref=f1e525]
            - row [ref=f1e526]:
              - cell "Admission Team" [ref=f1e527]
              - cell "0 of 18" [ref=f1e528]
              - cell "0" [ref=f1e529]
              - cell "0" [ref=f1e530]
              - cell "0" [ref=f1e531]
              - cell "18" [ref=f1e532]
            - row [ref=f1e533]:
              - cell "Staff (awaiting role)" [ref=f1e534]
              - cell "0 of 10" [ref=f1e535]
              - cell "0" [ref=f1e536]
              - cell "0" [ref=f1e537]
              - cell "0" [ref=f1e538]
              - cell "10" [ref=f1e539]
        - paragraph [ref=f1e540]: Failures and blocks (0)
        - paragraph [ref=f1e541]: None recorded.
        - button "Download results (CSV)" [disabled] [ref=f1e542]
```

# Test source

```ts
  1  | /**
  2  |  * In-app role testing (#4804): the quality officer opens a test cycle; a
  3  |  * nurse test account opens the Test cases panel on the OPD screen, records a
  4  |  * failure (which needs a note); the quality officer sees it on the Test
  5  |  * cycles screen with the note, then closes the cycle.
  6  |  */
  7  | import { api } from "../helpers/api";
  8  | import { expect, test } from "./support/world";
  9  | 
  10 | test("a tester records a failure from the panel and the cycle owner sees it", async ({ hospital }) => {
  11 |   test.setTimeout(180_000);
  12 |   const admin = hospital.admin;
  13 |   const tag = Date.now().toString(36).slice(-5);
  14 |   // Starting state: no other cycle open.
  15 |   const open = await api<{ id: string } | null>(admin, "GET", "/api/qa/cycle");
  16 |   if (open) await api(admin, "PUT", `/api/qa/cycles/${open.id}/close`);
  17 | 
  18 |   const owner = await hospital.as("quality_officer");
  19 |   await owner.goto("/admin/test-cycles");
  20 |   const form = owner.getByRole("form", { name: "Open a test cycle" });
  21 |   await form.getByRole("textbox", { name: "New cycle" }).fill(`Round ${tag}`);
  22 |   await form.getByRole("button", { name: "Open cycle" }).click();
  23 |   await expect(owner.getByText(`Open: Round ${tag}`)).toBeVisible();
  24 | 
  25 |   // A test account: a nurse with the per-user grant the accounts script gives.
  26 |   const nurse = await hospital.newStaff("nurse", `Tester ${tag}`, ["qa.test_cases.record"]);
  27 |   const page = nurse.page;
  28 |   await page.goto("/opd");
> 29 |   await page.getByRole("button", { name: "Test cases" }).click();
     |                                                          ^ Error: locator.click: Target page, context or browser has been closed
  30 |   const drawer = page.getByRole("dialog", { name: "Test cases — Nurse" });
  31 |   await expect(drawer.getByText(`Cycle: Round ${tag}`)).toBeVisible();
  32 |   await drawer.getByRole("textbox", { name: "Your name" }).fill(`Asha ${tag}`);
  33 | 
  34 |   const card = drawer.getByLabel("Test case: Open OPD Queue");
  35 |   await card.getByText("Fail", { exact: true }).click();
  36 |   await expect(card.getByRole("button", { name: "Save result" })).toBeDisabled();
  37 |   await card.getByRole("textbox", { name: "What happened" }).fill(`Queue error ${tag}`);
  38 |   await card.getByRole("button", { name: "Save result" }).click();
  39 |   await expect(page.getByText("Result saved")).toBeVisible();
  40 |   await drawer.getByText("Failed", { exact: true }).click();
  41 |   await expect(drawer.getByLabel("Test case: Open OPD Queue")).toBeVisible();
  42 | 
  43 |   await owner.reload();
  44 |   const failures = owner.getByRole("table", { name: "Failures and blocks" });
  45 |   const row = failures.getByRole("row").filter({ hasText: `Queue error ${tag}` });
  46 |   await expect(row).toContainText("Open OPD Queue");
  47 |   await expect(row).toContainText(`Asha ${tag}`);
  48 |   await expect(owner.getByRole("table", { name: "Progress by role" }).getByRole("row").filter({ hasText: /^Nurse/ })).toContainText("1 of");
  49 | 
  50 |   await owner.getByRole("button", { name: "Close cycle" }).click();
  51 |   await expect(owner.getByText("Closed. Its results are kept.")).toBeVisible();
  52 | });
  53 | 
```