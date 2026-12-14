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
Error: expect(locator).toBeHidden() failed

Locator:  getByRole('dialog', { name: 'Collect payment' })
Expected: hidden
Received: visible

Call log:
  - Expect "toBeHidden" getByRole('dialog', { name: 'Collect payment' }) with timeout 10000ms
  - waiting for getByRole('dialog', { name: 'Collect payment' })
    11 × locator resolved to <section role="dialog" tabindex="-1" aria-modal="true" data-with-border="true" data-modal-content="true" aria-describedby="mantine-z7grvr8tu-body" aria-labelledby="mantine-z7grvr8tu-title" class="m_fd1ab0aa m_54c44539 mantine-Modal-content m_1b7284a3 mantine-Paper-root">…</section>
       - unexpected value "visible"
  - Target page, context or browser has been closed

```

```yaml
- dialog "Collect payment":
  - banner
  - text: Amount (due ₹36.00)
  - textbox "Amount (due ₹36.00)": ₹36
  - text: Way of paying
  - radiogroup "Way of paying"
  - text: Cash handed over
  - textbox "Cash handed over": ₹50
  - button "Exact"
  - button "₹500.00"
  - button "₹2,000.00"
  - paragraph: Change due
  - paragraph: ₹14.00
  - button "Add another way" [disabled]
  - paragraph: Remaining ₹36.00
  - button "Collect ₹36.00" [disabled]
  - paragraph: Enter collects · Shift+Enter takes ₹36.00 in cash
```

# Test source

```ts
  52  |     batch_tracking_required: true,
  53  |   });
  54  |   await api(admin, "POST", "/api/pharmacy/batches", {
  55  |     catalog_item_id: drug.id,
  56  |     batch_number: batchNumber,
  57  |     expiry_date: nextYear(),
  58  |     quantity_received: opts.quantity,
  59  |     selling_rate: opts.price,
  60  |   });
  61  |   return { id: drug.id, name, batchNumber, stamp };
  62  | }
  63  | 
  64  | export async function openCounter(page: Page) {
  65  |   await page.goto("/pharmacy");
  66  |   await page.getByRole("tab", { name: "POS Counter" }).click();
  67  | }
  68  | 
  69  | /** Search, pick with the keyboard, and land back in the search box. */
  70  | export async function addByKeyboard(page: Page, drug: Received) {
  71  |   const search = page.getByRole("textbox", { name: "Add medicine" });
  72  |   await search.fill(drug.stamp);
  73  |   await expect(page.getByRole("option", { name: new RegExp(drug.name) })).toBeVisible();
  74  |   await search.press("ArrowDown");
  75  |   await search.press("Enter");
  76  |   await expect(search).toHaveValue("");
  77  |   await expect(search).toBeFocused();
  78  | }
  79  | 
  80  | /**
  81  |  * A counter of the test's own. Counters share a business day across every
  82  |  * cashier on them, so a shared one can be closed — or hold another suite's
  83  |  * open drawer — under a test that only meant to sell.
  84  |  */
  85  | export async function newCounter(admin: AuthContext): Promise<string> {
  86  |   const tag = `${Date.now().toString(36)}${Math.floor(Math.random() * 1000)}`;
  87  |   const name = `E2E counter ${tag}`;
  88  |   await api(admin, "POST", "/api/procurement/store-locations", {
  89  |     code: `E2E-CTR-${tag}`,
  90  |     name,
  91  |     location_type: "pharmacy",
  92  |   });
  93  |   return name;
  94  | }
  95  | 
  96  | /** Cash goes into a drawer: open one from the counter. */
  97  | export async function openDrawer(page: Page, counter: string) {
  98  |   const strip = page.getByTestId("counter-drawer");
  99  |   await expect(strip).toContainText("No cash drawer is open");
  100 |   await strip.getByRole("button", { name: "Open drawer" }).click();
  101 |   const dialog = page.getByRole("dialog", { name: "Open cash drawer" });
  102 |   await dialog.getByRole("combobox", { name: "Pharmacy location" }).click();
  103 |   await page.getByRole("option", { name: new RegExp(`^${counter}`) }).click();
  104 |   await dialog.getByRole("textbox", { name: "Opening float (₹)" }).fill("500");
  105 |   await dialog.getByRole("button", { name: "Open", exact: true }).click();
  106 |   await expect(strip).toContainText("Drawer open since");
  107 | }
  108 | 
  109 | /**
  110 |  * Three tablets at MRP ₹12. MRP includes GST, so the bill is ₹36.00 — never
  111 |  * ₹37.80 with 5% added on top. Paid ₹50 cash: ₹14.00 back.
  112 |  */
  113 | export async function setThreeAndOpenPayment(page: Page, drug: Received) {
  114 |   const takePayment = page.getByRole("button", { name: "Take payment" });
  115 |   const quantity = page.getByRole("textbox", { name: `Quantity of ${drug.name}` });
  116 |   await quantity.fill("31");
  117 |   await expect(
  118 |     page.getByText(`Only 30 of ${drug.name} in stock — lower the quantity.`),
  119 |   ).toBeVisible();
  120 |   await expect(takePayment).toBeDisabled();
  121 | 
  122 |   await quantity.fill("3");
  123 |   await expect(page.getByTestId("pos-total")).toContainText("36.00");
  124 |   await expect(page.getByText(/incl\. GST ₹1\.71/)).toBeVisible();
  125 |   await expect(takePayment).toBeEnabled();
  126 |   // Enter from the basket goes straight to payment.
  127 |   await quantity.press("Enter");
  128 | 
  129 |   const dialog = page.getByRole("dialog", { name: "Collect payment" });
  130 |   await expect(dialog).toBeVisible();
  131 |   // Counter tenders only — a gateway order needs a record the sale is not yet.
  132 |   await expect(dialog.getByRole("radio", { name: /Online/ })).toHaveCount(0);
  133 |   return dialog;
  134 | }
  135 | 
  136 | /** The sale went through: its number, the change, focus back on the search. */
  137 | export async function expectSaleDone(page: Page, change: string) {
  138 |   const done = page.getByRole("alert").filter({ hasText: /Sale PH-SALE-\w+ recorded/ });
  139 |   await expect(done).toBeVisible();
  140 |   await expect(done).toContainText("change due");
  141 |   await expect(done).toContainText(change);
  142 |   await expect(page.getByRole("textbox", { name: "Add medicine" })).toBeFocused();
  143 |   return done;
  144 | }
  145 | 
  146 | export async function payCashForThree(page: Page, drug: Received) {
  147 |   const dialog = await setThreeAndOpenPayment(page, drug);
  148 |   await dialog.getByRole("radio", { name: /Cash/ }).click();
  149 |   await dialog.getByRole("textbox", { name: "Cash handed over" }).fill("50");
  150 |   await expect(dialog.getByTestId("cash-change")).toHaveText("₹14.00");
  151 |   await dialog.getByRole("button", { name: "Collect ₹36.00" }).click();
> 152 |   await expect(dialog).toBeHidden();
      |                        ^ Error: expect(locator).toBeHidden() failed
  153 |   return expectSaleDone(page, "14.00");
  154 | }
  155 | 
```