# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: scenarios/admin-setup.spec.ts >> Admin Setup Flow >> should create a role, save permissions, and delete it
- Location: e2e/scenarios/admin-setup.spec.ts:143:3

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: locator('tr').filter({ hasText: 'e2e_role_1798796964535937' })
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" locator('tr').filter({ hasText: 'e2e_role_1798796964535937' }) with timeout 10000ms
  - waiting for locator('tr').filter({ hasText: 'e2e_role_1798796964535937' })

```

```yaml
- banner:
  - paragraph: MedBrains HMS
  - separator
  - button "Search... ⌘K":
    - paragraph: Search...
    - text: ⌘K
  - button "Help":
    - img
  - button "Notes":
    - img
  - text: "1"
  - button "Notifications":
    - img
  - checkbox "Switch to dark mode"
  - button "Language"
  - separator
  - text: E
  - paragraph: E2E Super Admin mycsutm2
  - paragraph: super admin
- navigation:
  - heading "Core" [level=2]
  - link "All apps":
    - /url: /home
    - img
    - text: All apps
  - separator
  - link "Dashboard Add to favourites":
    - /url: /dashboard
    - text: Dashboard
    - button "Add to favourites":
      - img
  - link "Approvals Add to favourites":
    - /url: /approvals
    - img
    - text: Approvals
    - button "Add to favourites":
      - img
  - link "Backups & Sync Add to favourites":
    - /url: /backups
    - text: Backups & Sync
    - button "Add to favourites":
      - img
  - link "Health Pulse Add to favourites":
    - /url: /health-pulse
    - text: Health Pulse
    - button "Add to favourites":
      - img
  - link "Health intelligence Add to favourites":
    - /url: /health-intel
    - text: Health intelligence
    - button "Add to favourites":
      - img
  - link "Order Sets Add to favourites":
    - /url: /order-sets
    - text: Order Sets
    - button "Add to favourites":
      - img
  - link "Home healthcare Add to favourites":
    - /url: /home-healthcare
    - img
    - text: Home healthcare
    - button "Add to favourites":
      - img
  - link "Home visits Add to favourites":
    - /url: /home-visits
    - img
    - text: Home visits
    - button "Add to favourites":
      - img
  - link "Care View Add to favourites":
    - /url: /care-view
    - text: Care View
    - button "Add to favourites":
      - img
  - link "Communications Add to favourites":
    - /url: /communications
    - text: Communications
    - button "Add to favourites":
      - img
  - link "Camp Management Add to favourites":
    - /url: /camp
    - text: Camp Management
    - button "Add to favourites":
      - img
  - link "Housekeeping Add to favourites":
    - /url: /housekeeping
    - text: Housekeeping
    - button "Add to favourites":
      - img
  - link "Facilities Management Add to favourites":
    - /url: /facilities
    - text: Facilities Management
    - button "Add to favourites":
      - img
  - link "Security Add to favourites":
    - /url: /security
    - text: Security
    - button "Add to favourites":
      - img
  - link "Security intelligence Add to favourites":
    - /url: /security/intelligence
    - img
    - text: Security intelligence
    - button "Add to favourites":
      - img
  - link "MedBrains access Add to favourites":
    - /url: /security/medbrains-access
    - img
    - text: MedBrains access
    - button "Add to favourites":
      - img
  - link "Medical Records Add to favourites":
    - /url: /mrd
    - text: Medical Records
    - button "Add to favourites":
      - img
  - link "Clinical Knowledge Add to favourites":
    - /url: /clinical-kb
    - text: Clinical Knowledge
    - button "Add to favourites":
      - img
  - link "UHI requests Add to favourites":
    - /url: /uhi-requests
    - img
    - text: UHI requests
    - button "Add to favourites":
      - img
  - link "Marketing Add to favourites":
    - /url: /marketing
    - img
    - text: Marketing
    - button "Add to favourites":
      - img
  - link "Quality Add to favourites":
    - /url: /quality
    - text: Quality
    - button "Add to favourites":
      - img
  - link "Infection Control Add to favourites":
    - /url: /infection-control
    - text: Infection Control
    - button "Add to favourites":
      - img
  - link "Regulatory Compliance Add to favourites":
    - /url: /regulatory
    - text: Regulatory Compliance
    - button "Add to favourites":
      - img
  - link "Privacy & CERT-In Add to favourites":
    - /url: /privacy-compliance
    - text: Privacy & CERT-In
    - button "Add to favourites":
      - img
  - link "ABDM dashboard Add to favourites":
    - /url: /abdm/dashboard
    - img
    - text: ABDM dashboard
    - button "Add to favourites":
      - img
  - link "Audit Trail Add to favourites":
    - /url: /audit
    - text: Audit Trail
    - button "Add to favourites":
      - img
  - link "SNOMED CT Add to favourites":
    - /url: /terminology/snomed
    - img
    - text: SNOMED CT
    - button "Add to favourites":
      - img
  - link "Occupational Health Add to favourites":
    - /url: /occupational-health
    - text: Occupational Health
    - button "Add to favourites":
      - img
  - separator
  - button "Admin" [expanded]:
    - text: Admin
    - img
  - link "Users":
    - /url: /admin/users
  - link "Doctors":
    - /url: /admin/doctors
  - link "Roles & Permissions":
    - /url: /admin/roles
  - link "Access Groups":
    - /url: /admin/groups
  - link "Setup Center":
    - /url: /setup
  - link "Kernel":
    - /url: /admin/kernel
    - img
    - text: Kernel
  - link "Settings":
    - /url: /admin/settings
  - link "Document Templates":
    - /url: /admin/document-templates
  - link "Test cycles":
    - /url: /admin/test-cycles
    - img
    - text: Test cycles
  - link "Documents & Printing":
    - /url: /admin/documents
  - link "Message Simulator":
    - /url: /admin/message-simulator
    - img
    - text: Message Simulator
  - link "Queues":
    - /url: /admin/queues
    - img
    - text: Queues
  - link "Import history":
    - /url: /admin/history-import
    - img
    - text: Import history
  - link "Doctor Schedules":
    - /url: /admin/doctor-schedules
  - link "NABH Indicators":
    - /url: /admin/nabh-indicators
  - button "Advanced":
    - img
    - text: Advanced
    - img
  - separator
  - button "Collapse":
    - paragraph: Collapse
  - paragraph: v3.36.1 · cff7525 · Jan 1, 2027
