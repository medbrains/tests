# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/payments-provider-switch.spec.ts >> the hospital switches to Cashfree and a cashier collects online through it, once
- Location: e2e/journeys/payments-provider-switch.spec.ts:31:1

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByText('Online payments', { exact: true })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByText('Online payments', { exact: true }) with timeout 10000ms
  - waiting for getByText('Online payments', { exact: true })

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
  1   | /**
  2   |  * MedBrains as the payments layer over any provider (#4884): the hospital's
  3   |  * administrator switches online payments to Cashfree on the settings screen —
  4   |  * keys entered write-only, tested, chosen — and a cashier then collects a bill
  5   |  * online through Cashfree, posted once whichever of the browser and
  6   |  * Cashfree's webhook says so first.
  7   |  *
  8   |  * Real screens, real server. Only Cashfree is stood in for, at its boundary
  9   |  * (`support/cashfree.ts`). What was saved is read from the server's database
  10  |  * (`E2E_DATABASE_URL`). Server pins: crates/medbrains-server/tests/online_providers_test.rs.
  11  |  */
  12  | import { expectScreenAccessible, expectUsable } from "./support/a11y";
  13  | import { billingDepartment, expectBillOnScreen, issuedBill, openOnlineCollect, savedBill } from "./support/billing";
  14  | import {
  15  |   CLIENT_ID,
  16  |   CLIENT_SECRET,
  17  |   cashfreeMock,
  18  |   mockUnavailable,
  19  |   paymentIdFor,
  20  |   postPaymentSuccess,
  21  |   sdkOpened,
  22  |   serveSdk,
  23  | } from "./support/cashfree";
  24  | import { db } from "./support/collect";
  25  | import { useTestKeys } from "./support/razorpay";
  26  | import { expect, freshPerson, test } from "./support/world";
  27  | 
  28  | test.skip(mockUnavailable !== null, mockUnavailable ?? "");
  29  | test.describe.configure({ mode: "serial" });
  30  | 
  31  | test("the hospital switches to Cashfree and a cashier collects online through it, once", async ({
  32  |   hospital,
  33  |   request,
  34  | }) => {
  35  |   const mock = await cashfreeMock();
  36  |   // Razorpay, no fallback; whatever the hospital had chosen is put back after the test.
  37  |   await useTestKeys(hospital);
  38  | 
  39  |   // ── The administrator: keys, a test call, then the switch ──
  40  |   const admin = await hospital.asAdmin();
  41  |   await admin.goto("/admin/settings#online-payments");
> 42  |   await expect(admin.getByText("Online payments", { exact: true })).toBeVisible();
      |                                                                     ^ Error: expect(locator).toBeVisible() failed
  43  |   await expectScreenAccessible(admin, "online payments settings");
  44  |   const keys = admin.getByRole("button", { name: "Set Cashfree keys" });
  45  |   await expectUsable(keys, "Set Cashfree keys");
  46  |   await keys.click();
  47  |   const modal = admin.getByRole("dialog", { name: "Cashfree keys" });
  48  |   await modal.getByLabel("App ID (client ID)").fill(CLIENT_ID);
  49  |   await modal.getByLabel("Secret key").fill(CLIENT_SECRET);
  50  |   await modal.getByRole("button", { name: "Save keys" }).click();
  51  |   await expect(modal).toBeHidden();
  52  |   const row = admin.getByTestId("provider-row-cashfree");
  53  |   await expect(row.getByText("Test keys set")).toBeVisible();
  54  |   await expect(row, "a stored secret is never shown back").not.toContainText(CLIENT_SECRET);
  55  |   expect(db("SELECT value->>'client_id' FROM tenant_settings WHERE key = 'cashfree_config' AND deleted_at IS NULL")).toContain(CLIENT_ID);
  56  | 
  57  |   await row.getByRole("button", { name: "Test Cashfree" }).click();
  58  |   await expect(admin.getByText("Cashfree answered and accepted the keys")).toBeVisible();
  59  | 
  60  |   await admin.getByRole("combobox", { name: "Online payment provider" }).click();
  61  |   await admin.getByRole("option", { name: "Cashfree", exact: true }).click();
  62  |   await admin.getByRole("button", { name: "Save provider" }).click();
  63  |   await expect(admin.getByText("Online payment provider saved.")).toBeVisible();
  64  |   expect(db("SELECT value #>> '{}' FROM tenant_settings WHERE key = 'active_provider' AND deleted_at IS NULL")).toContain("cashfree");
  65  | 
  66  |   // ── The cashier: the bill collected online, through Cashfree ──
  67  |   const invoiceId = await issuedBill(hospital.admin, 1000);
  68  |   const person = freshPerson();
  69  |   const { page } = await hospital.newStaff("billing_clerk", `${person.firstName} Cashier`, undefined, [
  70  |     await billingDepartment(hospital.admin),
  71  |   ]);
  72  |   await serveSdk(page);
  73  |   const drawer = await openOnlineCollect(page, invoiceId);
  74  |   await expect(drawer.getByText("Cashfree", { exact: true })).toBeVisible();
  75  |   const pay = drawer.getByTestId("btn-pay-online");
  76  |   await expectUsable(pay, "Pay online");
  77  |   await pay.click();
  78  |   const opened = await sdkOpened(page);
  79  |   expect(opened.mode, "test keys open Cashfree's sandbox").toBe("sandbox");
  80  |   await expect(drawer.getByText("₹1,000.00 received")).toBeVisible();
  81  | 
  82  |   const [txn] = db(
  83  |     `SELECT id || '|' || gateway || '|' || status || '|' || gateway_order_id FROM payment_gateway_transactions WHERE invoice_id = '${invoiceId}'`,
  84  |   );
  85  |   const [txnId, gateway, status, orderId] = (txn ?? "").split("|");
  86  |   expect([gateway, status], "the payment went through Cashfree and settled").toEqual(["cashfree", "captured"]);
  87  |   expect(orderId, "Cashfree's order is the payment row itself").toBe(txnId);
  88  |   expect(mock.orders.get(orderId ?? ""), "the order asked for the whole bill").toBe(100_000);
  89  |   const paymentsOf = () =>
  90  |     db(`SELECT amount || '|' || mode || '|' || reference_number FROM payments WHERE invoice_id = '${invoiceId}' AND deleted_at IS NULL`);
  91  |   expect(paymentsOf()).toEqual([`1000.00|card|${paymentIdFor(orderId ?? "")}`]);
  92  | 
  93  |   // Cashfree's own notice of the same payment arrives afterwards: nothing more posts.
  94  |   expect(await postPaymentSuccess(request, orderId ?? "", 100_000)).toBe(200);
  95  |   expect(paymentsOf(), "the webhook did not post the money a second time").toHaveLength(1);
  96  |   const saved = await savedBill(hospital.admin, invoiceId);
  97  |   expect(saved.status).toBe("paid");
  98  |   await page.reload();
  99  |   await expectBillOnScreen(page, saved);
  100 | });
  101 | 
```