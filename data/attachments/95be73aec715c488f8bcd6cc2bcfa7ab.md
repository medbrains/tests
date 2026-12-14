# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/lab-walk-in.spec.ts >> a walk-in with an outside prescription is booked and billed at the lab counter
- Location: e2e/journeys/lab-walk-in.spec.ts:48:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('alert').filter({ hasText: 'Bill raised ₹950.00 — collect at billing' })
Expected: visible
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('alert').filter({ hasText: 'Bill raised ₹950.00 — collect at billing' }) with timeout 10000ms
  - waiting for getByRole('alert').filter({ hasText: 'Bill raised ₹950.00 — collect at billing' })
  - Target page, context or browser has been closed

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Lab Technician mxnj2357
  - paragraph: lab technician
- navigation:
  - heading "Laboratory (LIS)" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Laboratory Add to favourites":
    - /url: /lab
    - text: Laboratory
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · db73ce2 · Dec 14, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Laboratory":
          - /url: /lab
      - listitem:
        - link "Orders":
          - /url: /lab/orders
      - listitem: New
  - alert "Bill raised ₹950.00":
    - img
    - text: Bill raised ₹950.00
    - paragraph: 2 tests are booked. Collect here; the sample is drawn once the bill is paid.
  - button "Collect ₹950.00":
    - img
    - text: Collect ₹950.00
  - button "Open the bill":
    - img
    - text: Open the bill
  - button "Open the order"
  - button "Next walk-in"
- dialog "Collect payment":
  - banner:
    - heading "Collect payment" [level=2]
    - button "Close":
      - img
  - paragraph: Velri Rakani
  - paragraph: UHID-00004
  - table "Bills in this collection":
    - rowgroup:
      - row "Bill Department Due":
        - columnheader "Bill"
        - columnheader "Department"
        - columnheader "Due"
    - rowgroup
  - alert "Nothing due":
    - img
    - text: Nothing due Nothing is due here.
  - button "Add another way" [disabled]:
    - img
    - text: Add another way
  - paragraph: Remaining ₹0.00
  - button "Collect ₹0.00" [disabled]
