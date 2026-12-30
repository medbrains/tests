# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/access-denied-request.spec.ts >> a refused user sees why, asks for access, and gets in once approved
- Location: e2e/journeys/access-denied-request.spec.ts:14:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.goto: Target page, context or browser has been closed
Call log:
  - navigating to "http://localhost:5173/blood-bank", waiting until "load"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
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
              - paragraph [ref=e62]: E2E Super Admin my9x3yma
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
          - generic [ref=e397]:
            - button "Admin" [expanded] [ref=e398] [cursor=pointer]:
              - generic [aria-hidden] [ref=e401]: Usr
            - generic [ref=e407]:
              - link "Users" [ref=e408] [cursor=pointer]:
                - /url: /admin/users
                - generic [aria-hidden] [ref=e411]: Usr
              - link "Doctors" [ref=e413] [cursor=pointer]:
                - /url: /admin/doctors
                - generic [aria-hidden] [ref=e416]: Doc
              - link "Roles & Permissions" [ref=e418] [cursor=pointer]:
                - /url: /admin/roles
                - generic [aria-hidden] [ref=e421]: Rol
              - link "Access Groups" [ref=e423] [cursor=pointer]:
                - /url: /admin/groups
                - generic [aria-hidden] [ref=e426]: Grp
              - link "Setup Center" [ref=e428] [cursor=pointer]:
                - /url: /setup
                - generic [aria-hidden] [ref=e431]: Set
              - link "Kernel" [ref=e433] [cursor=pointer]:
                - /url: /admin/kernel
              - link "Settings" [ref=e440] [cursor=pointer]:
                - /url: /admin/settings
                - generic [aria-hidden] [ref=e443]: Cfg
              - link "Document Templates" [ref=e445] [cursor=pointer]:
                - /url: /admin/document-templates
                - generic [aria-hidden] [ref=e448]: DT
              - link "Test cycles" [ref=e450] [cursor=pointer]:
                - /url: /admin/test-cycles
              - link "Documents & Printing" [ref=e457] [cursor=pointer]:
                - /url: /admin/documents
                - generic [aria-hidden] [ref=e460]: Dcs
              - link "Message Simulator" [ref=e462] [cursor=pointer]:
                - /url: /admin/message-simulator
              - link "Queues" [ref=e469] [cursor=pointer]:
                - /url: /admin/queues
              - link "Import history" [ref=e476] [cursor=pointer]:
                - /url: /admin/history-import
              - link "Doctor Schedules" [ref=e483] [cursor=pointer]:
                - /url: /admin/doctor-schedules
                - generic [aria-hidden] [ref=e486]: DS
              - link "NABH Indicators" [ref=e488] [cursor=pointer]:
                - /url: /admin/nabh-indicators
                - generic [aria-hidden] [ref=e491]: NB
              - button "Advanced" [expanded] [ref=e493] [cursor=pointer]
              - generic [ref=e505]:
                - link "Directory" [ref=e506] [cursor=pointer]:
                  - /url: /directory
                - link "Hospital groups" [ref=e513] [cursor=pointer]:
                  - /url: /hospital-groups
                - link "Single Sign-On" [ref=e520] [cursor=pointer]:
                  - /url: /admin/sso
                  - generic [aria-hidden] [ref=e523]: SSO
                - link "Access Requests" [ref=e525] [cursor=pointer]:
                  - /url: /admin/access-requests
                  - generic [aria-hidden] [ref=e528]: AR
                - link "Onboarding workbook" [ref=e530] [cursor=pointer]:
                  - /url: /admin/workbook
                - link "Research data exports" [ref=e538] [cursor=pointer]:
                  - /url: /admin/research-exports
                - link "Knowledge changes" [ref=e545] [cursor=pointer]:
                  - /url: /admin/knowledge-changes
                - link "Built-in Pipelines" [ref=e556] [cursor=pointer]:
                  - /url: /admin/integration-hub
                  - generic [aria-hidden] [ref=e559]: IH
                - link "Forms" [ref=e561] [cursor=pointer]:
                  - /url: /admin/forms
                  - generic [aria-hidden] [ref=e564]: Frm
                - link "API keys" [ref=e566] [cursor=pointer]:
                  - /url: /admin/api-keys
                  - generic [aria-hidden] [ref=e569]: Key
                - link "Connected apps" [ref=e571] [cursor=pointer]:
                  - /url: /admin/connected-apps
                  - generic [aria-hidden] [ref=e574]: App
                - link "Webhooks" [ref=e576] [cursor=pointer]:
                  - /url: /admin/webhooks
                  - generic [aria-hidden] [ref=e579]: WH
                - link "Device Integration" [ref=e581] [cursor=pointer]:
                  - /url: /admin/devices
                  - generic [aria-hidden] [ref=e584]: Dev
                - link "Paired Devices" [ref=e586] [cursor=pointer]:
                  - /url: /admin/paired-devices
                  - generic [aria-hidden] [ref=e589]: PD
                - link "Machines" [ref=e591] [cursor=pointer]:
                  - /url: /admin/machines
                  - generic [aria-hidden] [ref=e594]: MC
                - link "Hospital Binding" [ref=e596] [cursor=pointer]:
                  - /url: /admin/hospital-binding
                  - generic [aria-hidden] [ref=e599]: HB
      - generic [ref=e601]:
        - separator
        - button "Collapse" [ref=e603] [cursor=pointer]:
          - paragraph [ref=e608]: Collapse
        - paragraph [ref=e610]: v3.36.1 · 3c58219 · Dec 30, 2026
    - main [ref=e611]:
      - navigation "Breadcrumb" [ref=e613]:
        - list [ref=e614]:
          - listitem [ref=e615]:
            - link "Administration" [ref=e616] [cursor=pointer]:
              - /url: /admin
            - generic [aria-hidden] [ref=e617]: /
          - listitem [ref=e618]:
            - generic [ref=e619]: Access Requests
      - generic [ref=e621]:
        - generic [ref=e623]:
          - generic [ref=e624]:
            - generic [aria-hidden] [ref=e625]: AR
            - generic [ref=e626]:
              - heading "IAM Access Requests" [level=1] [ref=e627]
              - paragraph [ref=e628]: Time-bound module permissions with approval, expiry, and audit trail. Record-level sharing remains Zanzibar/ReBAC.
          - button "Request access" [ref=e630] [cursor=pointer]
        - generic [ref=e635]:
          - generic [ref=e636]: 0 pending
          - generic [ref=e642]: 0 active grants
          - generic [ref=e648]: "Default request window: 8 hours"
        - generic [ref=e650]:
          - generic [ref=e652]:
            - paragraph [ref=e660]: Normal access
            - generic [ref=e661]:
              - generic [ref=e662]: Self request
              - generic [ref=e669]: Access manager
            - paragraph [ref=e671]: Temporary module permissions for shift coverage and routine operations
          - generic [ref=e673]:
            - paragraph [ref=e681]: Elevated access
            - generic [ref=e682]:
              - generic [ref=e683]: Doctor / nurse / staff
              - generic [ref=e690]: Hospital admin or super admin
            - paragraph [ref=e692]: Admin, security, HR, audit review, NDPS, write-off, concession, PCPNDT, mortality
          - generic [ref=e694]:
            - paragraph [ref=e702]: Break-glass
            - generic [ref=e703]:
              - generic [ref=e704]: Doctor / nurse
              - generic [ref=e711]: Audit reviewer
            - paragraph [ref=e713]: Patient-scoped emergency access starts immediately and is reviewed after use
        - radiogroup [ref=e714]:
          - generic [ref=e716]:
            - radio "All"
            - generic [ref=e717] [cursor=pointer]: All
          - generic [ref=e718]:
            - radio "Pending" [checked]
            - generic [ref=e719] [cursor=pointer]: Pending
          - generic [ref=e720]:
            - radio "Approved"
            - generic [ref=e721] [cursor=pointer]: Approved
          - generic [ref=e722]:
            - radio "Rejected"
            - generic [ref=e723] [cursor=pointer]: Rejected
          - generic [ref=e724]:
            - radio "Revoked"
            - generic [ref=e725] [cursor=pointer]: Revoked
          - generic [ref=e726]:
            - radio "Expired"
            - generic [ref=e727] [cursor=pointer]: Expired
        - table [ref=e728]:
          - rowgroup [ref=e729]:
            - row [ref=e730]:
              - columnheader "Request" [ref=e731]
              - columnheader "Target" [ref=e732]
              - columnheader "Modules" [ref=e733]
              - columnheader "Permissions" [ref=e734]
              - columnheader "Expiry" [ref=e735]
              - columnheader "Status" [ref=e736]
              - columnheader [ref=e737]
          - rowgroup
  - alert [ref=e740]:
    - generic [ref=e741]: Access request updated
    - button "Dismiss notification" [ref=e743] [cursor=pointer]
