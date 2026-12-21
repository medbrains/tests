# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/visitor-pass-gate.spec.ts >> a pass issued at the desk is checked at the gate until it is revoked
- Location: e2e/journeys/visitor-pass-gate.spec.ts:9:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.fill: Target page, context or browser has been closed
Call log:
  - waiting for getByTestId('gate-pass-code')

```

# Page snapshot

```yaml
- generic [ref=f1e1]:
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
            - generic [ref=f1e58]: D
            - generic [ref=f1e60]:
              - paragraph [ref=f1e61]: Desk 5B231F
              - paragraph [ref=f1e62]: front office staff
    - navigation [ref=f1e63]:
      - generic [ref=f1e66]:
        - generic [ref=f1e67]:
          - heading "Patient Registration" [level=2] [ref=f1e75]
          - link "All apps" [ref=f1e76] [cursor=pointer]:
            - /url: /home
          - separator [ref=f1e84]
        - generic [ref=f1e85]:
          - link [ref=f1e86] [cursor=pointer]:
            - /url: /token-board
            - generic [aria-hidden] [ref=f1e89]: TB
            - generic [ref=f1e90]: Token Board
            - button "Add to favourites" [ref=f1e92]
          - link [ref=f1e96] [cursor=pointer]:
            - /url: /token-console
            - generic [aria-hidden] [ref=f1e99]: TC
            - generic [ref=f1e100]: Token Console
            - button "Add to favourites" [ref=f1e102]
          - link [ref=f1e106] [cursor=pointer]:
            - /url: /front-office
            - generic [aria-hidden] [ref=f1e109]: FO
            - generic [ref=f1e110]: Front Office
            - button "Add to favourites" [ref=f1e112]
          - link [ref=f1e116] [cursor=pointer]:
            - /url: /admin/queues
            - generic [ref=f1e122]: Queues
            - button "Add to favourites" [ref=f1e124]
      - generic [ref=f1e128]:
        - separator
        - button "Collapse" [ref=f1e130] [cursor=pointer]:
          - paragraph [ref=f1e135]: Collapse
        - paragraph [ref=f1e137]: v3.36.1 · 781d226 · Dec 21, 2026
    - main [ref=f1e138]:
      - navigation "Breadcrumb" [ref=f1e140]:
        - list [ref=f1e141]:
          - listitem [ref=f1e142]:
            - generic [ref=f1e143]: Front Office
      - generic [ref=f1e145]:
        - generic [ref=f1e148]:
          - generic [aria-hidden] [ref=f1e149]: FO
          - generic [ref=f1e150]:
            - heading "Front Office" [level=1] [ref=f1e151]
            - paragraph [ref=f1e152]: Reception command center linked to registration, OPD, ER, billing, stores and visitor workflows
        - generic [ref=f1e153]:
          - tablist [ref=f1e154]:
            - tab "Scan & Share" [ref=f1e155] [cursor=pointer]
            - tab "Queue Dashboard" [ref=f1e162] [cursor=pointer]
            - tab "Visitor Management" [selected] [ref=f1e170] [cursor=pointer]
            - tab "Gate check" [ref=f1e176] [cursor=pointer]
            - tab "Queue Configuration" [ref=f1e184] [cursor=pointer]
            - tab "Enquiry Desk" [ref=f1e190] [cursor=pointer]
            - tab "Visitor Analytics" [ref=f1e195] [cursor=pointer]
            - tab "Queue Metrics" [ref=f1e202] [cursor=pointer]
          - tabpanel "Visitor Management" [ref=f1e210]:
            - generic [ref=f1e211]:
              - generic [ref=f1e212]:
                - generic [ref=f1e213]:
                  - paragraph [ref=f1e214]: Visitor Registrations
                  - generic [ref=f1e215]:
                    - button "Visitor register" [ref=f1e216] [cursor=pointer]
                    - button "Register Visitor" [ref=f1e224] [cursor=pointer]
                - table [ref=f1e231]:
                  - rowgroup [ref=f1e232]:
                    - row [ref=f1e233]:
                      - columnheader "Name" [ref=f1e234]
                      - columnheader "Phone" [ref=f1e236]
                      - columnheader "Category" [ref=f1e238]
                      - columnheader "ID Type" [ref=f1e240]
                      - columnheader "Purpose" [ref=f1e242]
                      - columnheader "Registered" [ref=f1e244]
                      - columnheader [ref=f1e246]
                  - rowgroup [ref=f1e247]:
                    - row [ref=f1e248]:
                      - cell "Visitor 5B231F" [ref=f1e249]
                      - cell "9000000003" [ref=f1e250]
                      - cell "General" [ref=f1e251]
                      - cell "—" [ref=f1e259]
                      - cell "—" [ref=f1e260]
                      - cell "12/21/2026, 9:13:59 AM" [ref=f1e261]
                      - cell [ref=f1e262]:
                        - button "Issue Pass" [ref=f1e263] [cursor=pointer]
                    - row [ref=f1e269]:
                      - cell "Visitor F1CF73" [ref=f1e270]
                      - cell "9000000003" [ref=f1e271]
                      - cell "General" [ref=f1e272]
                      - cell "—" [ref=f1e280]
                      - cell "—" [ref=f1e281]
                      - cell "12/21/2026, 9:13:22 AM" [ref=f1e282]
                      - cell [ref=f1e283]:
                        - button "Issue Pass" [ref=f1e284] [cursor=pointer]
              - generic [ref=f1e290]:
                - paragraph [ref=f1e292]: Visitor Passes (2 active)
                - table [ref=f1e295]:
                  - rowgroup [ref=f1e296]:
                    - row [ref=f1e297]:
                      - 'columnheader "Pass #" [ref=f1e298]'
                      - columnheader "Status" [ref=f1e300]
                      - columnheader "Valid From" [ref=f1e302]
                      - columnheader "Valid Until" [ref=f1e304]
                      - columnheader "Bed" [ref=f1e306]
                      - columnheader [ref=f1e308]
                  - rowgroup [ref=f1e309]:
                    - row [ref=f1e310]:
                      - cell "VP-202612210914-8f2224" [ref=f1e311]
                      - cell "Active" [ref=f1e312]
                      - cell "12/21/2026, 9:14:01 AM" [ref=f1e320]
                      - cell "12/21/2026, 11:14:01 AM" [ref=f1e321]
                      - cell "—" [ref=f1e322]
                      - cell [ref=f1e323]:
                        - generic [ref=f1e324]:
                          - button "Print pass" [active] [ref=f1e325] [cursor=pointer]
                          - button "Check In" [ref=f1e331] [cursor=pointer]
                          - button "Check Out" [ref=f1e335] [cursor=pointer]
                          - button "Revoke" [ref=f1e340] [cursor=pointer]
                    - row [ref=f1e345]:
                      - cell "VP-202612210913-3af68d" [ref=f1e346]
                      - cell "Active" [ref=f1e347]
                      - cell "12/21/2026, 9:13:24 AM" [ref=f1e355]
                      - cell "12/21/2026, 11:13:24 AM" [ref=f1e356]
                      - cell "—" [ref=f1e357]
                      - cell [ref=f1e358]:
                        - generic [ref=f1e359]:
                          - button "Print pass" [ref=f1e360] [cursor=pointer]
                          - button "Check In" [ref=f1e366] [cursor=pointer]
                          - button "Check Out" [ref=f1e370] [cursor=pointer]
                          - button "Revoke" [ref=f1e375] [cursor=pointer]
  - generic:
    - tooltip "Print pass"
