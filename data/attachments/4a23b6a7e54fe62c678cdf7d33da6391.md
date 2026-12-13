# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/payments-pos.spec.ts >> a card payment at the billing counter is approved at the machine and posts once
- Location: e2e/journeys/payments-pos.spec.ts:81:1

# Error details

```
Test timeout of 30000ms exceeded.
```

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Paid: ₹500.00')
Expected: visible
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Paid: ₹500.00') with timeout 10000ms
  - waiting for getByText('Paid: ₹500.00')
  - Target page, context or browser has been closed

```

```yaml
- status "Loading page"
```

# Test source

```ts
  1   | /**
  2   |  * Starting data and saved-result checks for the payments journeys: an issued
  3   |  * bill made through the API, and what the server holds for it afterwards.
  4   |  */
  5   | import { expect, type Locator, type Page } from "@playwright/test";
  6   | import { type AuthContext, api } from "../../helpers/api";
  7   | import {
  8   |   addBillingItem,
  9   |   createInvoice,
  10  |   createPatientApi,
  11  |   issueInvoice,
  12  | } from "../../helpers/journey-steps";
  13  | import { expectScreenAccessible, expectUsable } from "./a11y";
  14  | 
  15  | export interface SavedBill {
  16  |   status: string;
  17  |   total: number;
  18  |   paid: number;
  19  |   payments: Array<{ id: string; amount: number; mode: string; reference: string | null }>;
  20  | }
  21  | 
  22  | /** The billing department, where bills are handed to cashiers. */
  23  | export async function billingDepartment(admin: AuthContext): Promise<string> {
  24  |   const rows = await api<Array<{ id: string; code?: string }>>(admin, "GET", "/api/setup/departments");
  25  |   const dept = rows.find((d) => d.code === "BILLING-DEPT");
  26  |   if (!dept) throw new Error("no BILLING-DEPT department to put cashiers in");
  27  |   return dept.id;
  28  | }
  29  | 
  30  | /** An issued bill for a new patient, for `total` rupees. */
  31  | export async function issuedBill(admin: AuthContext, total: number): Promise<string> {
  32  |   const patient = await createPatientApi(admin);
  33  |   const invoiceId = await createInvoice(admin, { patientId: patient.id });
  34  |   await addBillingItem(admin, invoiceId, {
  35  |     chargeCode: "MISC",
  36  |     description: "Consultation",
  37  |     unitPrice: total,
  38  |   });
  39  |   await issueInvoice(admin, invoiceId);
  40  |   return invoiceId;
  41  | }
  42  | 
  43  | /** What the server has saved for the bill. */
  44  | export async function savedBill(admin: AuthContext, invoiceId: string): Promise<SavedBill> {
  45  |   const detail = await api<{
  46  |     invoice: { status: string; total_amount: string; paid_amount: string };
  47  |     payments: Array<{ id: string; amount: string; mode: string; reference_number: string | null }>;
  48  |   }>(admin, "GET", `/api/billing/invoices/${invoiceId}`);
  49  |   return {
  50  |     status: detail.invoice.status,
  51  |     total: Number(detail.invoice.total_amount),
  52  |     paid: Number(detail.invoice.paid_amount),
  53  |     payments: detail.payments.map((p) => ({
  54  |       id: p.id,
  55  |       amount: Number(p.amount),
  56  |       mode: p.mode,
  57  |       reference: p.reference_number,
  58  |     })),
  59  |   };
  60  | }
  61  | 
  62  | const rupees = (n: number) =>
  63  |   `₹${n.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })}`;
  64  | 
  65  | /** The bill's header shows what the server saved: paid and balance. */
  66  | export async function expectBillOnScreen(page: Page, saved: SavedBill): Promise<void> {
> 67  |   await expect(page.getByText(`Paid: ${rupees(saved.paid)}`)).toBeVisible();
      |                                                               ^ Error: expect(locator).toBeVisible() failed
  68  |   await expect(page.getByText(`Balance: ${rupees(saved.total - saved.paid)}`)).toBeVisible();
  69  |   const rows = page.getByTestId("row-payment");
  70  |   await expect(rows).toHaveCount(saved.payments.length);
  71  |   for (const p of saved.payments) {
  72  |     const row = rows.filter({ hasText: p.reference ?? p.mode });
  73  |     await expect(row).toHaveCount(1);
  74  |     await expect(row).toContainText(p.mode);
  75  |     await expect(row).toContainText(rupees(p.amount));
  76  |   }
  77  | }
  78  | 
  79  | /** The payments card on the invoice screen. */
  80  | export function paymentsCard(page: Page): Locator {
  81  |   return page.locator("#billing-payments");
  82  | }
  83  | 
  84  | /** Open the bill's Collect drawer from the payments card, checking the screen on the way. */
  85  | export async function openCollectOnBill(page: Page, invoiceId: string): Promise<Locator> {
  86  |   await page.goto(`/billing/invoices/${invoiceId}`);
  87  |   await expectScreenAccessible(page, "invoice detail");
  88  |   const collect = paymentsCard(page).getByRole("button", { name: "Collect" });
  89  |   await expectUsable(collect, "Collect");
  90  |   await collect.click();
  91  |   const drawer = page.getByRole("dialog", { name: "Collect payment" });
  92  |   await expect(drawer).toBeVisible();
  93  |   return drawer;
  94  | }
  95  | 
  96  | /** Open the bill and start an online collection, checking the screen on the way. */
  97  | export async function openOnlineCollect(page: Page, invoiceId: string): Promise<Locator> {
  98  |   const drawer = await openCollectOnBill(page, invoiceId);
  99  |   await drawer.getByRole("radio", { name: /Online/ }).click();
  100 |   const pay = drawer.getByTestId("btn-pay-online");
  101 |   await expectUsable(pay, "Pay online");
  102 |   return drawer;
  103 | }
  104 | 
  105 | /** The collection went through: the drawer says so, and the cashier closes it. */
  106 | export async function closeCollected(drawer: Locator, amount: string): Promise<void> {
  107 |   await expect(drawer.getByText(`${amount} received`)).toBeVisible();
  108 |   await drawer.getByRole("button", { name: "Close", exact: true }).last().click();
  109 |   await expect(drawer).toBeHidden();
  110 | }
  111 | 
  112 | export { rupees };
  113 | 
```