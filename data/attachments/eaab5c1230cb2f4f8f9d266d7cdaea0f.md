# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/payer-split.spec.ts >> the TPA desk splits a bill between insurer and patient on one screen
- Location: e2e/journeys/payer-split.spec.ts:17:1

# Error details

```
Test timeout of 150000ms exceeded.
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
          - generic [ref=f1e57]: E
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: E2E Hospital Admin mx8f1vzt
            - paragraph [ref=f1e61]: hospital admin
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Billing & Finance" [level=2] [ref=f1e71]
        - link "All apps" [ref=f1e72] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e80]
      - generic [ref=f1e81]:
        - link [ref=f1e82] [cursor=pointer]:
          - /url: /billing
          - generic [aria-hidden] [ref=f1e85]: Bil
          - generic [ref=f1e86]: Billing
          - button "Add to favourites" [ref=f1e88]
        - link [ref=f1e92] [cursor=pointer]:
          - /url: /my-earnings
          - generic [aria-hidden] [ref=f1e95]: Ern
          - generic [ref=f1e96]: My Earnings
          - button "Add to favourites" [ref=f1e98]
        - link [ref=f1e102] [cursor=pointer]:
          - /url: /billing/doctor-payouts
          - generic [aria-hidden] [ref=f1e105]: DPy
          - generic [ref=f1e106]: Doctor Payouts
          - button "Add to favourites" [ref=f1e108]
        - link [ref=f1e112] [cursor=pointer]:
          - /url: /insurance
          - generic [aria-hidden] [ref=f1e115]: Ins
          - generic [ref=f1e116]: Insurance & TPA
          - button "Add to favourites" [ref=f1e118]
    - generic [ref=f1e122]:
      - separator
      - button "Collapse" [ref=f1e124] [cursor=pointer]:
        - paragraph [ref=f1e129]: Collapse
      - paragraph [ref=f1e131]: v3.35.7 · eb28920 · Dec 4, 2026
  - main [ref=f1e132]:
    - navigation "Breadcrumb" [ref=f1e134]:
      - list [ref=f1e135]:
        - listitem [ref=f1e136]:
          - generic [ref=f1e137]: Billing
    - generic [ref=f1e139]:
      - generic [ref=f1e141]:
        - generic [ref=f1e142]:
          - generic [aria-hidden] [ref=f1e143]: Bil
          - generic [ref=f1e144]:
            - heading "Billing" [level=1] [ref=f1e145]
            - paragraph [ref=f1e146]: Invoices and payments
        - generic [ref=f1e148]:
          - button "Worklist" [ref=f1e149] [cursor=pointer]
          - button "TPA pipeline" [ref=f1e157] [cursor=pointer]
          - button "Cashier counter" [ref=f1e163] [cursor=pointer]
          - button "New Invoice" [ref=f1e171] [cursor=pointer]
      - generic [ref=f1e176]:
        - tablist [ref=f1e177]:
          - tab "Invoices" [ref=f1e178] [cursor=pointer]
          - tab "Charge Master" [ref=f1e184] [cursor=pointer]
          - tab "Packages" [ref=f1e190] [cursor=pointer]
          - tab "Rate Plans" [ref=f1e198] [cursor=pointer]
          - tab "Refunds & Credits" [ref=f1e203] [cursor=pointer]
          - tab "Insurance Claims" [ref=f1e209] [cursor=pointer]
          - tab "Advances" [ref=f1e215] [cursor=pointer]
          - tab "EMI / Installments" [ref=f1e221] [cursor=pointer]
          - tab "Corporate" [ref=f1e226] [cursor=pointer]
          - tab "Reports" [ref=f1e231] [cursor=pointer]
          - tab "Day Close" [ref=f1e238] [cursor=pointer]
          - tab "Audit Log" [ref=f1e244] [cursor=pointer]
          - tab "Credit Patients" [ref=f1e250] [cursor=pointer]
          - tab "GST & TDS" [ref=f1e256] [cursor=pointer]
          - tab "Journal Entries" [ref=f1e263] [cursor=pointer]
          - tab "Bank Recon" [ref=f1e270] [cursor=pointer]
          - tab "Financial MIS" [ref=f1e276] [cursor=pointer]
          - tab "ERP Export" [ref=f1e282] [cursor=pointer]
          - tab "Concessions" [ref=f1e289] [cursor=pointer]
          - tab "Charges needing attention" [ref=f1e297] [cursor=pointer]
          - tab "Insurance settlements" [ref=f1e302] [cursor=pointer]
          - tab "Payment exceptions" [ref=f1e308] [cursor=pointer]
          - tab "Settings" [selected] [ref=f1e313] [cursor=pointer]
        - tabpanel "Settings" [ref=f1e319]:
          - generic [ref=f1e320]:
            - generic [ref=f1e321]:
              - generic [ref=f1e323]:
                - generic [ref=f1e324]:
                  - heading "Billing entities" [level=6] [ref=f1e325]
                  - button "Add entity" [ref=f1e326] [cursor=pointer]
                - paragraph [ref=f1e331]: Each GSTIN keeps its own receipt series, numbered per financial year. A pharmacy with its own GSTIN and drug licence is an entity of its own.
                - table [ref=f1e332]:
                  - rowgroup [ref=f1e333]:
                    - row [ref=f1e334]:
                      - columnheader "Entity" [ref=f1e335]
                      - columnheader "GSTIN" [ref=f1e336]
                      - columnheader "Receipts" [ref=f1e337]
                      - columnheader [ref=f1e338]
                  - rowgroup [ref=f1e339]:
                    - row [ref=f1e340]:
                      - cell "E2E hospital 1 Default" [ref=f1e341]:
                        - generic [ref=f1e342]:
                          - paragraph [ref=f1e343]: E2E hospital 1
                          - generic [ref=f1e344]: Default
                      - cell "Not set" [ref=f1e346]
                      - cell "RCT/YY-YY/000001" [ref=f1e347]
                      - cell [ref=f1e348]:
                        - button "Edit E2E hospital 1" [ref=f1e349] [cursor=pointer]
              - generic [ref=f1e356]:
                - heading "Department lanes" [level=6] [ref=f1e357]
                - paragraph [ref=f1e358]: Each department's desk collects its own lane. A lane billed on its own gets a bill of its own per visit; the rest share the visit's bill.
                - table [ref=f1e359]:
                  - rowgroup [ref=f1e360]:
                    - row [ref=f1e361]:
                      - columnheader "Lane" [ref=f1e362]
                      - columnheader "Billed by" [ref=f1e363]
                      - columnheader "Bills" [ref=f1e364]
                      - columnheader "Fee" [ref=f1e365]
                      - columnheader [ref=f1e366]
                  - rowgroup [ref=f1e367]:
                    - row [ref=f1e368]:
                      - cell [ref=f1e369]:
                        - paragraph [ref=f1e370]: Registration
                        - paragraph [ref=f1e371]: Medical Records Department
                      - cell "E2E hospital 1" [ref=f1e372]
                      - cell "With the visit" [ref=f1e373]
                      - cell "None · At check-in" [ref=f1e374]
                      - cell [ref=f1e375]:
                        - button "Edit Registration lane" [ref=f1e376] [cursor=pointer]
                    - row [ref=f1e382]:
                      - cell [ref=f1e383]:
                        - paragraph [ref=f1e384]: OPD
                        - paragraph [ref=f1e385]: Visit's department
                      - cell "E2E hospital 1" [ref=f1e386]
                      - cell "With the visit" [ref=f1e387]
                      - cell "· At check-in" [ref=f1e388]
                      - cell [ref=f1e389]:
                        - button "Edit OPD lane" [ref=f1e390] [cursor=pointer]
                    - row [ref=f1e396]:
                      - cell [ref=f1e397]:
                        - paragraph [ref=f1e398]: Laboratory
                        - paragraph [ref=f1e399]: Pathology / Laboratory
                      - cell "E2E hospital 1" [ref=f1e400]
                      - cell "On its own" [ref=f1e401]
                      - cell [ref=f1e402]
                      - cell [ref=f1e403]:
                        - button "Edit Laboratory lane" [ref=f1e404] [cursor=pointer]
                    - row [ref=f1e410]:
                      - cell [ref=f1e411]:
                        - paragraph [ref=f1e412]: Radiology
                        - paragraph [ref=f1e413]: Radiology
                      - cell "E2E hospital 1" [ref=f1e414]
                      - cell "On its own" [ref=f1e415]
                      - cell [ref=f1e416]
                      - cell [ref=f1e417]:
                        - button "Edit Radiology lane" [ref=f1e418] [cursor=pointer]
                    - row [ref=f1e424]:
                      - cell [ref=f1e425]:
                        - paragraph [ref=f1e426]: Emergency
                        - paragraph [ref=f1e427]: Emergency Medicine
                      - cell "E2E hospital 1" [ref=f1e428]
                      - cell "With the visit" [ref=f1e429]
                      - cell [ref=f1e430]
                      - cell [ref=f1e431]:
                        - button "Edit Emergency lane" [ref=f1e432] [cursor=pointer]
                    - row [ref=f1e438]:
                      - cell [ref=f1e439]:
                        - paragraph [ref=f1e440]: Inpatient
                        - paragraph [ref=f1e441]: Visit's department
                      - cell "E2E hospital 1" [ref=f1e442]
                      - cell "With the visit" [ref=f1e443]
                      - cell [ref=f1e444]
                      - cell [ref=f1e445]:
                        - button "Edit Inpatient lane" [ref=f1e446] [cursor=pointer]
                    - row [ref=f1e452]:
                      - cell [ref=f1e453]:
                        - paragraph [ref=f1e454]: Pharmacy
                        - paragraph [ref=f1e455]: Pharmacy
                      - cell "E2E hospital 1" [ref=f1e456]
                      - cell "On its own" [ref=f1e457]
                      - cell [ref=f1e458]
                      - cell [ref=f1e459]:
                        - button "Edit Pharmacy lane" [ref=f1e460] [cursor=pointer]
            - generic [ref=f1e466]:
              - paragraph [ref=f1e467]: GST Configuration
              - paragraph [ref=f1e468]: Configure GST details for tax computation on invoices. CGST/SGST applies for intra-state transactions, IGST for inter-state.
              - generic [ref=f1e469]:
                - generic [ref=f1e470]:
                  - generic [ref=f1e471]: GSTIN
                  - textbox "GSTIN" [ref=f1e473]:
                    - /placeholder: e.g. 33AABCU9603R1ZM
                - generic [ref=f1e474]:
                  - generic [ref=f1e475]: State Code
                  - textbox "State Code" [ref=f1e477]:
                    - /placeholder: e.g. 33 (Tamil Nadu)
                - generic [ref=f1e478]:
                  - generic [ref=f1e479]: Default GST Type
                  - combobox "Default GST Type" [ref=f1e481] [cursor=pointer]: Exempt
              - paragraph [ref=f1e482]: Bill details
              - paragraph [ref=f1e483]: Printed on every bill. The drug licence numbers appear on pharmacy bills; the UPI ID puts a scan-to-pay QR for the balance on the bill and at the payment counter.
              - generic [ref=f1e484]:
                - generic [ref=f1e485]: Address on bills
                - textbox "Address on bills" [ref=f1e487]:
                  - /placeholder: e.g. 1 Hospital Road, Karaikudi 630001
              - generic [ref=f1e488]:
                - generic [ref=f1e489]:
                  - generic [ref=f1e490]: Drug licence numbers
                  - paragraph [ref=f1e491]: Form 20 / Form 21, as on the licence
                  - textbox "Drug licence numbers" [ref=f1e493]:
                    - /placeholder: e.g. TN-20B-1234 / TN-21B-1235
                - generic [ref=f1e494]:
                  - generic [ref=f1e495]: UPI ID
                  - paragraph [ref=f1e496]: Payments to this ID go to the hospital's account. Management is told of every change.
                  - textbox "UPI ID" [ref=f1e498]:
                    - /placeholder: e.g. hospital@okaxis
              - form "Payment links" [ref=f1e500]:
                - generic [ref=f1e501]:
                  - paragraph [ref=f1e502]: Payment links
                  - paragraph [ref=f1e503]: A link sent from the Collect drawer or opened in the patient portal. A patient may pay all of it or part, and the rest at the counter in any way.
                  - generic [ref=f1e505]:
                    - switch "Patients may pay a link in parts" [checked] [ref=f1e506]
                    - generic [aria-hidden] [ref=f1e507] [cursor=pointer]
                    - generic [ref=f1e510] [cursor=pointer]: Patients may pay a link in parts
                  - generic [ref=f1e512]:
                    - generic [ref=f1e513]:
                      - generic [ref=f1e514]: Least part (₹)
                      - generic [ref=f1e515]:
                        - textbox "Least part (₹)" [ref=f1e516]: "100"
                        - generic [ref=f1e518]:
                          - button [aria-hidden] [ref=f1e519] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e522] [cursor=pointer]
                    - generic [ref=f1e525]:
                      - generic [ref=f1e526]: Open for (days)
                      - generic [ref=f1e527]:
                        - textbox "Open for (days)" [ref=f1e528]: "7"
                        - generic [ref=f1e530]:
                          - button [aria-hidden] [ref=f1e531] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e534] [cursor=pointer]
                  - generic [ref=f1e538]:
                    - switch "The payment provider reminds the patient until it is paid" [ref=f1e539]
                    - generic [aria-hidden] [ref=f1e540] [cursor=pointer]
                    - generic [ref=f1e543] [cursor=pointer]: The payment provider reminds the patient until it is paid
                  - button "Save" [ref=f1e546] [cursor=pointer]
              - paragraph [ref=f1e549]: Advance Settings
              - generic [ref=f1e551]:
                - switch "Auto-adjust advance on invoice payment Automatically apply available patient advance deposits when recording payments" [ref=f1e552]
                - generic [aria-hidden] [ref=f1e553] [cursor=pointer]
                - generic [ref=f1e556] [cursor=pointer]:
                  - generic [ref=f1e557]: Auto-adjust advance on invoice payment
                  - paragraph [ref=f1e558]: Automatically apply available patient advance deposits when recording payments
              - form "Free revisit window" [ref=f1e560]:
                - generic [ref=f1e561]:
                  - paragraph [ref=f1e562]: Free revisit window
                  - paragraph [ref=f1e563]: A repeat OPD consultation within this many days of a paid one is billed at zero and marked "Free revisit (day N of M)". A doctor's own fee (Admin → Users) is used for paid consultations. 0 switches the window off.
                  - generic [ref=f1e564]:
                    - generic [ref=f1e565]:
                      - generic [ref=f1e566]: Days
                      - generic [ref=f1e567]:
                        - textbox "Days" [ref=f1e568]: "0"
                        - generic [ref=f1e570]:
                          - button [aria-hidden] [ref=f1e571] [cursor=pointer]
                          - button [disabled] [aria-hidden] [ref=f1e574]
                    - generic [ref=f1e578]:
                      - switch "Only with the same doctor" [checked] [ref=f1e579]
                      - generic [aria-hidden] [ref=f1e580] [cursor=pointer]
                      - generic [ref=f1e583] [cursor=pointer]: Only with the same doctor
                    - button "Save" [ref=f1e585] [cursor=pointer]
              - generic [ref=f1e589]:
                - paragraph [ref=f1e591]: Items insurers do not pay for
                - paragraph [ref=f1e592]: Bill lines that match go to the patient on the payer split automatically. The desk can still move a single line either way, with a reason.
                - table "Non-payable items" [ref=f1e593]:
                  - rowgroup [ref=f1e594]:
                    - row [ref=f1e595]:
                      - cell "Description contains" [ref=f1e596]
                      - cell "registration" [ref=f1e597]
                      - cell "IRDAI List I — non-medical item" [ref=f1e598]
                      - cell [ref=f1e599]:
                        - button "Remove registration" [ref=f1e600] [cursor=pointer]
                    - row [ref=f1e605]:
                      - cell "Description contains" [ref=f1e606]
                      - cell "admission kit" [ref=f1e607]
                      - cell "IRDAI List I — non-medical item" [ref=f1e608]
                      - cell [ref=f1e609]:
                        - button "Remove admission kit" [ref=f1e610] [cursor=pointer]
                    - row [ref=f1e615]:
                      - cell "Description contains" [ref=f1e616]
                      - cell "toiletr" [ref=f1e617]
                      - cell "IRDAI List I — non-medical item" [ref=f1e618]
                      - cell [ref=f1e619]:
                        - button "Remove toiletr" [ref=f1e620] [cursor=pointer]
                    - row [ref=f1e625]:
                      - cell "Description contains" [ref=f1e626]
                      - cell "cosmetic" [ref=f1e627]
                      - cell "IRDAI List I — non-medical item" [ref=f1e628]
                      - cell [ref=f1e629]:
                        - button "Remove cosmetic" [ref=f1e630] [cursor=pointer]
                    - row [ref=f1e635]:
                      - cell "Description contains" [ref=f1e636]
                      - cell "attendant" [ref=f1e637]
                      - cell "IRDAI List I — non-medical item" [ref=f1e638]
                      - cell [ref=f1e639]:
                        - button "Remove attendant" [ref=f1e640] [cursor=pointer]
                    - row [ref=f1e645]:
                      - cell "Description contains" [ref=f1e646]
                      - cell "telephone" [ref=f1e647]
                      - cell "IRDAI List I — non-medical item" [ref=f1e648]
                      - cell [ref=f1e649]:
                        - button "Remove telephone" [ref=f1e650] [cursor=pointer]
                    - row [ref=f1e655]:
                      - cell "Description contains" [ref=f1e656]
                      - cell "television" [ref=f1e657]
                      - cell "IRDAI List I — non-medical item" [ref=f1e658]
                      - cell [ref=f1e659]:
                        - button "Remove television" [ref=f1e660] [cursor=pointer]
                    - row [ref=f1e665]:
                      - cell "Description contains" [ref=f1e666]
                      - cell "baby food" [ref=f1e667]
                      - cell "IRDAI List I — non-medical item" [ref=f1e668]
                      - cell [ref=f1e669]:
                        - button "Remove baby food" [ref=f1e670] [cursor=pointer]
                    - row [ref=f1e675]:
                      - cell "Description contains" [ref=f1e676]
                      - cell "diaper" [ref=f1e677]
                      - cell "IRDAI List I — non-medical item" [ref=f1e678]
                      - cell [ref=f1e679]:
                        - button "Remove diaper" [ref=f1e680] [cursor=pointer]
                    - row [ref=f1e685]:
                      - cell "Description contains" [ref=f1e686]
                      - cell "sanitary pad" [ref=f1e687]
                      - cell "IRDAI List I — non-medical item" [ref=f1e688]
                      - cell [ref=f1e689]:
                        - button "Remove sanitary pad" [ref=f1e690] [cursor=pointer]
                    - row [ref=f1e695]:
                      - cell "Description contains" [ref=f1e696]
                      - cell "slipper" [ref=f1e697]
                      - cell "IRDAI List I — non-medical item" [ref=f1e698]
                      - cell [ref=f1e699]:
                        - button "Remove slipper" [ref=f1e700] [cursor=pointer]
                    - row [ref=f1e705]:
                      - cell "Description contains" [ref=f1e706]
                      - cell "comb" [ref=f1e707]
                      - cell "IRDAI List I — non-medical item" [ref=f1e708]
                      - cell [ref=f1e709]:
                        - button "Remove comb" [ref=f1e710] [cursor=pointer]
                    - row [ref=f1e715]:
                      - cell "Description contains" [ref=f1e716]
                      - cell "documentation charge" [ref=f1e717]
                      - cell "IRDAI List I — non-medical item" [ref=f1e718]
                      - cell [ref=f1e719]:
                        - button "Remove documentation charge" [ref=f1e720] [cursor=pointer]
                    - row [ref=f1e725]:
                      - cell "Description contains" [ref=f1e726]
                      - cell "medical records charge" [ref=f1e727]
                      - cell "IRDAI List I — non-medical item" [ref=f1e728]
                      - cell [ref=f1e729]:
                        - button "Remove medical records charge" [ref=f1e730] [cursor=pointer]
                    - row [ref=f1e735]:
                      - cell "Description contains" [ref=f1e736]
                      - cell "birth certificate" [ref=f1e737]
                      - cell "IRDAI List I — non-medical item" [ref=f1e738]
                      - cell [ref=f1e739]:
                        - button "Remove birth certificate" [ref=f1e740] [cursor=pointer]
                    - row [ref=f1e745]:
                      - cell "Description contains" [ref=f1e746]
                      - cell "death certificate" [ref=f1e747]
                      - cell "IRDAI List I — non-medical item" [ref=f1e748]
                      - cell [ref=f1e749]:
                        - button "Remove death certificate" [ref=f1e750] [cursor=pointer]
                    - row [ref=f1e755]:
                      - cell "Description contains" [ref=f1e756]
                      - cell "water fbs5j" [ref=f1e757]
                      - cell "Attendant consumable" [ref=f1e758]
                      - cell [ref=f1e759]:
                        - button "Remove water fbs5j" [ref=f1e760] [cursor=pointer]
                - form "Add a non-payable item" [ref=f1e765]:
                  - generic [ref=f1e766]:
                    - generic [ref=f1e767]:
                      - generic [ref=f1e768]: Match
                      - combobox "Match" [ref=f1e770] [cursor=pointer]: Description contains
                    - generic [ref=f1e771]:
                      - generic [ref=f1e772]: Value
                      - textbox "Value" [ref=f1e774]
                    - generic [ref=f1e775]:
                      - generic [ref=f1e776]: Reason
                      - textbox "Reason" [ref=f1e778]
                    - button "Add" [ref=f1e779] [cursor=pointer]
                    - button "Save list" [ref=f1e782] [cursor=pointer]
              - paragraph [ref=f1e785]: Auto-Billing
              - paragraph [ref=f1e786]: When enabled, invoices are automatically created or updated when services are completed. Charges use the Charge Master and Rate Plans for pricing.
              - generic [ref=f1e788]:
                - switch "OPD Consultation Auto-charge when an OPD visit is completed" [ref=f1e789]
                - generic [aria-hidden] [ref=f1e790] [cursor=pointer]
                - generic [ref=f1e793] [cursor=pointer]:
                  - generic [ref=f1e794]: OPD Consultation
                  - paragraph [ref=f1e795]: Auto-charge when an OPD visit is completed
              - generic [ref=f1e797]:
                - switch "Lab Tests Auto-charge when a lab order is completed" [ref=f1e798]
                - generic [aria-hidden] [ref=f1e799] [cursor=pointer]
                - generic [ref=f1e802] [cursor=pointer]:
                  - generic [ref=f1e803]: Lab Tests
                  - paragraph [ref=f1e804]: Auto-charge when a lab order is completed
              - generic [ref=f1e806]:
                - switch "Pharmacy Dispensing Auto-charge when a pharmacy order is dispensed" [ref=f1e807]
                - generic [aria-hidden] [ref=f1e808] [cursor=pointer]
                - generic [ref=f1e811] [cursor=pointer]:
                  - generic [ref=f1e812]: Pharmacy Dispensing
                  - paragraph [ref=f1e813]: Auto-charge when a pharmacy order is dispensed
              - generic [ref=f1e815]:
                - switch "Radiology Exams Auto-charge when a radiology order is completed" [ref=f1e816]
                - generic [aria-hidden] [ref=f1e817] [cursor=pointer]
                - generic [ref=f1e820] [cursor=pointer]:
                  - generic [ref=f1e821]: Radiology Exams
                  - paragraph [ref=f1e822]: Auto-charge when a radiology order is completed
              - generic [ref=f1e824]:
                - switch "IPD Room Charges Auto-charge room/bed fees on patient discharge" [ref=f1e825]
                - generic [aria-hidden] [ref=f1e826] [cursor=pointer]
                - generic [ref=f1e829] [cursor=pointer]:
                  - generic [ref=f1e830]: IPD Room Charges
                  - paragraph [ref=f1e831]: Auto-charge room/bed fees on patient discharge
              - paragraph [ref=f1e832]: Room-category pricing
              - generic [ref=f1e834]:
                - 'switch "Charges differ by room category (differential billing) On (the default): an insurer may cut room-linked charges in proportion when a patient takes a room above the policy limit, and the desk warns before allocating. Off: this hospital charges the same in every room, so IRDAI allows no such cut." [checked] [ref=f1e835]'
                - generic [aria-hidden] [ref=f1e836] [cursor=pointer]
                - generic [ref=f1e839] [cursor=pointer]:
                  - generic [ref=f1e840]: Charges differ by room category (differential billing)
                  - paragraph [ref=f1e841]: "On (the default): an insurer may cut room-linked charges in proportion when a patient takes a room above the policy limit, and the desk warns before allocating. Off: this hospital charges the same in every room, so IRDAI allows no such cut."
              - form "Pre-auth alerts" [ref=f1e843]:
                - generic [ref=f1e844]:
                  - paragraph [ref=f1e845]: Pre-auth alerts
                  - paragraph [ref=f1e846]: An insured inpatient's running bill against the pre-auth's approved amount. The insurance desk is warned at this share and again when the bill passes the approval, so it can ask for an enhancement in time.
                  - generic [ref=f1e847]:
                    - generic [ref=f1e848]:
                      - generic [ref=f1e849]: Warn at this share of the approval (%)
                      - generic [ref=f1e850]:
                        - textbox "Warn at this share of the approval (%)" [ref=f1e851]: "80"
                        - generic [ref=f1e853]:
                          - button [aria-hidden] [ref=f1e854] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e857] [cursor=pointer]
                    - button "Save" [ref=f1e860] [cursor=pointer]
            - generic [ref=f1e863]:
              - paragraph [ref=f1e864]: Currencies
              - paragraph [ref=f1e865]: The rupee rate for each foreign currency the hospital bills in, by the date it applies from. The counter quotes and converts foreign-currency bills against these.
              - alert [ref=f1e866]:
                - generic [ref=f1e867]: No exchange rates are set yet.
              - generic [ref=f1e874]:
                - generic [ref=f1e875]:
                  - generic [ref=f1e876]:
                    - generic [ref=f1e877]: Currency
                    - combobox "Currency" [ref=f1e879] [cursor=pointer]: USD
                  - generic [ref=f1e880]:
                    - generic [ref=f1e881]: Rupees per unit
                    - generic [ref=f1e882]:
                      - textbox "Rupees per unit" [ref=f1e883]
                      - generic [ref=f1e885]:
                        - button [aria-hidden] [ref=f1e886] [cursor=pointer]
                        - button [aria-hidden] [ref=f1e889] [cursor=pointer]
                  - generic [ref=f1e892]:
                    - generic [ref=f1e893]: Applies from
                    - textbox "Applies from" [ref=f1e895]
                  - generic [ref=f1e896]:
                    - generic [ref=f1e897]: Source (optional)
                    - textbox "Source (optional)" [ref=f1e899]:
                      - /placeholder: e.g. RBI reference rate
                - button "Add rate" [ref=f1e901] [cursor=pointer]
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e904]
```

