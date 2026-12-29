# Existing System Analysis

## Overview

The existing setup at DICT Camarines Norte Provincial Office consists of two
separate Google tools:

1. **Visitor logsheet** — a Google Sheets workbook with `Form`, `Data`, and
   `Dashboard` sheets and a Save button.
2. **DICT Online Client Satisfaction Measurement (CSM)** — a separate Google Form.

The details in this section come from the existing-system description supplied by
the project team and recorded in the source repository notes. The actual Google
Sheets/Google Form files are not stored in either repository.

## Existing visitor workflow

```mermaid
flowchart LR
    A[Visitor arrives at DICT office] --> B[Open Google Sheets logsheet]
    B --> C[Go to Form sheet]
    C --> D[Enter date, name, gender, purpose, contact number]
    D --> E[Click Save or press Enter]
    E --> F[Row appears in Data sheet]
    F --> G[Dashboard sheet shows monthly counts]
    A -. optionally .-> H[Open separate Google Form CSM]
    H --> I[Submit satisfaction response to its own responses store]
```

### Logsheet sheets and functions

| Sheet / element | Known behavior |
| --- | --- |
| `Form` sheet | Data-entry form for a visitor |
| `Data` sheet | Stores submitted visitor rows |
| `Dashboard` sheet | Month selector showing total visitors, male, female, and today's visitors |
| Save button | One Save action writes the entry; pressing Enter also submits |
| Usability issue | The old workflow reportedly required clicking outside a text box before saving |

### Logsheet fields

| Field | Existing behavior / allowed values |
| --- | --- |
| Date | Defaults to today |
| Name | Required |
| Gender | `Male`, `Female`, `Others` |
| Purpose | `PSA Appointment`, `eGovPH app Assistance`, `NBI Appointment`, `SSS assistance`, `Others` with a short description |
| Contact number | Philippine mobile format `09XXXXXXXXX` or `+639XXXXXXXXX` |

## Existing CSM form

The separate Google Form is named **DICT Online Client Satisfaction Measurement**.
The fields and content recorded in the project requirements and implemented in the
new survey are:

| Field / content | Known values |
| --- | --- |
| Date | Survey date |
| Age | `18-25`, `26-35`, `36-45`, `46-60`, `60 and above (60 pataas)`; the new system adds `Other` with a short description |
| Sex | `Male`, `Female`, `Prefer not to say` |
| Gender | `Masculine`, `Feminine`, `Non-Binary`, `Prefer Not to Say`, `Other` (the new system requires a description for `Other`) |
| Region of residence | 17 Philippine regions: NCR, CAR, Region I–XIII, BARMM, and the named regions implemented in the prototype |
| Type of service | `External/Serbisyong Panlabas` or `Internal/Serbisyong Panloob` |
| Office visited/concerned | External list has 8 offices; internal list has 7 offices (see below) |
| Comments / suggestions | Added in the prototype (up to 1,000 characters); whether the original Google Form already had a comment item is TODO to verify |
| Confidentiality notice | English notice beginning "This Client Satisfaction Measurement (CSM) survey aims to track the client experience of government offices…"; the prototype also displays a Filipino version and contact points |
| Email | Removed from the prototype CSM in migration `010_remove_csm_email.sql` and related commits. Whether the existing Google Form collected email is not verified in the repository; TODO confirm. |

### Office lists implemented in the prototype

| Service type | Offices |
| --- | --- |
| External/Serbisyong Panlabas | Cybersecurity Bureau; Government Digital Transformation Bureau; ICT Literacy and Competency Development Bureau; Infostructure Management Bureau; Legal Service (External); Postal Regulation Division; Regional Office (External); Consumer Complaint Center |
| Internal/Serbisyong Panloob | Administrative Service; Central Receiving and Releasing Unit; Finance Service; Legal Service (Internal); Management Information Systems Service; Procurement Service; Regional Offices (Internal) |

These lists are seeded into the `offices` lookup table and validated on the server
and client. The actual list in the existing Google Form is not stored in the
repository; TODO verify any differences.

## Limitations of the existing system (as documented in project notes)

- Visitor logging and CSM are separate forms and separate data stores.
- The logsheet has no built-in role-based access, audit trail, or server-side
  validation beyond spreadsheet/form behavior.
- No visitor time tracking (`time_in`, `time_out`) or visit-duration reporting in
  the existing logsheet.
- No direct link between a visitor log row and a CSM response; the prototype keeps
  them separate by design for privacy.
- Reporting is limited to the dashboard month summary; there is no forecast,
  aggregate export workflow, or legacy import tooling in the prototype's sense.
- The old data-entry flow reportedly required an extra click outside a text box
  before saving, adding friction.
- Email collection in the CSM (if present in the old form) is unnecessary for the
  survey's purpose; the prototype explicitly removed email.

## How the prototype maps to the existing system

```mermaid
flowchart TB
    subgraph Existing[Existing tools]
        GS[Google Sheets: Form, Data, Dashboard]
        GF[Google Form: DICT Online CSM]
    end
    subgraph New[Prototype]
        PUB[Public landing page: Time In / Time Out]
        CSM[Public CSM survey]
        STAFF[Staff Visitor Log]
        DASH[Admin Dashboard + CSM + Forecast + Exports]
        DB[(PostgreSQL)]
    end
    GS -. side-by-side official record .-> PUB
    GF -. separate survey .-> CSM
    PUB --> DB
    CSM --> DB
    STAFF --> DB
    DB --> DASH
    GS -. remains official .-> GS
```

During the side-by-side deployment, the Google Sheets logsheet remained the
official record. A DICT employee filled the official logsheet and entered the
consented details into the prototype. See
[`../10_deployment/deployment_record.md`](../10_deployment/deployment_record.md).
