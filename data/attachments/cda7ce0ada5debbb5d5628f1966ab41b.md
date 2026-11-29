# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/opd-visit-journey.spec.ts >> a patient is registered, has vitals taken, is seen, prescribed and tested, and the visit closes
- Location: e2e/journeys/opd-visit-journey.spec.ts:38:1

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('tabpanel', { name: 'Vitals' })
Expected substring: "128"
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toContainText" getByRole('tabpanel', { name: 'Vitals' }) with timeout 10000ms
  - waiting for getByRole('tabpanel', { name: 'Vitals' })
    3 × locator resolved to <div role="tabpanel" data-orientation="horizontal" class="m_b0c91715 mantine-Tabs-panel" id="mantine-8plqh5yjo-panel-vitals-counter" aria-labelledby="mantine-8plqh5yjo-tab-vitals-counter">…</div>
      - unexpected value "0 waiting for vitalsNobody is waitingEvery patient in this queue has had vitals taken."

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
  - checkbox "Switch to light mode" [checked]
  - button "Language"
  - separator
  - text: S
  - paragraph: Shanan Rarimo
  - paragraph: doctor
- navigation:
  - link "Dashboard":
    - /url: /dashboard
  - link "Approvals":
    - /url: /approvals
    - img
  - link "My Earnings":
    - /url: /my-earnings
  - link "Health Pulse":
    - /url: /health-pulse
  - link "Health intelligence":
    - /url: /health-intel
  - separator
  - link "Patients":
    - /url: /patients
  - link "Immunisation clinic":
    - /url: /immunization-clinic
  - link "OPD Queue":
    - /url: /opd
  - link "Telemedicine":
    - /url: /telemedicine
  - link "Doctor Sign-offs":
    - /url: /doctor/signoffs
  - link "Emergency":
    - /url: /emergency
  - link "Order Sets":
    - /url: /order-sets
  - link "Chronic Care":
    - /url: /chronic-care
  - link "Home healthcare":
    - /url: /home-healthcare
    - img
  - link "Home visits":
    - /url: /home-visits
    - img
  - separator
  - link "Lab":
    - /url: /lab
  - link "Pharmacy":
    - /url: /pharmacy
  - separator
  - link "IPD":
    - /url: /ipd
  - link "Care View":
    - /url: /care-view
  - link "Case sheet review":
    - /url: /case-sheet-review
    - img
  - link "ICU":
    - /url: /icu
  - link "Nurse Activities":
    - /url: /nurse
  - link "Operation Theatre":
    - /url: /ot
  - link "Bedside Portal":
    - /url: /bedside-portal
  - separator
  - link "Insurance & TPA":
    - /url: /insurance
  - link "Indent & Store":
    - /url: /indent
  - link "Materials":
    - /url: /materials
  - separator
  - link "Front Office":
    - /url: /front-office
  - link "Learning (LMS)":
    - /url: /lms
  - link "Medical Records":
    - /url: /mrd
  - separator
  - link "Inter-hospital transfers":
    - /url: /inter-hospital-transfers
    - img
  - link "Inter-hospital stock":
    - /url: /inter-hospital-stock
    - img
  - separator
  - link "Consent Management":
    - /url: /consent
  - link "Regulatory Compliance":
    - /url: /regulatory
  - link "Reports Center":
    - /url: /reports
  - separator
  - link "Ophthalmology":
    - /url: /specialty/ophthalmology
  - link "Dental":
    - /url: /specialty/dental
  - link "Cath Lab":
    - /url: /specialty/cath-lab
  - link "Endoscopy":
    - /url: /specialty/endoscopy
  - link "Psychiatry":
    - /url: /specialty/psychiatry
  - link "Physical Medicine":
    - /url: /specialty/pmr
  - link "Palliative Care":
    - /url: /specialty/palliative
  - link "Maternity":
    - /url: /specialty/maternity
  - link "Other Specialties":
    - /url: /specialty/other
  - link "Cancer registry":
    - /url: /specialty/cancer-registry
  - link "Clinical trials":
    - /url: /clinical-trials
    - img
  - separator
  - link "Admin":
    - /url: /admin/flows
  - separator
  - button "Expand"
  - paragraph: v3.33.2
