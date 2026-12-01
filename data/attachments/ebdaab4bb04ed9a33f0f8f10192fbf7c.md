# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/ui-journeys.spec.ts >> UI journeys and action surfaces >> lab_technician can reach Lab workspace and see actionable UI
- Location: e2e/scenarios/ui-journeys.spec.ts:379:5

# Error details

```
Test timeout of 30000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=f2e3]:
  - banner [ref=f2e4]:
    - generic [ref=f2e5]:
      - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f2e10]:
        - separator [ref=f2e11]
        - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
          - generic [ref=f2e13]:
            - paragraph [ref=f2e18]: Search...
            - generic [ref=f2e19]: ⌘K
        - button "Help" [ref=f2e20] [cursor=pointer]
        - button "Notes" [ref=f2e25] [cursor=pointer]
        - button "Notifications" [ref=f2e31] [cursor=pointer]
        - generic [ref=f2e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f2e47] [cursor=pointer]
        - separator [ref=f2e55]
        - generic [ref=f2e56] [cursor=pointer]:
          - generic [ref=f2e57]: E
          - generic [ref=f2e59]:
            - paragraph [ref=f2e60]: E2E Lab Technician mx52g2xx
            - paragraph [ref=f2e61]: lab technician
  - navigation [ref=f2e62]:
    - generic [ref=f2e65]:
      - generic [ref=f2e66]:
        - heading "Laboratory (LIS)" [level=2] [ref=f2e71]
        - link "All apps" [ref=f2e72] [cursor=pointer]:
          - /url: /home
        - separator [ref=f2e80]
      - link [ref=f2e82] [cursor=pointer]:
        - /url: /lab
        - generic [aria-hidden] [ref=f2e85]: Lab
        - generic [ref=f2e86]: Laboratory
        - button "Add to favourites" [ref=f2e88]
    - generic [ref=f2e92]:
      - separator
      - button "Collapse" [ref=f2e94] [cursor=pointer]:
        - paragraph [ref=f2e99]: Collapse
      - paragraph [ref=f2e101]: v3.35.6 · e89b185 · Dec 1, 2026
  - main [ref=f2e102]:
    - navigation "Breadcrumb" [ref=f2e104]:
      - list [ref=f2e105]:
        - listitem [ref=f2e106]:
          - generic [ref=f2e107]: Laboratory
    - generic [ref=f2e109]:
      - generic [ref=f2e112]:
        - generic [aria-hidden] [ref=f2e113]: Lab
        - generic [ref=f2e114]:
          - heading "Laboratory" [level=1] [ref=f2e115]
          - paragraph [ref=f2e116]: Lab orders, results, QC & compliance
      - generic [ref=f2e117]:
        - tablist [ref=f2e118]:
          - tab "Orders" [selected] [ref=f2e119] [cursor=pointer]
          - tab "Test Catalog" [ref=f2e121] [cursor=pointer]
          - tab "Panels / Profiles" [ref=f2e123] [cursor=pointer]
          - tab "Phlebotomy" [ref=f2e125] [cursor=pointer]
          - tab "Sample Mgmt" [ref=f2e127] [cursor=pointer]
          - tab "Dispatch" [ref=f2e129] [cursor=pointer]
          - tab "QC & Compliance" [ref=f2e131] [cursor=pointer]
          - tab "Specialized" [ref=f2e133] [cursor=pointer]
          - tab "B2B" [ref=f2e135] [cursor=pointer]
          - tab "Outsourced" [ref=f2e137] [cursor=pointer]
          - tab "Analyser review" [ref=f2e139] [cursor=pointer]
          - tab "Calculators" [ref=f2e141] [cursor=pointer]
        - tabpanel "Orders" [ref=f2e143]:
          - generic [ref=f2e144]:
            - generic [ref=f2e145] [cursor=pointer]:
              - paragraph [ref=f2e146]: Ordered
              - paragraph [ref=f2e147]: "1"
            - generic [ref=f2e148] [cursor=pointer]:
              - paragraph [ref=f2e149]: Sample Collected
              - paragraph [ref=f2e150]: "0"
            - generic [ref=f2e151] [cursor=pointer]:
              - paragraph [ref=f2e152]: Processing
              - paragraph [ref=f2e153]: "0"
            - generic [ref=f2e154] [cursor=pointer]:
              - paragraph [ref=f2e155]: Completed
              - paragraph [ref=f2e156]: "0"
            - generic [ref=f2e157] [cursor=pointer]:
              - paragraph [ref=f2e158]: Verified
              - paragraph [ref=f2e159]: "0"
            - generic [ref=f2e160] [cursor=pointer]:
              - paragraph [ref=f2e161]: Cancelled
              - paragraph [ref=f2e162]: "0"
          - generic [ref=f2e163]:
            - textbox "Search lab orders" [ref=f2e170]:
              - /placeholder: Patient, UHID, phone, test or barcode
            - combobox "Status" [ref=f2e173] [cursor=pointer]
            - combobox "Priority" [ref=f2e176] [cursor=pointer]
          - generic [ref=f2e177]:
            - button "New Order" [ref=f2e181] [cursor=pointer]
            - separator [ref=f2e186]
            - table [ref=f2e188]:
              - rowgroup [ref=f2e189]:
                - row [ref=f2e190]:
                  - columnheader "Patient" [ref=f2e191]
                  - columnheader "Test" [ref=f2e193]
                  - columnheader "Priority" [ref=f2e195]
                  - columnheader "Status" [ref=f2e197]
                  - columnheader [ref=f2e199]
                  - columnheader "Report" [ref=f2e200]
                  - columnheader "Ordered" [ref=f2e202]
                  - columnheader "Actions" [ref=f2e204]
              - rowgroup [ref=f2e206]:
                - row [ref=f2e207]:
                  - cell [ref=f2e208]:
                    - generic [ref=f2e209]:
                      - paragraph [ref=f2e210]: Smoke Patient
                      - generic "Female patient" [ref=f2e211]: F
                  - cell [ref=f2e216]:
                    - generic [ref=f2e217]:
                      - paragraph [ref=f2e218]: AFB Smear (Acid-Fast Bacilli)
                      - paragraph [ref=f2e219]: AFB_SMEAR
                  - cell "routine" [ref=f2e220]
                  - cell "ordered" [ref=f2e225]
                  - cell [ref=f2e231]
                  - cell [ref=f2e232]:
                    - paragraph [ref=f2e233]: —
                  - cell [ref=f2e234]:
                    - paragraph [ref=f2e235]: 12/1/2026
                  - cell [ref=f2e236]:
                    - button "View details" [ref=f2e238] [cursor=pointer]
            - separator [ref=f2e243]
            - paragraph [ref=f2e245]: Showing 1–1 of 1 items
```