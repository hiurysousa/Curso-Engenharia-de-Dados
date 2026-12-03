# Data Engineering Zoomcamp

My hands-on notes, exercises, and projects following the [DataTalks.Club Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp).

## Tech Stack

- **Containerization & IaC:** Docker, Docker Compose, Terraform
- **Languages & Libraries:** Python (`uv`), Pandas, SQLAlchemy, PyArrow, SQL
- **Databases & Warehouses:** PostgreSQL, BigQuery (upcoming)
- **Tools:** Jupyter, `pgcli`, GCP

## Repository Structure

```text
de-zoomcamp/
├── 01-docker/              # Module 1: Containerization, PostgreSQL & Data Ingestion
│   ├── nyc_taxi_exercises/ # Jupyter notebooks for NYC taxi data exploration & ingestion
│   ├── pipeline/           # Dockerfile and Python data pipeline scripts
│   └── pyproject.toml      # Project dependencies managed with uv
└── README.md
```

## Module Progress

- [ ] **Module 1: Containerization and Infrastructure as Code** (`01-docker/`)
  - [x] Docker setup & first custom `Dockerfile` (`python:3.13`, `uv`, `pandas`, `pyarrow`)
  - [x] Running PostgreSQL 18 in Docker (`ny_taxi` database)
  - [x] Chunked data ingestion of NYC Yellow Taxi dataset (1,369,765 rows) with `pandas` + `SQLAlchemy` + `psycopg`
  - [x] Data verification using `pgcli`
  - [ ] Converting ingestion notebook to a parameterized Python script (`ingest_data.py`)
  - [ ] Dockerizing the ingestion pipeline & Docker Compose (`postgres` + `pgadmin`)
  - [ ] Terraform & GCP setup
- [ ] **Module 2: Workflow Orchestration**
- [ ] **Module 3: Data Warehouse**
- [ ] **Module 4: Analytics Engineering**
- [ ] **Module 5: Batch Processing**
- [ ] **Module 6: Streaming**
