# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-pos-counter.spec.ts >> a registered patient is found at the counter and gets a GST bill
- Location: e2e/journeys/pharmacy-pos-counter.spec.ts:146:1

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
      - paragraph [ref=f1e196]: v3.36.1 · 9d0d3fe · Dec 23, 2026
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
                - paragraph [ref=f1e301]: "7"
              - generic [ref=f1e302]:
                - paragraph [ref=f1e303]: Revenue
                - paragraph [ref=f1e304]: ₹252.00
              - generic [ref=f1e305]:
                - paragraph [ref=f1e306]: Cash
                - paragraph [ref=f1e307]: ₹144.00
              - generic [ref=f1e308]:
                - paragraph [ref=f1e309]: Card/UPI
                - paragraph [ref=f1e310]: ₹0.00
            - generic [ref=f1e312]:
              - paragraph [ref=f1e313]: New Sale
              - generic [ref=f1e314]:
                - paragraph [ref=f1e315]: Drawer open since 8:51:53 AM · float ₹500.00
                - button "Close drawer and cash up" [ref=f1e320] [cursor=pointer]
              - alert "Sale PH-SALE-0ec402f4 recorded" [ref=f1e323]:
                - generic [ref=f1e329]:
                  - generic [ref=f1e330]: Sale PH-SALE-0ec402f4 recorded
                  - generic [ref=f1e333]:
                    - paragraph [ref=f1e334]: "Paid by cash: ₹36.00 · change due ₹14.00"
                    - generic [ref=f1e335]:
                      - button "Print receipt" [ref=f1e336] [cursor=pointer]
                      - button "Print GST bill" [ref=f1e344] [cursor=pointer]
              - alert [ref=f1e352]:
                - generic [ref=f1e353]: Walk-in sale stays in Pharmacy POS until a registered patient is selected.
              - generic [ref=f1e360]:
                - generic [ref=f1e361]:
                  - generic [ref=f1e362]: Add medicine
                  - textbox "Add medicine" [ref=f1e368]:
                    - /placeholder: Search by drug name, generic name, or code...
                - generic [ref=f1e369]:
                  - generic [ref=f1e370]: Registered patient
                  - textbox "Registered patient" [ref=f1e376]:
                    - /placeholder: Name, UHID or phone
                    - text: E2E1798015894355 Patient1798015894355 · UHID-00019 · 41y male
                - generic [ref=f1e377]:
                  - generic [ref=f1e378]: Customer
                  - textbox "Customer" [ref=f1e380]
                - generic [ref=f1e381]:
                  - generic [ref=f1e382]: Phone
                  - textbox "Phone" [ref=f1e384]
              - generic [ref=f1e386]:
                - paragraph [ref=f1e387]: Subtotal ₹0.00 · incl. GST ₹0.00
                - heading "₹0.00" [level=2] [ref=f1e388]
                - button "Take payment" [disabled] [ref=f1e390]
                - paragraph [ref=f1e398]: Add a medicine to start the sale.
            - generic [ref=f1e399]:
              - generic [ref=f1e400]:
                - generic [ref=f1e401]: Return against a receipt
                - textbox "Return against a receipt" [ref=f1e403]:
                  - /placeholder: Receipt or sale number
              - button "Find sale" [ref=f1e404] [cursor=pointer]
            - paragraph [ref=f1e411]: Today's Sales
            - generic [ref=f1e412]:
              - generic [ref=f1e414]:
                - generic [ref=f1e415]:
                  - textbox "Search table" [ref=f1e422]:
                    - /placeholder: Search sales
                  - combobox "Payment" [ref=f1e425] [cursor=pointer]
                - button "Export CSV" [ref=f1e427] [cursor=pointer]
              - separator [ref=f1e432]
              - table [ref=f1e434]:
                - rowgroup [ref=f1e435]:
                  - row [ref=f1e436]:
                    - columnheader [ref=f1e437] [cursor=pointer]:
                      - 'button "Sort by Sale #" [ref=f1e438]':
                        - generic [ref=f1e439]: "Sale #"
                    - columnheader "Customer" [ref=f1e443]
                    - columnheader [ref=f1e445] [cursor=pointer]:
                      - button "Sort by Total" [ref=f1e446]:
                        - generic [ref=f1e447]: Total
                    - columnheader "Payment" [ref=f1e451]
                    - columnheader "Billing" [ref=f1e453]
                    - columnheader "Status" [ref=f1e455]
                    - columnheader [ref=f1e457] [cursor=pointer]:
                      - button "Sort by Time" [ref=f1e458]:
                        - generic [ref=f1e459]: Time
                    - columnheader "Actions" [ref=f1e463]
                - rowgroup [ref=f1e465]:
                  - row [ref=f1e466]:
                    - cell [ref=f1e467]:
                      - paragraph [ref=f1e468]: PH-SALE-0ec402f4
                    - cell [ref=f1e469]:
                      - paragraph [ref=f1e470]: Unresolved patient
                    - cell [ref=f1e471]:
                      - paragraph [ref=f1e472]: ₹36.00
                    - cell "cash" [ref=f1e473]
                    - cell "Posted 8:52:00 AM" [ref=f1e476]:
                      - generic [ref=f1e477]:
                        - generic [ref=f1e478]: Posted
                        - paragraph [ref=f1e480]: 8:52:00 AM
                    - cell "completed" [ref=f1e481]
                    - cell [ref=f1e485]:
                      - paragraph [ref=f1e486]: 8:52:00 AM
                    - cell [ref=f1e487]:
                      - generic [ref=f1e488]:
                        - button "Return POS sale items" [ref=f1e489] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e493] [cursor=pointer]
                  - row [ref=f1e498]:
                    - cell [ref=f1e499]:
                      - paragraph [ref=f1e500]: PH-SALE-e2374ecb
                    - cell [ref=f1e501]:
                      - paragraph [ref=f1e502]: Unresolved patient
                    - cell [ref=f1e503]:
                      - paragraph [ref=f1e504]: ₹36.00
                    - cell "cash" [ref=f1e505]
                    - cell "Posted 8:51:19 AM" [ref=f1e508]:
                      - generic [ref=f1e509]:
                        - generic [ref=f1e510]: Posted
                        - paragraph [ref=f1e512]: 8:51:19 AM
                    - cell "completed" [ref=f1e513]
                    - cell [ref=f1e517]:
                      - paragraph [ref=f1e518]: 8:51:19 AM
                    - cell [ref=f1e519]:
                      - generic [ref=f1e520]:
                        - button "Return POS sale items" [ref=f1e521] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e525] [cursor=pointer]
                  - row [ref=f1e530]:
                    - cell [ref=f1e531]:
                      - paragraph [ref=f1e532]: PH-SALE-0d0ac5cb
                    - cell [ref=f1e533]:
                      - paragraph [ref=f1e535]: Walk-in
                    - cell [ref=f1e536]:
                      - paragraph [ref=f1e537]: ₹36.00
                    - cell "mixed" [ref=f1e538]
                    - cell "POS only" [ref=f1e541]
                    - cell "completed" [ref=f1e544]
                    - cell [ref=f1e548]:
                      - paragraph [ref=f1e549]: 8:50:47 AM
                    - cell [ref=f1e550]:
                      - generic [ref=f1e551]:
                        - button "Return POS sale items" [ref=f1e552] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e556] [cursor=pointer]
                  - row [ref=f1e561]:
                    - cell [ref=f1e562]:
                      - paragraph [ref=f1e563]: PH-SALE-c226049a
                    - cell [ref=f1e564]:
                      - paragraph [ref=f1e566]: Walk-in
                    - cell [ref=f1e567]:
                      - paragraph [ref=f1e568]: ₹36.00
                    - cell "mixed" [ref=f1e569]
                    - cell "POS only" [ref=f1e572]
                    - cell "completed" [ref=f1e575]
                    - cell [ref=f1e579]:
                      - paragraph [ref=f1e580]: 8:50:06 AM
                    - cell [ref=f1e581]:
                      - generic [ref=f1e582]:
                        - button "Return POS sale items" [ref=f1e583] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e587] [cursor=pointer]
                  - row [ref=f1e592]:
                    - cell [ref=f1e593]:
                      - paragraph [ref=f1e594]: PH-SALE-e7c1325b
                    - cell [ref=f1e595]:
                      - paragraph [ref=f1e597]: Walk-in
                    - cell [ref=f1e598]:
                      - paragraph [ref=f1e599]: ₹36.00
                    - cell "cash" [ref=f1e600]
                    - cell "POS only" [ref=f1e603]
                    - cell "completed" [ref=f1e606]
                    - cell [ref=f1e610]:
                      - paragraph [ref=f1e611]: 8:48:45 AM
                    - cell [ref=f1e612]:
                      - generic [ref=f1e613]:
                        - button "Return POS sale items" [ref=f1e614] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e618] [cursor=pointer]
                  - row [ref=f1e623]:
                    - cell [ref=f1e624]:
                      - paragraph [ref=f1e625]: PH-SALE-e7bad306
                    - cell [ref=f1e626]:
                      - paragraph [ref=f1e628]: Walk-in
                    - cell [ref=f1e629]:
                      - paragraph [ref=f1e630]: ₹36.00
                    - cell "cash" [ref=f1e631]
                    - cell "POS only" [ref=f1e634]
                    - cell "completed" [ref=f1e637]
                    - cell [ref=f1e641]:
                      - paragraph [ref=f1e642]: 8:48:06 AM
                    - cell [ref=f1e643]:
                      - generic [ref=f1e644]:
                        - button "Return POS sale items" [ref=f1e645] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e649] [cursor=pointer]
                  - row [ref=f1e654]:
                    - cell [ref=f1e655]:
                      - paragraph [ref=f1e656]: PH-SALE-4c0ef618
                    - cell [ref=f1e657]:
                      - paragraph [ref=f1e659]: Walk-in
                    - cell [ref=f1e660]:
                      - paragraph [ref=f1e661]: ₹36.00
                    - cell "mixed" [ref=f1e662]
                    - cell "POS only" [ref=f1e665]
                    - cell "completed" [ref=f1e668]
                    - cell [ref=f1e672]:
                      - paragraph [ref=f1e673]: 8:45:42 AM
                    - cell [ref=f1e674]:
                      - generic [ref=f1e675]:
                        - button "Return POS sale items" [ref=f1e676] [cursor=pointer]
                        - button "Cancel POS sale" [ref=f1e680] [cursor=pointer]
