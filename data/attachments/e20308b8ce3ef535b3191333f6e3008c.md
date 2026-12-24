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
          - generic [ref=e31]:
            - generic [ref=e32]: "1"
            - button "Notifications" [ref=e33] [cursor=pointer]
          - generic [ref=e38] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=e49] [cursor=pointer]
          - separator [ref=e57]
          - generic [ref=e58] [cursor=pointer]:
            - generic [ref=e59]: E
            - generic [ref=e61]:
              - paragraph [ref=e62]: E2E Super Admin my1b6whi
              - paragraph [ref=e63]: super admin
    - navigation [ref=e64]:
      - generic [ref=e67]:
        - generic [ref=e68]:
          - heading "Core" [level=2] [ref=e75]
          - link "All apps" [ref=e76] [cursor=pointer]:
            - /url: /home
          - separator [ref=e84]
        - generic [ref=e85]:
          - link [ref=e86] [cursor=pointer]:
            - /url: /dashboard
            - generic [aria-hidden] [ref=e89]: DB
            - generic [ref=e90]: Dashboard
            - button "Add to favourites" [ref=e92]
          - link [ref=e96] [cursor=pointer]:
            - /url: /approvals
            - generic [ref=e102]: Approvals
            - button "Add to favourites" [ref=e104]
          - link [ref=e108] [cursor=pointer]:
            - /url: /backups
            - generic [aria-hidden] [ref=e111]: Bkp
            - generic [ref=e112]: Backups & Sync
            - button "Add to favourites" [ref=e114]
          - link [ref=e118] [cursor=pointer]:
            - /url: /health-pulse
            - generic [aria-hidden] [ref=e121]: HP
            - generic [ref=e122]: Health Pulse
            - button "Add to favourites" [ref=e124]
          - link [ref=e128] [cursor=pointer]:
            - /url: /health-intel
            - generic [aria-hidden] [ref=e131]: HI
            - generic [ref=e132]: Health intelligence
            - button "Add to favourites" [ref=e134]
          - link [ref=e138] [cursor=pointer]:
            - /url: /order-sets
            - generic [aria-hidden] [ref=e141]: OS
            - generic [ref=e142]: Order Sets
            - button "Add to favourites" [ref=e144]
          - link [ref=e148] [cursor=pointer]:
            - /url: /home-healthcare
            - generic [ref=e156]: Home healthcare
            - button "Add to favourites" [ref=e158]
          - link [ref=e162] [cursor=pointer]:
            - /url: /home-visits
            - generic [ref=e168]: Home visits
            - button "Add to favourites" [ref=e170]
          - link [ref=e174] [cursor=pointer]:
            - /url: /care-view
            - generic [aria-hidden] [ref=e177]: CV
            - generic [ref=e178]: Care View
            - button "Add to favourites" [ref=e180]
          - link [ref=e184] [cursor=pointer]:
            - /url: /communications
            - generic [aria-hidden] [ref=e187]: Com
            - generic [ref=e188]: Communications
            - button "Add to favourites" [ref=e190]
          - link [ref=e194] [cursor=pointer]:
            - /url: /camp
            - generic [aria-hidden] [ref=e197]: Cmp
            - generic [ref=e198]: Camp Management
            - button "Add to favourites" [ref=e200]
          - link [ref=e204] [cursor=pointer]:
            - /url: /housekeeping
            - generic [aria-hidden] [ref=e207]: HK
            - generic [ref=e208]: Housekeeping
            - button "Add to favourites" [ref=e210]
          - link [ref=e214] [cursor=pointer]:
            - /url: /facilities
            - generic [aria-hidden] [ref=e217]: Fac
            - generic [ref=e218]: Facilities Management
            - button "Add to favourites" [ref=e220]
          - link [ref=e224] [cursor=pointer]:
            - /url: /security
            - generic [aria-hidden] [ref=e227]: Sec
            - generic [ref=e228]: Security
            - button "Add to favourites" [ref=e230]
          - link [ref=e234] [cursor=pointer]:
            - /url: /security/intelligence
            - generic [ref=e240]: Security intelligence
            - button "Add to favourites" [ref=e242]
          - link [ref=e246] [cursor=pointer]:
            - /url: /security/medbrains-access
            - generic [ref=e252]: MedBrains access
            - button "Add to favourites" [ref=e254]
          - link [ref=e258] [cursor=pointer]:
            - /url: /mrd
            - generic [aria-hidden] [ref=e261]: MRD
            - generic [ref=e262]: Medical Records
            - button "Add to favourites" [ref=e264]
          - link [ref=e268] [cursor=pointer]:
            - /url: /clinical-kb
            - generic [aria-hidden] [ref=e271]: KB
            - generic [ref=e272]: Clinical Knowledge
            - button "Add to favourites" [ref=e274]
          - link [ref=e278] [cursor=pointer]:
            - /url: /uhi-requests
            - generic [ref=e284]: UHI requests
            - button "Add to favourites" [ref=e286]
          - link [ref=e290] [cursor=pointer]:
            - /url: /marketing
            - generic [ref=e297]: Marketing
            - button "Add to favourites" [ref=e299]
          - link [ref=e303] [cursor=pointer]:
            - /url: /quality
            - generic [aria-hidden] [ref=e306]: QA
            - generic [ref=e307]: Quality
            - button "Add to favourites" [ref=e309]
          - link [ref=e313] [cursor=pointer]:
            - /url: /infection-control
            - generic [aria-hidden] [ref=e316]: IC
            - generic [ref=e317]: Infection Control
            - button "Add to favourites" [ref=e319]
          - link [ref=e323] [cursor=pointer]:
            - /url: /regulatory
            - generic [aria-hidden] [ref=e326]: Reg
            - generic [ref=e327]: Regulatory Compliance
            - button "Add to favourites" [ref=e329]
          - link [ref=e333] [cursor=pointer]:
            - /url: /privacy-compliance
            - generic [aria-hidden] [ref=e336]: DP
            - generic [ref=e337]: Privacy & CERT-In
            - button "Add to favourites" [ref=e339]
          - link [ref=e343] [cursor=pointer]:
            - /url: /abdm/dashboard
            - generic [ref=e350]: ABDM dashboard
            - button "Add to favourites" [ref=e352]
          - link [ref=e356] [cursor=pointer]:
            - /url: /audit
            - generic [aria-hidden] [ref=e359]: Aud
            - generic [ref=e360]: Audit Trail
            - button "Add to favourites" [ref=e362]
          - link [ref=e366] [cursor=pointer]:
            - /url: /terminology/snomed
            - generic [ref=e379]: SNOMED CT
            - button "Add to favourites" [ref=e381]
          - link [ref=e385] [cursor=pointer]:
            - /url: /occupational-health
            - generic [aria-hidden] [ref=e388]: OH
            - generic [ref=e389]: Occupational Health
            - button "Add to favourites" [ref=e391]
        - generic [ref=e395]:
          - separator [ref=e396]
          - button "Admin" [ref=e398] [cursor=pointer]:
            - generic [aria-hidden] [ref=e401]: Usr
      - generic [ref=e406]:
        - separator
        - button "Collapse" [ref=e408] [cursor=pointer]:
          - paragraph [ref=e413]: Collapse
        - paragraph [ref=e415]: v3.36.1 · d1567a4 · Dec 24, 2026
    - main [ref=e416]:
      - navigation "Breadcrumb" [ref=e418]:
        - list [ref=e419]:
          - listitem [ref=e420]:
            - generic [ref=e421]: Home visits
      - generic [ref=e423]:
        - generic [ref=e425]:
          - generic [ref=e432]:
            - heading "Home visits" [level=1] [ref=e433]
            - paragraph [ref=e434]: Daily home-care round — schedule, assign nurses & track
          - button "Schedule visit" [ref=e436] [cursor=pointer]
        - generic [ref=e441]:
          - generic [ref=e442]: Date
          - textbox "Date" [ref=e444]: December 24, 2026
        - heading "No home visits scheduled for this date." [level=4] [ref=e449]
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