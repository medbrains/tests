# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/campaign-attribution.spec.ts >> a patient registered through a campaign is counted for it
- Location: e2e/journeys/campaign-attribution.spec.ts:12:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByLabel('Gender').first()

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
          - generic [ref=f1e57]: M
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Mkt FB45E2
            - paragraph [ref=f1e61]: marketing executive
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
          - /url: /marketing
          - generic [ref=f1e123]: Marketing
          - button "Add to favourites" [ref=f1e125]
      - separator [ref=f1e130]
    - generic [ref=f1e131]:
      - separator
      - button "Collapse" [ref=f1e133] [cursor=pointer]:
        - paragraph [ref=f1e138]: Collapse
      - paragraph [ref=f1e140]: v3.35.6 · e89b185 · Dec 1, 2026
  - main [ref=f1e141]:
    - navigation "Breadcrumb" [ref=f1e143]:
      - list [ref=f1e144]:
        - listitem [ref=f1e145]:
          - generic [ref=f1e146]: Marketing
    - generic [ref=f1e148]:
      - generic [ref=f1e152]:
        - heading "Marketing" [level=1] [ref=f1e153]
        - paragraph [ref=f1e154]: Campaigns, enquiries and outreach — the acquisition side of the practice
      - generic [ref=f1e155]:
        - tablist [ref=f1e156]:
          - tab "Enquiries" [ref=f1e157] [cursor=pointer]
          - tab "Callbacks" [ref=f1e159] [cursor=pointer]
          - tab "Campaigns" [selected] [ref=f1e161] [cursor=pointer]
          - tab "Cohorts" [ref=f1e163] [cursor=pointer]
          - tab "Outreach" [ref=f1e165] [cursor=pointer]
          - tab "Funnel" [ref=f1e167] [cursor=pointer]
          - tab "Channels" [ref=f1e169] [cursor=pointer]
          - tab "Distribution" [ref=f1e171] [cursor=pointer]
          - tab "Settings" [ref=f1e173] [cursor=pointer]
        - tabpanel "Campaigns" [ref=f1e175]:
          - generic [ref=f1e176]:
            - button "New campaign" [active] [ref=f1e178] [cursor=pointer]
            - table [ref=f1e185]:
              - rowgroup [ref=f1e186]:
                - row [ref=f1e187]:
                  - columnheader "Campaign" [ref=f1e188]
                  - columnheader "Channel" [ref=f1e190]
                  - columnheader "Source" [ref=f1e192]
                  - columnheader "Spend" [ref=f1e194]
                  - columnheader "Ran" [ref=f1e196]
                  - columnheader "Status" [ref=f1e198]
                  - columnheader [ref=f1e200]
              - rowgroup [ref=f1e201]:
                - row [ref=f1e202]:
                  - cell [ref=f1e203]:
                    - paragraph [ref=f1e204]: Knee clinic ED1F9C
                  - cell [ref=f1e205]:
                    - paragraph [ref=f1e206]: Google Ads
                  - cell [ref=f1e207]:
                    - paragraph [ref=f1e208]: newspaper
                  - cell [ref=f1e209]:
                    - paragraph [ref=f1e210]: INR 0
                  - cell [ref=f1e211]:
                    - paragraph [ref=f1e212]: — → open
                  - cell "Active" [ref=f1e213]
                  - cell [ref=f1e216]:
                    - button "Edit Knee clinic ED1F9C" [ref=f1e217] [cursor=pointer]
                - row [ref=f1e222]:
                  - cell [ref=f1e223]:
                    - paragraph [ref=f1e224]: Knee clinic FB45E2
                  - cell [ref=f1e225]:
                    - paragraph [ref=f1e226]: Google Ads
                  - cell [ref=f1e227]:
                    - paragraph [ref=f1e228]: newspaper
                  - cell [ref=f1e229]:
                    - paragraph [ref=f1e230]: INR 0
                  - cell [ref=f1e231]:
                    - paragraph [ref=f1e232]: — → open
                  - cell "Active" [ref=f1e233]
                  - cell [ref=f1e236]:
                    - button "Edit Knee clinic FB45E2" [ref=f1e237] [cursor=pointer]
