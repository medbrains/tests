# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/golden-patient-journey.spec.ts >> Golden patient journey >> OPD to discharge closes billing and seals MRD
- Location: e2e/scenarios/golden-patient-journey.spec.ts:51:3

# Error details

```
Error: expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 5

- Array []
+ Array [
+   "401 /api/auth/me",
+   "401 /api/auth/me",
+   "401 /api/auth/refresh",
+ ]
```

# Page snapshot

```yaml
- generic [ref=f1e3]:
  - banner [ref=f1e4]:
    - generic [ref=f1e5]:
      - paragraph [ref=f1e9] [cursor=pointer]: MedBrains HMS
      - generic [ref=f1e10]:
        - separator [ref=f1e11]
        - button "Search... ⌘K" [ref=f1e12] [cursor=pointer]:
          - generic [ref=f1e13]:
            - paragraph [ref=f1e19]: Search...
            - generic [ref=f1e20]: ⌘K
        - button "Help" [ref=f1e21] [cursor=pointer]
        - button "Notes" [ref=f1e26] [cursor=pointer]
        - button "Notifications" [ref=f1e32] [cursor=pointer]
        - generic [ref=f1e37] [cursor=pointer]:
          - checkbox "Switch to dark mode"
        - button "Language" [ref=f1e48] [cursor=pointer]
        - separator [ref=f1e56]
        - generic [ref=f1e57] [cursor=pointer]:
          - generic [ref=f1e58]: E
          - generic [ref=f1e60]:
            - paragraph [ref=f1e61]: E2E Super Admin my46hf3c
            - paragraph [ref=f1e62]: super admin
  - navigation [ref=f1e63]:
    - generic [ref=f1e66]:
      - generic [ref=f1e67]:
        - heading "Patient Registration" [level=2] [ref=f1e75]
        - link "All apps" [ref=f1e76] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e84]
      - generic [ref=f1e85]:
        - link [ref=f1e86] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e89]: Pt
          - generic [ref=f1e90]: Patients
          - button "Add to favourites" [ref=f1e92]
        - link [ref=f1e96] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e99]: TB
          - generic [ref=f1e100]: Token Board
          - button "Add to favourites" [ref=f1e102]
        - link [ref=f1e106] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e109]: TC
          - generic [ref=f1e110]: Token Console
          - button "Add to favourites" [ref=f1e112]
        - link [ref=f1e116] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e119]: Imm
          - generic [ref=f1e120]: Immunisation clinic
          - button "Add to favourites" [ref=f1e122]
        - link [ref=f1e126] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e129]: FO
          - generic [ref=f1e130]: Front Office
          - button "Add to favourites" [ref=f1e132]
        - link [ref=f1e136] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e139]: Cns
          - generic [ref=f1e140]: Consent Management
          - button "Add to favourites" [ref=f1e142]
        - link [ref=f1e146] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e152]: Queues
          - button "Add to favourites" [ref=f1e154]
        - link [ref=f1e158] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e164]: Import history
          - button "Add to favourites" [ref=f1e166]
    - generic [ref=f1e170]:
      - separator
      - button "Collapse" [ref=f1e172] [cursor=pointer]:
        - paragraph [ref=f1e177]: Collapse
      - paragraph [ref=f1e179]: v3.36.1 · fb4193d · Dec 26, 2026
  - main [ref=f1e180]:
    - navigation "Breadcrumb" [ref=f1e182]:
      - list [ref=f1e183]:
        - listitem [ref=f1e184]:
          - link "Patients" [ref=f1e185] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e186]: /
        - listitem [ref=f1e187]:
          - generic [ref=f1e188]: Golden1798276200157 Journey · UHID-00012
    - generic [ref=f1e190]:
      - generic [aria-hidden]:
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
        - generic: E2E Super Admin my46hf3c · 12/26/26, 9:10 AM
      - generic [ref=f1e192]:
        - generic [ref=f1e194]:
          - generic [ref=f1e195]:
            - generic [aria-hidden] [ref=f1e196]: Pt
            - heading "Golden1798276200157 Journey" [level=1] [ref=f1e198]
          - generic [ref=f1e200]:
            - button "Print" [ref=f1e201] [cursor=pointer]
            - button "Patient Ledger" [ref=f1e209] [cursor=pointer]
            - button "Patient Directory" [ref=f1e215] [cursor=pointer]
        - region "Safety alerts" [ref=f1e218]:
          - generic [ref=f1e219]: Allergy status not asked
        - generic [ref=f1e226]:
          - generic [ref=f1e228]:
            - generic [ref=f1e230]:
              - generic [ref=f1e231]:
                - button "Patient" [ref=f1e233] [cursor=pointer]
                - button "OPD" [ref=f1e241] [cursor=pointer]
                - button "IPD" [ref=f1e250] [cursor=pointer]
                - button "ER" [ref=f1e259] [cursor=pointer]
                - button "Camp" [ref=f1e267] [cursor=pointer]
                - generic [ref=f1e274]:
                  - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e275]': Context needed
                  - button "Lab" [disabled] [ref=f1e278]
                - generic [ref=f1e284]:
                  - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e285]': Context needed
                  - button "Radiology" [disabled] [ref=f1e288]
                - generic [ref=f1e296]:
                  - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e297]': Waiting on event
                  - button "Pharmacy" [disabled] [ref=f1e300]
                - button "Billing" [ref=f1e308] [cursor=pointer]
              - generic [ref=f1e315]:
                - button "Actions" [ref=f1e316] [cursor=pointer]
                - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e322]': 6/9 ready
            - generic [ref=f1e326]:
              - generic [ref=f1e327]:
                - generic [ref=f1e328]: General
                - generic [ref=f1e330]: Self Pay
              - generic [ref=f1e332]:
                - generic [ref=f1e333]: UHID UHID-00012
                - generic [ref=f1e335]: Male
                - generic [ref=f1e337]: 41y
                - generic [ref=f1e339]: "9876200311"
            - generic [ref=f1e341]:
              - tablist [ref=f1e342]:
                - tab "Overview" [selected] [ref=f1e343] [cursor=pointer]
                - tab "Allergies" [ref=f1e349] [cursor=pointer]
                - tab "Immunisations" [ref=f1e354] [cursor=pointer]
                - tab "Timeline" [ref=f1e365] [cursor=pointer]
                - tab "Visits" [ref=f1e374] [cursor=pointer]
              - button "More (12)" [ref=f1e382] [cursor=pointer]
          - tabpanel "Overview" [ref=f1e392]:
            - generic [ref=f1e393]:
              - generic [ref=f1e394]:
                - generic [ref=f1e395]:
                  - generic [ref=f1e396]:
                    - heading "Recent Visits & Active Care" [level=5] [ref=f1e401]
                    - generic [ref=f1e402]: 0 encounters
                  - paragraph [ref=f1e404]: No visits recorded yet.
                - generic [ref=f1e405]:
                  - heading "Latest Vitals" [level=5] [ref=f1e411]
                  - paragraph [ref=f1e412]: No vitals recorded yet.
              - generic [ref=f1e413]:
                - generic [ref=f1e414]:
                  - heading "Demographics" [level=5] [ref=f1e415]
                  - generic [ref=f1e416]:
                    - generic [ref=f1e417]:
                      - paragraph [ref=f1e418]: UHID
                      - paragraph [ref=f1e419]: UHID-00012
                    - generic [ref=f1e420]:
                      - paragraph [ref=f1e421]: Name
                      - paragraph [ref=f1e422]: Golden1798276200157 Journey
                    - generic [ref=f1e423]:
                      - paragraph [ref=f1e424]: Gender
                      - paragraph [ref=f1e425]: Male
                    - generic [ref=f1e426]:
                      - paragraph [ref=f1e427]: Date of Birth
                      - paragraph [ref=f1e428]: 15 Jun 1985 (41y)
                    - generic [ref=f1e429]:
                      - paragraph [ref=f1e430]: Blood Group
                      - paragraph [ref=f1e431]: —
                    - generic [ref=f1e432]:
                      - paragraph [ref=f1e433]: Marital Status
                      - paragraph [ref=f1e434]: "-"
                    - generic [ref=f1e435]:
                      - paragraph [ref=f1e436]: Phone
                      - paragraph [ref=f1e437]: "9876200311"
                    - generic [ref=f1e438]:
                      - paragraph [ref=f1e439]: Email
                      - paragraph [ref=f1e440]: —
                    - generic [ref=f1e441]:
                      - paragraph [ref=f1e442]: Category
                      - paragraph [ref=f1e443]: General
                    - generic [ref=f1e444]:
                      - paragraph [ref=f1e445]: Financial Class
                      - paragraph [ref=f1e446]: Self Pay
                - generic [ref=f1e447]:
                  - generic [ref=f1e448]:
                    - heading "Visit Summary" [level=5] [ref=f1e449]
                    - generic [ref=f1e450]:
                      - generic [ref=f1e451]:
                        - paragraph [ref=f1e452]: Total Visits
                        - paragraph [ref=f1e453]: "0"
                      - generic [ref=f1e454]:
                        - paragraph [ref=f1e455]: Last Visit
                        - paragraph [ref=f1e456]: "-"
                      - generic [ref=f1e457]:
                        - paragraph [ref=f1e458]: Registration
                        - paragraph [ref=f1e459]: new
                      - generic [ref=f1e460]:
                        - paragraph [ref=f1e461]: Registered
                        - paragraph [ref=f1e462]: 26 Dec 2026
                  - generic [ref=f1e463]:
                    - heading "Messaging consent" [level=5] [ref=f1e464]
                    - generic [ref=f1e465]:
                      - generic [ref=f1e466]:
                        - generic [ref=f1e467]:
                          - paragraph [ref=f1e468]: Hospital updates on WhatsApp
                          - paragraph [ref=f1e469]: Never asked
                        - generic [ref=f1e471]:
                          - switch "Hospital updates on WhatsApp" [ref=f1e472]
                          - generic [aria-hidden] [ref=f1e473] [cursor=pointer]
                      - generic [ref=f1e476]:
                        - generic [ref=f1e477]:
                          - paragraph [ref=f1e478]: Hospital updates by email
                          - paragraph [ref=f1e479]: No email address on file
                        - switch "Hospital updates by email" [disabled] [ref=f1e482]
                      - generic [ref=f1e486]:
                        - generic [ref=f1e487]:
                          - paragraph [ref=f1e488]: Optional texts, such as “your token is called”
                          - paragraph [ref=f1e489]: Allowed — never withdrawn
                        - generic [ref=f1e491]:
                          - switch "Optional texts, such as “your token is called”" [checked] [ref=f1e492]
                          - generic [aria-hidden] [ref=f1e493] [cursor=pointer]
                      - paragraph [ref=f1e496]: Texts about registration and the visit itself need no agreement.
                  - generic [ref=f1e497]:
                    - generic [ref=f1e498]:
                      - heading "Privacy consent (DPDP)" [level=5] [ref=f1e499]
                      - button "Record notice" [ref=f1e500] [cursor=pointer]
                    - paragraph [ref=f1e503]: The privacy notice has not been recorded for this patient.
                  - generic [ref=f1e504]:
                    - generic [ref=f1e505]:
                      - heading "Privacy requests (DPDP)" [level=5] [ref=f1e506]
                      - generic [ref=f1e507]:
                        - button "What we hold" [ref=f1e508] [cursor=pointer]
                        - button "New request" [ref=f1e511] [cursor=pointer]
                    - paragraph [ref=f1e514]: No privacy requests.
                  - generic [ref=f1e515]:
                    - generic [ref=f1e516]:
                      - heading "Came through" [level=5] [ref=f1e517]
                      - button "Change campaign" [ref=f1e518] [cursor=pointer]
                    - generic [ref=f1e521]:
                      - paragraph [ref=f1e522]: "Source: Not recorded"
                      - paragraph [ref=f1e523]: No campaign recorded
```

