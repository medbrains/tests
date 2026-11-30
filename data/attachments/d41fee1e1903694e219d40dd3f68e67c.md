# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/rx-refill-request.spec.ts >> a patient asks for a refill and the doctor sends it to the pharmacy
- Location: e2e/journeys/rx-refill-request.spec.ts:28:1

# Error details

```
Error: a formulary drug that needs the doctor to refill
```

# Test source

```ts
  1   | /**
  2   |  * A patient on a regular medicine asks for a refill from the portal. The drug
  3   |  * needs the doctor's say-so, so the request waits in the prescriber's
  4   |  * sign-offs; the doctor approves it, it lands in the pharmacy's queue as a
  5   |  * refill, and the patient's portal says so. The pharmacy-only route (no
  6   |  * doctor) needs a month to pass and is covered by the server's
  7   |  * `patient_refill_requests_test`.
  8   |  */
  9   | import { api, getAuthContextFromCookies, loginAsRoleApi, withStepUp } from "../helpers/api";
  10  | import {
  11  |   createEncounter,
  12  |   createPatientApi,
  13  |   dispensePharmacyOrder,
  14  | } from "../helpers/journey-steps";
  15  | import { latestPortalCode } from "../helpers/patient-sms";
  16  | import { expect, test } from "./support/world";
  17  | 
  18  | interface CatalogRow {
  19  |   id: string;
  20  |   name: string;
  21  |   is_active: boolean;
  22  |   is_controlled: boolean;
  23  |   drug_schedule: string | null;
  24  |   refill_policy: string;
  25  |   current_stock: number;
  26  | }
  27  | 
  28  | test("a patient asks for a refill and the doctor sends it to the pharmacy", async ({
  29  |   hospital,
  30  |   request,
  31  | }) => {
  32  |   test.setTimeout(180_000);
  33  |   const admin = await getAuthContextFromCookies(request);
  34  |   const doctorCtx = await withStepUp(await loginAsRoleApi(request, "doctor"));
  35  |   const tenant = await api<{ code: string }>(admin, "GET", "/api/setup/tenant");
  36  |   const phone = `9${String(Date.now()).slice(-9)}`;
  37  |   const patient = await createPatientApi(admin, { phone });
  38  |   const visit = await createEncounter(doctorCtx, patient.id);
  39  |   const catalog = await api<CatalogRow[]>(admin, "GET", "/api/pharmacy/catalog");
  40  |   const drug = catalog.find(
  41  |     (c) =>
  42  |       c.is_active &&
  43  |       !c.is_controlled &&
  44  |       !["X", "H1", "NDPS"].includes(c.drug_schedule ?? "") &&
  45  |       c.refill_policy === "doctor_approval" &&
  46  |       c.current_stock >= 60,
  47  |   );
> 48  |   if (!drug) throw new Error("a formulary drug that needs the doctor to refill");
      |                    ^ Error: a formulary drug that needs the doctor to refill
  49  |   const written = await api<{ pharmacy_rx_queue_id: string }>(
  50  |     doctorCtx,
  51  |     "POST",
  52  |     `/api/opd/encounters/${visit}/prescriptions`,
  53  |     {
  54  |     items: [
  55  |       {
  56  |         drug_name: drug.name,
  57  |         catalog_item_id: drug.id,
  58  |         dosage: "1 tab",
  59  |         frequency: "OD",
  60  |         duration: "30 days",
  61  |         route: "oral",
  62  |       },
  63  |     ],
  64  |     },
  65  |   );
  66  |   // The first supply was dispensed at that visit.
  67  |   const pharmacistCtx = await loginAsRoleApi(request, "pharmacist");
  68  |   await api(pharmacistCtx, "PUT", `/api/pharmacy/rx-queue/${written.pharmacy_rx_queue_id}/review`, {
  69  |     action: "approved",
  70  |   });
  71  |   const orders = await api<{ orders: { id: string }[] }>(
  72  |     admin,
  73  |     "GET",
  74  |     `/api/pharmacy/orders?patient_id=${patient.id}`,
  75  |   );
  76  |   await dispensePharmacyOrder(pharmacistCtx, orders.orders[0]?.id ?? "");
  77  | 
  78  |   // The patient signs in with the code texted to them, and asks.
  79  |   const portal = await hospital.asPublic();
  80  |   await portal.goto(`/portal/${tenant.code}`);
  81  |   await portal.getByRole("textbox", { name: "Mobile number" }).fill(phone);
  82  |   await portal.getByRole("button", { name: "Send code" }).click();
  83  |   await portal.getByRole("textbox", { name: "Code" }).fill(await latestPortalCode(phone));
  84  |   await portal.getByRole("button", { name: "Sign in" }).click();
  85  |   await portal.getByRole("tab", { name: "Medicines" }).click();
  86  |   const card = portal.getByRole("region", { name: `Refill: ${drug.name}` });
  87  |   await expect(card).toContainText("approves it first");
  88  |   await card.getByRole("button", { name: "Request refill" }).click();
  89  |   await expect(card).toContainText("With your doctor");
  90  | 
  91  |   // The prescriber finds it in their sign-offs and approves.
  92  |   const doctor = await hospital.as("doctor");
  93  |   await doctor.goto("/doctor/signoffs");
  94  |   await doctor.getByRole("tab", { name: /Refill request/ }).click();
  95  |   const row = doctor
  96  |     .getByRole("tabpanel")
  97  |     .locator(".mantine-Card-root")
  98  |     .filter({ hasText: patient.uhid });
  99  |   await expect(row).toContainText(drug.name);
  100 |   const decided = doctor.waitForResponse((r) => /refill-requests\/[^/]+\/decide$/.test(r.url()));
  101 |   await row.getByRole("button", { name: "Approve refill" }).click();
  102 |   expect((await decided).status()).toBe(200);
  103 | 
  104 |   // The pharmacy's queue has it, marked as a refill.
  105 |   const pharmacist = await hospital.as("pharmacist");
  106 |   await pharmacist.goto("/pharmacy#rx-queue");
  107 |   await pharmacist.getByRole("textbox", { name: "Search prescriptions" }).fill(patient.first_name);
  108 |   const queued = pharmacist.getByRole("row").filter({ hasText: patient.first_name });
  109 |   await expect(queued).toContainText("Refill 1");
  110 | 
  111 |   // And the patient sees where it went.
  112 |   await portal.reload();
  113 |   await portal.getByRole("tab", { name: "Medicines" }).click();
  114 |   await expect(portal.getByText("Sent to the pharmacy").first()).toBeVisible();
  115 | });
  116 | 
```