# Weather Data Engineering Project

## 1. Project Overview

This project implements a weather data engineering pipeline using Python, Apache Airflow, PostgreSQL and Metabase.

The pipeline collects weather information for five major Indian cities using the Open-Meteo API.

The extracted data is validated, stored in CSV files and loaded into PostgreSQL for visualization through Metabase.

The project is developed and executed using GitHub Codespaces without Docker.

## 2. Technologies Used

- Python
- Apache Airflow 3.4.0
- GitHub Codespaces
- PostgreSQL
- Metabase
- Open-Meteo API
- Pandas
- Requests
- SQLAlchemy

## 3. Cities Covered

1. Bengaluru
2. Mumbai
3. Delhi
4. Chennai
5. Hyderabad

## 4. Project Structure

```text
Weather-Data-Engineering/
│
├── dags/
│   ├── current_weather_dag.py
│   ├── historical_weather_dag.py
│   └── weather_forecast_dag.py
│
├── data/
│   ├── current_weather.csv
│   ├── historical_weather.csv
│   └── weather_forecast.csv
│
├── load_csv_to_postgres.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 5. Project Workflows

### A. Current Weather DAG

DAG ID: current_weather_dag

- Extracts current weather information for five Indian cities.
- Collects temperature, relative humidity and wind speed.
- Uses the Open-Meteo Forecast API.
- Generates current_weather.csv.

### B. Historical Weather DAG

DAG ID: historical_weather_dag

Tasks:

1. Extract historical weather data.
2. Validate the extracted records.
3. Generate historical_weather.csv.

The dataset includes mean temperature, mean humidity, total precipitation and maximum wind speed.

Data period: December 1, 2025 to December 7, 2025.

### C. Weather Forecast DAG

DAG ID: weather_forecast_dag

Tasks:

1. Extract seven-day weather forecast data.
2. Validate the extracted records.
3. Generate weather_forecast.csv.

The dataset includes maximum temperature, minimum temperature, precipitation and maximum wind speed.

## 6. API Used

Open-Meteo API:

https://open-meteo.com/

Endpoints:

- https://api.open-meteo.com/v1/forecast
- https://archive-api.open-meteo.com/v1/archive

No API key is required for the endpoints used in this project.

## 7. Execution Environment

The project is executed in GitHub Codespaces without Docker.

### Install dependencies

Create and activate a Python virtual environment.

Install Apache Airflow 3.4.0 using its official Python-version-specific constraints file.

Install the additional dependencies using:

```bash
pip install -r requirements.txt
```

### Start Airflow

Configure the project directory:

```bash
export AIRFLOW_HOME="$PWD/.airflow"
export AIRFLOW__CORE__DAGS_FOLDER="$PWD/dags"
export AIRFLOW__CORE__LOAD_EXAMPLES=False
```

Start Airflow:

```bash
airflow standalone
```

Access the Airflow interface through forwarded port 8080.

### Execute the DAGs

1. Open the Airflow interface.
2. Locate the three weather DAGs.
3. Trigger each DAG manually.
4. Monitor task execution.
5. Verify the generated CSV files in the data folder.

## 8. Data Storage

The pipeline generates three CSV files:

- current_weather.csv
- historical_weather.csv
- weather_forecast.csv

These files are stored in the project's data directory.

## 9. PostgreSQL Integration

The Python script load_csv_to_postgres.py loads the generated CSV files into PostgreSQL.

The database is named weather_db.

Three tables are created:

- current_weather
- historical_weather
- weather_forecast

## 10. Data Visualization Using Metabase

Metabase connects to the PostgreSQL database to visualize the weather datasets.

The dashboards provide:

- Current temperature comparison across cities.
- Humidity and wind speed analysis.
- Historical temperature trends.
- Historical rainfall comparisons.
- Seven-day weather forecasts.

Metabase is accessed through forwarded port 3000 in GitHub Codespaces.

## 11. Expected Outcome

The project demonstrates an end-to-end weather data engineering pipeline involving:

1. Weather data extraction using APIs.
2. Workflow orchestration using Apache Airflow.
3. Data validation.
4. CSV generation.
5. PostgreSQL integration.
6. Interactive data visualization using Metabase.

## 12. Future Improvements

- Automate scheduled DAG execution.
- Implement incremental database loading.
- Add additional Indian cities.
- Introduce advanced data quality checks.
- Develop more detailed analytical dashboards.
