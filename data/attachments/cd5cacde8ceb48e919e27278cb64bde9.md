# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/walk-in.spec.ts >> a walk-in is registered, called, told by SMS, and seen
- Location: e2e/journeys/walk-in.spec.ts:20:1

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.fill: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('textbox', { name: 'Patient' })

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
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Receptionist my1b6x10
            - paragraph [ref=f1e62]: receptionist
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Patient Registration" [level=2] [ref=f1e75]
        - link "All apps" [ref=f1e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e84]
      - generic [ref=f1e85]:
        - link [ref=f1e86] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e89]: Pt
          - generic [ref=f1e90]: Patients
          - button "Add to favourites" [ref=f1e92]
        - link [ref=f1e96] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e99]: TB
          - generic [ref=f1e100]: Token Board
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e109]: TC
          - generic [ref=f1e110]: Token Console
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e119]: FO
          - generic [ref=f1e120]: Front Office
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e132]: Queues
          - button "Add to favourites" [ref=f1e134]
    - generic [ref=f1e138]:
      - separator
      - button "Collapse" [ref=f1e140] [cursor=pointer]:
        - paragraph [ref=f1e145]: Collapse
      - paragraph [ref=f1e147]: v3.36.1 · d1567a4 · Dec 24, 2026
  - main [ref=f1e148]:
    - navigation "Breadcrumb" [ref=f1e150]:
      - list [ref=f1e151]:
        - listitem [ref=f1e152]:
          - link "Patients" [ref=f1e153] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e154]: /
        - listitem [ref=f1e155]:
          - generic [ref=f1e156]: Thara Devvelshan · UHID-00012
    - generic [ref=f1e158]:
      - generic [aria-hidden]:
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
        - generic: E2E Receptionist my1b6x10 · 12/24/26, 8:58 AM
      - generic [ref=f1e160]:
        - generic [ref=f1e162]:
          - generic [ref=f1e163]:
            - generic [aria-hidden] [ref=f1e164]: Pt
            - heading "Thara Devvelshan" [level=1] [ref=f1e166]
          - generic [ref=f1e168]:
            - button "Print" [ref=f1e169] [cursor=pointer]
            - button "Patient Ledger" [ref=f1e177] [cursor=pointer]
            - button "Patient Directory" [ref=f1e183] [cursor=pointer]
        - region "Safety alerts" [ref=f1e186]:
          - generic [ref=f1e187]: Allergy status not asked
        - generic [ref=f1e194]:
          - generic [ref=f1e196]:
            - generic [ref=f1e198]:
              - generic [ref=f1e199]:
                - button "Patient" [ref=f1e201] [cursor=pointer]
                - button "OPD" [ref=f1e209] [cursor=pointer]
                - button "ER" [ref=f1e218] [cursor=pointer]
                - button "Camp" [ref=f1e226] [cursor=pointer]
                - button "Billing" [ref=f1e234] [cursor=pointer]
              - generic [ref=f1e241]:
                - button "Actions" [ref=f1e242] [cursor=pointer]
                - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f1e248]': 5/5 ready
            - generic [ref=f1e252]:
              - generic [ref=f1e253]:
                - generic [ref=f1e254]: Active OPD
                - generic [ref=f1e256]: General
                - generic [ref=f1e258]: Self Pay
                - generic [ref=f1e260]: 1 pending bill
              - generic [ref=f1e262]:
                - generic [ref=f1e263]: UHID UHID-00012
                - generic [ref=f1e265]: Female
                - generic [ref=f1e267]: 46y
                - generic [ref=f1e269]: +91 9104297676
            - generic [ref=f1e271]:
              - tablist [ref=f1e272]:
                - tab "Overview" [selected] [ref=f1e273] [cursor=pointer]
                - tab "Allergies" [ref=f1e279] [cursor=pointer]
                - tab "Immunisations" [ref=f1e284] [cursor=pointer]
                - tab "Timeline" [ref=f1e295] [cursor=pointer]
                - tab "Visits" [ref=f1e304] [cursor=pointer]
              - button "More (9)" [ref=f1e312] [cursor=pointer]
          - tabpanel "Overview" [ref=f1e322]:
            - generic [ref=f1e323]:
              - generic [ref=f1e325]:
                - generic [ref=f1e326]:
                  - heading "Recent Visits & Active Care" [level=5] [ref=f1e331]
                  - generic [ref=f1e332]: 1 encounter
                - generic [ref=f1e335]:
                  - generic [ref=f1e336]:
                    - generic [ref=f1e337]:
                      - generic [ref=f1e338]: OPD
                      - paragraph [ref=f1e340]: open
                    - link "Open" [ref=f1e341] [cursor=pointer]:
                      - /url: /opd/encounters/22d6bff8-7dd5-45f7-9be3-633842b3443f
                  - paragraph [ref=f1e347]: 24 Dec 2026 · open
              - generic [ref=f1e348]:
                - generic [ref=f1e349]:
                  - heading "Demographics" [level=5] [ref=f1e350]
                  - generic [ref=f1e351]:
                    - generic [ref=f1e352]:
                      - paragraph [ref=f1e353]: UHID
                      - paragraph [ref=f1e354]: UHID-00012
                    - generic [ref=f1e355]:
                      - paragraph [ref=f1e356]: Name
                      - paragraph [ref=f1e357]: Thara Devvelshan
                    - generic [ref=f1e358]:
                      - paragraph [ref=f1e359]: Gender
                      - paragraph [ref=f1e360]: Female
                    - generic [ref=f1e361]:
                      - paragraph [ref=f1e362]: Date of Birth
                      - paragraph [ref=f1e363]: 1 Jan 1980 (46y)
                    - generic [ref=f1e364]:
                      - paragraph [ref=f1e365]: Blood Group
                      - paragraph [ref=f1e366]: —
                    - generic [ref=f1e367]:
                      - paragraph [ref=f1e368]: Marital Status
                      - paragraph [ref=f1e369]: "-"
                    - generic [ref=f1e370]:
                      - paragraph [ref=f1e371]: Phone
                      - paragraph [ref=f1e372]: +91 9104297676
                    - generic [ref=f1e373]:
                      - paragraph [ref=f1e374]: Email
                      - paragraph [ref=f1e375]: —
                    - generic [ref=f1e376]:
                      - paragraph [ref=f1e377]: Category
                      - paragraph [ref=f1e378]: General
                    - generic [ref=f1e379]:
                      - paragraph [ref=f1e380]: Financial Class
                      - paragraph [ref=f1e381]: Self Pay
                - generic [ref=f1e382]:
                  - generic [ref=f1e383]:
                    - heading "Visit Summary" [level=5] [ref=f1e384]
                    - generic [ref=f1e385]:
                      - generic [ref=f1e386]:
                        - paragraph [ref=f1e387]: Total Visits
                        - paragraph [ref=f1e388]: "1"
                      - generic [ref=f1e389]:
                        - paragraph [ref=f1e390]: Last Visit
                        - paragraph [ref=f1e391]: 24 Dec 2026
                      - generic [ref=f1e392]:
                        - paragraph [ref=f1e393]: Registration
                        - paragraph [ref=f1e394]: new
                      - generic [ref=f1e395]:
                        - paragraph [ref=f1e396]: Registered
                        - paragraph [ref=f1e397]: 24 Dec 2026
                  - generic [ref=f1e398]:
                    - heading "Messaging consent" [level=5] [ref=f1e399]
                    - generic [ref=f1e400]:
                      - generic [ref=f1e401]:
                        - generic [ref=f1e402]:
                          - paragraph [ref=f1e403]: Hospital updates on WhatsApp
                          - paragraph [ref=f1e404]: Never asked
                        - generic [ref=f1e406]:
                          - switch "Hospital updates on WhatsApp" [ref=f1e407]
                          - generic [aria-hidden] [ref=f1e408] [cursor=pointer]
                      - generic [ref=f1e411]:
                        - generic [ref=f1e412]:
                          - paragraph [ref=f1e413]: Hospital updates by email
                          - paragraph [ref=f1e414]: No email address on file
                        - switch "Hospital updates by email" [disabled] [ref=f1e417]
                      - generic [ref=f1e421]:
                        - generic [ref=f1e422]:
                          - paragraph [ref=f1e423]: Optional texts, such as “your token is called”
                          - paragraph [ref=f1e424]: Allowed — never withdrawn
                        - generic [ref=f1e426]:
                          - switch "Optional texts, such as “your token is called”" [checked] [ref=f1e427]
                          - generic [aria-hidden] [ref=f1e428] [cursor=pointer]
                      - paragraph [ref=f1e431]: Texts about registration and the visit itself need no agreement.
                  - generic [ref=f1e432]:
                    - generic [ref=f1e433]:
                      - heading "Privacy consent (DPDP)" [level=5] [ref=f1e434]
                      - button "Record notice" [ref=f1e435] [cursor=pointer]
                    - paragraph [ref=f1e438]: The privacy notice has not been recorded for this patient.
                  - generic [ref=f1e439]:
                    - generic [ref=f1e440]:
                      - heading "Privacy requests (DPDP)" [level=5] [ref=f1e441]
                      - generic [ref=f1e442]:
                        - button "What we hold" [ref=f1e443] [cursor=pointer]
                        - button "New request" [ref=f1e446] [cursor=pointer]
                    - paragraph [ref=f1e449]: No privacy requests.
                  - generic [ref=f1e450]:
                    - generic [ref=f1e451]:
                      - heading "Came through" [level=5] [ref=f1e452]
                      - button "Change campaign" [ref=f1e453] [cursor=pointer]
                    - generic [ref=f1e456]:
                      - paragraph [ref=f1e457]: "Source: Walk-in"
                      - paragraph [ref=f1e458]: No campaign recorded
