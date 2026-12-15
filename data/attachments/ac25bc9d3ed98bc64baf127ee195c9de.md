# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/doctor-payouts.spec.ts >> a visiting doctor's day is settled at session close
- Location: e2e/journeys/doctor-payouts.spec.ts:85:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('₹2,000.00').first()
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('₹2,000.00').first() with timeout 10000ms
  - waiting for getByText('₹2,000.00').first()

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
  - text: C
  - paragraph: Cashier 383215
  - paragraph: billing clerk
- navigation:
  - heading "Billing & Finance" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Billing Add to favourites":
    - /url: /billing
    - text: Billing
    - button "Add to favourites":
      - img
  - link "Doctor Payouts Add to favourites":
    - /url: /billing/doctor-payouts
    - text: Doctor Payouts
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
      - listitem:
        - link "Billing":
          - /url: /billing
      - listitem: Doctor Payouts
  - heading "Doctor payouts" [level=1]
  - paragraph: What each doctor earned, the statements that gather it, and paying them with TDS.
  - tablist:
    - tab "Day settlement" [selected]
    - tab "Statements"
    - tab "Ledger"
    - tab "Reports"
  - tabpanel "Day settlement":
    - text: Doctor
    - img
    - textbox "Doctor":
      - /placeholder: Select doctor...
      - text: Dr. Visiting Rao 3B0962
    - text: Session date
    - textbox "Session date": 2026-12-15
    - paragraph: Earned today
    - paragraph: ₹0.00
    - paragraph: Session minimum top-up
    - paragraph: ₹3,000.00
    - paragraph: To settle
    - paragraph: ₹3,000.00
    - paragraph: Cash already paid today
    - paragraph: ₹0.00
    - heading "No patients earned on yet today" [level=4]
    - paragraph: Lines appear as each bill is issued or paid, per the doctor's agreement.
    - radiogroup:
      - radio "UPI" [checked]
      - text: UPI
      - radio "Bank"
      - text: Bank
      - radio "Cash"
      - text: Cash
      - radio "Add to monthly"
      - text: Add to monthly
    - text: Transaction reference
    - textbox "Transaction reference"
    - button "Settle and pay":
      - img
      - text: Settle and pay
```

# Test source

```ts
  9   | import { fileURLToPath } from "node:url";
  10  | import type { Page } from "@playwright/test";
  11  | import { type AuthContext, api } from "../helpers/api";
  12  | import { createPatientApi } from "../helpers/journey-steps";
  13  | import { expect, test } from "./support/world";
  14  | 
  15  | const COMPOSE_DIR = fileURLToPath(new URL("../../../../", import.meta.url));
  16  | const tag = () => crypto.randomUUID().slice(0, 6).toUpperCase();
  17  | 
  18  | /**
  19  |  * One value from the database the screens wrote to: `E2E_DATABASE_URL` when
  20  |  * the stack under test has its own database, else the local docker compose
  21  |  * one. Never empty — an empty answer means the wrong database, not "nothing".
  22  |  */
  23  | function db(sql: string): string {
  24  |   const url = process.env.E2E_DATABASE_URL;
  25  |   const out = url
  26  |     ? execFileSync("psql", [url, "-tAc", sql], { encoding: "utf8" })
  27  |     : execFileSync(
  28  |         "docker",
  29  |         ["compose", "exec", "-T", "postgres", "psql", "-U", "medbrains", "-d", "medbrains", "-tAc", sql],
  30  |         { cwd: COMPOSE_DIR, encoding: "utf8" },
  31  |       );
  32  |   const value = out.trim();
  33  |   if (value === "") throw new Error(`no row for: ${sql} — is E2E_DATABASE_URL the server's database?`);
  34  |   return value;
  35  | }
  36  | 
  37  | const uuid = (v: string) => {
  38  |   if (!/^[0-9a-f-]{36}$/.test(v)) throw new Error(`not an id: ${v}`);
  39  |   return v;
  40  | };
  41  | 
  42  | /** A rate card paying a fixed amount for one charge code. */
  43  | async function card(admin: AuthContext, code: string, amount: string): Promise<string> {
  44  |   const id = await api<string>(admin, "POST", "/api/doctor-payouts/rate-cards", {
  45  |     plan_name: `Card ${code}`,
  46  |     plan_code: code,
  47  |     effective_from: "2020-01-01",
  48  |   });
  49  |   await api(admin, "POST", `/api/doctor-payouts/rate-cards/${id}/rules`, {
  50  |     rule_name: `${code} fee`,
  51  |     charge_code: code,
  52  |     role: "primary",
  53  |     calc_kind: "fixed",
  54  |     fixed_amount: amount,
  55  |   });
  56  |   return id;
  57  | }
  58  | 
  59  | /** An issued bill for a new patient, one line performed by `doctor`. */
  60  | async function issuedBill(admin: AuthContext, doctor: string, code: string, price: string) {
  61  |   const patient = await createPatientApi(admin, {});
  62  |   const invoice = await api<{ id: string }>(admin, "POST", "/api/billing/invoices", {
  63  |     patient_id: patient.id,
  64  |   });
  65  |   await api(admin, "POST", `/api/billing/invoices/${invoice.id}/items`, {
  66  |     charge_code: code,
  67  |     description: `Consultation ${code}`,
  68  |     source: "manual",
  69  |     quantity: 1,
  70  |     unit_price: price,
  71  |     tax_percent: 0,
  72  |     performing_doctor_id: doctor,
  73  |   });
  74  |   await api(admin, "POST", `/api/billing/invoices/${invoice.id}/issue`, {});
  75  |   return invoice.id;
  76  | }
  77  | 
  78  | async function pickDoctor(page: Page, name: string) {
  79  |   const box = page.getByRole("textbox", { name: "Doctor" }).first();
  80  |   await box.click();
  81  |   await box.fill(name);
  82  |   await page.getByRole("option", { name: new RegExp(name) }).click();
  83  | }
  84  | 
  85  | test("a visiting doctor's day is settled at session close", async ({ hospital }) => {
  86  |   test.setTimeout(180_000);
  87  |   const code = `VIS${tag()}`;
  88  |   const name = `Visiting Rao ${tag()}`;
  89  |   const doctor = await hospital.newStaff("doctor", name);
  90  |   const cardId = await card(hospital.admin, code, "2000");
  91  |   await api(hospital.admin, "POST", "/api/doctor-payouts/agreements", {
  92  |     doctor_id: doctor.id,
  93  |     plan_id: cardId,
  94  |     effective_from: "2020-01-01",
  95  |     engagement_type: "visiting",
  96  |     accrual_basis: "billed",
  97  |     charity_rule: "zero",
  98  |     settlement_cycle: "same_day",
  99  |     session_minimum: "3000",
  100 |     payout_mode: "upi",
  101 |     upi_vpa: "drrao@okbank",
  102 |   });
  103 |   await issuedBill(hospital.admin, doctor.id, code, "2500");
  104 | 
  105 |   const cashier = await hospital.newStaff("billing_clerk", `Cashier ${tag()}`);
  106 |   const page = cashier.page;
  107 |   await page.goto("/billing/doctor-payouts?tab=day");
  108 |   await pickDoctor(page, name);
> 109 |   await expect(page.getByText("₹2,000.00").first()).toBeVisible();
      |                                                     ^ Error: expect(locator).toBeVisible() failed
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
  208 |   await expect(page.getByText(myNumber, { exact: false })).toBeVisible();
  209 |   await expect(page.getByText(theirNumber, { exact: false })).toHaveCount(0);
```