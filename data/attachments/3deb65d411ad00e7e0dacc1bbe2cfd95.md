# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/bill-details-and-verify.spec.ts >> bill details are set on screen and a bill verifies publicly by its code
- Location: e2e/journeys/bill-details-and-verify.spec.ts:10:1

# Error details

```
Error: every printed bill carries its verification link

expect(received).toBeTruthy()

Received: null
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
            - paragraph [ref=f1e60]: E2E Super Admin mxa9vms6
            - paragraph [ref=f1e61]: super admin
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
      - paragraph [ref=f1e131]: v3.35.7 · d3864a7 · Dec 5, 2026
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
          - tab "Settings" [active] [selected] [ref=f1e313] [cursor=pointer]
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
                    - text: TN-20B-353338 / TN-21B-353338
                - generic [ref=f1e494]:
                  - generic [ref=f1e495]: UPI ID
                  - paragraph [ref=f1e496]: Payments to this ID go to the hospital's account. Management is told of every change.
                  - textbox "UPI ID" [ref=f1e498]:
                    - /placeholder: e.g. hospital@okaxis
                    - text: hospital@okaxis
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
                - generic [ref=f1e590]:
                  - paragraph [ref=f1e591]: Items insurers do not pay for
                  - generic [ref=f1e592]: IRDAI default list
                - paragraph [ref=f1e594]: Bill lines that match go to the patient on the payer split automatically. The desk can still move a single line either way, with a reason.
                - table "Non-payable items" [ref=f1e595]:
                  - rowgroup [ref=f1e596]:
                    - row [ref=f1e597]:
                      - cell "Description contains" [ref=f1e598]
                      - cell "registration" [ref=f1e599]
                      - cell "IRDAI List I — non-medical item" [ref=f1e600]
                      - cell [ref=f1e601]:
                        - button "Remove registration" [ref=f1e602] [cursor=pointer]
                    - row [ref=f1e607]:
                      - cell "Description contains" [ref=f1e608]
                      - cell "admission kit" [ref=f1e609]
                      - cell "IRDAI List I — non-medical item" [ref=f1e610]
                      - cell [ref=f1e611]:
                        - button "Remove admission kit" [ref=f1e612] [cursor=pointer]
                    - row [ref=f1e617]:
                      - cell "Description contains" [ref=f1e618]
                      - cell "toiletr" [ref=f1e619]
                      - cell "IRDAI List I — non-medical item" [ref=f1e620]
                      - cell [ref=f1e621]:
                        - button "Remove toiletr" [ref=f1e622] [cursor=pointer]
                    - row [ref=f1e627]:
                      - cell "Description contains" [ref=f1e628]
                      - cell "cosmetic" [ref=f1e629]
                      - cell "IRDAI List I — non-medical item" [ref=f1e630]
                      - cell [ref=f1e631]:
                        - button "Remove cosmetic" [ref=f1e632] [cursor=pointer]
                    - row [ref=f1e637]:
                      - cell "Description contains" [ref=f1e638]
                      - cell "attendant" [ref=f1e639]
                      - cell "IRDAI List I — non-medical item" [ref=f1e640]
                      - cell [ref=f1e641]:
                        - button "Remove attendant" [ref=f1e642] [cursor=pointer]
                    - row [ref=f1e647]:
                      - cell "Description contains" [ref=f1e648]
                      - cell "telephone" [ref=f1e649]
                      - cell "IRDAI List I — non-medical item" [ref=f1e650]
                      - cell [ref=f1e651]:
                        - button "Remove telephone" [ref=f1e652] [cursor=pointer]
                    - row [ref=f1e657]:
                      - cell "Description contains" [ref=f1e658]
                      - cell "television" [ref=f1e659]
                      - cell "IRDAI List I — non-medical item" [ref=f1e660]
                      - cell [ref=f1e661]:
                        - button "Remove television" [ref=f1e662] [cursor=pointer]
                    - row [ref=f1e667]:
                      - cell "Description contains" [ref=f1e668]
                      - cell "baby food" [ref=f1e669]
                      - cell "IRDAI List I — non-medical item" [ref=f1e670]
                      - cell [ref=f1e671]:
                        - button "Remove baby food" [ref=f1e672] [cursor=pointer]
                    - row [ref=f1e677]:
                      - cell "Description contains" [ref=f1e678]
                      - cell "diaper" [ref=f1e679]
                      - cell "IRDAI List I — non-medical item" [ref=f1e680]
                      - cell [ref=f1e681]:
                        - button "Remove diaper" [ref=f1e682] [cursor=pointer]
                    - row [ref=f1e687]:
                      - cell "Description contains" [ref=f1e688]
                      - cell "sanitary pad" [ref=f1e689]
                      - cell "IRDAI List I — non-medical item" [ref=f1e690]
                      - cell [ref=f1e691]:
                        - button "Remove sanitary pad" [ref=f1e692] [cursor=pointer]
                    - row [ref=f1e697]:
                      - cell "Description contains" [ref=f1e698]
                      - cell "slipper" [ref=f1e699]
                      - cell "IRDAI List I — non-medical item" [ref=f1e700]
                      - cell [ref=f1e701]:
                        - button "Remove slipper" [ref=f1e702] [cursor=pointer]
                    - row [ref=f1e707]:
                      - cell "Description contains" [ref=f1e708]
                      - cell "comb" [ref=f1e709]
                      - cell "IRDAI List I — non-medical item" [ref=f1e710]
                      - cell [ref=f1e711]:
                        - button "Remove comb" [ref=f1e712] [cursor=pointer]
                    - row [ref=f1e717]:
                      - cell "Description contains" [ref=f1e718]
                      - cell "documentation charge" [ref=f1e719]
                      - cell "IRDAI List I — non-medical item" [ref=f1e720]
                      - cell [ref=f1e721]:
                        - button "Remove documentation charge" [ref=f1e722] [cursor=pointer]
                    - row [ref=f1e727]:
                      - cell "Description contains" [ref=f1e728]
                      - cell "medical records charge" [ref=f1e729]
                      - cell "IRDAI List I — non-medical item" [ref=f1e730]
                      - cell [ref=f1e731]:
                        - button "Remove medical records charge" [ref=f1e732] [cursor=pointer]
                    - row [ref=f1e737]:
                      - cell "Description contains" [ref=f1e738]
                      - cell "birth certificate" [ref=f1e739]
                      - cell "IRDAI List I — non-medical item" [ref=f1e740]
                      - cell [ref=f1e741]:
                        - button "Remove birth certificate" [ref=f1e742] [cursor=pointer]
                    - row [ref=f1e747]:
                      - cell "Description contains" [ref=f1e748]
                      - cell "death certificate" [ref=f1e749]
                      - cell "IRDAI List I — non-medical item" [ref=f1e750]
                      - cell [ref=f1e751]:
                        - button "Remove death certificate" [ref=f1e752] [cursor=pointer]
                - form "Add a non-payable item" [ref=f1e757]:
                  - generic [ref=f1e758]:
                    - generic [ref=f1e759]:
                      - generic [ref=f1e760]: Match
                      - combobox "Match" [ref=f1e762] [cursor=pointer]: Description contains
                    - generic [ref=f1e763]:
                      - generic [ref=f1e764]: Value
                      - textbox "Value" [ref=f1e766]
                    - generic [ref=f1e767]:
                      - generic [ref=f1e768]: Reason
                      - textbox "Reason" [ref=f1e770]
                    - button "Add" [ref=f1e771] [cursor=pointer]
                    - button "Save list" [ref=f1e774] [cursor=pointer]
              - paragraph [ref=f1e777]: Auto-Billing
              - paragraph [ref=f1e778]: When enabled, invoices are automatically created or updated when services are completed. Charges use the Charge Master and Rate Plans for pricing.
              - generic [ref=f1e780]:
                - switch "OPD Consultation Auto-charge when an OPD visit is completed" [ref=f1e781]
                - generic [aria-hidden] [ref=f1e782] [cursor=pointer]
                - generic [ref=f1e785] [cursor=pointer]:
                  - generic [ref=f1e786]: OPD Consultation
                  - paragraph [ref=f1e787]: Auto-charge when an OPD visit is completed
              - generic [ref=f1e789]:
                - switch "Lab Tests Auto-charge when a lab order is completed" [ref=f1e790]
                - generic [aria-hidden] [ref=f1e791] [cursor=pointer]
                - generic [ref=f1e794] [cursor=pointer]:
                  - generic [ref=f1e795]: Lab Tests
                  - paragraph [ref=f1e796]: Auto-charge when a lab order is completed
              - generic [ref=f1e798]:
                - switch "Pharmacy Dispensing Auto-charge when a pharmacy order is dispensed" [ref=f1e799]
                - generic [aria-hidden] [ref=f1e800] [cursor=pointer]
                - generic [ref=f1e803] [cursor=pointer]:
                  - generic [ref=f1e804]: Pharmacy Dispensing
                  - paragraph [ref=f1e805]: Auto-charge when a pharmacy order is dispensed
              - generic [ref=f1e807]:
                - switch "Radiology Exams Auto-charge when a radiology order is completed" [ref=f1e808]
                - generic [aria-hidden] [ref=f1e809] [cursor=pointer]
                - generic [ref=f1e812] [cursor=pointer]:
                  - generic [ref=f1e813]: Radiology Exams
                  - paragraph [ref=f1e814]: Auto-charge when a radiology order is completed
              - generic [ref=f1e816]:
                - switch "IPD Room Charges Auto-charge room/bed fees on patient discharge" [ref=f1e817]
                - generic [aria-hidden] [ref=f1e818] [cursor=pointer]
                - generic [ref=f1e821] [cursor=pointer]:
                  - generic [ref=f1e822]: IPD Room Charges
                  - paragraph [ref=f1e823]: Auto-charge room/bed fees on patient discharge
              - paragraph [ref=f1e824]: Room-category pricing
              - generic [ref=f1e826]:
                - 'switch "Charges differ by room category (differential billing) On (the default): an insurer may cut room-linked charges in proportion when a patient takes a room above the policy limit, and the desk warns before allocating. Off: this hospital charges the same in every room, so IRDAI allows no such cut." [checked] [ref=f1e827]'
                - generic [aria-hidden] [ref=f1e828] [cursor=pointer]
                - generic [ref=f1e831] [cursor=pointer]:
                  - generic [ref=f1e832]: Charges differ by room category (differential billing)
                  - paragraph [ref=f1e833]: "On (the default): an insurer may cut room-linked charges in proportion when a patient takes a room above the policy limit, and the desk warns before allocating. Off: this hospital charges the same in every room, so IRDAI allows no such cut."
              - form "Pre-auth alerts" [ref=f1e835]:
                - generic [ref=f1e836]:
                  - paragraph [ref=f1e837]: Pre-auth alerts
                  - paragraph [ref=f1e838]: An insured inpatient's running bill against the pre-auth's approved amount. The insurance desk is warned at this share and again when the bill passes the approval, so it can ask for an enhancement in time.
                  - generic [ref=f1e839]:
                    - generic [ref=f1e840]:
                      - generic [ref=f1e841]: Warn at this share of the approval (%)
                      - generic [ref=f1e842]:
                        - textbox "Warn at this share of the approval (%)" [ref=f1e843]: "80"
                        - generic [ref=f1e845]:
                          - button [aria-hidden] [ref=f1e846] [cursor=pointer]
                          - button [aria-hidden] [ref=f1e849] [cursor=pointer]
                    - button "Save" [ref=f1e852] [cursor=pointer]
            - generic [ref=f1e855]:
              - paragraph [ref=f1e856]: Currencies
              - paragraph [ref=f1e857]: The rupee rate for each foreign currency the hospital bills in, by the date it applies from. The counter quotes and converts foreign-currency bills against these.
              - alert [ref=f1e858]:
                - generic [ref=f1e859]: No exchange rates are set yet.
              - generic [ref=f1e866]:
                - generic [ref=f1e867]:
                  - generic [ref=f1e868]:
                    - generic [ref=f1e869]: Currency
                    - combobox "Currency" [ref=f1e871] [cursor=pointer]: USD
                  - generic [ref=f1e872]:
                    - generic [ref=f1e873]: Rupees per unit
                    - generic [ref=f1e874]:
                      - textbox "Rupees per unit" [ref=f1e875]
                      - generic [ref=f1e877]:
                        - button [aria-hidden] [ref=f1e878] [cursor=pointer]
                        - button [aria-hidden] [ref=f1e881] [cursor=pointer]
                  - generic [ref=f1e884]:
                    - generic [ref=f1e885]: Applies from
                    - textbox "Applies from" [ref=f1e887]
                  - generic [ref=f1e888]:
                    - generic [ref=f1e889]: Source (optional)
                    - textbox "Source (optional)" [ref=f1e891]:
                      - /placeholder: e.g. RBI reference rate
                - button "Add rate" [ref=f1e893] [cursor=pointer]
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e896]
```

