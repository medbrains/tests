# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: robustness/crawl.spec.ts >> super_admin: every page in their sidebar opens and works
- Location: e2e/robustness/crawl.spec.ts:80:3

# Error details

```
Test timeout of 600000ms exceeded.
```

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  getByRole('status', { name: 'Loading page' })
Expected: 0
Received: 1

Call log:
  - Expect "toHaveCount" getByRole('status', { name: 'Loading page' }) with timeout 20000ms
  - waiting for getByRole('status', { name: 'Loading page' })
    9 × locator resolved to 1 element
      - unexpected value "1"
  - Test timeout of 600000ms exceeded.

```

# Page snapshot

```yaml
- generic [ref=f48e3]:
  - banner [ref=f48e4]:
    - generic [ref=f48e5]:
      - paragraph [ref=f48e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f48e10]:
        - separator [ref=f48e11]
        - button "Search... ⌘K" [ref=f48e12] [cursor=pointer]:
          - generic [ref=f48e13]:
            - paragraph [ref=f48e18]: Search...
            - generic [ref=f48e19]: ⌘K
        - button "Help" [ref=f48e20] [cursor=pointer]
        - button "Notes" [ref=f48e25] [cursor=pointer]
        - button "Notifications" [ref=f48e31] [cursor=pointer]
        - generic [ref=f48e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f48e47] [cursor=pointer]
        - separator [ref=f48e55]
        - generic [ref=f48e56] [cursor=pointer]:
          - generic [ref=f48e57]: E
          - generic [ref=f48e59]:
            - paragraph [ref=f48e60]: E2E Super Admin mx52gjw0
            - paragraph [ref=f48e61]: super admin
  - navigation [ref=f48e62]:
    - generic [ref=f48e65]:
      - generic [ref=f48e66]:
        - heading "Core" [level=2] [ref=f48e73]
        - link "All apps" [ref=f48e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=f48e82]
      - generic [ref=f48e83]:
        - link [ref=f48e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=f48e87]: DB
          - generic [ref=f48e88]: Dashboard
          - button "Add to favourites" [ref=f48e90]
        - link [ref=f48e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=f48e100]: Approvals
          - button "Add to favourites" [ref=f48e102]
        - link [ref=f48e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=f48e109]: HP
          - generic [ref=f48e110]: Health Pulse
          - button "Add to favourites" [ref=f48e112]
        - link [ref=f48e116] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=f48e119]: HI
          - generic [ref=f48e120]: Health intelligence
          - button "Add to favourites" [ref=f48e122]
        - link [ref=f48e126] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=f48e129]: OS
          - generic [ref=f48e130]: Order Sets
          - button "Add to favourites" [ref=f48e132]
        - link [ref=f48e136] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=f48e144]: Home healthcare
          - button "Add to favourites" [ref=f48e146]
        - link [ref=f48e150] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=f48e156]: Home visits
          - button "Add to favourites" [ref=f48e158]
        - link [ref=f48e162] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=f48e165]: CV
          - generic [ref=f48e166]: Care View
          - button "Add to favourites" [ref=f48e168]
        - link [ref=f48e172] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=f48e175]: Com
          - generic [ref=f48e176]: Communications
          - button "Add to favourites" [ref=f48e178]
        - link [ref=f48e182] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=f48e185]: Cmp
          - generic [ref=f48e186]: Camp Management
          - button "Add to favourites" [ref=f48e188]
        - link [ref=f48e192] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=f48e195]: HK
          - generic [ref=f48e196]: Housekeeping
          - button "Add to favourites" [ref=f48e198]
        - link [ref=f48e202] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=f48e205]: Fac
          - generic [ref=f48e206]: Facilities Management
          - button "Add to favourites" [ref=f48e208]
        - link [ref=f48e212] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=f48e215]: Sec
          - generic [ref=f48e216]: Security
          - button "Add to favourites" [ref=f48e218]
        - link [ref=f48e222] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=f48e228]: Security intelligence
          - button "Add to favourites" [ref=f48e230]
        - link [ref=f48e234] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=f48e240]: MedBrains access
          - button "Add to favourites" [ref=f48e242]
        - link [ref=f48e246] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=f48e249]: MRD
          - generic [ref=f48e250]: Medical Records
          - button "Add to favourites" [ref=f48e252]
        - link [ref=f48e256] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=f48e259]: KB
          - generic [ref=f48e260]: Clinical Knowledge
          - button "Add to favourites" [ref=f48e262]
        - link [ref=f48e266] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=f48e272]: UHI requests
          - button "Add to favourites" [ref=f48e274]
        - link [ref=f48e278] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=f48e285]: Marketing
          - button "Add to favourites" [ref=f48e287]
        - link [ref=f48e291] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=f48e294]: QA
          - generic [ref=f48e295]: Quality
          - button "Add to favourites" [ref=f48e297]
        - link [ref=f48e301] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=f48e304]: IC
          - generic [ref=f48e305]: Infection Control
          - button "Add to favourites" [ref=f48e307]
        - link [ref=f48e311] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=f48e314]: Reg
          - generic [ref=f48e315]: Regulatory Compliance
          - button "Add to favourites" [ref=f48e317]
        - link [ref=f48e321] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=f48e324]: DP
          - generic [ref=f48e325]: Privacy & CERT-In
          - button "Add to favourites" [ref=f48e327]
        - link [ref=f48e331] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=f48e338]: ABDM dashboard
          - button "Add to favourites" [ref=f48e340]
        - link [ref=f48e344] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=f48e347]: Aud
          - generic [ref=f48e348]: Audit Trail
          - button "Add to favourites" [ref=f48e350]
        - link [ref=f48e354] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=f48e367]: SNOMED CT
          - button "Add to favourites" [ref=f48e369]
        - link [ref=f48e373] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=f48e376]: OH
          - generic [ref=f48e377]: Occupational Health
          - button "Add to favourites" [ref=f48e379]
      - generic [ref=f48e383]:
        - separator [ref=f48e384]
        - generic [ref=f48e385]:
          - button "Admin" [expanded] [ref=f48e386] [cursor=pointer]:
            - generic [aria-hidden] [ref=f48e389]: Usr
          - generic [ref=f48e395]:
            - link "Users" [ref=f48e396] [cursor=pointer]:
              - /url: /admin/users
              - generic [aria-hidden] [ref=f48e399]: Usr
            - link "Doctors" [ref=f48e401] [cursor=pointer]:
              - /url: /admin/doctors
              - generic [aria-hidden] [ref=f48e404]: Doc
            - link "Roles & Permissions" [ref=f48e406] [cursor=pointer]:
              - /url: /admin/roles
              - generic [aria-hidden] [ref=f48e409]: Rol
            - link "Access Groups" [ref=f48e411] [cursor=pointer]:
              - /url: /admin/groups
              - generic [aria-hidden] [ref=f48e414]: Grp
            - link "Setup Center" [ref=f48e416] [cursor=pointer]:
              - /url: /setup
              - generic [aria-hidden] [ref=f48e419]: Set
            - link "Kernel" [ref=f48e421] [cursor=pointer]:
              - /url: /admin/kernel
            - link "Settings" [ref=f48e428] [cursor=pointer]:
              - /url: /admin/settings
              - generic [aria-hidden] [ref=f48e431]: Cfg
            - link "Document Templates" [ref=f48e433] [cursor=pointer]:
              - /url: /admin/document-templates
              - generic [aria-hidden] [ref=f48e436]: DT
            - link "Test cycles" [ref=f48e438] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "Documents & Printing" [ref=f48e445] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=f48e448]: Dcs
            - link "Message Simulator" [ref=f48e450] [cursor=pointer]:
              - /url: /admin/message-simulator
            - link "Queues" [ref=f48e457] [cursor=pointer]:
              - /url: /admin/queues
            - link "Import history" [ref=f48e464] [cursor=pointer]:
              - /url: /admin/history-import
            - link "Doctor Schedules" [ref=f48e471] [cursor=pointer]:
              - /url: /admin/doctor-schedules
              - generic [aria-hidden] [ref=f48e474]: DS
            - link "NABH Indicators" [ref=f48e476] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=f48e479]: NB
            - button "Advanced" [expanded] [ref=f48e481] [cursor=pointer]
            - generic [ref=f48e493]:
              - link "Directory" [ref=f48e494] [cursor=pointer]:
                - /url: /directory
              - link "Hospital groups" [ref=f48e501] [cursor=pointer]:
                - /url: /hospital-groups
              - link "Single Sign-On" [ref=f48e508] [cursor=pointer]:
                - /url: /admin/sso
                - generic [aria-hidden] [ref=f48e511]: SSO
              - link "Access Requests" [ref=f48e513] [cursor=pointer]:
                - /url: /admin/access-requests
                - generic [aria-hidden] [ref=f48e516]: AR
              - link "Onboarding workbook" [ref=f48e518] [cursor=pointer]:
                - /url: /admin/workbook
              - link "Research data exports" [ref=f48e526] [cursor=pointer]:
                - /url: /admin/research-exports
              - link "Knowledge changes" [ref=f48e533] [cursor=pointer]:
                - /url: /admin/knowledge-changes
              - link "Built-in Pipelines" [ref=f48e544] [cursor=pointer]:
                - /url: /admin/integration-hub
                - generic [aria-hidden] [ref=f48e547]: IH
              - link "Forms" [ref=f48e549] [cursor=pointer]:
                - /url: /admin/forms
                - generic [aria-hidden] [ref=f48e552]: Frm
              - link "API keys" [ref=f48e554] [cursor=pointer]:
                - /url: /admin/api-keys
                - generic [aria-hidden] [ref=f48e557]: Key
              - link "Connected apps" [ref=f48e559] [cursor=pointer]:
                - /url: /admin/connected-apps
                - generic [aria-hidden] [ref=f48e562]: App
              - link "Webhooks" [ref=f48e564] [cursor=pointer]:
                - /url: /admin/webhooks
                - generic [aria-hidden] [ref=f48e567]: WH
              - link "Device Integration" [ref=f48e569] [cursor=pointer]:
                - /url: /admin/devices
                - generic [aria-hidden] [ref=f48e572]: Dev
              - link "Paired Devices" [ref=f48e574] [cursor=pointer]:
                - /url: /admin/paired-devices
                - generic [aria-hidden] [ref=f48e577]: PD
              - link "Machines" [ref=f48e579] [cursor=pointer]:
                - /url: /admin/machines
                - generic [aria-hidden] [ref=f48e582]: MC
              - link "Hospital Binding" [ref=f48e584] [cursor=pointer]:
                - /url: /admin/hospital-binding
                - generic [aria-hidden] [ref=f48e587]: HB
    - generic [ref=f48e589]:
      - separator
      - button "Collapse" [ref=f48e591] [cursor=pointer]:
        - paragraph [ref=f48e596]: Collapse
      - paragraph [ref=f48e598]: v3.35.6 · e89b185 · Dec 1, 2026
  - main [ref=f48e599]:
    - navigation "Breadcrumb" [ref=f48e601]:
      - list [ref=f48e602]:
        - listitem [ref=f48e603]:
          - link "Administration" [ref=f48e604] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=f48e605]: /
        - listitem [ref=f48e606]:
          - generic [ref=f48e607]: Access Requests
    - status "Loading page" [ref=f48e608]:
      - generic [aria-hidden] [ref=f48e613]: MedBrains
  - button "Open MedBrains assistant (drag to reposition)" [ref=f48e614]
