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
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin mxp7vp89
            - paragraph [ref=e62]: super admin
  - navigation [ref=e63]:
    - generic [ref=e66]:
      - generic [ref=e67]:
        - heading "Core" [level=2] [ref=e74]
        - link "All apps" [ref=e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=e83]
      - generic [ref=e84]:
        - link [ref=e85] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=e88]: DB
          - generic [ref=e89]: Dashboard
          - button "Add to favourites" [ref=e91]
        - link [ref=e95] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=e101]: Approvals
          - button "Add to favourites" [ref=e103]
        - link [ref=e107] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=e110]: HP
          - generic [ref=e111]: Health Pulse
          - button "Add to favourites" [ref=e113]
        - link [ref=e117] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=e120]: HI
          - generic [ref=e121]: Health intelligence
          - button "Add to favourites" [ref=e123]
        - link [ref=e127] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=e130]: OS
          - generic [ref=e131]: Order Sets
          - button "Add to favourites" [ref=e133]
        - link [ref=e137] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=e145]: Home healthcare
          - button "Add to favourites" [ref=e147]
        - link [ref=e151] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=e157]: Home visits
          - button "Add to favourites" [ref=e159]
        - link [ref=e163] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=e166]: CV
          - generic [ref=e167]: Care View
          - button "Add to favourites" [ref=e169]
        - link [ref=e173] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=e176]: Com
          - generic [ref=e177]: Communications
          - button "Add to favourites" [ref=e179]
        - link [ref=e183] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=e186]: Cmp
          - generic [ref=e187]: Camp Management
          - button "Add to favourites" [ref=e189]
        - link [ref=e193] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=e196]: HK
          - generic [ref=e197]: Housekeeping
          - button "Add to favourites" [ref=e199]
        - link [ref=e203] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=e206]: Fac
          - generic [ref=e207]: Facilities Management
          - button "Add to favourites" [ref=e209]
        - link [ref=e213] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=e216]: Sec
          - generic [ref=e217]: Security
          - button "Add to favourites" [ref=e219]
        - link [ref=e223] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=e229]: Security intelligence
          - button "Add to favourites" [ref=e231]
        - link [ref=e235] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=e241]: MedBrains access
          - button "Add to favourites" [ref=e243]
        - link [ref=e247] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=e250]: MRD
          - generic [ref=e251]: Medical Records
          - button "Add to favourites" [ref=e253]
        - link [ref=e257] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=e260]: KB
          - generic [ref=e261]: Clinical Knowledge
          - button "Add to favourites" [ref=e263]
        - link [ref=e267] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=e273]: UHI requests
          - button "Add to favourites" [ref=e275]
        - link [ref=e279] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=e286]: Marketing
          - button "Add to favourites" [ref=e288]
        - link [ref=e292] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=e295]: QA
          - generic [ref=e296]: Quality
          - button "Add to favourites" [ref=e298]
        - link [ref=e302] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=e305]: IC
          - generic [ref=e306]: Infection Control
          - button "Add to favourites" [ref=e308]
        - link [ref=e312] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=e315]: Reg
          - generic [ref=e316]: Regulatory Compliance
          - button "Add to favourites" [ref=e318]
        - link [ref=e322] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=e325]: DP
          - generic [ref=e326]: Privacy & CERT-In
          - button "Add to favourites" [ref=e328]
        - link [ref=e332] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=e339]: ABDM dashboard
          - button "Add to favourites" [ref=e341]
        - link [ref=e345] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=e348]: Aud
          - generic [ref=e349]: Audit Trail
          - button "Add to favourites" [ref=e351]
        - link [ref=e355] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=e368]: SNOMED CT
          - button "Add to favourites" [ref=e370]
        - link [ref=e374] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=e377]: OH
          - generic [ref=e378]: Occupational Health
          - button "Add to favourites" [ref=e380]
      - generic [ref=e384]:
        - separator [ref=e385]
        - button "Admin" [ref=e387] [cursor=pointer]:
          - generic [aria-hidden] [ref=e390]: Usr
    - generic [ref=e395]:
      - separator
      - button "Collapse" [ref=e397] [cursor=pointer]:
        - paragraph [ref=e402]: Collapse
      - paragraph [ref=e404]: v3.36.1 · 02bc896 · Dec 15, 2026
  - main [ref=e405]:
    - navigation "Breadcrumb" [ref=e407]:
      - list [ref=e408]:
        - listitem [ref=e409]:
          - generic [ref=e410]: Camp Management
    - generic [ref=e412]:
      - generic [ref=e415]:
        - generic [aria-hidden] [ref=e416]: Cmp
        - generic [ref=e417]:
          - heading "Camp Management" [level=1] [ref=e418]
          - paragraph [ref=e419]: Plan, approve, activate, and close outreach camps. Open an active camp to work inside it.
      - generic [ref=e420]:
        - tablist [ref=e421]:
          - tab "Camps" [selected] [ref=e422] [cursor=pointer]
          - tab "Analytics" [ref=e428] [cursor=pointer]
        - tabpanel "Camps" [ref=e435]:
          - generic [ref=e436]:
            - combobox "Filter by status" [ref=e439] [cursor=pointer]
            - button "Plan Camp" [ref=e440] [cursor=pointer]
          - heading "No data found" [level=4] [ref=e449]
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