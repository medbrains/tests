# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: journeys/pacs-images.spec.ts >> an order reaches the PACS worklist and its images open on the order
- Location: e2e/journeys/pacs-images.spec.ts:15:1

# Error details

```
Error: apiRequestContext.get: connect ECONNREFUSED 127.0.0.1:8042
Call log:
  - → GET http://127.0.0.1:8042/worklists
    - user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.8078.4 Safari/537.36
    - accept: */*
    - accept-encoding: gzip,deflate,br
    - X-Forwarded-For: 10.77.0.2
    - cookie: refresh_token=cacf69f9-3fd6-4972-985b-1131790192de; access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJFZERTQSJ9.eyJzdWIiOiIxYzhiNWRmZS00ZDVkLTQ4Y2EtOGJhMi1mNzc3M2Y4NzAyZWEiLCJ0ZW5hbnRfaWQiOiIxYmNjODU2YS0wZTllLTUyOTAtYjRhMy0yZDFmZjI4YjNiOGYiLCJyb2xlIjoic3VwZXJfYWRtaW4iLCJkZXBhcnRtZW50X2lkcyI6W10sInBlcm1fdmVyc2lvbiI6MSwiZXhwIjoxNzk2NDY3NjE3fQ.zoammKu9TafduU9dKGXx6rGmUt239-ypLPdzq_qnaOuIhUTxfgmjLGEc7UgKrl0EuG11ITvYEL6vto6XoQdBCA; csrf_token=9c167eff27da9619efc645fcdcf9318bdfd07b4d4f692398ea439f2240a8b229

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - banner [ref=e4]:
      - generic [ref=e5]:
        - paragraph [ref=e9] [cursor=pointer]: MedBrains HMS
        - generic [ref=e10]:
          - separator [ref=e11]
          - button "Search... ⌘K" [ref=e12] [cursor=pointer]:
            - generic [ref=e13]:
              - paragraph [ref=e18]: Search...
              - generic [ref=e19]: ⌘K
          - button "Help" [ref=e20] [cursor=pointer]
          - button "Notes" [ref=e25] [cursor=pointer]
          - generic [ref=e30]:
            - generic [ref=e31]: "2"
            - button "Notifications" [ref=e32] [cursor=pointer]
          - generic [ref=e37] [cursor=pointer]:
            - checkbox "Switch to light mode" [checked]
          - button "Language" [ref=e48] [cursor=pointer]
          - separator [ref=e56]
          - generic [ref=e57] [cursor=pointer]:
            - generic [ref=e58]: E
            - generic [ref=e60]:
              - paragraph [ref=e61]: E2E Super Admin mxa9vwb7
              - paragraph [ref=e62]: super admin
    - navigation [ref=e63]:
      - generic [ref=e66]:
        - generic [ref=e67]:
          - heading "Radiology (RIS)" [level=2] [ref=e74]
          - link "All apps" [ref=e75] [cursor=pointer]:
            - /url: /home
          - separator [ref=e83]
        - link [ref=e85] [cursor=pointer]:
          - /url: /radiology
          - generic [aria-hidden] [ref=e88]: Rad
          - generic [ref=e89]: Radiology
          - button "Add to favourites" [ref=e91]
      - generic [ref=e95]:
        - separator
        - button "Collapse" [ref=e97] [cursor=pointer]:
          - paragraph [ref=e102]: Collapse
        - paragraph [ref=e104]: v3.35.7 · d3864a7 · Dec 5, 2026
    - main [ref=e105]:
      - navigation "Breadcrumb" [ref=e107]:
        - list [ref=e108]:
          - listitem [ref=e109]:
            - generic [ref=e110]: Radiology
      - generic [ref=e112]:
        - tablist [ref=e113]:
          - tab "Orders" [ref=e114] [cursor=pointer]
          - tab "Modalities" [selected] [ref=e121] [cursor=pointer]
          - tab "Exams" [ref=e123] [cursor=pointer]
          - tab "Appointments" [ref=e125] [cursor=pointer]
          - tab "DICOM Studies" [ref=e130] [cursor=pointer]
          - tab "Unmatched studies" [ref=e136] [cursor=pointer]
          - tab "Radiation safety" [ref=e143] [cursor=pointer]
          - tab "TAT Analytics" [ref=e150] [cursor=pointer]
        - tabpanel "Modalities" [ref=e157]:
          - generic [ref=e159]:
            - generic [ref=e160]:
              - generic [aria-hidden] [ref=e161]: Rad
              - generic [ref=e162]:
                - heading "Imaging modalities" [level=1] [ref=e163]
                - paragraph [ref=e164]: Every radiology order picks one of these. Only active modalities can be ordered.
            - button "Add modality" [ref=e166] [cursor=pointer]
          - form "PACS connection" [ref=e172]:
            - generic [ref=e173]:
              - paragraph [ref=e174]: PACS
              - paragraph [ref=e175]: Orthanc address on the hospital network or VPN. Orders go onto its modality worklist; studies return by accession number. Leave empty to switch off.
              - generic [ref=e176]:
                - generic [ref=e177]:
                  - generic [ref=e178]: PACS address
                  - textbox "PACS address" [ref=e180]: http://127.0.0.1:8042
                - generic [ref=e181]:
                  - generic [ref=e182]: Username (if the PACS asks for one)
                  - textbox "Username (if the PACS asks for one)" [ref=e184]
                - generic [ref=e185]:
                  - generic [ref=e186]: Password
                  - paragraph [ref=e187]: None saved
                  - generic [ref=e188]:
                    - textbox "Password" [ref=e190]
                    - button "Toggle password visibility" [ref=e192] [cursor=pointer]
              - button "Save" [ref=e199] [cursor=pointer]
          - table [ref=e202]:
            - rowgroup [ref=e203]:
              - row [ref=e204]:
                - columnheader "Code" [ref=e205]
                - columnheader "Name" [ref=e206]
                - columnheader "Description" [ref=e207]
                - columnheader "Status" [ref=e208]
                - columnheader "Actions" [ref=e209]
            - rowgroup [ref=e210]:
              - row [ref=e211]:
                - cell "CT" [ref=e212]
                - cell "CT" [ref=e213]
                - cell "Computed tomography" [ref=e214]
                - cell "Active" [ref=e215]:
                  - generic [ref=e217]:
                    - switch "Active" [checked] [ref=e218]
                    - generic [aria-hidden] [ref=e219] [cursor=pointer]
                    - generic [ref=e222] [cursor=pointer]: Active
                - cell [ref=e224]:
                  - generic [ref=e225]:
                    - button "Edit CT" [ref=e226] [cursor=pointer]
                    - button "Retire CT" [ref=e231] [cursor=pointer]
              - row [ref=e236]:
                - cell "BMD" [ref=e237]
                - cell "DEXA" [ref=e238]
                - cell "Bone densitometry" [ref=e239]
                - cell "Active" [ref=e240]:
                  - generic [ref=e242]:
                    - switch "Active" [checked] [ref=e243]
                    - generic [aria-hidden] [ref=e244] [cursor=pointer]
                    - generic [ref=e247] [cursor=pointer]: Active
                - cell [ref=e249]:
                  - generic [ref=e250]:
                    - button "Edit DEXA" [ref=e251] [cursor=pointer]
                    - button "Retire DEXA" [ref=e256] [cursor=pointer]
              - row [ref=e261]:
                - cell "RF" [ref=e262]
                - cell "Fluoroscopy" [ref=e263]
                - cell "Contrast studies under fluoroscopy" [ref=e264]
                - cell "Active" [ref=e265]:
                  - generic [ref=e267]:
                    - switch "Active" [checked] [ref=e268]
                    - generic [aria-hidden] [ref=e269] [cursor=pointer]
                    - generic [ref=e272] [cursor=pointer]: Active
                - cell [ref=e274]:
                  - generic [ref=e275]:
                    - button "Edit Fluoroscopy" [ref=e276] [cursor=pointer]
                    - button "Retire Fluoroscopy" [ref=e281] [cursor=pointer]
              - row [ref=e286]:
                - cell "MR" [ref=e287]
                - cell "MRI" [ref=e288]
                - cell "Magnetic resonance imaging" [ref=e289]
                - cell "Active" [ref=e290]:
                  - generic [ref=e292]:
                    - switch "Active" [checked] [ref=e293]
                    - generic [aria-hidden] [ref=e294] [cursor=pointer]
                    - generic [ref=e297] [cursor=pointer]: Active
                - cell [ref=e299]:
                  - generic [ref=e300]:
                    - button "Edit MRI" [ref=e301] [cursor=pointer]
                    - button "Retire MRI" [ref=e306] [cursor=pointer]
              - row [ref=e311]:
                - cell "MG" [ref=e312]
                - cell "Mammography" [ref=e313]
                - cell "Breast imaging" [ref=e314]
                - cell "Active" [ref=e315]:
                  - generic [ref=e317]:
                    - switch "Active" [checked] [ref=e318]
                    - generic [aria-hidden] [ref=e319] [cursor=pointer]
                    - generic [ref=e322] [cursor=pointer]: Active
                - cell [ref=e324]:
                  - generic [ref=e325]:
                    - button "Edit Mammography" [ref=e326] [cursor=pointer]
                    - button "Retire Mammography" [ref=e331] [cursor=pointer]
              - row [ref=e336]:
                - cell "US" [ref=e337]
                - cell "Ultrasound" [ref=e338]
                - cell "Ultrasonography and Doppler" [ref=e339]
                - cell "Active" [ref=e340]:
                  - generic [ref=e342]:
                    - switch "Active" [checked] [ref=e343]
                    - generic [aria-hidden] [ref=e344] [cursor=pointer]
                    - generic [ref=e347] [cursor=pointer]: Active
                - cell [ref=e349]:
                  - generic [ref=e350]:
                    - button "Edit Ultrasound" [ref=e351] [cursor=pointer]
                    - button "Retire Ultrasound" [ref=e356] [cursor=pointer]
              - row [ref=e361]:
                - cell "DX" [ref=e362]
                - cell "X-ray" [ref=e363]
                - cell "Digital radiography" [ref=e364]
                - cell "Active" [ref=e365]:
                  - generic [ref=e367]:
                    - switch "Active" [checked] [ref=e368]
                    - generic [aria-hidden] [ref=e369] [cursor=pointer]
                    - generic [ref=e372] [cursor=pointer]: Active
                - cell [ref=e374]:
                  - generic [ref=e375]:
                    - button "Edit X-ray" [ref=e376] [cursor=pointer]
                    - button "Retire X-ray" [ref=e381] [cursor=pointer]
    - button "Open MedBrains assistant (drag to reposition)" [ref=e386]
  - alert [ref=e420]:
    - generic [ref=e425]:
      - generic [ref=e426]: PACS saved
      - generic [ref=e427]: New orders go onto the worklist; studies come back to their orders.
```

