# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/message-simulator.spec.ts >> message simulator — the patient's phone >> a number nobody has messaged shows an empty phone, not an error
- Location: e2e/journeys/message-simulator.spec.ts:78:3

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: locator.click: Test timeout of 30000ms exceeded.
Call log:
  - waiting for getByText('Number or email', { exact: true })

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
            - paragraph [ref=e60]: E2E Super Admin mx8f2ial
            - paragraph [ref=e61]: super admin
  - navigation [ref=e62]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - heading "Core" [level=2] [ref=e73]
        - link "All apps" [ref=e74] [cursor=pointer]:
          - /url: /home
        - separator [ref=e82]
      - generic [ref=e83]:
        - link [ref=e84] [cursor=pointer]:
          - /url: /dashboard
          - generic [aria-hidden] [ref=e87]: DB
          - generic [ref=e88]: Dashboard
          - button "Add to favourites" [ref=e90]
        - link [ref=e94] [cursor=pointer]:
          - /url: /approvals
          - generic [ref=e100]: Approvals
          - button "Add to favourites" [ref=e102]
        - link [ref=e106] [cursor=pointer]:
          - /url: /health-pulse
          - generic [aria-hidden] [ref=e109]: HP
          - generic [ref=e110]: Health Pulse
          - button "Add to favourites" [ref=e112]
        - link [ref=e116] [cursor=pointer]:
          - /url: /health-intel
          - generic [aria-hidden] [ref=e119]: HI
          - generic [ref=e120]: Health intelligence
          - button "Add to favourites" [ref=e122]
        - link [ref=e126] [cursor=pointer]:
          - /url: /order-sets
          - generic [aria-hidden] [ref=e129]: OS
          - generic [ref=e130]: Order Sets
          - button "Add to favourites" [ref=e132]
        - link [ref=e136] [cursor=pointer]:
          - /url: /home-healthcare
          - generic [ref=e144]: Home healthcare
          - button "Add to favourites" [ref=e146]
        - link [ref=e150] [cursor=pointer]:
          - /url: /home-visits
          - generic [ref=e156]: Home visits
          - button "Add to favourites" [ref=e158]
        - link [ref=e162] [cursor=pointer]:
          - /url: /care-view
          - generic [aria-hidden] [ref=e165]: CV
          - generic [ref=e166]: Care View
          - button "Add to favourites" [ref=e168]
        - link [ref=e172] [cursor=pointer]:
          - /url: /communications
          - generic [aria-hidden] [ref=e175]: Com
          - generic [ref=e176]: Communications
          - button "Add to favourites" [ref=e178]
        - link [ref=e182] [cursor=pointer]:
          - /url: /camp
          - generic [aria-hidden] [ref=e185]: Cmp
          - generic [ref=e186]: Camp Management
          - button "Add to favourites" [ref=e188]
        - link [ref=e192] [cursor=pointer]:
          - /url: /housekeeping
          - generic [aria-hidden] [ref=e195]: HK
          - generic [ref=e196]: Housekeeping
          - button "Add to favourites" [ref=e198]
        - link [ref=e202] [cursor=pointer]:
          - /url: /facilities
          - generic [aria-hidden] [ref=e205]: Fac
          - generic [ref=e206]: Facilities Management
          - button "Add to favourites" [ref=e208]
        - link [ref=e212] [cursor=pointer]:
          - /url: /security
          - generic [aria-hidden] [ref=e215]: Sec
          - generic [ref=e216]: Security
          - button "Add to favourites" [ref=e218]
        - link [ref=e222] [cursor=pointer]:
          - /url: /security/intelligence
          - generic [ref=e228]: Security intelligence
          - button "Add to favourites" [ref=e230]
        - link [ref=e234] [cursor=pointer]:
          - /url: /security/medbrains-access
          - generic [ref=e240]: MedBrains access
          - button "Add to favourites" [ref=e242]
        - link [ref=e246] [cursor=pointer]:
          - /url: /mrd
          - generic [aria-hidden] [ref=e249]: MRD
          - generic [ref=e250]: Medical Records
          - button "Add to favourites" [ref=e252]
        - link [ref=e256] [cursor=pointer]:
          - /url: /clinical-kb
          - generic [aria-hidden] [ref=e259]: KB
          - generic [ref=e260]: Clinical Knowledge
          - button "Add to favourites" [ref=e262]
        - link [ref=e266] [cursor=pointer]:
          - /url: /uhi-requests
          - generic [ref=e272]: UHI requests
          - button "Add to favourites" [ref=e274]
        - link [ref=e278] [cursor=pointer]:
          - /url: /marketing
          - generic [ref=e285]: Marketing
          - button "Add to favourites" [ref=e287]
        - link [ref=e291] [cursor=pointer]:
          - /url: /quality
          - generic [aria-hidden] [ref=e294]: QA
          - generic [ref=e295]: Quality
          - button "Add to favourites" [ref=e297]
        - link [ref=e301] [cursor=pointer]:
          - /url: /infection-control
          - generic [aria-hidden] [ref=e304]: IC
          - generic [ref=e305]: Infection Control
          - button "Add to favourites" [ref=e307]
        - link [ref=e311] [cursor=pointer]:
          - /url: /regulatory
          - generic [aria-hidden] [ref=e314]: Reg
          - generic [ref=e315]: Regulatory Compliance
          - button "Add to favourites" [ref=e317]
        - link [ref=e321] [cursor=pointer]:
          - /url: /privacy-compliance
          - generic [aria-hidden] [ref=e324]: DP
          - generic [ref=e325]: Privacy & CERT-In
          - button "Add to favourites" [ref=e327]
        - link [ref=e331] [cursor=pointer]:
          - /url: /abdm/dashboard
          - generic [ref=e338]: ABDM dashboard
          - button "Add to favourites" [ref=e340]
        - link [ref=e344] [cursor=pointer]:
          - /url: /audit
          - generic [aria-hidden] [ref=e347]: Aud
          - generic [ref=e348]: Audit Trail
          - button "Add to favourites" [ref=e350]
        - link [ref=e354] [cursor=pointer]:
          - /url: /terminology/snomed
          - generic [ref=e367]: SNOMED CT
          - button "Add to favourites" [ref=e369]
        - link [ref=e373] [cursor=pointer]:
          - /url: /occupational-health
          - generic [aria-hidden] [ref=e376]: OH
          - generic [ref=e377]: Occupational Health
          - button "Add to favourites" [ref=e379]
      - generic [ref=e383]:
        - separator [ref=e384]
        - generic [ref=e385]:
          - button "Admin" [expanded] [ref=e386] [cursor=pointer]:
            - generic [aria-hidden] [ref=e389]: Usr
          - generic [ref=e395]:
            - link "Users" [ref=e396] [cursor=pointer]:
              - /url: /admin/users
              - generic [aria-hidden] [ref=e399]: Usr
            - link "Doctors" [ref=e401] [cursor=pointer]:
              - /url: /admin/doctors
              - generic [aria-hidden] [ref=e404]: Doc
            - link "Roles & Permissions" [ref=e406] [cursor=pointer]:
              - /url: /admin/roles
              - generic [aria-hidden] [ref=e409]: Rol
            - link "Access Groups" [ref=e411] [cursor=pointer]:
              - /url: /admin/groups
              - generic [aria-hidden] [ref=e414]: Grp
            - link "Setup Center" [ref=e416] [cursor=pointer]:
              - /url: /setup
              - generic [aria-hidden] [ref=e419]: Set
            - link "Kernel" [ref=e421] [cursor=pointer]:
              - /url: /admin/kernel
            - link "Settings" [ref=e428] [cursor=pointer]:
              - /url: /admin/settings
              - generic [aria-hidden] [ref=e431]: Cfg
            - link "Document Templates" [ref=e433] [cursor=pointer]:
              - /url: /admin/document-templates
              - generic [aria-hidden] [ref=e436]: DT
            - link "Test cycles" [ref=e438] [cursor=pointer]:
              - /url: /admin/test-cycles
            - link "Documents & Printing" [ref=e445] [cursor=pointer]:
              - /url: /admin/documents
              - generic [aria-hidden] [ref=e448]: Dcs
            - link "Message Simulator" [ref=e450] [cursor=pointer]:
              - /url: /admin/message-simulator
            - link "Queues" [ref=e458] [cursor=pointer]:
              - /url: /admin/queues
            - link "Import history" [ref=e465] [cursor=pointer]:
              - /url: /admin/history-import
            - link "Doctor Schedules" [ref=e472] [cursor=pointer]:
              - /url: /admin/doctor-schedules
              - generic [aria-hidden] [ref=e475]: DS
            - link "NABH Indicators" [ref=e477] [cursor=pointer]:
              - /url: /admin/nabh-indicators
              - generic [aria-hidden] [ref=e480]: NB
            - button "Advanced" [ref=e482] [cursor=pointer]
    - generic [ref=e493]:
      - separator
      - button "Collapse" [ref=e495] [cursor=pointer]:
        - paragraph [ref=e500]: Collapse
      - paragraph [ref=e502]: v3.35.7 · eb28920 · Dec 4, 2026
  - main [ref=e503]:
    - navigation "Breadcrumb" [ref=e505]:
      - list [ref=e506]:
        - listitem [ref=e507]:
          - link "Administration" [ref=e508] [cursor=pointer]:
            - /url: /admin
          - generic [aria-hidden] [ref=e509]: /
        - listitem [ref=e510]:
          - generic [ref=e511]: Message Simulator
    - generic [ref=e513]:
      - generic [ref=e517]:
        - heading "Message simulator" [level=1] [ref=e518]
        - paragraph [ref=e519]: What a patient's phone would have received — dev and test only, nothing is sent.
      - alert "The message simulator is off on this server" [ref=e520]:
        - generic [ref=e526]:
          - generic [ref=e527]: The message simulator is off on this server
          - generic [ref=e529]: Messages are sent for real here. On a dev or test server, start the backend with MEDBRAINS_NOTIFY_SIMULATOR=true to capture them instead.
  - button "Open MedBrains assistant (drag to reposition)" [ref=e530]