# Test source

```ts
  87  |       "GET",
  88  |       `/api/patients/${patient.id}/context`,
  89  |     );
  90  |     expect(context.uhid).toBeTruthy();
  91  |     expect(context.full_name).toContain("Golden");
  92  | 
  93  |     await navigateTo(page, `/patients/${patient.id}`);
  94  |     await expect(page.getByText(patient.uhid).first()).toBeVisible({
  95  |       timeout: 15_000,
  96  |     });
  97  |     // A new patient's record opens on its safety strip, which says allergies were never asked.
  98  |     await expect(page.getByRole("region", { name: "Safety alerts" })).toContainText(
  99  |       "Allergy status not asked",
  100 |     );
  101 | 
  102 |     const encounterId = await createEncounter(ctx, patient.id);
  103 |     await createConsultation(ctx, encounterId, {
  104 |       chief_complaint: "Golden journey fever review",
  105 |       history: "No red flags",
  106 |       examination: "Stable",
  107 |       plan: "Lab, medication, review, then admit for observation",
  108 |     });
  109 | 
  110 |     const labOrderId = await createLabOrder(ctx, {
  111 |       patientId: patient.id,
  112 |       encounterId,
  113 |     });
  114 |     expect(labOrderId).toBeTruthy();
  115 | 
  116 |     const prescriptionId = await createPrescription(ctx, encounterId);
  117 |     const pharmacyOrder = await createPharmacyOrder(ctx, {
  118 |       patientId: patient.id,
  119 |       prescriptionId,
  120 |       encounterId,
  121 |       quantity: 10,
  122 |     });
  123 |     await dispensePharmacyOrder(ctx, pharmacyOrder.id);
  124 | 
  125 |     const invoiceId = await createInvoice(ctx, {
  126 |       patientId: patient.id,
  127 |       encounterId,
  128 |     });
  129 |     expect(invoiceId).toBeTruthy();
  130 | 
  131 |     const invoiceList = await api<{
  132 |       invoices: Array<{ id: string; status: string }>;
  133 |     }>(
  134 |       ctx,
  135 |       "GET",
  136 |       `/api/billing/invoices?patient_id=${patient.id}&per_page=50`,
  137 |     );
  138 |     const invoiceDetails = await Promise.all(
  139 |       invoiceList.invoices.map((invoice) =>
  140 |         api<InvoiceDetail>(ctx, "GET", `/api/billing/invoices/${invoice.id}`),
  141 |       ),
  142 |     );
  143 |     const chargeInvoice = invoiceDetails.find((detail) =>
  144 |       detail.items.some((item) => item.source === "pharmacy"),
  145 |     );
  146 |     expect(chargeInvoice, "pharmacy dispense should auto-capture a charge").toBeTruthy();
  147 |     expect(chargeInvoice?.items.length ?? 0).toBeGreaterThan(0);
  148 | 
  149 |     const issuedInvoice =
  150 |       chargeInvoice?.invoice.status === "draft"
  151 |         ? await issueInvoice(ctx, chargeInvoice.invoice.id)
  152 |         : chargeInvoice?.invoice;
  153 |     expect(issuedInvoice?.status).toBe("issued");
  154 | 
  155 |     const admissionId = await admitToIpd(ctx, { patientId: patient.id });
  156 |     expect(admissionId).toBeTruthy();
  157 |     const transferredBedId = await transferAdmissionBedIfAvailable(ctx, admissionId);
  158 |     if (transferredBedId) expect(transferredBedId).toBeTruthy();
  159 | 
  160 |     const mrdRecord = await createMrdRecord(ctx, patient.id);
  161 |     expect(mrdRecord.status.toLowerCase()).toBe("active");
  162 | 
  163 |     const ordered = await markDischargeStep(ctx, admissionId, "discharge_ordered");
  164 |     expect(ordered.discharge_ordered_at).toBeTruthy();
  165 |     const billClosed = await markDischargeStep(ctx, admissionId, "bill_closed");
  166 |     expect(billClosed.bill_closed_at).toBeTruthy();
  167 |     const rxDispensed = await markDischargeStep(ctx, admissionId, "rx_dispensed");
  168 |     expect(rxDispensed.rx_dispensed_at).toBeTruthy();
  169 |     const counseled = await markDischargeStep(ctx, admissionId, "counseling_done", {
  170 |       counseling_topics: ["Medication timing", "Danger signs", "Follow-up"],
  171 |     });
  172 |     expect(counseled.counseling_done_at).toBeTruthy();
  173 |     const cardPrinted = await markDischargeStep(ctx, admissionId, "card_printed");
  174 |     expect(cardPrinted.card_printed_at).toBeTruthy();
  175 |     const bedReleased = await markDischargeStep(ctx, admissionId, "bed_released");
  176 |     expect(bedReleased.bed_released_at).toBeTruthy();
  177 | 
  178 |     await dischargeAdmission(ctx, admissionId);
  179 |     const completed = await markDischargeStep(ctx, admissionId, "completed", {
  180 |       notes: "E2E golden journey completed",
  181 |     });
  182 |     expect(completed.completed_at).toBeTruthy();
  183 | 
  184 |     const sealedMrd = await archiveMrdRecord(ctx, mrdRecord.id);
  185 |     expect(sealedMrd.status.toLowerCase()).toBe("archived");
  186 | 
> 187 |     expect(failedUiApiCalls).toEqual([]);
      |                              ^ Error: expect(received).toEqual(expected) // deep equality
  188 |     expect(pageErrors).toEqual([]);
  189 |     expect(consoleErrors).toEqual([]);
  190 |   });
  191 | });
  192 | 
```