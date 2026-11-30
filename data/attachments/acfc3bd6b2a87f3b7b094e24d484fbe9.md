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
            - paragraph [ref=e18]: Search...
            - generic [ref=e19]: ⌘K
        - button "Help" [ref=e20] [cursor=pointer]
        - button "Notes" [ref=e25] [cursor=pointer]
        - button "Notifications" [ref=e31] [cursor=pointer]
        - generic [ref=e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=e47] [cursor=pointer]
        - separator [ref=e55]
        - generic [ref=e56] [cursor=pointer]:
          - generic [ref=e57]: E
          - generic [ref=e59]:
            - paragraph [ref=e60]: E2E Super Admin mx36ns2b
            - paragraph [ref=e61]: super admin
  - main [ref=e62]:
    - generic [ref=e64]:
      - region "Waiting for you" [ref=e65]:
        - generic [ref=e66]:
          - heading "Waiting for you" [level=1] [ref=e67]
          - paragraph [ref=e68]: Across your apps · updated a moment ago
        - link [ref=e72] [cursor=pointer]:
          - /url: /opd
          - paragraph [ref=e73]: "1"
          - paragraph [ref=e74]: OPD queue
          - paragraph [ref=e76]: Longest wait 4 min
      - region "Favourites" [ref=e77]:
        - generic [ref=e78]:
          - heading "Favourites" [level=2] [ref=e79]
          - paragraph [ref=e80]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e81]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e82]:
        - heading "Your apps" [level=2] [ref=e84]
        - generic [ref=e85]:
          - link [ref=e87] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e94]: Patient Registration
          - link [ref=e96] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e102]: Billing & Finance
          - link [ref=e104] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e110]: OPD / Outpatient
          - link [ref=e112] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e118]: IPD / Inpatient
          - link [ref=e120] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e124]: Laboratory (LIS)
          - link [ref=e126] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e131]: Pharmacy
          - link [ref=e133] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e140]: Operation Theatre
          - link [ref=e142] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e148]: Emergency / Casualty
          - link [ref=e150] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e156]: Nursing Station
          - link [ref=e158] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e163]: Human Resources
          - link [ref=e165] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e171]: Inventory & Stores
          - link [ref=e173] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e181]: Reports & Analytics
          - link [ref=e183] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e191]: Maternity
          - link [ref=e193] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e198]: Ophthalmology
          - link [ref=e200] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e205]: Dental
          - link [ref=e207] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e212]: Cath Lab
          - link [ref=e214] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e221]: Endoscopy
          - link [ref=e223] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e232]: Psychiatry
          - link [ref=e234] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e241]: Palliative Care
          - link [ref=e243] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e250]: Physical Medicine & Rehabilitation
          - link [ref=e252] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e258]: Other Specialties
          - link [ref=e260] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e265]: Admin
        - paragraph [ref=e266]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
  - button "Open MedBrains assistant (drag to reposition)" [ref=e267]
```