# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/help-button.spec.ts >> Help opens the guide at this screen's page
- Location: e2e/journeys/help-button.spec.ts:7:1

# Error details

```
Error: expect(page).toHaveURL(expected) failed

Expected pattern: /\/help\/clinical\/home-visit-case-sheet\/$/
Received string:  "http://localhost:5173/help/user-guides/nurse/home-visit-case-sheet/"
Timeout: 10000ms

Call log:
  - Expect "toHaveURL" with timeout 10000ms
    23 × locator resolved to <html>…</html>
       - unexpected value "http://localhost:5173/help/user-guides/nurse/home-visit-case-sheet/"

```

# Page snapshot

```yaml
- generic [ref=e1]:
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
          - button "Help" [active] [ref=e21] [cursor=pointer]
          - button "Notes" [ref=e26] [cursor=pointer]
          - button "Notifications" [ref=e32] [cursor=pointer]
          - generic [ref=e37] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=e48] [cursor=pointer]
          - separator [ref=e56]
          - generic [ref=e57] [cursor=pointer]:
            - generic [ref=e58]: E
            - generic [ref=e60]:
              - paragraph [ref=e61]: E2E Super Admin mxu43ftn
              - paragraph [ref=e62]: super admin
    - navigation [ref=e63]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - heading "Core" [level=2] [ref=e74]
          - link "All apps" [ref=e75] [cursor=pointer]:
            - /url: /home
          - separator [ref=e83]
        - generic [ref=e84]:
          - link [ref=e85] [cursor=pointer]:
            - /url: /dashboard
            - generic [aria-hidden] [ref=e88]: DB
            - generic [ref=e89]: Dashboard
            - button "Add to favourites" [ref=e91]
          - link [ref=e95] [cursor=pointer]:
            - /url: /approvals
            - generic [ref=e101]: Approvals
            - button "Add to favourites" [ref=e103]
          - link [ref=e107] [cursor=pointer]:
            - /url: /health-pulse
            - generic [aria-hidden] [ref=e110]: HP
            - generic [ref=e111]: Health Pulse
            - button "Add to favourites" [ref=e113]
          - link [ref=e117] [cursor=pointer]:
            - /url: /health-intel
            - generic [aria-hidden] [ref=e120]: HI
            - generic [ref=e121]: Health intelligence
            - button "Add to favourites" [ref=e123]
          - link [ref=e127] [cursor=pointer]:
            - /url: /order-sets
            - generic [aria-hidden] [ref=e130]: OS
            - generic [ref=e131]: Order Sets
            - button "Add to favourites" [ref=e133]
          - link [ref=e137] [cursor=pointer]:
            - /url: /home-healthcare
            - generic [ref=e145]: Home healthcare
            - button "Add to favourites" [ref=e147]
          - link [ref=e151] [cursor=pointer]:
            - /url: /home-visits
            - generic [ref=e157]: Home visits
            - button "Add to favourites" [ref=e159]
          - link [ref=e163] [cursor=pointer]:
            - /url: /care-view
            - generic [aria-hidden] [ref=e166]: CV
            - generic [ref=e167]: Care View
            - button "Add to favourites" [ref=e169]
          - link [ref=e173] [cursor=pointer]:
            - /url: /communications
            - generic [aria-hidden] [ref=e176]: Com
            - generic [ref=e177]: Communications
            - button "Add to favourites" [ref=e179]
          - link [ref=e183] [cursor=pointer]:
            - /url: /camp
            - generic [aria-hidden] [ref=e186]: Cmp
            - generic [ref=e187]: Camp Management
            - button "Add to favourites" [ref=e189]
          - link [ref=e193] [cursor=pointer]:
            - /url: /housekeeping
            - generic [aria-hidden] [ref=e196]: HK
            - generic [ref=e197]: Housekeeping
            - button "Add to favourites" [ref=e199]
          - link [ref=e203] [cursor=pointer]:
            - /url: /facilities
            - generic [aria-hidden] [ref=e206]: Fac
            - generic [ref=e207]: Facilities Management
            - button "Add to favourites" [ref=e209]
          - link [ref=e213] [cursor=pointer]:
            - /url: /security
            - generic [aria-hidden] [ref=e216]: Sec
            - generic [ref=e217]: Security
            - button "Add to favourites" [ref=e219]
          - link [ref=e223] [cursor=pointer]:
            - /url: /security/intelligence
            - generic [ref=e229]: Security intelligence
            - button "Add to favourites" [ref=e231]
          - link [ref=e235] [cursor=pointer]:
            - /url: /security/medbrains-access
            - generic [ref=e241]: MedBrains access
            - button "Add to favourites" [ref=e243]
          - link [ref=e247] [cursor=pointer]:
            - /url: /mrd
            - generic [aria-hidden] [ref=e250]: MRD
            - generic [ref=e251]: Medical Records
            - button "Add to favourites" [ref=e253]
          - link [ref=e257] [cursor=pointer]:
            - /url: /clinical-kb
            - generic [aria-hidden] [ref=e260]: KB
            - generic [ref=e261]: Clinical Knowledge
            - button "Add to favourites" [ref=e263]
          - link [ref=e267] [cursor=pointer]:
            - /url: /uhi-requests
            - generic [ref=e273]: UHI requests
            - button "Add to favourites" [ref=e275]
          - link [ref=e279] [cursor=pointer]:
            - /url: /marketing
            - generic [ref=e286]: Marketing
            - button "Add to favourites" [ref=e288]
          - link [ref=e292] [cursor=pointer]:
            - /url: /quality
            - generic [aria-hidden] [ref=e295]: QA
            - generic [ref=e296]: Quality
            - button "Add to favourites" [ref=e298]
          - link [ref=e302] [cursor=pointer]:
            - /url: /infection-control
            - generic [aria-hidden] [ref=e305]: IC
            - generic [ref=e306]: Infection Control
            - button "Add to favourites" [ref=e308]
          - link [ref=e312] [cursor=pointer]:
            - /url: /regulatory
            - generic [aria-hidden] [ref=e315]: Reg
            - generic [ref=e316]: Regulatory Compliance
            - button "Add to favourites" [ref=e318]
          - link [ref=e322] [cursor=pointer]:
            - /url: /privacy-compliance
            - generic [aria-hidden] [ref=e325]: DP
            - generic [ref=e326]: Privacy & CERT-In
            - button "Add to favourites" [ref=e328]
          - link [ref=e332] [cursor=pointer]:
            - /url: /abdm/dashboard
            - generic [ref=e339]: ABDM dashboard
            - button "Add to favourites" [ref=e341]
          - link [ref=e345] [cursor=pointer]:
            - /url: /audit
            - generic [aria-hidden] [ref=e348]: Aud
            - generic [ref=e349]: Audit Trail
            - button "Add to favourites" [ref=e351]
          - link [ref=e355] [cursor=pointer]:
            - /url: /terminology/snomed
            - generic [ref=e368]: SNOMED CT
            - button "Add to favourites" [ref=e370]
          - link [ref=e374] [cursor=pointer]:
            - /url: /occupational-health
            - generic [aria-hidden] [ref=e377]: OH
            - generic [ref=e378]: Occupational Health
            - button "Add to favourites" [ref=e380]
        - generic [ref=e384]:
          - separator [ref=e385]
          - button "Admin" [ref=e387] [cursor=pointer]:
            - generic [aria-hidden] [ref=e390]: Usr
      - generic [ref=e395]:
        - separator
        - button "Collapse" [ref=e397] [cursor=pointer]:
          - paragraph [ref=e402]: Collapse
        - paragraph [ref=e404]: v3.36.1 · 43b8f32 · Dec 19, 2026
    - main [ref=e405]:
      - navigation "Breadcrumb" [ref=e407]:
        - list [ref=e408]:
          - listitem [ref=e409]:
            - generic [ref=e410]: Home visits
      - generic [ref=e412]:
        - generic [ref=e414]:
          - generic [ref=e421]:
            - heading "Home visits" [level=1] [ref=e422]
            - paragraph [ref=e423]: Daily home-care round — schedule, assign nurses & track
          - button "Schedule visit" [ref=e425] [cursor=pointer]
        - generic [ref=e430]:
          - generic [ref=e431]: Date
          - textbox "Date" [ref=e433]: December 19, 2026
        - heading "No home visits scheduled for this date." [level=4] [ref=e438]
  - generic:
    - tooltip "Help for this screen"
```

# Test source

```ts
  1  | /**
  2  |  * Help opens the user guide at the page for the screen you are on, and at its
  3  |  * front page where the screen has none.
  4  |  */
  5  | import { expect, test } from "./support/world";
  6  | 
  7  | test("Help opens the guide at this screen's page", async ({ hospital }) => {
  8  |   const page = await hospital.asAdmin();
  9  |   await page.goto("/home-visits");
  10 |   const [guide] = await Promise.all([
  11 |     page.waitForEvent("popup"),
  12 |     page.getByRole("button", { name: "Help" }).click(),
  13 |   ]);
> 14 |   await expect(guide).toHaveURL(/\/help\/clinical\/home-visit-case-sheet\/$/);
     |                       ^ Error: expect(page).toHaveURL(expected) failed
  15 | 
  16 |   await page.goto("/dashboard");
  17 |   const [front] = await Promise.all([
  18 |     page.waitForEvent("popup"),
  19 |     page.getByRole("button", { name: "Help" }).click(),
  20 |   ]);
  21 |   await expect(front).toHaveURL(/\/help\/$/);
  22 | });
  23 | 
```