# Test source

```ts
  1  | /**
  2  |  * Imaging flows (#226): the radiology manager sets the PACS address; a new
  3  |  * order goes onto the modality worklist under its accession number; the
  4  |  * modality's study (here made in the PACS directly) comes back to the order,
  5  |  * which completes and opens its images in the embedded viewer.
  6  |  *
  7  |  * Needs the development Orthanc (`docker compose up -d orthanc`).
  8  |  */
  9  | import { api } from "../helpers/api";
  10 | import { createPatientApi } from "../helpers/journey-steps";
  11 | import { expect, test } from "./support/world";
  12 | 
  13 | const ORTHANC = "http://127.0.0.1:8042";
  14 | 
  15 | test("an order reaches the PACS worklist and its images open on the order", async ({ hospital, request }) => {
  16 |   test.setTimeout(240_000);
  17 |   const t = Date.now().toString(36).toUpperCase().slice(-6);
  18 |   const before = await api<Record<string, unknown>>(hospital.admin, "GET", "/api/radiology/pacs-config");
  19 | 
  20 |   const page = await hospital.asAdmin();
  21 |   await page.goto("/radiology?tab=modalities");
  22 |   const pacs = page.getByRole("form", { name: "PACS connection" });
  23 |   await pacs.getByRole("textbox", { name: "PACS address" }).fill(ORTHANC);
  24 |   await pacs.getByRole("button", { name: "Save" }).click();
  25 |   await expect(page.getByText("New orders go onto the worklist")).toBeVisible();
  26 | 
  27 |   try {
  28 |     const patient = await createPatientApi(hospital.admin, { firstName: "Imaging", lastName: `Pacs${t}` });
  29 |     const ct = await api<{ id: string }>(hospital.admin, "POST", "/api/radiology/modalities", {
  30 |       code: `CT${t}`,
  31 |       name: `CT ${t}`,
  32 |     });
  33 |     const order = await api<{ id: string; accession_number: string }>(hospital.admin, "POST", "/api/radiology/orders", {
  34 |       patient_id: patient.id,
  35 |       modality_id: ct.id,
  36 |       body_part: "Head",
  37 |     });
  38 | 
  39 |     // The outbox worker puts it on the modality worklist.
  40 |     await expect
  41 |       .poll(
  42 |         async () => {
> 43 |           const items = (await (await request.get(`${ORTHANC}/worklists`)).json()) as Array<{ Tags: { AccessionNumber: string } }>;
     |                                               ^ Error: apiRequestContext.get: connect ECONNREFUSED 127.0.0.1:8042
  44 |           return items.some((w) => w.Tags.AccessionNumber === order.accession_number);
  45 |         },
  46 |         { timeout: 60_000 },
  47 |       )
  48 |       .toBe(true);
  49 | 
  50 |     // The modality sends the study under that accession.
  51 |     await request.post(`${ORTHANC}/tools/create-dicom`, {
  52 |       data: {
  53 |         Tags: {
  54 |           PatientID: patient.uhid, PatientName: `Pacs${t}^Imaging`, AccessionNumber: order.accession_number,
  55 |           Modality: "CT", StudyDescription: "CT head plain", SOPClassUID: "1.2.840.10008.5.1.4.1.1.2",
  56 |         },
  57 |       },
  58 |     });
  59 | 
  60 |     await page.goto("/radiology");
  61 |     const row = page.getByRole("row").filter({ hasText: `Pacs${t}` }).first();
  62 |     await row.getByRole("button", { name: "View details" }).click();
  63 |     const drawer = page.getByRole("dialog", { name: "Order Detail" });
  64 |     const images = drawer.getByRole("region", { name: "Images" });
  65 |     await expect(images).toContainText(order.accession_number);
  66 |     // The sync runs every minute; reopen until the study has come back.
  67 |     await expect
  68 |       .poll(
  69 |         async () => {
  70 |           await page.reload();
  71 |           await page.getByRole("row").filter({ hasText: `Pacs${t}` }).first().getByRole("button", { name: "View details" }).click();
  72 |           return page
  73 |             .getByRole("button", { name: "View images" })
  74 |             .waitFor({ state: "visible", timeout: 8_000 })
  75 |             .then(() => true)
  76 |             .catch(() => false);
  77 |         },
  78 |         { timeout: 150_000, intervals: [10_000] },
  79 |       )
  80 |       .toBe(true);
  81 |     await page.getByRole("button", { name: "View images" }).click();
  82 |     const viewer = page.getByTitle(`Images for ${order.accession_number}`);
  83 |     await expect(viewer).toHaveAttribute("src", /\/ohif\/viewer\?StudyInstanceUIDs=/);
  84 |   } finally {
  85 |     await api(hospital.admin, "PUT", "/api/radiology/pacs-config", { ...before, orthanc_url: before.orthanc_url ?? "" });
  86 |   }
  87 | });
  88 | 
```