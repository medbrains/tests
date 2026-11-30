# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/opd-one-consultation.spec.ts >> signing the consultation note keeps the history taken in the same visit
- Location: e2e/journeys/opd-one-consultation.spec.ts:14:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.reload: net::ERR_ABORTED; maybe frame was detached?
Call log:
  - waiting for navigation until "load"

```

# Test source

```ts
  1  | /**
  2  |  * The consultation note and the history taken in the same visit belong
  3  |  * together: signing the note keeps the history, and a draft typed and left
  4  |  * is still the author's draft when they come back.
  5  |  */
  6  | import { api, loginAsRoleApi } from "../helpers/api";
  7  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  8  | import { getOpdDept } from "../helpers/seed-resolvers";
  9  | import { getE2EIdentity } from "../helpers/e2e-identities";
  10 | import { confirmItsYou, expect, test } from "./support/world";
  11 | 
  12 | const HPI = "Dry cough for three weeks, worse at night";
  13 | 
  14 | test("signing the consultation note keeps the history taken in the same visit", async ({
  15 |   hospital,
  16 |   request,
  17 | }) => {
  18 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  19 |   const patient = await createPatientApi(hospital.admin);
  20 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  21 |     departmentId: (await getOpdDept(doctorCtx)).id,
  22 |   });
  23 |   // The History tab already took the history of present illness: it writes
  24 |   // into the doctor's own Consultation draft, as the tab does.
  25 |   await api(doctorCtx, "POST", `/api/encounters/${encounterId}/clinical-notes`, {
  26 |     note_type_code: "consultation",
  27 |     sections: [{ code: "history", data: { hpi: HPI } }],
  28 |   });
  29 | 
  30 |   const page = await hospital.as("doctor");
  31 |   await page.goto(`/opd/encounters/${encounterId}`);
  32 |   await page.getByRole("tab", { name: "Consultation" }).click();
  33 |   await page.getByRole("textbox", { name: "Plan", exact: true }).click();
  34 |   await page.keyboard.type("Chest X-ray, review in one week");
  35 |   await page.getByRole("button", { name: "Sign", exact: true }).click();
  36 |   await confirmItsYou(page, getE2EIdentity("doctor").password);
  37 |   await expect(page.getByText(/Signed \w+ \d/).first()).toBeVisible({ timeout: 15_000 });
  38 | 
> 39 |   await page.reload();
     |              ^ Error: page.reload: net::ERR_ABORTED; maybe frame was detached?
  40 |   await page.getByRole("tab", { name: "History", exact: true }).click();
  41 |   await expect(
  42 |     page.getByPlaceholder("Describe the history of the present illness in detail..."),
  43 |   ).toHaveValue(HPI, { timeout: 10_000 });
  44 |   const read = await api<{ plan: string }>(
  45 |     doctorCtx,
  46 |     "GET",
  47 |     `/api/opd/encounters/${encounterId}/consultation`,
  48 |   );
  49 |   expect(read.plan, "screens that read the visit's consultation see the signed plan").toContain(
  50 |     "Chest X-ray, review in one week",
  51 |   );
  52 | });
  53 | 
  54 | test("a draft typed and left is still the author's draft", async ({ hospital, request }) => {
  55 |   const doctorCtx = await loginAsRoleApi(request, "doctor");
  56 |   const patient = await createPatientApi(hospital.admin);
  57 |   const encounterId = await createEncounter(doctorCtx, patient.id, {
  58 |     departmentId: (await getOpdDept(doctorCtx)).id,
  59 |   });
  60 | 
  61 |   const page = await hospital.as("doctor");
  62 |   await page.goto(`/opd/encounters/${encounterId}`);
  63 |   await page.getByRole("tab", { name: "Consultation" }).click();
  64 |   await page.getByRole("button", { name: "New note" }).click();
  65 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  66 |   const subjective = page.getByRole("textbox", { name: "Subjective", exact: true });
  67 |   await subjective.click();
  68 |   await page.keyboard.type("Fever for two days");
  69 |   // Straight to another tab and back, before the pause that would save it.
  70 |   await page.getByRole("tab", { name: "Diagnoses" }).click();
  71 |   await page.getByRole("tab", { name: "Consultation" }).click();
  72 |   await expect(subjective).toContainText("Fever for two days");
  73 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  74 | 
  75 |   await page.reload();
  76 |   await page.getByRole("tab", { name: "Consultation" }).click();
  77 |   await expect(page.getByRole("textbox", { name: "Subjective", exact: true })).toContainText(
  78 |     "Fever for two days",
  79 |     { timeout: 10_000 },
  80 |   );
  81 |   await expect(page.getByText("Draft — not signed")).toBeVisible();
  82 | });
  83 | 
```