- main:
  - alert "Verify your email":
    - img
    - text: Verify your email
    - paragraph: Confirm colleague_fb087526@e2e.medbrains.localhost to secure your account — check your inbox for the link.
    - button "Resend"
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "OPD Queue":
          - /url: /opd
      - listitem:
        - link "Encounters":
          - /url: /opd/encounters
      - listitem: OPD Visit
  - paragraph: OPD Visit
  - text: in progress
  - button "Print visit documents":
    - img
  - button "Back to Queue":
    - img
    - text: Back to Queue
  - text: Ralu Yaraya MB-00051 · 54y · male
  - button "Patient":
    - img
    - text: Patient
  - button "OPD":
    - img
    - text: OPD
  - button "IPD":
    - img
    - text: IPD
  - text: Waiting on event
  - button "Pharmacy" [disabled]:
    - img
    - text: Pharmacy
  - button "Order Basket":
    - img
    - text: Order Basket
  - button "Lab":
    - img
    - text: Lab
  - button "Imaging":
    - img
    - text: Imaging
  - button "Actions":
    - img
    - text: Actions
    - img
  - text: 3/4 ready
  - paragraph: Workup
  - tablist:
    - tab "Vitals":
      - img
      - text: Vitals
    - tab "Consultation" [selected]:
      - img
      - text: Consultation
    - tab "History":
      - img
      - text: History
    - tab "ROS":
      - img
      - text: ROS
    - tab "Physical Exam":
      - img
      - text: Physical Exam
  - paragraph: Assessment & orders
  - tablist:
    - tab "Diagnoses":
      - img
      - text: Diagnoses
    - tab "Investigations":
      - img
      - text: Investigations
    - tab "Procedures":
      - img
      - text: Procedures
    - tab "Prescriptions":
      - img
      - text: Prescriptions
    - tab "Referrals":
      - img
      - text: Referrals
    - tab "Specialty":
      - img
      - text: Specialty
  - paragraph: Close the visit
  - tablist:
    - tab "Follow-up":
      - img
      - text: Follow-up
    - tab "Certificates":
      - img
      - text: Certificates
  - button "More (7)":
    - img
    - text: More (7)
  - tabpanel "Consultation":
    - paragraph: From the digital record
    - paragraph: Allergies
    - paragraph: None recorded
    - paragraph: Recent diagnoses
    - paragraph: None recorded
    - paragraph: Current medicines
    - paragraph: None in the last 90 days
    - paragraph: Abnormal results
    - paragraph: None in the last 90 days
    - paragraph: Dictate this consultation
    - button "Dictate"
    - button "Upload recording"
    - paragraph: Your voice is transcribed on this hospital's own server and drafted into the note. You accept, edit or reject every section before anything is saved.
    - paragraph: Case sheet
    - button "New note":
      - img
      - text: New note
      - img
    - paragraph: No notes on this visit yet.
    - img
    - paragraph: Earlier notes
    - tablist:
      - tab "S" [selected]:
        - img
        - text: S
      - tab "O":
        - img
        - text: O
      - tab "A":
        - img
        - text: A
      - tab "P":
        - img
        - text: P
    - tabpanel "S":
      - paragraph: No prior subjective note has been captured.