- main:
  - navigation "Breadcrumb":
    - list:
      - listitem:
        - link "Administration":
          - /url: /admin
      - listitem: Roles & Permissions
  - heading "Roles & Permissions" [level=1]
  - paragraph: Manage roles and assign permissions
  - button "Add Role":
    - img
    - text: Add Role
  - table:
    - rowgroup:
      - row "Code Name Description Permissions Status Actions":
        - columnheader "Code"
        - columnheader "Name"
        - columnheader "Description"
        - columnheader "Permissions"
        - columnheader "Status"
        - columnheader "Actions"
    - rowgroup:
      - row "admission_team Admission Team System Central IPD admission desk — intake, bed allocation, reservations, deposits, and room eligibility 47 permissions Active More actions":
        - cell "admission_team":
          - paragraph: admission_team
        - cell "Admission Team System":
          - paragraph: Admission Team
          - text: System
        - cell "Central IPD admission desk — intake, bed allocation, reservations, deposits, and room eligibility":
          - paragraph: Central IPD admission desk — intake, bed allocation, reservations, deposits, and room eligibility
        - cell "47 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "ambulance_driver Ambulance Driver System Trip dispatch, fleet status, driver roster 16 permissions Active More actions":
        - cell "ambulance_driver":
          - paragraph: ambulance_driver
        - cell "Ambulance Driver System":
          - paragraph: Ambulance Driver
          - text: System
        - cell "Trip dispatch, fleet status, driver roster":
          - paragraph: Trip dispatch, fleet status, driver roster
        - cell "16 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "audit_officer Audit Officer System Audit & compliance — read-only access across modules 78 permissions Active More actions":
        - cell "audit_officer":
          - paragraph: audit_officer
        - cell "Audit Officer System":
          - paragraph: Audit Officer
          - text: System
        - cell "Audit & compliance — read-only access across modules":
          - paragraph: Audit & compliance — read-only access across modules
        - cell "78 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "billing_clerk Billing Clerk System Billing staff — invoices, payments, advances, corporate, reports 110 permissions Active More actions":
        - cell "billing_clerk":
          - paragraph: billing_clerk
        - cell "Billing Clerk System":
          - paragraph: Billing Clerk
          - text: System
        - cell "Billing staff — invoices, payments, advances, corporate, reports":
          - paragraph: Billing staff — invoices, payments, advances, corporate, reports
        - cell "110 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "biomed_engineer Biomedical Engineer System Medical equipment, preventive maintenance, calibration, AMC contracts 39 permissions Active More actions":
        - cell "biomed_engineer":
          - paragraph: biomed_engineer
        - cell "Biomedical Engineer System":
          - paragraph: Biomedical Engineer
          - text: System
        - cell "Medical equipment, preventive maintenance, calibration, AMC contracts":
          - paragraph: Medical equipment, preventive maintenance, calibration, AMC contracts
        - cell "39 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "blood_bank_tech Blood Bank Technician System Donor screening, inventory, crossmatch, transfusion records 19 permissions Active More actions":
        - cell "blood_bank_tech":
          - paragraph: blood_bank_tech
        - cell "Blood Bank Technician System":
          - paragraph: Blood Bank Technician
          - text: System
        - cell "Donor screening, inventory, crossmatch, transfusion records":
          - paragraph: Donor screening, inventory, crossmatch, transfusion records
        - cell "19 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "cssd_technician CSSD Technician System Sterilization cycles, instrument sets, issuance to OT 15 permissions Active More actions":
        - cell "cssd_technician":
          - paragraph: cssd_technician
        - cell "CSSD Technician System":
          - paragraph: CSSD Technician
          - text: System
        - cell "Sterilization cycles, instrument sets, issuance to OT":
          - paragraph: Sterilization cycles, instrument sets, issuance to OT
        - cell "15 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "camp_coordinator Camp Coordinator System Outreach camp planning, registrations, screenings, lab linkage 27 permissions Active More actions":
        - cell "camp_coordinator":
          - paragraph: camp_coordinator
        - cell "Camp Coordinator System":
          - paragraph: Camp Coordinator
          - text: System
        - cell "Outreach camp planning, registrations, screenings, lab linkage":
          - paragraph: Outreach camp planning, registrations, screenings, lab linkage
        - cell "27 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "canteen_staff Canteen Staff System Patient meal orders, kitchen output, tray dispatch 9 permissions Active More actions":
        - cell "canteen_staff":
          - paragraph: canteen_staff
        - cell "Canteen Staff System":
          - paragraph: Canteen Staff
          - text: System
        - cell "Patient meal orders, kitchen output, tray dispatch":
          - paragraph: Patient meal orders, kitchen output, tray dispatch
        - cell "9 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "case_manager Case Manager System Discharge planning, barrier tracking, referrals, analytics 12 permissions Active More actions":
        - cell "case_manager":
          - paragraph: case_manager
        - cell "Case Manager System":
          - paragraph: Case Manager
          - text: System
        - cell "Discharge planning, barrier tracking, referrals, analytics":
          - paragraph: Discharge planning, barrier tracking, referrals, analytics
        - cell "12 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "delivery_runner Delivery runner System Takes medicines to patients' homes and hands them over against the patient's code 6 permissions Active More actions":
        - cell "delivery_runner":
          - paragraph: delivery_runner
        - cell "Delivery runner System":
          - paragraph: Delivery runner
          - text: System
        - cell "Takes medicines to patients' homes and hands them over against the patient's code":
          - paragraph: Takes medicines to patients' homes and hands them over against the patient's code
        - cell "6 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "dietitian Dietitian System Diet templates, nutrition plans, kitchen inventory 18 permissions Active More actions":
        - cell "dietitian":
          - paragraph: dietitian
        - cell "Dietitian System":
          - paragraph: Dietitian
          - text: System
        - cell "Diet templates, nutrition plans, kitchen inventory":
          - paragraph: Diet templates, nutrition plans, kitchen inventory
        - cell "18 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "doctor Doctor System Clinical staff — patient care, OPD, orders, admissions 342 permissions Active More actions":
        - cell "doctor":
          - paragraph: doctor
        - cell "Doctor System":
          - paragraph: Doctor
          - text: System
        - cell "Clinical staff — patient care, OPD, orders, admissions":
          - paragraph: Clinical staff — patient care, OPD, orders, admissions
        - cell "342 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "facilities_manager Facilities Manager System Facilities management — dashboard, bed management, indent approval, integrations 117 permissions Active More actions":
        - cell "facilities_manager":
          - paragraph: facilities_manager
        - cell "Facilities Manager System":
          - paragraph: Facilities Manager
          - text: System
        - cell "Facilities management — dashboard, bed management, indent approval, integrations":
          - paragraph: Facilities management — dashboard, bed management, indent approval, integrations
        - cell "117 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "front_office_staff Front Office Staff System Visitor management, gate pass, queue board, enquiry desk 62 permissions Active More actions":
        - cell "front_office_staff":
          - paragraph: front_office_staff
        - cell "Front Office Staff System":
          - paragraph: Front Office Staff
          - text: System
        - cell "Visitor management, gate pass, queue board, enquiry desk":
          - paragraph: Visitor management, gate pass, queue board, enquiry desk
        - cell "62 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "hr_officer HR Officer System Employee master, attendance, leave, credentials, payroll inputs 22 permissions Active More actions":
        - cell "hr_officer":
          - paragraph: hr_officer
        - cell "HR Officer System":
          - paragraph: HR Officer
          - text: System
        - cell "Employee master, attendance, leave, credentials, payroll inputs":
          - paragraph: Employee master, attendance, leave, credentials, payroll inputs
        - cell "22 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "hospital_admin Hospital Admin System Full hospital access — bypasses all permission checks 0 permissions Active More actions":
        - cell "hospital_admin":
          - paragraph: hospital_admin
        - cell "Hospital Admin System":
          - paragraph: Hospital Admin
          - text: System
        - cell "Full hospital access — bypasses all permission checks":
          - paragraph: Full hospital access — bypasses all permission checks
        - cell "0 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "housekeeping_staff Housekeeping Staff System Housekeeping — cleaning tasks, room turnaround, linen management 16 permissions Active More actions":
        - cell "housekeeping_staff":
          - paragraph: housekeeping_staff
        - cell "Housekeeping Staff System":
          - paragraph: Housekeeping Staff
          - text: System
        - cell "Housekeeping — cleaning tasks, room turnaround, linen management":
          - paragraph: Housekeeping — cleaning tasks, room turnaround, linen management
        - cell "16 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "it_security_officer IT Security Officer System Watches security intelligence, owns findings, opens security incidents 18 permissions Active More actions":
        - cell "it_security_officer":
          - paragraph: it_security_officer
        - cell "IT Security Officer System":
          - paragraph: IT Security Officer
          - text: System
        - cell "Watches security intelligence, owns findings, opens security incidents":
          - paragraph: Watches security intelligence, owns findings, opens security incidents
        - cell "18 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "infection_control_officer Infection Control Officer System HAI surveillance, antibiotic stewardship, biowaste, hand hygiene 25 permissions Active More actions":
        - cell "infection_control_officer":
          - paragraph: infection_control_officer
        - cell "Infection Control Officer System":
          - paragraph: Infection Control Officer
          - text: System
        - cell "HAI surveillance, antibiotic stewardship, biowaste, hand hygiene":
          - paragraph: HAI surveillance, antibiotic stewardship, biowaste, hand hygiene
        - cell "25 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "insurance_officer Insurance Officer System Eligibility, prior auth, claim submission, appeals 31 permissions Active More actions":
        - cell "insurance_officer":
          - paragraph: insurance_officer
        - cell "Insurance Officer System":
          - paragraph: Insurance Officer
          - text: System
        - cell "Eligibility, prior auth, claim submission, appeals":
          - paragraph: Eligibility, prior auth, claim submission, appeals
        - cell "31 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "lab_technician Lab Technician System Lab staff — orders, results, QC, phlebotomy, outsourced 48 permissions Active More actions":
        - cell "lab_technician":
          - paragraph: lab_technician
        - cell "Lab Technician System":
          - paragraph: Lab Technician
          - text: System
        - cell "Lab staff — orders, results, QC, phlebotomy, outsourced":
          - paragraph: Lab staff — orders, results, QC, phlebotomy, outsourced
        - cell "48 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "mrd_officer MRD Officer System Medical records — file room, births, deaths, retrieval 54 permissions Active More actions":
        - cell "mrd_officer":
          - paragraph: mrd_officer
        - cell "MRD Officer System":
          - paragraph: MRD Officer
          - text: System
        - cell "Medical records — file room, births, deaths, retrieval":
          - paragraph: Medical records — file room, births, deaths, retrieval
        - cell "54 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "marketing_executive Marketing Executive System Campaigns, enquiry sources and funnel reporting — no clinical access 15 permissions Active More actions":
        - cell "marketing_executive":
          - paragraph: marketing_executive
        - cell "Marketing Executive System":
          - paragraph: Marketing Executive
          - text: System
        - cell "Campaigns, enquiry sources and funnel reporting — no clinical access":
          - paragraph: Campaigns, enquiry sources and funnel reporting — no clinical access
        - cell "15 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "medical_superintendent Medical Superintendent System Clinical head of the hospital — second approver of clinical flow changes 21 permissions Active More actions":
        - cell "medical_superintendent":
          - paragraph: medical_superintendent
        - cell "Medical Superintendent System":
          - paragraph: Medical Superintendent
          - text: System
        - cell "Clinical head of the hospital — second approver of clinical flow changes":
          - paragraph: Clinical head of the hospital — second approver of clinical flow changes
        - cell "21 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "nurse Nurse System Nursing staff — patient view, OPD queue, bed management 243 permissions Active More actions":
        - cell "nurse":
          - paragraph: nurse
        - cell "Nurse System":
          - paragraph: Nurse
          - text: System
        - cell "Nursing staff — patient view, OPD queue, bed management":
          - paragraph: Nursing staff — patient view, OPD queue, bed management
        - cell "243 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "ot_staff OT Staff System Operation theatre booking, room status, pre-op checks, safety checklist 22 permissions Active More actions":
        - cell "ot_staff":
          - paragraph: ot_staff
        - cell "OT Staff System":
          - paragraph: OT Staff
          - text: System
        - cell "Operation theatre booking, room status, pre-op checks, safety checklist":
          - paragraph: Operation theatre booking, room status, pre-op checks, safety checklist
        - cell "22 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "occ_health_officer Occupational Health Officer System Employee health screenings, drug testing, vaccinations, injury reports 14 permissions Active More actions":
        - cell "occ_health_officer":
          - paragraph: occ_health_officer
        - cell "Occupational Health Officer System":
          - paragraph: Occupational Health Officer
          - text: System
        - cell "Employee health screenings, drug testing, vaccinations, injury reports":
          - paragraph: Employee health screenings, drug testing, vaccinations, injury reports
        - cell "14 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "pharmacist Pharmacist System Pharmacy staff — prescriptions, dispensing, stock 104 permissions Active More actions":
        - cell "pharmacist":
          - paragraph: pharmacist
        - cell "Pharmacist System":
          - paragraph: Pharmacist
          - text: System
        - cell "Pharmacy staff — prescriptions, dispensing, stock":
          - paragraph: Pharmacy staff — prescriptions, dispensing, stock
        - cell "104 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "procurement_officer Procurement Officer System Vendor onboarding, purchase orders, GRN, supplier payments 20 permissions Active More actions":
        - cell "procurement_officer":
          - paragraph: procurement_officer
        - cell "Procurement Officer System":
          - paragraph: Procurement Officer
          - text: System
        - cell "Vendor onboarding, purchase orders, GRN, supplier payments":
          - paragraph: Vendor onboarding, purchase orders, GRN, supplier payments
        - cell "20 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "quality_officer Quality Officer System Quality & compliance — full regulatory access 69 permissions Active More actions":
        - cell "quality_officer":
          - paragraph: quality_officer
        - cell "Quality Officer System":
          - paragraph: Quality Officer
          - text: System
        - cell "Quality & compliance — full regulatory access":
          - paragraph: Quality & compliance — full regulatory access
        - cell "69 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "radiology_tech Radiology Technician System Modality acquisition, study upload, technologist worklist 22 permissions Active More actions":
        - cell "radiology_tech":
          - paragraph: radiology_tech
        - cell "Radiology Technician System":
          - paragraph: Radiology Technician
          - text: System
        - cell "Modality acquisition, study upload, technologist worklist":
          - paragraph: Modality acquisition, study upload, technologist worklist
        - cell "22 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "receptionist Receptionist System Front desk — registration, OPD visits, billing 89 permissions Active More actions":
        - cell "receptionist":
          - paragraph: receptionist
        - cell "Receptionist System":
          - paragraph: Receptionist
          - text: System
        - cell "Front desk — registration, OPD visits, billing":
          - paragraph: Front desk — registration, OPD visits, billing
        - cell "89 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "scheduling_admin Scheduling Admin System No-show predictions, waitlist management, overbooking rules 14 permissions Active More actions":
        - cell "scheduling_admin":
          - paragraph: scheduling_admin
        - cell "Scheduling Admin System":
          - paragraph: Scheduling Admin
          - text: System
        - cell "No-show predictions, waitlist management, overbooking rules":
          - paragraph: No-show predictions, waitlist management, overbooking rules
        - cell "14 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "security_guard Security Guard System Visitor passes, incident reports, CCTV, access logs 20 permissions Active More actions":
        - cell "security_guard":
          - paragraph: security_guard
        - cell "Security Guard System":
          - paragraph: Security Guard
          - text: System
        - cell "Visitor passes, incident reports, CCTV, access logs":
          - paragraph: Visitor passes, incident reports, CCTV, access logs
        - cell "20 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - 'row "staff Staff (awaiting role) System A new sign-in whose role an administrator has not yet assigned: dashboard only 3 permissions Active More actions"':
        - cell "staff":
          - paragraph: staff
        - cell "Staff (awaiting role) System":
          - paragraph: Staff (awaiting role)
          - text: System
        - 'cell "A new sign-in whose role an administrator has not yet assigned: dashboard only"':
          - paragraph: "A new sign-in whose role an administrator has not yet assigned: dashboard only"
        - cell "3 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "store_keeper Store Keeper System Indents, stock movements, dead stock, consumables 29 permissions Active More actions":
        - cell "store_keeper":
          - paragraph: store_keeper
        - cell "Store Keeper System":
          - paragraph: Store Keeper
          - text: System
        - cell "Indents, stock movements, dead stock, consumables":
          - paragraph: Indents, stock movements, dead stock, consumables
        - cell "29 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "super_admin Super Admin System Full system access — bypasses all permission checks 0 permissions Active More actions":
        - cell "super_admin":
          - paragraph: super_admin
        - cell "Super Admin System":
          - paragraph: Super Admin
          - text: System
        - cell "Full system access — bypasses all permission checks":
          - paragraph: Full system access — bypasses all permission checks
        - cell "0 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "utilization_reviewer Utilization Reviewer System Admission reviews, LOS monitoring, payer communications 11 permissions Active More actions":
        - cell "utilization_reviewer":
          - paragraph: utilization_reviewer
        - cell "Utilization Reviewer System":
          - paragraph: Utilization Reviewer
          - text: System
        - cell "Admission reviews, LOS monitoring, payer communications":
          - paragraph: Admission reviews, LOS monitoring, payer communications
        - cell "11 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "display_device Wall Display System A screen, not a person — reads queue and status boards and nothing else 2 permissions Active More actions":
        - cell "display_device":
          - paragraph: display_device
        - cell "Wall Display System":
          - paragraph: Wall Display
          - text: System
        - cell "A screen, not a person — reads queue and status boards and nothing else":
          - paragraph: A screen, not a person — reads queue and status boards and nothing else
        - cell "2 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
      - row "ward_secretary Ward Secretary System Ward clerical staff — bed status, transfers, attenders, wristbands, and discharge coordination 33 permissions Active More actions":
        - cell "ward_secretary":
          - paragraph: ward_secretary
        - cell "Ward Secretary System":
          - paragraph: Ward Secretary
          - text: System
        - cell "Ward clerical staff — bed status, transfers, attenders, wristbands, and discharge coordination":
          - paragraph: Ward clerical staff — bed status, transfers, attenders, wristbands, and discharge coordination
        - cell "33 permissions"
        - cell "Active"
        - cell "More actions":
          - button "More actions":
            - img
