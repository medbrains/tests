# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-patient-registration.spec.ts >> Patient Registration — UI >> receptionist fills and submits registration form; UHID appears in patient list
- Location: e2e/scenarios/ui-patient-registration.spec.ts:32:3

# Error details

```
Test timeout of 30000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=f3e3]:
  - banner [ref=f3e4]:
    - generic [ref=f3e5]:
      - paragraph [ref=f3e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f3e10]:
        - separator [ref=f3e11]
        - button "Search... ⌘K" [ref=f3e12] [cursor=pointer]:
          - generic [ref=f3e13]:
            - paragraph [ref=f3e18]: Search...
            - generic [ref=f3e19]: ⌘K
        - button "Help" [ref=f3e20] [cursor=pointer]
        - button "Notes" [ref=f3e25] [cursor=pointer]
        - button "Notifications" [ref=f3e31] [cursor=pointer]
        - generic [ref=f3e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f3e47] [cursor=pointer]
        - separator [ref=f3e55]
        - generic [ref=f3e56] [cursor=pointer]:
          - generic [ref=f3e57]: E
          - generic [ref=f3e59]:
            - paragraph [ref=f3e60]: E2E Receptionist mxboluud
            - paragraph [ref=f3e61]: receptionist
  - navigation [ref=f3e62]:
    - generic [ref=f3e65]:
      - generic [ref=f3e66]:
        - heading "Patient Registration" [level=2] [ref=f3e74]
        - link "All apps" [ref=f3e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f3e83]
      - generic [ref=f3e84]:
        - link [ref=f3e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f3e88]: Pt
          - generic [ref=f3e89]: Patients
          - button "Add to favourites" [ref=f3e91]
        - link [ref=f3e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f3e98]: TB
          - generic [ref=f3e99]: Token Board
          - button "Add to favourites" [ref=f3e101]
        - link [ref=f3e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f3e108]: TC
          - generic [ref=f3e109]: Token Console
          - button "Add to favourites" [ref=f3e111]
        - link [ref=f3e115] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f3e118]: FO
          - generic [ref=f3e119]: Front Office
          - button "Add to favourites" [ref=f3e121]
        - link [ref=f3e125] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f3e131]: Queues
          - button "Add to favourites" [ref=f3e133]
    - generic [ref=f3e137]:
      - separator
      - button "Collapse" [ref=f3e139] [cursor=pointer]:
        - paragraph [ref=f3e144]: Collapse
      - paragraph [ref=f3e146]: v3.35.8 · e05b055 · Dec 6, 2026
  - main [ref=f3e147]:
    - navigation "Breadcrumb" [ref=f3e149]:
      - list [ref=f3e150]:
        - listitem [ref=f3e151]:
          - generic [ref=f3e152]: Patients
    - generic [ref=f3e154]:
      - generic [ref=f3e157]:
        - generic [aria-hidden] [ref=f3e158]: Pt
        - generic [ref=f3e159]:
          - heading "Patients" [level=1] [ref=f3e160]
          - paragraph [ref=f3e161]: Registration & records
      - generic [ref=f3e163]:
        - generic [ref=f3e164]:
          - paragraph [ref=f3e165]: Patient directory
          - generic [ref=f3e166]: 1 record
        - generic [ref=f3e168]:
          - generic [ref=f3e169]:
            - combobox "Search by" [ref=f3e172] [cursor=pointer]: All
            - textbox "Search patients by name, phone, UHID or Aadhaar" [active] [ref=f3e179]:
              - /placeholder: Search by name, phone, UHID or Aadhaar
              - text: Shanri
          - button "Register Patient" [ref=f3e180] [cursor=pointer]
      - generic [ref=f3e187]:
        - table [ref=f3e189]:
          - rowgroup [ref=f3e190]:
            - row [ref=f3e191]:
              - columnheader [ref=f3e192] [cursor=pointer]:
                - button "Sort by UHID" [ref=f3e193]:
                  - generic [ref=f3e194]: UHID
              - columnheader [ref=f3e198] [cursor=pointer]:
                - button "Sort by Name" [ref=f3e199]:
                  - generic [ref=f3e200]: Name
              - columnheader "Age / sex" [ref=f3e204]
              - columnheader [ref=f3e206] [cursor=pointer]:
                - button "Sort by Phone" [ref=f3e207]:
                  - generic [ref=f3e208]: Phone
              - columnheader [ref=f3e212] [cursor=pointer]:
                - button "Sort by Blood Group" [ref=f3e213]:
                  - generic [ref=f3e214]: Blood Group
              - columnheader [ref=f3e218] [cursor=pointer]:
                - button "Sort by Category" [ref=f3e219]:
                  - generic [ref=f3e220]: Category
              - columnheader [ref=f3e224] [cursor=pointer]:
                - button "Sort by Status" [ref=f3e225]:
                  - generic [ref=f3e226]: Status
              - columnheader "Payment" [ref=f3e230]
              - columnheader "Next Actions" [ref=f3e232]
              - columnheader [ref=f3e234]
          - rowgroup [ref=f3e235]:
            - row [ref=f3e236] [cursor=pointer]:
              - cell [ref=f3e237]:
                - paragraph [ref=f3e238]: UHID-00012
              - cell [ref=f3e239]:
                - paragraph [ref=f3e241]: Shanri Shanandev
              - cell [ref=f3e242]:
                - generic [ref=f3e243]:
                  - paragraph [ref=f3e244]: 35y · M
                  - paragraph [ref=f3e245]: Jan 01, 1991
              - cell "+91 9110243319" [ref=f3e246]
              - cell [ref=f3e247]:
                - paragraph [ref=f3e248]: "-"
              - cell "General" [ref=f3e249]
              - cell "Registered" [ref=f3e255]
              - cell [ref=f3e261]:
                - paragraph [ref=f3e262]: "-"
              - cell [ref=f3e263]:
                - button "Actions" [ref=f3e264]
              - cell [ref=f3e270]:
                - generic [ref=f3e271]:
                  - button "Print ID card for UHID-00012" [ref=f3e272]
                  - button "Full profile" [ref=f3e277]
        - separator [ref=f3e284]
        - paragraph [ref=f3e286]: Showing 1–1 of 1 items
```