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
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tab', { name: 'Settings' })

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
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Hospital Admin mxx1gf1g
            - paragraph [ref=f1e62]: hospital admin
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Billing & Finance" [level=2] [ref=f1e72]
        - link "All apps" [ref=f1e73] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e81]
      - generic [ref=f1e82]:
        - link [ref=f1e83] [cursor=pointer]:
          - /url: /billing
          - generic [aria-hidden] [ref=f1e86]: Bil
          - generic [ref=f1e87]: Billing
          - button "Add to favourites" [ref=f1e89]
        - link [ref=f1e93] [cursor=pointer]:
          - /url: /my-earnings
          - generic [aria-hidden] [ref=f1e96]: Ern
          - generic [ref=f1e97]: My Earnings
          - button "Add to favourites" [ref=f1e99]
        - link [ref=f1e103] [cursor=pointer]:
          - /url: /billing/doctor-payouts
          - generic [aria-hidden] [ref=f1e106]: DPy
          - generic [ref=f1e107]: Doctor Payouts
          - button "Add to favourites" [ref=f1e109]
        - link [ref=f1e113] [cursor=pointer]:
          - /url: /insurance
          - generic [aria-hidden] [ref=f1e116]: Ins
          - generic [ref=f1e117]: Insurance & TPA
          - button "Add to favourites" [ref=f1e119]
    - generic [ref=f1e123]:
      - separator
      - button "Collapse" [ref=f1e125] [cursor=pointer]:
        - paragraph [ref=f1e130]: Collapse
      - paragraph [ref=f1e132]: v3.36.1 · 781d226 · Dec 21, 2026
  - main [ref=f1e133]:
    - navigation "Breadcrumb" [ref=f1e135]:
      - list [ref=f1e136]:
        - listitem [ref=f1e137]:
          - generic [ref=f1e138]: Billing
    - generic [ref=f1e140]:
      - generic [ref=f1e142]:
        - generic [ref=f1e143]:
          - generic [aria-hidden] [ref=f1e144]: Bil
          - generic [ref=f1e145]:
            - heading "Billing" [level=1] [ref=f1e146]
            - paragraph [ref=f1e147]: Invoices and payments
        - generic [ref=f1e149]:
          - button "Worklist" [ref=f1e150] [cursor=pointer]
          - button "TPA pipeline" [ref=f1e158] [cursor=pointer]
          - button "Cashier counter" [ref=f1e164] [cursor=pointer]
          - button "New Invoice" [ref=f1e172] [cursor=pointer]
      - generic [ref=f1e177]:
        - generic [ref=f1e178]:
          - tablist [ref=f1e179]:
            - tab "Invoices" [selected] [ref=f1e180] [cursor=pointer]
            - tab "Advances" [ref=f1e186] [cursor=pointer]
            - tab "Refunds & Credits" [ref=f1e192] [cursor=pointer]
            - tab "Insurance Claims" [ref=f1e198] [cursor=pointer]
            - tab "EMI / Installments" [ref=f1e204] [cursor=pointer]
            - tab "Corporate" [ref=f1e209] [cursor=pointer]
          - button "More (17)" [ref=f1e215] [cursor=pointer]
        - tabpanel "Invoices" [ref=f1e221]:
          - combobox "Status" [ref=f1e225] [cursor=pointer]
          - generic [ref=f1e226]:
            - table [ref=f1e228]:
              - rowgroup [ref=f1e229]:
                - row [ref=f1e230]:
                  - columnheader [ref=f1e231] [cursor=pointer]:
                    - 'button "Sort by Invoice #" [ref=f1e232]':
                      - generic [ref=f1e233]: "Invoice #"
                  - columnheader "Patient" [ref=f1e237]
                  - columnheader [ref=f1e239] [cursor=pointer]:
                    - button "Sort by Status" [ref=f1e240]:
                      - generic [ref=f1e241]: Status
                  - columnheader [ref=f1e245] [cursor=pointer]:
                    - button "Sort by Total" [ref=f1e246]:
                      - generic [ref=f1e247]: Total
                  - columnheader "Paid" [ref=f1e251]
                  - columnheader "Balance" [ref=f1e253]
                  - columnheader "Date" [ref=f1e255]
                  - columnheader "Actions" [ref=f1e257]
              - rowgroup [ref=f1e259]:
                - row [ref=f1e260]:
                  - cell [ref=f1e261]:
                    - paragraph [ref=f1e262]: INV-000014
                  - cell [ref=f1e263]:
                    - generic [ref=f1e264]:
                      - generic [ref=f1e265]:
                        - paragraph [ref=f1e266]: E2E1797843580622 Patient1797843580622
                        - generic "Male patient" [ref=f1e267]: M
                      - paragraph [ref=f1e273]: UHID-00025
                  - cell "Draft Auto" [ref=f1e274]:
                    - generic [ref=f1e275]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e276]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e279]': Auto
                  - cell [ref=f1e282]:
                    - paragraph [ref=f1e283]: ₹0.00
                  - cell [ref=f1e284]:
                    - paragraph [ref=f1e286]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e287]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e288]':
                      - generic [ref=f1e290]: ₹0.00
                      - generic [ref=f1e291]: Settled
                  - cell [ref=f1e292]:
                    - paragraph [ref=f1e293]: 12/21/2026
                  - cell [ref=f1e294]:
                    - generic [ref=f1e295]:
                      - button "Open invoice INV-000014" [ref=f1e296] [cursor=pointer]
                      - button "Print INV-000014" [ref=f1e301] [cursor=pointer]
                      - button "Clone" [ref=f1e307] [cursor=pointer]
                - row [ref=f1e312]:
                  - cell [ref=f1e313]:
                    - paragraph [ref=f1e314]: INV-000013
                  - cell [ref=f1e315]:
                    - generic [ref=f1e316]:
                      - generic [ref=f1e317]:
                        - paragraph [ref=f1e318]: E2E1797843580819 Patient1797843580819
                        - generic "Male patient" [ref=f1e319]: M
                      - paragraph [ref=f1e325]: UHID-00024
                  - cell "Draft Auto" [ref=f1e326]:
                    - generic [ref=f1e327]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e328]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e331]': Auto
                  - cell [ref=f1e334]:
                    - paragraph [ref=f1e335]: ₹0.00
                  - cell [ref=f1e336]:
                    - paragraph [ref=f1e338]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e339]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e340]':
                      - generic [ref=f1e342]: ₹0.00
                      - generic [ref=f1e343]: Settled
                  - cell [ref=f1e344]:
                    - paragraph [ref=f1e345]: 12/21/2026
                  - cell [ref=f1e346]:
                    - generic [ref=f1e347]:
                      - button "Open invoice INV-000013" [ref=f1e348] [cursor=pointer]
                      - button "Print INV-000013" [ref=f1e353] [cursor=pointer]
                      - button "Clone" [ref=f1e359] [cursor=pointer]
                - row [ref=f1e364]:
                  - cell [ref=f1e365]:
                    - paragraph [ref=f1e366]: INV-000012
                  - cell [ref=f1e367]:
                    - generic [ref=f1e368]:
                      - generic [ref=f1e369]:
                        - paragraph [ref=f1e370]: E2E1797843579917 Patient1797843579917
                        - generic "Male patient" [ref=f1e371]: M
                      - paragraph [ref=f1e377]: UHID-00023
                  - cell "Draft Auto" [ref=f1e378]:
                    - generic [ref=f1e379]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e380]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e383]': Auto
                  - cell [ref=f1e386]:
                    - paragraph [ref=f1e387]: ₹0.00
                  - cell [ref=f1e388]:
                    - paragraph [ref=f1e390]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e391]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e392]':
                      - generic [ref=f1e394]: ₹0.00
                      - generic [ref=f1e395]: Settled
                  - cell [ref=f1e396]:
                    - paragraph [ref=f1e397]: 12/21/2026
                  - cell [ref=f1e398]:
                    - generic [ref=f1e399]:
                      - button "Open invoice INV-000012" [ref=f1e400] [cursor=pointer]
                      - button "Print INV-000012" [ref=f1e405] [cursor=pointer]
                      - button "Clone" [ref=f1e411] [cursor=pointer]
                - row [ref=f1e416]:
                  - cell [ref=f1e417]:
                    - paragraph [ref=f1e418]: INV-000011
                  - cell [ref=f1e419]:
                    - generic [ref=f1e420]:
                      - generic [ref=f1e421]:
                        - paragraph [ref=f1e422]: E2E1797843579292 Patient1797843579292
                        - generic "Male patient" [ref=f1e423]: M
                      - paragraph [ref=f1e429]: UHID-00022
                  - cell "Draft Auto" [ref=f1e430]:
                    - generic [ref=f1e431]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e432]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e435]': Auto
                  - cell [ref=f1e438]:
                    - paragraph [ref=f1e439]: ₹0.00
                  - cell [ref=f1e440]:
                    - paragraph [ref=f1e442]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e443]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e444]':
                      - generic [ref=f1e446]: ₹0.00
                      - generic [ref=f1e447]: Settled
                  - cell [ref=f1e448]:
                    - paragraph [ref=f1e449]: 12/21/2026
                  - cell [ref=f1e450]:
                    - generic [ref=f1e451]:
                      - button "Open invoice INV-000011" [ref=f1e452] [cursor=pointer]
                      - button "Print INV-000011" [ref=f1e457] [cursor=pointer]
                      - button "Clone" [ref=f1e463] [cursor=pointer]
                - row [ref=f1e468]:
                  - cell [ref=f1e469]:
                    - paragraph [ref=f1e470]: INV-000010
                  - cell [ref=f1e471]:
                    - generic [ref=f1e472]:
                      - generic [ref=f1e473]:
                        - paragraph [ref=f1e474]: Anri Anriya
                        - generic "Female patient" [ref=f1e475]: F
                      - paragraph [ref=f1e480]: UHID-00006
                  - cell "Draft Auto" [ref=f1e481]:
                    - generic [ref=f1e482]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e483]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e486]': Auto
                  - cell [ref=f1e489]:
                    - paragraph [ref=f1e490]: ₹950.00
                  - cell [ref=f1e491]:
                    - paragraph [ref=f1e493]: ₹0.00
                  - cell "₹950.00 Balance due" [ref=f1e494]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e495]':
                      - generic [ref=f1e497]: ₹950.00
                      - generic [ref=f1e498]: Balance due
                  - cell [ref=f1e499]:
                    - paragraph [ref=f1e500]: 12/21/2026
                  - cell [ref=f1e501]:
                    - generic [ref=f1e502]:
                      - button "Open invoice INV-000010" [ref=f1e503] [cursor=pointer]
                      - button "Print INV-000010" [ref=f1e508] [cursor=pointer]
                      - button "Clone" [ref=f1e514] [cursor=pointer]
                - row [ref=f1e519]:
                  - cell [ref=f1e520]:
                    - paragraph [ref=f1e521]: INV-000009
                  - cell [ref=f1e522]:
                    - generic [ref=f1e523]:
                      - generic [ref=f1e524]:
                        - paragraph [ref=f1e525]: Rara Thaluan
                        - generic "Female patient" [ref=f1e526]: F
                      - paragraph [ref=f1e531]: UHID-00005
                  - cell "Draft Auto" [ref=f1e532]:
                    - generic [ref=f1e533]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e534]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e537]': Auto
                  - cell [ref=f1e540]:
                    - paragraph [ref=f1e541]: ₹950.00
                  - cell [ref=f1e542]:
                    - paragraph [ref=f1e544]: ₹0.00
                  - cell "₹950.00 Balance due" [ref=f1e545]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e546]':
                      - generic [ref=f1e548]: ₹950.00
                      - generic [ref=f1e549]: Balance due
                  - cell [ref=f1e550]:
                    - paragraph [ref=f1e551]: 12/21/2026
                  - cell [ref=f1e552]:
                    - generic [ref=f1e553]:
                      - button "Open invoice INV-000009" [ref=f1e554] [cursor=pointer]
                      - button "Print INV-000009" [ref=f1e559] [cursor=pointer]
                      - button "Clone" [ref=f1e565] [cursor=pointer]
                - row [ref=f1e570]:
                  - cell [ref=f1e571]:
                    - paragraph [ref=f1e572]: INV-000008
                  - cell [ref=f1e573]:
                    - generic [ref=f1e574]:
                      - generic [ref=f1e575]:
                        - paragraph [ref=f1e576]: E2E1797843322175 Patient1797843322175
                        - generic "Male patient" [ref=f1e577]: M
                      - paragraph [ref=f1e583]: UHID-00004
                  - cell "Draft Auto" [ref=f1e584]:
                    - generic [ref=f1e585]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e586]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e589]': Auto
                  - cell [ref=f1e592]:
                    - paragraph [ref=f1e593]: ₹350.00
                  - cell [ref=f1e594]:
                    - paragraph [ref=f1e596]: ₹0.00
                  - cell "₹350.00 Balance due" [ref=f1e597]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e598]':
                      - generic [ref=f1e600]: ₹350.00
                      - generic [ref=f1e601]: Balance due
                  - cell [ref=f1e602]:
                    - paragraph [ref=f1e603]: 12/21/2026
                  - cell [ref=f1e604]:
                    - generic [ref=f1e605]:
                      - button "Open invoice INV-000008" [ref=f1e606] [cursor=pointer]
                      - button "Print INV-000008" [ref=f1e611] [cursor=pointer]
                      - button "Clone" [ref=f1e617] [cursor=pointer]
                - row [ref=f1e622]:
                  - cell [ref=f1e623]:
                    - paragraph [ref=f1e624]: INV-000007
                  - cell [ref=f1e625]:
                    - generic [ref=f1e626]:
                      - generic [ref=f1e627]:
                        - paragraph [ref=f1e628]: E2E1797843322175 Patient1797843322175
                        - generic "Male patient" [ref=f1e629]: M
                      - paragraph [ref=f1e635]: UHID-00004
                  - cell "Draft Auto" [ref=f1e636]:
                    - generic [ref=f1e637]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e638]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e641]': Auto
                  - cell [ref=f1e644]:
                    - paragraph [ref=f1e645]: ₹0.00
                  - cell [ref=f1e646]:
                    - paragraph [ref=f1e648]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e649]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e650]':
                      - generic [ref=f1e652]: ₹0.00
                      - generic [ref=f1e653]: Settled
                  - cell [ref=f1e654]:
                    - paragraph [ref=f1e655]: 12/21/2026
                  - cell [ref=f1e656]:
                    - generic [ref=f1e657]:
                      - button "Open invoice INV-000007" [ref=f1e658] [cursor=pointer]
                      - button "Print INV-000007" [ref=f1e663] [cursor=pointer]
                      - button "Clone" [ref=f1e669] [cursor=pointer]
                - row [ref=f1e674]:
                  - cell [ref=f1e675]:
                    - paragraph [ref=f1e676]: INV-000006
                  - cell [ref=f1e677]:
                    - generic [ref=f1e678]:
                      - generic [ref=f1e679]:
                        - paragraph [ref=f1e680]: E2E1797843314393 Patient1797843314393
                        - generic "Male patient" [ref=f1e681]: M
                      - paragraph [ref=f1e687]: UHID-00003
                  - cell "Draft Auto" [ref=f1e688]:
                    - generic [ref=f1e689]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e690]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e693]': Auto
                  - cell [ref=f1e696]:
                    - paragraph [ref=f1e697]: ₹350.00
                  - cell [ref=f1e698]:
                    - paragraph [ref=f1e700]: ₹0.00
                  - cell "₹350.00 Balance due" [ref=f1e701]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e702]':
                      - generic [ref=f1e704]: ₹350.00
                      - generic [ref=f1e705]: Balance due
                  - cell [ref=f1e706]:
                    - paragraph [ref=f1e707]: 12/21/2026
                  - cell [ref=f1e708]:
                    - generic [ref=f1e709]:
                      - button "Open invoice INV-000006" [ref=f1e710] [cursor=pointer]
                      - button "Print INV-000006" [ref=f1e715] [cursor=pointer]
                      - button "Clone" [ref=f1e721] [cursor=pointer]
                - row [ref=f1e726]:
                  - cell [ref=f1e727]:
                    - paragraph [ref=f1e728]: INV-000005
                  - cell [ref=f1e729]:
                    - generic [ref=f1e730]:
                      - generic [ref=f1e731]:
                        - paragraph [ref=f1e732]: E2E1797843314393 Patient1797843314393
                        - generic "Male patient" [ref=f1e733]: M
                      - paragraph [ref=f1e739]: UHID-00003
                  - cell "Draft Auto" [ref=f1e740]:
                    - generic [ref=f1e741]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e742]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e745]': Auto
                  - cell [ref=f1e748]:
                    - paragraph [ref=f1e749]: ₹0.00
                  - cell [ref=f1e750]:
                    - paragraph [ref=f1e752]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e753]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e754]':
                      - generic [ref=f1e756]: ₹0.00
                      - generic [ref=f1e757]: Settled
                  - cell [ref=f1e758]:
                    - paragraph [ref=f1e759]: 12/21/2026
                  - cell [ref=f1e760]:
                    - generic [ref=f1e761]:
                      - button "Open invoice INV-000005" [ref=f1e762] [cursor=pointer]
                      - button "Print INV-000005" [ref=f1e767] [cursor=pointer]
                      - button "Clone" [ref=f1e773] [cursor=pointer]
                - row [ref=f1e778]:
                  - cell [ref=f1e779]:
                    - paragraph [ref=f1e780]: INV-000004
                  - cell [ref=f1e781]:
                    - generic [ref=f1e782]:
                      - generic [ref=f1e783]:
                        - paragraph [ref=f1e784]: E2E1797843303875 Patient1797843303875
                        - generic "Male patient" [ref=f1e785]: M
                      - paragraph [ref=f1e791]: UHID-00002
                  - cell "Draft Auto" [ref=f1e792]:
                    - generic [ref=f1e793]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e794]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e797]': Auto
                  - cell [ref=f1e800]:
                    - paragraph [ref=f1e801]: ₹350.00
                  - cell [ref=f1e802]:
                    - paragraph [ref=f1e804]: ₹0.00
                  - cell "₹350.00 Balance due" [ref=f1e805]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e806]':
                      - generic [ref=f1e808]: ₹350.00
                      - generic [ref=f1e809]: Balance due
                  - cell [ref=f1e810]:
                    - paragraph [ref=f1e811]: 12/21/2026
                  - cell [ref=f1e812]:
                    - generic [ref=f1e813]:
                      - button "Open invoice INV-000004" [ref=f1e814] [cursor=pointer]
                      - button "Print INV-000004" [ref=f1e819] [cursor=pointer]
                      - button "Clone" [ref=f1e825] [cursor=pointer]
                - row [ref=f1e830]:
                  - cell [ref=f1e831]:
                    - paragraph [ref=f1e832]: INV-000003
                  - cell [ref=f1e833]:
                    - generic [ref=f1e834]:
                      - generic [ref=f1e835]:
                        - paragraph [ref=f1e836]: E2E1797843303875 Patient1797843303875
                        - generic "Male patient" [ref=f1e837]: M
                      - paragraph [ref=f1e843]: UHID-00002
                  - cell "Draft Auto" [ref=f1e844]:
                    - generic [ref=f1e845]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e846]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e849]': Auto
                  - cell [ref=f1e852]:
                    - paragraph [ref=f1e853]: ₹0.00
                  - cell [ref=f1e854]:
                    - paragraph [ref=f1e856]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e857]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e858]':
                      - generic [ref=f1e860]: ₹0.00
                      - generic [ref=f1e861]: Settled
                  - cell [ref=f1e862]:
                    - paragraph [ref=f1e863]: 12/21/2026
                  - cell [ref=f1e864]:
                    - generic [ref=f1e865]:
                      - button "Open invoice INV-000003" [ref=f1e866] [cursor=pointer]
                      - button "Print INV-000003" [ref=f1e871] [cursor=pointer]
                      - button "Clone" [ref=f1e877] [cursor=pointer]
                - row [ref=f1e882]:
                  - cell [ref=f1e883]:
                    - paragraph [ref=f1e884]: INV-000002
                  - cell [ref=f1e885]:
                    - generic [ref=f1e886]:
                      - generic [ref=f1e887]:
                        - paragraph [ref=f1e888]: E2E1797843291493 Patient1797843291493
                        - generic "Male patient" [ref=f1e889]: M
                      - paragraph [ref=f1e895]: UHID-00001
                  - cell "Draft Auto" [ref=f1e896]:
                    - generic [ref=f1e897]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e898]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e901]': Auto
                  - cell [ref=f1e904]:
                    - paragraph [ref=f1e905]: ₹350.00
                  - cell [ref=f1e906]:
                    - paragraph [ref=f1e908]: ₹0.00
                  - cell "₹350.00 Balance due" [ref=f1e909]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e910]':
                      - generic [ref=f1e912]: ₹350.00
                      - generic [ref=f1e913]: Balance due
                  - cell [ref=f1e914]:
                    - paragraph [ref=f1e915]: 12/21/2026
                  - cell [ref=f1e916]:
                    - generic [ref=f1e917]:
                      - button "Open invoice INV-000002" [ref=f1e918] [cursor=pointer]
                      - button "Print INV-000002" [ref=f1e923] [cursor=pointer]
                      - button "Clone" [ref=f1e929] [cursor=pointer]
                - row [ref=f1e934]:
                  - cell [ref=f1e935]:
                    - paragraph [ref=f1e936]: INV-000001
                  - cell [ref=f1e937]:
                    - generic [ref=f1e938]:
                      - generic [ref=f1e939]:
                        - paragraph [ref=f1e940]: E2E1797843291493 Patient1797843291493
                        - generic "Male patient" [ref=f1e941]: M
                      - paragraph [ref=f1e947]: UHID-00001
                  - cell "Draft Auto" [ref=f1e948]:
                    - generic [ref=f1e949]:
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e950]': Draft
                      - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e953]': Auto
                  - cell [ref=f1e956]:
                    - paragraph [ref=f1e957]: ₹0.00
                  - cell [ref=f1e958]:
                    - paragraph [ref=f1e960]: ₹0.00
                  - cell "₹0.00 Settled" [ref=f1e961]:
                    - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e962]':
                      - generic [ref=f1e964]: ₹0.00
                      - generic [ref=f1e965]: Settled
                  - cell [ref=f1e966]:
                    - paragraph [ref=f1e967]: 12/21/2026
                  - cell [ref=f1e968]:
                    - generic [ref=f1e969]:
                      - button "Open invoice INV-000001" [ref=f1e970] [cursor=pointer]
                      - button "Print INV-000001" [ref=f1e975] [cursor=pointer]
                      - button "Clone" [ref=f1e981] [cursor=pointer]
                - row [ref=f1e986]:
                  - cell [ref=f1e987]:
                    - paragraph [ref=f1e988]: INV-CANONICAL-1
                  - cell [ref=f1e989]:
                    - generic [ref=f1e990]:
                      - generic [ref=f1e991]:
                        - paragraph [ref=f1e992]: Smoke Patient
                        - generic "Female patient" [ref=f1e993]: F
                      - paragraph [ref=f1e998]: UH-CANONICAL-1
                  - cell "Issued" [ref=f1e999]:
                    - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e1001]': Issued
                  - cell [ref=f1e1004]:
                    - paragraph [ref=f1e1005]: ₹500.00
                  - cell [ref=f1e1006]:
                    - paragraph [ref=f1e1008]: ₹0.00
                  - cell "₹500.00 Balance due" [ref=f1e1009]:
                    - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e1010]':
                      - generic [ref=f1e1012]: ₹500.00
                      - generic [ref=f1e1013]: Balance due
                  - cell [ref=f1e1014]:
                    - paragraph [ref=f1e1015]: 12/21/2026
                  - cell [ref=f1e1016]:
                    - generic [ref=f1e1017]:
                      - button "Open invoice INV-CANONICAL-1" [ref=f1e1018] [cursor=pointer]
                      - button "Print INV-CANONICAL-1" [ref=f1e1023] [cursor=pointer]
                      - button "Clone" [ref=f1e1029] [cursor=pointer]
            - separator [ref=f1e1034]
            - paragraph [ref=f1e1036]: Showing 1–15 of 15 items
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
> 28 |   await adminPage.getByRole("tab", { name: "Settings" }).click();
     |                                                          ^ Error: locator.click: Target page, context or browser has been closed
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
  90 |     page.context().waitForEvent("page"),
  91 |     page.getByRole("menuitem", { name: "Generate & open PDF" }).click(),
  92 |   ]);
  93 |   expect(rendered.status()).toBe(200);
  94 | });
  95 | 
```