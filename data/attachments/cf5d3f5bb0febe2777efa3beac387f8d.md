# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/access-denied-request.spec.ts >> a refused user sees why, asks for access, and gets in once approved
- Location: e2e/journeys/access-denied-request.spec.ts:14:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('row').filter({ hasText: 'Yavel Yaanmo' }).getByRole('button', { name: 'Approve' })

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
          - generic [ref=f1e57]: "Y"
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Yavel Yaanmo
            - paragraph [ref=f1e61]: receptionist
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
          - /url: /camp
          - generic [aria-hidden] [ref=f1e119]: Cmp
          - generic [ref=f1e120]: Camp Management
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=f1e132]: UHI requests
          - button "Add to favourites" [ref=f1e134]
        - link [ref=f1e138] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=f1e145]: Marketing
          - button "Add to favourites" [ref=f1e147]
      - generic [ref=f1e151]:
        - separator [ref=f1e152]
        - button "Admin" [ref=f1e154] [cursor=pointer]:
          - generic [aria-hidden] [ref=f1e157]: Usr
    - generic [ref=f1e162]:
      - separator
      - button "Collapse" [ref=f1e164] [cursor=pointer]:
        - paragraph [ref=f1e169]: Collapse
      - paragraph [ref=f1e171]: v3.35.6 · 8f5c7a7 · Nov 30, 2026
  - main [ref=f1e172]:
    - navigation "Breadcrumb" [ref=f1e174]:
      - list [ref=f1e175]:
        - listitem [ref=f1e176]:
          - generic [ref=f1e177]: Forbidden
    - generic [ref=f1e180]:
      - paragraph [ref=f1e186]: 403 · access denied
      - heading "You don't have access to this page" [level=1] [ref=f1e187]
      - paragraph [ref=f1e188]: Signed in as Yavel Yaanmo (Receptionist). Your account does not include the permission this page needs. Nothing was opened or changed.
      - generic [ref=f1e189]:
        - paragraph [ref=f1e190]:
          - text: "Page:"
          - code [ref=f1e191]: /blood-bank
        - generic [ref=f1e193]:
          - paragraph [ref=f1e194]: Needs
          - generic [ref=f1e195]:
            - paragraph [ref=f1e196]: List Donors
            - paragraph [ref=f1e197]: blood_bank.donors.list
        - alert "Request waiting for review" [ref=f1e198]:
          - generic [ref=f1e204]:
            - generic [ref=f1e205]: Request waiting for review
            - generic [ref=f1e207]: You asked for this on 11/30/2026, 11:29:55 AM. Your administrators have been notified; the page opens once they approve it.
      - generic [ref=f1e208]:
        - button "Go back" [ref=f1e209] [cursor=pointer]
        - button "Go to dashboard" [ref=f1e216] [cursor=pointer]
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e224]
```

# Test source

```ts
  1  | /**
  2  |  * A receptionist follows a link to the blood bank, which their role does not
  3  |  * include. The guard used to drop them on the dashboard with no word of why.
  4  |  * Now the screen says which page refused and which permission it needs, they
  5  |  * ask for it from there, an administrator approves it on the review screen,
  6  |  * and the page opens. (That the approvers are notified is proven by
  7  |  * `iam_access_request_notify_test.rs`.) An address no screen answers says so.
  8  |  */
  9  | import { expect, freshPerson, test } from "./support/world";
  10 | 
  11 | const PAGE = "/blood-bank";
  12 | const NEEDED = "blood_bank.donors.list";
  13 | 
  14 | test("a refused user sees why, asks for access, and gets in once approved", async ({
  15 |   hospital,
  16 | }) => {
  17 |   const person = freshPerson();
  18 |   const name = `${person.firstName} ${person.lastName}`;
  19 |   const staff = await hospital.newStaff("receptionist", name);
  20 |   const page = staff.page;
  21 | 
  22 |   await page.goto(PAGE);
  23 |   await expect(page).toHaveURL(/\/forbidden$/);
  24 |   await expect(
  25 |     page.getByRole("heading", { name: "You don't have access to this page" }),
  26 |   ).toBeVisible();
  27 |   await expect(page.getByText(PAGE, { exact: true })).toBeVisible();
  28 |   await expect(page.getByText(NEEDED, { exact: true })).toBeVisible();
  29 | 
  30 |   await page.getByRole("button", { name: "Request access" }).click();
  31 |   const form = page.getByRole("form", { name: "Request access" });
  32 |   await form.getByRole("button", { name: "Send request" }).click();
  33 |   await expect(form.getByText(/Say what you need to do/)).toBeVisible();
  34 |   await form
  35 |     .getByRole("textbox", { name: "Why do you need it?" })
  36 |     .fill("Covering the blood bank desk this shift");
  37 |   await form.getByText("1 day").click();
  38 |   await form.getByRole("button", { name: "Send request" }).click();
  39 |   await expect(page.getByText("Request waiting for review")).toBeVisible();
  40 | 
  41 |   const admin = await hospital.asAdmin();
  42 |   await admin.goto("/admin/access-requests");
  43 |   const row = admin.getByRole("row").filter({ hasText: name });
> 44 |   await row.getByRole("button", { name: "Approve" }).click();
     |                                                      ^ Error: locator.click: Target page, context or browser has been closed
  45 |   await admin.getByRole("dialog").getByRole("button", { name: "Confirm" }).click();
  46 |   await expect(row).toBeHidden();
  47 | 
  48 |   // The approval bumps the permission version; the next load reads it.
  49 |   await page.goto(PAGE);
  50 |   await page.reload();
  51 |   await expect(page).toHaveURL(new RegExp(`${PAGE}$`));
  52 |   await expect(page.getByRole("heading", { name: "You don't have access to this page" })).toHaveCount(0);
  53 | });
  54 | 
  55 | test("an address no screen answers says so, inside the app", async ({ hospital }) => {
  56 |   const page = await hospital.as("receptionist");
  57 |   await page.goto("/no-such-module/42");
  58 |   await expect(
  59 |     page.getByRole("heading", { name: "There is no page at this address" }),
  60 |   ).toBeVisible();
  61 |   await expect(page.getByText("/no-such-module/42", { exact: true })).toBeVisible();
  62 |   await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  63 |   await page.getByRole("button", { name: "Go to dashboard" }).click();
  64 |   await expect(page).toHaveURL(/\/dashboard$/);
  65 | });
  66 | 
```