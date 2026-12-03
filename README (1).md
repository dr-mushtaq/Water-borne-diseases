# Hospital-Connected Disease Surveillance and Early-Warning Platform

![Status](https://img.shields.io/badge/status-FYP%20project%20brief-blue)
![Scope](https://img.shields.io/badge/scope-2%20semesters-green)
![Domain](https://img.shields.io/badge/domain-public%20health%20informatics-informational)
![Licence](https://img.shields.io/badge/code-MIT-lightgrey)
![Data](https://img.shields.io/badge/data-restricted%20%2F%20de--identified-red)

A complete, buildable final-year project (FYP) package: connect hospital and laboratory data feeds into a
canonical surveillance warehouse, run statistical aberration detection on weekly disease counts, and raise
reviewed early-warning signals to district health officers.

> **This README is the condensed, navigable version.** The full architecture, requirements, data design,
> roadmap, test plan, ethics review and grading rubric live in the companion Word document
> **`Hospital-Connected-Disease-Surveillance-Platform.docx`**.

---

## Table of contents

1. [Read this first: what the starting data actually is](#1-read-this-first-what-the-starting-data-actually-is)
2. [Problem statement](#2-problem-statement)
3. [Scope and out-of-scope](#3-scope-and-out-of-scope)
4. [Project variants — pick one slice](#4-project-variants--pick-one-slice)
5. [Architecture](#5-architecture)
6. [Data architecture](#6-data-architecture)
7. [Early-warning and analytics design](#7-early-warning-and-analytics-design)
8. [Technology stack](#8-technology-stack)
9. [API design](#9-api-design)
10. [UI/UX screens](#10-uiux-screens)
11. [Security, privacy and ethics](#11-security-privacy-and-ethics)
12. [Roadmap — 28-week schedule](#12-roadmap--28-week-schedule)
13. [Test plan](#13-test-plan)
14. [Deployment and DevOps](#14-deployment-and-devops)
15. [Project structure](#15-project-structure)
16. [Quick start](#16-quick-start)
17. [Resources](#17-resources)
18. [Risks, assumptions, glossary](#18-risks-assumptions-glossary)
19. [Evaluation rubric](#19-evaluation-rubric)

---

## 1. Read this first: what the starting data actually is

The upstream repository `dr-mushtaq/Water-borne-diseases` was read on **2026-12-03**. Below is an honest
assessment. **Do not assume the data is usable as-is — it is not.** Week 1 of this project is remediation,
not modelling.

### What exists

| Asset | Reality |
|---|---|
| `Datasets/Malyria_2-21-2021.csv` | ~4.4 MB, **22,916 rows × 19 columns**. Lab test records. |
| `Datasets/Typhoid_2-21-2021.csv` | **68,624 rows × 19 columns**, identical schema. Too large to fetch over plain HTTP in one request. |
| 5 Jupyter notebooks (Colab exports) | Cleaning + EDA; one trains Random Forest / ExtraTrees. |
| `Dashboard/app.py`, `Dashboard/Model.py` | Flask + MySQL prototype. **Does not run as written.** |
| `Diagram/` | 18 PNG/JPG confusion matrices and ROC curves for five classifiers. |
| `Final Paper/`, `Student Proposal/` | Prior write-ups (`.docx`, `.pdf`, `.gdoc`). |
| `Implementation/`, `Statistical ResultS/` | **Empty** — only a placeholder `readme`. |

Raw column header (verbatim, 19 fields, first one unnamed):

```text
,SECTION_NO,MRNO,PATIENT_NAME,FATHER_NAME,HUSBAND_NAME,NIC_NEW,REFERRED_FROM,AGE,
GENDER,NO_OF_ADMISSION,DISTRICT,TEHSIL,REPORT_VERIFIED,CPT_ID,RESULT_VALUE,
CPT_ID,SECTION_NO,RESULT_TEXT
```

### 🚨 Finding 1 — the public repository contains identifiable patient data

`PATIENT_NAME`, `FATHER_NAME`, `HUSBAND_NAME`, `NIC_NEW` (13-digit national ID) and `MRNO` are present in a
**public** repository. Under any reasonable reading of HIPAA Safe Harbor, GDPR Art. 4(1), or ordinary
research ethics, this is a disclosure of personal health data.

**Required remediation before any student work starts** (supervisor action, not student action):

1. Make the repository private, or remove the dataset files entirely.
2. Deleting the file is **not enough** — the data remains in git history. Purge with
   [`git filter-repo`](https://github.com/newren/git-filter-repo) and force-push, then rotate the repository.
3. Re-publish only a de-identified extract (see §6.3), or keep raw data off GitHub entirely and distribute it
   under a data-sharing agreement.
4. Note in the project record that the exposure occurred; your ethics committee will ask.

Students in this project work **only** with the de-identified extract or synthetic data. This is a hard rule.

### 🚨 Finding 2 — the existing models solve the wrong problem

The notebooks train classifiers to predict **whether an individual test will be positive**, from age, gender
and district. That is a *diagnostic triage* task. Outbreak early warning is a *population-level temporal*
task: "is this week's count for this district higher than the historical baseline predicts?"

A model that predicts individual positivity at 84% accuracy tells you nothing about whether an outbreak is
starting. **This platform must be re-cast around aggregated time series**, not individual classification.
This is the single most important architectural decision in the project.

Additionally, the reported accuracies are not trustworthy: the notebooks **oversample before the train/test
split**, so duplicated rows leak into the test set. Re-measure with a time-based split before quoting any
figure.

### Finding 3 — data quality defects, item by item

| # | Defect | Evidence | Fix (see §6.4) |
|---|---|---|---|
| D1 | Direct identifiers present | `PATIENT_NAME`, `NIC_NEW`, `MRNO` | Drop; hash `MRNO` to a facility-salted pseudonym |
| D2 | Duplicate column names | `CPT_ID` ×2, `SECTION_NO` ×2 | Rename on ingest (`cpt_id_primary`, `cpt_id_secondary`) |
| D3 | `AGE` is free text | `"34 Year(s)"`, `"5 Year(s)"` | Regex parse → integer years + unit; months/days exist in paediatrics |
| D4 | No clean date column | `REPORT_VERIFIED` = `"11/12/2020 10:46:53 A11P11"` — timestamp with a lab-station code appended | Strip suffix, parse, **resolve the `MM/DD` vs `DD/MM` ambiguity explicitly** |
| D5 | Missing dates | 796 null in malaria, 1,287 in typhoid | Exclude from time series; report exclusion rate |
| D6 | `NIC_NEW` stored as float | `1.310163e+12` — precision already lost | Irrelevant after D1; evidence the file passed through Excel |
| D7 | Geography is free text | `"havelia"` vs `"Havelian"`; `"Batgram"` vs `"Batagram"` | Controlled vocabulary + fuzzy match to a district/tehsil reference table |
| D8 | Mostly-empty columns | `FATHER_NAME`, `HUSBAND_NAME`, `NIC_NEW`, `REFERRED_FROM` | Drop |
| D9 | Rows are tests, not patients | Repeat tests share `MRNO` | Define case definition; de-duplicate within an episode window (e.g. 28 days) |
| D10 | Near-duplicate rows | Same `SECTION_NO`, differing only by timestamp | Deterministic dedupe key |
| D11 | `GENDER` includes `"Neuter"` | Data-entry artefact | Map to `unknown`; do not silently drop |
| D12 | Result encoding inconsistent | Malaria `Positive`/`Negative`; typhoid `POSITIVE`/`NEGATIVE` | Normalise case; map to a `result_code` enum |
| D13 | Date range disputed | README says 2017–2020; rows observed into 2021 | Derive the true range from data, not documentation |

### Finding 4 — what is missing entirely

These gaps constrain what the project can honestly claim. Each has a documented workaround.

| Missing | Why it matters | Workaround |
|---|---|---|
| **Population denominators** | Cannot compute incidence rate; raw counts confound outbreaks with testing-volume changes | Monitor **test positivity** alongside counts; require *both* to move before signalling. Pull district populations from [PBS](https://www.pbs.gov.pk/) census tables as a stretch goal |
| **A second facility** | Single-site data cannot detect a district-wide signal that bypasses this hospital | Design the schema multi-facility from day one; populate extra facilities with the synthetic generator (§6.5) |
| **Labelled outbreak periods** | **You cannot evaluate a detector without ground truth** | Simulation-based evaluation: inject known outbreaks into synthetic baselines (§7.4). This is non-negotiable |
| **Water-source / WASH data** | The repo is titled "water-borne" but holds no water-quality data | Either drop the water framing, or add a manual water-sample entry module as Variant D's stretch goal |
| **Sub-tehsil geography (UC, GPS)** | Spatial clustering at district level is coarse — KP has ~35 districts | Run space-time scan at tehsil level; state the resolution limit plainly |
| **Lab method / test type** | Malaria RDT vs microscopy vs PCR have different sensitivity | Record `test_method` in the canonical schema; mark historical rows `unknown` |
| **Outcome, severity, admission status** | Cannot measure clinical burden | Out of scope; keep the column, leave it null |
| **Data dictionary** | `readme` files in the repo are empty (1 byte) | §6.2 of this document *is* the data dictionary |

### Baseline sufficiency — the honest arithmetic

Aberration detection methods such as Farrington need **≥3 years of baseline** before they produce a usable
threshold. The data spans roughly 2017 to early 2021 — about **210 ISO weeks**.

```text
210 weeks total
 -156 weeks consumed as Farrington baseline (3 years)
 ------
  ~54 weeks available for retrospective evaluation on real data
```

Fifty-four weekly observations at district level is **thin but workable** for a demonstration, and far too
thin for a publishable performance claim. Hence: **synthetic data is the primary evaluation substrate; real
data is the realism check.** Say this explicitly in your thesis — examiners reward the honesty.

---

## 2. Problem statement

Malaria and typhoid remain endemic across much of Pakistan, with sharp seasonal peaks and localised
outbreaks. Laboratory confirmation happens at hospitals; the information that an outbreak is beginning is
therefore *already in hospital systems*, days to weeks before it reaches district health departments through
paper-based reporting.

Current reporting is retrospective, manual, weekly-at-best, and aggregated so heavily that early signals are
smoothed away. By the time a district health officer sees a trend, the outbreak is established.

**The gap:** no automated path from hospital laboratory result → cleaned, standardised surveillance record →
statistical baseline comparison → reviewed alert to the officer who can act.

**What this project builds:** that path, end to end, at a scale a student team can deliver and defend.

**Success means:** given a weekly stream of lab-confirmed cases, the platform detects a simulated outbreak
with ≥80% probability of detection at ≤1 false alarm per district per year, within 2 weeks of onset, and
surfaces it to a district officer with enough context to act.

---

## 3. Scope and out-of-scope

### In scope

- Ingestion of laboratory-confirmed malaria and typhoid results from one or more facilities via **HL7 v2.5.1
  ORU^R01**, **FHIR R4**, **CSV batch upload**, and a **manual web entry form** (the fallback that makes the
  system deployable in low-connectivity districts).
- Edge **de-identification** before data reaches the analytics store.
- A canonical, versioned, documented surveillance data model with automated data-quality gates.
- Weekly **aberration detection** (threshold, EWMA, CUSUM, Farrington/Noufaily) on district × disease counts
  and positivity.
- **Spatio-temporal cluster detection** (Kulldorff space-time permutation scan) at tehsil resolution.
- A **human-in-the-loop triage workflow**: algorithmic *signals* become *alerts* only after an epidemiologist
  verifies them.
- Role-based dashboard: facility, district, provincial views; map, epidemic curve, signal queue.
- Notification by in-app queue and e-mail; SMS as an optional integration.
- A reproducible **synthetic data generator** with injectable outbreaks, used for evaluation.
- Full evaluation harness: POD, false-alarm rate, timeliness.

### Explicitly out of scope

| Out of scope | Why |
|---|---|
| Live connection to a production hospital HIS | Needs institutional IT approval and a contract no student team can obtain in 28 weeks. Use a **HAPI FHIR test server** and a **Mirth Connect** channel against synthetic HL7 messages. |
| Individual patient diagnosis or treatment recommendation | Clinical decision support is a regulated medical device in most jurisdictions. The platform reports *population* signals only. |
| Automated public alerting (SMS blast to citizens) | A false positive broadcast to the public causes real harm. Alerts go to named health officials only. |
| Real patient data without ethics approval | See §11. Non-negotiable. |
| Genomic / pathogen sequencing integration | Different data domain entirely. |
| Water-quality sensor networks (IoT) | Attractive but it is a separate FYP; see Variant D stretch goal. |
| National-scale deployment, HA, multi-region | Single-VM Docker Compose is the correct deployment target. |
| Mobile native apps | Responsive web is sufficient; a PWA is a stretch goal. |
| Predicting *who* will get sick | Wrong problem — see Finding 2. |

---

## 4. Project variants — pick one slice

Seven variants. Each is a complete, defensible FYP on its own. They are separated by **owned artefacts** and
joined by **three frozen contracts**, so independent teams do not collide.

### The three contracts (frozen in week 4, changed only by written agreement)

1. **`canonical.surveillance_event`** — the canonical record schema (§6.2).
2. **`openapi.yaml`** — the REST contract (§9).
3. **`signal.schema.json`** — the detection-output contract (§7.5).

A team that respects the contracts can develop, test and demo *entirely alone*, using fixture files for the
other side.

```mermaid
flowchart LR
    B["<b>B</b> · Interop<br/>gateway<br/>HL7/FHIR + de-ID"] -->|canonical events| A
    A["<b>A</b> · Data platform<br/>warehouse + DQ + ETL"] -->|weekly aggregates| C
    A --> D
    C["<b>C</b> · Detection engine<br/>EWMA/CUSUM/Farrington"] -->|signal.json| E
    D["<b>D</b> · Spatio-temporal<br/>scan + geo-viz"] -->|signal.json| E
    E["<b>E</b> · Alerting, triage,<br/>RBAC, notification"] --> F
    F["<b>F</b> · Dashboard<br/>& reporting"]
    G["<b>G</b> · Forecasting<br/>1–4 week ahead"] --> F
    A --> G
    S(["<b>S</b> · Synthetic data<br/>generator — shared"]) -.-> A
    S -.-> C
    S -.-> D
```

| Variant | Title | Owns | Consumes | Must not touch | Headline deliverable |
|---|---|---|---|---|---|
| **A** | Canonical data platform & quality engineering | PostgreSQL schema, ETL, dbt models, Great Expectations suites, data dictionary | Raw CSVs, gateway output | Detection logic, UI | A warehouse that turns 91k dirty rows into an auditable weekly time series, with a DQ report |
| **B** | Hospital interoperability gateway | HL7 v2 parser, FHIR R4 facade, de-identification service, manual-entry form | Synthetic HL7/FHIR messages | Warehouse internals | A gateway that accepts an `ORU^R01`, a FHIR `DiagnosticReport` and a web form, and emits identical canonical events |
| **C** | Aberration detection engine & benchmark | Detector implementations, evaluation harness, parameter tuning, `signal.schema.json` | Weekly aggregates (or fixtures) | Ingestion, UI | A benchmarked comparison of 5 detectors on simulated outbreaks, with a defended recommendation |
| **D** | Spatio-temporal hotspot detection & mapping | Space-time scan integration, PostGIS geometry, choropleth + cluster map | Weekly aggregates, boundary files | Temporal detectors | A map that identifies a tehsil-level cluster and quantifies its significance |
| **E** | Alerting, triage workflow & access control | Signal→alert state machine, RBAC, audit log, notification adapters | `signal.json` | Detection maths | A workflow where an epidemiologist triages a signal and a district officer receives a verified alert |
| **F** | Surveillance dashboard & reporting | React/Streamlit UI, epidemic curves, weekly PDF bulletin generator | REST API | Backend logic | A dashboard a district officer can use unaided, plus an auto-generated weekly bulletin |
| **G** | Short-horizon case forecasting | Forecast models (SARIMA, Prophet, gradient boosting), backtesting harness | Weekly aggregates | Detection engine | A 1–4 week-ahead forecast with honest backtested intervals, benchmarked against a seasonal-naïve baseline |
| **S** | *(Shared asset, built by whoever starts first; ~2 weeks)* | Synthetic generator with injectable outbreaks | — | — | Reproducible, seeded, labelled datasets everyone evaluates against |

**Single-student projects:** A+C is the strongest standalone combination (you build the pipeline and the
thing that makes it valuable). B+E is the strongest "systems engineering" alternative. F alone is thin unless
it includes the bulletin generator and a usability study.

**Supervisor note:** do not let two teams take C and G. They look different but they will both spend the
semester on time-series modelling and their vivas will overlap.

---

## 5. Architecture

### 5.1 Context diagram (C4 level 1)

```mermaid
flowchart TB
    subgraph Actors["People"]
        LT["Lab technician<br/>(facility)"]
        DSO["Disease surveillance officer<br/>(district)"]
        EPI["Epidemiologist<br/>(provincial)"]
        ADM["System administrator"]
    end

    subgraph Ext["External systems"]
        HIS["Hospital HIS / LIS<br/>HL7 v2.5.1 ORU^R01"]
        FHIRSRV["FHIR R4 server<br/>DiagnosticReport"]
        GEO["Boundary data<br/>geoBoundaries / OSM"]
        SMTP["SMTP / SMS gateway"]
    end

    PLAT["<b>Disease Surveillance &<br/>Early-Warning Platform</b>"]

    HIS -->|lab results| PLAT
    FHIRSRV -->|pull / subscribe| PLAT
    LT -->|manual entry fallback| PLAT
    GEO -->|admin boundaries| PLAT
    PLAT -->|verified alerts| SMTP
    SMTP --> DSO
    PLAT <-->|triage signals| EPI
    PLAT -->|dashboards, bulletins| DSO
    ADM -->|users, roles, config| PLAT
```

### 5.2 Container view (C4 level 2)

```mermaid
flowchart TB
    subgraph Edge["Edge — inside the hospital network"]
        MLLP["MLLP listener<br/>HL7 v2 ORU^R01"]
        FHIRF["FHIR facade<br/>HAPI FHIR R4"]
        UPL["CSV batch uploader"]
        FORM["Manual entry form"]
        DEID["<b>De-identification service</b><br/>hash MRN · drop names<br/>bucket age · generalise geo"]
        MLLP --> DEID
        FHIRF --> DEID
        UPL --> DEID
        FORM --> DEID
    end

    subgraph Core["Core platform — district/provincial server"]
        API["REST API<br/>FastAPI + OpenAPI 3.1"]
        ETL["ETL / transform<br/>Python + dbt"]
        DQ["Data-quality gate<br/>Great Expectations"]
        DB[("PostgreSQL 16<br/>+ PostGIS<br/>staging · canonical · marts")]
        DET["Detection scheduler<br/>EWMA · CUSUM · Farrington"]
        SCAN["Spatio-temporal scan<br/>SaTScan / pysatscan"]
        ALERT["Alert & triage service<br/>state machine + RBAC"]
        AUD[("Audit log<br/>append-only")]
    end

    subgraph Pres["Presentation"]
        UI["Web dashboard<br/>React + MapLibre"]
        BULL["Weekly bulletin<br/>PDF generator"]
    end

    DEID -->|canonical event JSON| API
    API --> DQ --> ETL --> DB
    DB --> DET --> ALERT
    DB --> SCAN --> ALERT
    ALERT --> API
    API --> UI
    DB --> BULL
    API --> AUD
    ALERT --> AUD
```

### 5.3 Data flow — one lab result, end to end

```mermaid
sequenceDiagram
    autonumber
    participant LIS as Hospital LIS
    participant GW as Gateway + de-ID
    participant API as REST API
    participant DQ as DQ gate
    participant DB as Warehouse
    participant DET as Detector (weekly cron)
    participant EPI as Epidemiologist
    participant DSO as District officer

    LIS->>GW: ORU^R01 (MRN, name, NIC, result)
    GW->>GW: strip identifiers, hash MRN,<br/>age→band, date→ISO week
    GW->>API: POST /v1/events (canonical, pseudonymous)
    API->>DQ: validate against expectation suite
    alt passes
        DQ->>DB: insert into canonical.surveillance_event
    else fails
        DQ->>DB: insert into quarantine.rejected_event + reason
        DQ-->>GW: 422 with defect list
    end
    Note over DET: every Monday 02:00
    DET->>DB: read 3-year baseline + current week
    DET->>DET: Farrington + EWMA + CUSUM
    DET->>API: POST signal.json (score, threshold, method)
    API->>EPI: signal appears in triage queue
    EPI->>API: verify / dismiss / escalate (+ reason, logged)
    API->>DSO: verified alert — email + dashboard
    DSO->>API: acknowledge, record field action
```

### 5.4 Deployment view

```mermaid
flowchart LR
    subgraph HOSP["Hospital network (trusted)"]
        direction TB
        H1["Docker host<br/>gateway + de-ID<br/>2 vCPU / 4 GB"]
    end
    subgraph DHO["District health office / cloud VM"]
        direction TB
        D1["Docker Compose stack<br/>4 vCPU / 16 GB / 200 GB SSD"]
        D1a["api · worker · scheduler"]
        D1b["postgres + postgis"]
        D1c["nginx (TLS) · grafana"]
        D1 --- D1a
        D1 --- D1b
        D1 --- D1c
    end
    subgraph CI["GitHub"]
        G1["Actions: lint · test · build · scan"]
        G2["GHCR image registry"]
    end
    H1 -->|HTTPS, mTLS, outbound only| D1
    G1 --> G2 --> D1
    U["Officers' browsers"] -->|HTTPS| D1
```

**Why outbound-only from the hospital:** hospital IT will not open an inbound port. The edge gateway pushes;
the core never dials in. This single decision is what makes the design deployable in practice, and it is
worth a paragraph in your thesis.

---

## 6. Data architecture

### 6.1 Source → canonical mapping

| Source column | Canonical field | Transformation | Notes |
|---|---|---|---|
| *(unnamed index)* | — | drop | Excel export artefact |
| `SECTION_NO` | `lab_section_code` | trim, upper | Duplicate column — take first |
| `SECTION_NO` (2nd) | `lab_section_code_alt` | trim | Retained for provenance only |
| `MRNO` | `patient_pseudonym` | `HMAC-SHA256(mrno, facility_salt)` → 64 hex | **Never stored in clear** |
| `PATIENT_NAME` | — | **drop at edge** | Direct identifier |
| `FATHER_NAME` | — | **drop at edge** | Direct identifier, ~empty |
| `HUSBAND_NAME` | — | **drop at edge** | Direct identifier, ~empty |
| `NIC_NEW` | — | **drop at edge** | National ID — highest-risk field |
| `REFERRED_FROM` | `referral_source` | trim, null-if-blank | ~empty in source |
| `AGE` | `age_years`, `age_band` | regex `(\d+)\s*(Year\|Month\|Day)` → years; band to `<1, 1-4, 5-14, 15-24, 25-44, 45-64, 65+` | Only the band leaves the edge |
| `GENDER` | `sex` | map `M/Male→male`, `F/Female→female`, `Neuter/other→unknown` | Do not drop `Neuter` rows |
| `NO_OF_ADMISSION` | `admission_sequence` | to int, null on parse failure | |
| `DISTRICT` | `district_code` | fuzzy-match to reference table, else quarantine | Controlled vocabulary |
| `TEHSIL` | `tehsil_code` | title-case, fuzzy-match (`havelia`→`Havelian`) | Match threshold ≥0.88, below → manual review |
| `REPORT_VERIFIED` | `specimen_datetime`, `iso_year`, `iso_week` | strip trailing `A\d+P\d+`, parse, **document the date order decision** | 796/1,287 nulls → excluded, counted |
| `CPT_ID` | `test_code` | map to local test dictionary; LOINC where known | Duplicate column — take first |
| `CPT_ID` (2nd) | `test_code_alt` | provenance only | |
| `RESULT_VALUE` | `result_value_raw` | trim | `"N"`, numeric, or blank |
| `RESULT_TEXT` | `result_code` | upper, map → `POSITIVE / NEGATIVE / INDETERMINATE / UNKNOWN` | Fixes the `Positive`/`POSITIVE` split |
| *(derived)* | `disease` | from source file / `test_code` | `malaria` \| `typhoid` |
| *(derived)* | `facility_id` | constant per feed | Enables multi-facility from day 1 |
| *(derived)* | `test_method` | `unknown` for historical rows | RDT / microscopy / culture / PCR going forward |
| *(derived)* | `ingested_at`, `source_system`, `source_row_hash` | pipeline metadata | Lineage and idempotency |

**On the date-order ambiguity (D4):** `"3/24/2017"` is unambiguously `MM/DD`, because there is no month 24.
Scan the whole column for any day-component > 12; if found, the format is `MM/DD/YYYY` throughout. Write this
check as a test, not a comment. If the column is genuinely ambiguous, the honest move is to exclude affected
rows and say so.

### 6.2 Canonical schema (ERD)

```mermaid
erDiagram
    FACILITY ||--o{ SURVEILLANCE_EVENT : reports
    DISTRICT ||--o{ TEHSIL : contains
    TEHSIL ||--o{ SURVEILLANCE_EVENT : "located in"
    DISEASE ||--o{ SURVEILLANCE_EVENT : classifies
    SURVEILLANCE_EVENT }o--|| WEEKLY_AGGREGATE : "rolls up to"
    WEEKLY_AGGREGATE ||--o{ SIGNAL : "evaluated by"
    SIGNAL ||--o| ALERT : "promoted to"
    ALERT ||--o{ ALERT_ACTION : "acted on by"
    APP_USER ||--o{ ALERT_ACTION : performs
    ROLE ||--o{ APP_USER : grants

    FACILITY {
        uuid facility_id PK
        text name
        text facility_type
        text district_code FK
        text hl7_sending_facility
        bytea pseudonym_salt
    }
    DISTRICT {
        text district_code PK
        text name
        text province
        int population_census
        geometry boundary
    }
    TEHSIL {
        text tehsil_code PK
        text district_code FK
        text name
        geometry boundary
        point centroid
    }
    DISEASE {
        text disease_code PK
        text name
        int incubation_days_p50
        text case_definition_url
    }
    SURVEILLANCE_EVENT {
        uuid event_id PK
        char64 patient_pseudonym
        uuid facility_id FK
        text tehsil_code FK
        text disease_code FK
        date specimen_date
        int iso_year
        int iso_week
        text age_band
        text sex
        text test_code
        text test_method
        text result_code
        text source_row_hash UK
        timestamptz ingested_at
    }
    WEEKLY_AGGREGATE {
        int iso_year PK
        int iso_week PK
        text district_code PK
        text disease_code PK
        int tests_total
        int cases_positive
        numeric positivity_rate
        int population_denominator
    }
    SIGNAL {
        uuid signal_id PK
        int iso_year
        int iso_week
        text district_code
        text disease_code
        text method
        numeric observed
        numeric expected
        numeric threshold
        numeric score
        text severity
        timestamptz generated_at
    }
    ALERT {
        uuid alert_id PK
        uuid signal_id FK
        text status
        text verified_by
        text rationale
        timestamptz verified_at
    }
    ALERT_ACTION {
        uuid action_id PK
        uuid alert_id FK
        uuid user_id FK
        text action_type
        text notes
        timestamptz performed_at
    }
    APP_USER {
        uuid user_id PK
        text email
        text role_code FK
        text scope_district
    }
    ROLE {
        text role_code PK
        text description
        jsonb permissions
    }
```

**Design notes worth defending in a viva:**

- `WEEKLY_AGGREGATE` is a *materialised* table, not a view. Detection runs against a frozen snapshot so a
  signal is reproducible months later — a late-arriving record must not silently change last month's result.
- `source_row_hash` is unique: re-ingesting the same file is idempotent.
- `patient_pseudonym` is salted **per facility**, so the same person at two hospitals does not link. This
  weakens duplicate detection and strengthens privacy; name the trade-off in your report rather than hiding it.
- `population_denominator` is nullable. Nullable is honest — see Finding 4.

### 6.3 De-identification rules (applied at the edge, before transmission)

Modelled on the **HIPAA Safe Harbor** 18-identifier approach (45 CFR §164.514(b)(2)), adapted to the data at
hand:

| Rule | Action |
|---|---|
| Names (patient, father, husband) | Remove |
| National ID (`NIC_NEW`) | Remove |
| Medical record number | Replace with `HMAC-SHA256(mrn, per-facility salt)`; salt never leaves the edge |
| Dates | Keep **specimen date only**; drop time-of-day. (Full date is retained deliberately — weekly surveillance is useless without it. This is a documented deviation from Safe Harbor; justify it in the ethics application.) |
| Ages | Band; ages >89 collapse to `65+` |
| Geography | Tehsil level only; no addresses, no GPS |
| Free text | Not transmitted at all |
| Small-cell suppression | Any published cell with 1–4 cases is displayed as `<5` |

### 6.4 ETL pipeline

```mermaid
flowchart LR
    R["raw/<br/>immutable landing"] --> P1["profile<br/>row count, nulls,<br/>cardinality, date range"]
    P1 --> P2["structural fix<br/>dedupe column names,<br/>drop index col"]
    P2 --> P3["de-identify<br/>drop/hash identifiers"]
    P3 --> P4["parse & type<br/>age, date, result"]
    P4 --> P5["standardise geo<br/>fuzzy → reference table"]
    P5 --> P6["de-duplicate<br/>row hash + 28-day<br/>episode window"]
    P6 --> GATE{"Great<br/>Expectations<br/>gate"}
    GATE -->|pass| C["canonical.<br/>surveillance_event"]
    GATE -->|fail| Q["quarantine.<br/>rejected_event<br/>+ reason"]
    C --> M["marts.<br/>weekly_aggregate"]
    Q --> RPT["DQ report<br/>published weekly"]
    M --> RPT
```

### 6.5 Data-quality rules (implement as executable expectations)

| ID | Rule | Severity |
|---|---|---|
| DQ-01 | `specimen_date` not null, within `[2015-01-01, today]` | reject row |
| DQ-02 | `result_code` ∈ {POSITIVE, NEGATIVE, INDETERMINATE, UNKNOWN} | reject row |
| DQ-03 | `age_years` ∈ `[0, 120]` | reject row |
| DQ-04 | `district_code` exists in reference table | quarantine for review |
| DQ-05 | `tehsil_code` belongs to its `district_code` | quarantine |
| DQ-06 | `source_row_hash` unique | drop as duplicate, count |
| DQ-07 | No column matching a name/NIC pattern reaches canonical | **fail the whole batch, page a human** |
| DQ-08 | Weekly `tests_total` within 5× the trailing 52-week median | warn — possible feed break or backlog dump |
| DQ-09 | `positivity_rate` ∈ `[0, 1]` and `cases_positive ≤ tests_total` | reject aggregate |
| DQ-10 | Zero-case weeks are explicit rows, not absent rows | auto-fill, flag |
| DQ-11 | `≥95%` of rows in a batch pass DQ-01…03 | fail batch below threshold |
| DQ-12 | Reporting delay (`ingested_at − specimen_date`) p95 ≤ 7 days | warn |

**DQ-10 matters more than it looks.** A missing week and a zero-case week are different facts; most
detectors treat absent rows as "no data" and silently shrink the baseline, which quietly inflates the
false-alarm rate. Fill zeros explicitly.

### 6.6 Synthetic data generator (shared asset `S`)

Real data gives realism; synthetic data gives **ground truth**. You need both.

```python
# Conceptual model — implement as `tools/synthgen/generate.py`, seeded and reproducible.
#
# For each (district d, disease k, ISO week t):
#
#   log(mu[d,k,t]) = beta0[d,k]                       # district baseline level
#                  + trend[d,k] * t                   # slow secular trend
#                  + A[k]*sin(2*pi*t/52) + B[k]*cos(2*pi*t/52)   # annual seasonality
#                  + A2[k]*sin(4*pi*t/52) + B2[k]*cos(4*pi*t/52) # semi-annual harmonic
#                  + outbreak[d,k,t]                  # injected signal, 0 when absent
#
#   cases[d,k,t] ~ NegativeBinomial(mean=mu, dispersion=phi)   # phi captures overdispersion
#
# Outbreak shapes to inject (label every one — this is the ground truth):
#   - "spike"      : single-week multiplier, 2x-5x
#   - "log-linear" : ramp over 3-8 weeks to a 1.5x-4x peak, then decay
#   - "plateau"    : sustained 1.8x for 4-10 weeks
#   - "spatial"    : correlated ramp across 2-4 adjacent tehsils (for Variant D)
#
# Also simulate the nuisances that break naive detectors:
#   - reporting delay (right-truncation of the most recent 1-2 weeks)
#   - a facility going offline for 3 weeks
#   - a testing-capacity doubling (counts rise, positivity does not)  <-- the key confounder
#   - public-holiday weeks with depressed testing
```

Parameters are fitted to the real data where possible (seasonal amplitude, baseline level, dispersion) so the
synthetic series is *plausible*, not arbitrary. Ship `outbreaks.csv` listing every injected event with
district, start week, end week and shape — that file is your answer key.

---

## 7. Early-warning and analytics design

### 7.1 What is being monitored

Two series per (district, disease), both required to move before a signal is raised:

- **Count** — `cases_positive` per ISO week.
- **Positivity** — `cases_positive / tests_total`.

Counts alone are confounded by testing volume (a new lab doubles cases without any epidemiological change).
Positivity alone is confounded by testing *criteria* (if only severe cases are tested, positivity rises while
incidence does not). Requiring both is cheap and removes the most common false-alarm source in real
deployments.

### 7.2 Detector ladder — build in this order

| Tier | Method | What it is | Effort | Build in |
|---|---|---|---|---|
| 0 | **Seasonal-naïve baseline** | Compare to the same week last year | trivial | Week 1 — this is your benchmark floor; any method that cannot beat it is not worth shipping |
| 1 | **Fixed/percentile threshold** | Flag if count > 95th percentile of the same calendar week across prior years | low | Sprint 1 |
| 2 | **EWMA** | Exponentially weighted moving average; flag when the residual exceeds *k* σ | low | Sprint 1 |
| 3 | **CUSUM** | Cumulative sum of deviations; detects small sustained shifts, which EWMA misses | medium | Sprint 2 |
| 4 | **Farrington / Noufaily** | Quasi-Poisson GLM on a seasonal reference window, with overdispersion and past-outbreak down-weighting. The de-facto standard at ECDC and UKHSA | medium-high | Sprint 2–3 — **the recommended default** |
| 5 | **Space-time permutation scan** | Kulldorff's statistic; finds clusters in space *and* time without needing a population denominator | high | Variant D |
| 6 | **Endemic-epidemic (`hhh4`)** | Held/Höhle framework separating endemic baseline from epidemic autoregression and spatial spread | high | Stretch / MSc level |
| 7 | **ML (gradient boosting, LSTM)** | Learned residual models | high | **Only after Tier 4 is working and benchmarked** |

**Why Farrington is the recommended default:** it handles seasonality, overdispersion and secular trend;
it down-weights past outbreak periods so last year's epidemic does not raise this year's threshold; it has a
reference implementation in the R `surveillance` package; and it is what national agencies actually use, so
your examiner can place it. The Noufaily 2013 refinement fixes Farrington's known weakness with low counts —
relevant here, because tehsil-level weekly counts are often single digits.

**On machine learning (read this before you reach for an LSTM):** Tier 7 is where most FYPs go wrong. With
~210 weekly observations per district you have a few hundred training points and a handful of labelled
outbreaks. A deep model cannot learn a seasonal baseline from that; it will memorise. A credible ML
contribution here is *not* "replace Farrington with an LSTM" — it is one of:
(a) learning the dispersion parameter across districts via a hierarchical model;
(b) a classifier over *detector outputs* (ensemble stacking) to cut false alarms;
(c) using ML to impute missing weeks or forecast testing volume, feeding the statistical detector.
Those are defensible. "We got 92% accuracy" is not.

### 7.3 Detection pseudocode (Farrington-style, the shape you will implement)

```text
for each (district d, disease k, current week t0):

    # 1. Build the reference set: same calendar window in each of b previous years
    ref_weeks = { t0 - 52*y + w : y in 1..b , w in -h..+h }     # b=3..5, h=3
    ref = aggregates[d, k, ref_weeks]

    # 2. Exclude weeks already flagged as outbreak (re-weighting, 2 passes)
    fit  = quasipoisson_glm( count ~ 1 + trend , data = ref )
    resid = anscombe_residuals(fit)
    weights = 1 / max(1, resid^2)        # down-weight past outbreaks
    fit  = quasipoisson_glm( count ~ 1 + trend , data = ref , weights = weights )

    # 3. Predict expectation and an upper threshold for t0
    mu_hat   = predict(fit, t0)
    phi      = max(1, dispersion(fit))               # overdispersion
    U        = threshold_2_3_power(mu_hat, phi, alpha = 0.005)

    # 4. Decide — require BOTH count and positivity to exceed
    count_exceeds      = observed_count[t0] > U
    positivity_exceeds = positivity[t0] > positivity_threshold(d, k)

    if count_exceeds and positivity_exceeds:
        emit Signal(
            method   = "farrington_noufaily",
            observed = observed_count[t0],
            expected = mu_hat,
            threshold= U,
            score    = (observed - mu_hat) / sqrt(phi * mu_hat),
            severity = bucket(score)
        )
```

### 7.4 Evaluation protocol — the part examiners probe hardest

You cannot evaluate a detector on real data with no labelled outbreaks. The protocol:

1. **Generate** 500 simulated series per scenario using `S`, with injected outbreaks of known start week,
   magnitude and shape. Fix the seed.
2. **Run** every detector over every series, blind to the labels.
3. **Measure**, per detector and per scenario:

| Metric | Definition | Target |
|---|---|---|
| **POD** (sensitivity) | Fraction of injected outbreaks detected within the outbreak window | ≥ 0.80 for a 2× ramp |
| **FAR** | False alarms per district per year during outbreak-free periods | ≤ 1.0 |
| **Timeliness** | Median weeks from outbreak onset to first signal | ≤ 2 weeks |
| **PPV** | Fraction of signals that correspond to a real injected outbreak | report, do not optimise alone |
| **AMOC curve** | Timeliness plotted against FAR as the threshold sweeps | Primary comparison figure |

4. **Sweep** the decision threshold and plot the **AMOC / ROC-style curve**. Comparing detectors at a single
   arbitrary threshold is the most common methodological error in this literature — do not make it.
5. **Confirm on real data**: run the chosen detector on the ~54 evaluable real weeks. Expect to *describe*
   what it flags, not to score it. Ask a clinician whether the flagged weeks correspond to anything they
   remember. That qualitative check is worth more than a fabricated accuracy number.
6. **Sensitivity analysis**: vary baseline length (2 vs 3 vs 5 years), `alpha`, and missing-data rate. Show
   how performance degrades. This is what turns a project into a thesis.

### 7.5 `signal.schema.json` — the contract between C/D and E

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Surveillance Signal",
  "type": "object",
  "required": ["signal_id", "generated_at", "scope", "period", "method", "statistics", "severity"],
  "properties": {
    "signal_id":    { "type": "string", "format": "uuid" },
    "generated_at": { "type": "string", "format": "date-time" },
    "scope": {
      "type": "object",
      "required": ["disease_code", "level", "area_code"],
      "properties": {
        "disease_code": { "enum": ["malaria", "typhoid"] },
        "level":        { "enum": ["facility", "tehsil", "district", "province"] },
        "area_code":    { "type": "string" }
      }
    },
    "period": {
      "type": "object",
      "required": ["iso_year", "iso_week"],
      "properties": {
        "iso_year": { "type": "integer", "minimum": 2015 },
        "iso_week": { "type": "integer", "minimum": 1, "maximum": 53 }
      }
    },
    "method": {
      "enum": ["threshold", "ewma", "cusum", "farrington", "noufaily",
               "space_time_permutation", "hhh4", "ensemble"]
    },
    "statistics": {
      "type": "object",
      "required": ["observed", "expected", "threshold"],
      "properties": {
        "observed":        { "type": "number" },
        "expected":        { "type": "number" },
        "threshold":       { "type": "number" },
        "score":           { "type": "number" },
        "p_value":         { "type": "number" },
        "positivity_rate": { "type": "number" },
        "tests_total":     { "type": "integer" }
      }
    },
    "severity":       { "enum": ["low", "moderate", "high"] },
    "cluster": {
      "type": "object",
      "description": "Present only for spatial methods",
      "properties": {
        "centroid_lat":  { "type": "number" },
        "centroid_lon":  { "type": "number" },
        "radius_km":     { "type": "number" },
        "member_areas":  { "type": "array", "items": { "type": "string" } }
      }
    },
    "explanation": {
      "type": "string",
      "description": "Human-readable, shown in the triage queue. e.g. 'Observed 47 vs expected 18 (threshold 31); positivity 0.31 vs baseline 0.12.'"
    }
  }
}
```

---

## 8. Technology stack

### 8.1 Options and trade-offs

| Layer | Option A | Option B | Option C | **Recommended** | Why |
|---|---|---|---|---|---|
| Database | **PostgreSQL 16 + PostGIS** | MySQL | MongoDB | **A** | Needs spatial joins (PostGIS), window functions for baselines, and real constraints. MySQL has weak spatial support; Mongo gives up the constraints that protect a surveillance record. Timescale/TigerData is optional — plain partitioned Postgres handles 91k rows comfortably |
| Backend | **FastAPI (Python)** | Django REST | Spring Boot | **A** | Auto-generates the OpenAPI contract that decouples the variants; same language as the analytics, so no model-serving boundary; Pydantic gives validation for free |
| Analytics | **Python: pandas, statsmodels, scikit-learn, scipy** | R: `surveillance` | Julia | **A for the product, B for the benchmark** | The R `surveillance` package is the reference implementation of Farrington/Noufaily — use it to *validate* your Python port. Shipping R in production adds an interpreter; porting and cross-checking is the stronger contribution |
| Spatial scan | **SaTScan CLI, invoked as a batch job** | Pure-Python reimplementation | PostGIS clustering | **A** | SaTScan is the canonical, peer-reviewed implementation. Reimplementing it is a whole FYP; invoking it is a day |
| Frontend | **React + TypeScript + MapLibre GL** | Streamlit | Plain Django templates | **A for Variant F, B for everyone else** | Streamlit gets a credible internal dashboard in days and is the right call for teams whose contribution is elsewhere. Variant F should do React to earn the marks |
| Maps | **MapLibre GL + geoBoundaries** | Leaflet | deck.gl | **A** | MapLibre is BSD-licensed with no API key; Leaflet is the simpler fallback; deck.gl is overkill for ~35 polygons |
| Orchestration | **APScheduler / cron in-container** | Apache Airflow | Prefect | **A** | Weekly jobs. Airflow is roughly as much infrastructure as the rest of the system combined |
| Transforms | **dbt-core** | Hand-written SQL | pandas | **A** | dbt gives lineage, tests and docs for free — directly feeds Variant A's deliverable |
| Data quality | **Great Expectations** | Pandera | Custom asserts | **A or B** | GX produces a shareable HTML DQ report, which is itself a deliverable. Pandera is lighter if GX feels heavy |
| Interop | **HAPI FHIR + `hl7apy`** | Mirth Connect | Custom parser | **A** | `hl7apy` parses v2 in Python; HAPI provides a conformant R4 test server. Mirth is worth a demo channel if Variant B wants depth |
| Auth | **OAuth2 password flow + JWT, scoped claims** | Session cookies | Keycloak | **A** | Keycloak is correct for production and too much for 28 weeks. JWT with district-scoped claims demonstrates the concept |
| Deployment | **Docker Compose on one VM** | Kubernetes | Bare metal | **A** | One `docker compose up` must reproduce the demo. K8s is scope creep |
| Monitoring | **Prometheus + Grafana** | ELK | Cloud-native | **A** | Grafana also renders the ops dashboard your deployment chapter needs |
| Experiment tracking | **MLflow** | Weights & Biases | Spreadsheet | **A** | Required for Variants C and G — you will run hundreds of parameter sweeps and must reproduce the winning one |
| Versioning | **Git + DVC** | Git LFS | Git only | **A** | DVC keeps the 4.4 MB datasets (and synthetic outputs) out of git while staying reproducible |

### 8.2 Recommended default stack

```text
PostgreSQL 16 + PostGIS   ·  FastAPI + Pydantic v2  ·  pandas / statsmodels / scipy
dbt-core + Great Expectations  ·  APScheduler  ·  SaTScan (batch)
React + TypeScript + MapLibre (Variant F) | Streamlit (everyone else)
Docker Compose  ·  GitHub Actions  ·  Prometheus + Grafana  ·  MLflow + DVC
```

Everything above is free and open-source, runs on a laptop, and requires no cloud account — a real constraint
for student teams.

---

## 9. API design

OpenAPI 3.1. Base path `/v1`. All endpoints require a bearer token except `/health`.

### Ingestion

| Method | Path | Purpose | Roles |
|---|---|---|---|
| `POST` | `/v1/events` | Submit one canonical event (idempotent on `source_row_hash`) | `gateway` |
| `POST` | `/v1/events:batch` | Submit up to 1,000 events | `gateway` |
| `POST` | `/v1/ingest/hl7` | Raw HL7 v2.5.1 `ORU^R01`; returns parse + de-ID result | `gateway` |
| `POST` | `/v1/ingest/fhir/DiagnosticReport` | FHIR R4 resource | `gateway` |
| `POST` | `/v1/ingest/csv` | Multipart CSV batch; returns a job id | `data_steward` |
| `GET` | `/v1/ingest/jobs/{job_id}` | Job status, accepted/rejected counts, defect list | `data_steward` |
| `POST` | `/v1/events/manual` | Manual entry fallback form submission | `lab_tech` |

### Reference data

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/facilities` · `/v1/facilities/{id}` | Facility registry |
| `GET` | `/v1/districts` · `/v1/districts/{code}/tehsils` | Geography, with optional GeoJSON |
| `GET` | `/v1/diseases` | Disease registry and case definitions |

### Surveillance data

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/v1/aggregates/weekly?disease=&district=&from=&to=&level=` | Weekly counts, positivity, denominator |
| `GET` | `/v1/aggregates/weekly.csv` | Same, as CSV export |
| `GET` | `/v1/epicurve?disease=&area=&weeks=104` | Series plus baseline and threshold bands for plotting |
| `GET` | `/v1/dataquality/report?from=&to=` | DQ pass rates, rejection reasons, reporting delay |

### Detection

| Method | Path | Purpose | Roles |
|---|---|---|---|
| `POST` | `/v1/detection/runs` | Trigger a detection run (method, params, period) | `epidemiologist`, `admin` |
| `GET` | `/v1/detection/runs/{run_id}` | Run status and the exact parameters used | `epidemiologist` |
| `GET` | `/v1/signals?status=&from=&to=&severity=` | List signals | `epidemiologist` |
| `GET` | `/v1/signals/{signal_id}` | Signal detail with the explanation string | `epidemiologist` |
| `GET` | `/v1/clusters?from=&to=` | Spatial clusters as GeoJSON | `epidemiologist` |

### Alerting and triage

| Method | Path | Purpose | Roles |
|---|---|---|---|
| `GET` | `/v1/alerts?status=&district=` | Alert queue, scoped to the caller's district | `district_officer` |
| `POST` | `/v1/signals/{id}/verify` | Promote signal → alert; **rationale required** | `epidemiologist` |
| `POST` | `/v1/signals/{id}/dismiss` | Dismiss; **rationale required** | `epidemiologist` |
| `POST` | `/v1/alerts/{id}/acknowledge` | District officer acknowledges | `district_officer` |
| `POST` | `/v1/alerts/{id}/actions` | Record a field action taken | `district_officer` |
| `GET` | `/v1/alerts/{id}/audit` | Immutable action history | `epidemiologist`, `admin` |

### Administration

| Method | Path | Purpose |
|---|---|---|
| `GET`/`POST` | `/v1/users` | User management (`admin`) |
| `GET` | `/v1/audit?actor=&from=&to=` | System audit log (`admin`) |
| `GET` | `/health` · `/metrics` | Liveness; Prometheus metrics |

**Conventions:** cursor pagination (`?cursor=&limit=`, default 50, max 500); RFC 7807 `application/problem+json`
errors; `ETag` + `If-None-Match` on aggregate reads; `Idempotency-Key` honoured on all ingestion POSTs.

### Role-based access control

| Role | Reads | Writes | Scope |
|---|---|---|---|
| `lab_tech` | own facility's submissions | manual event entry | one facility |
| `gateway` | — | event ingestion only | one facility |
| `data_steward` | aggregates, DQ reports, quarantine | CSV upload, resolve quarantined rows | one district |
| `district_officer` | aggregates, alerts, dashboards | acknowledge alerts, record actions | one district |
| `epidemiologist` | everything except raw audit internals | verify/dismiss signals, trigger runs | province |
| `admin` | everything | users, roles, configuration | global |

**Nobody** has read access to direct identifiers, because they are never transmitted past the edge.

---

## 10. UI/UX screens

Seven screens. Each description is specific enough to wireframe in week 3.

**S1 · District surveillance overview (landing page for `district_officer`)**
Top band: four KPI tiles — *cases this week*, *% change vs 4-week average*, *test positivity*, *open alerts* —
each with a 12-week sparkline. Left two-thirds: epidemic curve, 104 weeks, bars for observed cases, a grey
ribbon for the Farrington expected band, red markers on signalled weeks; a disease toggle (malaria/typhoid)
and a date-range brush beneath. Right third: choropleth of tehsils shaded by positivity, with flagged tehsils
outlined red. Bottom: the five most recent signals as a compact list. Everything filters from one global
control bar (disease, area, period) that persists in the URL so views are shareable.

**S2 · Signal triage queue (`epidemiologist`)**
A worklist, not a dashboard. Sortable table: severity chip, district, disease, ISO week, observed vs expected,
method, age of signal. Row expands in place to show the mini epidemic curve, the `explanation` string, the
contributing facilities, and three buttons: **Verify → Alert**, **Dismiss**, **Need more info**. Verify and
Dismiss both open a required free-text rationale box — the system must never let a signal change state without
a recorded reason. Keyboard navigable (`j`/`k` to move, `v`/`d` to act): a triage queue someone uses weekly
should not require a mouse.

**S3 · Alert detail**
Header: disease, area, week, current status, severity. Three stacked panels — *Evidence* (epidemic curve,
positivity series, the statistics that fired, the method and its parameters), *Context* (same week in previous
years, neighbouring tehsils, recent data-quality warnings for the feed), *Response* (timeline of every action
with actor and timestamp; a form to add one). A "Why was this flagged?" expander shows the plain-language
derivation. Explainability is not a nice-to-have here; an officer who cannot see why will stop trusting the
system after the second false alarm.

**S4 · Map / hotspot explorer (Variant D)**
Full-bleed map. Tehsil choropleth with a legend; detected clusters drawn as translucent circles with radius
and p-value on hover. A time slider animates week by week; a play button walks the outbreak forward. Side
panel lists clusters with member tehsils, observed vs expected, and relative risk. Toggle between *cases*,
*positivity* and *cluster* layers. Small-cell suppression applies: tehsil-weeks with 1–4 cases render in a
neutral "<5" shade.

**S5 · Data-quality console (`data_steward`)**
Three tabs. *Batches*: ingestion jobs with accepted/rejected counts and a drill-down to the defect list.
*Quarantine*: rejected rows, grouped by reason, with inline correction for the common case — an unmatched
tehsil spelling, resolved by picking from the reference list, which also writes a new alias so the next batch
auto-matches. *Trends*: pass rate, reporting delay p50/p95, and feed completeness per facility over time.

**S6 · Manual entry form (`lab_tech`)**
The fallback that makes the system deployable where there is no LIS. One screen, large touch targets,
works on a phone. Fields: facility (pre-filled), specimen date (defaults to today), disease, test method,
result, age, sex, tehsil (searchable). Validates inline, queues offline and syncs when connectivity returns,
and shows a running count of "submitted today" so the technician can reconcile against their bench log.

**S7 · Weekly bulletin preview (`epidemiologist`)**
Renders the auto-generated PDF bulletin — summary table by district, epidemic curves, a map, the week's
verified alerts, and a data-completeness footnote — with an editable commentary box before publishing. The
bulletin is the artefact that actually gets forwarded to people who never log in, which is why it matters more
than it sounds.

### Alerting and notification design

```mermaid
stateDiagram-v2
    [*] --> Signalled : detector emits signal.json
    Signalled --> UnderReview : epidemiologist opens
    UnderReview --> Dismissed : not meaningful (rationale required)
    UnderReview --> MoreInfo : awaiting facility confirmation
    MoreInfo --> UnderReview
    UnderReview --> Verified : promoted to Alert (rationale required)
    Verified --> Notified : email + dashboard to district officer
    Notified --> Acknowledged : officer acknowledges
    Acknowledged --> ActionLogged : field response recorded
    ActionLogged --> Closed
    Dismissed --> [*]
    Closed --> [*]
```

Rules: no notification leaves the system without human verification. Notifications are **digested** — one
message per district per day, never one per signal, or officers will filter them. Escalation: a `high`
severity alert unacknowledged for 48 hours notifies the provincial epidemiologist. Every transition is written
to the append-only audit log with actor, timestamp and rationale.

---

## 11. Security, privacy and ethics

### 11.1 Before you write a line of code

1. **Ethics / IRB approval.** Submit to your university's ethics committee *and* the hospital's institutional
   review board. Include: purpose, the exact fields requested, the de-identification scheme (§6.3), storage
   and retention, who can access, and the disposal plan. Budget **4–8 weeks**; start in week 1 of semester 1.
   This is the single most common cause of FYP schedule slip in health informatics.
2. **Data-sharing agreement** with the data custodian — scope, duration, publication rights, breach
   notification, destruction on completion.
3. **Consent.** Retrospective secondary use of routinely collected data is normally approved with a *waiver of
   individual consent* on the grounds of de-identification and public-health purpose. The waiver is the
   committee's to grant, not yours to assume. Write it into the application explicitly.
4. **Until approval arrives, work exclusively with synthetic data.** The generator (§6.6) exists partly so
   that your timeline does not depend on a committee's calendar. This is a deliberate architectural hedge.

### 11.2 Technical controls

| Control | Implementation |
|---|---|
| De-identification at the edge | Identifiers never cross the hospital boundary (§6.3) |
| Encryption in transit | TLS 1.3; mutual TLS between gateway and core |
| Encryption at rest | Full-disk encryption; `pgcrypto` for the pseudonym salt table |
| Secrets | Environment variables via Docker secrets — **never** the hardcoded `root`/empty-password pattern found in the existing `Dashboard/app.py` |
| Authentication | OAuth2 password flow → short-lived JWT (15 min) + refresh token; password hashing with Argon2id |
| Authorisation | District-scoped claims enforced in a dependency, not per-endpoint — centralise it so it cannot be forgotten |
| Audit | Append-only `audit_log`; no `UPDATE`/`DELETE` grant on it for the application role |
| Input validation | Pydantic models at the API boundary; parameterised SQL only |
| Small-cell suppression | Cells of 1–4 rendered `<5` in all published outputs |
| Rate limiting | Per-token limits on ingestion and export endpoints |
| Dependency scanning | `pip-audit` and Trivy image scanning in CI |
| Backups | Nightly `pg_dump`, encrypted, 30-day retention, **restore tested quarterly** |
| Retention | Raw staging purged after 90 days; canonical de-identified data retained per the agreement |

### 11.3 Regulatory framing

- **HIPAA Safe Harbor (45 CFR §164.514(b)(2))** — used as the de-identification *template*, not because
  Pakistan is under HIPAA, but because it is a concrete, citable, examinable standard. Document the one
  deliberate deviation: full specimen dates are retained, without which weekly surveillance is impossible.
- **GDPR principles** — lawfulness, purpose limitation, data minimisation, storage limitation, integrity and
  confidentiality (Art. 5). Data minimisation is the one that bites: justify every retained field.
- **Pakistan.** The Prevention of Electronic Crimes Act 2016 (PECA) covers unauthorised access to information
  systems. A general personal-data-protection statute has been in draft for several years; **confirm the
  current status at the time you write**, and do not cite a bill as if it were enacted law. In its absence,
  institutional policy and the data-sharing agreement are your binding constraints.
- **Professional ethics** — the WMA Declaration of Helsinki governs research involving human participants and
  their identifiable data; cite the current revision.

### 11.4 Ethical design obligations

- **False positives have costs.** A spurious outbreak alert consumes scarce district resources and erodes
  trust. Report false-alarm rate as prominently as sensitivity; never tune for sensitivity alone.
- **False negatives have costs too.** State in your limitations that a single-facility feed cannot see cases
  that present elsewhere.
- **Equity.** Districts with less testing generate fewer signals — the system is blindest where care is
  weakest. Surface testing volume on every chart so this is visible rather than hidden.
- **No clinical claims.** The dashboard must carry a standing notice that outputs are statistical signals
  requiring epidemiological interpretation, not diagnoses or confirmed outbreaks.
- **Algorithmic transparency.** Any method a user cannot have explained to them (S3's "Why was this flagged?")
  should not be in the default pipeline.

---

## 12. Roadmap — 28-week schedule

```mermaid
gantt
    title Two-semester FYP schedule
    dateFormat YYYY-MM-DD
    axisFormat W%W
    section Semester 1
    P0 Foundations & ethics       :p0, 2027-01-11, 21d
    P1 Data refinement            :p1, after p0, 35d
    P2 Ingestion & canonical store :p2, after p1, 35d
    Mid-year demo + report        :milestone, m1, after p2, 0d
    section Semester 2
    P3 Detection engine           :p3, 2027-05-24, 42d
    P4 Alerting, UI, integration  :p4, after p3, 35d
    P5 Evaluation & hardening     :p5, after p4, 28d
    P6 Documentation & defence    :p6, after p5, 21d
    Final defence                 :milestone, m2, after p6, 0d
```

| Phase | Weeks | Deliverables | Exit criteria |
|---|---|---|---|
| **P0 Foundations** | 1–3 | Ethics application submitted; repo + CI skeleton; literature review (≥15 papers); data assessment report; variant chosen and contracts drafted | Ethics submitted; `docker compose up` runs an empty stack; supervisor signs off scope |
| **P1 Data refinement** | 4–8 | Data profiling notebook; de-identification script; canonical schema DDL; data dictionary; synthetic generator `v1`; DQ suite | 91k raw rows → canonical table with a documented rejection rate; generator emits labelled outbreaks |
| **P2 Ingestion** | 9–13 | HL7 v2 parser; FHIR R4 endpoint; CSV upload; manual form; ETL to `weekly_aggregate`; DQ console | Three input paths produce byte-identical canonical events; weekly aggregates reconcile against a hand-count |
| **— Mid-year review —** | 14 | Interim report; live demo; contracts **frozen** | Data flows end to end into weekly aggregates |
| **P3 Detection** | 15–20 | Tiers 0–4 implemented; evaluation harness; MLflow sweeps; benchmark report; `signal.schema.json` finalised | Chosen detector hits POD ≥0.80 at FAR ≤1.0/district/year on simulated 2× ramps |
| **P4 Alerting & UI** | 21–25 | Signal→alert state machine; RBAC; notifications; dashboard S1–S3; bulletin generator | A simulated outbreak flows from injection to an acknowledged alert without manual intervention |
| **P5 Evaluation & hardening** | 26–28 | Full evaluation on real + synthetic data; performance tests; security review; UAT with 3+ users; bug fixes | All acceptance criteria met; NFR targets evidenced; UAT sign-off |
| **P6 Documentation & defence** | 29–31 | Thesis; user + admin manuals; deployment runbook; demo video; viva slides | Thesis submitted; a third party can deploy from the runbook alone |

### Week-by-week (semester 1)

| Wk | Focus | Concrete output |
|---|---|---|
| 1 | Kick-off, repo, CI | Repo with CI green; variant chosen; **ethics application drafted** |
| 2 | Literature + standards | Annotated bibliography (15 papers); HL7 v2 vs FHIR comparison note |
| 3 | Data assessment | Profiling notebook; the defect table of §1 reproduced from *your* run; **wireframes for S1–S3** |
| 4 | Schema design | ERD + DDL reviewed; **three contracts drafted and circulated** |
| 5 | De-identification | De-ID script + unit tests; HMAC pseudonym verified stable across runs |
| 6 | Parsing and typing | Age/date/result parsers with property-based tests; date-order check automated |
| 7 | Geography standardisation | District/tehsil reference table; fuzzy matcher with a measured match rate |
| 8 | Synthetic generator | `S v1` emits seeded series + `outbreaks.csv` answer key |
| 9 | Canonical load + DQ gate | Full 91k-row load; DQ report published |
| 10 | HL7 v2 ingestion | `ORU^R01` → canonical event; 20 fixture messages pass |
| 11 | FHIR R4 ingestion | `DiagnosticReport` → canonical event; validated against HAPI |
| 12 | CSV + manual entry | Upload job with defect list; offline-capable form |
| 13 | Weekly aggregation | `weekly_aggregate` materialised; epidemic curve endpoint live |
| 14 | **Mid-year review** | Interim report; demo; contracts frozen |

### Week-by-week (semester 2)

| Wk | Focus | Concrete output |
|---|---|---|
| 15 | Tier 0–1 detectors | Seasonal-naïve + percentile threshold; harness skeleton |
| 16 | EWMA + CUSUM | Both implemented; unit-tested against known series |
| 17 | Farrington | Quasi-Poisson GLM; **cross-checked against R `surveillance`** |
| 18 | Noufaily refinement | Low-count handling; re-weighting of past outbreaks |
| 19 | Evaluation harness | POD / FAR / timeliness over 500 simulated series; AMOC curves |
| 20 | Benchmark + tuning | MLflow sweep; detector recommendation written and defended |
| 21 | Signal → alert workflow | State machine; rationale capture; audit log |
| 22 | RBAC + notifications | Scoped JWT; digested email; escalation rule |
| 23 | Dashboard S1–S2 | Epidemic curve, KPI tiles, triage queue |
| 24 | Dashboard S3 + map | Alert detail with "why flagged"; choropleth |
| 25 | Bulletin generator | Weekly PDF, end-to-end integration test green |
| 26 | Evaluation on real data | Run on the ~54 evaluable weeks; qualitative clinician review |
| 27 | Performance + security | Load test to NFR targets; `pip-audit` and Trivy clean |
| 28 | UAT | 3+ users, 5 scripted tasks, SUS questionnaire, defects triaged |
| 29–30 | Thesis + manuals | Full write-up; runbook; demo video |
| 31 | Defence | Slides; rehearsal; viva |

---

## 13. Test plan

### 13.1 Strategy

| Level | Scope | Tooling | Gate |
|---|---|---|---|
| Unit | Parsers, de-ID, detectors, RBAC predicates | `pytest`, `hypothesis` | ≥80% line coverage on `core/` |
| Property-based | Age/date parsing, pseudonym stability, idempotency | `hypothesis` | No falsifying example in 1,000 trials |
| Data quality | Every rule in §6.5 | Great Expectations | 100% of rules executed per batch |
| Integration | Ingest → DQ → canonical → aggregate → signal | `pytest` + `testcontainers` (real Postgres) | All critical paths green |
| Contract | API vs `openapi.yaml`; signals vs `signal.schema.json` | `schemathesis`, `jsonschema` | No contract drift |
| System / E2E | Injected outbreak → acknowledged alert | Playwright | The headline scenario passes |
| Statistical | Detector correctness | Cross-check vs R `surveillance` | Agreement within numerical tolerance |
| Performance | NFR targets (§13.4) | Locust / k6 | All targets met |
| Security | AuthZ bypass, injection, dependency CVEs | `pip-audit`, Trivy, manual IDOR probes | No high/critical findings |
| UAT | 5 scripted tasks, 3+ representative users | Scripts + SUS | ≥80% task completion; SUS ≥68 |

### 13.2 Test cases for the critical paths

| ID | Path | Given | When | Then |
|---|---|---|---|---|
| TC-01 | Ingest HL7 | A valid `ORU^R01` with a positive malaria result | POST `/v1/ingest/hl7` | 201; canonical event created; **no name, NIC or MRN anywhere in the DB** |
| TC-02 | De-ID stability | The same MRN submitted twice from one facility | Both ingested | Identical `patient_pseudonym` |
| TC-03 | De-ID separation | The same MRN from two facilities | Both ingested | **Different** pseudonyms |
| TC-04 | Idempotency | The same CSV uploaded twice | Second upload | 0 new rows; duplicate count reported |
| TC-05 | Date parsing | `"3/24/2017 12:19:40 A3P3"` | Parsed | `specimen_date = 2017-03-24`; suffix stripped |
| TC-06 | Missing date | `REPORT_VERIFIED` null | Ingested | Row quarantined, reason `DQ-01`, counted in the DQ report |
| TC-07 | Geo fuzzy match | `TEHSIL = "havelia"` | Standardised | Maps to `Havelian`; alias persisted |
| TC-08 | Geo no match | `TEHSIL = "Zzzz"` | Standardised | Quarantined (DQ-04), surfaced in S5 |
| TC-09 | Result normalisation | `"POSITIVE"` and `"Positive"` | Ingested | Both → `result_code = POSITIVE` |
| TC-10 | Zero-week fill | A district reports no cases in week 12 | Aggregated | An explicit row with `cases_positive = 0`, not an absent row |
| TC-11 | Detection true positive | A 3× injected ramp at week *t* | Weekly run | Signal emitted by *t+2*; `observed > threshold` |
| TC-12 | Detection true negative | An outbreak-free year | 52 weekly runs | ≤1 signal |
| TC-13 | Testing-volume confounder | Tests double, positivity flat | Weekly run | **No signal** (count rises but positivity does not) |
| TC-14 | Baseline too short | Only 40 weeks of history | Detection run | Refuses with an explicit "insufficient baseline" status, does not silently emit |
| TC-15 | Triage requires reason | Signal verified with an empty rationale | POST `/verify` | 422; state unchanged |
| TC-16 | RBAC scope | District officer for D1 | GET alerts for D2 | 403; attempt audited |
| TC-17 | Audit immutability | Application role | `UPDATE audit_log` | Permission denied |
| TC-18 | Small-cell suppression | A tehsil-week with 3 cases | Rendered in S4 / bulletin | Displays `<5` |
| TC-19 | Notification digest | 6 signals verified in one district, one day | Digest job runs | Exactly **one** email containing 6 items |
| TC-20 | Escalation | A `high` alert unacknowledged 48 h | Escalation job | Provincial epidemiologist notified; logged |
| TC-21 | Offline manual entry | Form submitted with no connectivity | Connectivity restored | Queued entry syncs once, no duplicate |
| TC-22 | Reproducibility | A detection run re-executed with the same `run_id` params | Re-run | Byte-identical signal set |

### 13.3 Model-evaluation protocol (Variants C, D, G)

Fixed seed; 500 series per scenario; scenarios = {spike 3×, ramp 2× over 6 wks, plateau 1.8× over 8 wks,
spatial 3-tehsil ramp, outbreak-free control, confounded by testing-volume doubling}. Report POD, FAR,
timeliness, PPV **per scenario**, with AMOC curves across the threshold sweep. Hold out the final 52 real
weeks and never touch them until the method is frozen. For Variant G, the mandatory benchmark is
**seasonal-naïve** (this week last year) plus a 52-week seasonal SARIMA; a model that cannot beat seasonal-naïve
on MASE is a negative result, which you report honestly rather than hide.

### 13.4 Non-functional targets

| NFR | Target | How verified |
|---|---|---|
| Ingestion throughput | ≥500 events/sec batch; ≥50/sec single | Locust, 10-min sustained |
| API latency | p95 < 300 ms for aggregate reads at 50 concurrent users | k6 |
| Dashboard load | < 2 s first contentful paint on a 3G profile | Lighthouse |
| Detection run | Full weekly run over 35 districts × 2 diseases < 5 min | Timed job |
| Availability | ≥99% during office hours | Uptime probe over 30 days |
| Recovery | RPO ≤ 24 h, RTO ≤ 4 h | Documented restore drill |
| Data freshness | ≥95% of a week's events ingested within 7 days | DQ-12 |
| Usability | SUS ≥ 68 | UAT questionnaire |
| Accessibility | WCAG 2.1 AA on S1–S3 | axe-core + keyboard pass |
| Security | No high/critical CVEs in shipped images | Trivy in CI |

---

## 14. Deployment and DevOps

```mermaid
flowchart LR
    DEV["Developer<br/>feature branch"] --> PR["Pull request"]
    PR --> CI["GitHub Actions<br/>ruff · mypy · pytest<br/>GX suite · schemathesis<br/>Trivy · pip-audit"]
    CI -->|green| MERGE["merge to main"]
    MERGE --> BUILD["build images<br/>tag with git sha"]
    BUILD --> GHCR[("GHCR")]
    GHCR --> STAGE["staging compose<br/>synthetic data only"]
    STAGE --> SMOKE["smoke + E2E<br/>Playwright"]
    SMOKE -->|manual approval| PROD["production compose<br/>single VM"]
    PROD --> OBS["Prometheus · Grafana<br/>Loki logs · alert rules"]
```

**CI gates:** `ruff` + `mypy` clean; `pytest` with ≥80% coverage on `core/`; Great Expectations suite passes
on a fixture batch; `schemathesis` finds no contract violation; Trivy reports no high/critical; migrations
apply cleanly to a fresh database *and* to a snapshot of the previous release.

**Migrations:** Alembic, forward-only, every migration reversible in a pinch, applied by a one-shot container
before the API starts.

**Monitoring — what to actually alert on:**

| Signal | Condition | Severity |
|---|---|---|
| Feed silence | No events from a facility in 48 h | high — the most common real failure |
| DQ pass rate | < 95% on a batch | high |
| Detection job | Did not complete by Monday 06:00 | high |
| API error rate | 5xx > 1% over 5 min | high |
| Latency | p95 > 1 s over 10 min | medium |
| Disk | > 80% used | medium |
| Backup | Nightly `pg_dump` missing | high |
| Cert expiry | TLS cert < 14 days | medium |

**Runbook** (a graded deliverable in P6): fresh install; restore from backup; rotate the pseudonym salt;
re-run detection for a past week; onboard a new facility; respond to a suspected data breach.

---

## 15. Project structure

```text
disease-surveillance-platform/
├── README.md
├── LICENSE                          # MIT for code
├── DATA_LICENSE.md                  # restricted — NOT MIT
├── CONTRIBUTING.md
├── docker-compose.yml
├── docker-compose.prod.yml
├── .github/workflows/ci.yml
├── docs/
│   ├── architecture/                # C4 diagrams (Mermaid source)
│   ├── data-dictionary.md
│   ├── ethics/                      # IRB application, DSA template
│   ├── adr/                         # architecture decision records
│   ├── runbook.md
│   └── api/openapi.yaml             # CONTRACT 2
├── contracts/
│   ├── canonical-event.schema.json  # CONTRACT 1
│   └── signal.schema.json           # CONTRACT 3
├── gateway/                         # VARIANT B
│   ├── hl7/                         # ORU^R01 parser (hl7apy)
│   ├── fhir/                        # R4 facade
│   ├── deid/                        # hashing, banding, generalisation
│   ├── manual/                      # offline-capable entry form
│   └── tests/fixtures/              # sample HL7 + FHIR messages
├── platform/                        # VARIANT A
│   ├── api/                         # FastAPI app, routers, auth
│   ├── db/migrations/               # Alembic
│   ├── etl/                         # extract, clean, standardise, load
│   ├── dbt/models/{staging,canonical,marts}/
│   └── quality/expectations/        # Great Expectations suites
├── detection/                       # VARIANT C
│   ├── detectors/                   # threshold, ewma, cusum, farrington, noufaily
│   ├── evaluation/                  # POD, FAR, timeliness, AMOC
│   ├── benchmarks/                  # MLflow experiment configs
│   └── tests/golden/                # R `surveillance` cross-check vectors
├── spatial/                         # VARIANT D
│   ├── scan/                        # SaTScan wrapper
│   ├── geo/                         # boundary loading, PostGIS helpers
│   └── reference/                   # district/tehsil lookup + aliases
├── alerting/                        # VARIANT E
│   ├── workflow/                    # signal → alert state machine
│   ├── rbac/
│   ├── notify/                      # email, SMS adapters, digest job
│   └── audit/
├── forecasting/                     # VARIANT G
│   ├── models/                      # sarima, prophet, gbm
│   └── backtest/                    # rolling-origin evaluation
├── web/                             # VARIANT F
│   ├── src/pages/                   # S1–S7
│   ├── src/components/
│   └── src/api/                     # generated from openapi.yaml
├── bulletin/                        # weekly PDF generator
├── tools/
│   ├── synthgen/                    # SHARED ASSET S
│   │   ├── generate.py
│   │   └── scenarios/
│   └── profiling/                   # data assessment notebooks
├── data/
│   ├── raw/                         # .gitignored — DVC tracked
│   ├── reference/                   # districts, tehsils, aliases (committed)
│   └── synthetic/                   # generated; outbreaks.csv is the answer key
└── tests/
    ├── integration/
    ├── e2e/
    └── performance/
```

---

## 16. Quick start

```bash
# 1. Clone and configure
git clone <your-fork-url> disease-surveillance-platform
cd disease-surveillance-platform
cp .env.example .env            # set POSTGRES_PASSWORD, JWT_SECRET, PSEUDONYM_SALT

# 2. Bring up the stack
docker compose up -d            # postgres+postgis, api, worker, scheduler, web

# 3. Apply migrations and reference data
docker compose exec api alembic upgrade head
docker compose exec api python -m platform.etl.load_reference data/reference/

# 4. Generate synthetic data WITH labelled outbreaks (no ethics approval needed)
docker compose exec api python -m tools.synthgen.generate \
    --districts 12 --weeks 260 --diseases malaria,typhoid \
    --scenario ramp_2x --seed 42 \
    --out data/synthetic/

# 5. Load it and build weekly aggregates
docker compose exec api python -m platform.etl.run --source data/synthetic/
docker compose exec api dbt run --project-dir platform/dbt

# 6. Run detection for a past week
docker compose exec api python -m detection.run \
    --method noufaily --iso-year 2026 --iso-week 40

# 7. Evaluate against the answer key
docker compose exec api python -m detection.evaluation.score \
    --truth data/synthetic/outbreaks.csv --signals out/signals.json

# 8. Open the dashboard
#    http://localhost:8080   (seeded demo login printed by `docker compose logs api`)
```

Prerequisites: Docker 24+, Docker Compose v2, 8 GB RAM, 20 GB disk. Optional for the benchmark:
R 4.3+ with the `surveillance` package; SaTScan CLI for Variant D.

> **Never place real patient data in `data/raw/` on a machine you do not control, and never commit it.**
> `data/raw/` is gitignored and DVC-tracked for a reason.

---

## 17. Resources

All links verified **2026-12-03** unless marked otherwise.

### Surveillance systems and standards

| Resource | Why it is useful |
|---|---|
| [WHO EWARS](https://www.who.int/emergencies/surveillance/early-warning-alert-and-response-system-ewars) | WHO's own early-warning system for outbreak-prone settings. Read its case definitions and alert thresholds — it tells you what a real deployment looks like, and your weekly workflow should mirror it |
| [CDC National Syndromic Surveillance Program](https://www.cdc.gov/nssp/index.html) | The ESSENCE model of facility → health-department data sharing; the closest large-scale analogue to what you are building |
| [DHIS2](https://dhis2.org/) · [docs](https://docs.dhis2.org/) | The open-source platform most national health ministries actually run. Study its data-element/period/org-unit model before designing yours — and consider whether your output should be a DHIS2 module rather than a standalone app |
| [NIH Pakistan — IDSRS weekly bulletins](https://nih.org.pk/phb/weekly-bulletin) | Pakistan's own Integrated Disease Surveillance and Response bulletins, 2021 to present. The format your weekly bulletin (S7) should resemble, and evidence of what districts already report |
| [HL7 FHIR R4](https://hl7.org/fhir/R4/) · [current R5](https://hl7.org/fhir/) | R4 is what hospital systems actually implement. Study `DiagnosticReport`, `Observation`, `Patient`, `Encounter`, `Specimen` |
| [US Core IG](https://www.hl7.org/fhir/us/core/) | A worked example of constraining FHIR into a national profile — the template for defining your own profile |
| [SANER IG](https://build.fhir.org/ig/HL7/fhir-saner/) | HL7's implementation guide for pushing situational-awareness measures from facilities to a central repository. Directly relevant prior art; note it is a CI build, not a ratified publication |
| [HAPI FHIR](https://hapifhir.io/) | Java FHIR implementation with a free public test server — your integration target when no hospital will connect |
| [SMART on FHIR](https://smarthealthit.org/) | The app-launch and authorisation layer, if you want the dashboard to launch from an EHR |
| [OpenMRS](https://openmrs.org/) | Open-source EMR with REST and FHIR APIs; stand it up locally to generate realistic upstream data |

### Detection methods — papers

Full citations; links go to the DOI. Two could not be opened by an automated fetch (publisher paywalls), so
the bibliographic details below are given for you to retrieve through your university library.

| Reference | Why |
|---|---|
| Kulldorff M, Heffernan R, Hartman J, Assunção R, Mostashari F. *A Space–Time Permutation Scan Statistic for Disease Outbreak Detection.* **PLoS Medicine** 2005;2(3):e59. [Open access](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.0020059) | The method behind Variant D. Open access, readable, and it explains why you do **not** need a population denominator for space-time scanning — which matters given Finding 4 |
| Farrington CP, Andrews NJ, Beale AD, Catchpole MA. *A Statistical Algorithm for the Early Detection of Outbreaks of Infectious Disease.* **J. R. Statist. Soc. A** 1996;159(3):547–563. doi:[10.2307/2983331](https://doi.org/10.2307/2983331) | The foundational algorithm. Read it before implementing — the re-weighting step is the part everyone gets wrong *(publisher page blocks automated access; retrieve via your library)* |
| Noufaily A, Enki DG, Farrington P, Garthwaite P, Andrews N, Charlett A. *An improved algorithm for outbreak detection in multiple surveillance systems.* **Statistics in Medicine** 2013;32(7):1206–1222. doi:[10.1002/sim.5595](https://doi.org/10.1002/sim.5595) | Fixes Farrington's behaviour at low counts — exactly your situation at tehsil level *(paywalled; retrieve via library)* |
| Salmon M, Schumacher D, Höhle M. *Monitoring Count Time Series in R: Aberration Detection in Public Health Surveillance.* **Journal of Statistical Software** 2016;70(10). doi:[10.18637/jss.v070.i10](https://doi.org/10.18637/jss.v070.i10) | **Start here.** Open access, and it is effectively the implementation manual for the `surveillance` package — worked examples of every detector in §7.2 |
| Held L, Höhle M, Hofmann M. *A statistical framework for the analysis of multivariate infectious disease surveillance counts.* **Statistical Modelling** 2005;5(3):187–199. doi:[10.1191/1471082X05st098oa](https://doi.org/10.1191/1471082X05st098oa) | The endemic-epidemic (`hhh4`) framework — Tier 6, and the right citation if you extend beyond threshold methods |
| Hutwagner L, Thompson W, Seeman GM, Treadwell T. *The bioterrorism preparedness and response Early Aberration Reporting System (EARS).* **J Urban Health** 2003;80(2 Suppl 1):i89–i96. doi:[10.1007/BF02416127](https://doi.org/10.1007/BF02416127) | The C1/C2/C3 EWMA-style detectors, widely used because they need almost no baseline — your Tier 2 fallback when history is short |
| Runfola D, et al. *geoBoundaries: A global database of political administrative boundaries.* **PLoS ONE** 2020;15(4):e0231866. doi:[10.1371/journal.pone.0231866](https://doi.org/10.1371/journal.pone.0231866) | Cite this when you use the boundary files |
| DOI [10.1186/s12911-022-02092-1](https://doi.org/10.1186/s12911-022-02092-1) — BMC Medical Informatics and Decision Making, 2022 | The paper cited in the source repository's README. **Retrieve and read it properly** — an automated fetch hit a publisher login wall, so confirm the title, authors and findings yourself before citing it in your thesis |

### Software and libraries

| Tool | Use |
|---|---|
| [R `surveillance` package](https://cran.r-project.org/web/packages/surveillance/index.html) · [site](https://surveillance.r-forge.r-project.org/) | Reference implementations of Farrington, Noufaily, GLR-CUSUM, `hhh4`. **Validate your Python port against this** — it is the single highest-value quality step in Variant C |
| [SaTScan](https://www.satscan.org/) | Free, peer-reviewed spatial/space-time scan statistics. Invoke the CLI from a batch job rather than reimplementing |
| [EpiEstim](https://cran.r-project.org/web/packages/EpiEstim/index.html) | Time-varying reproduction number estimation — a credible extension if you want to quantify transmissibility |
| [FastAPI](https://fastapi.tiangolo.com/) | Backend; auto-generated OpenAPI is what lets variants develop independently |
| [PostGIS](https://postgis.net/) | Spatial types, indexes and `ST_` functions for tehsil-level joins |
| [TimescaleDB](https://github.com/timescale/timescaledb) ([vendor site now TigerData](https://www.tigerdata.com/)) | Optional Postgres time-series extension. At 91k rows you do not need it — know why you are not using it |
| [Great Expectations](https://greatexpectations.io/) | Executable data-quality rules plus a shareable HTML report — Variant A's headline artefact |
| [dbt](https://www.getdbt.com/) | SQL transformations with lineage, tests and auto-generated docs |
| [DVC](https://dvc.org/) | Version datasets without committing them to git |
| [MLflow](https://mlflow.org/) | Track the hundreds of parameter sweeps in Variants C and G |
| [scikit-learn](https://scikit-learn.org/stable/) | Baseline ML; read the time-series cross-validation docs before splitting anything |
| [Prophet](https://meta.github.io/prophet/) | Quick seasonal forecasting baseline for Variant G (note: docs moved from the old `facebook.github.io` URL) |
| [Synthea](https://github.com/synthetichealth/synthea) | Synthetic patient generator emitting FHIR R4 and C-CDA. Use it for *realistic message shapes*; its disease modules do not cover malaria/typhoid epidemiology, so your own generator (§6.6) still does the epidemiological work |
| [Streamlit](https://streamlit.io/) · [Leaflet](https://leafletjs.com/) · [deck.gl](https://deck.gl/) | Dashboard and mapping options; Leaflet is the simplest route to a working choropleth, deck.gl only if you need GPU rendering |
| [Apache Airflow](https://airflow.apache.org/) · [Prefect](https://www.prefect.io/) | Orchestration, if you outgrow cron (you probably will not) |
| [Docker](https://www.docker.com/) · [Prometheus](https://prometheus.io/) · [Grafana](https://grafana.com/) | Deployment and monitoring |
| [git-filter-repo](https://github.com/newren/git-filter-repo) | **Needed immediately** to purge the patient data from the upstream repository's history |

### Data sources

| Source | Use |
|---|---|
| [geoBoundaries](https://www.geoboundaries.org/) | Open district/tehsil polygons with licence and vintage metadata — the cleanest boundary source for Pakistan admin levels |
| [OpenStreetMap](https://www.openstreetmap.org/) ([licence](https://www.openstreetmap.org/copyright)) · [Nominatim](https://nominatim.org/) | Base map tiles and geocoding for place-name resolution |
| [Natural Earth](https://www.naturalearthdata.com/) | Public-domain small-scale basemaps for context maps in the thesis |
| [WHO Global Health Observatory](https://www.who.int/data/gho) | Country-level malaria and typhoid indicators for calibrating synthetic baselines |
| [WHO World Malaria Report 2025](https://www.who.int/teams/global-malaria-programme/reports/world-malaria-report-2025) | Current incidence and seasonality figures for Pakistan — use these to sanity-check your synthetic generator |
| [WHO fact sheet: Malaria](https://www.who.int/news-room/fact-sheets/detail/malaria) · [Typhoid](https://www.who.int/news-room/fact-sheets/detail/typhoid) | Case definitions, incubation periods and transmission — needed for the `DISEASE` reference table |
| [Pakistan Bureau of Statistics](https://www.pbs.gov.pk/) | Census district populations — the denominators missing from the source data |
| [Humanitarian Data Exchange](https://data.humdata.org/) | Pakistan administrative boundaries and health datasets *(the site blocks automated fetching; browse it manually)* |

### Learning

| Resource | Use |
|---|---|
| [Forecasting: Principles and Practice (3rd ed.)](https://otexts.com/fpp3/) — Hyndman & Athanasopoulos | Free textbook. Read Ch. 5 (benchmarks and evaluation) and Ch. 9 (ARIMA) before Variant G. The seasonal-naïve benchmark and MASE come from here |
| [Johns Hopkins — *Data and Health Indicators in Public Health Practice*](https://www.coursera.org/learn/epidemiology-public-health) (Coursera, free to audit) | Part of the *Epidemiology in Public Health Practice* specialisation; covers surveillance indicators and case definitions — the domain grounding most CS students lack |
| [WMA Declaration of Helsinki](https://www.wma.net/policies-post/wma-declaration-of-helsinki/) | Cite in the ethics chapter; the current revision is from the 75th General Assembly, 2024 |
| [GDPR legal text](https://gdpr-info.eu/) | Article 5 (principles) and Article 9 (health data) are the two you will quote |
| [ECDC epitweetr](https://www.ecdc.europa.eu/en/publications-data/epitweetr-tool) | An archived (discontinued) event-based surveillance tool. Useful as a *cautionary* case study on sustainability of surveillance software — worth a paragraph in your related-work chapter |

---

## 18. Risks, assumptions, glossary

### Risks

| # | Risk | L | I | Mitigation | Trigger |
|---|---|---|---|---|---|
| R1 | Ethics/IRB approval delayed past week 12 | H | H | Build and evaluate entirely on synthetic data; real data is a *validation* step, not a dependency | Approval not granted by week 10 → declare synthetic-only in the interim report |
| R2 | Real data proves too dirty to use | M | M | Finding 3 already enumerates every defect with a fix; budget P1 (5 weeks) for it; quarantine rather than discard | Canonical pass rate < 70% after week 8 |
| R3 | Baseline too short for Farrington | H | M | Use EARS C1–C3 (minimal baseline) as the primary detector on real data; keep Farrington for synthetic | Fewer than 156 usable baseline weeks per district |
| R4 | Patient data already exposed publicly | **Certain** | H | Purge history with `git filter-repo`; disclose to the ethics committee; never re-publish raw data | Immediate — before any student work |
| R5 | No hospital will connect a live feed | H | L | Designed for it: CSV + manual entry + HAPI test server are first-class paths, not fallbacks | Assume from day 1 |
| R6 | Scope creep into ML for its own sake | H | M | Tier ladder (§7.2) makes Tier 4 the gate; ML forbidden until Tier 4 is benchmarked | Any sprint where a model is trained before Tier 4 passes |
| R7 | Two teams build overlapping work | M | M | Three frozen contracts + the variant table's "must not touch" column | At the week-4 contract review |
| R8 | Team member leaves | M | H | Variants are independently demonstrable; contracts let the remainder stub the gap | Any departure → re-scope to a single variant at the next review |
| R9 | False alarms destroy user trust in UAT | M | M | Require count **and** positivity to move; tune for FAR ≤1/district/year; make S3 explain every flag | UAT users dismiss > 50% of signals |
| R10 | SaTScan/R integration fails on Windows | M | L | Containerise both; pin versions; keep a pure-Python threshold fallback | First integration attempt, week 17 |
| R11 | Performance targets missed on student hardware | L | L | 91k rows is small; index `(district, disease, iso_year, iso_week)`; materialise aggregates | Detection run > 5 min |
| R12 | Thesis writing left to the last three weeks | H | H | Each phase has a written deliverable that becomes a thesis chapter | Any phase closing without its document |

### Assumptions

1. Both source CSVs originate from one hospital laboratory, roughly 2017 – early 2021; the true range is
   derived from data, not documentation.
2. `REPORT_VERIFIED` approximates specimen/report date closely enough for weekly aggregation. *Validate this
   with the data custodian — if it is an administrative verification date, reporting delay is understated.*
3. Dates are `MM/DD/YYYY` — verified by the day-component check in §6.1, not assumed.
4. One row = one laboratory test, not one patient episode.
5. District and tehsil refer to the patient's residence, not the facility's location. **If this is wrong,
   every spatial conclusion in the project is wrong — confirm it in week 1.**
6. Ethics approval will be sought and granted before real data is used; synthetic data carries the project if
   it is not.
7. The deployment target is a single VM at a district health office with intermittent connectivity.
8. Students have Docker-capable machines with 8 GB RAM.
9. Historical rows have unknown test method; prospective collection records it.

### Glossary

| Term | Meaning |
|---|---|
| **Aberration detection** | Statistical identification of counts exceeding a historical baseline; the core of early warning |
| **AMOC curve** | Activity Monitoring Operating Characteristic — timeliness plotted against false-alarm rate; the correct way to compare detectors |
| **Canonical schema** | The single agreed internal data model all sources are mapped into |
| **Case definition** | The explicit rule deciding whether a record counts as a case (e.g. "positive malaria RDT or microscopy") |
| **CUSUM** | Cumulative sum control chart; sensitive to small sustained shifts |
| **De-identification** | Removing or transforming data that could identify an individual |
| **EWMA** | Exponentially weighted moving average; weights recent observations more heavily |
| **Farrington algorithm** | Quasi-Poisson regression on a seasonal reference window with outbreak re-weighting; the de-facto surveillance standard |
| **FHIR** | Fast Healthcare Interoperability Resources — HL7's modern REST/JSON health data standard |
| **FAR** | False-alarm rate; signals raised per unit area per year when no outbreak is present |
| **HL7 v2 / ORU^R01** | The older pipe-delimited messaging standard; `ORU^R01` is the observation (lab) result message. Still what most hospitals actually send |
| **IDSR / IDSRS** | Integrated Disease Surveillance and Response — the WHO-promoted national surveillance framework Pakistan operates |
| **ISO week** | ISO-8601 week numbering; the standard surveillance time unit. Weeks 1 and 53 are the ones that break naïve code |
| **Overdispersion** | Variance exceeding the Poisson mean; near-universal in real surveillance counts, and why plain Poisson thresholds over-signal |
| **POD** | Probability of detection; the fraction of true outbreaks detected |
| **Positivity rate** | Positive tests ÷ total tests; robust to changes in testing volume |
| **Pseudonymisation** | Replacing an identifier with a consistent surrogate; reversible only with the key |
| **Safe Harbor** | HIPAA's rule-based de-identification method (removal of 18 specified identifiers) |
| **Signal vs Alert** | A *signal* is an algorithmic output; an *alert* is a signal a human has verified. The distinction is the project's central safety control |
| **Small-cell suppression** | Masking counts below a threshold (here, <5) to prevent re-identification |
| **Space-time scan statistic** | Kulldorff's method for finding clusters in space and time simultaneously |
| **Timeliness** | Weeks between true outbreak onset and the first signal |

---

## 19. Evaluation rubric

For supervisors. 100 points. Weighted toward the things that distinguish a real system from a demo.

| # | Criterion | Pts | Excellent (90–100%) | Adequate (60–75%) | Weak (<50%) |
|---|---|---|---|---|---|
| 1 | **Problem framing & literature** | 8 | Distinguishes population surveillance from individual prediction; ≥15 relevant papers; positions the work against EWARS/NSSP/DHIS2 | Reasonable review, thin positioning | Confuses the two problems; cites tutorials not papers |
| 2 | **Honest data assessment** | 10 | Independently reproduces the defect inventory; quantifies every gap; states what the data *cannot* support | Lists problems, quantifies some | Treats the CSVs as clean |
| 3 | **Data refinement & quality engineering** | 12 | Executable DQ rules; quarantine not deletion; documented rejection rate; published DQ report; idempotent reload | Cleaning script, some validation | Ad-hoc `dropna()` in a notebook |
| 4 | **Architecture & design quality** | 12 | C4 diagrams match the code; ADRs record real trade-offs; contracts enable independent development; outbound-only edge justified | Diagrams present, loosely followed | Diagram drawn after the fact |
| 5 | **Interoperability** | 8 | HL7 v2 and FHIR R4 both produce identical canonical events; validated against HAPI; manual fallback works offline | One standard implemented | CSV only |
| 6 | **Detection method & rigour** | 14 | Tier ladder climbed in order; Python cross-checked against R `surveillance`; parameters justified not defaulted | Two or three detectors, limited justification | One threshold, no baseline comparison |
| 7 | **Evaluation protocol** | 12 | Simulation with labelled outbreaks; POD/FAR/timeliness per scenario; AMOC curves; sensitivity analysis; beats seasonal-naïve | POD and FAR at one threshold | Reports accuracy on a random split of oversampled data |
| 8 | **Security, privacy & ethics** | 10 | Ethics application submitted and discussed; de-ID at the edge; RBAC enforced centrally; audit immutable; equity and false-alarm harms addressed | Controls present, ethics treated as paperwork | Identifiers in the database; credentials in source |
| 9 | **Testing & quality** | 8 | All critical-path cases (§13.2) automated; contract tests; CI gates enforced; NFRs evidenced with measurements | Unit tests, manual integration | Screenshots as evidence |
| 10 | **Usability & communication** | 6 | UAT with real users; SUS reported; every alert explainable in plain language; bulletin generated automatically | Dashboard works, no user testing | Developer-only UI |

**Automatic deductions**

| Condition | Penalty |
|---|---|
| Any direct identifier found in the delivered database or repository | **−20** |
| Performance claimed from an evaluation with data leakage (e.g. oversampling before split) | **−15** |
| Real patient data used without documented ethics approval | **−25**, refer to committee |
| `docker compose up` does not reproduce the demo from a clean clone | **−10** |
| Credentials or secrets committed to the repository | **−10** |

**Viva questions that separate a 70 from a 90**

1. Why is test positivity monitored alongside counts — and what specific failure does that prevent?
2. Your detector flagged week 34. Walk me through the arithmetic that produced the threshold.
3. How did you obtain ground truth for evaluation, given the real data has no labelled outbreaks?
4. What is your false-alarm rate per district per year, and what does that cost a district officer?
5. Show me where in the code an identifier would be rejected, and prove it cannot be bypassed.
6. Your data comes from one hospital. Name three outbreaks this system would miss entirely.
7. Why did you *not* use a neural network?
8. A district officer stops trusting your alerts after two false positives. What in your design addresses that?

---

## Licence and data handling

Code: MIT. **Data: not MIT.** The surveillance records are restricted and governed by the data-sharing
agreement; they are not redistributable and must not be committed to any repository. Synthetic data generated
by `tools/synthgen` is CC0 and may be shared freely — use it for all public demos.

---

*Prepared as a final-year project package. Source repository assessed 2026-12-03; all external links verified
on that date. Full document: `Hospital-Connected-Disease-Surveillance-Platform.docx`.*
