# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-return-dayclose.spec.ts >> a cashier cashes up, explains a short count, and closes the counter day
- Location: e2e/journeys/pharmacy-return-dayclose.spec.ts:89:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.goto: Target page, context or browser has been closed
Call log:
  - navigating to "http://localhost:5173/pharmacy/finance?tab=day-close", waiting until "load"

```

# Test source

```ts
  8   |  */
  9   | import type { Page } from "@playwright/test";
  10  | import {
  11  |   addByKeyboard,
  12  |   keepSheetsOpen,
  13  |   newCounter,
  14  |   openCounter,
  15  |   openDrawer,
  16  |   payCashForThree,
  17  |   receiveStock,
  18  | } from "./support/pos-counter";
  19  | import { expect, test } from "./support/world";
  20  | 
  21  | /**
  22  |  * A GST credit note number: the legal entity's receipt prefix, `C`, the
  23  |  * financial year's two digits and a five-digit sequence, in at most 16
  24  |  * characters (CGST Rules 2017, Rules 46(b) and 53(1A)): up to 8 + 1 + 2 + 5.
  25  |  */
  26  | const CREDIT_NOTE = /^Credit note (\S{0,8}C\d{2}\d{5})$/;
  27  | 
  28  | function saleNumber(text: string): string {
  29  |   return /PH-SALE-[\w-]+/.exec(text)?.[0] ?? "";
  30  | }
  31  | 
  32  | async function closeDrawer(page: Page, counted: string) {
  33  |   await page.getByRole("button", { name: "Close drawer and cash up" }).click();
  34  |   const dialog = page.getByRole("dialog", { name: "Close cash drawer" });
  35  |   await dialog.getByRole("textbox", { name: "Actual cash counted (₹)" }).fill(counted);
  36  |   await dialog.getByRole("button", { name: /Close/ }).last().click();
  37  |   await expect(dialog).toBeHidden();
  38  | }
  39  | 
  40  | test("a customer returns one strip against the receipt and is refunded on a credit note", async ({
  41  |   hospital,
  42  | }) => {
  43  |   const drug = await receiveStock(hospital.admin, {
  44  |     generic: "Fexofenadine",
  45  |     schedule: "OTC",
  46  |     price: 12,
  47  |     quantity: 30,
  48  |   });
  49  |   const counter = await newCounter(hospital.admin);
  50  |   const { page } = await hospital.newStaff("pharmacist", "Returns Pharmacist");
  51  |   await keepSheetsOpen(page);
  52  |   await openCounter(page);
  53  |   await openDrawer(page, counter);
  54  |   await addByKeyboard(page, drug);
  55  |   const done = await payCashForThree(page, drug);
  56  |   const number = saleNumber((await done.textContent()) ?? "");
  57  |   expect(number).not.toBe("");
  58  | 
  59  |   await page.getByRole("textbox", { name: "Return against a receipt" }).fill(number);
  60  |   await page.getByRole("button", { name: "Find sale" }).click();
  61  |   const dialog = page.getByRole("dialog", { name: new RegExp(`Return items · ${number}`) });
  62  |   await expect(dialog).toBeVisible();
  63  |   await expect(dialog.getByText(/Returns are open until/)).toBeVisible();
  64  | 
  65  |   const qty = dialog.getByRole("textbox", { name: `Quantity of ${drug.name} coming back` });
  66  |   await qty.fill("1");
  67  |   // An opened pack never goes back on the shelf: the cashier confirms the seal.
  68  |   await dialog.getByRole("checkbox", { name: "Seal unbroken (else quarantined)" }).check();
  69  |   await expect(dialog.getByText("Refund ₹12.00")).toBeVisible();
  70  |   await dialog.getByRole("button", { name: "Take return" }).click();
  71  |   await expect(dialog.getByText("Give the reason for the return.")).toBeVisible();
  72  |   await dialog.getByRole("textbox", { name: "Reason for the return" }).fill("Bought one too many");
  73  |   await dialog.getByRole("button", { name: "Take return" }).click();
  74  | 
  75  |   const note = page.getByRole("dialog", { name: CREDIT_NOTE });
  76  |   await expect(note.getByText("Refund ₹12.00")).toBeVisible();
  77  |   await expect(note.getByText("CASH: ₹12.00")).toBeVisible();
  78  |   await expect(note.getByText("Back to stock")).toBeVisible();
  79  |   await note.getByRole("button", { name: "Done" }).click();
  80  | 
  81  |   // The same sale now lets only two come back.
  82  |   await page.getByRole("textbox", { name: "Return against a receipt" }).fill(number);
  83  |   await page.getByRole("button", { name: "Find sale" }).click();
  84  |   const again = page.getByRole("dialog", { name: new RegExp(`Return items · ${number}`) });
  85  |   const line = again.getByRole("row").filter({ hasText: drug.name });
  86  |   await expect(line.getByRole("cell", { name: "2", exact: true })).toBeVisible();
  87  | });
  88  | 
  89  | test("a cashier cashes up, explains a short count, and closes the counter day", async ({
  90  |   hospital,
  91  | }) => {
  92  |   const counter = await newCounter(hospital.admin);
  93  |   const drug = await receiveStock(hospital.admin, {
  94  |     generic: "Levocetirizine",
  95  |     schedule: "OTC",
  96  |     price: 12,
  97  |     quantity: 30,
  98  |   });
  99  |   const { page } = await hospital.newStaff("pharmacist", "Closing Pharmacist");
  100 |   await keepSheetsOpen(page);
  101 |   await openCounter(page);
  102 |   await openDrawer(page, counter);
  103 |   await addByKeyboard(page, drug);
  104 |   await payCashForThree(page, drug);
  105 |   // ₹500 float + ₹36 of sales.
  106 |   await closeDrawer(page, "536");
  107 | 
> 108 |   await page.goto("/pharmacy/finance?tab=day-close");
      |              ^ Error: page.goto: Target page, context or browser has been closed
  109 |   await page.getByRole("textbox", { name: "Find a counter" }).fill(counter);
  110 |   const row = page.getByRole("row").filter({ hasText: counter });
  111 |   await expect(row.getByText("Not closed")).toBeVisible();
  112 |   await row.getByRole("button", { name: "Open day" }).click();
  113 |   const panel = page.getByRole("dialog", { name: new RegExp(counter) });
  114 |   await expect(panel.getByText("₹536.00").first()).toBeVisible();
  115 | 
  116 |   const count = (note: string, pieces: string) =>
  117 |     panel.getByRole("textbox", { name: `Number of ₹${note}`, exact: true }).fill(pieces);
  118 |   await count("500", "1");
  119 |   await expect(panel.getByTestId("day-variance")).toHaveText("Short by ₹36.00");
  120 |   await panel.getByRole("button", { name: "Close the day" }).click();
  121 |   await expect(panel.getByText("Say why the count differs")).toBeVisible();
  122 | 
  123 |   await count("20", "1");
  124 |   await count("10", "1");
  125 |   await count("5", "1");
  126 |   await expect(panel.getByTestId("day-variance")).toHaveText("Short by ₹1.00");
  127 |   await panel
  128 |     .getByRole("textbox", { name: "Why the count differs" })
  129 |     .fill("₹1 coin given as change twice");
  130 |   await panel.getByRole("button", { name: "Close the day" }).click();
  131 |   await expect(panel.getByText(/Closed ·/)).toBeVisible();
  132 |   await expect(panel.getByText(/Short by ₹1\.00: ₹1 coin given as change twice/)).toBeVisible();
  133 |   // The cashier who closed it cannot reopen it.
  134 |   await expect(panel.getByRole("button", { name: "Reopen day" })).toHaveCount(0);
  135 | 
  136 |   // A closed day takes no new drawer at that counter.
  137 |   await openCounter(page);
  138 |   await page.getByTestId("counter-drawer").getByRole("button", { name: "Open drawer" }).click();
  139 |   const open = page.getByRole("dialog", { name: "Open cash drawer" });
  140 |   await open.getByRole("combobox", { name: "Pharmacy location" }).click();
  141 |   await page.getByRole("option", { name: new RegExp(`^${counter}`) }).click();
  142 |   await open.getByRole("textbox", { name: "Opening float (₹)" }).fill("500");
  143 |   await open.getByRole("button", { name: "Open", exact: true }).click();
  144 |   await expect(page.getByText(/already closed at this counter/)).toBeVisible();
  145 | });
  146 | 
```