```

# Test source

```ts
  1  | /**
  2  |  * The message simulator's phone view: what a patient's or staff member's phone
  3  |  * would have received (dev and test only; the server refuses it in production).
  4  |  */
  5  | import { expect, type Locator, type Page } from "@playwright/test";
  6  | import { expectScreenAccessible } from "../support/a11y";
  7  | 
  8  | export type Channel = "SMS" | "WhatsApp" | "Email";
  9  | 
  10 | export class Phone {
  11 |   constructor(private readonly page: Page) {}
  12 | 
  13 |   /** Opens the phone of the patient with this UHID. */
  14 |   async openFor(uhid: string): Promise<void> {
  15 |     await this.page.goto("/admin/message-simulator");
  16 |     await expectScreenAccessible(this.page, "message-simulator");
  17 |     const picker = this.page.getByRole("textbox", { name: "Patient" });
> 18 |     await picker.fill(uhid);
     |                  ^ Error: locator.fill: Target page, context or browser has been closed
  19 |     await this.page.getByRole("option", { name: new RegExp(uhid) }).click();
  20 |     await expect(this.page.getByLabel("Simulated phone")).toBeVisible();
  21 |   }
  22 | 
  23 |   /** The messages of one channel, newest first. */
  24 |   async messages(channel: Channel): Promise<Locator> {
  25 |     const phone = this.page.getByLabel("Simulated phone");
  26 |     await phone.getByRole("tab", { name: new RegExp(`^${channel}`) }).click();
  27 |     return phone.getByRole("tabpanel").getByTestId("simulated-message");
  28 |   }
  29 | 
  30 |   /** Waits for a message of this event type on this channel, and returns it. */
  31 |   async received(channel: Channel, eventType: string, text: RegExp): Promise<Locator> {
  32 |     const message = (await this.messages(channel)).filter({ hasText: eventType });
  33 |     await expect(message).toContainText(text, { timeout: 20_000 });
  34 |     return message;
  35 |   }
  36 | }
  37 | 
```