# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/flow.spec.ts >> a supervisor sees billing go red, accepts opening a counter, and reads every overlay
- Location: e2e/journeys/flow.spec.ts:42:1

# Error details

```
Test timeout of 240000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('textbox', { name: 'Floor' })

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
          - generic [ref=f1e57]: D
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Desk lead 8B84DA
            - paragraph [ref=f1e61]: front office staff
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "MedBrains Flow" [level=2] [ref=f1e72]
        - link "All apps" [ref=f1e73] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e81]
      - link [ref=f1e83] [cursor=pointer]:
        - /url: /flow
        - generic [aria-hidden] [ref=f1e86]: FLW
        - generic [ref=f1e87]: MedBrains Flow
        - button "Add to favourites" [ref=f1e89]
    - generic [ref=f1e93]:
      - separator
      - button "Collapse" [ref=f1e95] [cursor=pointer]:
        - paragraph [ref=f1e100]: Collapse
      - paragraph [ref=f1e102]: v3.35.7 · d3864a7 · Dec 5, 2026
  - main [ref=f1e103]:
    - navigation "Breadcrumb" [ref=f1e105]:
      - list [ref=f1e106]:
        - listitem [ref=f1e107]:
          - generic [ref=f1e108]: MedBrains Flow
    - generic [ref=f1e110]:
      - generic [ref=f1e113]:
        - generic [aria-hidden] [ref=f1e114]: FLW
        - generic [ref=f1e115]:
          - heading "MedBrains Flow" [level=1] [ref=f1e116]
          - paragraph [ref=f1e117]: The crowd and the waits on each floor, estimated live from queues, check-ins, visitor passes and rosters.
      - generic [ref=f1e118]:
        - tablist [ref=f1e119]:
          - tab "Live floor" [selected] [ref=f1e120] [cursor=pointer]
        - tabpanel "Live floor" [ref=f1e126]:
          - generic [ref=f1e127]:
            - generic [ref=f1e128]:
              - generic [ref=f1e129]:
                - generic [ref=f1e130]:
                  - generic [ref=f1e131]: Floor
                  - combobox "Floor" [ref=f1e133] [cursor=pointer]: Campus 5B5CBC · Ground floor 5B5CBC
                - radiogroup "Overlay" [ref=f1e134]:
                  - generic [ref=f1e136]:
                    - radio "Crowd" [checked]
                    - generic [ref=f1e137] [cursor=pointer]: Crowd
                  - generic [ref=f1e138]:
                    - radio "Wait"
                    - generic [ref=f1e139] [cursor=pointer]: Wait
                  - generic [ref=f1e140]:
                    - radio "Staff load"
                    - generic [ref=f1e141] [cursor=pointer]: Staff load
                  - generic [ref=f1e142]:
                    - radio "Bottleneck"
                    - generic [ref=f1e143] [cursor=pointer]: Bottleneck
              - generic [ref=f1e144]:
                - generic [ref=f1e145]: Estimated
                - paragraph [ref=f1e147]: Updated 10:41 am
            - generic [ref=f1e149]:
              - generic [ref=f1e151]:
                - 'img "Ground floor 5B5CBC: no zone over its limit." [ref=f1e152]'
                - paragraph [ref=f1e156]: "Levels: Quiet · Moderate · Busy · Crowded · Over limit, written on every zone with its number. Dots are people waiting in the queue. \"est.\" means estimated from queues, check-ins, visitor passes and rosters."
                - generic [ref=f1e157]:
                  - generic [ref=f1e158]:
                    - button "Step back" [ref=f1e159] [cursor=pointer]
                    - button "Play forward" [ref=f1e164] [cursor=pointer]
                    - button "Step forward" [ref=f1e168] [cursor=pointer]
                    - generic [ref=f1e175] [cursor=pointer]:
                      - slider "Time on the floor map" [ref=f1e177]
                      - generic: Now
                  - paragraph [ref=f1e179]: "Showing: Now"
                - table [ref=f1e180]:
                  - caption [ref=f1e181]: "Ground floor 5B5CBC: no zone over its limit. Crowd overlay."
                  - rowgroup [ref=f1e182]:
                    - row [ref=f1e183]:
                      - columnheader "Zone" [ref=f1e184]
                      - columnheader "Level" [ref=f1e185]
                      - columnheader "Crowd" [ref=f1e186]
                      - columnheader "Waiting" [ref=f1e187]
                      - columnheader "Staff on duty" [ref=f1e188]
                  - rowgroup [ref=f1e189]:
                    - row [ref=f1e190]:
                      - cell [ref=f1e191]:
                        - button "Inspect Billing hall 5B5CBC" [ref=f1e192] [cursor=pointer]:
                          - generic [ref=f1e193]: Billing hall 5B5CBC
                      - cell [ref=f1e195]:
                        - paragraph [ref=f1e196]: Quiet
                      - cell "0 est." [ref=f1e197]
                      - cell "0" [ref=f1e198]
                      - cell "0" [ref=f1e199]
                    - row [ref=f1e200]:
                      - cell [ref=f1e201]:
                        - button "Inspect Lobby 5B5CBC" [ref=f1e202] [cursor=pointer]:
                          - generic [ref=f1e203]: Lobby 5B5CBC
                      - cell [ref=f1e205]:
                        - paragraph [ref=f1e206]: Quiet
                      - cell "0 est." [ref=f1e207]
                      - cell "0" [ref=f1e208]
                      - cell "0" [ref=f1e209]
              - generic [ref=f1e211]:
                - generic [ref=f1e212]:
                  - generic [ref=f1e213]:
                    - heading "Recommendations (0)" [level=3] [ref=f1e214]
                    - button "About AI support" [ref=f1e215] [cursor=pointer]:
                      - generic [ref=f1e216]: AI
                  - paragraph [ref=f1e218]: No queue is past its target right now.
                - generic [ref=f1e219]:
                  - heading "Alerts (0)" [level=3] [ref=f1e220]
                  - paragraph [ref=f1e221]: No zone is over its limit.
                - generic [ref=f1e222]:
                  - heading "Today's team goals" [level=3] [ref=f1e223]
                  - generic [ref=f1e224]:
                    - paragraph [ref=f1e225]: "Billing hall 5B5CBC wait ≤ 15 min: met 8 of 8 minutes"
                    - progressbar "Billing hall 5B5CBC goal 100% met" [ref=f1e227]
```

