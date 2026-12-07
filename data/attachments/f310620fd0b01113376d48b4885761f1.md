# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/camp-counters.spec.ts >> camp counters >> a camp offers a way to add the rooms its board will show
- Location: e2e/crud/camp-counters.spec.ts:16:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: /view details/i }).first()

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
            - paragraph [ref=e60]: E2E Super Admin mxd6ff1k
            - paragraph [ref=e61]: super admin
  - navigation [ref=e62]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - heading "Core" [level=2] [ref=e73]
        - link "All apps" [ref=e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=e82]
      - generic [ref=e83]:
        - link [ref=e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=e87]: DB
          - generic [ref=e88]: Dashboard
          - button "Add to favourites" [ref=e90]
        - link [ref=e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=e100]: Approvals
          - button "Add to favourites" [ref=e102]
        - link [ref=e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=e109]: HP
          - generic [ref=e110]: Health Pulse
          - button "Add to favourites" [ref=e112]
        - link [ref=e116] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=e119]: HI
          - generic [ref=e120]: Health intelligence
          - button "Add to favourites" [ref=e122]
        - link [ref=e126] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=e129]: OS
          - generic [ref=e130]: Order Sets
          - button "Add to favourites" [ref=e132]
        - link [ref=e136] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=e144]: Home healthcare
          - button "Add to favourites" [ref=e146]
        - link [ref=e150] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=e156]: Home visits
          - button "Add to favourites" [ref=e158]
        - link [ref=e162] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=e165]: CV
          - generic [ref=e166]: Care View
          - button "Add to favourites" [ref=e168]
        - link [ref=e172] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=e175]: Com
          - generic [ref=e176]: Communications
          - button "Add to favourites" [ref=e178]
        - link [ref=e182] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=e185]: Cmp
          - generic [ref=e186]: Camp Management
          - button "Add to favourites" [ref=e188]
        - link [ref=e192] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=e195]: HK
          - generic [ref=e196]: Housekeeping
          - button "Add to favourites" [ref=e198]
        - link [ref=e202] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=e205]: Fac
          - generic [ref=e206]: Facilities Management
          - button "Add to favourites" [ref=e208]
        - link [ref=e212] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=e215]: Sec
          - generic [ref=e216]: Security
          - button "Add to favourites" [ref=e218]
        - link [ref=e222] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=e228]: Security intelligence
          - button "Add to favourites" [ref=e230]
        - link [ref=e234] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=e240]: MedBrains access
          - button "Add to favourites" [ref=e242]
        - link [ref=e246] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=e249]: MRD
          - generic [ref=e250]: Medical Records
          - button "Add to favourites" [ref=e252]
        - link [ref=e256] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=e259]: KB
          - generic [ref=e260]: Clinical Knowledge
          - button "Add to favourites" [ref=e262]
        - link [ref=e266] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=e272]: UHI requests
          - button "Add to favourites" [ref=e274]
        - link [ref=e278] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=e285]: Marketing
          - button "Add to favourites" [ref=e287]
        - link [ref=e291] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=e294]: QA
          - generic [ref=e295]: Quality
          - button "Add to favourites" [ref=e297]
        - link [ref=e301] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=e304]: IC
          - generic [ref=e305]: Infection Control
          - button "Add to favourites" [ref=e307]
        - link [ref=e311] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=e314]: Reg
          - generic [ref=e315]: Regulatory Compliance
          - button "Add to favourites" [ref=e317]
        - link [ref=e321] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=e324]: DP
          - generic [ref=e325]: Privacy & CERT-In
          - button "Add to favourites" [ref=e327]
        - link [ref=e331] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=e338]: ABDM dashboard
          - button "Add to favourites" [ref=e340]
        - link [ref=e344] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=e347]: Aud
          - generic [ref=e348]: Audit Trail
          - button "Add to favourites" [ref=e350]
        - link [ref=e354] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=e367]: SNOMED CT
          - button "Add to favourites" [ref=e369]
        - link [ref=e373] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=e376]: OH
          - generic [ref=e377]: Occupational Health
          - button "Add to favourites" [ref=e379]
      - generic [ref=e383]:
        - separator [ref=e384]
        - button "Admin" [ref=e386] [cursor=pointer]:
          - generic [aria-hidden] [ref=e389]: Usr
    - generic [ref=e394]:
      - separator
      - button "Collapse" [ref=e396] [cursor=pointer]:
        - paragraph [ref=e401]: Collapse
      - paragraph [ref=e403]: v3.35.8 · a2e5c8d · Dec 7, 2026
  - main [ref=e404]:
    - navigation "Breadcrumb" [ref=e406]:
      - list [ref=e407]:
        - listitem [ref=e408]:
          - generic [ref=e409]: Camp Management
    - generic [ref=e411]:
      - generic [ref=e414]:
        - generic [aria-hidden] [ref=e415]: Cmp
        - generic [ref=e416]:
          - heading "Camp Management" [level=1] [ref=e417]
          - paragraph [ref=e418]: Plan, approve, activate, and close outreach camps. Open an active camp to work inside it.
      - generic [ref=e419]:
        - tablist [ref=e420]:
          - tab "Camps" [selected] [ref=e421] [cursor=pointer]
          - tab "Analytics" [ref=e427] [cursor=pointer]
        - tabpanel "Camps" [ref=e434]:
          - generic [ref=e435]:
            - combobox "Filter by status" [ref=e438] [cursor=pointer]
            - button "Plan Camp" [ref=e439] [cursor=pointer]
          - heading "No data found" [level=4] [ref=e448]
  - button "Open MedBrains assistant (drag to reposition)" [ref=e449]
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | 
  4  | /**
  5  |  * The camp board is built entirely from counters.
  6  |  *
  7  |  * `camp_board` selects FROM camp_department_counters JOIN departments, so a
  8  |  * camp with no counters yields an empty board however complete the TV screen
  9  |  * reading it is. That was the state for the life of the feature: a finished
  10 |  * board and no way for anyone to give it a row.
  11 |  *
  12 |  * These drive the maker through the screen, because a passing query is not
  13 |  * evidence the feature exists.
  14 |  */
  15 | test.describe("camp counters", () => {
  16 |   test("a camp offers a way to add the rooms its board will show", async ({ page }) => {
  17 |     await navigateTo(page, "/camp");
  18 |     // Rows open via a "View Details" button, not a link — the camps table
  19 |     // navigates with onClick rather than an anchor.
> 20 |     await page.getByRole("button", { name: /view details/i }).first().click();
     |                                                                       ^ Error: locator.click: Test timeout of 30000ms exceeded.
  21 | 
  22 |     await expect(
  23 |       page.getByRole("button", { name: /add counter/i }),
  24 |       "a board built from counters needs somewhere to create one",
  25 |     ).toBeVisible();
  26 |   });
  27 | 
  28 |   test("a counter added on the screen reaches the board API", async ({ page, request }) => {
  29 |     await navigateTo(page, "/camp");
  30 |     await page.getByRole("button", { name: /view details/i }).first().click();
  31 |     await page.waitForURL(/\/camp\//);
  32 |     const campId = page.url().split("/camp/")[1]?.split(/[/?#]/)[0] ?? "";
  33 |     expect(campId, "could not read a camp id from the url").toMatch(/[0-9a-f-]{36}/);
  34 | 
  35 |     const name = `Consultation room ${Date.now() % 100000}`;
  36 |     await page.getByLabel("Counter", { exact: true }).fill(name);
  37 |     // Role, not label: a Mantine Select renders the visible combobox AND a
  38 |     // hidden input, both carrying the label, so getByLabel matches two nodes.
  39 |     //
  40 |     // Keyboard rather than clicking the option: the dropdown is portalled and
  41 |     // animating, so a click races it. This is also the path a keyboard user
  42 |     // takes, which is the one that has to work.
  43 |     const department = page.getByRole("combobox", { name: /serves department/i });
  44 |     await department.click();
  45 |     await department.press("ArrowDown");
  46 |     await department.press("Enter");
  47 |     await expect(department, "a department must be selected").not.toHaveValue("");
  48 |     await page.getByLabel("Where").fill("School block A");
  49 |     await page.getByRole("button", { name: /add counter/i }).click();
  50 | 
  51 |     // On the screen first...
  52 |     await expect(page.getByText(name)).toBeVisible();
  53 | 
  54 |     // ...then the thing the TV actually reads. A row in the table that never
  55 |     // reaches the board is the exact failure this work exists to fix.
  56 |     const board = await request.get(`/api/tokens/camp-board?camp_id=${campId}`);
  57 |     expect(board.ok(), "the camp board must answer").toBe(true);
  58 |     const rows = (await board.json()) as Array<{ counter_name: string | null }>;
  59 |     expect(
  60 |       rows.some((row) => row.counter_name?.includes(name)),
  61 |       "a counter created on the screen must appear on the board",
  62 |     ).toBe(true);
  63 |   });
  64 | 
  65 |   test("an unmapped counter is called out rather than hidden", async ({ page }) => {
  66 |     // A counter with no department cannot reach the board. Hiding it would
  67 |     // leave someone building the same room a second time.
  68 |     await navigateTo(page, "/camp");
  69 |     await page.getByRole("button", { name: /view details/i }).first().click();
  70 |     await expect(page.getByText(/the camp board shows one card per counter/i)).toBeVisible();
  71 |   });
  72 | });
  73 | 
```