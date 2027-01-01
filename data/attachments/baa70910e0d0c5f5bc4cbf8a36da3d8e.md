# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/opd-one-click-open.spec.ts >> a doctor opens a waiting patient from My patients in one click and finishes the visit
- Location: e2e/journeys/opd-one-click-open.spec.ts:8:1

# Error details

```
Error: expect(locator).toBeChecked() failed

Locator:  getByRole('switch', { name: 'My Patients' })
Expected: checked
Received: unchecked
Timeout:  10000ms

Call log:
  - Expect "toBeChecked" getByRole('switch', { name: 'My Patients' }) with timeout 10000ms
  - waiting for getByRole('switch', { name: 'My Patients' })
    23 × locator resolved to <input role="switch" type="checkbox" data-checked="false" id="mantine-44c2pgz67" class="m_926b4011 mantine-Switch-input"/>
       - unexpected value "unchecked"

```

```yaml
- switch "My Patients"
```

# Test source

```ts
  1   | /** The doctor opens a waiting patient in one click: the token is called and started for them. */
  2   | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  3   | import { OpdWorklist } from "./pages/opd-worklist";
  4   | import { RegistrationDesk } from "./pages/registration-desk";
  5   | import { dbExec, sqlId } from "./support/db";
  6   | import { expect, freshPerson, test } from "./support/world";
  7   | 
  8   | test("a doctor opens a waiting patient from My patients in one click and finishes the visit", async ({
  9   |   hospital,
  10  | }) => {
  11  |   test.setTimeout(180_000);
  12  |   const dept = await hospital.department("One-click OPD");
  13  |   const doctor = await hospital.colleague(dept);
  14  | 
  15  |   const deskStaff = await hospital.newStaff("receptionist", "Front Desk");
  16  |   const desk = new RegistrationDesk(deskStaff.page);
  17  |   await desk.open();
  18  |   await desk.register({
  19  |     ...freshPerson(),
  20  |     sex: "Male",
  21  |     department: dept.name,
  22  |     consultant: doctor.fullName,
  23  |   });
  24  |   const toast = deskStaff.page.getByText(/UHID: \S+ · token \S+/).first();
  25  |   await expect(toast).toBeVisible({ timeout: 15_000 });
  26  |   const uhid = (await toast.innerText()).match(/UHID: (\S+)/)?.[1] ?? "";
  27  | 
  28  |   // The doctor's queue starts on their own patients, and the patient is still waiting.
  29  |   const page = doctor.page;
  30  |   const clinic = new OpdWorklist(page);
  31  |   await clinic.open(dept.name);
> 32  |   await expect(page.getByRole("switch", { name: "My Patients" })).toBeChecked();
      |                                                                   ^ Error: expect(locator).toBeChecked() failed
  33  |   const row = await clinic.row(uhid);
  34  |   await expect(row).toContainText("Waiting");
  35  |   await page.screenshot({ path: test.info().outputPath("doctor-queue.png") });
  36  | 
  37  |   // One click: no Call, no Start.
  38  |   await row.getByRole("button", { name: "Open OPD visit" }).click();
  39  |   await expect(page).toHaveURL(/\/opd\/encounters\//, { timeout: 15_000 });
  40  |   await expect(page.getByRole("button", { name: "Finish visit" })).toBeVisible();
  41  |   await expect(page.getByText(uhid).first()).toBeVisible({ timeout: 15_000 });
  42  |   await page.screenshot({ path: test.info().outputPath("opened-visit.png") });
  43  | 
  44  |   // The queue says the patient is with the doctor.
  45  |   await page.goBack();
  46  |   await expect(await clinic.row(uhid)).toContainText("In consultation");
  47  |   await page.goForward();
  48  | 
  49  |   await page.getByRole("button", { name: "Finish visit" }).click();
  50  |   const check = page.getByRole("dialog", { name: "Finish this visit?" });
  51  |   await check.getByRole("button", { name: "Finish anyway" }).click();
  52  |   await expect(page).toHaveURL(/\/opd$/, { timeout: 15_000 });
  53  |   await clinic.open(dept.name);
  54  |   await expect(await clinic.row(uhid)).toContainText("Completed");
  55  | });
  56  | 
  57  | test("a patient registered without a consultant is in the doctor's My patients, marked Unassigned", async ({
  58  |   hospital,
  59  | }) => {
  60  |   test.setTimeout(180_000);
  61  |   // As at the first hospital: one desk account registers everyone, and with no doctor in
  62  |   // the department yet, registration assigns nobody.
  63  |   const dept = await hospital.department("Desk-only OPD");
  64  |   const deskStaff = await hospital.newStaff("receptionist", "Front Desk");
  65  |   const desk = new RegistrationDesk(deskStaff.page);
  66  |   await desk.open();
  67  |   await desk.register({ ...freshPerson(), sex: "Female", department: dept.name });
  68  |   const toast = deskStaff.page.getByText(/UHID: \S+ · token \S+/).first();
  69  |   await expect(toast).toBeVisible({ timeout: 15_000 });
  70  |   const uhid = (await toast.innerText()).match(/UHID: (\S+)/)?.[1] ?? "";
  71  | 
  72  |   // The department's doctor, there to see the visit (My patients lists only visits in their care).
  73  |   const doctor = await hospital.colleague(dept);
  74  |   const page = doctor.page;
  75  |   const clinic = new OpdWorklist(page);
  76  |   await clinic.open(dept.name);
  77  |   await expect(page.getByRole("switch", { name: "My Patients" })).toBeChecked();
  78  |   const row = await clinic.row(uhid);
  79  |   await expect(row.getByText("Unassigned", { exact: true })).toBeVisible();
  80  |   await expect(row).toContainText("Waiting");
  81  |   await page.screenshot({ path: test.info().outputPath("my-patients-unassigned.png") });
  82  | 
  83  |   await row.getByRole("button", { name: "Open OPD visit" }).click();
  84  |   await expect(page).toHaveURL(/\/opd\/encounters\//, { timeout: 15_000 });
  85  |   await expect(page.getByRole("button", { name: "Finish visit" })).toBeVisible();
  86  | });
  87  | 
  88  | test("a patient left waiting yesterday opens in one click without the token being called", async ({
  89  |   hospital,
  90  | }) => {
  91  |   test.setTimeout(180_000);
  92  |   const dept = await hospital.department("Earlier one-click OPD");
  93  |   const doctor = await hospital.colleague(dept);
  94  |   const patient = await createPatientApi(hospital.admin);
  95  |   const encounterId = await createEncounter(hospital.admin, patient.id, {
  96  |     departmentId: dept.id,
  97  |     doctorId: doctor.id,
  98  |   });
  99  |   dbExec(
  100 |     `UPDATE encounters SET encounter_date = encounter_date - 1 WHERE id = ${sqlId(encounterId)};
  101 |      UPDATE opd_queues SET queue_date = queue_date - 1 WHERE encounter_id = ${sqlId(encounterId)}`,
  102 |   );
  103 | 
  104 |   // Calling would announce the number on the waiting-room board; nobody holding it is there now.
  105 |   const page = doctor.page;
  106 |   const calls: string[] = [];
  107 |   page.on("request", (r) => {
  108 |     if (r.method() === "PUT" && /\/opd\/queue\/[^/]+\/call$/.test(r.url())) calls.push(r.url());
  109 |   });
  110 |   const clinic = new OpdWorklist(page);
  111 |   await clinic.open(dept.name);
  112 |   const row = page.getByTestId("earlier-open-visits").getByTestId(`row-earlier-${patient.uhid}`);
  113 |   await expect(row).toContainText("Waiting");
  114 |   await page.screenshot({ path: test.info().outputPath("earlier-waiting.png") });
  115 |   await row.getByRole("button", { name: "Open OPD visit" }).click();
  116 |   await expect(page).toHaveURL(/\/opd\/encounters\//, { timeout: 15_000 });
  117 |   await expect(page.getByRole("button", { name: "Finish visit" })).toBeVisible();
  118 | 
  119 |   expect(calls).toEqual([]);
  120 |   // Started straight from waiting: the row was never called.
  121 |   expect(
  122 |     dbExec(
  123 |       `SELECT status || ':' || (called_at IS NULL) FROM opd_queues
  124 |         WHERE encounter_id = ${sqlId(encounterId)}`,
  125 |     ),
  126 |   ).toBe("in_consultation:true");
  127 | });
  128 | 
```