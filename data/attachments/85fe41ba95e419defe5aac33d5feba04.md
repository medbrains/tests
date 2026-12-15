# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/role-access.spec.ts >> medical_superintendent: the menu, its screens and its refusals match its permissions
- Location: e2e/journeys/role-access.spec.ts:82:3

# Error details

```
Error: medical_superintendent's menu

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 3

  Object {
    "extra": Array [],
-   "missing": Array [],
+   "missing": Array [
+     "/ipd",
+   ],
  }
```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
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
            - generic [ref=f1e58]: R
            - generic [ref=f1e60]:
              - paragraph [ref=f1e61]: Role check Medical Superintendent
              - paragraph [ref=f1e62]: medical superintendent
    - navigation [ref=f1e63]:
      - generic [ref=f1e66]:
        - generic [ref=f1e67]:
          - heading "Reports & Analytics" [level=2] [ref=f1e74]
          - link "All apps" [ref=f1e75] [cursor=pointer]:
            - /url: /home
          - separator [ref=f1e83]
        - generic [ref=f1e84]:
          - link [ref=f1e85] [cursor=pointer]:
            - /url: /analytics/paperless
            - generic [ref=f1e92]: Paperless meter
            - button "Add to favourites" [ref=f1e94]
          - link [ref=f1e98] [cursor=pointer]:
            - /url: /reports
            - generic [aria-hidden] [ref=f1e101]: Rep
            - generic [ref=f1e102]: Reports Center
            - button "Add to favourites" [ref=f1e104]
          - link [ref=f1e108] [cursor=pointer]:
            - /url: /admin/nabh-indicators
            - generic [aria-hidden] [ref=f1e111]: NB
            - generic [ref=f1e112]: NABH Indicators
            - button "Add to favourites" [ref=f1e114]
      - generic [ref=f1e118]:
        - separator
        - button "Collapse" [ref=f1e120] [cursor=pointer]:
          - paragraph [ref=f1e125]: Collapse
        - paragraph [ref=f1e127]: v3.36.1 · 02bc896 · Dec 15, 2026
    - main [ref=f1e128]:
      - navigation "Breadcrumb" [ref=f1e130]:
        - list [ref=f1e131]:
          - listitem [ref=f1e132]:
            - link "Analytics & Dashboards" [ref=f1e133] [cursor=pointer]:
              - /url: /analytics
            - generic [aria-hidden] [ref=f1e134]: /
          - listitem [ref=f1e135]:
            - generic [ref=f1e136]: Paperless meter
      - generic [ref=f1e138]:
        - generic [ref=f1e140]:
          - generic [ref=f1e141]:
            - generic [aria-hidden] [ref=f1e142]: Ana
            - generic [ref=f1e143]:
              - heading "Paperless meter" [level=1] [ref=f1e144]
              - paragraph [ref=f1e145]: Clinical documents made and signed in the system, and the paper still in use
          - button "Recount last 7 days" [ref=f1e147] [cursor=pointer]
        - generic [ref=f1e154]:
          - radiogroup "Days shown" [ref=f1e155]:
            - generic [ref=f1e157]:
              - radio "7 days"
              - generic [ref=f1e158] [cursor=pointer]: 7 days
            - generic [ref=f1e159]:
              - radio "30 days" [checked]
              - generic [ref=f1e160] [cursor=pointer]: 30 days
            - generic [ref=f1e161]:
              - radio "90 days"
              - generic [ref=f1e162] [cursor=pointer]: 90 days
          - paragraph [ref=f1e163]: No day in this range has been counted yet. Recounted nightly at 02:00 for the last 7 days.
        - paragraph [ref=f1e164]: These days have not been counted yet, so how paperless they were is unknown.
        - generic [ref=f1e165]:
          - generic [ref=f1e167]:
            - paragraph [ref=f1e168]: Made in the system
            - paragraph [ref=f1e169]: Not counted yet
            - paragraph [ref=f1e170]: 0 of 0 clinical documents; the rest were paper scanned in
          - generic [ref=f1e172]:
            - paragraph [ref=f1e173]: Signed digitally
            - paragraph [ref=f1e174]: Not counted yet
            - paragraph [ref=f1e175]: 0 of 0 documents made in the system
          - generic [ref=f1e177]:
            - paragraph [ref=f1e178]: Legally signed (IT Act)
            - paragraph [ref=f1e179]: Not counted yet
            - paragraph [ref=f1e180]: "No IT Act signing provider (DSC or Aadhaar eSign) is connected yet, so no document carries a legal signature. Digital signatures here are MedBrains Ed25519 signatures: they prove who signed and that nothing changed, but are not s.3A signatures."
        - generic [ref=f1e182]:
          - generic [ref=f1e183]:
            - paragraph [ref=f1e184]: By day
            - radiogroup "Show the trend as" [ref=f1e185]:
              - generic [ref=f1e187]:
                - radio "Chart" [checked]
                - generic [ref=f1e188] [cursor=pointer]: Chart
              - generic [ref=f1e189]:
                - radio "Table"
                - generic [ref=f1e190] [cursor=pointer]: Table
          - generic "Signed and made-in-system shares by day; the table view lists every day" [ref=f1e191]:
            - generic [ref=f1e193]:
              - generic [ref=f1e195]:
                - paragraph [ref=f1e201]: Made in the system
                - paragraph [ref=f1e207]: Signed digitally
              - application [ref=f1e208]:
                - generic [ref=f1e213]:
                  - generic [ref=f1e214]: 17 Nov
                  - generic [ref=f1e216]: 19 Nov
                  - generic [ref=f1e218]: 21 Nov
                  - generic [ref=f1e220]: 23 Nov
                  - generic [ref=f1e222]: 25 Nov
                  - generic [ref=f1e224]: 27 Nov
                  - generic [ref=f1e226]: 29 Nov
                  - generic [ref=f1e228]: 1 Dec
                  - generic [ref=f1e230]: 3 Dec
                  - generic [ref=f1e232]: 5 Dec
                  - generic [ref=f1e234]: 7 Dec
                  - generic [ref=f1e236]: 9 Dec
                  - generic [ref=f1e238]: 11 Dec
                  - generic [ref=f1e240]: 13 Dec
                  - generic [ref=f1e242]: 16 Dec
        - generic [ref=f1e245]:
          - paragraph [ref=f1e246]: By department
          - table [ref=f1e251]:
            - rowgroup [ref=f1e252]:
              - row [ref=f1e253]:
                - columnheader "Department" [ref=f1e254]
                - columnheader "Made in system" [ref=f1e255]
                - columnheader "Signed" [ref=f1e256]
                - columnheader "Signed share" [ref=f1e257]
                - columnheader "Paper scanned" [ref=f1e258]
                - columnheader "Made in system share" [ref=f1e259]
                - columnheader "First prints" [ref=f1e260]
            - rowgroup [ref=f1e261]:
              - row [ref=f1e262]:
                - cell "Anesthesiology" [ref=f1e263]
                - cell "0" [ref=f1e264]
                - cell "0" [ref=f1e265]
                - cell "Not counted" [ref=f1e266]
                - cell "0" [ref=f1e267]
                - cell "Not counted" [ref=f1e268]
                - cell "0" [ref=f1e269]
              - row [ref=f1e270]:
                - cell "Billing & Accounts" [ref=f1e271]
                - cell "0" [ref=f1e272]
                - cell "0" [ref=f1e273]
                - cell "Not counted" [ref=f1e274]
                - cell "0" [ref=f1e275]
                - cell "Not counted" [ref=f1e276]
                - cell "0" [ref=f1e277]
              - row [ref=f1e278]:
                - cell "Blood Bank" [ref=f1e279]
                - cell "0" [ref=f1e280]
                - cell "0" [ref=f1e281]
                - cell "Not counted" [ref=f1e282]
                - cell "0" [ref=f1e283]
                - cell "Not counted" [ref=f1e284]
                - cell "0" [ref=f1e285]
              - row [ref=f1e286]:
                - cell "CSSD (Central Sterile Supply)" [ref=f1e287]
                - cell "0" [ref=f1e288]
                - cell "0" [ref=f1e289]
                - cell "Not counted" [ref=f1e290]
                - cell "0" [ref=f1e291]
                - cell "Not counted" [ref=f1e292]
                - cell "0" [ref=f1e293]
              - row [ref=f1e294]:
                - cell "Cardiology" [ref=f1e295]
                - cell "0" [ref=f1e296]
                - cell "0" [ref=f1e297]
                - cell "Not counted" [ref=f1e298]
                - cell "0" [ref=f1e299]
                - cell "Not counted" [ref=f1e300]
                - cell "0" [ref=f1e301]
              - row [ref=f1e302]:
                - cell "Dermatology" [ref=f1e303]
                - cell "0" [ref=f1e304]
                - cell "0" [ref=f1e305]
                - cell "Not counted" [ref=f1e306]
                - cell "0" [ref=f1e307]
                - cell "Not counted" [ref=f1e308]
                - cell "0" [ref=f1e309]
              - row [ref=f1e310]:
                - cell "Dietary & Nutrition" [ref=f1e311]
                - cell "0" [ref=f1e312]
                - cell "0" [ref=f1e313]
                - cell "Not counted" [ref=f1e314]
                - cell "0" [ref=f1e315]
                - cell "Not counted" [ref=f1e316]
                - cell "0" [ref=f1e317]
              - row [ref=f1e318]:
                - cell "ENT (Otorhinolaryngology)" [ref=f1e319]
                - cell "0" [ref=f1e320]
                - cell "0" [ref=f1e321]
                - cell "Not counted" [ref=f1e322]
                - cell "0" [ref=f1e323]
                - cell "Not counted" [ref=f1e324]
                - cell "0" [ref=f1e325]
              - row [ref=f1e326]:
                - cell "Elsewhere 80DE73E6" [ref=f1e327]
                - cell "0" [ref=f1e328]
                - cell "0" [ref=f1e329]
                - cell "Not counted" [ref=f1e330]
                - cell "0" [ref=f1e331]
                - cell "Not counted" [ref=f1e332]
                - cell "0" [ref=f1e333]
              - row [ref=f1e334]:
                - cell "Emergency Medicine" [ref=f1e335]
                - cell "0" [ref=f1e336]
                - cell "0" [ref=f1e337]
                - cell "Not counted" [ref=f1e338]
                - cell "0" [ref=f1e339]
                - cell "Not counted" [ref=f1e340]
                - cell "0" [ref=f1e341]
              - row [ref=f1e342]:
                - cell "General Medicine" [ref=f1e343]
                - cell "0" [ref=f1e344]
                - cell "0" [ref=f1e345]
                - cell "Not counted" [ref=f1e346]
                - cell "0" [ref=f1e347]
                - cell "Not counted" [ref=f1e348]
                - cell "0" [ref=f1e349]
              - row [ref=f1e350]:
                - cell "General Surgery" [ref=f1e351]
                - cell "0" [ref=f1e352]
                - cell "0" [ref=f1e353]
                - cell "Not counted" [ref=f1e354]
                - cell "0" [ref=f1e355]
                - cell "Not counted" [ref=f1e356]
                - cell "0" [ref=f1e357]
              - row [ref=f1e358]:
                - cell "Hospital Administration" [ref=f1e359]
                - cell "0" [ref=f1e360]
                - cell "0" [ref=f1e361]
                - cell "Not counted" [ref=f1e362]
                - cell "0" [ref=f1e363]
                - cell "Not counted" [ref=f1e364]
                - cell "0" [ref=f1e365]
              - row [ref=f1e366]:
                - cell "Housekeeping" [ref=f1e367]
                - cell "0" [ref=f1e368]
                - cell "0" [ref=f1e369]
                - cell "Not counted" [ref=f1e370]
                - cell "0" [ref=f1e371]
                - cell "Not counted" [ref=f1e372]
                - cell "0" [ref=f1e373]
              - row [ref=f1e374]:
                - cell "Human Resources" [ref=f1e375]
                - cell "0" [ref=f1e376]
                - cell "0" [ref=f1e377]
                - cell "Not counted" [ref=f1e378]
                - cell "0" [ref=f1e379]
                - cell "Not counted" [ref=f1e380]
                - cell "0" [ref=f1e381]
              - row [ref=f1e382]:
                - cell "Intensive Care Unit" [ref=f1e383]
                - cell "0" [ref=f1e384]
                - cell "0" [ref=f1e385]
                - cell "Not counted" [ref=f1e386]
                - cell "0" [ref=f1e387]
                - cell "Not counted" [ref=f1e388]
                - cell "0" [ref=f1e389]
              - row [ref=f1e390]:
                - cell "Medical Records Department" [ref=f1e391]
                - cell "0" [ref=f1e392]
                - cell "0" [ref=f1e393]
                - cell "Not counted" [ref=f1e394]
                - cell "0" [ref=f1e395]
                - cell "Not counted" [ref=f1e396]
                - cell "0" [ref=f1e397]
              - row [ref=f1e398]:
                - cell "Microbiology" [ref=f1e399]
                - cell "0" [ref=f1e400]
                - cell "0" [ref=f1e401]
                - cell "Not counted" [ref=f1e402]
                - cell "0" [ref=f1e403]
                - cell "Not counted" [ref=f1e404]
                - cell "0" [ref=f1e405]
              - row [ref=f1e406]:
                - cell "Nephrology" [ref=f1e407]
                - cell "0" [ref=f1e408]
                - cell "0" [ref=f1e409]
                - cell "Not counted" [ref=f1e410]
                - cell "0" [ref=f1e411]
                - cell "Not counted" [ref=f1e412]
                - cell "0" [ref=f1e413]
              - row [ref=f1e414]:
                - cell "Neurology" [ref=f1e415]
                - cell "0" [ref=f1e416]
                - cell "0" [ref=f1e417]
                - cell "Not counted" [ref=f1e418]
                - cell "0" [ref=f1e419]
                - cell "Not counted" [ref=f1e420]
                - cell "0" [ref=f1e421]
              - row [ref=f1e422]:
                - cell "Obstetrics & Gynaecology" [ref=f1e423]
                - cell "0" [ref=f1e424]
                - cell "0" [ref=f1e425]
                - cell "Not counted" [ref=f1e426]
                - cell "0" [ref=f1e427]
                - cell "Not counted" [ref=f1e428]
                - cell "0" [ref=f1e429]
              - row [ref=f1e430]:
                - cell "Oncology" [ref=f1e431]
                - cell "0" [ref=f1e432]
                - cell "0" [ref=f1e433]
                - cell "Not counted" [ref=f1e434]
                - cell "0" [ref=f1e435]
                - cell "Not counted" [ref=f1e436]
                - cell "0" [ref=f1e437]
              - row [ref=f1e438]:
                - cell "Ophthalmology" [ref=f1e439]
                - cell "0" [ref=f1e440]
                - cell "0" [ref=f1e441]
                - cell "Not counted" [ref=f1e442]
                - cell "0" [ref=f1e443]
                - cell "Not counted" [ref=f1e444]
                - cell "0" [ref=f1e445]
              - row [ref=f1e446]:
                - cell "Orthopedics" [ref=f1e447]
                - cell "0" [ref=f1e448]
                - cell "0" [ref=f1e449]
                - cell "Not counted" [ref=f1e450]
                - cell "0" [ref=f1e451]
                - cell "Not counted" [ref=f1e452]
                - cell "0" [ref=f1e453]
              - row [ref=f1e454]:
                - cell "Pathology / Laboratory" [ref=f1e455]
                - cell "0" [ref=f1e456]
                - cell "0" [ref=f1e457]
                - cell "Not counted" [ref=f1e458]
                - cell "0" [ref=f1e459]
                - cell "Not counted" [ref=f1e460]
                - cell "0" [ref=f1e461]
              - row [ref=f1e462]:
                - cell "Pediatrics" [ref=f1e463]
                - cell "0" [ref=f1e464]
                - cell "0" [ref=f1e465]
                - cell "Not counted" [ref=f1e466]
                - cell "0" [ref=f1e467]
                - cell "Not counted" [ref=f1e468]
                - cell "0" [ref=f1e469]
              - row [ref=f1e470]:
                - cell "Pharmacy" [ref=f1e471]
                - cell "0" [ref=f1e472]
                - cell "0" [ref=f1e473]
                - cell "Not counted" [ref=f1e474]
                - cell "0" [ref=f1e475]
                - cell "Not counted" [ref=f1e476]
                - cell "0" [ref=f1e477]
              - row [ref=f1e478]:
                - cell "Physiotherapy & Rehabilitation" [ref=f1e479]
                - cell "0" [ref=f1e480]
                - cell "0" [ref=f1e481]
                - cell "Not counted" [ref=f1e482]
                - cell "0" [ref=f1e483]
                - cell "Not counted" [ref=f1e484]
                - cell "0" [ref=f1e485]
              - row [ref=f1e486]:
                - cell "Psychiatry" [ref=f1e487]
                - cell "0" [ref=f1e488]
                - cell "0" [ref=f1e489]
                - cell "Not counted" [ref=f1e490]
                - cell "0" [ref=f1e491]
                - cell "Not counted" [ref=f1e492]
                - cell "0" [ref=f1e493]
              - row [ref=f1e494]:
                - cell "Pulmonology" [ref=f1e495]
                - cell "0" [ref=f1e496]
                - cell "0" [ref=f1e497]
                - cell "Not counted" [ref=f1e498]
                - cell "0" [ref=f1e499]
                - cell "Not counted" [ref=f1e500]
                - cell "0" [ref=f1e501]
              - row [ref=f1e502]:
                - cell "Radiology" [ref=f1e503]
                - cell "0" [ref=f1e504]
                - cell "0" [ref=f1e505]
                - cell "Not counted" [ref=f1e506]
                - cell "0" [ref=f1e507]
                - cell "Not counted" [ref=f1e508]
                - cell "0" [ref=f1e509]
              - row [ref=f1e510]:
                - cell "Security" [ref=f1e511]
                - cell "0" [ref=f1e512]
                - cell "0" [ref=f1e513]
                - cell "Not counted" [ref=f1e514]
                - cell "0" [ref=f1e515]
                - cell "Not counted" [ref=f1e516]
                - cell "0" [ref=f1e517]
              - row [ref=f1e518]:
                - cell "Urology" [ref=f1e519]
                - cell "0" [ref=f1e520]
                - cell "0" [ref=f1e521]
                - cell "Not counted" [ref=f1e522]
                - cell "0" [ref=f1e523]
                - cell "Not counted" [ref=f1e524]
                - cell "0" [ref=f1e525]
        - generic [ref=f1e527]:
          - paragraph [ref=f1e528]: Paper still in use
          - generic [ref=f1e529]:
            - paragraph [ref=f1e530]: 0 case sheets scanned in
            - paragraph [ref=f1e531]: 0 system documents printed
            - paragraph [ref=f1e532]: "MRD file requests: not counted yet"
          - paragraph [ref=f1e533]: What this does not count
          - list [ref=f1e534]:
            - listitem [ref=f1e535]:
              - generic [ref=f1e536]: Paper that was never scanned is invisible to the system, so the digital share is an upper bound.
            - listitem [ref=f1e538]:
              - generic [ref=f1e539]: Only a document's first print has a date; reprints are not counted.
            - listitem [ref=f1e541]:
              - generic [ref=f1e542]: "The nightly recount (02:00 hospital time) covers the last 7 days: a signature added, or taken off by an edit, more than 7 days after the document was made does not change its day unless someone recounts further back."
            - listitem [ref=f1e544]:
              - generic [ref=f1e545]: "MRD physical file requests are not counted yet: the file-room tracker (PR #5255) is not merged."
            - listitem [ref=f1e547]:
              - generic [ref=f1e548]: Consent forms are signed in the consent module and are not counted yet.
  - generic [aria-hidden] [ref=f1e550]: 14 Dec