# Test source

```ts
  1   | /**
  2   |  * MedBrains Flow (#4901), through the screen: a front-office supervisor opens
  3   |  * the floor map, watches billing go red as tokens pile up, accepts the
  4   |  * recommendation to open another counter, and reads the floor through each
  5   |  * overlay. Starting data (the floor, its zones and their limits, the tokens)
  6   |  * is made through the API; every step the journey is about is on the screen.
  7   |  *
  8   |  * The server must run the Flow aggregator quickly for this to finish in
  9   |  * time: start it with FLOW_TICK_SECS=5. The aggregation arithmetic, outages,
  10  |  * the licence gate, 403s and PHI are proven in the server's `flow_test` and
  11  |  * `flow_access_test`.
  12  |  */
  13  | import { execFileSync } from "node:child_process";
  14  | import { fileURLToPath } from "node:url";
  15  | import { api } from "../helpers/api";
  16  | import { expectScreenAccessible } from "./support/a11y";
  17  | import { expect, test } from "./support/world";
  18  | 
  19  | const COMPOSE_DIR = fileURLToPath(new URL("../../../../", import.meta.url));
  20  | const tag = () => crypto.randomUUID().slice(0, 6).toUpperCase();
  21  | 
  22  | /** One value from the server's own database; never empty. */
  23  | function db(sql: string): string {
  24  |   const url = process.env.E2E_DATABASE_URL;
  25  |   const out = url
  26  |     ? execFileSync("psql", [url, "-tAc", sql], { encoding: "utf8" })
  27  |     : execFileSync(
  28  |         "docker",
  29  |         ["compose", "exec", "-T", "postgres", "psql", "-U", "medbrains", "-d", "medbrains", "-tAc", sql],
  30  |         { cwd: COMPOSE_DIR, encoding: "utf8" },
  31  |       );
  32  |   const value = out.trim();
  33  |   if (value === "") throw new Error(`no row for: ${sql} — is E2E_DATABASE_URL the server's database?`);
  34  |   return value;
  35  | }
  36  | 
  37  | const uuid = (v: string) => {
  38  |   if (!/^[0-9a-f-]{36}$/.test(v)) throw new Error(`not an id: ${v}`);
  39  |   return v;
  40  | };
  41  | 
  42  | test("a supervisor sees billing go red, accepts opening a counter, and reads every overlay", async ({
  43  |   hospital,
  44  | }) => {
  45  |   test.setTimeout(240_000);
  46  |   const t = tag();
  47  |   const admin = hospital.admin;
  48  |   await api(admin, "PUT", "/api/setup/modules/flow", { status: "enabled" });
  49  |   // Only a campus stands alone; the floor hangs off one of its own.
  50  |   const campus = await api<{ id: string }>(admin, "POST", "/api/setup/locations", {
  51  |     level: "campus",
  52  |     code: `CA${t}`,
  53  |     name: `Campus ${t}`,
  54  |   });
  55  |   const floor = await api<{ id: string }>(admin, "POST", "/api/setup/locations", {
  56  |     parent_id: campus.id,
  57  |     level: "floor",
  58  |     code: `FL${t}`,
  59  |     name: `Ground floor ${t}`,
  60  |   });
  61  |   const zone = async (code: string, name: string) =>
  62  |     api<{ id: string }>(admin, "POST", "/api/setup/locations", {
  63  |       parent_id: floor.id,
  64  |       level: "zone",
  65  |       code: `${code}${t}`,
  66  |       name,
  67  |     });
  68  |   const billingName = `Billing hall ${t}`;
  69  |   const billingZone = await zone("ZB", billingName);
  70  |   const lobby = await zone("ZL", `Lobby ${t}`);
  71  |   const billing = await hospital.department("Billing");
  72  |   // Facilities' limits: crowded past 6, unsafe past 20; the team's goal 15 min.
  73  |   await api(admin, "PUT", `/api/flow/config/zones/${billingZone.id}`, {
  74  |     capacity: 20,
  75  |     comfort_limit: 6,
  76  |     attendant_factor: 1.8,
  77  |     goal_wait_minutes: 15,
  78  |     grid_row: 1,
  79  |     grid_col: 1,
  80  |   });
  81  |   await api(admin, "PUT", `/api/flow/config/zones/${billingZone.id}/sources`, {
  82  |     sources: [{ kind: "department", department_id: billing.id }],
  83  |   });
  84  |   await api(admin, "PUT", `/api/flow/config/zones/${lobby.id}`, {
  85  |     capacity: null,
  86  |     comfort_limit: null,
  87  |     attendant_factor: 1.8,
  88  |     goal_wait_minutes: null,
  89  |     grid_row: 1,
  90  |     grid_col: 2,
  91  |   });
  92  | 
  93  |   const supervisor = await hospital.newStaff("front_office_staff", `Desk lead ${t}`);
  94  |   const page = supervisor.page;
  95  |   await page.goto("/flow");
> 96  |   await page.getByRole("textbox", { name: "Floor" }).click();
      |                                                      ^ Error: locator.click: Target page, context or browser has been closed
  97  |   await page.getByRole("option", { name: `Ground floor ${t}` }).click();
  98  |   const row = page.getByRole("row").filter({ hasText: billingName });
  99  |   await expect(row).toBeVisible();
  100 | 
  101 |   // The crowd arrives at billing (starting data: tokens issued at the desk).
  102 |   for (let i = 0; i < 8; i += 1) {
  103 |     await api(admin, "POST", "/api/tokens/issue", {
  104 |       module: "billing",
  105 |       scope: "department",
  106 |       scope_id: billing.id,
  107 |       patient_name: `Flow Journey ${t}`,
  108 |     });
  109 |   }
  110 |   // 8 waiting x 1.8 = 14 estimated people: past comfort 6, inside capacity 20.
  111 |   await expect(async () => {
  112 |     await page.reload();
  113 |     await page.getByRole("textbox", { name: "Floor" }).click();
  114 |     await page.getByRole("option", { name: `Ground floor ${t}` }).click();
  115 |     await expect(row).toContainText("Crowded", { timeout: 3_000 });
  116 |   }).toPass({ timeout: 120_000, intervals: [5_000] });
  117 |   await expect(row).toContainText("14 est.");
  118 |   await expect(page.getByText(`${billingName} is over its comfort limit`)).toBeVisible();
  119 |   await expectScreenAccessible(page, "flow");
  120 | 
  121 |   // The nudge, with its numbers: 8 x 3 min at one counter = 24; two = 12.
  122 |   const nudge = page.getByTestId("flow-recommendation").filter({ hasText: billingName });
  123 |   await expect(nudge).toContainText("open another counter");
  124 |   await expect(nudge).toContainText("Est. wait 24 → 12 min");
  125 |   await nudge.getByRole("button", { name: "Accept" }).click();
  126 |   await expect(nudge).toHaveCount(0);
  127 | 
  128 |   const zoneId = uuid(billingZone.id);
  129 |   expect(
  130 |     db(
  131 |       `SELECT decision || '|' || decided_by FROM flow_recommendations WHERE location_id = '${zoneId}' AND decision IS NOT NULL ORDER BY decided_at DESC LIMIT 1`,
  132 |     ),
  133 |   ).toBe(`accepted|${uuid(supervisor.id)}`);
  134 |   expect(
  135 |     db(`SELECT level || '|' || people_est FROM flow_alerts WHERE location_id = '${zoneId}' AND resolved_at IS NULL`),
  136 |   ).toBe("comfort|14");
  137 | 
  138 |   // One lens at a time: the same zone read through each overlay.
  139 |   const overlay = page.getByTestId("flow-overlay");
  140 |   await overlay.getByText("Wait", { exact: true }).click();
  141 |   await expect(page.getByRole("columnheader", { name: "Wait" })).toBeVisible();
  142 |   await expect(row).toContainText("~24 min wait");
  143 |   await expect(row).toContainText("Over limit");
  144 |   await overlay.getByText("Bottleneck", { exact: true }).click();
  145 |   await expect(row).toContainText("Queue not moving");
  146 |   await overlay.getByText("Staff load", { exact: true }).click();
  147 |   await expect(row).toContainText("No staff on duty");
  148 |   await overlay.getByText("Crowd", { exact: true }).click();
  149 |   await expect(row).toContainText("Crowded");
  150 | 
  151 |   // Why is it red: the drawer, opened from the table (the map's keyboard twin).
  152 |   await page.getByRole("button", { name: `Inspect ${billingName}` }).click();
  153 |   const drawer = page.getByRole("dialog", { name: billingName });
  154 |   await expect(drawer).toContainText("About 14 people, over the comfort limit of 6.");
  155 |   await expect(drawer).toContainText("No token has been called here in the last 30 minutes.");
  156 |   await expectScreenAccessible(page, "flow-drawer");
  157 | });
  158 | 
```