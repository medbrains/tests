# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/token-queue-config.spec.ts >> an administrator gives a queue its own lanes, and the desk calls by them
- Location: e2e/journeys/token-queue-config.spec.ts:83:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByTestId('field-table-search')

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - complementary "About MedBrains" [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e7]: MedBrains
      - generic [ref=e8]:
        - paragraph [ref=e9]: For Indian hospitals · NABH · ABDM
        - heading "The whole hospital. One system." [level=2] [ref=e10]:
          - text: The whole hospital.
          - generic [ref=e11]: One system.
        - paragraph [ref=e12]: From the front desk to the discharge summary — OPD, wards, lab, pharmacy and billing, with every rule built in.
      - list [ref=e13]:
        - listitem [ref=e14]:
          - generic [ref=e20]:
            - paragraph [ref=e21]: One patient, one record
            - paragraph [ref=e22]: A UHID at the front desk and the same chart in OPD, wards, lab, pharmacy and billing.
        - listitem [ref=e23]:
          - generic [ref=e28]:
            - paragraph [ref=e29]: The rules are in the screens
            - paragraph [ref=e30]: NABH workflows, Schedule H and NDPS at the counter, and every access on record.
        - listitem [ref=e31]:
          - generic [ref=e35]:
            - paragraph [ref=e36]: Web and native apps
            - paragraph [ref=e37]: Staff and patient apps for iPhone and Android, token boards for the waiting room.
        - listitem [ref=e38]:
          - generic [ref=e44]:
            - paragraph [ref=e45]: Your hospital's data, sealed
            - paragraph [ref=e46]: Each hospital is isolated in the database itself, and its data is kept in India.
      - region "Health tips" [ref=e48]:
        - generic [ref=e49]:
          - paragraph [ref=e50]: Health tip
          - paragraph [ref=e51]: Wash hands for 20 seconds
          - paragraph [ref=e52]: Hand hygiene is the single most effective way to prevent the spread of infection.
          - paragraph [ref=e53]: "Source: CDC"
        - generic [ref=e54]:
          - generic [ref=e55]:
            - button "Pause health tips" [ref=e56] [cursor=pointer]
            - tablist "Choose a health tip" [ref=e61]:
              - tab "Tip 1 of 6" [ref=e62] [cursor=pointer]
              - tab "Tip 2 of 6" [ref=e63] [cursor=pointer]
              - tab "Tip 3 of 6" [ref=e64] [cursor=pointer]
              - tab "Tip 4 of 6" [selected] [ref=e65] [cursor=pointer]
              - tab "Tip 5 of 6" [ref=e66] [cursor=pointer]
              - tab "Tip 6 of 6" [ref=e67] [cursor=pointer]
          - generic [ref=e68]:
            - button "Previous tip" [ref=e69] [cursor=pointer]
            - button "Next tip" [ref=e73] [cursor=pointer]
  - main [ref=e77]:
    - generic [ref=e78]:
      - generic [ref=e79]:
        - heading "Sign in" [level=1] [ref=e81]
        - paragraph [ref=e82]: Start with your hospital
      - generic [ref=e83]:
        - generic [ref=e84]:
          - generic [ref=e85]: Hospital code *
          - paragraph [ref=e86]: The code your hospital gave you, e.g. CITYHOSP.
          - textbox "Hospital code" [active] [ref=e92]
        - button "Continue" [disabled] [ref=e93]
      - generic [ref=e96]:
        - button "Dev credentials" [ref=e98] [cursor=pointer]
        - generic [ref=e99]: MedBrains v3.36.1
        - paragraph [ref=e100]:
          - link "Terms" [ref=e101] [cursor=pointer]:
            - /url: /terms
          - text: ·
          - link "Privacy" [ref=e102] [cursor=pointer]:
            - /url: /privacy
