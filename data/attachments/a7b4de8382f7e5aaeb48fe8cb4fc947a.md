# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pharmacy-rx-journey.spec.ts >> a witness's password is guarded by their sign-in lockout
- Location: e2e/journeys/pharmacy-rx-journey.spec.ts:629:1

# Error details

```
Error: the right password confirms

expect(received).toBe(expected) // Object.is equality

Expected: 200
Received: 400
```

# Page snapshot

```yaml
- generic [ref=e3]:
  - banner [ref=e4]:
    - generic [ref=e5]:
      - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=e10]:
        - separator [ref=e11]
        - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
          - generic [ref=e13]:
            - paragraph [ref=e19]: Search...
            - generic [ref=e20]: ⌘K
        - button "Help" [ref=e21] [cursor=pointer]
        - button "Notes" [ref=e26] [cursor=pointer]
        - button "Notifications" [ref=e32] [cursor=pointer]
        - generic [ref=e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=e48] [cursor=pointer]
        - separator [ref=e56]
        - generic [ref=e57] [cursor=pointer]:
          - generic [ref=e58]: E
          - generic [ref=e60]:
            - paragraph [ref=e61]: E2E Super Admin mxm0uza8
            - paragraph [ref=e62]: super admin
  - main [ref=e63]:
    - generic [ref=e65]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - paragraph [ref=e70]: MedBrains Hospital OS
          - generic [ref=e71]:
            - paragraph [ref=e72]: Good afternoon, E2E Super Admin mxm0uza8
            - generic [ref=e73]: Super Admin
            - paragraph [ref=e75]: Sun, Dec 13, 2026
        - generic [ref=e76]:
          - textbox "Filter apps and favourites" [ref=e83]:
            - /placeholder: Filter apps & favourites...
          - button "Signature & passkeys" [ref=e84] [cursor=pointer]
      - region "Waiting for you" [ref=e90]:
        - generic [ref=e91]:
          - heading "Waiting for you" [level=1] [ref=e93]
          - paragraph [ref=e94]: Across your apps · updated a moment ago
        - link [ref=e98] [cursor=pointer]:
          - /url: /opd
          - paragraph [ref=e100]: "1"
          - generic [ref=e107]:
            - paragraph [ref=e109]: OPD queue
            - paragraph [ref=e114]: Longest wait 0 min
      - region "Favourites" [ref=e115]:
        - generic [ref=e117]:
          - heading "Favourites" [level=2] [ref=e118]
          - paragraph [ref=e119]: Yours alone. Star any screen to pin it here; a screen you lose access to drops out.
        - paragraph [ref=e120]: Star a screen in the side panel to keep it here.
      - region "Your apps" [ref=e121]:
        - generic [ref=e122]:
          - heading "Your apps" [level=2] [ref=e124]
          - generic [ref=e125]:
            - button "All" [ref=e126] [cursor=pointer]
            - button "Clinical" [ref=e129] [cursor=pointer]
            - button "Diagnostics" [ref=e132] [cursor=pointer]
            - button "Operations" [ref=e135] [cursor=pointer]
        - generic [ref=e138]:
          - link [ref=e140] [cursor=pointer]:
            - /url: /patients
            - paragraph [ref=e147]: Patient Registration
          - link [ref=e149] [cursor=pointer]:
            - /url: /my-earnings
            - paragraph [ref=e155]: Billing & Finance
          - link [ref=e157] [cursor=pointer]:
            - /url: /opd
            - paragraph [ref=e163]: OPD / Outpatient
          - link [ref=e165] [cursor=pointer]:
            - /url: /ipd
            - paragraph [ref=e171]: IPD / Inpatient
          - link [ref=e173] [cursor=pointer]:
            - /url: /lab
            - paragraph [ref=e177]: Laboratory (LIS)
          - link [ref=e179] [cursor=pointer]:
            - /url: /pharmacy
            - paragraph [ref=e184]: Pharmacy
          - link [ref=e186] [cursor=pointer]:
            - /url: /ot
            - paragraph [ref=e193]: Operation Theatre
          - link [ref=e195] [cursor=pointer]:
            - /url: /emergency
            - paragraph [ref=e201]: Emergency / Casualty
          - link [ref=e203] [cursor=pointer]:
            - /url: /nurse
            - paragraph [ref=e209]: Nursing Station
          - link [ref=e211] [cursor=pointer]:
            - /url: /lms
            - paragraph [ref=e216]: Human Resources
          - link [ref=e218] [cursor=pointer]:
            - /url: /materials
            - paragraph [ref=e224]: Inventory & Stores
          - link [ref=e226] [cursor=pointer]:
            - /url: /reports
            - paragraph [ref=e234]: Reports & Analytics
          - link [ref=e236] [cursor=pointer]:
            - /url: /specialty/maternity
            - paragraph [ref=e244]: Maternity
          - link [ref=e246] [cursor=pointer]:
            - /url: /specialty/ophthalmology
            - paragraph [ref=e251]: Ophthalmology
          - link [ref=e253] [cursor=pointer]:
            - /url: /specialty/dental
            - paragraph [ref=e258]: Dental
          - link [ref=e260] [cursor=pointer]:
            - /url: /specialty/cath-lab
            - paragraph [ref=e265]: Cath Lab
          - link [ref=e267] [cursor=pointer]:
            - /url: /specialty/endoscopy
            - paragraph [ref=e274]: Endoscopy
          - link [ref=e276] [cursor=pointer]:
            - /url: /specialty/psychiatry
            - paragraph [ref=e285]: Psychiatry
          - link [ref=e287] [cursor=pointer]:
            - /url: /specialty/palliative
            - paragraph [ref=e294]: Palliative Care
          - link [ref=e296] [cursor=pointer]:
            - /url: /specialty/pmr
            - paragraph [ref=e303]: Physical Medicine & Rehabilitation
          - link [ref=e305] [cursor=pointer]:
            - /url: /specialty/other
            - paragraph [ref=e311]: Other Specialties
          - link [ref=e313] [cursor=pointer]:
            - /url: /admin/documents
            - paragraph [ref=e318]: Admin
        - paragraph [ref=e319]: Only the apps your roles allow. Apps you cannot open are left out, never greyed.
```

