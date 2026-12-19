# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: linkages/bed-lifecycle.spec.ts >> A bed follows the admission through transfer and discharge >> occupied → transferred → released, with a turnaround entry per release
- Location: e2e/linkages/bed-lifecycle.spec.ts:32:3

# Error details

```
Error: expect(received).not.toContain(expected) // indexOf

Expected value: not "9fc3c312-0ada-4efe-b1f8-0b86b391d587"
Received array:     ["73730f81-3db6-400c-b3ca-8a56e6802bfa", "9fc3c312-0ada-4efe-b1f8-0b86b391d587", "24654f3f-c615-4990-af70-3637de4f2f97", "70e0ede7-39ae-4b9d-8814-0421c7827a1a", "cfb75069-8665-4d34-b090-b8b79d39a5bc", "1a63c6f1-5ecd-46c5-97c7-3ea84ab9962d", "1bd9e00e-3314-4c5c-98dd-f03d55bc3688", "0e888293-eb74-48cc-b576-b4e1054482d2", "1ccc6b9a-6935-4f2a-b1a1-f13ec40d6855", "ce27d4f5-4838-467c-90d4-a0cbc28863aa", "4a68d6b5-90be-4892-80f3-47c834fbcbb9", "1180b59e-5279-4dcc-b619-371551dce804", "77c4827a-a495-453d-a458-5ca6504b51b8", "cb106c76-342b-462d-ad07-e715de786548", "2ca0f8c3-bf12-46b4-ac7d-23a24ffc5abc", "7ed4db69-f2c5-4011-820d-c01adddf55b0", "5e78c026-1fe2-4384-bf8a-685e39c9e0ae", "e1b9807d-c177-48cb-b465-ac64113b9db6", "8231847d-b870-4c39-9365-49147322c859", "e9a96654-a09f-447a-8a85-771cd5b73035", "42f65e8b-3810-4198-b53f-32f67d2d819a", "1c2ac768-93c3-4161-989a-969a1d8ff170", "2e9b33f4-fcc2-44cb-86a1-b1890bfc63b7", "e9000272-0eb3-4cc6-8d78-90a5d1c4b773", "9b68dfa6-2e62-4877-b534-f46a12dc76fc", "24a2559c-4900-468e-ad74-4b8d6060cb1c", "205cb994-b6fb-4965-9104-8af2d8fe20f2", "b2f904b3-c3d6-49cd-8a64-f5aacf477d55", "e4b8a136-eb3e-4655-b3f7-d09463965716", "259691bb-642e-49c1-928f-f9cdfb6fe1a4"]
```

# Test source

