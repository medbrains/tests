# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/collect-money-bugs.spec.ts >> the billing token says where the patient is, never that they paid
- Location: e2e/journeys/collect-money-bugs.spec.ts:216:1

# Error details

```
Test timeout of 90000ms exceeded.
```

```
Error: locator.click: Target page, context or browser has been closed
Call log:
  - waiting for getByTestId('picker-module')

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - complementary "About MedBrains" [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e7]: MedBrains
      - generic [ref=e8]:
        - paragraph [ref=e9]: For Indian hospitals · NABH · ABDM
        - heading "The whole hospital. One system." [level=2] [ref=e10]:
          - text: The whole hospital.
          - generic [ref=e11]: One system.
        - paragraph [ref=e12]: From the front desk to the discharge summary — OPD, wards, lab, pharmacy and billing, with every rule built in.
      - list [ref=e13]:
        - listitem [ref=e14]:
          - generic [ref=e20]:
            - paragraph [ref=e21]: One patient, one record
            - paragraph [ref=e22]: A UHID at the front desk and the same chart in OPD, wards, lab, pharmacy and billing.
        - listitem [ref=e23]:
          - generic [ref=e28]:
            - paragraph [ref=e29]: The rules are in the screens
            - paragraph [ref=e30]: NABH workflows, Schedule H and NDPS at the counter, and every access on record.
        - listitem [ref=e31]:
          - generic [ref=e35]:
            - paragraph [ref=e36]: Web and native apps
            - paragraph [ref=e37]: Staff and patient apps for iPhone and Android, token boards for the waiting room.
        - listitem [ref=e38]:
          - generic [ref=e44]:
            - paragraph [ref=e45]: Your hospital's data, sealed
            - paragraph [ref=e46]: Each hospital is isolated in the database itself, and its data is kept in India.
      - region "Health tips" [ref=e48]:
        - generic [ref=e49]:
          - paragraph [ref=e50]: Health tip
          - paragraph [ref=e51]: Stay hydrated
          - paragraph [ref=e52]: Water aids circulation, temperature control and kidney function — sip through the day.
          - paragraph [ref=e53]: "Source: Harvard T.H. Chan School of Public Health"
        - generic [ref=e54]:
          - generic [ref=e55]:
            - button "Pause health tips" [ref=e56] [cursor=pointer]
            - tablist "Choose a health tip" [ref=e61]:
              - tab "Tip 1 of 6" [ref=e62] [cursor=pointer]
              - tab "Tip 2 of 6" [ref=e63] [cursor=pointer]
              - tab "Tip 3 of 6" [ref=e64] [cursor=pointer]
              - tab "Tip 4 of 6" [ref=e65] [cursor=pointer]
              - tab "Tip 5 of 6" [ref=e66] [cursor=pointer]
              - tab "Tip 6 of 6" [selected] [ref=e67] [cursor=pointer]
          - generic [ref=e68]:
            - button "Previous tip" [ref=e69] [cursor=pointer]
            - button "Next tip" [ref=e73] [cursor=pointer]
  - main [ref=e77]:
    - generic [ref=e78]:
      - generic [ref=e79]:
        - heading "Sign in" [level=1] [ref=e81]
        - paragraph [ref=e82]: Start with your hospital
      - generic [ref=e83]:
        - generic [ref=e84]:
          - generic [ref=e85]: Hospital code *
          - paragraph [ref=e86]: The code your hospital gave you, e.g. CITYHOSP.
          - textbox "Hospital code" [active] [ref=e92]
        - button "Continue" [disabled] [ref=e93]
      - generic [ref=e96]:
        - button "Dev credentials" [ref=e98] [cursor=pointer]
        - generic [ref=e99]: MedBrains v3.36.1
        - paragraph [ref=e100]:
          - link "Terms" [ref=e101] [cursor=pointer]:
            - /url: /terms
          - text: ·
          - link "Privacy" [ref=e102] [cursor=pointer]:
            - /url: /privacy
```

# Test source

