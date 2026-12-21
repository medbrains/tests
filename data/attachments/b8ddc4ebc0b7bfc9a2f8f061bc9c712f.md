# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/privacy-requests.spec.ts >> the desk records an erasure request and the privacy officer answers it
- Location: e2e/journeys/privacy-requests.spec.ts:12:1

# Error details

```
Test timeout of 90000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByRole('tab', { name: 'Privacy requests' })

```

# Page snapshot

```yaml
- generic [ref=f2e1]:
  - generic [ref=f2e3]:
    - banner [ref=f2e4]:
      - generic [ref=f2e5]:
        - paragraph [ref=f2e9] [cursor=pointer]: MedBrains HMS
        - generic [ref=f2e10]:
          - separator [ref=f2e11]
          - button "Search... ⌘K" [ref=f2e12] [cursor=pointer]:
            - generic [ref=f2e13]:
              - paragraph [ref=f2e19]: Search...
              - generic [ref=f2e20]: ⌘K
          - button "Help" [ref=f2e21] [cursor=pointer]
          - button "Notes" [ref=f2e26] [cursor=pointer]
          - button "Notifications" [ref=f2e32] [cursor=pointer]
          - generic [ref=f2e37] [cursor=pointer]:
            - checkbox "Switch to dark mode"
          - button "Language" [ref=f2e48] [cursor=pointer]
          - separator [ref=f2e56]
          - generic [ref=f2e57] [cursor=pointer]:
            - generic [ref=f2e58]: D
            - generic [ref=f2e60]:
              - paragraph [ref=f2e61]: Desk X1IFQH
              - paragraph [ref=f2e62]: receptionist
    - navigation [ref=f2e63]:
      - generic [ref=f2e66]:
        - generic [ref=f2e67]:
          - heading "Patient Registration" [level=2] [ref=f2e75]
          - link "All apps" [ref=f2e76] [cursor=pointer]:
            - /url: /home
          - separator [ref=f2e84]
        - generic [ref=f2e85]:
          - link [ref=f2e86] [cursor=pointer]:
            - /url: /patients
            - generic [aria-hidden] [ref=f2e89]: Pt
            - generic [ref=f2e90]: Patients
            - button "Add to favourites" [ref=f2e92]
          - link [ref=f2e96] [cursor=pointer]:
            - /url: /token-board
            - generic [aria-hidden] [ref=f2e99]: TB
            - generic [ref=f2e100]: Token Board
            - button "Add to favourites" [ref=f2e102]
          - link [ref=f2e106] [cursor=pointer]:
            - /url: /token-console
            - generic [aria-hidden] [ref=f2e109]: TC
            - generic [ref=f2e110]: Token Console
            - button "Add to favourites" [ref=f2e112]
          - link [ref=f2e116] [cursor=pointer]:
            - /url: /front-office
            - generic [aria-hidden] [ref=f2e119]: FO
            - generic [ref=f2e120]: Front Office
            - button "Add to favourites" [ref=f2e122]
          - link [ref=f2e126] [cursor=pointer]:
            - /url: /admin/queues
            - generic [ref=f2e132]: Queues
            - button "Add to favourites" [ref=f2e134]
      - generic [ref=f2e138]:
        - separator
        - button "Collapse" [ref=f2e140] [cursor=pointer]:
          - paragraph [ref=f2e145]: Collapse
        - paragraph [ref=f2e147]: v3.36.1 · 781d226 · Dec 21, 2026
    - main [ref=f2e148]:
      - navigation "Breadcrumb" [ref=f2e150]:
        - list [ref=f2e151]:
          - listitem [ref=f2e152]:
            - link "Patients" [ref=f2e153] [cursor=pointer]:
              - /url: /patients
            - generic [aria-hidden] [ref=f2e154]: /
          - listitem [ref=f2e155]:
            - generic [ref=f2e156]: Kavya RightsX1IFQH · UHID-00009
      - generic [ref=f2e158]:
        - generic [aria-hidden]:
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
          - generic: Desk X1IFQH · 12/21/26, 8:56 AM
        - generic [ref=f2e160]:
          - generic [ref=f2e162]:
            - generic [ref=f2e163]:
              - generic [aria-hidden] [ref=f2e164]: Pt
              - heading "Kavya RightsX1IFQH" [level=1] [ref=f2e166]
            - generic [ref=f2e168]:
              - button "Print" [ref=f2e169] [cursor=pointer]
              - button "Patient Ledger" [ref=f2e177] [cursor=pointer]
              - button "Patient Directory" [ref=f2e183] [cursor=pointer]
          - region "Safety alerts" [ref=f2e186]:
            - generic [ref=f2e187]: Allergy status not asked
          - generic [ref=f2e194]:
            - generic [ref=f2e196]:
              - generic [ref=f2e198]:
                - generic [ref=f2e199]:
                  - button "Patient" [ref=f2e201] [cursor=pointer]
                  - button "OPD" [ref=f2e209] [cursor=pointer]
                  - button "ER" [ref=f2e218] [cursor=pointer]
                  - button "Camp" [ref=f2e226] [cursor=pointer]
                  - button "Billing" [ref=f2e234] [cursor=pointer]
                - generic [ref=f2e241]:
                  - button "Actions" [ref=f2e242] [cursor=pointer]
                  - 'generic "Ready state: Complete, normal, safe, or ready-to-use workflow state." [ref=f2e248]': 5/5 ready
              - generic [ref=f2e252]:
                - generic [ref=f2e253]:
                  - generic [ref=f2e254]: Active OPD
                  - generic [ref=f2e256]: General
                  - generic [ref=f2e258]: Self Pay
                  - generic [ref=f2e260]: 1 pending bill
                - generic [ref=f2e262]:
                  - generic [ref=f2e263]: UHID UHID-00009
                  - generic [ref=f2e265]: Female
                  - generic [ref=f2e267]: 37y
                  - generic [ref=f2e269]: +91 9543358491
              - generic [ref=f2e271]:
                - tablist [ref=f2e272]:
                  - tab "Overview" [selected] [ref=f2e273] [cursor=pointer]
                  - tab "Allergies" [ref=f2e279] [cursor=pointer]
                  - tab "Immunisations" [ref=f2e284] [cursor=pointer]
                  - tab "Timeline" [ref=f2e295] [cursor=pointer]
                  - tab "Visits" [ref=f2e304] [cursor=pointer]
                - button "More (9)" [ref=f2e312] [cursor=pointer]
            - tabpanel "Overview" [ref=f2e322]:
              - generic [ref=f2e323]:
                - generic [ref=f2e325]:
                  - generic [ref=f2e326]:
                    - heading "Recent Visits & Active Care" [level=5] [ref=f2e331]
                    - generic [ref=f2e332]: 1 encounter
                  - generic [ref=f2e335]:
                    - generic [ref=f2e336]:
                      - generic [ref=f2e337]:
                        - generic [ref=f2e338]: OPD
                        - paragraph [ref=f2e340]: open
                      - link "Open" [ref=f2e341] [cursor=pointer]:
                        - /url: /opd/encounters/c4c95a98-ca55-4afc-96c0-e54636a3304b
                    - paragraph [ref=f2e347]: 21 Dec 2026 · open
                - generic [ref=f2e348]:
                  - generic [ref=f2e349]:
                    - heading "Demographics" [level=5] [ref=f2e350]
                    - generic [ref=f2e351]:
                      - generic [ref=f2e352]:
                        - paragraph [ref=f2e353]: UHID
                        - paragraph [ref=f2e354]: UHID-00009
                      - generic [ref=f2e355]:
                        - paragraph [ref=f2e356]: Name
                        - paragraph [ref=f2e357]: Kavya RightsX1IFQH
                      - generic [ref=f2e358]:
                        - paragraph [ref=f2e359]: Gender
                        - paragraph [ref=f2e360]: Female
                      - generic [ref=f2e361]:
                        - paragraph [ref=f2e362]: Date of Birth
                        - paragraph [ref=f2e363]: 1 Jan 1989 (37y)
                      - generic [ref=f2e364]:
                        - paragraph [ref=f2e365]: Blood Group
                        - paragraph [ref=f2e366]: —
                      - generic [ref=f2e367]:
                        - paragraph [ref=f2e368]: Marital Status
                        - paragraph [ref=f2e369]: "-"
                      - generic [ref=f2e370]:
                        - paragraph [ref=f2e371]: Phone
                        - paragraph [ref=f2e372]: +91 9543358491
                      - generic [ref=f2e373]:
                        - paragraph [ref=f2e374]: Email
                        - paragraph [ref=f2e375]: —
                      - generic [ref=f2e376]:
                        - paragraph [ref=f2e377]: Category
                        - paragraph [ref=f2e378]: General
                      - generic [ref=f2e379]:
                        - paragraph [ref=f2e380]: Financial Class
                        - paragraph [ref=f2e381]: Self Pay
                  - generic [ref=f2e382]:
                    - generic [ref=f2e383]:
                      - heading "Visit Summary" [level=5] [ref=f2e384]
                      - generic [ref=f2e385]:
                        - generic [ref=f2e386]:
                          - paragraph [ref=f2e387]: Total Visits
                          - paragraph [ref=f2e388]: "1"
                        - generic [ref=f2e389]:
                          - paragraph [ref=f2e390]: Last Visit
                          - paragraph [ref=f2e391]: 21 Dec 2026
                        - generic [ref=f2e392]:
                          - paragraph [ref=f2e393]: Registration
                          - paragraph [ref=f2e394]: new
                        - generic [ref=f2e395]:
                          - paragraph [ref=f2e396]: Registered
                          - paragraph [ref=f2e397]: 21 Dec 2026
                    - generic [ref=f2e398]:
                      - heading "Messaging consent" [level=5] [ref=f2e399]
                      - generic [ref=f2e400]:
                        - generic [ref=f2e401]:
                          - generic [ref=f2e402]:
                            - paragraph [ref=f2e403]: Hospital updates on WhatsApp
                            - paragraph [ref=f2e404]: Never asked
                          - generic [ref=f2e406]:
                            - switch "Hospital updates on WhatsApp" [ref=f2e407]
                            - generic [aria-hidden] [ref=f2e408] [cursor=pointer]
                        - generic [ref=f2e411]:
                          - generic [ref=f2e412]:
                            - paragraph [ref=f2e413]: Hospital updates by email
                            - paragraph [ref=f2e414]: No email address on file
                          - switch "Hospital updates by email" [disabled] [ref=f2e417]
                        - generic [ref=f2e421]:
                          - generic [ref=f2e422]:
                            - paragraph [ref=f2e423]: Optional texts, such as “your token is called”
                            - paragraph [ref=f2e424]: Allowed — never withdrawn
                          - generic [ref=f2e426]:
                            - switch "Optional texts, such as “your token is called”" [checked] [ref=f2e427]
                            - generic [aria-hidden] [ref=f2e428] [cursor=pointer]
                        - paragraph [ref=f2e431]: Texts about registration and the visit itself need no agreement.
                    - generic [ref=f2e432]:
                      - generic [ref=f2e433]:
                        - heading "Privacy consent (DPDP)" [level=5] [ref=f2e434]
                        - button "Record notice" [ref=f2e435] [cursor=pointer]
                      - paragraph [ref=f2e438]: The privacy notice has not been recorded for this patient.
                    - generic [ref=f2e439]:
                      - generic [ref=f2e440]:
                        - heading "Privacy requests (DPDP)" [level=5] [ref=f2e441]
                        - generic [ref=f2e442]:
                          - button "What we hold" [ref=f2e443] [cursor=pointer]
                          - button "New request" [ref=f2e446] [cursor=pointer]
                      - generic [ref=f2e450]:
                        - paragraph [ref=f2e451]: Erase their data
                        - generic [ref=f2e452]: Due in 90 days
                    - generic [ref=f2e454]:
                      - generic [ref=f2e455]:
                        - heading "Came through" [level=5] [ref=f2e456]
                        - button "Change campaign" [ref=f2e457] [cursor=pointer]
                      - generic [ref=f2e460]:
                        - paragraph [ref=f2e461]: "Source: Walk-in"
                        - paragraph [ref=f2e462]: No campaign recorded
  - dialog [ref=f2e464]:
    - banner [ref=f2e465]:
      - heading "What the hospital holds" [level=2] [ref=f2e466]
      - button "Close" [active] [ref=f2e467] [cursor=pointer]
    - generic [ref=f2e471]:
      - list [ref=f2e472]:
        - listitem [ref=f2e473]:
          - generic [ref=f2e474]: "Visits: 1"
        - listitem [ref=f2e476]:
          - generic [ref=f2e477]: "Bills: 1"
      - paragraph [ref=f2e479]: 1 staff opened this record in the last year.
```

