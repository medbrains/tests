# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/customer-display.spec.ts >> the counter's display mirrors the drawer: lines, QR, then Paid with the announcement
- Location: e2e/journeys/customer-display.spec.ts:54:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Screens waiting to be paired')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Screens waiting to be paired') with timeout 10000ms
  - waiting for getByText('Screens waiting to be paired')

```

```yaml
- complementary "About MedBrains":
  - paragraph: MedBrains
  - paragraph: For Indian hospitals · NABH · ABDM
  - heading "The whole hospital. One system." [level=2]
  - paragraph: From the front desk to the discharge summary — OPD, wards, lab, pharmacy and billing, with every rule built in.
  - list:
    - listitem:
      - paragraph: One patient, one record
      - paragraph: A UHID at the front desk and the same chart in OPD, wards, lab, pharmacy and billing.
    - listitem:
      - paragraph: The rules are in the screens
      - paragraph: NABH workflows, Schedule H and NDPS at the counter, and every access on record.
    - listitem:
      - paragraph: Web and native apps
      - paragraph: Staff and patient apps for iPhone and Android, token boards for the waiting room.
    - listitem:
      - paragraph: Your hospital's data, sealed
      - paragraph: Each hospital is isolated in the database itself, and its data is kept in India.
  - region "Health tips":
    - paragraph: Health tip
    - paragraph: Move 30 minutes a day
    - paragraph: At least 150 minutes of moderate activity a week lowers heart-disease, diabetes and stroke risk.
    - paragraph: "Source: World Health Organization"
    - button "Pause health tips":
      - img
    - tablist "Choose a health tip":
      - tab "Tip 1 of 6" [selected]
      - tab "Tip 2 of 6"
      - tab "Tip 3 of 6"
      - tab "Tip 4 of 6"
      - tab "Tip 5 of 6"
      - tab "Tip 6 of 6"
    - button "Previous tip":
      - img
    - button "Next tip":
      - img
- main:
  - heading "Sign in" [level=1]
  - paragraph: Start with your hospital
  - text: Hospital code
  - paragraph: The code your hospital gave you, e.g. CITYHOSP.
  - img
  - textbox "Hospital code"
  - button "Continue" [disabled]
  - button "Dev credentials"
  - text: MedBrains v3.36.1
  - paragraph:
    - link "Terms":
      - /url: /terms
    - text: ·
    - link "Privacy":
      - /url: /privacy
```

# Test source

```ts
  1  | /** Admin → Paired devices, as an administrator pairs a waiting-room screen. */
  2  | import { expect, type Locator, type Page } from "@playwright/test";
  3  | import { expectScreenAccessible, expectUsable } from "../support/a11y";
  4  | 
  5  | export class DevicesAdmin {
  6  |   constructor(readonly page: Page) {}
  7  | 
  8  |   async open(): Promise<void> {
  9  |     await this.page.goto("/admin/paired-devices");
> 10 |     await expect(this.page.getByText("Screens waiting to be paired")).toBeVisible();
     |                                                                       ^ Error: expect(locator).toBeVisible() failed
  11 |     await expectScreenAccessible(this.page, "paired-devices");
  12 |   }
  13 | 
  14 |   /** The waiting row of the screen showing `reference`, with the code it shows typed in. */
  15 |   private async rowWithCode(reference: string, code: string) {
  16 |     const row = this.page.getByTestId(`row-screen-${reference}`);
  17 |     await expect(row).toBeVisible({ timeout: 15_000 });
  18 |     await expect(row, "the list never shows the code").not.toContainText(code);
  19 |     await expect(row.getByTestId(`btn-approve-screen-${reference}`)).toBeDisabled();
  20 |     await row.getByTestId(`input-screen-code-${reference}`).fill(code);
  21 |     return row;
  22 |   }
  23 | 
  24 |   /** Approve the screen showing `reference` and `code` for a department's board. */
  25 |   async approveScreen(reference: string, code: string, department: string): Promise<void> {
  26 |     const row = await this.rowWithCode(reference, code);
  27 |     await row.getByTestId(`picker-screen-department-${reference}`).fill(department);
  28 |     await this.page.getByRole("option", { name: department, exact: true }).click();
  29 |     await this.approve(row, reference);
  30 |   }
  31 | 
  32 |   /** Approve the screen showing `reference` and `code` as the customer display of a counter. */
  33 |   async approveCounterDisplay(reference: string, code: string, counter: string): Promise<void> {
  34 |     const row = await this.rowWithCode(reference, code);
  35 |     await row.getByRole("combobox", { name: "Board" }).click();
  36 |     await this.page.getByRole("option", { name: "Customer display (counter)" }).click();
  37 |     await row.getByTestId(`picker-screen-counter-${reference}`).fill(counter);
  38 |     await this.page.getByRole("option", { name: counter, exact: true }).click();
  39 |     await this.approve(row, reference);
  40 |   }
  41 | 
  42 |   /** Press Approve on `row` and see the screen leave the waiting list. */
  43 |   private async approve(row: Locator, reference: string): Promise<void> {
  44 |     const approve = row.getByTestId(`btn-approve-screen-${reference}`);
  45 |     await expectUsable(approve, "Approve");
  46 |     await approve.click();
  47 |     await expect(this.page.getByText(/Screen paired/)).toBeVisible();
  48 |     await expect(row).toHaveCount(0);
  49 |   }
  50 | }
  51 | 
```