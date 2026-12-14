# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: linkages/lab-critical-notification.spec.ts >> A critical lab value reaches the ordering doctor >> doctor notified and alert listed; nurse silent; routine value raises nothing
- Location: e2e/linkages/lab-critical-notification.spec.ts:33:3

# Error details

```
Error: expect(received).toBeDefined()

Received: undefined
```

# Test source

```ts
  1  | /**
  2  |  * Lab → doctor: a critical value reaches the person who ordered the test.
  3  |  *
  4  |  * The technologist posts a result; the ordering doctor gets an in-app
  5  |  * "Critical lab value" notification pointing at the order, and the alert
  6  |  * sits unacknowledged on the critical list until the doctor reads the value
  7  |  * back. A nurse who had nothing to do with the order hears nothing, and a
  8  |  * routine result raises no alert at all.
  9  |  *
  10 |  * The SMS half (an outbox row to the doctor's phone, delivered once) is
  11 |  * in crates/medbrains-server/tests/linkage_lab_critical_test.rs.
  12 |  */
  13 | 
  14 | import { expect, test } from "@playwright/test";
  15 | import { expectAbsent, getAuthContextFromCookies, loginAsRoleApi, pollUntil } from "../helpers/api";
  16 | import {
  17 |   acknowledgeLabCriticalAlert,
  18 |   addLabResults,
  19 |   collectLabSample,
  20 |   createEncounter,
  21 |   createLabOrder,
  22 |   createPatientApi,
  23 |   getDoctorCriticalAlerts,
  24 |   listCriticalAlerts,
  25 |   listNotifications,
  26 |   processLabOrder,
  27 | } from "../helpers/journey-steps";
  28 | 
  29 | const isCriticalFor = (orderId: string) => (n: { title: string; entity_id?: string | null }) =>
  30 |   n.title === "Critical lab value" && n.entity_id === orderId;
  31 | 
  32 | test.describe("A critical lab value reaches the ordering doctor", () => {
  33 |   test("doctor notified and alert listed; nurse silent; routine value raises nothing", async ({ request }) => {
  34 |     const admin = await getAuthContextFromCookies(request);
  35 |     const doctor = await loginAsRoleApi(request, "doctor");
  36 |     const nurse = await loginAsRoleApi(request, "nurse");
  37 |     const tech = await loginAsRoleApi(request, "lab_technician");
  38 |     const patient = await createPatientApi(admin);
  39 |     const encounterId = await createEncounter(doctor, patient.id);
  40 | 
  41 |     const orderId = await createLabOrder(doctor, { patientId: patient.id, encounterId });
  42 |     await collectLabSample(tech, orderId, patient.uhid);
  43 |     await processLabOrder(tech, orderId);
  44 |     const [result] = await addLabResults(tech, orderId, [
  45 |       { parameter_name: "E2E critical analyte", value: "2.1", unit: "mmol/L", flag: "critical_low" },
  46 |     ]);
  47 |     expect(result?.flag).toBe("critical_low");
  48 | 
  49 |     const notifications = await pollUntil(
  50 |       () => listNotifications(doctor, { unread: true }),
  51 |       (rows) => rows.some(isCriticalFor(orderId)),
  52 |       { label: "doctor's critical-value notification" },
  53 |     );
  54 |     expect(notifications.filter(isCriticalFor(orderId))).toHaveLength(1);
  55 | 
  56 |     const alert = (await listCriticalAlerts(tech)).find((a) => a.order_id === orderId);
> 57 |     expect(alert).toBeDefined();
     |                   ^ Error: expect(received).toBeDefined()
  58 |     expect(alert?.acknowledged_at).toBeNull();
  59 |     expect((await getDoctorCriticalAlerts(doctor)).map((a) => a.order_id)).toContain(orderId);
  60 | 
  61 |     // Negative: a nurse with no part in the order is not paged.
  62 |     await expectAbsent(() => listNotifications(nurse), (rows) => rows.some(isCriticalFor(orderId)));
  63 | 
  64 |     // Closing the loop needs the value read back exactly; a wrong read-back is refused.
  65 |     await acknowledgeLabCriticalAlert(doctor, alert?.id ?? "", "2.7", { expectStatus: 400 });
  66 |     const acked = await acknowledgeLabCriticalAlert(doctor, alert?.id ?? "", "2.1");
  67 |     expect(acked.acknowledged_at).not.toBeNull();
  68 |     // ... and only once.
  69 |     await acknowledgeLabCriticalAlert(doctor, alert?.id ?? "", "2.1", { expectStatus: 404 });
  70 | 
  71 |     // Negative: a routine result raises no alert.
  72 |     const routineId = await createLabOrder(doctor, { patientId: patient.id, encounterId });
  73 |     await collectLabSample(tech, routineId, patient.uhid);
  74 |     await processLabOrder(tech, routineId);
  75 |     await addLabResults(tech, routineId, [{ parameter_name: "E2E routine analyte", value: "4.2", unit: "mmol/L" }]);
  76 |     await expectAbsent(
  77 |       () => listCriticalAlerts(tech),
  78 |       (rows) => rows.some((a) => a.order_id === routineId),
  79 |     );
  80 |   });
  81 | });
  82 | 
```