```ts
  125 |   );
  126 |   expect(receipts.map((r) => Number(r.amount))).toEqual([500]);
  127 |   // The receipt prints after the bill is paid: its print data is fetched next.
  128 |   await expect
  129 |     .poll(async () => (await printed()).length, { message: "one receipt printed for the whole collection" })
  130 |     .toBe(1);
  131 |   const sent = await printed();
  132 |   expect(sent[0]).toContain("500.00");
  133 |   expect(sent[0]).toMatch(/cash \+ upi|upi \+ cash/);
  134 | 
  135 |   await page.reload();
  136 |   await expectBillOnScreen(page, saved);
  137 | });
  138 | 
  139 | test("a UPI QR paid at the pharmacy counter pays that sale and is linked to it", async ({
  140 |   hospital,
  141 |   request,
  142 | }) => {
  143 |   test.skip(mockUnavailable !== null, mockUnavailable ?? "");
  144 |   const mock = await razorpayMock();
  145 |   await useTestKeys(hospital);
  146 |   const drug = await receiveStock(hospital.admin, {
  147 |     generic: "Cetirizine",
  148 |     schedule: "OTC",
  149 |     price: 12,
  150 |     quantity: 30,
  151 |   });
  152 |   const drawerAt = await newCounter(hospital.admin);
  153 |   const { page } = await hospital.newStaff("pharmacist", "Counter Pharmacist", [
  154 |     "billing.payments.create",
  155 |   ]);
  156 |   await keepSheetsOpen(page);
  157 |   await openCounter(page);
  158 |   await openDrawer(page, drawerAt);
  159 |   await addByKeyboard(page, drug);
  160 |   const dialog = await setThreeAndOpenPayment(page, drug);
  161 | 
  162 |   await dialog.getByRole("radio", { name: /UPI QR/ }).click();
  163 |   const made = page.waitForResponse("**/payments/upi-qr");
  164 |   await dialog.getByRole("button", { name: "Show QR for ₹36.00" }).click();
  165 |   const qr = (await (await made).json()) as { transaction_id: string };
  166 |   await expect(dialog.getByTestId("text-qr-waiting")).toBeVisible();
  167 |   await expectDrawerAccessible(page);
  168 | 
  169 |   const code = mock.qrCodes.at(-1);
  170 |   if (!code) throw new Error("no QR was made at Razorpay");
  171 |   expect(await postWebhook(request, qrCreditedEvent(code))).toBe(200);
  172 |   await expect(dialog).toBeHidden();
  173 |   await expect(page.getByRole("alert").filter({ hasText: /Sale PH-SALE-\w+ recorded/ })).toBeVisible();
  174 | 
  175 |   const txn = await api<{
  176 |     transaction: { status: string; pharmacy_pos_sale_id: string | null };
  177 |   }>(hospital.admin, "GET", `/api/payments/${qr.transaction_id}/status`);
  178 |   expect(txn.transaction.status).toBe("captured");
  179 |   expect(txn.transaction.pharmacy_pos_sale_id, "the QR paid this one sale").toBeTruthy();
  180 |   const sale = await api<{ total_amount: string; payment_mode: string }>(
  181 |     hospital.admin,
  182 |     "GET",
  183 |     `/api/pharmacy/pos/sales/${txn.transaction.pharmacy_pos_sale_id}`,
  184 |   );
  185 |   expect(Number(sale.total_amount)).toBe(36);
  186 |   expect(sale.payment_mode).toBe("upi");
  187 | });
  188 | 
  189 | test("a refund is offered only to those who may refund, and posts back on the bill", async ({
  190 |   hospital,
  191 | }) => {
  192 |   const invoiceId = await issuedBill(hospital.admin, 200);
  193 |   await api(hospital.admin, "POST", `/api/billing/invoices/${invoiceId}/payments`, {
  194 |     amount: 200,
  195 |     mode: "cash",
  196 |   });
  197 | 
  198 |   // A receptionist raises invoices but gives no money back.
  199 |   const desk = await hospital.newStaff("receptionist", `${freshPerson().firstName} Desk`);
  200 |   await desk.page.goto("/billing?tab=refunds");
  201 |   await expect(desk.page.getByText("Refunds", { exact: true })).toBeVisible();
  202 |   await expect(desk.page.getByRole("button", { name: "Create Refund" })).toHaveCount(0);
  203 | 
  204 |   const { page } = await cashier(hospital);
  205 |   await page.goto("/billing?tab=refunds");
  206 |   const create = page.getByRole("button", { name: "Create Refund" });
  207 |   await expectUsable(create, "Create Refund");
  208 |   await create.click();
  209 |   await page.getByRole("textbox", { name: "Invoice ID" }).fill(invoiceId);
  210 |   await page.getByRole("textbox", { name: "Amount" }).fill("50");
  211 |   await page.getByRole("textbox", { name: "Reason" }).fill("Test not done");
  212 |   await page.getByRole("button", { name: "Process Refund" }).click();
  213 |   await expect.poll(async () => (await savedBill(hospital.admin, invoiceId)).paid).toBe(150);
  214 | });
  215 | 
  216 | test("the billing token says where the patient is, never that they paid", async ({ hospital }) => {
  217 |   const dept = await hospital.department("Collect token");
  218 |   const token = await api<{ id: string; number: string }>(hospital.admin, "POST", "/api/tokens/issue", {
  219 |     module: "billing",
  220 |     scope: "department",
  221 |     scope_id: dept.id,
  222 |   });
  223 |   const page = await hospital.asAdmin();
  224 |   await page.goto("/token-console");
> 225 |   await page.getByTestId("picker-module").click();
      |                                           ^ Error: locator.click: Target page, context or browser has been closed
  226 |   await page.getByRole("option", { name: "Billing", exact: true }).click();
  227 |   const department = page.getByPlaceholder("All departments");
  228 |   await department.click();
  229 |   await department.fill(dept.name);
  230 |   await page.getByRole("option", { name: dept.name }).click();
  231 | 
  232 |   const row = page.getByRole("row").filter({ hasText: token.number });
  233 |   for (const [step, shows] of [
  234 |     ["Call", "At counter"],
  235 |     ["Serve", "Being served"],
  236 |   ] as const) {
  237 |     const action = row.getByRole("button", { name: step, exact: true });
  238 |     await expectUsable(action, step);
  239 |     await action.click();
  240 |     await expect(row).toContainText(shows);
  241 |   }
  242 |   await expect(row.getByRole("button", { name: /collect/i })).toHaveCount(0);
  243 |   await row.getByRole("button", { name: "Complete", exact: true }).click();
  244 |   await expect(page.getByText("Paid", { exact: true })).toHaveCount(0);
  245 | 
  246 |   // The click returns before the server has moved the token: wait for it.
  247 |   await expect
  248 |     .poll(async () => {
  249 |       const board = await api<Array<{ id: string; status: string }>>(
  250 |         hospital.admin,
  251 |         "GET",
  252 |         `/api/tokens/board?module=billing&scope=department&scope_id=${dept.id}&include_finished=true`,
  253 |       );
  254 |       return board.find((t) => t.id === token.id)?.status;
  255 |     })
  256 |     .toBe("completed");
  257 | });
  258 | 
```