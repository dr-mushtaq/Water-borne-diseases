# Sentinel Health Surveillance Dashboard — Complete Road Map

## 1. Project Goal

Create a secure, responsive district-level surveillance platform for monitoring water-borne and vector-borne diseases, including:

- Malaria
- Typhoid
- Cholera
- Dengue
- Hepatitis A
- Other approved diseases

The system will combine disease reports, laboratory results, hospital data, geographic intelligence, and early-warning indicators.

> Use “decision support” terminology. Predictions, forecasts, outbreak alerts, and district rankings must remain subject to public-health review.

---

## 2. Core Features

### Overview Dashboard

- Confirmed disease cases
- Laboratory test volume and positivity rate
- Active warnings
- Reporting coverage
- Disease trend chart
- District hotspot map
- District watch and priority table
- District, disease, and date filters
- CSV/PDF export
- Last-refresh timestamp
- Demo/live-data indicator

### District Hotspots

- District-level summary
- Color-coded risk zones
- Cases per population
- Test coverage
- Trend direction
- Active reports
- Historical comparison
- Map and tabular views
- District details panel

### Early Warnings

- Create, verify, acknowledge, and resolve alerts
- Alert severity and confidence
- District and facility attribution
- Evidence and source reports
- Assigned public-health officer
- Alert history
- Notification log

### Hospitals and Laboratories

- Facility directory
- Report submission status
- Testing volumes
- Test positivity rates
- Missing report detection
- Laboratory quality and turnaround information
- Facility-level permissions

### Reports

- Daily, weekly, and monthly reports
- Downloadable exports
- Custom date and district ranges
- Trends and demographic summaries
- Scheduled report generation
- Report approval workflow
- Data-quality notes

### Administration

- User and role management
- Facility and district management
- Disease configuration
- Data-import review
- Alert-rule configuration
- Audit logs
- System status
- Data-source configuration

---

## 3. Recommended Technology Stack

### Frontend

- Next.js or React
- TypeScript
- Tailwind CSS or a similarly documented design system
- Recharts or Chart.js
- MapLibre or Leaflet
- React Hook Form
- TanStack Query
- Jest and React Testing Library
- Playwright
- Zustand or Redux only if state complexity requires it

### Backend

- Python with FastAPI or Django REST Framework
- PostgreSQL
- PostGIS for geographic operations
- SQLAlchemy/Alembic or Django ORM
- Redis for caching and task queues
- Celery or a managed task scheduler
- OpenAPI or Swagger

### Data and Analytics

- Python
- Pandas and NumPy
- GeoPandas
- Scikit-learn
- Statsmodels
- MLflow for experiments
- Apache Superset or a managed BI solution if required

### Infrastructure

- Docker and Docker Compose
- GitHub Actions
- Managed PostgreSQL
- Object storage for exports and imported files
- Sentry or equivalent error monitoring
- OpenTelemetry, Prometheus, or provider-native monitoring
- Cloud hosting on AWS, Azure, Google Cloud, or another approved provider

---

## 4. System Architecture

```text
Browser / Mobile Device
          |
      Frontend
          |
     API Gateway
          |
  Backend REST API
   /      |       \
Auth   Data API  Reporting
         |
      PostgreSQL
      /        \
  PostGIS     Object Storage
         |
   Data Ingestion
         |
   Validation Pipeline
         |
  Surveillance Analytics