```

# Test source

```ts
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
  129 |   await dialog.getByRole("textbox", { name: "Approval code" }).fill("AP4471");
  130 |   await addWay.click();
  131 |   await expect(dialog.getByTestId("collect-part")).toContainText("₹20.00");
  132 | 
  133 |   // ₹16.00 is left for cash; ₹20 handed over leaves ₹4.00 change.
  134 |   await expect(dialog.getByTestId("collect-remaining")).toContainText("₹16.00");
  135 |   await dialog.getByRole("radio", { name: /Cash/ }).click();
  136 |   await dialog.getByRole("textbox", { name: "Cash handed over" }).fill("20");
  137 |   await expect(dialog.getByTestId("cash-change")).toHaveText("₹4.00");
  138 |   await dialog.getByRole("button", { name: "Collect ₹36.00" }).click();
  139 |   await expect(dialog).toBeHidden();
  140 | 
  141 |   const done = await expectSaleDone(page, "4.00");
  142 |   await expect(done).toContainText("mixed");
  143 |   await expectReceipt(page, done, drug);
  144 | });
  145 | 
  146 | test("a registered patient is found at the counter and gets a GST bill", async ({
  147 |   hospital,
  148 | }) => {
  149 |   const patient = await createPatientApi(hospital.admin);
  150 |   const drug = await receiveStock(hospital.admin, {
  151 |     generic: "Loratadine",
  152 |     schedule: "OTC",
  153 |     price: 12,
  154 |     quantity: 30,
  155 |   });
  156 |   // Their own login: a cash drawer belongs to one cashier.
  157 |   const counter = await newCounter(hospital.admin);
  158 |   const { page } = await hospital.newStaff("pharmacist", "Counter Pharmacist");
  159 |   await keepSheetsOpen(page);
  160 |   await openCounter(page);
  161 |   await openDrawer(page, counter);
  162 | 
  163 |   // The counter's own search: name, UHID, age and sex — no chart access.
  164 |   const patientBox = page.getByRole("textbox", { name: "Registered patient" });
  165 |   await patientBox.fill(patient.uhid);
  166 |   await page.getByRole("option", { name: new RegExp(patient.uhid) }).click();
  167 |   await expect(page.getByText(/post a paid invoice into Billing/)).toBeVisible();
  168 | 
  169 |   await addByKeyboard(page, drug);
  170 |   const done = await payCashForThree(page, drug);
  171 | 
  172 |   const [sheet] = await Promise.all([
> 173 |     page.context().waitForEvent("page"),
      |                    ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
  174 |     done.getByRole("button", { name: "Print GST bill" }).click(),
  175 |   ]);
  176 |   await sheet.waitForLoadState();
  177 |   await expect(sheet.getByRole("heading", { name: "Pharmacy GST bill" })).toBeVisible();
  178 |   await expect(sheet.getByText(patient.uhid).first()).toBeVisible();
  179 |   await expect(sheet.getByText(drug.batchNumber).first()).toBeVisible();
  180 | });
  181 | 
```