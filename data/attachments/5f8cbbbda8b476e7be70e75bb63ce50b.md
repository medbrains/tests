# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-pos-counter.spec.ts >> a counter bill is split: part on card, the rest in cash with change
- Location: e2e/journeys/pharmacy-pos-counter.spec.ts:104:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: browserContext.waitForEvent: Target page, context or browser has been closed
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
          - generic [ref=f1e58]: C
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: Counter Pharmacist
            - paragraph [ref=f1e62]: pharmacist
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Pharmacy" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - generic [ref=f1e83]:
        - link [ref=f1e84] [cursor=pointer]:
          - /url: /pharmacy
          - generic [aria-hidden] [ref=f1e87]: Rx
          - generic [ref=f1e88]: Pharmacy
          - button "Add to favourites" [ref=f1e90]
        - link [ref=f1e94] [cursor=pointer]:
          - /url: /ward-stock
          - generic [ref=f1e101]: Ward Stock
          - button "Add to favourites" [ref=f1e103]
        - link [ref=f1e107] [cursor=pointer]:
          - /url: /pharmacy/finance
          - generic [aria-hidden] [ref=f1e110]: PhF
          - generic [ref=f1e111]: Pharmacy Finance
          - button "Add to favourites" [ref=f1e113]
        - link [ref=f1e117] [cursor=pointer]:
          - /url: /pharmacy/fulfilment
          - generic [aria-hidden] [ref=f1e120]: Pck
          - generic [ref=f1e121]: Fulfilment Queue
          - button "Add to favourites" [ref=f1e123]
        - link [ref=f1e127] [cursor=pointer]:
          - /url: /pharmacy/deliveries
          - generic [aria-hidden] [ref=f1e130]: Del
          - generic [ref=f1e131]: Home Deliveries
          - button "Add to favourites" [ref=f1e133]
        - link [ref=f1e137] [cursor=pointer]:
          - /url: /pharmacy/online-orders
          - generic [aria-hidden] [ref=f1e140]: Onl
          - generic [ref=f1e141]: Online orders
          - button "Add to favourites" [ref=f1e143]
        - link [ref=f1e147] [cursor=pointer]:
          - /url: /pharmacy/h1-register
          - generic [aria-hidden] [ref=f1e150]: H1
          - generic [ref=f1e151]: H1 register
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /pharmacy/quarantine
          - generic [aria-hidden] [ref=f1e160]: Qtn
          - generic [ref=f1e161]: Returns quarantine
          - button "Add to favourites" [ref=f1e163]
        - link [ref=f1e167] [cursor=pointer]:
          - /url: /pharmacy/nppa-ceilings
          - generic [aria-hidden] [ref=f1e170]: NPPA
          - generic [ref=f1e171]: NPPA ceilings
          - button "Add to favourites" [ref=f1e173]
        - link [ref=f1e177] [cursor=pointer]:
          - /url: /pharmacy/dispatch
          - generic [aria-hidden] [ref=f1e180]: Col
          - generic [ref=f1e181]: Collection Counter
          - button "Add to favourites" [ref=f1e183]
    - generic [ref=f1e187]:
      - separator
      - button "Collapse" [ref=f1e189] [cursor=pointer]:
        - paragraph [ref=f1e194]: Collapse
      - paragraph [ref=f1e196]: v3.36.1 · db73ce2 · Dec 14, 2026
  - main [ref=f1e197]:
    - navigation "Breadcrumb" [ref=f1e199]:
      - list [ref=f1e200]:
        - listitem [ref=f1e201]:
          - generic [ref=f1e202]: Pharmacy
    - generic [ref=f1e204]:
      - generic [ref=f1e207]:
        - generic [aria-hidden] [ref=f1e208]: Rx
        - generic [ref=f1e209]:
          - heading "Pharmacy" [level=1] [ref=f1e210]
          - paragraph [ref=f1e211]: Drug inventory & dispensing
      - generic [ref=f1e212]:
        - generic [ref=f1e213]:
          - tablist [ref=f1e214]:
            - tab "Rx Queue" [ref=f1e215] [cursor=pointer]
            - tab "POS Counter" [selected] [ref=f1e222] [cursor=pointer]
            - tab "Orders" [ref=f1e229] [cursor=pointer]
            - tab "Drug Catalog" [ref=f1e231] [cursor=pointer]
            - tab "Stock" [ref=f1e233] [cursor=pointer]
            - tab "NDPS Register" [ref=f1e235] [cursor=pointer]
          - button "More (5)" [ref=f1e238] [cursor=pointer]
        - generic "Pharmacy dispensing workflow" [ref=f1e244]:
          - generic [ref=f1e245]:
            - button "1 Select Rx" [ref=f1e247] [cursor=pointer]:
              - generic [ref=f1e248]: "1"
              - generic [ref=f1e249]: Select Rx
            - button "2 Safety & FEFO Check" [ref=f1e253] [cursor=pointer]:
              - generic [ref=f1e254]: "2"
              - generic [ref=f1e255]: Safety & FEFO Check
            - button "3 Dispense & Label" [ref=f1e259] [cursor=pointer]:
              - generic [ref=f1e260]: "3"
              - generic [ref=f1e261]: Dispense & Label
            - button "4 Bill & Handover" [ref=f1e265] [cursor=pointer]:
              - generic [ref=f1e266]: "4"
              - generic [ref=f1e267]: Bill & Handover
          - generic [ref=f1e268]:
            - button "Drug Interactions" [ref=f1e269] [cursor=pointer]
            - button "Formulary Check" [ref=f1e275] [cursor=pointer]
            - paragraph [ref=f1e284]: FEFO · LIVE
        - tabpanel "POS Counter" [ref=f1e285]:
          - generic [ref=f1e286]:
            - 'alert "Return policy: tell the customer" [ref=f1e287]':
              - generic [ref=f1e293]:
                - generic [ref=f1e294]: "Return policy: tell the customer"
                - paragraph [ref=f1e297]: Returns within 15 days for a wrong, damaged, short-dated or excess medicine; refunds go back to how you paid. A returned medicine goes back on the shelf only if its pack is sealed, in date and was never refrigerated or controlled; anything else is destroyed safely. Complaints are acknowledged within 48 hours and resolved within 30 days.
            - generic [ref=f1e298]:
              - generic [ref=f1e299]:
                - paragraph [ref=f1e300]: Sales Today
                - paragraph [ref=f1e301]: "2"
              - generic [ref=f1e302]:
                - paragraph [ref=f1e303]: Revenue
                - paragraph [ref=f1e304]: ₹72.00
              - generic [ref=f1e305]:
                - paragraph [ref=f1e306]: Cash
                - paragraph [ref=f1e307]: ₹36.00
              - generic [ref=f1e308]:
                - paragraph [ref=f1e309]: Card/UPI
                - paragraph [ref=f1e310]: ₹0.00
            - generic [ref=f1e312]:
              - paragraph [ref=f1e313]: New Sale
              - generic [ref=f1e314]:
                - paragraph [ref=f1e315]: Drawer open since 5:16:51 PM · float ₹500.00
                - button "Close drawer and cash up" [ref=f1e320] [cursor=pointer]
              - alert "Sale PH-SALE-43cf759d recorded" [ref=f1e323]:
                - generic [ref=f1e329]:
                  - generic [ref=f1e330]: Sale PH-SALE-43cf759d recorded
                  - generic [ref=f1e333]:
                    - paragraph [ref=f1e334]: "Paid by mixed: ₹36.00 · change due ₹4.00"
                    - button "Print receipt" [ref=f1e336] [cursor=pointer]
              - alert [ref=f1e344]:
                - generic [ref=f1e345]: Walk-in sale stays in Pharmacy POS until a registered patient is selected.
              - generic [ref=f1e352]:
                - generic [ref=f1e353]:
                  - generic [ref=f1e354]: Add medicine
                  - textbox "Add medicine" [ref=f1e360]:
                    - /placeholder: Search by drug name, generic name, or code...
                - generic [ref=f1e361]:
                  - generic [ref=f1e362]: Registered patient
                  - textbox "Registered patient" [ref=f1e368]:
                    - /placeholder: Name, UHID or phone
                - generic [ref=f1e369]:
                  - generic [ref=f1e370]: Customer
                  - textbox "Customer" [ref=f1e372]
                - generic [ref=f1e373]:
                  - generic [ref=f1e374]: Phone
                  - textbox "Phone" [ref=f1e376]
              - generic [ref=f1e378]:
                - paragraph [ref=f1e379]: Subtotal ₹0.00 · incl. GST ₹0.00
                - heading "₹0.00" [level=2] [ref=f1e380]
                - button "Take payment" [disabled] [ref=f1e382]
                - paragraph [ref=f1e390]: Add a medicine to start the sale.
            - generic [ref=f1e391]:
              - generic [ref=f1e392]:
                - generic [ref=f1e393]: Return against a receipt
                - textbox "Return against a receipt" [ref=f1e395]:
                  - /placeholder: Receipt or sale number
              - button "Find sale" [ref=f1e396] [cursor=pointer]
            - paragraph [ref=f1e403]: Today's Sales
            - generic [ref=f1e404]:
              - generic [ref=f1e406]:
                - generic [ref=f1e407]:
                  - textbox "Search table" [ref=f1e414]:
                    - /placeholder: Search sales
                  - combobox "Payment" [ref=f1e417] [cursor=pointer]
                - button "Export CSV" [ref=f1e419] [cursor=pointer]
              - separator [ref=f1e424]
              - table [ref=f1e426]:
                - rowgroup [ref=f1e427]:
                  - row [ref=f1e428]:
                    - columnheader [ref=f1e429] [cursor=pointer]:
                      - 'button "Sort by Sale #" [ref=f1e430]':
                        - generic [ref=f1e431]: "Sale #"
                    - columnheader "Customer" [ref=f1e435]
                    - columnheader [ref=f1e437] [cursor=pointer]:
                      - button "Sort by Total" [ref=f1e438]:
                        - generic [ref=f1e439]: Total
                    - columnheader "Payment" [ref=f1e443]
                    - columnheader "Billing" [ref=f1e445]
                    - columnheader "Status" [ref=f1e447]
                    - columnheader [ref=f1e449] [cursor=pointer]:
                      - button "Sort by Time" [ref=f1e450]:
                        - generic [ref=f1e451]: Time
                    - columnheader "Actions" [ref=f1e455]
                - rowgroup [ref=f1e457]:
                  - row [ref=f1e458]:
                    - cell [ref=f1e459]:
                      - paragraph [ref=f1e460]: PH-SALE-43cf759d
                    - cell [ref=f1e461]:
                      - paragraph [ref=f1e463]: Walk-in
                    - cell [ref=f1e464]:
                      - paragraph [ref=f1e465]: ₹36.00
                    - cell "mixed" [ref=f1e466]
                    - cell "POS only" [ref=f1e469]
                    - cell "completed" [ref=f1e472]
                    - cell [ref=f1e476]:
                      - paragraph [ref=f1e477]: 5:16:56 PM
                    - cell [ref=f1e478]:
                      - generic [ref=f1e479]:
                        - button "Return POS sale items" [ref=f1e480] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e484] [cursor=pointer]
                  - row [ref=f1e489]:
                    - cell [ref=f1e490]:
                      - paragraph [ref=f1e491]: PH-SALE-94849668
                    - cell [ref=f1e492]:
                      - paragraph [ref=f1e494]: Walk-in
                    - cell [ref=f1e495]:
                      - paragraph [ref=f1e496]: ₹36.00
                    - cell "cash" [ref=f1e497]
                    - cell "POS only" [ref=f1e500]
                    - cell "completed" [ref=f1e503]
                    - cell [ref=f1e507]:
                      - paragraph [ref=f1e508]: 5:14:19 PM
                    - cell [ref=f1e509]:
                      - generic [ref=f1e510]:
                        - button "Return POS sale items" [ref=f1e511] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e515] [cursor=pointer]
