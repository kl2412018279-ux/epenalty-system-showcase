# e-Penalty & Clamping System

A mobile-first low-code system that replaces paper penalty slips and clamping forms for an auxiliary police unit (Polis Bantuan) at a free-trade-zone port in Malaysia. Officers issue penalties, clamp vehicles and containers, record counter payments and release clamps from their phones — online or offline — while the admin manages cases and exports collection reports.

Built end-to-end by me during my industrial training (Nov 2026 – Feb 2027): requirements gathering with the police unit and the finance department, design, build, UAT and live roll-out.

> **Demo video:** [Watch the system walkthrough](https://drive.google.com/file/d/1Lv8mlKY0azwbDL1XrnTYOHLVR-OW0bRj/view?usp=sharing)
>
> Source code is kept private because the system belongs to the organisation. This repository is a showcase only. All screenshots use test data.

---

## Tech stack

| Layer | Technology |
|---|---|
| App | Microsoft Power Apps (canvas app, responsive: phone, tablet, PC) |
| Data | SharePoint Online lists (6 lists) |
| Automation | Power Automate (6 cloud flows) |
| Email | Outlook shared mailbox (Send As) |
| Reports | CSV export to Excel, A4 PDF via OneDrive HTML-to-PDF |
| Language | Power Fx |

## Architecture

```mermaid
flowchart LR
    subgraph Users
        O[PB Officer<br/>phone / tablet]
        A[Admin<br/>PC]
    end

    subgraph PowerApps[Power Apps canvas app]
        S1[New Penalty]
        S2[New Clamping]
        S3[Records]
        S4[Record Payment / Unclamp]
        S5[Weekly Log]
        S6[Collection Report]
        S7[Admin: Manage Cases / Offence List]
        OFF[(Offline queue<br/>on device)]
    end

    subgraph SharePoint[SharePoint Online]
        L1[(ePenalty_Records)]
        L2[(Clamping_Records)]
        L3[(Payments)]
        L4[(Offences_Master)]
        L5[(Users)]
        L6[(Admin_Log)]
    end

    subgraph Flows[Power Automate]
        F1[Send notice + photos]
        F2[Send email]
        F3[Export report to CSV]
        F4[Weekly log to PDF]
        F5[Backup all lists]
    end

    O --> S1 & S2 & S3 & S4 & S5 & S6
    A --> S6 & S7
    S1 & S2 -. no signal .-> OFF -. signal back .-> L1 & L2
    S1 --> L1
    S2 --> L2
    S4 --> L3
    S7 --> L6
    S1 --> F1 --> E[Driver / tenant / company inboxes]
    S4 --> F2 --> E
    S6 --> F3 --> X[Excel file by email]
    S5 --> F4 --> P[A4 PDF]
    S7 --> F5 --> B[CSV backups in SharePoint]
```

## Features

### Officer
- **e-Penalty** in 2 steps: inspection details → findings, photos (up to 4) and signatures
  - **GPS location** captured from the phone, with a map link in the notice
  - Fine looked up from the offence list by 1st / 2nd / 3rd offence
  - Warns the officer when the vehicle, IC or company already has unpaid cases
  - Notice emailed to the driver, the tenant and any other company involved, with photos attached
  - **WhatsApp notice** opened automatically with the case summary, GPS location and amount
- **Clamping** of vehicles, containers or tenants, with photo proof
- **Record payment** at the counter: PB receipt number, bank reference, receipt photo and an "exact amount" check
  - Blocks double payment and sends a "paid — do not pay again" email
- **Unclamp** only after payment (or admin waiver), with an after-photo
- **Offline mode**: penalties and clamps are saved on the phone without signal and sent automatically when signal returns
- **Weekly log** printed as a proper A4 PDF report
- Dashboard: inspections today, awaiting payment, collected today, ready to release, unpaid cases list

### Admin
- Manage cases: edit, cancel or waive with a required reason
  - Every change is stored in an audit log (old value → new value, who, when) and the person is emailed
- Offence list editor (fines per offence level)
- Collection report with Paid / Unpaid / All views and Excel export
  - Text-safe reference numbers, so there is no `E+13` or lost leading zeros
- One-tap backup of every list to CSV

### Quality and performance
- Delegable SharePoint queries (server-side filtering) for fast search on large lists
- Thumbnail images on phones to cut load time on mobile data
- Responsive layout tested on Android, iPhone, tablet and PC
- User Acceptance Test script with about 90 test cases, run with the police unit before go-live

## Screenshots

| | |
|---|---|
| ![Login](screenshots/01-login.png) | ![Dashboard](screenshots/02-dashboard.png) |
| Login | Officer dashboard |
| ![New penalty step 1](screenshots/03-penalty-step1.png) | ![New penalty step 2](screenshots/04-penalty-step2.png) |
| New penalty: details | New penalty: findings and signatures |
| ![Clamping](screenshots/05-clamping.png) | ![Records](screenshots/06-records.png) |
| New clamping | Records |
| ![Record payment](screenshots/07-record-payment.png) | ![Collection report](screenshots/08-collection-report.png) |
| Record payment | Collection report (admin) |
| ![Weekly log](screenshots/09-weekly-log.png) | ![Email notice](screenshots/10-email-notice.png) |
| Weekly inspection log | e-Penalty notice email |

### On the phone: GPS, WhatsApp and email notice

| | | |
|---|---|---|
| ![GPS location](screenshots/11-phone-gps.png) | ![Findings on phone](screenshots/12-phone-step2.png) | ![WhatsApp notice](screenshots/13-whatsapp-notice.png) |
| GPS location on the phone | Findings and fine on the phone | WhatsApp notice to the driver |
| ![Email notice on phone](screenshots/14-email-phone.png) | ![Double payment warning](screenshots/15-email-warning.png) | |
| Email notice with GPS map link | Double-payment warning in the email | |

## What I learned
- Gathering requirements from non-technical users (police officers, finance) and turning change requests into releases
- Designing for weak signal: an offline queue with automatic sync
- SharePoint delegation limits and how to write fast, delegable Power Fx
- Building an audit trail and access by role (Officer / Admin)
- Running UAT and a soft launch, then supporting live users

## Author
**Sairul Ali bin Saiful** · IT student, Universiti Poly-Tech Malaysia (UPTM)
