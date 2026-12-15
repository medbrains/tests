# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/doctor-payouts.spec.ts >> a doctor sees their own earnings and nobody else's
- Location: e2e/journeys/doctor-payouts.spec.ts:183:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('INV-000007')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('INV-000007') with timeout 10000ms
  - waiting for getByText('INV-000007')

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
  - text: O
  - paragraph: Own Menon 7C4FCE
  - paragraph: doctor
- navigation:
  - heading "Billing & Finance" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "My Earnings Add to favourites":
    - /url: /my-earnings
    - text: My Earnings
    - button "Add to favourites":
      - img
  - link "Insurance & TPA Add to favourites":
    - /url: /insurance
    - text: Insurance & TPA
    - button "Add to favourites":
      - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · 02bc896 · Dec 15, 2026
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem: My Earnings
  - heading "My earnings" [level=1]
  - paragraph: What you earned, line by line, and your statements.
  - text: From
  - textbox "From": 2026-12-01
  - text: To
  - textbox "To": 2026-12-15
  - paragraph:
    - text: "Earned in this period:"
    - strong: ₹0.00
  - heading "Nothing earned in this period" [level=4]
  - paragraph: Statements
  - heading "No statements yet" [level=4]
```

# Test source

```ts
  108 |   await pickDoctor(page, name);
  109 |   await expect(page.getByText("₹2,000.00").first()).toBeVisible();
  110 |   await expect(page.getByText("₹1,000.00").first()).toBeVisible();
  111 |   await page.getByText("UPI", { exact: true }).click();
  112 |   await page.getByRole("textbox", { name: "Transaction reference" }).fill("UPI98765432");
  113 |   await page.getByRole("button", { name: "Settle and pay" }).click();
  114 |   await expect(page.getByText("Settled", { exact: true })).toBeVisible();
  115 | 
  116 |   const id = uuid(doctor.id);
  117 |   expect(db(`SELECT status || '|' || incentive_amount FROM incentive_calculations WHERE doctor_id = '${id}' AND kind = 'same_day'`)).toBe("paid|3000.00");
  118 |   expect(
  119 |     db(
  120 |       `SELECT o.mode || '|' || o.status || '|' || o.amount FROM doctor_payouts o JOIN incentive_calculations s ON s.id = o.statement_id WHERE s.doctor_id = '${id}'`,
  121 |     ),
  122 |   ).toBe("upi|paid|3000.00");
  123 | });
  124 | 
  125 | test("a monthly statement is prepared, approved by someone else and paid", async ({ hospital }) => {
  126 |   test.setTimeout(240_000);
  127 |   const code = `MON${tag()}`;
  128 |   const name = `Monthly Iyer ${tag()}`;
  129 |   const doctor = await hospital.newStaff("doctor", name);
  130 |   const cardId = await card(hospital.admin, code, "8000");
  131 |   await api(hospital.admin, "POST", "/api/doctor-payouts/agreements", {
  132 |     doctor_id: doctor.id,
  133 |     plan_id: cardId,
  134 |     effective_from: "2020-01-01",
  135 |     engagement_type: "fee_for_service",
  136 |     accrual_basis: "billed",
  137 |     charity_rule: "zero",
  138 |     settlement_cycle: "monthly",
  139 |     payout_mode: "bank",
  140 |     bank_account_name: name,
  141 |     bank_account_number: "123456789012",
  142 |     bank_ifsc: "HDFC0001234",
  143 |     pan: "ABCPI1234Q",
  144 |   });
  145 |   await issuedBill(hospital.admin, doctor.id, code, "10000");
  146 | 
  147 |   const preparer = await hospital.newStaff("billing_clerk", `Preparer ${tag()}`);
  148 |   await preparer.page.goto("/billing/doctor-payouts?tab=statements");
  149 |   await pickDoctor(preparer.page, name);
  150 |   await preparer.page.getByRole("button", { name: "Prepare" }).click();
  151 |   await expect(preparer.page.getByText("Statement prepared")).toBeVisible();
  152 | 
  153 |   const approver = await hospital.newStaff("billing_clerk", `Approver ${tag()}`, [
  154 |     "doctor_payouts.statements.approve",
  155 |     "doctor_payouts.payouts.execute",
  156 |   ]);
  157 |   const page = approver.page;
  158 |   await page.goto("/billing/doctor-payouts?tab=approvals");
  159 |   const draft = page.getByRole("row").filter({ hasText: name });
  160 |   await draft.getByRole("button", { name: "Approve" }).click();
  161 |   await expect(page.getByText("Approved", { exact: true })).toBeVisible();
  162 | 
  163 |   await page.getByRole("tab", { name: "Payout run" }).click();
  164 |   await page.getByRole("checkbox", { name: `Pay ${name}` }).check();
  165 |   await page.getByRole("button", { name: /Pay 1 selected/ }).click();
  166 |   await expect(page.getByRole("button", { name: "Download bank file" })).toBeVisible();
  167 |   const payout = page.getByRole("row").filter({ hasText: name }).filter({ hasText: "pending" });
  168 |   await payout.getByRole("button", { name: "Record result" }).click();
  169 |   const modal = page.getByRole("dialog", { name: "What happened to this payout?" });
  170 |   const utr = `HDFCN${Date.now()}`;
  171 |   await modal.getByRole("textbox", { name: "UTR" }).fill(utr);
  172 |   await modal.getByRole("button", { name: "Save" }).click();
  173 |   await expect(page.getByRole("row").filter({ hasText: utr })).toBeVisible();
  174 | 
  175 |   const id = uuid(doctor.id);
  176 |   expect(
  177 |     db(
  178 |       `SELECT status || '|' || payment_reference || '|' || (approved_by <> prepared_by)::text FROM incentive_calculations WHERE doctor_id = '${id}' AND kind = 'monthly'`,
  179 |     ),
  180 |   ).toBe(`paid|${utr}|true`);
  181 | });
  182 | 
  183 | test("a doctor sees their own earnings and nobody else's", async ({ hospital }) => {
  184 |   test.setTimeout(180_000);
  185 |   const code = `OWN${tag()}`;
  186 |   const cardId = await card(hospital.admin, code, "700");
  187 |   const mine = await hospital.newStaff("doctor", `Own Menon ${tag()}`);
  188 |   const theirs = await hospital.newStaff("doctor", `Other Pillai ${tag()}`);
  189 |   for (const d of [mine, theirs]) {
  190 |     await api(hospital.admin, "POST", "/api/doctor-payouts/agreements", {
  191 |       doctor_id: d.id,
  192 |       plan_id: cardId,
  193 |       effective_from: "2020-01-01",
  194 |       engagement_type: "fee_for_service",
  195 |       accrual_basis: "billed",
  196 |       charity_rule: "zero",
  197 |       settlement_cycle: "monthly",
  198 |       payout_mode: "cash",
  199 |     });
  200 |   }
  201 |   const myBill = await issuedBill(hospital.admin, mine.id, code, "900");
  202 |   const theirBill = await issuedBill(hospital.admin, theirs.id, code, "900");
  203 |   const myNumber = db(`SELECT invoice_number FROM invoices WHERE id = '${uuid(myBill)}'`);
  204 |   const theirNumber = db(`SELECT invoice_number FROM invoices WHERE id = '${uuid(theirBill)}'`);
  205 | 
  206 |   const page = mine.page;
  207 |   await page.goto("/my-earnings");
> 208 |   await expect(page.getByText(myNumber, { exact: false })).toBeVisible();
      |                                                            ^ Error: expect(locator).toBeVisible() failed
  209 |   await expect(page.getByText(theirNumber, { exact: false })).toHaveCount(0);
  210 |   await expect(page.getByText("₹700.00").first()).toBeVisible();
  211 | 
  212 |   await page.goto("/billing/doctor-payouts");
  213 |   await expect(page).toHaveURL(/\/forbidden/);
  214 |   expect(db(`SELECT COUNT(*) FROM doctor_payout_accruals WHERE doctor_id = '${uuid(theirs.id)}'`)).toBe("1");
  215 | });
  216 | 
```