```

# Test source

```ts
  1  | /**
  2  |  * A visitor pass from desk to gate: front office registers the visitor and
  3  |  * issues a pass, prints it with its QR, and the security guard scans the
  4  |  * pass number at the gate — valid while it stands, "Not valid" once revoked.
  5  |  */
  6  | import { api } from "../helpers/api";
  7  | import { expect, test } from "./support/world";
  8  | 
  9  | test("a pass issued at the desk is checked at the gate until it is revoked", async ({
  10 |   hospital,
  11 | }) => {
  12 |   const suffix = crypto.randomUUID().slice(0, 6).toUpperCase();
  13 |   const visitor = `Visitor ${suffix}`;
  14 | 
  15 |   const { page: desk } = await hospital.newStaff("front_office_staff", `Desk ${suffix}`);
  16 |   await desk.goto("/front-office#visitors");
  17 |   await desk.getByRole("button", { name: "Register Visitor" }).click();
  18 |   await desk.getByLabel("Visitor Name").fill(visitor);
  19 |   await desk.getByLabel("Phone").fill("9000000003");
  20 |   await desk.getByLabel("Relationship").fill("Daughter");
  21 |   await desk.getByRole("button", { name: "Register", exact: true }).click();
  22 |   const row = desk.getByRole("row", { name: new RegExp(visitor) });
  23 |   await row.getByRole("button", { name: "Issue Pass" }).click();
  24 |   await desk.getByRole("button", { name: "Issue Pass", exact: true }).last().click();
  25 | 
  26 |   // This visitor's own pass: the list also holds every earlier run's.
  27 |   const passNumberOf = async () => {
  28 |     const visitors = await api<Array<{ id: string; visitor_name: string }>>(
  29 |       hospital.admin,
  30 |       "GET",
  31 |       "/api/front-office/visitors",
  32 |     );
  33 |     const mine = visitors.find((v) => v.visitor_name === visitor);
  34 |     if (!mine) return "";
  35 |     const passes = await api<Array<{ pass_number: string }>>(
  36 |       hospital.admin,
  37 |       "GET",
  38 |       `/api/front-office/passes?registration_id=${mine.id}`,
  39 |     );
  40 |     return passes[0]?.pass_number ?? "";
  41 |   };
  42 |   await expect.poll(passNumberOf).toMatch(/^VP-/);
  43 |   const passNumber = await passNumberOf();
  44 |   const passRow = desk.getByRole("row", { name: new RegExp(passNumber) });
  45 |   await expect(passRow).toBeVisible();
  46 | 
  47 |   await passRow.getByRole("button", { name: "Print pass" }).click();
  48 |   const dialog = desk.getByRole("dialog", { name: "Print pass" });
  49 |   await expect(dialog.getByAltText(`QR code for pass ${passNumber}`)).toBeVisible();
  50 |   await expect(dialog.getByText(visitor)).toBeVisible();
  51 |   await desk.keyboard.press("Escape");
  52 |   await expect(dialog).toBeHidden();
  53 | 
  54 |   const { page: gate } = await hospital.newStaff("security_guard", `Guard ${suffix}`);
  55 |   await gate.goto("/front-office#gate");
  56 |   const check = async () => {
> 57 |     await gate.getByTestId("gate-pass-code").fill(passNumber);
     |                                              ^ Error: locator.fill: Target page, context or browser has been closed
  58 |     await gate.getByRole("button", { name: "Check pass" }).click();
  59 |   };
  60 |   await check();
  61 |   await expect(gate.getByTestId("gate-result")).toContainText("Valid — let in");
  62 |   await expect(gate.getByTestId("gate-result")).toContainText(visitor);
  63 | 
  64 |   await passRow.getByRole("button", { name: "Revoke" }).click();
  65 |   await check();
  66 |   await expect(gate.getByTestId("gate-result")).toContainText("Not valid");
  67 |   await expect(gate.getByTestId("gate-result")).toContainText("revoked");
  68 | });
  69 | 
```