```

# Test source

```ts
  1   | /**
  2   |  * A patient walks up to the laboratory counter with an outside doctor's
  3   |  * prescription: no visit in this hospital, no doctor on its staff.
  4   |  *
  5   |  * The counter used to send them away — a lab order needed an OPD visit, the
  6   |  * patient search was closed to lab staff, and the test search ignored what
  7   |  * was typed. Now the lab technician registers the patient, books the tests
  8   |  * by the short names on the slip ("hemogram", "LFT"), records the outside
  9   |  * doctor, and the bill is raised for the billing desk in one step.
  10  |  */
  11  | import type { Page } from "@playwright/test";
  12  | import { api } from "../helpers/api";
  13  | import { expect, freshPerson, test } from "./support/world";
  14  | 
  15  | interface CatalogTest {
  16  |   id: string;
  17  |   code: string;
  18  |   name: string;
  19  |   price: string;
  20  | }
  21  | 
  22  | /** Registers the patient from the picker, the way the counter does. */
  23  | async function registerAtCounter(page: Page, person: ReturnType<typeof freshPerson>) {
  24  |   const patient = page.getByRole("textbox", { name: "Patient" });
  25  |   await patient.fill(`${person.firstName} ${person.lastName}`);
  26  |   await page.getByRole("button", { name: "Register new patient" }).click();
  27  |   const dialog = page.getByRole("dialog", { name: "Register new patient" });
  28  |   await dialog.getByRole("textbox", { name: "Phone" }).fill(person.phone);
  29  |   const born = new Date();
  30  |   born.setFullYear(born.getFullYear() - person.ageYears);
  31  |   await dialog.getByLabel("Date of birth").fill(born.toISOString().slice(0, 10));
  32  |   await dialog.getByLabel("Sex").click();
  33  |   await page.getByRole("option", { name: "Female" }).click();
  34  |   await dialog.getByRole("button", { name: "Register & select" }).click();
  35  |   await expect(dialog).toBeHidden();
  36  |   await expect(patient).toHaveValue(new RegExp(person.firstName));
  37  | }
  38  | 
  39  | /** Types what is on the slip and picks the catalogue test it should find. */
  40  | async function addTest(page: Page, typed: string, test: CatalogTest) {
  41  |   const search = page.getByRole("textbox", { name: "Add a test" });
  42  |   await search.fill(typed);
  43  |   await page.getByRole("option", { name: new RegExp(test.name) }).click();
  44  |   await expect(search).toHaveValue("");
  45  |   await expect(page.getByRole("row").filter({ hasText: test.name })).toBeVisible();
  46  | }
  47  | 
  48  | test("a walk-in with an outside prescription is booked and billed at the lab counter", async ({
  49  |   hospital,
  50  | }) => {
  51  |   const [cbc] = await api<CatalogTest[]>(hospital.admin, "GET", "/api/lab/catalog?search=CBC");
  52  |   const [lft] = await api<CatalogTest[]>(hospital.admin, "GET", "/api/lab/catalog?search=LFT");
  53  |   expect(cbc?.code).toBe("CBC");
  54  |   expect(lft?.code).toBe("PROF_LFT");
  55  |   if (!cbc || !lft) return;
  56  |   const total = (Number(cbc.price) + Number(lft.price)).toLocaleString("en-IN", {
  57  |     minimumFractionDigits: 2,
  58  |   });
  59  | 
  60  |   const page = await hospital.as("lab_technician");
  61  |   await page.goto("/lab/orders/new");
  62  |   await expect(page.getByRole("radio", { name: "Walk-in (no doctor's order here)" })).toBeChecked();
  63  | 
  64  |   const person = freshPerson();
  65  |   await registerAtCounter(page, person);
  66  | 
  67  |   // "hemogram" is not in the name "Complete Blood Count": it is a short name.
  68  |   await addTest(page, "hemogram", cbc);
  69  |   await addTest(page, "LFT", lft);
  70  |   await expect(page.getByRole("row").filter({ hasText: "Total" })).toContainText(total);
  71  | 
  72  |   // An outside doctor with no record yet: name and registration from the slip.
  73  |   await page.getByText("Outside doctor", { exact: true }).click();
  74  |   const doctor = `Dr. ${person.lastName} Outside`;
  75  |   await page.getByRole("textbox", { name: "Doctor's name" }).fill(doctor);
  76  |   await page.getByRole("textbox", { name: "Registration no." }).fill(`KMC-${person.phone.slice(-5)}`);
  77  | 
  78  |   await page.getByRole("button", { name: "Book tests and raise bill" }).click();
  79  | 
  80  |   // A lab technician does not take payment: the bill goes to the billing desk.
  81  |   await expect(
  82  |     page.getByRole("alert").filter({ hasText: `Bill raised ₹${total} — collect at billing` }),
> 83  |   ).toBeVisible();
      |     ^ Error: expect(locator).toBeVisible() failed
  84  |   await expect(page.getByText("2 tests are booked.")).toBeVisible();
  85  | 
  86  |   await page.getByRole("button", { name: "Open the order" }).click();
  87  |   await page.waitForURL(/\/lab\/orders\/[0-9a-f-]{36}$/);
  88  |   const orderId = page.url().split("/").pop() ?? "";
  89  |   const detail = await api<{ order: { encounter_id: string } }>(
  90  |     hospital.admin,
  91  |     "GET",
  92  |     `/api/lab/orders/${orderId}`,
  93  |   );
  94  |   const visit = await api<{ orders: Array<{ test_id: string }> }>(
  95  |     hospital.admin,
  96  |     "GET",
  97  |     `/api/lab/orders?encounter_id=${detail.order.encounter_id}`,
  98  |   );
  99  |   expect(visit.orders.map((o) => o.test_id).sort()).toEqual([cbc.id, lft.id].sort());
  100 | 
  101 |   // The outside doctor is now on file for the next slip from them.
  102 |   const onFile = await api<Array<{ name: string }>>(
  103 |     hospital.admin,
  104 |     "GET",
  105 |     "/api/lab/referral-doctors",
  106 |   );
  107 |   expect(onFile.some((d) => d.name === doctor)).toBe(true);
  108 | });
  109 | 
```