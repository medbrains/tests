# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-rx-journey.spec.ts >> a Schedule X controlled drug is refused without a witness, the refusal is filed, and the witnessed dispense reaches the NDPS register
- Location: e2e/journeys/pharmacy-rx-journey.spec.ts:350:1

# Error details

```
Test timeout of 300000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=e10]:
        - separator [ref=e11]
        - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
          - generic [ref=e13]:
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin my4667xj
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good morning, E2E Super Admin my4667xj
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Sat, Dec 26, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - link [ref=e98] [cursor=pointer]:
          - /url: /opd
          - paragraph [ref=e100]: "1"
          - generic [ref=e107]:
            - paragraph [ref=e109]: OPD queue
            - paragraph [ref=e114]: Longest wait 4 min
      - region "Favourites" [ref=e115]:
        - generic [ref=e117]:
          - heading "Favourites" [level=2] [ref=e118]
          - paragraph [ref=e119]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e120]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e121]:
        - generic [ref=e122]:
          - heading "Your apps" [level=2] [ref=e124]
          - generic [ref=e125]:
            - button "All" [ref=e126] [cursor=pointer]
            - button "Clinical" [ref=e129] [cursor=pointer]
            - button "Diagnostics" [ref=e132] [cursor=pointer]
            - button "Operations" [ref=e135] [cursor=pointer]
        - generic [ref=e138]:
          - link [ref=e140] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e147]: Patient Registration
          - link [ref=e149] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e155]: Billing & Finance
          - link [ref=e157] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e163]: OPD / Outpatient
          - link [ref=e165] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e171]: IPD / Inpatient
          - link [ref=e173] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e177]: Laboratory (LIS)
          - link [ref=e179] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e184]: Pharmacy
          - link [ref=e186] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e193]: Operation Theatre
          - link [ref=e195] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e201]: Emergency / Casualty
          - link [ref=e203] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e209]: Nursing Station
          - link [ref=e211] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e216]: Human Resources
          - link [ref=e218] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e224]: Inventory & Stores
          - link [ref=e226] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e234]: Reports & Analytics
          - link [ref=e236] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e244]: Maternity
          - link [ref=e246] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e251]: Ophthalmology
          - link [ref=e253] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e258]: Dental
          - link [ref=e260] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e265]: Cath Lab
          - link [ref=e267] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e274]: Endoscopy
          - link [ref=e276] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e285]: Psychiatry
          - link [ref=e287] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e294]: Palliative Care
          - link [ref=e296] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e303]: Physical Medicine & Rehabilitation
          - link [ref=e305] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e311]: Other Specialties
          - link [ref=e313] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e318]: Admin
        - paragraph [ref=e319]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
```