# Test source

```ts
  1  | /**
  2  |  * The details a bill prints come from a screen, not the database: an
  3  |  * administrator sets the GSTIN, drug licence numbers and UPI ID on Billing
  4  |  * settings, and they stay. A printed bill's QR opens a public page that
  5  |  * confirms the bill — and refuses a code it didn't print.
  6  |  */
  7  | import { api } from "../helpers/api";
  8  | import { expect, test } from "./support/world";
  9  | 
  10 | test("bill details are set on screen and a bill verifies publicly by its code", async ({
  11 |   hospital,
  12 | }) => {
  13 |   const suffix = crypto.randomUUID().slice(0, 6).toUpperCase();
  14 |   const licence = `TN-20B-${suffix} / TN-21B-${suffix}`;
  15 |   await hospital.setting("billing", "drug_licence", null);
  16 |   await hospital.upiVpa("");
  17 | 
  18 |   const admin = await hospital.asAdmin();
  19 |   await admin.goto("/billing");
  20 |   await admin.getByRole("tab", { name: "Settings" }).click();
  21 |   const licenceField = admin.getByLabel("Drug licence numbers");
  22 |   await licenceField.fill(licence);
  23 |   await licenceField.blur();
  24 |   const upi = admin.getByLabel("UPI ID");
  25 |   await upi.fill("hospital@okaxis");
  26 |   await upi.blur();
  27 |   await expect
  28 |     .poll(async () => {
  29 |       const rows = await api<Array<{ key: string; value: unknown }>>(
  30 |         hospital.admin,
  31 |         "GET",
  32 |         "/api/setup/settings?category=billing",
  33 |       );
  34 |       return rows.find((r) => r.key === "drug_licence")?.value;
  35 |     })
  36 |     .toBe(licence);
  37 |   await admin.reload();
  38 |   await admin.getByRole("tab", { name: "Settings" }).click();
  39 |   await expect(admin.getByLabel("Drug licence numbers")).toHaveValue(licence);
  40 |   await expect(admin.getByLabel("UPI ID")).toHaveValue("hospital@okaxis");
  41 | 
  42 |   // A bill, and the code its QR carries.
  43 |   const patient = await api<{ id: string }>(hospital.admin, "POST", "/api/patients", {
  44 |     first_name: "Verify",
  45 |     last_name: `Bill${suffix}`,
  46 |     gender: "female",
  47 |     date_of_birth: "1990-01-01",
  48 |     phone: `98${String(Date.now()).slice(-8)}`,
  49 |   });
  50 |   const invoice = await api<{ id: string; invoice_number: string }>(
  51 |     hospital.admin,
  52 |     "POST",
  53 |     "/api/billing/invoices",
  54 |     { patient_id: patient.id },
  55 |   );
  56 |   const printed = await api<{ verify_url: string | null }>(
  57 |     hospital.admin,
  58 |     "GET",
  59 |     `/api/print-data/gst-invoice/${invoice.id}`,
  60 |   );
> 61 |   expect(printed.verify_url, "every printed bill carries its verification link").toBeTruthy();
     |                                                                                  ^ Error: every printed bill carries its verification link
  62 |   const link = new URL(printed.verify_url ?? "");
  63 | 
  64 |   const visitor = await hospital.asPublic();
  65 |   await visitor.goto(`/verify/bill${link.search}`);
  66 |   await expect(visitor.getByText("Genuine")).toBeVisible();
  67 |   await expect(visitor.getByText(`Bill ${invoice.invoice_number}`, { exact: false })).toBeVisible();
  68 |   await visitor.goto(`/verify/bill?n=${encodeURIComponent(invoice.invoice_number)}&c=000000`);
  69 |   await expect(visitor.getByText("This bill could not be verified")).toBeVisible();
  70 | });
  71 | 
```