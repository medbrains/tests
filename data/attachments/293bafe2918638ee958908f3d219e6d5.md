# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/lab-critical-alerts.spec.ts >> Lab orders — result entry and critical value acknowledgement >> lab tech enters result; critical alert fires; doctor acknowledges within TAT
- Location: e2e/scenarios/lab-critical-alerts.spec.ts:26:3

# Error details

```
Error: expect(received).toBeDefined()

Received: undefined
```

# Test source

```ts
  1   | /**
  2   |  * SOP ref: docs/sops/03-lab-orders.md
  3   |  * Scenario S2: Lab tech receives order → collects sample → enters result
  4   |  * Scenario S3: Doctor reviews critical lab value and acknowledges
  5   |  * Scenario S4: Patient portal result visibility (API-level assertion)
  6   |  */
  7   | 
  8   | import { test, expect } from "@playwright/test";
  9   | import { getAuthContextFromCookies, loginAsRoleApi } from "../helpers/api";
  10  | import {
  11  |   createPatientApi,
  12  |   createEncounter,
  13  |   createLabOrder,
  14  |   collectLabSample,
  15  |   processLabOrder,
  16  |   addLabResults,
  17  |   completeLabOrder,
  18  |   verifyLabResults,
  19  |   listCriticalAlerts,
  20  |   acknowledgeLabCriticalAlert,
  21  |   getDoctorCriticalAlerts,
  22  | } from "../helpers/journey-steps";
  23  | import { getOpdDept, getFirstLabTest } from "../helpers/seed-resolvers";
  24  | 
  25  | test.describe("Lab orders — result entry and critical value acknowledgement", () => {
  26  |   test("lab tech enters result; critical alert fires; doctor acknowledges within TAT", async ({
  27  |     request,
  28  |   }) => {
  29  |     // --- Auth contexts ---
  30  |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  31  |     const labTechCtx = await loginAsRoleApi(request, "lab_technician");
  32  | 
  33  |     // --- Seed patient + encounter + order ---
  34  |     const patient = await createPatientApi(doctorCtx);
  35  |     const opdDept = await getOpdDept(doctorCtx);
  36  |     const labTest = await getFirstLabTest(doctorCtx);
  37  | 
  38  |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  39  |       departmentId: opdDept.id,
  40  |     });
  41  | 
  42  |     const labOrderId = await createLabOrder(doctorCtx, {
  43  |       encounterId,
  44  |       patientId: patient.id,
  45  |       priority: "urgent",
  46  |     });
  47  |     expect(labOrderId).toBeTruthy();
  48  | 
  49  |     // --- Lab tech: collect sample ---
  50  |     await collectLabSample(labTechCtx, labOrderId, patient.uhid);
  51  | 
  52  |     // --- Lab tech: process ---
  53  |     await processLabOrder(labTechCtx, labOrderId);
  54  | 
  55  |     // --- Lab tech: enter critical result ---
  56  |     const results = await addLabResults(labTechCtx, labOrderId, [
  57  |       {
  58  |         parameter_name: labTest.name,
  59  |         value: "2.1",
  60  |         unit: "mEq/L",
  61  |         flag: "critical_low",
  62  |       },
  63  |     ]);
  64  |     expect(results.length).toBeGreaterThan(0);
  65  |     expect(results[0]?.flag).toMatch(/critical/);
  66  | 
  67  |     // --- The report cannot be released while a critical value awaits its read-back ---
  68  |     await completeLabOrder(labTechCtx, labOrderId);
  69  |     await verifyLabResults(labTechCtx, labOrderId, { expectStatus: 400 });
  70  | 
  71  |     // --- Critical alert must exist ---
  72  |     const alerts = await listCriticalAlerts(labTechCtx);
  73  |     const alert = alerts.find((a) => a.order_id === labOrderId);
> 74  |     expect(alert).toBeDefined();
      |                   ^ Error: expect(received).toBeDefined()
  75  |     expect(alert!.acknowledged_at).toBeNull();
  76  | 
  77  |     // --- Doctor sees alert in their queue ---
  78  |     const doctorAlerts = await getDoctorCriticalAlerts(doctorCtx);
  79  |     const doctorAlert = doctorAlerts.find((a) => a.order_id === labOrderId);
  80  |     expect(doctorAlert).toBeDefined();
  81  | 
  82  |     // --- Lab tech acknowledges on behalf of doctor (lab::results::UPDATE required) ---
  83  |     // The read-back must repeat the reported value.
  84  |     const acked = await acknowledgeLabCriticalAlert(labTechCtx, alert!.id, "2.1");
  85  |     expect(acked.acknowledged_at).not.toBeNull();
  86  |     expect(acked.acknowledged_by).not.toBeNull();
  87  | 
  88  |     // --- Alert is now acknowledged; no longer in unacked list ---
  89  |     const alertsAfter = await listCriticalAlerts(labTechCtx);
  90  |     const unacked = alertsAfter.filter(
  91  |       (a) => a.order_id === labOrderId && a.acknowledged_at === null,
  92  |     );
  93  |     expect(unacked.length).toBe(0);
  94  | 
  95  |     // --- With the read-back done, a second person releases the report:
  96  |     // a critical result is never verified by whoever entered it ---
  97  |     await verifyLabResults(labTechCtx, labOrderId, { expectStatus: 400 });
  98  |     await verifyLabResults(await getAuthContextFromCookies(request), labOrderId);
  99  |   });
  100 | 
  101 |   test("routine result releases without critical alert", async ({ request }) => {
  102 |     const doctorCtx = await loginAsRoleApi(request, "doctor");
  103 |     const labTechCtx = await loginAsRoleApi(request, "lab_technician");
  104 | 
  105 |     const patient = await createPatientApi(doctorCtx);
  106 |     const opdDept = await getOpdDept(doctorCtx);
  107 |     const labTest = await getFirstLabTest(doctorCtx);
  108 | 
  109 |     const encounterId = await createEncounter(doctorCtx, patient.id, {
  110 |       departmentId: opdDept.id,
  111 |     });
  112 | 
  113 |     const labOrderId = await createLabOrder(doctorCtx, {
  114 |       encounterId,
  115 |       patientId: patient.id,
  116 |       priority: "routine",
  117 |     });
  118 | 
  119 |     await collectLabSample(labTechCtx, labOrderId, patient.uhid);
  120 |     await processLabOrder(labTechCtx, labOrderId);
  121 |     await addLabResults(labTechCtx, labOrderId, [
  122 |       { parameter_name: labTest.name, value: "4.2", unit: "mEq/L", flag: "normal" },
  123 |     ]);
  124 |     await completeLabOrder(labTechCtx, labOrderId);
  125 |     await verifyLabResults(labTechCtx, labOrderId);
  126 | 
  127 |     // No critical alert should have been created for this order
  128 |     const alerts = await listCriticalAlerts(labTechCtx);
  129 |     const critAlert = alerts.find((a) => a.order_id === labOrderId);
  130 |     expect(critAlert).toBeUndefined();
  131 |   });
  132 | });
  133 | 
```