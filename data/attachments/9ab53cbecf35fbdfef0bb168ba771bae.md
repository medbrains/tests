# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-pos-counter.spec.ts >> a Schedule H drug sells against the prescription the customer brings; Schedule X never sells at the counter
- Location: e2e/journeys/pharmacy-pos-counter.spec.ts:65:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByRole('option', { name: /Counter Telmisartan my1bkmse646/ })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByRole('option', { name: /Counter Telmisartan my1bkmse646/ }) with timeout 10000ms
  - waiting for getByRole('option', { name: /Counter Telmisartan my1bkmse646/ })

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
  - paragraph: E2E Pharmacist my1b71vv
  - paragraph: pharmacist
- navigation:
  - heading "Pharmacy" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Pharmacy Add to favourites":
    - /url: /pharmacy
    - text: Pharmacy
    - button "Add to favourites":
      - img
  - link "Ward Stock Add to favourites":
    - /url: /ward-stock
    - img
    - text: Ward Stock
    - button "Add to favourites":
      - img
  - link "Pharmacy Finance Add to favourites":
    - /url: /pharmacy/finance
    - text: Pharmacy Finance
    - button "Add to favourites":
      - img
  - link "Fulfilment Queue Add to favourites":
    - /url: /pharmacy/fulfilment
    - text: Fulfilment Queue
    - button "Add to favourites":
      - img
  - link "Home Deliveries Add to favourites":
    - /url: /pharmacy/deliveries
    - text: Home Deliveries
    - button "Add to favourites":
      - img
  - link "Online orders Add to favourites":
    - /url: /pharmacy/online-orders
    - text: Online orders
    - button "Add to favourites":
      - img
  - link "H1 register Add to favourites":
    - /url: /pharmacy/h1-register
    - text: H1 register
    - button "Add to favourites":
      - img
  - link "Returns quarantine Add to favourites":
    - /url: /pharmacy/quarantine
    - text: Returns quarantine
    - button "Add to favourites":
      - img
  - link "NPPA ceilings Add to favourites":
    - /url: /pharmacy/nppa-ceilings
    - text: NPPA ceilings
    - button "Add to favourites":
      - img
  - link "Collection Counter Add to favourites":
    - /url: /pharmacy/dispatch
    - text: Collection Counter
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · d1567a4 · Dec 24, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Pharmacy
  - heading "Pharmacy" [level=1]
  - paragraph: Drug inventory & dispensing
  - tablist:
    - tab "Rx Queue":
      - img
      - text: Rx Queue
    - tab "POS Counter" [selected]:
      - img
      - text: POS Counter
    - tab "Orders"
    - tab "Drug Catalog"
    - tab "Stock"
    - tab "NDPS Register"
  - button "More (5)"
  - button "1 Select Rx"
  - button "2 Safety & FEFO Check"
  - button "3 Dispense & Label"
  - button "4 Bill & Handover"
  - button "Drug Interactions":
    - img
    - text: Drug Interactions
  - button "Formulary Check":
    - img
    - text: Formulary Check
  - paragraph: FEFO · LIVE
  - tabpanel "POS Counter":
    - 'alert "Return policy: tell the customer"':
      - img
      - text: "Return policy: tell the customer"
      - paragraph: Returns within 15 days for a wrong, damaged, short-dated or excess medicine; refunds go back to how you paid. A returned medicine goes back on the shelf only if its pack is sealed, in date and was never refrigerated or controlled; anything else is destroyed safely. Complaints are acknowledged within 48 hours and resolved within 30 days.
    - paragraph: Sales Today
    - paragraph: "1"
    - paragraph: Revenue
    - paragraph: ₹36.00
    - paragraph: Cash
    - paragraph: ₹36.00
    - paragraph: Card/UPI
    - paragraph: ₹0.00
    - paragraph: New Sale
    - alert:
      - img
      - paragraph: No cash drawer is open. UPI and card work; cash needs a drawer.
      - button "Open drawer"
    - alert:
      - img
      - text: Walk-in sale stays in Pharmacy POS until a registered patient is selected.
    - text: Add medicine
    - img
    - textbox "Add medicine":
      - /placeholder: Search by drug name, generic name, or code...
      - text: my1bkmse646
    - text: Registered patient
    - img
    - textbox "Registered patient":
      - /placeholder: Name, UHID or phone
    - text: Customer
    - textbox "Customer"
    - text: Phone
    - textbox "Phone"
    - paragraph: Subtotal ₹0.00 · incl. GST ₹0.00
    - heading "₹0.00" [level=2]
    - button "Take payment" [disabled]:
      - img
      - text: Take payment
    - paragraph: Add a medicine to start the sale.
    - text: Return against a receipt
    - textbox "Return against a receipt":
      - /placeholder: Receipt or sale number
    - button "Find sale":
      - img
      - text: Find sale
    - paragraph: Today's Sales
    - img
    - textbox "Search table":
      - /placeholder: Search sales
    - combobox "Payment"
    - img
    - button "Export CSV":
      - img
    - separator
    - table:
      - rowgroup:
        - 'row "Sort by Sale # Customer Sort by Total Payment Billing Status Sort by Time Actions"':
          - 'columnheader "Sort by Sale #"':
            - 'button "Sort by Sale #"': "Sale #"
          - columnheader "Customer"
          - columnheader "Sort by Total":
            - button "Sort by Total": Total
          - columnheader "Payment"
          - columnheader "Billing"
          - columnheader "Status"
          - columnheader "Sort by Time":
            - button "Sort by Time": Time
          - columnheader "Actions"
      - rowgroup:
        - row "PH-SALE-2b07af42 Walk-in ₹36.00 cash POS only completed 8:47:10 AM Return POS sale items Cancel POS sale":
          - cell "PH-SALE-2b07af42":
            - paragraph: PH-SALE-2b07af42
          - cell "Walk-in":
            - paragraph: Walk-in
          - cell "₹36.00":
            - paragraph: ₹36.00
          - cell "cash"
          - cell "POS only"
          - cell "completed"
          - cell "8:47:10 AM":
            - paragraph: 8:47:10 AM
          - cell "Return POS sale items Cancel POS sale":
            - button "Return POS sale items":
              - img
            - button "Cancel POS sale":
              - img
