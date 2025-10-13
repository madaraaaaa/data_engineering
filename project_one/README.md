1. Core Data Pipeline Execution
This section assumes you have already cloned the repository, created and activated your Python virtual environment, and installed the necessary dependencies (pandas, sqlalchemy, psycopg2-binary).

Prerequisites Summary:
Docker Desktop is running.

The required Python libraries are installed in your active environment.

2. Data Acquisition (Crucial Step)
The raw data file is not tracked by Git (*.csv and *.parquet are ignored) to keep the repository small and manageable.

Download the Data: The project uses the NYC Yellow Taxi Trip Records for January 2025.

Download Link: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2025-01.parquet

Place the file: Ensure the downloaded file (yellow_tripdata_2025-01.parquet) is placed in the same folder as your Python ingestion script (your_ingestion_script.py).

3. Database Setup (Docker)
This process starts the PostgreSQL server, which acts as the data warehouse. It uses a bind mount to create a persistent volume for your data in the project_one/ny_taxi folder.

Start the PostgreSQL Server:
Run the following command. Note that the volume path must be correctly enclosed in quotes due to the space in data engineering.

# Running in detached mode (-d) keeps your terminal free
docker run -d \
  --name pgdatabase \
  -e POSTGRES_USER="root" \
  -e POSTGRES_PASSWORD="root" \
  -e POSTGRES_DB="ny_taxi" \
  -v "c:/Users/mahmo/data engineering/project_one/ny_taxi":/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:13

The database is now running and listening on localhost:5432.

4. Run Data Ingestion Pipeline
Your Python script is designed to read the large Parquet file in chunks (using chunksize=10000) and write it directly to the running PostgreSQL server using SQLAlchemy for a reliable connection.

Connection Details (Hardcoded in Python):

Engine String: postgresql://root:root@localhost:5432/ny_taxi

Table Name: yellow_taxi_data

Execute the Ingestion Script:
Run the Python file that contains your create_engine and df.to_sql logic.

# Replace with your actual Python file name (e.g., 'ingest_data.py')
python your_ingestion_script.py

5. Verification
You can verify that the data was loaded correctly and inspect the table schema by connecting directly to the database inside the running container.

Access the PostgreSQL Client:

# Execute the psql client inside the running container
docker exec -it pgdatabase psql -U root -d ny_taxi
# (Enter password: root when prompted)

Verify Schema and Data (Inside the psql prompt ny_taxi=#):

Check Schema: \d yellow_taxi_data

View Data: SELECT * FROM yellow_taxi_data LIMIT 5;