# Test source

```ts
  579 |       items: [{ catalog_item_id: drug.id, drug_name: drug.name, quantity: 1, unit_price: 10 }],
  580 |     },
  581 |   });
  582 |   expect(borrowed.status()).toBe(400);
  583 |   expect(await borrowed.text()).toContain("prescription does not belong to this patient");
  584 | });
  585 | 
  586 | test("a prescription in the Rx queue opens the dispensing view and an order, never the visit", async ({
  587 |   hospital,
  588 |   request,
  589 | }) => {
  590 |   test.setTimeout(240_000);
  591 |   const drug = await addDrug(hospital.admin, { generic: "Pantoprazole", schedule: "H" });
  592 |   await receiveBatch(hospital.admin, drug, { number: `QUEUE-${stamp()}`, expiry: inDays(300), quantity: 30 });
  593 |   const rx = await prescribe(hospital, request, { lines: [{ drug, quantity: 6 }], allergy: "Aspirin" });
  594 |   const pharmacist = await newPharmacist(hospital, "Queue Pharmacist");
  595 |   const ctx = await signIn(request, pharmacist.username, pharmacist.password);
  596 |   const get = (path: string) =>
  597 |     ctx.request.get(`${E2E_BACKEND_URL}${path}`, { headers: { Cookie: ctx.cookieHeader } });
  598 | 
  599 |   // The prescription is waiting in the queue, nothing dispensed yet: what
  600 |   // dispensing needs is open, and an order can be raised for the patient.
  601 |   const view = await get(`/api/pharmacy/patients/${rx.patientId}/dispense-context`);
  602 |   expect(view.status(), "the queue opens the dispensing view").toBe(200);
  603 |   expect(JSON.stringify(await view.json())).toContain("Aspirin");
  604 |   const order = await ctx.request.post(`${E2E_BACKEND_URL}/api/pharmacy/orders`, {
  605 |     headers: { Cookie: ctx.cookieHeader, "x-csrf-token": ctx.csrfToken },
  606 |     data: {
  607 |       patient_id: rx.patientId,
  608 |       prescription_id: rx.prescriptionId,
  609 |       items: [{ catalog_item_id: drug.id, drug_name: drug.name, quantity: 6, unit_price: 10 }],
  610 |     },
  611 |   });
  612 |   expect(order.status(), "the queue lets the pharmacist raise the order").toBeLessThan(300);
  613 | 
  614 |   // The visit was not handed to the pharmacy: record, notes, diagnoses and
  615 |   // documents stay closed, before and after the order.
  616 |   for (const path of [
  617 |     `/api/patients/${rx.patientId}`,
  618 |     `/api/patients/${rx.patientId}/context`,
  619 |     `/api/patients/${rx.patientId}/documents`,
  620 |     `/api/encounters/${rx.encounterId}/clinical-notes`,
  621 |     `/api/opd/encounters/${rx.encounterId}/diagnoses`,
  622 |     `/api/opd/encounters/${rx.encounterId}/consultation`,
  623 |   ]) {
  624 |     const refused = await get(path);
  625 |     expect([403, 404], `${path} stays closed to the pharmacy`).toContain(refused.status());
  626 |   }
  627 | });
  628 | 
  629 | test("a witness's password is guarded by their sign-in lockout", async ({ hospital, request }) => {
  630 |   test.setTimeout(300_000);
  631 |   const pethidine = await addDrug(hospital.admin, { generic: "Pethidine", schedule: "X", controlled: true });
  632 |   await receiveBatch(hospital.admin, pethidine, { number: `LOCK-${stamp()}`, expiry: inDays(300), quantity: 20 });
  633 |   // Two patients: a second controlled-drug order for one patient needs its own reason.
  634 |   const rxs = [
  635 |     await prescribe(hospital, request, { lines: [{ drug: pethidine, quantity: 2 }], scheduleX: true }),
  636 |     await prescribe(hospital, request, { lines: [{ drug: pethidine, quantity: 2 }], scheduleX: true }),
  637 |   ];
  638 |   const staff = await Promise.all(
  639 |     ["Lockout A", "Lockout B", "Lockout C", `Lockout Witness ${stamp()}`].map((n) => newPharmacist(hospital, n)),
  640 |   );
  641 |   await Promise.all(staff.map((p) => p.page.context().close()));
  642 |   const [first, second, third, witness] = staff;
  643 |   const newOrder = async (rx: Prescribed) =>
  644 |     (
  645 |       await api<{ order: { id: string } }>(hospital.admin, "POST", "/api/pharmacy/orders", {
  646 |         patient_id: rx.patientId,
  647 |         prescription_id: rx.prescriptionId,
  648 |         items: [{ catalog_item_id: pethidine.id, drug_name: pethidine.name, quantity: 2, unit_price: 10 }],
  649 |         safety_override_reason: "Post-operative pain; NDPS register to be signed",
  650 |       })
  651 |     ).order.id;
  652 |   /** Dispense `orderId` as `who`, naming the witness with `password`. */
  653 |   const dispenseAs = async (who: { username: string; password: string }) => {
  654 |     const ctx = await signIn(request, who.username, who.password);
  655 |     return (orderId: string, password: string) =>
  656 |       ctx.request.put(`${E2E_BACKEND_URL}/api/pharmacy/orders/${orderId}/dispense`, {
  657 |         headers: { Cookie: ctx.cookieHeader, "x-csrf-token": ctx.csrfToken },
  658 |         data: {
  659 |           witnessed_by: witness.id,
  660 |           witness_password: password,
  661 |           unpaid_override_reason: "Paying at the main billing counter",
  662 |         },
  663 |       });
  664 |   };
  665 |   const [one, two] = [await newOrder(rxs[0]), await newOrder(rxs[1])];
  666 |   const [byFirst, bySecond, byThird] = [
  667 |     await dispenseAs(first),
  668 |     await dispenseAs(second),
  669 |     await dispenseAs(third),
  670 |   ];
  671 | 
  672 |   // Four wrong, then the witness types it right: the dispense goes, and the
  673 |   // count is cleared.
  674 |   for (let i = 0; i < 4; i += 1) {
  675 |     const wrong = await byFirst(one, `wrong-${i}`);
  676 |     expect(wrong.status()).toBe(400);
  677 |     expect(await wrong.text()).toContain("not the witness's password");
  678 |   }
> 679 |   expect((await byFirst(one, witness.password)).status(), "the right password confirms").toBe(200);
      |                                                                                          ^ Error: the right password confirms
  680 | 
  681 |   // Cleared: five more wrong guesses are each just wrong (had the four
  682 |   // counted, the account would lock on the second of these).
  683 |   for (let i = 0; i < 5; i += 1) {
  684 |     const wrong = await bySecond(two, `guess-${i}`);
  685 |     expect(wrong.status()).toBe(400);
  686 |     expect(await wrong.text(), `guess ${i + 1} is only wrong`).toContain("not the witness's password");
  687 |   }
  688 |   // The same dispenser is now held to five failures in fifteen minutes.
  689 |   expect((await bySecond(two, "guess-5")).status(), "per-dispenser limit").toBe(429);
  690 | 
  691 |   // The sixth wrong guess finds the witness locked, and so does the right password.
  692 |   const sixth = await byThird(two, "guess-6");
  693 |   expect(sixth.status()).toBe(400);
  694 |   expect(await sixth.text()).toContain("locked");
  695 |   const rightButLocked = await byThird(two, witness.password);
  696 |   expect(rightButLocked.status(), "a locked witness is refused with the right password").toBe(400);
  697 |   expect(await rightButLocked.text()).toContain("locked");
  698 |   // It is their sign-in lockout: the witness cannot sign in either.
  699 |   const signInLocked = await request.post(`${E2E_BACKEND_URL}/api/auth/login`, {
  700 |     headers: ownClientHeaders(),
  701 |     data: { username: witness.username, password: witness.password },
  702 |   });
  703 |   expect(signInLocked.status(), "the witness's sign-in is locked").not.toBe(200);
  704 | });
  705 | 
  706 | /** An admitted patient, under a doctor, with a draft discharge summary listing one Schedule H drug. */
  707 | async function dischargeWithSummary(hospital: Hospital, request: APIRequestContext, listed: Drug) {
  708 |   const patient = await createPatientApi(hospital.admin);
  709 |   const [bed] = await freshWardBeds(hospital.admin, 1);
  710 |   const doctor = await hospital.colleague(await hospital.department("Rx Ward"));
  711 |   const admissionId = await admitToIpd(hospital.admin, {
  712 |     patientId: patient.id,
  713 |     bedId: bed?.bed_id,
  714 |     admittingDoctorId: doctor.id,
  715 |   });
  716 |   const base = `/api/ipd/admissions/${admissionId}/discharge-summary`;
  717 |   const summary = await api<{ id: string }>(hospital.admin, "POST", base, {
  718 |     final_diagnosis: "Community-acquired pneumonia",
  719 |     condition_at_discharge: "Stable",
  720 |     course_in_hospital: "IV antibiotics, switched to oral",
  721 |     follow_up_instructions: "Review in 1 week",
  722 |     medications_on_discharge: [{ drug_name: listed.name, catalog_item_id: listed.id, quantity: 4 }],
  723 |   });
  724 |   /** Finalize as the admitting doctor, or as the administrator (no doctor profile). */
  725 |   const finalize = async (by: "doctor" | "admin") => {
  726 |     const ctx = by === "doctor" ? await signIn(request, doctor.username, doctor.password) : hospital.admin;
  727 |     await api(ctx, "POST", `${base}/finalize`, {});
  728 |   };
  729 |   return { patientId: patient.id, summaryId: summary.id, admissionId, doctorId: doctor.id, finalize };
  730 | }
  731 | 
  732 | /**
  733 |  * Sign the summary as `signerId`: the signature record the documents module
  734 |  * writes, set straight in the database (the e-sign flow needs a signing
  735 |  * credential the journey does not provision). Returns the record's id.
  736 |  */
  737 | function signSummary(hospital: Hospital, summaryId: string, signerId: string): string {
  738 |   return dbExec(
  739 |     `WITH s AS (INSERT INTO signed_records (tenant_id, record_type, record_id, signer_user_id, signer_role, payload_hash, signature_bytes, legal_class)
  740 |        VALUES (${sqlId(hospital.admin.tenantId)}, 'discharge_summary', ${sqlId(summaryId)}, ${sqlId(signerId)}, 'primary', '\\x00', '\\x00', 'clinical') RETURNING id),
  741 |      u AS (UPDATE ipd_discharge_summaries SET is_signed = true, signed_record_id = (SELECT id FROM s) WHERE id = ${sqlId(summaryId)})
  742 |      SELECT id FROM s`,
  743 |   );
  744 | }
  745 | 
  746 | /** Discharge medicines from `summaryId`, raised on the discharge desk's own route. */
  747 | async function dischargeOrder(hospital: Hospital, rx: { patientId: string; summaryId: string }, drug: Drug) {
  748 |   const order = await api<{ order: { id: string } }>(hospital.admin, "POST", "/api/pharmacy/discharge-dispensing", {
  749 |     patient_id: rx.patientId,
  750 |     discharge_summary_id: rx.summaryId,
  751 |     items: [{ catalog_item_id: drug.id, drug_name: drug.name, quantity: 2, unit_price: 8 }],
  752 |   });
  753 |   return order.order.id;
  754 | }
  755 | 
  756 | /**
  757 |  * Dispense an order as the administrator, unpaid with a reason. These patients
  758 |  * have no allergy recorded and none noted as asked, so the pharmacist
  759 |  * acknowledges that, as the dispense screen asks.
  760 |  */
  761 | function dispenseAsAdmin(hospital: Hospital, orderId: string) {
  762 |   return hospital.admin.request.put(`${E2E_BACKEND_URL}/api/pharmacy/orders/${orderId}/dispense`, {
  763 |     headers: { Cookie: hospital.admin.cookieHeader, "x-csrf-token": hospital.admin.csrfToken },
  764 |     data: { unpaid_override_reason: "Settled on the final IPD bill", allergy_status_acknowledged: true },
  765 |   });
  766 | }
  767 | 
  768 | /** The Schedule H gate refuses the dispense, and its reason contains `says`. */
  769 | async function expectGateRefusal(hospital: Hospital, orderId: string, check: { why: string; says: string }) {
  770 |   const refused = await dispenseAsAdmin(hospital, orderId);
  771 |   expect(refused.status(), check.why).toBe(400);
  772 |   expect(await refused.text()).toContain(check.says);
  773 | }
  774 | 
  775 | /** Refused because nothing on the order prescribes the drug for this patient. */
  776 | async function expectNoPrescription(hospital: Hospital, orderId: string, why: string) {
  777 |   await expectGateRefusal(hospital, orderId, { why, says: "no prescription for this patient" });
  778 | }
  779 | 
```