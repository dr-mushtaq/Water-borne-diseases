# 🏥 Hospital-Connected Disease Surveillance and Early-Warning Platform

## 🎯 Overview

The **Hospital-Connected Disease Surveillance and Early-Warning Platform** is a proposed AI-powered public health system designed to connect **hospitals, diagnostic laboratories, and district health departments**.

 ## If you found this helpful, Please Start it to help other students discover this project ⭐


Hospitals will **upload patient and laboratory records or automatically synchronize data** through approved integrations. The platform will use **Machine Learning (ML), geographic analysis, and surveillance rules** to monitor **malaria and typhoid**, forecast case trends, identify potential hotspots, and generate alerts for **district health officers**.

The platform aims to help health teams identify unusual increases in reported cases, investigate affected areas, and prioritize response resources.

> **Project status:** Research and planning stage. The features below describe the intended product; a runnable application and validated prediction models are not yet available in this workspace.

⚠️ **Disclaimer:** This project is currently for **educational, research, and prototyping purposes**. Predictions and alerts require evaluation and authorized professional review before operational use. The platform does not provide prescriptions or replace clinical diagnosis or laboratory confirmation.

**Disease scope:** Malaria is primarily mosquito-borne, so the platform uses the broader term **disease surveillance** rather than describing both diseases as waterborne. [WHO malaria fact sheet](https://www.who.int/news-room/fact-sheets/detail/malaria).

## ✅ Quick Start Checklist with Links

- Review the [Research Foundation](#-research-foundation).
- **Watch the Introduction** [Video 1](https://youtu.be/_mAb_7StI1U?si=XqX-cS35eBp0St0G). [-Video 2](https://youtu.be/1fB6xxwRAnI?si=Q-2lJQif40XmLCXQ).
- View the [Dashboard Reference](#-dashboard-reference).
- Define the [Data Requirements](#-data-requirements) with participating hospitals.
- Follow the [Development Plan](#-development-plan).
- Related work Review Sheet [Related work Review Sheet](https://docs.google.com/spreadsheets/d/17c9r8ydv93V2gInOBzJR9l85RrYYYptdluYYziDOTv8/edit?usp=sharing).
- Agree on case definitions, reporting frequency, alert ownership, and authorized data use.
- Prepare synthetic data for the initial prototype.
- Template for Documentation [Data Requirements](https://erik1g.github.io/study-manager/admin/installation) with participating hospitals.
- Complete Road Map[Complete Road Map](https://github.com/dr-mushtaq/Water-borne-diseases/blob/main/Complete%20Road%20Map.md).
---
### **Dear Students,**
We will hold an online interactive session every **Thursday** via **Google Meet**, according to the following schedule:

| **Day** | Every Thursday |
|---|---|
| **Time** | 3:00 PM – 4:00 PM |
| **Platform** | Google Meet |
| **Meeting Link** | [Join Google Meet](https://meet.google.com/pne-kegy-ccv?authuser=1&hl=en) |

**Topic/Agenda:**
The session will focus on discussing questions and queries related to the project **"Disease Surveillance and Early-Warning Platform – Early Warnings."**
Please prepare your questions in advance of each session. Ensure that all questions are relevant to the project so they can be discussed effectively during the session.
If you have any questions or concerns, please contact us at:
**Team ID:** themushtaq48

**Important Instructions:**
1. Please send a joining request using the Google Meet link provided above.
2. Mention your **VU Student ID and full name** when requesting to join the session.

We look forward to your active participation.

##  Problem statement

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

## What exists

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

## Finding 1  — data quality defects, item by item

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

## Finding 2 — what is missing entirely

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

## 🤝 Contributing

We welcome suggestions and contributions to this list of Water-borne diseases!

### ✅ How to Contribute

1. **Fork** this repository.
2. **Add your Projects Folder** in the repo (For example- ALI- Fall 2026).
3. Include the following details:
   - Folder Name **Student Name-Fall 2026-BC123244** (Student ID)- include following files
     - A **Details description of your project ( ReadMe.md file) **
     - Complete Code
     - Complete Diagram
4. Create a **Pull Request (PR) after Final Viva** with a clear title and description of your changes.
5.  Please read:[CONTRIBUTING.md](https://github.com/dr-mushtaq/Water-borne-diseases/blob/main/CONTRIBUTING.md)

---

### 💡 Alternative: Suggest via GitHub Issues

If you're not familiar with Git or Pull Requests, you can still contribute:

- Open a **GitHub Issue** with the following format:
- Sent email : mushtaq.hussain@vu.edu.pk

---
<details>
<summary>

## 🎯 Objectives

- Enable **hospital and laboratory data uploads and automated synchronization**.
- Monitor **suspected and confirmed malaria and typhoid cases** separately.
- Develop **area-level disease risk estimates and case forecasts**.
- Identify **geographic hotspots and unusual increases in reported cases**.
- Generate **early-warning alerts for district health officers**.
- Provide **interactive dashboards and aggregate surveillance reports**.
- Support a **mobile-friendly web interface and approved API integrations**.
- Build a **scalable, modular platform with controlled data access**.

---

**Setup status:** Installation commands will be added when application code and dependencies are available. This workspace currently contains documentation, the reference paper, and the dashboard image.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Hospitals and Laboratories] --> B[CSV Uploads or Approved API Sync]
    B --> C[Validation and Deduplication]
    C --> D[Restricted Data Storage]
    C --> E[Errors Returned for Correction]
    D --> F[Aggregation and Analytics]
    F --> G[Surveillance Rules and Forecast Models]
    G --> H[Dashboard and Hotspot Maps]
    G --> I[Alert Queue]
    I --> J[District Health Officer Review]
    J --> K[Investigation and Resolution]
```


### 1. Disease Surveillance and Analytics Engine

- Collect and validate disease and laboratory records from participating facilities
- Analyze suspected and confirmed cases by disease, location, and reporting period
- Compare recent case counts with historical or seasonal baselines
- Explore forecasting and hotspot-detection approaches
- Generate signals for review by authorized public health personnel

### 2. Hospital and Laboratory Reporting

- Accept standardized data through CSV uploads
- Support future integration with approved hospital and laboratory systems
- Validate required fields, dates, disease classifications, and test results
- Identify duplicate submissions and track corrections
- Report missing or delayed facility submissions

### 2. AI and Early-Warning Engine

- Aggregate case records by disease, geographic area, and reporting period.
- Compare current observations with historical and seasonal baselines.
- Evaluate candidate models for **future case counts and area-level risk**.
- Display forecast horizons and uncertainty intervals.
- Generate alerts when approved surveillance thresholds are exceeded.
- Record model versions, triggering rules, and supporting evidence.

### 3. Surveillance Dashboard

- Provide disease filters for **malaria and typhoid**.
- Display case summaries, time trends, geographic patterns, and active alerts.
- Show reporting coverage and the latest data refresh time.
- Offer separate views for hospital staff and district health officers.
- Support acknowledgment, investigation notes, assignment, and alert closure.
- Display case summaries, trends, geographic patterns, and alerts
- Provide separate views for malaria and typhoid
- Show reporting coverage and the latest data update
- Help health teams review and investigate unusual changes

### 4. Data and Analytics Layer

- Store validated records with source and import history.
- Maintain aggregate surveillance datasets and geographic boundaries.
- Store forecasts, alert history, and audit records.
- Apply role-based access and organization boundaries.
- Support authorized aggregate reporting and reproducible model evaluation.

## 📌 Key Features
 
| Area | Planned capabilities |
| --- | --- |
| 🦠 **Disease surveillance** | Malaria and typhoid tracked separately; suspected vs. confirmed cases; observed data kept apart from forecasts |
| 🏥 **Hospital & lab reporting** | Standardized uploads, validation with error summaries, completeness and data-freshness tracking, future connections to approved systems |
| 🗺️ **Geographic monitoring** | Cases by approved district or locality; residence area distinguished from reporting facility; missing or delayed reports shown when reading maps |
| 🚨 **Early-warning signals** | Comparison with agreed reference levels; recorded alert reason and review status; alerts treated as prompts for investigation, **not** outbreak confirmation |
| 📊 **Insights & reports** | Case, test, and trend summaries; authorized aggregate reports; limitations and missing data kept visible |
| 🌐 **Extensibility** | Additional diseases and facilities; desktop and mobile access; versioned data, models, and alert rules |
 
---

## 🖼️ Dashboard Reference

![](https://github.com/dr-mushtaq/Water-borne-diseases/blob/main/Images/Overview.JPG)

*User-supplied research dashboard reference. The displayed figures are reference content, not current surveillance data or results from an implemented application in this repository.*

## 🧪 Example Interaction

**Illustrative example using fictional data:**

A reporting facility submits a weekly file with typhoid test results for a demonstration district.

**System processing:**

- Checks the file for required fields and invalid values
- Identifies possible duplicate records
- Summarizes reported cases for the period
- Compares the summary with an agreed surveillance reference level
- Flags an unusual increase for review

**Illustrative system output:**

```text
Disease: Typhoid
Area: Demonstration District
Reporting Period: Most recent complete week
Reported Confirmed Cases: 24
Reporting Coverage: 4 of 5 expected facilities
Signal: Configured reference level exceeded
Status: Awaiting authorized public health review
Suggested next step: Check data quality and investigate the increase
```

The example values are fictional. A signal does not independently confirm an outbreak or provide a diagnosis.

### Proposed Dashboard Layout

| Panel | Planned Content |
| --- | --- |
| **Navigation** | Overview, Malaria, Typhoid, Hospitals & Labs, Uploads & Sync, Hotspots, Alerts, Reports |
| **Filters** | Disease, district, facility, date range, and case status |
| **Summary Cards** | Confirmed cases, suspected cases, tests performed, active alerts, reporting completeness |
| **Hotspot Map** | Geographic case distribution with reporting coverage and a separate forecast-risk layer |
| **Trend Charts** | Historical observations, future forecasts, and uncertainty intervals |
| **Hospital Reporting** | Expected submissions, latest successful sync, and validation errors |
| **Alert Management** | Trigger, severity, responsible officer, acknowledgment, and investigation status |

Filters should apply consistently across panels and exports. Missing reports must be distinguished from zero cases, and charts should have accessible table alternatives.

The patient prediction form in the reference is outside the initial operational MVP. A negative model estimate must never be displayed as proof that a patient is healthy.

## 🧰 Technology Stack

The following are **candidate technologies for future development**, not a claim that they are already installed or used by the project.

| Component | Candidate Tools |
| --- | --- |
| **Data Analysis** | Python, pandas, NumPy |
| **Statistical Models** | statsmodels, scikit-learn |
| **Forecasting Experiments** | Seasonal baselines, time-series models, XGBoost |
| **Backend** | FastAPI or Flask |
| **Frontend / Prototype Dashboard** | Streamlit or React |
| **Database** | PostgreSQL |
| **Geographic Analysis** | Leaflet, PostGIS |
| **Data and Model Versioning** | DVC, MLflow |
| **Deployment** | Docker, subject to hosting and governance requirements |
| **Data Exchange** | CSV uploads; approved APIs where available |

### Candidate Approaches for Surveillance

| Approach | Potential Use | Evaluation Considerations |
| --- | --- | --- |
| **Historical or Seasonal Baseline** | Compare current counts with previous periods | Use as a reference before adopting more complex models |
| **Time-Series Models** | Explore future aggregate case counts | Evaluate forecast error, uncertainty, seasonality, and reporting gaps |
| **Tree-Based Models** | Explore relationships between past counts and approved contextual data | Use time-based validation and prevent data leakage |
| **Threshold-Based Signals** | Flag increases for review | Evaluate missed events, false alerts, and reporting completeness |

No model should be described as accurate or production-ready without project-specific evaluation.

---

## 🗃️ Data Requirements

| Data Group | Example Fields | Purpose |
| --- | --- | --- |
| **Source Identity** | facility_id, source_record_id, record_updated_at | Trace records, deduplicate, and process corrections |
| **Authorized Linkage** | facility-scoped pseudonymous_patient_id, encounter_id | Link encounters and tests within the approved scope |
| **Dates** | encounter_date, specimen_date, result_date, received_at | Separate event timing from reporting delays |
| **Geography** | district_code, locality_code, facility_code | Support appropriate geographic aggregation |
| **Disease Classification** | disease_code, case_status, case_definition_version | Separate suspected and confirmed cases |
| **Laboratory Results** | test_type, result, result_status | Track test outcomes and subsequent updates |
| **Optional Demographics** | age_band, sex | Support justified aggregate subgroup analysis |
| **Provenance** | import_batch_id, source_system, schema_version | Maintain a reproducible audit trail |

Collect only data justified by the agreed surveillance purpose. Define repeat-test and disease-episode counting rules before producing totals. Facility-scoped identifiers do not establish identity across hospitals; cross-facility linkage requires a separately agreed method.

---

## 🚀 Development Roadmap
 
| Phase | Focus | Key activities |
| --- | --- | --- |
| **1. Prototype** | Foundations | Define case categories and reporting periods; document the data format; build validation and aggregate summaries on synthetic data; basic trend and coverage dashboard |
| **2. Evaluation** | Evidence | Check data quality and counting rules; compare forecasts against seasonal baselines using time-based test sets; report MAE, RMSE, and interval coverage; assess alert sensitivity, missed events, and false alerts; evaluate each disease separately |
| **3. Enhancement** | Usability | Improve geographic summaries; add completeness and freshness indicators; forecast charts with uncertainty; alert review and investigation tracking; stakeholder feedback |
| **4. Integration & pilot** | Real-world test | Identify an authorized pilot partner; test an approved data exchange; reconcile records with source; test monitoring, backups, access controls, and recovery |
| **5. Data & storage** | Reliability | Consistent schema and provenance; access controls, retention, and corrections; dataset and model-input versioning; document limits from missing or delayed reporting |
| **6. Governance & safety** | Trust | See [Governance and Safety](#-governance-and-safety) |
 
> Report results only after evaluation on suitable project data. Results from other datasets or projects must not be presented as this project's performance.
 
### 🔮 Future scope
- More hospitals, laboratories, and diseases (once case definitions and data exist).
- Environmental or weather data where relevance and quality are established.
- Multilingual, mobile-friendly, and offline-assisted reporting.
- Stronger district-level trend analysis and planning tools.
---


## 📚 Research Foundation

The project is inspired by [Machine learning based efficient prediction of positive cases of waterborne diseases](https://doi.org/10.1186/s12911-022-02092-1), published in *BMC Medical Informatics and Decision Making* in 2023.

The study analyzed malaria and typhoid patient records from Ayub Medical Hospital for 2017–2020 and proposed a warning/dashboard system to help health departments identify affected areas and predict positive cases.

Hospital synchronization, district forecasting, and operational alert management are proposed product extensions. The paper's patient-level classification results do not establish future outbreak forecasting performance.

📄 [Local research paper](s12911-022-02092-1.pdf)

## 📬 Contact

- **Email:** mushtaqmsit@gmail.com
- **LinkedIn:** [Mushtaq Hussain](https://www.linkedin.com/in/mushtaq-hussain-21417814/)
- **YouTube:** [Coursesteach](https://www.youtube.com/@coursesteach-mv5si)
- **Team ID:** themushtaq48


# Water-borne-diseases
**Related data**
1. [Interpreting Tree-Based Model's Prediction of Individual Sample](https://coderzcolumn.com/tutorials/machine-learning/treeinterpreter-interpreting-tree-based-models-prediction-of-individual-sample?fbclid=IwAR2-zcjOO-c3XfiDoG6eufSmBaFz9mnrislreMJF6NluNUAwZZWCWtM8kYI)
2. [Malaria Detection using Deep Learning | Python Final Year IEEE Project 2020 - 2021](https://www.youtube.com/watch?v=PHK9RrYfEQ4&ab_channel=JPINFOTECHPROJECTS)
3. [Build a system to identify fake news articles!](https://medium.com/nerd-for-tech/build-a-system-to-identify-fake-news-articles-6604968043cb)
4. [END TO END Machine learning Project deployment on Flask server.](https://www.youtube.com/watch?v=PH0M8ktKCRo)
5. [Live- Implementation of End To End Kaggle Machine Learning Project With Deployment](https://www.youtube.com/watch?v=p_tpQSY1aTs&ab_channel=KrishNaik)
6. [Car-Price-Prediction](https://github.com/krishnaik06/Car-Price-Prediction/blob/master/Untitled.ipynb)
7. [venugopalkadamba Multi_Disease_Predictor](https://github.com/venugopalkadamba/Multi_Disease_Predictor)
8. [End to End Deployment of Breast Cancer Prediction Through Machine Learning using Flask](https://medium.com/analytics-vidhya/end-to-end-deployment-of-breast-cancer-prediction-through-machine-learning-using-flask-a40abbabf1fe)
9. [Build a Machine Learning web application from scratch in Python with Streamlit.](https://morioh.com/p/28f32a0d90a2?f=5c21fb01c16e2556b555ab32&fbclid=IwAR2IEef_M-c4je1UrV1XE0EX-S6NX6j1ib2b6yHAc7LPMfAxuurdzaAxxdY)
10. [ditikrushnaEnd-to-End-Diabetes-Prediction-Application-Using-Machine-Learning](https://github.com/ditikrushna/End-to-End-Diabetes-Prediction-Application-Using-Machine-Learning)
11. [Disease-Prediction-from-Symptoms](https://github.com/anujdutt9/Disease-Prediction-from-Symptoms)
