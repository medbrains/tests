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
          - generic [ref=f1e58]: M
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: Mkt 381DAD
            - paragraph [ref=f1e62]: marketing executive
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
          - /url: /marketing
          - generic [ref=f1e124]: Marketing
          - button "Add to favourites" [ref=f1e126]
      - separator [ref=f1e131]
    - generic [ref=f1e132]:
      - separator
      - button "Collapse" [ref=f1e134] [cursor=pointer]:
        - paragraph [ref=f1e139]: Collapse
      - paragraph [ref=f1e141]: v3.36.1 · 43b8f32 · Dec 19, 2026
  - main [ref=f1e142]:
    - navigation "Breadcrumb" [ref=f1e144]:
      - list [ref=f1e145]:
        - listitem [ref=f1e146]:
          - generic [ref=f1e147]: Marketing
    - generic [ref=f1e149]:
      - generic [ref=f1e153]:
        - heading "Marketing" [level=1] [ref=f1e154]
        - paragraph [ref=f1e155]: Campaigns, enquiries and outreach — the acquisition side of the practice
      - generic [ref=f1e156]:
        - tablist [ref=f1e157]:
          - tab "Enquiries" [ref=f1e158] [cursor=pointer]
          - tab "Callbacks" [ref=f1e160] [cursor=pointer]
          - tab "Campaigns" [selected] [ref=f1e162] [cursor=pointer]
          - tab "Cohorts" [ref=f1e164] [cursor=pointer]
          - tab "Outreach" [ref=f1e166] [cursor=pointer]
          - tab "Funnel" [ref=f1e168] [cursor=pointer]
          - tab "Channels" [ref=f1e170] [cursor=pointer]
          - tab "Distribution" [ref=f1e172] [cursor=pointer]
          - tab "Settings" [ref=f1e174] [cursor=pointer]
        - tabpanel "Campaigns" [ref=f1e176]:
          - generic [ref=f1e177]:
            - button "New campaign" [active] [ref=f1e179] [cursor=pointer]
            - table [ref=f1e186]:
              - rowgroup [ref=f1e187]:
                - row [ref=f1e188]:
                  - columnheader "Campaign" [ref=f1e189]
                  - columnheader "Channel" [ref=f1e191]
                  - columnheader "Source" [ref=f1e193]
                  - columnheader "Spend" [ref=f1e195]
                  - columnheader "Ran" [ref=f1e197]
                  - columnheader "Status" [ref=f1e199]
                  - columnheader [ref=f1e201]
              - rowgroup [ref=f1e202]:
                - row [ref=f1e203]:
                  - cell [ref=f1e204]:
                    - paragraph [ref=f1e205]: Knee clinic 381DAD
                  - cell [ref=f1e206]:
                    - paragraph [ref=f1e207]: Google Ads
                  - cell [ref=f1e208]:
                    - paragraph [ref=f1e209]: newspaper
                  - cell [ref=f1e210]:
                    - paragraph [ref=f1e211]: INR 0
                  - cell [ref=f1e212]:
                    - paragraph [ref=f1e213]: — → open
                  - cell "Active" [ref=f1e214]
                  - cell [ref=f1e217]:
                    - button "Edit Knee clinic 381DAD" [ref=f1e218] [cursor=pointer]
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