```

# Test source

```ts
  1   | /**
  2   |  * Every role sees what its permissions allow — no more, no less (#4804).
  3   |  *
  4   |  * For each built-in role (administrators bypass every check, so they are left
  5   |  * out): a new member of staff in that role signs in; the side panel must list
  6   |  * exactly the screens the screen registry opens for their permissions (the
  7   |  * permissions come from the server, the screens from APP_SCREENS, which the
  8   |  * menu itself is built from); each of those screens must open without a
  9   |  * refusal or a crash; and typing the address of a sensitive screen they may
  10  |  * not use must be refused.
  11  |  *
  12  |  * The panel lists one app at a time (the launcher replaced the whole-menu
  13  |  * sidebar), so the menu is read panel by panel: the core one, then each app's.
  14  |  *
  15  |  *   npx playwright test e2e/journeys/role-access.spec.ts --workers=4
  16  |  *   ROLE=nurse npx playwright test e2e/journeys/role-access.spec.ts
  17  |  */
  18  | import { APP_SCREENS, type AppScreen, ROLE_TEMPLATES } from "@medbrains/types";
  19  | import type { Page } from "@playwright/test";
  20  | import { expect, test } from "./support/world";
  21  | 
  22  | /** The menu's screens. Developer screens are listed only by a development build, so they are left out. */
  23  | const MENU = APP_SCREENS.filter((s) => s.group !== "dev_only");
  24  | /** The screens a leak would hurt most, probed by address when not allowed. */
  25  | const SENSITIVE = ["/admin/users", "/audit", "/billing", "/mrd", "/pharmacy", "/lab", "/ipd", "/hr/payroll"];
  26  | const ADMINS = new Set(["super_admin", "hospital_admin"]);
  27  | const ROLES = Object.keys(ROLE_TEMPLATES).filter(
  28  |   (role) => !ADMINS.has(role) && (!process.env.ROLE || process.env.ROLE === role),
  29  | );
  30  | 
  31  | /** The menu's rule (launcherModel `isItemVisible`): the single code, any one of the list, the app on. */
  32  | function opens(screen: AppScreen, granted: Set<string>, off: Set<string>): boolean {
  33  |   if (screen.brick && off.has(screen.brick)) return false;
  34  |   return (
  35  |     (!screen.permission || granted.has(screen.permission)) &&
  36  |     (screen.anyOf.length === 0 || screen.anyOf.some((p) => granted.has(p)))
  37  |   );
  38  | }
  39  | 
  40  | /** The menu links in the side panel as it stands, with Administration and Advanced opened. */
  41  | async function panelPaths(page: Page): Promise<string[]> {
  42  |   const panel = page.getByTestId("app-sidebar");
  43  |   if ((await panel.getAttribute("data-mode")) === "rail") {
  44  |     await panel.getByRole("button", { name: "Expand" }).click();
  45  |   }
  46  |   await expect(panel.locator("a[href='/home']")).toBeVisible();
  47  |   // Administration holds its pages, and Advanced the rest: two levels, opened outermost first.
  48  |   for (let depth = 0; depth < 2; depth += 1) {
  49  |     for (const toggle of await panel.locator("button[aria-expanded='false']").all()) await toggle.click();
  50  |   }
  51  |   return panel.locator("a[href^='/']").evaluateAll((links) => links.map((a) => a.getAttribute("href") ?? ""));
  52  | }
  53  | 
  54  | /**
  55  |  * Every menu screen the person is shown: the core panel (on the dashboard), then the panel of
  56  |  * each app they have a screen in, entered at that app's first screen.
  57  |  */
  58  | async function menuPaths(page: Page, allowed: AppScreen[]): Promise<Set<string>> {
  59  |   const known = new Set(MENU.map((s) => s.path));
  60  |   const doors = new Map<string | null, string>([[null, "/dashboard"]]);
  61  |   for (const s of allowed) if (s.brick && !doors.has(s.brick)) doors.set(s.brick, s.path);
  62  |   const shown = new Set<string>();
  63  |   for (const door of doors.values()) {
  64  |     await visit(page, door);
  65  |     for (const href of await panelPaths(page)) if (known.has(href)) shown.add(href);
  66  |   }
  67  |   return shown;
  68  | }
  69  | 
  70  | /** Move inside the app (as a user does) rather than reloading it per screen. */
  71  | async function visit(page: Page, path: string): Promise<void> {
  72  |   await page.evaluate((to) => {
  73  |     window.history.pushState({}, "", to);
  74  |     window.dispatchEvent(new PopStateEvent("popstate"));
  75  |   }, path);
  76  |   await page.waitForTimeout(600);
  77  | }
  78  | 
  79  | test.describe.configure({ mode: "parallel" });
  80  | 
  81  | for (const role of ROLES) {
  82  |   test(`${role}: the menu, its screens and its refusals match its permissions`, async ({ hospital }) => {
  83  |     test.setTimeout(600_000);
  84  |     const { page } = await hospital.newStaff(role, `Role check ${ROLE_TEMPLATES[role].label}`);
  85  |     const me = await (await page.request.get("/api/auth/me")).json();
  86  |     const granted = new Set<string>(me.permissions ?? []);
  87  |     const off = new Set<string>(me.disabled_modules ?? []);
  88  |     const allowed = MENU.filter((m) => opens(m, granted, off));
  89  |     const expected = new Set(allowed.map((m) => m.path));
  90  | 
  91  |     // The menu: exactly the screens the role opens.
  92  |     await page.goto("/dashboard");
  93  |     const shown = await menuPaths(page, allowed);
  94  |     const missing = [...expected].filter((p) => !shown.has(p));
  95  |     const extra = [...shown].filter((p) => !expected.has(p));
> 96  |     expect({ missing, extra }, `${role}'s menu`).toEqual({ missing: [], extra: [] });
      |                                                  ^ Error: medical_superintendent's menu
  97  | 
  98  |     // Each of its screens opens: no refusal, no crash.
  99  |     const broken: string[] = [];
  100 |     for (const path of expected) {
  101 |       await visit(page, path);
  102 |       if (/\/forbidden/.test(page.url())) broken.push(`${path} refused`);
  103 |       else if (await page.getByText("Screen unavailable").isVisible()) broken.push(`${path} crashed`);
  104 |     }
  105 |     expect(broken, `${role}'s screens that should open`).toEqual([]);
  106 | 
  107 |     // Sensitive screens it may not use are refused even by address.
  108 |     const leaked: string[] = [];
  109 |     for (const path of SENSITIVE.filter((p) => MENU.some((m) => m.path === p) && !expected.has(p))) {
  110 |       await page.goto(path); // a typed address: a full load
  111 |       const refused = await page
  112 |         .waitForURL(/\/forbidden/, { timeout: 10_000 })
  113 |         .then(() => true)
  114 |         .catch(() => false);
  115 |       if (!refused) leaked.push(path);
  116 |     }
  117 |     expect(leaked, `${role} reached screens by address`).toEqual([]);
  118 |   });
  119 | }
  120 | 
```