```

# Test source

```ts
  1   | /**
  2   |  * Admin → Queues (RFCs/modules/RFC-MODULE-token-queues.md, P1a).
  3   |  *
  4   |  * An administrator sets a queue up the way a hospital asks for it — its own
  5   |  * prefix, a first number, a daily limit — sees the first slip before saving,
  6   |  * and the queue then numbers, fills and pauses as configured. A receptionist
  7   |  * can see why a queue is paused or full but cannot change it.
  8   |  */
  9   | import { expect, test } from "@playwright/test";
  10  | import { loginAsRole, navigateTo, routeApiDirect } from "../helpers";
  11  | import { type AuthContext, api, getAuthContextFromCookies } from "../helpers/api";
  12  | import { getE2EIdentity } from "../helpers/e2e-identities";
  13  | 
  14  | async function ownDepartment(ctx: AuthContext): Promise<{ id: string; name: string }> {
  15  |   const suffix = crypto.randomUUID().slice(0, 8).toUpperCase();
  16  |   const name = `Queue setup ${suffix}`;
  17  |   const dept = await api<{ id: string }>(ctx, "POST", "/api/setup/departments", {
  18  |     code: `QS${suffix}`,
  19  |     name,
  20  |     department_type: "clinical",
  21  |   });
  22  |   return { id: dept.id, name };
  23  | }
  24  | 
  25  | async function issue(ctx: AuthContext, departmentId: string) {
  26  |   return api<{ number: string }>(ctx, "POST", "/api/tokens/issue", {
  27  |     module: "opd",
  28  |     scope: "department",
  29  |     scope_id: departmentId,
  30  |   });
  31  | }
  32  | 
  33  | test("an administrator sets up a queue and it numbers, fills and pauses as set", async ({
  34  |   page,
  35  |   request,
  36  | }) => {
  37  |   const ctx = await getAuthContextFromCookies(request);
  38  |   const dept = await ownDepartment(ctx);
  39  |   const name = `OPD ${dept.name}`;
  40  |   await routeApiDirect(page);
  41  |   await page.goto("/admin/queues");
  42  | 
  43  |   await page.getByRole("button", { name: "New queue" }).click();
  44  |   const drawer = page.getByRole("dialog", { name: "New queue" });
  45  |   await drawer.getByLabel("Name").fill(name);
  46  |   await drawer.getByRole("combobox", { name: "Place it serves" }).click();
  47  |   await drawer.getByRole("combobox", { name: "Place it serves" }).fill(dept.name);
  48  |   await page.getByRole("option", { name: new RegExp(dept.name) }).click();
  49  |   await drawer.getByLabel("Prefix").fill("gen");
  50  |   await drawer.getByLabel("First number").fill("100");
  51  |   await drawer.getByLabel("Most tokens a day").fill("2");
  52  |   // The first slip, before anything is saved.
  53  |   await expect(drawer.getByTestId("queue-number-preview")).toHaveText("GEN-100");
  54  |   await drawer.getByRole("button", { name: "Create queue" }).click();
  55  | 
  56  |   // Find it the way an admin with dozens of queues does.
  57  |   await page.getByTestId("field-table-search").fill(name);
  58  |   const row = page.getByRole("row", { name: new RegExp(name) });
  59  |   await expect(row).toContainText("GEN-100 · restarts daily");
  60  |   await expect(row).toContainText("0 of 2");
  61  | 
  62  |   // The desk issues as usual; the queue numbers and fills as configured.
  63  |   expect((await issue(ctx, dept.id)).number).toBe("GEN-100");
  64  |   expect((await issue(ctx, dept.id)).number).toBe("GEN-101");
  65  |   await page.reload();
  66  |   await page.getByTestId("field-table-search").fill(name);
  67  |   await expect(page.getByRole("row", { name: new RegExp(name) })).toContainText("2 of 2");
  68  | 
  69  |   await page.getByRole("row", { name: new RegExp(name) }).getByRole("button", { name: "Pause" }).click();
  70  |   await expect(page.getByRole("row", { name: new RegExp(name) })).toContainText("Paused");
  71  | });
  72  | 
  73  | test("a receptionist sees the queues but cannot change them", async ({ page }) => {
  74  |   await routeApiDirect(page);
  75  |   const receptionist = getE2EIdentity("receptionist");
  76  |   await loginAsRole(page, receptionist.username, receptionist.password);
  77  |   await navigateTo(page, "/admin/queues");
  78  |   await expect(page.getByRole("heading", { name: "Queues" })).toBeVisible();
  79  |   await expect(page.getByRole("button", { name: "New queue" })).toHaveCount(0);
  80  |   await expect(page.getByText("Only a hospital administrator can change queues.")).toBeVisible();
  81  | });
  82  | 
  83  | test("an administrator gives a queue its own lanes, and the desk calls by them", async ({
  84  |   page,
  85  |   request,
  86  | }) => {
  87  |   const ctx = await getAuthContextFromCookies(request);
  88  |   const dept = await ownDepartment(ctx);
  89  |   const name = `Lanes ${dept.name}`;
  90  |   await api(ctx, "POST", "/api/queues", {
  91  |     name, module: "opd", scope: "department", scope_id: dept.id, prefix: "L", start_at: 1,
  92  |     pad_width: 3, reset_rule: "daily", max_tokens_per_period: null, lifecycle: "permanent",
  93  |     valid_from: null, valid_until: null, status: "active",
  94  |   });
  95  |   await routeApiDirect(page);
  96  |   await page.goto("/admin/queues");
> 97  |   await page.getByTestId("field-table-search").fill(name);
      |                                                ^ Error: locator.fill: Test timeout of 30000ms exceeded.
  98  |   await page.getByRole("row", { name: new RegExp(name) }).getByRole("button", { name: "Lanes" }).click();
  99  |   const drawer = page.getByRole("dialog", { name: new RegExp(`Lanes — ${name}`) });
  100 |   await expect(drawer.getByText("always called first")).toBeVisible();
  101 |   await drawer.getByRole("button", { name: "Customise" }).click();
  102 | 
  103 |   // A senior citizen cannot be put behind ordinary patients.
  104 |   await drawer.getByRole("combobox", { name: "Called" }).first().click();
  105 |   await page.getByRole("option", { name: "7th" }).click();
  106 |   await drawer.getByRole("button", { name: "Save lanes" }).click();
  107 |   await expect(page.getByText("cannot be called after ordinary patients")).toBeVisible();
  108 |   await drawer.getByRole("combobox", { name: "Called" }).first().click();
  109 |   await page.getByRole("option", { name: "1st" }).click();
  110 | 
  111 |   // A staff lane, called first.
  112 |   await drawer.getByRole("button", { name: "Add lane" }).click();
  113 |   await drawer.getByLabel("Name").last().fill("Staff");
  114 |   await drawer.getByRole("combobox", { name: "Called" }).last().click();
  115 |   await page.getByRole("option", { name: "1st" }).click();
  116 |   await drawer.getByRole("button", { name: "Save lanes" }).click();
  117 |   await expect(page.getByText("Lanes saved")).toBeVisible();
  118 | 
  119 |   // At the desk: an ordinary patient came first, a staff member after.
  120 |   for (const priority of ["normal", "staff"]) {
  121 |     await api(ctx, "POST", "/api/tokens/issue", {
  122 |       module: "opd", scope: "department", scope_id: dept.id, priority,
  123 |     });
  124 |   }
  125 |   await page.goto("/token-console");
  126 |   const department = page.getByPlaceholder("All departments");
  127 |   await department.click();
  128 |   await department.fill(dept.name);
  129 |   await page.getByRole("option", { name: dept.name, exact: true }).click();
  130 |   await expect(page.getByRole("row", { name: /L-002/ })).toContainText("Staff");
  131 |   await page.getByRole("button", { name: "Call next" }).click();
  132 |   await expect(page.getByRole("row", { name: /L-002/ })).toContainText("Called");
  133 |   await expect(page.getByRole("row", { name: /L-001/ })).toContainText("Waiting");
  134 | });
  135 | 
  136 | test("an administrator recycles numbers, and a number waits out its cool-off", async ({
  137 |   page,
  138 |   request,
  139 | }) => {
  140 |   const ctx = await getAuthContextFromCookies(request);
  141 |   const dept = await ownDepartment(ctx);
  142 |   const name = `Pickup ${dept.name}`;
  143 |   // Its own prefix: a number held anywhere in the hospital is not reissued.
  144 |   const prefix = `P${crypto.randomUUID().slice(0, 4).toUpperCase()}`;
  145 |   await routeApiDirect(page);
  146 |   await page.goto("/admin/queues");
  147 | 
  148 |   await page.getByRole("button", { name: "New queue" }).click();
  149 |   const drawer = page.getByRole("dialog", { name: "New queue" });
  150 |   await drawer.getByLabel("Name").fill(name);
  151 |   await drawer.getByRole("combobox", { name: "Place it serves" }).click();
  152 |   await drawer.getByRole("combobox", { name: "Place it serves" }).fill(dept.name);
  153 |   await page.getByRole("option", { name: new RegExp(dept.name) }).click();
  154 |   await drawer.getByLabel("Prefix").fill(prefix);
  155 |   await drawer.getByLabel("Digits").fill("1");
  156 |   // The pool appears only once recycling is chosen.
  157 |   await expect(drawer.getByTestId("field-number_pool_size")).toHaveCount(0);
  158 |   await drawer.getByTestId("field-reset_rule").click();
  159 |   await page.getByRole("option", { name: "Recycle numbers" }).click();
  160 |   await drawer.getByTestId("field-number_pool_size").fill("2");
  161 |   await expect(
  162 |     drawer.getByText("only after its last holder finished at least 30 minutes ago"),
  163 |   ).toBeVisible();
  164 |   await drawer.getByRole("button", { name: "Create queue" }).click();
  165 | 
  166 |   await page.getByTestId("field-table-search").fill(name);
  167 |   await expect(page.getByRole("row", { name: new RegExp(name) })).toContainText(
  168 |     `${prefix}-1 · recycles 2 numbers after 30 min`,
  169 |   );
  170 | 
  171 |   // P-1 is served and gone, but inside its cool-off: it does not go round yet.
  172 |   const first = await api<{ id: string; number: string }>(ctx, "POST", "/api/tokens/issue", {
  173 |     module: "opd",
  174 |     scope: "department",
  175 |     scope_id: dept.id,
  176 |   });
  177 |   expect(first.number).toBe(`${prefix}-1`);
  178 |   for (const step of ["call", "complete"]) {
  179 |     await api(ctx, "POST", `/api/tokens/${first.id}/${step}`, {});
  180 |   }
  181 |   expect((await issue(ctx, dept.id)).number).toBe(`${prefix}-2`);
  182 |   await expect(issue(ctx, dept.id)).rejects.toThrow(/cooling off — next free at/);
  183 | 
  184 |   // A second recycling queue under the same prefix is told it shares the pool.
  185 |   await page.getByRole("button", { name: "New queue" }).click();
  186 |   const second = page.getByRole("dialog", { name: "New queue" });
  187 |   await second.getByLabel("Prefix").fill(prefix);
  188 |   await expect(second.getByTestId("queue-shared-pool")).toHaveCount(0);
  189 |   await second.getByTestId("field-reset_rule").click();
  190 |   await page.getByRole("option", { name: "Recycle numbers" }).click();
  191 |   await expect(second.getByTestId("queue-shared-pool")).toContainText(name);
  192 | });
  193 | 
```