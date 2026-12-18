# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: crud/ipd-bed-board.spec.ts >> bed hold >> a bed can be held for an incoming patient, and says so
- Location: e2e/crud/ipd-bed-board.spec.ts:57:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('.mantine-Card-root').filter({ hasText: 'Bed MXSPEDYB2VQQ-1' }).getByRole('button', { name: 'Hold bed' })
Expected: visible
Timeout: 15000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('.mantine-Card-root').filter({ hasText: 'Bed MXSPEDYB2VQQ-1' }).getByRole('button', { name: 'Hold bed' }) with timeout 15000ms
  - waiting for locator('.mantine-Card-root').filter({ hasText: 'Bed MXSPEDYB2VQQ-1' }).getByRole('button', { name: 'Hold bed' })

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
  - text: E
  - paragraph: E2E Super Admin mxspd1vy
  - paragraph: super admin
- navigation:
  - heading "IPD / Inpatient" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "IPD Add to favourites":
    - /url: /ipd
    - text: IPD
    - button "Add to favourites":
      - img
  - link "Case sheet review Add to favourites":
    - /url: /case-sheet-review
    - img
    - text: Case sheet review
    - button "Add to favourites":
      - img
  - link "ICU Add to favourites":
    - /url: /icu
    - text: ICU
    - button "Add to favourites":
      - img
  - link "Bedside Portal Add to favourites":
    - /url: /bedside-portal
    - text: Bedside Portal
    - button "Add to favourites":
      - img
  - link "Inter-hospital transfers Add to favourites":
    - /url: /inter-hospital-transfers
    - img
    - text: Inter-hospital transfers
    - button "Add to favourites":
      - img
  - link "Inter-hospital stock Add to favourites":
    - /url: /inter-hospital-stock
    - img
    - text: Inter-hospital stock
    - button "Add to favourites":
      - img
  - link "Utilization Review Add to favourites":
    - /url: /utilization-review
    - text: Utilization Review
    - button "Add to favourites":
      - img
  - link "Case Management Add to favourites":
    - /url: /case-management
    - text: Case Management
    - button "Add to favourites":
      - img
  - link "Long-term care Add to favourites":
    - /url: /long-term-care
    - img
    - text: Long-term care
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · dbcae6b · Dec 18, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: IPD
  - heading "IPD" [level=1]
  - paragraph: Inpatient department
  - paragraph: Occupied beds
  - paragraph: 0 / 30 · 0%
  - paragraph: Vacant · Ready
  - paragraph: "30"
  - paragraph: Cleaning / Turnaround
  - paragraph: "0"
  - paragraph: Blocked / Maintenance
  - paragraph: "0"
  - button "Admit Patient":
    - img
    - text: Admit Patient
  - tablist:
    - tab "Ward Census & Beds" [selected]:
      - img
      - text: Ward Census & Beds
    - tab "Admissions":
      - img
      - text: Admissions
    - tab "Wards":
      - img
      - text: Wards
    - tab "Reports":
      - img
      - text: Reports
    - tab "Expected Discharges":
      - img
      - text: Expected Discharges
  - tabpanel "Ward Census & Beds":
    - text: 30 Total beds 30 Assignment ready 0 Turnover needed 0 Active care 0 Reserved hold 0 Maintenance 0 Blocked
    - group "Filter by ward":
      - button "All Wards"
      - button "Run ward MXSPDW56Q53C"
      - button "Run ward MXSPEDYB2VQQ"
    - combobox "Filter by status"
    - img
    - button "Bed Turnaround"
    - paragraph: Bed MXSPDW56Q53C-1
    - text: Vacant clean Assignment ready
    - paragraph: Run ward MXSPDW56Q53C · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Bed MXSPEDYB2VQQ-1
    - text: Vacant clean Assignment ready
    - paragraph: Run ward MXSPEDYB2VQQ · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ER Obs Bed 1
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ER Obs Bed 2
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ER Obs Bed 3
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ER Obs Bed 4
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 1
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 2
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 3
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 4
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 5
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Female Ward Bed 6
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 1
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 2
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 3
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 4
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 5
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 6
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 7
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: ICU Bed 8
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 1
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 2
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 3
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 4
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 5
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Male Ward Bed 6
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Private Room 1 Bed
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Private Room 2 Bed
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Private Room 3 Bed
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
    - paragraph: Private Room 4 Bed
    - text: Vacant clean Assignment ready
    - paragraph: Unassigned ward · No class set
    - paragraph: Sanitized & ready for admission
    - button "Assign Patient":
      - img
      - text: Assign Patient
    - button "Hold bed":
      - img
      - text: Hold bed
    - combobox "Change status"
    - img