```

# Test source

```ts
  1  | /**
  2  |  * Accessibility and reachability checks every journey runs on the screens it
  3  |  * visits (WCAG 2.2 AA — medbrains/docs/WCAG-2.2-RULES.md).
  4  |  */
  5  | import { expect, type Locator, type Page } from "@playwright/test";
  6  | import axe from "axe-core";
  7  | 
  8  | const AA_TAGS = ["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"];
  9  | 
  10 | /**
  11 |  * Violations already present on a screen before this work, by axe rule id.
  12 |  * A journey fails on anything new; an entry here is debt with a name, to be
  13 |  * removed when fixed — never a place to hide a new finding.
  14 |  */
  15 | const KNOWN: Record<string, readonly string[]> = {};
  16 | 
  17 | /** axe WCAG 2.2 AA on the page's main region; fails on any unrecorded violation. */
  18 | export async function expectScreenAccessible(page: Page, screen: string): Promise<void> {
  19 |   await waitForSettledScreen(page);
  20 |   await page.addScriptTag({ content: axe.source });
  21 |   const violations = await page.evaluate(async (tags) => {
  22 |     const root = document.querySelector("main") ?? document;
  23 |     const result = await (window as unknown as { axe: typeof axe }).axe.run(root, {
  24 |       runOnly: { type: "tag", values: tags },
  25 |       resultTypes: ["violations"],
  26 |     });
  27 |     return result.violations.map((v) => ({
  28 |       id: v.id,
  29 |       impact: v.impact,
  30 |       help: v.help,
  31 |       nodes: v.nodes.slice(0, 3).map((n) => ({
  32 |         target: n.target.join(" "),
  33 |         html: n.html.slice(0, 160),
  34 |         why: n.failureSummary?.split("\n").slice(1, 2).join(" ").trim(),
  35 |       })),
  36 |     }));
  37 |   }, AA_TAGS);
  38 |   const known = new Set(KNOWN[screen] ?? []);
  39 |   const fresh = violations.filter((v) => !known.has(v.id));
  40 |   expect(fresh, `${screen}: WCAG 2.2 AA violations\n${JSON.stringify(fresh, null, 2)}`).toEqual([]);
  41 | }
  42 | 
  43 | /**
  44 |  * The control is there, enabled, reachable by keyboard, and nothing covers it:
  45 |  * a trial click fails when another element (a floating launcher, an overlay)
  46 |  * would receive the click instead.
  47 |  */
  48 | export async function expectUsable(control: Locator, name: string): Promise<void> {
  49 |   await expect(control, `${name} is visible`).toBeVisible();
  50 |   await expect(control, `${name} is enabled`).toBeEnabled();
  51 |   // A live list re-renders its rows on every poll, which can steal focus
  52 |   // between focus() and the check; retry until focus holds.
  53 |   await expect(async () => {
  54 |     await control.focus();
  55 |     await expect(control, `${name} is keyboard focusable`).toBeFocused({ timeout: 1_000 });
  56 |   }).toPass({ timeout: 10_000 });
  57 |   await control.click({ trial: true, timeout: 5_000 });
  58 | }
  59 | 
  60 | /**
  61 |  * The screen has settled: the loading skeleton is gone and every finite
  62 |  * animation (page fade-in, drawer slide) has finished. Scanning earlier caught
  63 |  * text half-way through a fade and reported contrast the user never sees.
  64 |  * Infinite decorative loops are ignored. No fixed sleeps.
  65 |  */
  66 | export async function waitForSettledScreen(page: Page): Promise<void> {
> 67 |   await expect(page.getByRole("status", { name: "Loading page" })).toHaveCount(0, {
     |                                                                    ^ Error: expect(locator).toHaveCount(expected) failed
  68 |     timeout: 20_000,
  69 |   });
  70 |   await page.waitForFunction(
  71 |     () =>
  72 |       document
  73 |         .getAnimations()
  74 |         .every(
  75 |           (a) =>
  76 |             a.playState !== "running" ||
  77 |             a.effect?.getComputedTiming().iterations === Number.POSITIVE_INFINITY,
  78 |         ),
  79 |     undefined,
  80 |     { timeout: 10_000 },
  81 |   );
  82 | }
  83 | 
```