```

# Test source

```ts
  1  | /**
  2  |  * Message simulator — what the patient's phone shows after the hospital
  3  |  * messages them (RFCs/modules/RFC-MODULE-notification-simulator.md, S1).
  4  |  *
  5  |  * Needs a backend started with MEDBRAINS_NOTIFY_SIMULATOR=true (make dev reads
  6  |  * it from .env). Every step is one a person does: an admin turns on the
  7  |  * token-call SMS, a desk calls the patient from the console, and the phone
  8  |  * view shows the SMS the patient would have received.
  9  |  */
  10 | import { expect, test } from "@playwright/test";
  11 | import { routeApiDirect } from "../helpers";
  12 | import { api, getAuthContextFromCookies } from "../helpers/api";
  13 | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  14 | 
  15 | test.describe("message simulator — the patient's phone", () => {
  16 |   test("a patient called from the console receives the token SMS", async ({ page, request }) => {
  17 |     const ctx = await getAuthContextFromCookies(request);
  18 |     const settings = await api<Array<{ key: string; value: unknown }>>(
  19 |       ctx,
  20 |       "GET",
  21 |       "/api/setup/settings?category=notifications",
  22 |     );
  23 |     const wasOn = settings.find((row) => row.key === "token_call_sms")?.value === true;
  24 |     await api(ctx, "PUT", "/api/setup/settings", {
  25 |       category: "notifications",
  26 |       key: "token_call_sms",
  27 |       value: true,
  28 |     });
  29 | 
  30 |     try {
  31 |       const patient = await createPatientApi(ctx, { firstName: "Asha" });
  32 |       // Its own department, so the desk's queue holds just this patient —
  33 |       // a shared one fills up with other runs' tokens.
  34 |       const suffix = crypto.randomUUID().slice(0, 8).toUpperCase();
  35 |       const opd = { name: `Simulator OPD ${suffix}` };
  36 |       const { id: opdId } = await api<{ id: string }>(ctx, "POST", "/api/setup/departments", {
  37 |         code: `SIM${suffix}`,
  38 |         name: opd.name,
  39 |         department_type: "clinical",
  40 |       });
  41 |       await createEncounter(ctx, patient.id, { departmentId: opdId });
  42 | 
  43 |       // The desk calls them.
  44 |       await routeApiDirect(page);
  45 |       await page.goto("/token-console");
  46 |       // A desk works its own department's queue, not the whole hospital's.
  47 |       const department = page.getByPlaceholder("All departments");
  48 |       await department.click();
  49 |       await department.fill(opd.name);
  50 |       await page.getByRole("option", { name: opd.name, exact: true }).click();
  51 |       const row = page.getByRole("row", { name: new RegExp(`Asha ${patient.last_name}`) });
  52 |       await row.getByRole("button", { name: "Call", exact: true }).click();
  53 |       await expect(row.getByText("Called", { exact: true })).toBeVisible();
  54 | 
  55 |       // What their phone got.
  56 |       await page.goto("/admin/message-simulator");
  57 |       const picker = page.getByRole("textbox", { name: "Patient" });
  58 |       await picker.fill(patient.uhid);
  59 |       await page.getByRole("option", { name: new RegExp(patient.uhid) }).click();
  60 | 
  61 |       const phone = page.getByLabel("Simulated phone");
  62 |       const called = phone
  63 |         .getByTestId("simulated-message")
  64 |         .filter({ hasText: "sms.token_called" });
  65 |       await expect(called).toContainText(
  66 |         new RegExp(`Token .* has been called\\. Please come to ${opd.name}\\.`),
  67 |         { timeout: 20_000 },
  68 |       );
  69 |     } finally {
  70 |       await api(ctx, "PUT", "/api/setup/settings", {
  71 |         category: "notifications",
  72 |         key: "token_call_sms",
  73 |         value: wasOn,
  74 |       });
  75 |     }
  76 |   });
  77 | 
  78 |   test("a number nobody has messaged shows an empty phone, not an error", async ({ page }) => {
  79 |     await routeApiDirect(page);
  80 |     await page.goto("/admin/message-simulator");
> 81 |     await page.getByText("Number or email", { exact: true }).click();
     |                                                              ^ Error: locator.click: Test timeout of 30000ms exceeded.
  82 |     await page.getByLabel("Phone number or email").fill("+91 90000 00001");
  83 |     await expect(page.getByText("No SMS sent to this person yet.")).toBeVisible();
  84 |   });
  85 | });
  86 | 
```