```

# Test source

```ts
  1  | import { expect, test } from "@playwright/test";
  2  | import { navigateTo } from "../helpers";
  3  | import { getAuthContextFromCookies } from "../helpers/api";
  4  | import { freshWardBeds } from "../helpers/journey-steps";
  5  | 
  6  | /**
  7  |  * The bed board could not see the hospital's beds.
  8  |  *
  9  |  * `bed_states` is derived — one row per `locations` row at level 'bed'. Two
  10 |  * of the three code paths that create bed locations remembered to derive it;
  11 |  * the CSV bulk import did not. This database had 28 bed locations, 0
  12 |  * bed_states, 8 admitted patients, and a board that answered `[]`.
  13 |  *
  14 |  * An empty board reads as "this hospital has no beds", not as "the beds were
  15 |  * never registered", so nobody looking at it would know to go and fix it.
  16 |  *
  17 |  * The emptiness was also hiding a second defect: the list query selected the
  18 |  * `bed_status` enum into a Rust `String`, which runtime sqlx cannot check at
  19 |  * compile time. With no rows it never decoded one, so it never failed. The
  20 |  * first bed to exist turned the blank board into a 500.
  21 |  */
  22 | test.describe("IPD bed board", () => {
  23 |   test("the board shows the beds the hospital owns", async ({ page }) => {
  24 |     await navigateTo(page, "/ipd");
  25 |     await page.getByRole("tab", { name: "Ward Census & Beds" }).click();
  26 | 
  27 |     // Fails on the old behaviour twice over: blank when bed_states was empty,
  28 |     // and a 500 once it was not.
  29 |     await expect(page.getByText("No beds found.")).toHaveCount(0, { timeout: 15000 });
  30 |     await expect(page.getByText(/bed/i).first()).toBeVisible({ timeout: 15000 });
  31 |   });
  32 | 
  33 |   test("a bed carries a status, not an empty cell", async ({ page }) => {
  34 |     // The status is what makes a bed actionable — vacant, occupied, blocked.
  35 |     // Decoding it was the defect the empty table concealed.
  36 |     await navigateTo(page, "/ipd");
  37 |     await page.getByRole("tab", { name: "Ward Census & Beds" }).click();
  38 |     await expect(page.getByText(/vacant|occupied|blocked|maintenance/i).first()).toBeVisible({
  39 |       timeout: 15000,
  40 |     });
  41 |   });
  42 | });
  43 | 
  44 | /**
  45 |  * Holding a bed.
  46 |  *
  47 |  * `bed_reservations` had four routed handlers, four client methods, types,
  48 |  * a permission that was already defined and granted, and a per-record
  49 |  * patient-access check — and no screen anywhere. Three admission gates read
  50 |  * the table: assign_bed refuses a bed held for a different patient,
  51 |  * list_available_beds hides held beds, and the ER path does the same. All
  52 |  * three queried a table that could never contain a row, so a ward clerk
  53 |  * could not hold a bed for a patient coming out of theatre, and the gate
  54 |  * that would have protected that hold never fired.
  55 |  */
  56 | test.describe("bed hold", () => {
  57 |   test("a bed can be held for an incoming patient, and says so", async ({ page, request }) => {
  58 |     // A clean bed of this run's own: the shared pool may be full, and another
  59 |     // test may be changing whichever bed happens to be first on the board.
  60 |     const [bed] = await freshWardBeds(await getAuthContextFromCookies(request), 1);
  61 |     await navigateTo(page, "/ipd");
  62 |     await page.getByRole("tab", { name: "Ward Census & Beds" }).click();
  63 | 
  64 |     const holdButton = page
  65 |       .locator(".mantine-Card-root", { hasText: `Bed ${bed?.bed_number}` })
  66 |       .getByRole("button", { name: "Hold bed" });
> 67 |     await expect(holdButton).toBeVisible({ timeout: 15000 });
     |                              ^ Error: expect(locator).toBeVisible() failed
  68 |     await holdButton.click();
  69 | 
  70 |     // PatientSearchSelect is a search input, so a textbox — the opposite of a
  71 |     // Mantine Select, which is a combobox. Scope everything to the dialog:
  72 |     // every bed card also has a "Hold bed" button.
  73 |     const dialog = page.getByRole("dialog");
  74 |     await expect(dialog).toBeVisible({ timeout: 10000 });
  75 |     await dialog.getByRole("textbox", { name: /hold for patient/i }).fill("Henedina");
  76 |     await page.getByText(/Henedina/i).last().click();
  77 | 
  78 |     await dialog.getByRole("button", { name: "Hold bed", exact: true }).click();
  79 | 
  80 |     // The badge is the point: without it a held bed looks free, and only the
  81 |     // clerk who held it knows otherwise.
  82 |     await expect(page.getByText("Held").first()).toBeVisible({ timeout: 15000 });
  83 |   });
  84 | });
  85 | 
```