# Test source

```ts
  1  | /**
  2  |  * The TPA desk splits a discharge bill (#294): the hospital's non-payables
  3  |  * list (edited on the billing settings screen) sends the admission kit and
  4  |  * the attendant's water to the patient, co-pay and deductible come off the
  5  |  * insurer, the clerk moves one more line with a reason, writes the split to
  6  |  * the claim and prints the patient's share.
  7  |  */
  8  | import { api } from "../helpers/api";
  9  | import {
  10 |   addBillingItem,
  11 |   createInvoice,
  12 |   createPatientApi,
  13 |   issueInvoice,
  14 | } from "../helpers/journey-steps";
  15 | import { expect, test } from "./support/world";
  16 | 
  17 | test("the TPA desk splits a bill between insurer and patient on one screen", async ({ hospital }) => {
  18 |   test.setTimeout(150_000);
  19 |   const admin = hospital.admin;
  20 |   const tag = Date.now().toString(36).slice(-5);
  21 |   // This test's list is restored afterwards; start from the IRDAI default.
  22 |   const defaults = await api<{ rules: unknown[] }>(admin, "GET", "/api/billing/non-payables");
  23 |   await hospital.setting("billing", "non_payables", defaults.rules);
  24 | 
  25 |   // The hospital adds its own item to the list, on the settings screen.
  26 |   const adminPage = await hospital.as("hospital_admin");
  27 |   await adminPage.goto("/billing");
  28 |   await adminPage.getByRole("tab", { name: "Settings" }).click();
  29 |   const add = adminPage.getByRole("form", { name: "Add a non-payable item" });
  30 |   await add.getByRole("textbox", { name: "Value" }).fill(`water ${tag}`);
  31 |   await add.getByRole("textbox", { name: "Reason" }).fill("Attendant consumable");
  32 |   await add.getByRole("button", { name: "Add" }).click();
  33 |   await add.getByRole("button", { name: "Save list" }).click();
  34 |   await expect(adminPage.getByText("Non-payables list saved")).toBeVisible();
  35 | 
  36 |   const patient = await createPatientApi(admin);
  37 |   const invoiceId = await createInvoice(admin, { patientId: patient.id });
  38 |   for (const [description, unitPrice] of [
  39 |     ["Room rent — semi-private (3 days)", 6000],
  40 |     ["Admission kit", 500],
  41 |     [`Mineral water ${tag}`, 100],
  42 |     ["Complete blood count", 400],
  43 |   ] as const) {
  44 |     await addBillingItem(admin, invoiceId, { description, unitPrice, chargeCode: "MISC" });
  45 |   }
  46 |   await issueInvoice(admin, invoiceId);
  47 |   await api(admin, "POST", "/api/billing/insurance-claims", {
  48 |     invoice_id: invoiceId,
  49 |     patient_id: patient.id,
  50 |     insurance_provider: "Star Health",
  51 |     tpa_name: "Medi Assist",
  52 |     claim_type: "cashless",
  53 |     co_pay_percent: 10,
  54 |     deductible_amount: 1000,
  55 |   });
  56 | 
  57 |   const page = await hospital.as("billing_clerk");
  58 |   await page.goto(`/billing/invoices/${invoiceId}`);
  59 |   await page.getByRole("button", { name: "Payer split" }).click();
  60 |   const split = page.getByLabel("Payer split");
  61 |   await expect(split.getByText("Star Health · TPA Medi Assist")).toBeVisible();
  62 |   const row = (text: string) => split.getByRole("row").filter({ hasText: text });
  63 |   await expect(row("Admission kit")).toContainText("IRDAI List I");
  64 |   await expect(row(`Mineral water ${tag}`)).toContainText("Attendant consumable");
  65 |   // Insurer items 6,400; co-pay 640; deductible 1,000.
  66 |   await expect(split.getByText("₹4,760.00")).toBeVisible();
  67 | 
  68 |   // The policy does not cover this test: the clerk moves it, saying why.
  69 |   await split.getByRole("combobox", { name: "Payer for Complete blood count" }).click();
  70 |   await page.getByRole("option", { name: "Patient", exact: true }).click();
  71 |   const dialog = page.getByRole("dialog");
  72 |   await dialog.getByRole("textbox", { name: "Why" }).fill("Outpatient test, not covered");
  73 |   await dialog.getByRole("button", { name: "Move line" }).click();
  74 |   await expect(row("Complete blood count")).toContainText("Outpatient test, not covered");
  75 |   // Insurer items 6,000 → claim 6,000 − 600 − 1,000.
  76 |   await expect(split.getByText("₹4,400.00")).toBeVisible();
  77 | 
  78 |   await split.getByRole("button", { name: "Write to claim" }).click();
  79 |   await expect(page.getByText("Written to the claim")).toBeVisible();
  80 |   const claims = await api<Array<{ invoice_id: string; claim_amount: string }>>(
  81 |     admin,
  82 |     "GET",
  83 |     `/api/billing/insurance-claims?invoice_id=${invoiceId}`,
  84 |   );
  85 |   expect(Number(claims.find((c) => c.invoice_id === invoiceId)?.claim_amount)).toBe(4400);
  86 | 
  87 |   await split.getByRole("button", { name: "Patient share" }).click();
  88 |   const [rendered] = await Promise.all([
  89 |     page.waitForResponse((r) => r.url().includes("/api/documents/render")),
> 90 |     page.context().waitForEvent("page"),
     |                    ^ Error: browserContext.waitForEvent: Target page, context or browser has been closed
  91 |     page.getByRole("menuitem", { name: "Generate & open PDF" }).click(),
  92 |   ]);
  93 |   expect(rendered.status()).toBe(200);
  94 | });
  95 | 
```