- button "Open MedBrains assistant (drag to reposition)"
```

# Test source

```ts
  2   |  * An OPD visit, end to end, each person on their own screen as their own role:
  3   |  *
  4   |  *   the front desk registers the patient and reads out the token → the nurse
  5   |  *   records vitals → the doctor calls the patient, writes the note, records a
  6   |  *   diagnosis, prescribes and orders a lab test → the doctor closes the visit.
  7   |  *
  8   |  * Everyone is new staff provisioned by the administrator for this test.
  9   |  * Starting data (the department) goes through the API; every step the journey
  10  |  * is about is a click.
  11  |  */
  12  | import type { Page } from "@playwright/test";
  13  | import { api } from "../helpers/api";
  14  | import { OpdWorklist } from "./pages/opd-worklist";
  15  | import { RegistrationDesk } from "./pages/registration-desk";
  16  | import { expectScreenAccessible } from "./support/a11y";
  17  | import { confirmItsYou, expect, freshPerson, test } from "./support/world";
  18  | 
  19  | /**
  20  |  * Every read this page sends that the server refuses. A screen must not ask
  21  |  * for what its user may not see (ENGINEERING.md, authorization rule 8): a
  22  |  * refused read is either a missing gate or a promise the screen cannot keep.
  23  |  * A step-up challenge also answers 403 (`step_up_required`): that is the
  24  |  * server asking the user to confirm it's them, not a refusal.
  25  |  */
  26  | function watchRefusals(page: Page): string[] {
  27  |   const refused: string[] = [];
  28  |   page.on("response", async (response) => {
  29  |     const url = new URL(response.url());
  30  |     if (response.status() !== 403 || !url.pathname.startsWith("/api/")) return;
  31  |     const body = await response.text().catch(() => "");
  32  |     if (body.includes("step_up_required")) return;
  33  |     refused.push(`${response.request().method()} ${url.pathname}`);
  34  |   });
  35  |   return refused;
  36  | }
  37  | 
  38  | test("a patient is registered, has vitals taken, is seen, prescribed and tested, and the visit closes", async ({
  39  |   hospital,
  40  | }) => {
  41  |   test.setTimeout(300_000);
  42  |   const dept = await hospital.department("Journey OPD");
  43  |   const doctor = await hospital.colleague(dept);
  44  |   const nurse = await hospital.newStaff("nurse", "Ward Nurse", undefined, [dept.id]);
  45  |   const doctorRefused = watchRefusals(doctor.page);
  46  |   const nurseRefused = watchRefusals(nurse.page);
  47  |   const person = freshPerson();
  48  | 
  49  |   // Front desk.
  50  |   const deskStaff = await hospital.newStaff("receptionist", "Front Desk");
  51  |   const deskRefused = watchRefusals(deskStaff.page);
  52  |   const desk = new RegistrationDesk(deskStaff.page);
  53  |   await desk.open();
  54  |   await desk.register({
  55  |     ...person,
  56  |     sex: "Male",
  57  |     department: dept.name,
  58  |     consultant: doctor.fullName,
  59  |   });
  60  |   const toast = deskStaff.page.getByText(/UHID: \S+ · token \S+/).first();
  61  |   await expect(toast).toBeVisible({ timeout: 15_000 });
  62  |   const [, uhid, token] = (await toast.innerText()).match(/UHID: (\S+) · token (\S+)/) ?? [];
  63  |   expect(uhid, "the desk reads out a UHID").toBeTruthy();
  64  | 
  65  |   // Nurse.
  66  |   const ward = new OpdWorklist(nurse.page);
  67  |   await ward.open(dept.name);
  68  |   const row = await ward.row(uhid ?? "");
  69  |   await expect(row, "the queue shows the token the desk read out").toContainText(token ?? "");
  70  |   await expectScreenAccessible(nurse.page, "opd-worklist");
  71  |   await row.getByRole("button", { name: "Record vitals" }).click();
  72  |   await expect(nurse.page.getByText("Record OPD vitals")).toBeVisible();
  73  |   await expect(
  74  |     nurse.page.getByText(new RegExp(`Token ${token}`)).first(),
  75  |     "the vitals screen names the same token",
  76  |   ).toBeVisible();
  77  |   await expectScreenAccessible(nurse.page, "opd-vitals");
  78  |   await nurse.page.getByRole("textbox", { name: "Systolic (high)" }).fill("128");
  79  |   await nurse.page.getByRole("textbox", { name: "Diastolic (low)" }).fill("84");
  80  |   await nurse.page.getByTestId("vital-temperature").fill("37.0");
  81  |   await nurse.page.getByTestId("vital-pulse").fill("78");
  82  |   await nurse.page.getByTestId("vital-spo2").fill("98");
  83  |   await nurse.page.getByTestId("vital-respiratory_rate").fill("16");
  84  |   await nurse.page.getByTestId("vital-weight").fill("70");
  85  |   await nurse.page.getByRole("button", { name: "Record vitals" }).last().click();
  86  |   // Back on the worklist, the row now carries the reading.
  87  |   await expect(nurse.page).toHaveURL(/\/opd$/, { timeout: 15_000 });
  88  |   // The queue says in words that the vitals are taken.
  89  |   await expect((await ward.row(uhid ?? "")).getByText("Vitals taken")).toBeVisible();
  90  | 
  91  |   // Doctor.
  92  |   const clinic = new OpdWorklist(doctor.page);
  93  |   await clinic.open(dept.name);
  94  |   await clinic.act(uhid ?? "", "call_patient");
  95  |   await clinic.act(uhid ?? "", "start_consultation");
  96  |   await (await clinic.row(uhid ?? "")).getByRole("button", { name: "Open OPD visit" }).click();
  97  |   await expect(doctor.page).toHaveURL(/\/opd\/encounters\//, { timeout: 15_000 });
  98  |   await expectScreenAccessible(doctor.page, "opd-visit");
  99  |   const visit = doctor.page;
  100 |   // The nurse's reading is in front of the doctor.
  101 |   await visit.getByRole("tab", { name: "Vitals" }).click();
> 102 |   await expect(visit.getByRole("tabpanel", { name: "Vitals" })).toContainText("128");
      |                                                                 ^ Error: expect(locator).toContainText(expected) failed
  103 |   await expectScreenAccessible(visit, "opd-visit-vitals");
  104 | 
  105 |   // The note.
  106 |   await visit.getByRole("tab", { name: "Consultation" }).click();
  107 |   await visit.getByRole("button", { name: "New note" }).click();
  108 |   await visit.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  109 |   await visit.getByRole("textbox", { name: "Plan", exact: true }).click();
  110 |   await visit.keyboard.type("Paracetamol for fever, CBC today, review in three days");
  111 |   await visit.getByRole("button", { name: "Sign", exact: true }).click();
  112 |   await confirmItsYou(visit, doctor.password);
  113 |   await expect(visit.getByText(/Signed \w+ \d/).first()).toBeVisible({ timeout: 15_000 });
  114 | 
  115 |   // The diagnosis.
  116 |   await visit.getByRole("tab", { name: "Diagnoses" }).click();
  117 |   await expectScreenAccessible(visit, "opd-visit-diagnoses");
  118 |   const diagnoses = visit.getByRole("tabpanel", { name: "Diagnoses" });
  119 |   // Local runs have no WHO ICD-11 service; the screen says so and asks for
  120 |   // the diagnosis in words rather than offering nothing.
  121 |   await diagnoses.getByRole("textbox", { name: "Diagnosis description" }).fill("Acute febrile illness");
  122 |   await diagnoses.getByRole("button", { name: "Add" }).click();
  123 |   await expect(diagnoses.getByText("Acute febrile illness").first()).toBeVisible();
  124 | 
  125 |   // The prescription.
  126 |   await visit.getByRole("tab", { name: "Prescriptions" }).click();
  127 |   // The matches are a listbox of options a screen reader announces.
  128 |   const search = visit.getByRole("textbox", { name: "Search formulary" });
  129 |   await search.fill("Paracetamol");
  130 |   const matches = visit.getByRole("listbox", { name: "Formulary matches" });
  131 |   await matches.getByRole("option", { name: /^Paracetamol 500mg/ }).click();
  132 |   await expectScreenAccessible(visit, "opd-visit-prescriptions");
  133 |   const rx = visit.getByRole("row").filter({ hasText: "Paracetamol 500mg" });
  134 |   await rx.getByText("TID", { exact: true }).click();
  135 |   await expect(rx.getByRole("radio", { name: "TID" })).toBeChecked();
  136 |   // No second prompt: the doctor confirmed it was them signing the note, and
  137 |   // that step-up holds for five minutes.
  138 |   await visit.getByRole("button", { name: "Sign & save" }).click();
  139 | 
  140 |   // The lab order.
  141 |   await visit.getByRole("tab", { name: "Investigations" }).click();
  142 |   await visit.getByRole("button", { name: "Order Investigation" }).click();
  143 |   const order = visit.getByRole("dialog", { name: "Order Investigation" });
  144 |   await order.getByRole("combobox", { name: "Lab Test" }).fill("Complete Blood");
  145 |   await visit.getByRole("option", { name: /Complete Blood Count/ }).first().click();
  146 |   await order.getByRole("button", { name: "Place Order" }).click();
  147 |   await expect(order).toBeHidden({ timeout: 15_000 });
  148 |   await expect(
  149 |     visit.getByRole("tabpanel", { name: "Investigations" }).getByText("Complete Blood Count").first(),
  150 |   ).toBeVisible();
  151 |   await expectScreenAccessible(visit, "opd-visit-investigations");
  152 | 
  153 |   // The desk opens the visit from the patient's record, as it does to answer
  154 |   // "has the doctor seen him?". It sees the visit; it asks for nothing it may not see.
  155 |   await deskStaff.page.goto("/patients");
  156 |   await deskStaff.page
  157 |     .getByRole("textbox", { name: "Search patients by UHID, name or phone" })
  158 |     .fill(uhid ?? "");
  159 |   await deskStaff.page
  160 |     .getByRole("row")
  161 |     .filter({ hasText: uhid ?? "" })
  162 |     .getByRole("button", { name: "Full profile" })
  163 |     .click();
  164 |   await deskStaff.page.getByRole("button", { name: "OPD", exact: true }).click();
  165 |   await expect(deskStaff.page).toHaveURL(/\/opd\/encounters\//);
  166 |   await expectScreenAccessible(deskStaff.page, "opd-visit-desk");
  167 |   expect(deskRefused, "the desk's screens ask only for what it may see").toEqual([]);
  168 | 
  169 |   // The doctor closes the visit from the queue.
  170 |   await clinic.open(dept.name);
  171 |   await clinic.act(uhid ?? "", "complete_visit");
  172 |   await expect(doctor.page.getByTestId(`row-patient-${uhid}`)).toContainText("Completed", {
  173 |     timeout: 15_000,
  174 |   });
  175 | 
  176 |   expect(nurseRefused, "the nurse's screens ask only for what she may see").toEqual([]);
  177 |   expect(doctorRefused, "the doctor's screens ask only for what he may see").toEqual([]);
  178 | });
  179 | 
  180 | test("the desk starts today's visit for a returning patient it never registered", async ({
  181 |   hospital,
  182 | }) => {
  183 |   test.setTimeout(180_000);
  184 |   const dept = await hospital.department("Return OPD");
  185 |   const person = freshPerson();
  186 |   // Registered on an earlier day by someone else: starting data.
  187 |   const patient = await api<{ id: string; uhid: string }>(hospital.admin, "POST", "/api/patients", {
  188 |     first_name: person.firstName,
  189 |     last_name: person.lastName,
  190 |     gender: "female",
  191 |     date_of_birth: "1985-04-02",
  192 |     phone: person.phone,
  193 |   });
  194 | 
  195 |   const desk = await hospital.newStaff("receptionist", "Evening Desk");
  196 |   const deskRefused = watchRefusals(desk.page);
  197 |   await desk.page.goto("/opd");
  198 |   await desk.page.getByRole("button", { name: "New visit" }).click();
  199 |   await expect(desk.page).toHaveURL(/\/opd\/new/);
  200 |   await expect(desk.page.getByText("New OPD visit")).toBeVisible();
  201 |   const patientSearch = desk.page.getByRole("textbox", { name: "Patient" });
  202 |   await patientSearch.fill(patient.uhid);
```