```

# Test source

```ts
  1   | /**
  2   |  * The pharmacy counter, as a cashier works it — shared by the counter, return
  3   |  * and day-close journeys.
  4   |  */
  5   | import type { Page } from "@playwright/test";
  6   | import type { AuthContext } from "../../helpers/api";
  7   | import { api } from "../../helpers/api";
  8   | import { expect } from "./world";
  9   | 
  10  | /** The sheet prints itself and closes on load; keep it open to read it. */
  11  | export async function keepSheetsOpen(page: Page) {
  12  |   await page.context().addInitScript(() => {
  13  |     window.print = () => undefined;
  14  |     window.close = () => undefined;
  15  |   });
  16  | }
  17  | 
  18  | export function nextYear(): string {
  19  |   const date = new Date();
  20  |   date.setFullYear(date.getFullYear() + 1);
  21  |   return date.toISOString().slice(0, 10);
  22  | }
  23  | 
  24  | export interface Received {
  25  |   id: string;
  26  |   name: string;
  27  |   batchNumber: string;
  28  |   stamp: string;
  29  | }
  30  | 
  31  | /** A new medicine and a batch of it, received the way stock intake posts it. */
  32  | export async function receiveStock(
  33  |   admin: AuthContext,
  34  |   opts: { generic: string; schedule: string; price: number; quantity: number },
  35  | ): Promise<Received> {
  36  |   const stamp = `${Date.now().toString(36)}${Math.floor(Math.random() * 1000)}`;
  37  |   const name = `Counter ${opts.generic} ${stamp}`;
  38  |   const batchNumber = `POS-${stamp}`;
  39  |   const drug = await api<{ id: string }>(admin, "POST", "/api/pharmacy/catalog", {
  40  |     code: `E2E-POS-${stamp}`,
  41  |     name,
  42  |     generic_name: opts.generic,
  43  |     unit: "tablet",
  44  |     base_price: opts.price,
  45  |     tax_percent: 5,
  46  |     current_stock: 0,
  47  |     reorder_level: 5,
  48  |     drug_schedule: opts.schedule,
  49  |     is_controlled: false,
  50  |     formulary_status: "approved",
  51  |     is_lasa: false,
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
> 73  |   await expect(page.getByRole("option", { name: new RegExp(drug.name) })).toBeVisible();
      |                                                                           ^ Error: expect(locator).toBeVisible() failed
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
  152 |   await expect(dialog).toBeHidden();
  153 |   return expectSaleDone(page, "14.00");
  154 | }
  155 | 
```