```

# Test source

```ts
  1  | /**
  2  |  * Which campaign brought a patient in, from the ad to the report: marketing
  3  |  * creates a campaign with a code, the desk names it when registering, the
  4  |  * patient's page says so, and the campaign's report counts the patient —
  5  |  * on marketing's own dashboard.
  6  |  */
  7  | import { api } from "../helpers/api";
  8  | import { expect, freshPerson, test } from "./support/world";
  9  | 
  10 | const REPORT = "Campaign attribution";
  11 | 
  12 | test("a patient registered through a campaign is counted for it", async ({ hospital }) => {
  13 |   const suffix = crypto.randomUUID().slice(0, 6).toUpperCase();
  14 |   const campaign = `Knee clinic ${suffix}`;
  15 | 
  16 |   // Marketing sets the campaign up.
  17 |   const { page: marketing } = await hospital.newStaff("marketing_executive", `Mkt ${suffix}`);
  18 |   await marketing.goto("/marketing#campaigns");
  19 |   await marketing.getByRole("button", { name: "New campaign" }).click();
  20 |   await marketing.getByLabel("Campaign name").fill(campaign);
  21 |   await marketing.getByLabel("Source").fill("newspaper");
  22 |   await marketing.getByLabel("Campaign code").fill(`knee${suffix}`);
  23 |   await marketing.getByRole("button", { name: "Create campaign" }).click();
  24 |   await expect(marketing.getByRole("cell", { name: campaign, exact: true })).toBeVisible();
  25 | 
  26 |   // The desk registers someone who came because of it.
  27 |   const { page: desk } = await hospital.newStaff("receptionist", `Desk ${suffix}`);
  28 |   const person = freshPerson();
  29 |   await desk.goto("/patients/register");
  30 |   await desk.getByLabel("First Name").fill(person.firstName);
  31 |   await desk.getByLabel("Last Name").fill(person.lastName);
  32 |   await desk.getByLabel(/^Phone \(primary\)/).fill(person.phone);
> 33 |   await desk.getByLabel("Gender").first().click();
     |                                           ^ Error: locator.click: Target page, context or browser has been closed
  34 |   await desk.getByRole("option", { name: "Female", exact: true }).click();
  35 |   await desk.getByLabel("Age years").fill(String(person.ageYears));
  36 |   await desk.getByPlaceholder("Select department").click();
  37 |   await desk.getByRole("option").first().click();
  38 |   await desk.getByRole("combobox", { name: "Came through campaign" }).click();
  39 |   await desk.getByRole("option", { name: `${campaign} (KNEE${suffix})` }).click();
  40 |   for (let step = 0; step < 4; step += 1) {
  41 |     await desk.getByRole("button", { name: "Next", exact: true }).click();
  42 |   }
  43 |   await desk.getByRole("button", { name: /^register/i }).click();
  44 | 
  45 |   // Their page says where they came from.
  46 |   const idOf = async () => {
  47 |     const list = await api<{ patients: Array<{ id: string; last_name: string }> }>(
  48 |       hospital.admin,
  49 |       "GET",
  50 |       `/api/patients?search=${person.lastName}`,
  51 |     );
  52 |     return list.patients.find((p) => p.last_name === person.lastName)?.id ?? "";
  53 |   };
  54 |   await expect.poll(idOf, { timeout: 20_000 }).not.toBe("");
  55 |   await desk.goto(`/patients/${await idOf()}`);
  56 |   await expect(desk.getByText(`Campaign: ${campaign}`)).toBeVisible();
  57 | 
  58 |   // Marketing puts the report on its dashboard and reads the count.
  59 |   await marketing.goto("/reports");
  60 |   const actions = marketing.getByRole("button", { name: `${REPORT} actions` });
  61 |   await expect(actions).toBeVisible({ timeout: 20_000 });
  62 |   await actions.click();
  63 |   await marketing.getByRole("menuitem", { name: "Add to my dashboard" }).click();
  64 |   await marketing.goto("/dashboard");
  65 |   await marketing.getByRole("button", { name: `Expand ${REPORT}` }).click();
  66 |   const dialog = marketing.getByRole("dialog", { name: REPORT });
  67 |   const row = dialog.getByRole("row", { name: new RegExp(campaign) });
  68 |   await expect(row).toBeVisible({ timeout: 15_000 });
  69 |   // new_patients is the column after campaign and channel.
  70 |   await expect(row.getByRole("cell").nth(2)).toHaveText("1");
  71 | });
  72 | 
```