```

# Test source

```ts
  1  | /**
  2  |  * A receptionist follows a link to the blood bank, which their role does not
  3  |  * include. The guard used to drop them on the dashboard with no word of why.
  4  |  * Now the screen says which page refused and which permission it needs, they
  5  |  * ask for it from there, an administrator approves it on the review screen,
  6  |  * and the page opens. (That the approvers are notified is proven by
  7  |  * `iam_access_request_notify_test.rs`.) An address no screen answers says so.
  8  |  */
  9  | import { expect, freshPerson, test } from "./support/world";
  10 | 
  11 | const PAGE = "/blood-bank";
  12 | const NEEDED = "blood_bank.donors.list";
  13 | 
  14 | test("a refused user sees why, asks for access, and gets in once approved", async ({
  15 |   hospital,
  16 | }) => {
  17 |   const person = freshPerson();
  18 |   const name = `${person.firstName} ${person.lastName}`;
  19 |   const staff = await hospital.newStaff("receptionist", name);
  20 |   const page = staff.page;
  21 | 
  22 |   await page.goto(PAGE);
  23 |   await expect(page).toHaveURL(/\/forbidden$/);
  24 |   await expect(
  25 |     page.getByRole("heading", { name: "You don't have access to this page" }),
  26 |   ).toBeVisible();
  27 |   await expect(page.getByText(PAGE, { exact: true })).toBeVisible();
  28 |   await expect(page.getByText(NEEDED, { exact: true })).toBeVisible();
  29 | 
  30 |   await page.getByRole("button", { name: "Request access" }).click();
  31 |   const form = page.getByRole("form", { name: "Request access" });
  32 |   await form.getByRole("button", { name: "Send request" }).click();
  33 |   await expect(form.getByText(/Say what you need to do/)).toBeVisible();
  34 |   await form
  35 |     .getByRole("textbox", { name: "Why do you need it?" })
  36 |     .fill("Covering the blood bank desk this shift");
  37 |   await form.getByText("1 day").click();
  38 |   await form.getByRole("button", { name: "Send request" }).click();
  39 |   await expect(page.getByText("Request waiting for review")).toBeVisible();
  40 | 
  41 |   const admin = await hospital.asAdmin();
  42 |   await admin.goto("/admin/access-requests");
  43 |   const row = admin.getByRole("row").filter({ hasText: name });
  44 |   await row.getByRole("button", { name: "Approve" }).click();
  45 |   await admin.getByRole("dialog").getByRole("button", { name: "Confirm" }).click();
  46 |   await expect(row).toBeHidden();
  47 | 
  48 |   // The approval bumps the permission version; the next load reads it.
> 49 |   await page.goto(PAGE);
     |              ^ Error: page.goto: Target page, context or browser has been closed
  50 |   await page.reload();
  51 |   await expect(page).toHaveURL(new RegExp(`${PAGE}$`));
  52 |   await expect(page.getByRole("heading", { name: "You don't have access to this page" })).toHaveCount(0);
  53 | });
  54 | 
  55 | test("an address no screen answers says so, inside the app", async ({ hospital }) => {
  56 |   const page = await hospital.as("receptionist");
  57 |   await page.goto("/no-such-module/42");
  58 |   await expect(
  59 |     page.getByRole("heading", { name: "There is no page at this address" }),
  60 |   ).toBeVisible();
  61 |   await expect(page.getByText("/no-such-module/42", { exact: true })).toBeVisible();
  62 |   await expect(page.locator('[data-testid="app-sidebar"]')).toBeVisible();
  63 |   await page.getByRole("button", { name: "Go to dashboard" }).click();
  64 |   await expect(page).toHaveURL(/\/dashboard$/);
  65 | });
  66 | 
```