```

# Test source

```ts
  1   | /**
  2   |  * A pharmacist sells stock that has just been received, at the counter, and
  3   |  * hands over a receipt.
  4   |  *
  5   |  * The counter used to grey its button out after a medicine was added: the
  6   |  * "Received" box defaulted to zero, so every priced basket was short, and it
  7   |  * said nothing about why. Tender now lives in the payment step billing uses,
  8   |  * and a held button always says what it is waiting for.
  9   |  */
  10  | import type { Page } from "@playwright/test";
  11  | import { createPatientApi } from "../helpers/journey-steps";
  12  | import {
  13  |   addByKeyboard,
  14  |   expectSaleDone,
  15  |   keepSheetsOpen,
  16  |   newCounter,
  17  |   openCounter,
  18  |   openDrawer,
  19  |   payCashForThree,
  20  |   type Received,
  21  |   receiveStock,
  22  |   setThreeAndOpenPayment,
  23  | } from "./support/pos-counter";
  24  | import { expect, test } from "./support/world";
  25  | 
  26  | async function expectReceipt(page: Page, done: ReturnType<Page["getByRole"]>, drug: Received) {
  27  |   const [sheet] = await Promise.all([
> 28  |     page.context().waitForEvent("page"),
      |                    ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
  29  |     done.getByRole("button", { name: "Print receipt" }).click(),
  30  |   ]);
  31  |   await sheet.waitForLoadState();
  32  |   await expect(sheet.getByRole("heading", { name: "Counter receipt" })).toBeVisible();
  33  |   await expect(sheet.getByText(drug.name)).toBeVisible();
  34  |   await expect(sheet.getByText(drug.batchNumber)).toBeVisible();
  35  | }
  36  | 
  37  | test("a walk-in buys freshly received stock for cash and gets a receipt", async ({
  38  |   hospital,
  39  | }) => {
  40  |   const drug = await receiveStock(hospital.admin, {
  41  |     generic: "Cetirizine",
  42  |     schedule: "OTC",
  43  |     price: 12,
  44  |     quantity: 30,
  45  |   });
  46  |   // Their own login: a cash drawer belongs to one cashier.
  47  |   const counter = await newCounter(hospital.admin);
  48  |   const { page } = await hospital.newStaff("pharmacist", "Counter Pharmacist");
  49  |   await keepSheetsOpen(page);
  50  |   await openCounter(page);
  51  | 
  52  |   const takePayment = page.getByRole("button", { name: "Take payment" });
  53  |   await expect(takePayment).toBeDisabled();
  54  |   await expect(page.getByText("Add a medicine to start the sale.")).toBeVisible();
  55  | 
  56  |   await openDrawer(page, counter);
  57  |   await addByKeyboard(page, drug);
  58  |   const row = page.getByRole("row").filter({ hasText: drug.name });
  59  |   await expect(row.getByRole("cell", { name: "30", exact: true })).toBeVisible();
  60  | 
  61  |   const done = await payCashForThree(page, drug);
  62  |   await expectReceipt(page, done, drug);
  63  | });
  64  | 
  65  | test("a Schedule H drug sells against the prescription the customer brings; Schedule X never sells at the counter", async ({
  66  |   hospital,
  67  | }) => {
  68  |   const h = await receiveStock(hospital.admin, {
  69  |     generic: "Telmisartan",
  70  |     schedule: "H",
  71  |     price: 8,
  72  |     quantity: 10,
  73  |   });
  74  |   const page = await hospital.as("pharmacist");
  75  |   await openCounter(page);
  76  |   await addByKeyboard(page, h);
  77  | 
  78  |   // Schedule H at the counter (#4865): the prescription's patient is recorded first.
  79  |   const takePayment = page.getByRole("button", { name: "Take payment" });
  80  |   await expect(takePayment).toBeDisabled();
  81  |   await expect(
  82  |     page.getByText(
  83  |       "Schedule H/H1: pick the patient, or enter their name and mobile from the prescription.",
  84  |     ),
  85  |   ).toBeVisible();
  86  |   await page.getByRole("textbox", { name: "Customer" }).fill("Walk In Customer");
  87  |   await page.getByRole("textbox", { name: "Phone" }).fill("9876501234");
  88  |   await expect(takePayment).toBeEnabled();
  89  | 
  90  |   // Schedule X is refused here and named, never greyed out.
  91  |   const x = await receiveStock(hospital.admin, {
  92  |     generic: "Buprenorphine",
  93  |     schedule: "X",
  94  |     price: 20,
  95  |     quantity: 5,
  96  |   });
  97  |   await addByKeyboard(page, x);
  98  |   await expect(takePayment).toBeDisabled();
  99  |   await expect(
  100 |     page.getByText(`${x.name} is Schedule X — dispense it against a prescription from the Rx queue.`),
  101 |   ).toBeVisible();
  102 | });
  103 | 
  104 | test("a counter bill is split: part on card, the rest in cash with change", async ({
  105 |   hospital,
  106 | }) => {
  107 |   const drug = await receiveStock(hospital.admin, {
  108 |     generic: "Montelukast",
  109 |     schedule: "OTC",
  110 |     price: 12,
  111 |     quantity: 30,
  112 |   });
  113 |   // Their own login: a cash drawer belongs to one cashier.
  114 |   const counter = await newCounter(hospital.admin);
  115 |   const { page } = await hospital.newStaff("pharmacist", "Counter Pharmacist");
  116 |   await keepSheetsOpen(page);
  117 |   await openCounter(page);
  118 |   await openDrawer(page, counter);
  119 |   await addByKeyboard(page, drug);
  120 |   const dialog = await setThreeAndOpenPayment(page, drug);
  121 | 
  122 |   // ₹20 on a standalone card machine: the amount, the card tile, the slip's approval code.
  123 |   const amount = dialog.getByRole("textbox", { name: /Amount/ });
  124 |   await amount.fill("20");
  125 |   await dialog.getByRole("radio", { name: /Card/ }).click();
  126 |   const addWay = dialog.getByRole("button", { name: "Add another way" });
  127 |   // A card part needs its approval code before it can be added.
  128 |   await expect(addWay).toBeDisabled();
```