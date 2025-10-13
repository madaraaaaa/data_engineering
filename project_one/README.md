# NYC Yellow Taxi Data Pipeline

This repository contains a data ingestion pipeline for NYC Yellow Taxi Trip Records (January 2025). The following instructions guide you through setting up and running the pipeline.

---

## Prerequisites

- **Docker Desktop** is running.
- **Python Virtual Environment** is active with dependencies installed:
  - `pandas`
  - `sqlalchemy`
  - `psycopg2-binary`

---

## 1. Data Acquisition

The raw data file is **not tracked by Git** (`*.parquet` is ignored). You must download it manually.

**Download the Data:**  
NYC Yellow Taxi Trip Records for January 2025:

[Download Link](https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-01.parquet)

**Place the file:**  
Ensure `yellow_tripdata_2025-01.parquet` is placed in the **root of your project directory** alongside your Python ingestion script.

---

## 2. Database Setup (Docker)

This starts a PostgreSQL server that acts as your data warehouse. It uses a **bind mount** to create a persistent volume:

```bash
docker run -d \
  --name pgdatabase \
  -e POSTGRES_USER="root" \
  -e POSTGRES_PASSWORD="root" \
  -e POSTGRES_DB="ny_taxi" \
  -v "c:/Users/mahmo/data engineering/project_one/ny_taxi":/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:13
