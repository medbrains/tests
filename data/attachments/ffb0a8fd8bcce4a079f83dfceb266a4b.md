# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/note-countersign.spec.ts >> a resident's signed note is countersigned by their consultant
- Location: e2e/journeys/note-countersign.spec.ts:10:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: page.goto: Target page, context or browser has been closed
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
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin my735pa0
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good morning, E2E Super Admin my735pa0
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Mon, Dec 28, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - paragraph [ref=e95]: Nothing waiting for you.
      - region "Favourites" [ref=e96]:
        - generic [ref=e98]:
          - heading "Favourites" [level=2] [ref=e99]
          - paragraph [ref=e100]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e101]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e102]:
        - generic [ref=e103]:
          - heading "Your apps" [level=2] [ref=e105]
          - generic [ref=e106]:
            - button "All" [ref=e107] [cursor=pointer]
            - button "Clinical" [ref=e110] [cursor=pointer]
            - button "Diagnostics" [ref=e113] [cursor=pointer]
            - button "Operations" [ref=e116] [cursor=pointer]
        - generic [ref=e119]:
          - link [ref=e121] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e128]: Patient Registration
          - link [ref=e130] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e136]: Billing & Finance
          - link [ref=e138] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e144]: OPD / Outpatient
          - link [ref=e146] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e152]: IPD / Inpatient
          - link [ref=e154] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e158]: Laboratory (LIS)
          - link [ref=e160] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e165]: Pharmacy
          - link [ref=e167] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e174]: Operation Theatre
          - link [ref=e176] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e182]: Emergency / Casualty
          - link [ref=e184] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e190]: Nursing Station
          - link [ref=e192] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e197]: Human Resources
          - link [ref=e199] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e205]: Inventory & Stores
          - link [ref=e207] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e215]: Reports & Analytics
          - link [ref=e217] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e225]: Maternity
          - link [ref=e227] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e232]: Ophthalmology
          - link [ref=e234] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e239]: Dental
          - link [ref=e241] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e246]: Cath Lab
          - link [ref=e248] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e255]: Endoscopy
          - link [ref=e257] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e266]: Psychiatry
          - link [ref=e268] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e275]: Palliative Care
          - link [ref=e277] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e284]: Physical Medicine & Rehabilitation
          - link [ref=e286] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e292]: Other Specialties
          - link [ref=e294] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e299]: Admin
        - paragraph [ref=e300]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
```

# Test source

```ts
  1  | /**
  2  |  * A resident's signed note waits on their consultant: the administrator
  3  |  * names the consultant, the resident signs, and the consultant countersigns
  4  |  * from the sign-off queue (RFC-MODULE-clinical-notes, phase 3b).
  5  |  */
  6  | import { createEncounter, createPatientApi } from "../helpers/journey-steps";
  7  | import { writeNoteSection } from "./support/soap";
  8  | import { confirmItsYou, expect, test } from "./support/world";
  9  | 
  10 | test("a resident's signed note is countersigned by their consultant", async ({ hospital }) => {
  11 |   const dept = await hospital.department("Countersign");
  12 |   const resident = await hospital.colleague(dept);
  13 |   const consultant = await hospital.colleague(dept);
  14 | 
  15 |   const admin = await hospital.asAdmin();
  16 |   await admin.goto("/admin/users");
  17 |   await admin.getByPlaceholder("Search name, username, email or role").fill(resident.fullName);
  18 |   await admin.getByRole("button", { name: "Edit" }).first().click();
  19 |   const picker = admin.getByLabel("Notes countersigned by");
  20 |   await picker.fill(consultant.fullName);
  21 |   await admin.getByRole("option", { name: new RegExp(consultant.fullName) }).click();
  22 |   await expect(admin.getByText("Countersigning consultant set")).toBeVisible();
  23 | 
  24 |   const patient = await createPatientApi(hospital.admin);
  25 |   const encounterId = await createEncounter(hospital.admin, patient.id, { departmentId: dept.id });
  26 |   const page = resident.page;
> 27 |   await page.goto(`/opd/encounters/${encounterId}`);
     |              ^ Error: page.goto: Target page, context or browser has been closed
  28 |   await page.getByRole("tab", { name: "Consultation" }).click();
  29 |   await page.getByRole("button", { name: "New note" }).click();
  30 |   await page.getByRole("menuitem", { name: "Consultation", exact: true }).click();
  31 |   await writeNoteSection(page, "Subjective", "Fever for three days");
  32 |   await expect(page.getByText(/^Draft saved/)).toBeVisible({ timeout: 10_000 });
  33 |   const note = page.getByLabel(/^Consultation by /);
  34 |   await note.getByRole("button", { name: "Sign note", exact: true }).click();
  35 |   await confirmItsYou(page, resident.password);
  36 |   await expect(note).toContainText(`Awaiting countersign by ${consultant.fullName}`, {
  37 |     timeout: 15_000,
  38 |   });
  39 |   await expect(note.getByRole("button", { name: "Countersign" })).toHaveCount(0);
  40 | 
  41 |   const review = consultant.page;
  42 |   await review.goto("/doctor/signoffs");
  43 |   const entry = review
  44 |     .getByLabel("Notes to countersign")
  45 |     .getByRole("link", { name: new RegExp(patient.uhid) });
  46 |   await expect(entry).toBeVisible({ timeout: 10_000 });
  47 |   await entry.click();
  48 |   const reviewed = review.getByLabel(/^Consultation by /);
  49 |   await reviewed.getByRole("button", { name: "Countersign" }).click();
  50 |   // A countersignature asks for the password again, as signing does.
  51 |   await confirmItsYou(review, consultant.password);
  52 |   await expect(reviewed).toContainText(`Countersigned by ${consultant.fullName}`, {
  53 |     timeout: 15_000,
  54 |   });
  55 | 
  56 |   await review.goto("/doctor/signoffs");
  57 |   await expect(
  58 |     review.getByLabel("Notes to countersign").getByRole("link", { name: new RegExp(patient.uhid) }),
  59 |   ).toHaveCount(0, { timeout: 10_000 });
  60 | });
  61 | 
```