```ts
  1  | /**
  2  |  * Bed lifecycle — admit, transfer, discharge, turnaround.
  3  |  *
  4  |  * A bed is a location row with one bed_states row. Admission takes it
  5  |  * (occupied, and gone from the available list), a transfer hands the old
  6  |  * bed to housekeeping (vacant_dirty) and takes the new one, discharge hands
  7  |  * the last bed over the same way. Every release writes a turnaround entry;
  8  |  * completing it stamps ready_at, and only a status change to vacant_clean
  9  |  * puts the bed back in the available list.
  10 |  *
  11 |  * The negatives are what keep two patients out of one bed: a second
  12 |  * admission into an occupied bed and a transfer onto the bed already held
  13 |  * are both refused.
  14 |  */
  15 | 
  16 | import { expect, test } from "@playwright/test";
  17 | import { api, getAuthContextFromCookies } from "../helpers/api";
  18 | import { freshWardBeds,
  19 |   admitToIpd,
  20 |   completeBedTurnaround,
  21 |   createPatientApi,
  22 |   dischargeAdmission,
  23 |   getBedDashboardBeds,
  24 |   listAvailableBeds,
  25 |   listBedTurnaround,
  26 |   setBedStatus,
  27 |   transferAdmissionBed,
  28 | } from "../helpers/journey-steps";
  29 | import { getIpdDept } from "../helpers/seed-resolvers";
  30 | 
  31 | test.describe("A bed follows the admission through transfer and discharge", () => {
  32 |   test("occupied → transferred → released, with a turnaround entry per release", async ({ request }) => {
  33 |     const admin = await getAuthContextFromCookies(request);
  34 |     const [bedA, bedB] = await freshWardBeds(admin, 2);
  35 |     if (!bedA || !bedB) throw new Error("two beds of this run's own");
  36 |     const patient = await createPatientApi(admin);
  37 | 
  38 |     const admissionId = await admitToIpd(admin, { patientId: patient.id, bedId: bedA.bed_id });
  39 | 
  40 |     const bedRow = async (bedId: string) => {
  41 |       const row = (await getBedDashboardBeds(admin)).find((b) => b.bed_location_id === bedId);
  42 |       expect(row, `dashboard row for ${bedId}`).toBeDefined();
  43 |       return row as NonNullable<typeof row>;
  44 |     };
  45 | 
  46 |     expect(await bedRow(bedA.bed_id)).toMatchObject({ bed_status: "occupied", admission_id: admissionId });
  47 |     expect((await listAvailableBeds(admin)).map((b) => b.bed_id)).not.toContain(bedA.bed_id);
  48 | 
  49 |     // Negative: nobody else gets that bed.
  50 |     const second = await createPatientApi(admin);
  51 |     await api(
  52 |       admin,
  53 |       "POST",
  54 |       "/api/ipd/admissions",
  55 |       { patient_id: second.id, department_id: (await getIpdDept(admin)).id, bed_id: bedA.bed_id },
  56 |       { expectStatus: 400 },
  57 |     );
  58 | 
  59 |     await transferAdmissionBed(admin, admissionId, bedB.bed_id, "Isolation required");
  60 |     expect(await bedRow(bedA.bed_id)).toMatchObject({ bed_status: "vacant_dirty", admission_id: null });
  61 |     expect(await bedRow(bedB.bed_id)).toMatchObject({ bed_status: "occupied", admission_id: admissionId });
  62 |     const afterTransfer = (await listBedTurnaround(admin)).find(
  63 |       (t) => t.bed_id === bedA.bed_id && t.admission_id === admissionId,
  64 |     );
  65 |     expect(afterTransfer, "the released bed is on housekeeping's list").toBeDefined();
  66 |     expect(afterTransfer?.ready_at).toBeNull();
  67 | 
  68 |     // Negative: a transfer onto the bed already held is refused.
  69 |     await transferAdmissionBed(admin, admissionId, bedB.bed_id, "Same bed", { expectStatus: 400 });
  70 | 
  71 |     await dischargeAdmission(admin, admissionId);
  72 |     const detail = await api<{ admission: { status: string; bed_id: string | null } }>(
  73 |       admin,
  74 |       "GET",
  75 |       `/api/ipd/admissions/${admissionId}`,
  76 |     );
  77 |     expect(detail.admission.status).toBe("discharged");
  78 |     expect(await bedRow(bedB.bed_id)).toMatchObject({ bed_status: "vacant_dirty", admission_id: null });
  79 | 
  80 |     const afterDischarge = (await listBedTurnaround(admin)).find(
  81 |       (t) => t.bed_id === bedB.bed_id && t.admission_id === admissionId,
  82 |     );
  83 |     expect(afterDischarge).toBeDefined();
  84 |     const done = await completeBedTurnaround(admin, (afterDischarge as { id: string }).id);
  85 |     expect(done.ready_at).not.toBeNull();
  86 |     expect(typeof done.turnaround_minutes).toBe("number");
  87 | 
  88 |     // Cleaning done is not the same as ready for the next patient: the bed
  89 |     // returns to the available list only when its status says vacant_clean.
> 90 |     expect((await listAvailableBeds(admin)).map((b) => b.bed_id)).not.toContain(bedB.bed_id);
     |                                                                       ^ Error: expect(received).not.toContain(expected) // indexOf
  91 |     await setBedStatus(admin, bedB.bed_id, "vacant_clean");
  92 |     await setBedStatus(admin, bedA.bed_id, "vacant_clean");
  93 |     expect((await listAvailableBeds(admin)).map((b) => b.bed_id)).toEqual(
  94 |       expect.arrayContaining([bedA.bed_id, bedB.bed_id]),
  95 |     );
  96 |   });
  97 | });
  98 | 
```