# Test source

```ts
  1  | /**
  2  |  * DPDP rights desk: a patient asks the front desk to erase their data. The
  3  |  * receptionist records it — it is due in 90 days — and shows the patient what
  4  |  * the hospital holds. The privacy officer answers from the register: refused
  5  |  * for the medical record, with the rule named; a refusal without a reason is
  6  |  * not accepted.
  7  |  */
  8  | import { api } from "../helpers/api";
  9  | import { RegistrationDesk } from "./pages/registration-desk";
  10 | import { expect, test } from "./support/world";
  11 | 
  12 | test("the desk records an erasure request and the privacy officer answers it", async ({ hospital }) => {
  13 |   test.setTimeout(90_000);
  14 |   const t = Date.now().toString(36).toUpperCase().slice(-6);
  15 |   const dept = await hospital.department(`Rights OPD ${t}`);
  16 |   const desk = await hospital.newStaff("receptionist", `Desk ${t}`);
  17 |   const registration = new RegistrationDesk(desk.page);
  18 |   await registration.open();
  19 |   await registration.register({
  20 |     firstName: "Kavya",
  21 |     lastName: `Rights${t}`,
  22 |     phone: `95${String(Date.now()).slice(-8)}`,
  23 |     sex: "Female",
  24 |     ageYears: 37,
  25 |     department: dept.name,
  26 |   });
  27 |   const found = await api<{ patients: Array<{ id: string }> }>(hospital.admin, "GET", `/api/patients?search=Rights${t}`);
  28 |   await desk.page.goto(`/patients/${found.patients[0]?.id ?? ""}`);
  29 |   const card = desk.page.getByTestId("privacy-requests-card");
  30 |   await expect(card).toContainText("No privacy requests.");
  31 |   await card.getByRole("button", { name: "New request" }).click();
  32 |   const form = desk.page.getByRole("form", { name: "New privacy request" });
  33 |   await form.getByRole("combobox", { name: "The patient asks to" }).click();
  34 |   await desk.page.getByRole("option", { name: "Erase their data" }).click();
  35 |   await form.getByRole("textbox", { name: "In their words" }).fill("Please delete all my records");
  36 |   await form.getByRole("button", { name: "Record request" }).click();
  37 |   await expect(form).toBeHidden();
  38 |   await expect(card).toContainText("Erase their data");
  39 |   await expect(card).toContainText(/Due in (89|90) days/);
  40 | 
  41 |   await card.getByRole("button", { name: "What we hold" }).click();
  42 |   await expect(desk.page.getByTestId("data-summary")).toContainText("staff opened this record");
  43 | 
  44 |   const officer = await hospital.newStaff("audit_officer", `Privacy Officer ${t}`);
  45 |   await officer.page.goto("/audit");
> 46 |   await officer.page.getByRole("tab", { name: "Privacy requests" }).click();
     |                                                                     ^ Error: locator.click: Target page, context or browser has been closed
  47 |   const row = officer.page.getByRole("row").filter({ hasText: `Rights${t}` });
  48 |   await row.getByRole("button", { name: "Answer" }).click();
  49 |   const answer = officer.page.getByRole("form", { name: "Answer request" });
  50 |   await answer.getByText("Refused", { exact: true }).click();
  51 |   await answer.getByRole("button", { name: "Record answer" }).click();
  52 |   await expect(answer.getByText("Say what was done, or why it is refused")).toBeVisible();
  53 |   await answer
  54 |     .getByRole("textbox", { name: "Answer to the patient" })
  55 |     .fill("Medical records must be kept for 3 years (IMC Regulations 1.3.1); contact details removed.");
  56 |   await answer.getByRole("button", { name: "Record answer" }).click();
  57 |   await expect(answer).toBeHidden();
  58 | 
  59 |   await desk.page.reload();
  60 |   await expect(desk.page.getByTestId("privacy-requests-card")).toContainText("refused");
  61 | });
  62 | 
```