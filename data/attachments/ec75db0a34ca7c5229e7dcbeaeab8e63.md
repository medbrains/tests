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
            - paragraph [ref=f1e18]: Search...
            - generic [ref=f1e19]: ⌘K
        - button "Help" [ref=f1e20] [cursor=pointer]
        - button "Notes" [ref=f1e25] [cursor=pointer]
        - button "Notifications" [ref=f1e31] [cursor=pointer]
        - generic [ref=f1e36] [cursor=pointer]:
          - checkbox "Switch to light mode" [checked]
        - button "Language" [ref=f1e47] [cursor=pointer]
        - separator [ref=f1e55]
        - generic [ref=f1e56] [cursor=pointer]:
          - generic [ref=f1e57]: E
          - generic [ref=f1e59]:
            - paragraph [ref=f1e60]: E2E Super Admin mxd6h46d
            - paragraph [ref=f1e61]: super admin
  - navigation [ref=f1e62]:
    - generic [ref=f1e65]:
      - generic [ref=f1e66]:
        - heading "Patient Registration" [level=2] [ref=f1e74]
        - link "All apps" [ref=f1e75] [cursor=pointer]:
          - /url: /home
        - separator [ref=f1e83]
      - generic [ref=f1e84]:
        - link [ref=f1e85] [cursor=pointer]:
          - /url: /patients
          - generic [aria-hidden] [ref=f1e88]: Pt
          - generic [ref=f1e89]: Patients
          - button "Add to favourites" [ref=f1e91]
        - link [ref=f1e95] [cursor=pointer]:
          - /url: /token-board
          - generic [aria-hidden] [ref=f1e98]: TB
          - generic [ref=f1e99]: Token Board
          - button "Add to favourites" [ref=f1e101]
        - link [ref=f1e105] [cursor=pointer]:
          - /url: /token-console
          - generic [aria-hidden] [ref=f1e108]: TC
          - generic [ref=f1e109]: Token Console
          - button "Add to favourites" [ref=f1e111]
        - link [ref=f1e115] [cursor=pointer]:
          - /url: /immunization-clinic
          - generic [aria-hidden] [ref=f1e118]: Imm
          - generic [ref=f1e119]: Immunisation clinic
          - button "Add to favourites" [ref=f1e121]
        - link [ref=f1e125] [cursor=pointer]:
          - /url: /front-office
          - generic [aria-hidden] [ref=f1e128]: FO
          - generic [ref=f1e129]: Front Office
          - button "Add to favourites" [ref=f1e131]
        - link [ref=f1e135] [cursor=pointer]:
          - /url: /consent
          - generic [aria-hidden] [ref=f1e138]: Cns
          - generic [ref=f1e139]: Consent Management
          - button "Add to favourites" [ref=f1e141]
        - link [ref=f1e145] [cursor=pointer]:
          - /url: /admin/queues
          - generic [ref=f1e151]: Queues
          - button "Add to favourites" [ref=f1e153]
        - link [ref=f1e157] [cursor=pointer]:
          - /url: /admin/history-import
          - generic [ref=f1e163]: Import history
          - button "Add to favourites" [ref=f1e165]
    - generic [ref=f1e169]:
      - separator
      - button "Collapse" [ref=f1e171] [cursor=pointer]:
        - paragraph [ref=f1e176]: Collapse
      - paragraph [ref=f1e178]: v3.35.8 · a2e5c8d · Dec 7, 2026
  - main [ref=f1e179]:
    - navigation "Breadcrumb" [ref=f1e181]:
      - list [ref=f1e182]:
        - listitem [ref=f1e183]:
          - link "Patients" [ref=f1e184] [cursor=pointer]:
            - /url: /patients
          - generic [aria-hidden] [ref=f1e185]: /
        - listitem [ref=f1e186]:
          - generic [ref=f1e187]: Golden1796643653641 Journey · UHID-00007
    - generic [ref=f1e189]:
      - generic [ref=f1e191]:
        - generic [ref=f1e192]:
          - generic [aria-hidden] [ref=f1e193]: Pt
          - heading "Golden1796643653641 Journey" [level=1] [ref=f1e195]
        - generic [ref=f1e197]:
          - button "Ask AI" [ref=f1e198] [cursor=pointer]
          - button "Print" [ref=f1e204] [cursor=pointer]
          - button "Patient Ledger" [ref=f1e212] [cursor=pointer]
          - button "Patient Directory" [ref=f1e218] [cursor=pointer]
      - region "Safety alerts" [ref=f1e221]:
        - generic [ref=f1e222]: Allergy status not asked
      - generic [ref=f1e229]:
        - generic [ref=f1e231]:
          - generic [ref=f1e233]:
            - generic [ref=f1e234]:
              - button "Patient" [ref=f1e236] [cursor=pointer]
              - button "OPD" [ref=f1e244] [cursor=pointer]
              - button "IPD" [ref=f1e253] [cursor=pointer]
              - button "ER" [ref=f1e262] [cursor=pointer]
              - button "Camp" [ref=f1e270] [cursor=pointer]
              - generic [ref=f1e277]:
                - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e278]': Context needed
                - button "Lab" [disabled] [ref=f1e281]
              - generic [ref=f1e287]:
                - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e288]': Context needed
                - button "Radiology" [disabled] [ref=f1e291]
              - generic [ref=f1e299]:
                - 'generic "Handoff state: Queued, waiting, in-progress, or handed off between hospital modules." [ref=f1e300]': Waiting on event
                - button "Pharmacy" [disabled] [ref=f1e303]
              - button "Billing" [ref=f1e311] [cursor=pointer]
            - generic [ref=f1e318]:
              - button "Actions" [ref=f1e319] [cursor=pointer]
              - 'generic "Stop check: Safety, consent, regulatory, permission, or cleanup attention is needed before flow continues." [ref=f1e325]': 6/9 ready
          - generic [ref=f1e329]:
            - generic [ref=f1e330]:
              - generic [ref=f1e331]: General
              - generic [ref=f1e333]: Self Pay
            - generic [ref=f1e335]:
              - generic [ref=f1e336]: UHID UHID-00007
              - generic [ref=f1e338]: Male
              - generic [ref=f1e340]: 41y
              - generic [ref=f1e342]: "9843654239"
          - tablist [ref=f1e344]:
            - tab "Overview" [selected] [ref=f1e345] [cursor=pointer]
            - tab "Allergies" [ref=f1e351] [cursor=pointer]
            - tab "Immunisations" [ref=f1e356] [cursor=pointer]
            - tab "Timeline" [ref=f1e367] [cursor=pointer]
            - tab "Visits" [ref=f1e376] [cursor=pointer]
            - tab "Prescriptions" [ref=f1e383] [cursor=pointer]
            - tab "Lab Orders" [ref=f1e389] [cursor=pointer]
            - tab "Imaging" [ref=f1e394] [cursor=pointer]
            - tab "Billing" [ref=f1e400] [cursor=pointer]
            - tab "Appointments" [ref=f1e405] [cursor=pointer]
            - tab "Camps" [ref=f1e410] [cursor=pointer]
            - tab "Family" [ref=f1e415] [cursor=pointer]
            - tab "Documents" [ref=f1e422] [cursor=pointer]
            - tab "Chronic Care" [ref=f1e428] [cursor=pointer]
            - tab "Packages" [ref=f1e434] [cursor=pointer]
            - tab "Notes" [ref=f1e440] [cursor=pointer]
            - tab "Merge" [ref=f1e446] [cursor=pointer]
        - tabpanel "Overview" [ref=f1e458]:
          - generic [ref=f1e459]:
            - generic [ref=f1e460]:
              - heading "Demographics" [level=5] [ref=f1e461]
              - generic [ref=f1e462]:
                - generic [ref=f1e463]:
                  - paragraph [ref=f1e464]: UHID
                  - paragraph [ref=f1e465]: UHID-00007
                - generic [ref=f1e466]:
                  - paragraph [ref=f1e467]: Name
                  - paragraph [ref=f1e468]: Golden1796643653641 Journey
                - generic [ref=f1e469]:
                  - paragraph [ref=f1e470]: Gender
                  - paragraph [ref=f1e471]: Male
                - generic [ref=f1e472]:
                  - paragraph [ref=f1e473]: Date of Birth
                  - paragraph [ref=f1e474]: 15 Jun 1985 (41y)
                - generic [ref=f1e475]:
                  - paragraph [ref=f1e476]: Blood Group
                  - paragraph [ref=f1e477]: —
                - generic [ref=f1e478]:
                  - paragraph [ref=f1e479]: Marital Status
                  - paragraph [ref=f1e480]: "-"
                - generic [ref=f1e481]:
                  - paragraph [ref=f1e482]: Phone
                  - paragraph [ref=f1e483]: "9843654239"
                - generic [ref=f1e484]:
                  - paragraph [ref=f1e485]: Email
                  - paragraph [ref=f1e486]: —
                - generic [ref=f1e487]:
                  - paragraph [ref=f1e488]: Category
                  - paragraph [ref=f1e489]: General
                - generic [ref=f1e490]:
                  - paragraph [ref=f1e491]: Financial Class
                  - paragraph [ref=f1e492]: Self Pay
            - generic [ref=f1e493]:
              - generic [ref=f1e494]:
                - heading "Visit Summary" [level=5] [ref=f1e495]
                - generic [ref=f1e496]:
                  - generic [ref=f1e497]:
                    - paragraph [ref=f1e498]: Total Visits
                    - paragraph [ref=f1e499]: "0"
                  - generic [ref=f1e500]:
                    - paragraph [ref=f1e501]: Last Visit
                    - paragraph [ref=f1e502]: "-"
                  - generic [ref=f1e503]:
                    - paragraph [ref=f1e504]: Registration
                    - paragraph [ref=f1e505]: new
                  - generic [ref=f1e506]:
                    - paragraph [ref=f1e507]: Registered
                    - paragraph [ref=f1e508]: 7 Dec 2026
              - generic [ref=f1e509]:
                - heading "Messaging consent" [level=5] [ref=f1e510]
                - generic [ref=f1e511]:
                  - generic [ref=f1e512]:
                    - generic [ref=f1e513]:
                      - paragraph [ref=f1e514]: Hospital updates on WhatsApp
                      - paragraph [ref=f1e515]: Never asked
                    - generic [ref=f1e517]:
                      - switch "Hospital updates on WhatsApp" [ref=f1e518]
                      - generic [aria-hidden] [ref=f1e519] [cursor=pointer]
                  - generic [ref=f1e522]:
                    - generic [ref=f1e523]:
                      - paragraph [ref=f1e524]: Hospital updates by email
                      - paragraph [ref=f1e525]: No email address on file
                    - switch "Hospital updates by email" [disabled] [ref=f1e528]
                  - generic [ref=f1e532]:
                    - generic [ref=f1e533]:
                      - paragraph [ref=f1e534]: Optional texts, such as “your token is called”
                      - paragraph [ref=f1e535]: Allowed — never withdrawn
                    - generic [ref=f1e537]:
                      - switch "Optional texts, such as “your token is called”" [checked] [ref=f1e538]
                      - generic [aria-hidden] [ref=f1e539] [cursor=pointer]
                  - paragraph [ref=f1e542]: Texts about registration and the visit itself need no agreement.
              - generic [ref=f1e543]:
                - generic [ref=f1e544]:
                  - heading "Privacy consent (DPDP)" [level=5] [ref=f1e545]
                  - button "Record notice" [ref=f1e546] [cursor=pointer]
                - paragraph [ref=f1e549]: The privacy notice has not been recorded for this patient.
              - generic [ref=f1e550]:
                - generic [ref=f1e551]:
                  - heading "Privacy requests (DPDP)" [level=5] [ref=f1e552]
                  - generic [ref=f1e553]:
                    - button "What we hold" [ref=f1e554] [cursor=pointer]
                    - button "New request" [ref=f1e557] [cursor=pointer]
                - paragraph [ref=f1e560]: No privacy requests.
              - generic [ref=f1e561]:
                - generic [ref=f1e562]:
                  - heading "Came through" [level=5] [ref=f1e563]
                  - button "Change campaign" [ref=f1e564] [cursor=pointer]
                - generic [ref=f1e567]:
                  - paragraph [ref=f1e568]: "Source: Not recorded"
                  - paragraph [ref=f1e569]: No campaign recorded
  - button "Open MedBrains assistant (drag to reposition)" [ref=f1e570]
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