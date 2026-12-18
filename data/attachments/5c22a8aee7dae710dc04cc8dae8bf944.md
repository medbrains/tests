# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/privacy-requests.spec.ts >> the desk records an erasure request and the privacy officer answers it
- Location: e2e/journeys/privacy-requests.spec.ts:12:1

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByTestId('privacy-requests-card')
Expected substring: "No privacy requests."
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toContainText" getByTestId('privacy-requests-card') with timeout 10000ms
  - waiting for getByTestId('privacy-requests-card')

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: D
  - paragraph: Desk SPLNT8
  - paragraph: receptionist
- navigation:
  - heading "Patient Registration" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Patients Add to favourites":
    - /url: /patients
    - text: Patients
    - button "Add to favourites":
      - img
  - link "Token Board Add to favourites":
    - /url: /token-board
    - text: Token Board
    - button "Add to favourites":
      - img
  - link "Token Console Add to favourites":
    - /url: /token-console
    - text: Token Console
    - button "Add to favourites":
      - img
  - link "Front Office Add to favourites":
    - /url: /front-office
    - text: Front Office
    - button "Add to favourites":
      - img
  - link "Queues Add to favourites":
    - /url: /admin/queues
    - img
    - text: Queues
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · dbcae6b · Dec 18, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: Patients
  - heading "Patients" [level=1]
  - paragraph: Registration & records
  - paragraph: Patient directory
  - text: 1 record
  - combobox "Search by": All
  - img
  - img
  - textbox "Search patients by name, phone, UHID or Aadhaar":
    - /placeholder: Search by name, phone, UHID or Aadhaar
  - button "Register Patient":
    - img
    - text: Register Patient
  - table:
    - rowgroup:
      - row "Sort by UHID Sort by Name Age / sex Sort by Phone Sort by Blood Group Sort by Category Sort by Status Payment Next Actions":
        - columnheader "Sort by UHID":
          - button "Sort by UHID": UHID
        - columnheader "Sort by Name":
          - button "Sort by Name": Name
        - columnheader "Age / sex"
        - columnheader "Sort by Phone":
          - button "Sort by Phone": Phone
        - columnheader "Sort by Blood Group":
          - button "Sort by Blood Group": Blood Group
        - columnheader "Sort by Category":
          - button "Sort by Category": Category
        - columnheader "Sort by Status":
          - button "Sort by Status": Status
        - columnheader "Payment"
        - columnheader "Next Actions"
        - columnheader
    - rowgroup:
      - row "UHID-00009 Kavya RightsSPLNT8 37y · F Jan 01, 1989 +91 9581503318 - General Registered - Actions Print ID card for UHID-00009 Full profile":
        - cell "UHID-00009":
          - paragraph: UHID-00009
        - cell "Kavya RightsSPLNT8":
          - paragraph: Kavya RightsSPLNT8
        - cell "37y · F Jan 01, 1989":
          - paragraph: 37y · F
          - paragraph: Jan 01, 1989
        - cell "+91 9581503318"
        - cell "-":
          - paragraph: "-"
        - cell "General":
          - img
          - text: General
        - cell "Registered":
          - img
          - text: Registered
        - cell "-":
          - paragraph: "-"
        - cell "Actions":
          - button "Actions":
            - text: Actions
            - img
        - cell "Print ID card for UHID-00009 Full profile":
          - button "Print ID card for UHID-00009":
            - img
          - button "Full profile":
            - img
  - separator
  - paragraph: Showing 1–1 of 1 items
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
> 30 |   await expect(card).toContainText("No privacy requests.");
     |                      ^ Error: expect(locator).toContainText(expected) failed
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
  46 |   await officer.page.getByRole("tab", { name: "Privacy requests" }).click();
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