- dialog "Confirm it's you":
  - banner:
    - heading "Confirm it's you" [level=2]
    - button "Close":
      - img
  - paragraph: This is a sensitive action — re-enter your password to continue.
  - paragraph: "Tip: Add a passkey in My Profile to sign with Touch ID / Face ID next time."
  - text: Password
  - textbox "Password"
  - button "Cancel"
  - button "Confirm" [disabled]
- dialog "Create Role":
  - banner:
    - heading "Create Role" [level=2]
    - button:
      - img
  - text: Role Code
  - textbox "Role Code":
    - /placeholder: e.g. senior_nurse
    - text: e2e_role_1798796964535937
  - text: Role Name
  - textbox "Role Name":
    - /placeholder: e.g. Senior Nurse
    - text: E2E Role 1798796964535937
  - text: Description
  - textbox "Description":
    - /placeholder: Optional description
    - text: E2E CRUD role
  - text: Permission Template
  - combobox "Permission Template"
  - img
  - button "Cancel"
  - button "Create" [disabled]
```

# Test source

```ts
  60  | 
  61  |     const row = page.locator("tr", { hasText: code });
  62  | 
  63  |     await row.locator("button").nth(0).click();
  64  | 
  65  |     const editDialog = page.getByRole("dialog").filter({ hasText: "Edit Department" });
  66  |     await expect(editDialog).toBeVisible();
  67  |     await expect(editDialog.getByLabel("Code")).toHaveValue(code);
  68  |     await editDialog.getByLabel("Name").fill(updatedName);
  69  |     await editDialog.getByRole("button", { name: "Save" }).click();
  70  | 
  71  |     await expect(row).toContainText(updatedName, { timeout: 10_000 });
  72  | 
  73  |     await deleteDepartment(page, code);
  74  |   });
  75  | 
  76  |   test("should create, update, and delete a doctor user with department assignment", async ({ page }) => {
  77  |     const suffix = uniqueSuffix();
  78  |     const departmentCode = `DOC${suffix.slice(-6)}`;
  79  |     const departmentName = `E2E Doctor Department ${suffix}`;
  80  |     const username = `e2e_${suffix}`;
  81  |     const fullName = `Dr. E2E User ${suffix}`;
  82  |     const updatedName = `${fullName} Updated`;
  83  |     const email = `${username}@example.com`;
  84  |     const password = `E2eUser#${suffix}Aa9`;
  85  | 
  86  |     await createDepartment(page, departmentCode, departmentName);
  87  | 
  88  |     await navigateTo(page, "/admin/users");
  89  | 
  90  |     await page.getByRole("button", { name: "Add User" }).click();
  91  | 
  92  |     const createDialog = page.getByRole("dialog").filter({ hasText: "Create user" });
  93  |     await expect(createDialog).toBeVisible();
  94  |     await createDialog.getByLabel("Username").fill(username);
  95  |     await createDialog.getByLabel("Full name").fill(fullName);
  96  |     await createDialog.getByLabel("Email").fill(email);
  97  |     await createDialog.getByRole("textbox", { name: "Password" }).fill(password);
  98  |     await createDialog.getByRole("button", { name: "Next" }).click();
  99  | 
  100 |     await createDialog.getByLabel("Role").click();
  101 |     await page.getByRole("option", { name: "Doctor" }).click();
  102 |     await expect(createDialog.getByLabel("Departments")).toBeVisible();
  103 |     await createDialog.getByLabel("Departments").fill(departmentName);
  104 |     await page.getByRole("option", { name: new RegExp(departmentName) }).click();
  105 |     // A multi-select may stay open for the next pick; click away to close it
  106 |     // (Escape would close the whole dialog if it already had).
  107 |     await createDialog.getByRole("heading", { name: "Create user" }).first().click();
  108 |     await createDialog.getByRole("button", { name: "Next" }).click();
  109 |     await createDialog.getByRole("button", { name: "Next" }).click();
  110 |     await createDialog.getByRole("button", { name: "Review" }).click();
  111 |     await createDialog.getByRole("button", { name: "Create user" }).click();
  112 | 
  113 |     await page.getByPlaceholder("Search name, username, email or role").fill(username);
  114 |     const row = page.locator("tr", { hasText: username });
  115 |     await expect(row).toBeVisible({ timeout: 10_000 });
  116 |     await expect(row).toContainText(fullName);
  117 |     await expect(row).toContainText("doctor");
  118 | 
  119 |     await row.getByRole("button", { name: "Edit" }).click();
  120 | 
  121 |     const editDialog = page.getByRole("dialog").filter({ hasText: "Edit User" });
  122 |     await expect(editDialog).toBeVisible();
  123 |     await expect(editDialog.getByLabel("Username")).toHaveValue(username);
  124 |     await expect(editDialog.getByText(departmentName)).toBeVisible({ timeout: 10_000 });
  125 |     await editDialog.getByLabel("Full Name").fill(updatedName);
  126 |     await editDialog.getByRole("button", { name: "Save" }).click();
  127 | 
  128 |     await expect(row).toContainText(updatedName, { timeout: 10_000 });
  129 | 
  130 |     await row.getByRole("button", { name: "Delete" }).click();
  131 | 
  132 |     const deleteDialog = page.getByRole("dialog").filter({ hasText: "Delete User" });
  133 |     await expect(deleteDialog).toBeVisible();
  134 |     await deleteDialog.getByRole("button", { name: "Delete" }).click();
  135 | 
  136 |     await expect(page.locator("tr", { hasText: username })).toHaveCount(0, {
  137 |       timeout: 10_000,
  138 |     });
  139 | 
  140 |     await deleteDepartment(page, departmentCode);
  141 |   });
  142 | 
  143 |   test("should create a role, save permissions, and delete it", async ({ page }) => {
  144 |     const suffix = uniqueSuffix();
  145 |     const code = `e2e_role_${suffix}`;
  146 |     const name = `E2E Role ${suffix}`;
  147 | 
  148 |     await navigateTo(page, "/admin/roles");
  149 | 
  150 |     await page.getByRole("button", { name: "Add Role" }).click();
  151 | 
  152 |     const createDialog = page.getByRole("dialog").filter({ hasText: "Create Role" });
  153 |     await expect(createDialog).toBeVisible();
  154 |     await createDialog.getByLabel("Role Code").fill(code);
  155 |     await createDialog.getByLabel("Role Name").fill(name);
  156 |     await createDialog.getByLabel("Description").fill("E2E CRUD role");
  157 |     await createDialog.getByRole("button", { name: "Create" }).click();
  158 | 
  159 |     const row = page.locator("tr", { hasText: code });
> 160 |     await expect(row).toBeVisible({ timeout: 10_000 });
      |                       ^ Error: expect(locator).toBeVisible() failed
  161 |     await expect(row).toContainText(name);
  162 | 
  163 |     await row.locator("button").first().click();
  164 |     await page.getByRole("menuitem", { name: "Permissions" }).click();
  165 | 
  166 |     // Permissions are edited on the role's Access Matrix: Grant or Deny per
  167 |     // permission, saved as a whole.
  168 |     const listUsers = page.getByRole("radiogroup", { name: "List Users" });
  169 |     await expect(listUsers).toBeVisible({ timeout: 10_000 });
  170 |     await listUsers.getByText("Grant", { exact: true }).click();
  171 |     await page.getByRole("button", { name: "Save Matrix" }).click();
  172 |     await expect(listUsers.getByRole("radio", { name: "Grant" })).toBeChecked();
  173 | 
  174 |     // It held: a fresh load of the role shows the grant.
  175 |     await page.reload();
  176 |     await expect(page.getByRole("radiogroup", { name: "List Users" }).getByRole("radio", { name: "Grant" })).toBeChecked({
  177 |       timeout: 10_000,
  178 |     });
  179 | 
  180 |     await navigateTo(page, "/admin/roles");
  181 |     await row.locator("button").first().click();
  182 |     await page.getByRole("menuitem", { name: "Delete" }).click();
  183 |     await page.getByRole("button", { name: "Delete role" }).click();
  184 | 
  185 |     await expect(page.locator("tr", { hasText: code })).toHaveCount(0, {
  186 |       timeout: 10_000,
  187 |     });
  188 |   });
  189 | });
  190 | 
```