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
            - paragraph [ref=f1e60]: E2E Quality Officer mx36ns28
            - paragraph [ref=f1e61]: quality officer
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Core" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - generic [ref=f1e83]:
        - link [ref=f1e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e87]: DB
          - generic [ref=f1e88]: Dashboard
          - button "Add to favourites" [ref=f1e90]
        - link [ref=f1e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f1e100]: Approvals
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e109]: HP
          - generic [ref=f1e110]: Health Pulse
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f1e119]: HI
          - generic [ref=f1e120]: Health intelligence
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f1e129]: OS
          - generic [ref=f1e130]: Order Sets
          - button "Add to favourites" [ref=f1e132]
        - link [ref=f1e136] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f1e139]: QA
          - generic [ref=f1e140]: Quality
          - button "Add to favourites" [ref=f1e142]
        - link [ref=f1e146] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f1e149]: Reg
          - generic [ref=f1e150]: Regulatory Compliance
          - button "Add to favourites" [ref=f1e152]
        - link [ref=f1e156] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f1e159]: DP
          - generic [ref=f1e160]: Privacy & CERT-In
          - button "Add to favourites" [ref=f1e162]
        - link [ref=f1e166] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f1e173]: ABDM dashboard
          - button "Add to favourites" [ref=f1e175]
      - generic [ref=f1e179]:
        - separator [ref=f1e180]
        - generic [ref=f1e181]:
          - button "Admin" [expanded] [ref=f1e182] [cursor=pointer]:
            - generic [aria-hidden] [ref=f1e185]: Usr
          - generic [ref=f1e191]:
            - link "Test cycles" [ref=f1e192] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "NABH Indicators" [ref=f1e201] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f1e204]: NB
            - button "Advanced" [ref=f1e206] [cursor=pointer]
    - generic [ref=f1e217]:
      - separator
      - button "Collapse" [ref=f1e219] [cursor=pointer]:
        - paragraph [ref=f1e224]: Collapse
      - paragraph [ref=f1e226]: v3.35.6 · 8f5c7a7 · Nov 30, 2026
  - main [ref=f1e227]:
    - navigation "Breadcrumb" [ref=f1e229]:
      - list [ref=f1e230]:
        - listitem [ref=f1e231]:
          - link "Administration" [ref=f1e232] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f1e233]: /
        - listitem [ref=f1e234]:
          - generic [ref=f1e235]: Test cycles
    - generic [ref=f1e237]:
      - generic [ref=f1e241]:
        - heading "Test cycles" [level=1] [ref=f1e242]
        - paragraph [ref=f1e243]: "Role testing rounds: testers record results from the Test cases panel while signed in as test_<role>."
      - generic [ref=f1e245]:
        - paragraph [ref=f1e246]:
          - text: "Open:"
          - strong [ref=f1e247]: Round 709t8
          - text: since 11/30/2026, 11:36:43 AM
        - button "Close cycle" [ref=f1e248] [cursor=pointer]
      - generic [ref=f1e251]:
        - table "Progress by role" [ref=f1e252]:
          - rowgroup [ref=f1e253]:
            - row [ref=f1e254]:
              - columnheader "Role" [ref=f1e255]
              - columnheader "Recorded" [ref=f1e256]
              - columnheader "Pass" [ref=f1e257]
              - columnheader "Fail" [ref=f1e258]
              - columnheader "Blocked" [ref=f1e259]
              - columnheader "Not run" [ref=f1e260]
          - rowgroup [ref=f1e261]:
            - row [ref=f1e262]:
              - cell "Doctor" [ref=f1e263]
              - cell "0 of 60" [ref=f1e264]
              - cell "0" [ref=f1e265]
              - cell "0" [ref=f1e266]
              - cell "0" [ref=f1e267]
              - cell "60" [ref=f1e268]
            - row [ref=f1e269]:
              - cell "Nurse" [ref=f1e270]
              - cell "0 of 49" [ref=f1e271]
              - cell "0" [ref=f1e272]
              - cell "0" [ref=f1e273]
              - cell "0" [ref=f1e274]
              - cell "49" [ref=f1e275]
            - row [ref=f1e276]:
              - cell "Receptionist" [ref=f1e277]
              - cell "0 of 33" [ref=f1e278]
              - cell "0" [ref=f1e279]
              - cell "0" [ref=f1e280]
              - cell "0" [ref=f1e281]
              - cell "33" [ref=f1e282]
            - row [ref=f1e283]:
              - cell "Lab Technician" [ref=f1e284]
              - cell "0 of 18" [ref=f1e285]
              - cell "0" [ref=f1e286]
              - cell "0" [ref=f1e287]
              - cell "0" [ref=f1e288]
              - cell "18" [ref=f1e289]
            - row [ref=f1e290]:
              - cell "Pharmacist" [ref=f1e291]
              - cell "0 of 29" [ref=f1e292]
              - cell "0" [ref=f1e293]
              - cell "0" [ref=f1e294]
              - cell "0" [ref=f1e295]
              - cell "29" [ref=f1e296]
            - row [ref=f1e297]:
              - cell "Billing Clerk" [ref=f1e298]
              - cell "0 of 25" [ref=f1e299]
              - cell "0" [ref=f1e300]
              - cell "0" [ref=f1e301]
              - cell "0" [ref=f1e302]
              - cell "25" [ref=f1e303]
            - row [ref=f1e304]:
              - cell "Housekeeping Staff" [ref=f1e305]
              - cell "0 of 12" [ref=f1e306]
              - cell "0" [ref=f1e307]
              - cell "0" [ref=f1e308]
              - cell "0" [ref=f1e309]
              - cell "12" [ref=f1e310]
            - row [ref=f1e311]:
              - cell "Facilities Manager" [ref=f1e312]
              - cell "0 of 21" [ref=f1e313]
              - cell "0" [ref=f1e314]
              - cell "0" [ref=f1e315]
              - cell "0" [ref=f1e316]
              - cell "21" [ref=f1e317]
            - row [ref=f1e318]:
              - cell "Audit Officer" [ref=f1e319]
              - cell "0 of 36" [ref=f1e320]
              - cell "0" [ref=f1e321]
              - cell "0" [ref=f1e322]
              - cell "0" [ref=f1e323]
              - cell "36" [ref=f1e324]
            - row [ref=f1e325]:
              - cell "Quality Officer" [ref=f1e326]
              - cell "0 of 26" [ref=f1e327]
              - cell "0" [ref=f1e328]
              - cell "0" [ref=f1e329]
              - cell "0" [ref=f1e330]
              - cell "26" [ref=f1e331]
            - row [ref=f1e332]:
              - cell "Occupational Health Officer" [ref=f1e333]
              - cell "0 of 11" [ref=f1e334]
              - cell "0" [ref=f1e335]
              - cell "0" [ref=f1e336]
              - cell "0" [ref=f1e337]
              - cell "11" [ref=f1e338]
            - row [ref=f1e339]:
              - cell "Utilization Reviewer" [ref=f1e340]
              - cell "0 of 11" [ref=f1e341]
              - cell "0" [ref=f1e342]
              - cell "0" [ref=f1e343]
              - cell "0" [ref=f1e344]
              - cell "11" [ref=f1e345]
            - row [ref=f1e346]:
              - cell "Case Manager" [ref=f1e347]
              - cell "0 of 11" [ref=f1e348]
              - cell "0" [ref=f1e349]
              - cell "0" [ref=f1e350]
              - cell "0" [ref=f1e351]
              - cell "11" [ref=f1e352]
            - row [ref=f1e353]:
              - cell "Scheduling Admin" [ref=f1e354]
              - cell "0 of 14" [ref=f1e355]
              - cell "0" [ref=f1e356]
              - cell "0" [ref=f1e357]
              - cell "0" [ref=f1e358]
              - cell "14" [ref=f1e359]
            - row [ref=f1e360]:
              - cell "MRD Officer" [ref=f1e361]
              - cell "0 of 20" [ref=f1e362]
              - cell "0" [ref=f1e363]
              - cell "0" [ref=f1e364]
              - cell "0" [ref=f1e365]
              - cell "20" [ref=f1e366]
            - row [ref=f1e367]:
              - cell "Canteen Staff" [ref=f1e368]
              - cell "0 of 11" [ref=f1e369]
              - cell "0" [ref=f1e370]
              - cell "0" [ref=f1e371]
              - cell "0" [ref=f1e372]
              - cell "11" [ref=f1e373]
            - row [ref=f1e374]:
              - cell "Dietitian" [ref=f1e375]
              - cell "0 of 11" [ref=f1e376]
              - cell "0" [ref=f1e377]
              - cell "0" [ref=f1e378]
              - cell "0" [ref=f1e379]
              - cell "11" [ref=f1e380]
            - row [ref=f1e381]:
              - cell "Security Guard" [ref=f1e382]
              - cell "0 of 12" [ref=f1e383]
              - cell "0" [ref=f1e384]
              - cell "0" [ref=f1e385]
              - cell "0" [ref=f1e386]
              - cell "12" [ref=f1e387]
            - row [ref=f1e388]:
              - cell "Biomedical Engineer" [ref=f1e389]
              - cell "0 of 16" [ref=f1e390]
              - cell "0" [ref=f1e391]
              - cell "0" [ref=f1e392]
              - cell "0" [ref=f1e393]
              - cell "16" [ref=f1e394]
            - row [ref=f1e395]:
              - cell "Ambulance Driver" [ref=f1e396]
              - cell "0 of 12" [ref=f1e397]
              - cell "0" [ref=f1e398]
              - cell "0" [ref=f1e399]
              - cell "0" [ref=f1e400]
              - cell "12" [ref=f1e401]
            - row [ref=f1e402]:
              - cell "Radiology Technician" [ref=f1e403]
              - cell "0 of 12" [ref=f1e404]
              - cell "0" [ref=f1e405]
              - cell "0" [ref=f1e406]
              - cell "0" [ref=f1e407]
              - cell "12" [ref=f1e408]
            - row [ref=f1e409]:
              - cell "CSSD Technician" [ref=f1e410]
              - cell "0 of 11" [ref=f1e411]
              - cell "0" [ref=f1e412]
              - cell "0" [ref=f1e413]
              - cell "0" [ref=f1e414]
              - cell "11" [ref=f1e415]
            - row [ref=f1e416]:
              - cell "Blood Bank Technician" [ref=f1e417]
              - cell "0 of 12" [ref=f1e418]
              - cell "0" [ref=f1e419]
              - cell "0" [ref=f1e420]
              - cell "0" [ref=f1e421]
              - cell "12" [ref=f1e422]
            - row [ref=f1e423]:
              - cell "Marketing Executive" [ref=f1e424]
              - cell "0 of 12" [ref=f1e425]
              - cell "0" [ref=f1e426]
              - cell "0" [ref=f1e427]
              - cell "0" [ref=f1e428]
              - cell "12" [ref=f1e429]
            - row [ref=f1e430]:
              - cell "Front Office Staff" [ref=f1e431]
              - cell "0 of 19" [ref=f1e432]
              - cell "0" [ref=f1e433]
              - cell "0" [ref=f1e434]
              - cell "0" [ref=f1e435]
              - cell "19" [ref=f1e436]
            - row [ref=f1e437]:
              - cell "Infection Control Officer" [ref=f1e438]
              - cell "0 of 13" [ref=f1e439]
              - cell "0" [ref=f1e440]
              - cell "0" [ref=f1e441]
              - cell "0" [ref=f1e442]
              - cell "13" [ref=f1e443]
            - row [ref=f1e444]:
              - cell "Procurement Officer" [ref=f1e445]
              - cell "0 of 12" [ref=f1e446]
              - cell "0" [ref=f1e447]
              - cell "0" [ref=f1e448]
              - cell "0" [ref=f1e449]
              - cell "12" [ref=f1e450]
            - row [ref=f1e451]:
              - cell "Store Keeper" [ref=f1e452]
              - cell "0 of 12" [ref=f1e453]
              - cell "0" [ref=f1e454]
              - cell "0" [ref=f1e455]
              - cell "0" [ref=f1e456]
              - cell "12" [ref=f1e457]
            - row [ref=f1e458]:
              - cell "HR Officer" [ref=f1e459]
              - cell "0 of 12" [ref=f1e460]
              - cell "0" [ref=f1e461]
              - cell "0" [ref=f1e462]
              - cell "0" [ref=f1e463]
              - cell "12" [ref=f1e464]
            - row [ref=f1e465]:
              - cell "Camp Coordinator" [ref=f1e466]
              - cell "0 of 12" [ref=f1e467]
              - cell "0" [ref=f1e468]
              - cell "0" [ref=f1e469]
              - cell "0" [ref=f1e470]
              - cell "12" [ref=f1e471]
            - row [ref=f1e472]:
              - cell "Medical Superintendent" [ref=f1e473]
              - cell "0 of 19" [ref=f1e474]
              - cell "0" [ref=f1e475]
              - cell "0" [ref=f1e476]
              - cell "0" [ref=f1e477]
              - cell "19" [ref=f1e478]
            - row [ref=f1e479]:
              - cell "IT Security Officer" [ref=f1e480]
              - cell "0 of 12" [ref=f1e481]
              - cell "0" [ref=f1e482]
              - cell "0" [ref=f1e483]
              - cell "0" [ref=f1e484]
              - cell "12" [ref=f1e485]
            - row [ref=f1e486]:
              - cell "Insurance Officer" [ref=f1e487]
              - cell "0 of 12" [ref=f1e488]
              - cell "0" [ref=f1e489]
              - cell "0" [ref=f1e490]
              - cell "0" [ref=f1e491]
              - cell "12" [ref=f1e492]
            - row [ref=f1e493]:
              - cell "Wall Display" [ref=f1e494]
              - cell "0 of 8" [ref=f1e495]
              - cell "0" [ref=f1e496]
              - cell "0" [ref=f1e497]
              - cell "0" [ref=f1e498]
              - cell "8" [ref=f1e499]
            - row [ref=f1e500]:
              - cell "OT Staff" [ref=f1e501]
              - cell "0 of 11" [ref=f1e502]
              - cell "0" [ref=f1e503]
              - cell "0" [ref=f1e504]
              - cell "0" [ref=f1e505]
              - cell "11" [ref=f1e506]
            - row [ref=f1e507]:
              - cell "Delivery runner" [ref=f1e508]
              - cell "0 of 11" [ref=f1e509]
              - cell "0" [ref=f1e510]
              - cell "0" [ref=f1e511]
              - cell "0" [ref=f1e512]
              - cell "11" [ref=f1e513]
            - row [ref=f1e514]:
              - cell "Staff (awaiting role)" [ref=f1e515]
              - cell "0 of 9" [ref=f1e516]
              - cell "0" [ref=f1e517]
              - cell "0" [ref=f1e518]
              - cell "0" [ref=f1e519]
              - cell "9" [ref=f1e520]
        - paragraph [ref=f1e521]: Failures and blocks (0)
        - paragraph [ref=f1e522]: None recorded.
        - button "Download results (CSV)" [disabled] [ref=f1e523]
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e530]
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