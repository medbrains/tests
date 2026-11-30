# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/campaign-attribution.spec.ts >> a patient registered through a campaign is counted for it
- Location: e2e/journeys/campaign-attribution.spec.ts:12:1

# Error details

```
Test timeout of 30000ms exceeded.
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
          - generic [ref=f1e57]: M
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: Mkt DF1D19
            - paragraph [ref=f1e61]: marketing executive
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Core" [level=2] [ref=f1e73]
        - link "All apps" [ref=f1e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e82]
      - generic [ref=f1e83]:
        - link [ref=f1e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f1e87]: DB
          - generic [ref=f1e88]: Dashboard
          - button "Add to favourites" [ref=f1e90]
        - link [ref=f1e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f1e100]: Approvals
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f1e109]: HP
          - generic [ref=f1e110]: Health Pulse
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=f1e123]: Marketing
          - button "Add to favourites" [ref=f1e125]
      - separator [ref=f1e130]
    - generic [ref=f1e131]:
      - separator
      - button "Collapse" [ref=f1e133] [cursor=pointer]:
        - paragraph [ref=f1e138]: Collapse
      - paragraph [ref=f1e140]: v3.35.6 · 8f5c7a7 · Nov 30, 2026
  - main [ref=f1e141]:
    - navigation "Breadcrumb" [ref=f1e143]:
      - list [ref=f1e144]:
        - listitem [ref=f1e145]:
          - generic [ref=f1e146]: Marketing
    - generic [ref=f1e148]:
      - generic [ref=f1e152]:
        - heading "Marketing" [level=1] [ref=f1e153]
        - paragraph [ref=f1e154]: Campaigns, enquiries and outreach — the acquisition side of the practice
      - generic [ref=f1e155]:
        - tablist [ref=f1e156]:
          - tab "Enquiries" [ref=f1e157] [cursor=pointer]
          - tab "Callbacks" [ref=f1e159] [cursor=pointer]
          - tab "Campaigns" [selected] [ref=f1e161] [cursor=pointer]
          - tab "Cohorts" [ref=f1e163] [cursor=pointer]
          - tab "Outreach" [ref=f1e165] [cursor=pointer]
          - tab "Funnel" [ref=f1e167] [cursor=pointer]
          - tab "Channels" [ref=f1e169] [cursor=pointer]
          - tab "Distribution" [ref=f1e171] [cursor=pointer]
          - tab "Settings" [ref=f1e173] [cursor=pointer]
        - tabpanel "Campaigns" [ref=f1e175]:
          - generic [ref=f1e176]:
            - button "New campaign" [active] [ref=f1e178] [cursor=pointer]
            - table [ref=f1e185]:
              - rowgroup [ref=f1e186]:
                - row [ref=f1e187]:
                  - columnheader "Campaign" [ref=f1e188]
                  - columnheader "Channel" [ref=f1e190]
                  - columnheader "Source" [ref=f1e192]
                  - columnheader "Spend" [ref=f1e194]
                  - columnheader "Ran" [ref=f1e196]
                  - columnheader "Status" [ref=f1e198]
                  - columnheader [ref=f1e200]
              - rowgroup [ref=f1e201]:
                - row [ref=f1e202]:
                  - cell [ref=f1e203]:
                    - paragraph [ref=f1e204]: Knee clinic DF1D19
                  - cell [ref=f1e205]:
                    - paragraph [ref=f1e206]: Google Ads
                  - cell [ref=f1e207]:
                    - paragraph [ref=f1e208]: newspaper
                  - cell [ref=f1e209]:
                    - paragraph [ref=f1e210]: INR 0
                  - cell [ref=f1e211]:
                    - paragraph [ref=f1e212]: — → open
                  - cell "Active" [ref=f1e213]
                  - cell [ref=f1e216]:
                    - button "Edit Knee clinic DF1D19" [ref=f1e217] [cursor=pointer]
                - row [ref=f1e222]:
                  - cell [ref=f1e223]:
                    - paragraph [ref=f1e224]: Knee clinic FADD29
                  - cell [ref=f1e225]:
                    - paragraph [ref=f1e226]: Google Ads
                  - cell [ref=f1e227]:
                    - paragraph [ref=f1e228]: newspaper
                  - cell [ref=f1e229]:
                    - paragraph [ref=f1e230]: INR 0
                  - cell [ref=f1e231]:
                    - paragraph [ref=f1e232]: — → open
                  - cell "Active" [ref=f1e233]
                  - cell [ref=f1e236]:
                    - button "Edit Knee clinic FADD29" [ref=f1e237] [cursor=pointer]
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e242]
```