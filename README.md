# Hawaii Climate Data Analysis and REST API

## Project Overview

This project explores historical climate data from weather stations across Hawaii using Python, SQLAlchemy, SQLite, Pandas and Matplotlib.

The project combines relational database querying, exploratory data analysis, statistical analysis, data visualisation and REST API development to investigate historical precipitation and temperature patterns.

A Flask-based API provides programmatic access to climate data, allowing users to retrieve weather observations, station information and temperature statistics for selected date ranges.

## Project Objectives

- Establish a connection between Python and a relational database.
- Extract and manipulate climate data using SQLAlchemy ORM queries.
- Analyse historical precipitation and temperature patterns.
- Evaluate weather station activity and observation frequency.
- Calculate descriptive statistics using Pandas.
- Communicate analytical findings through data visualisations.
- Develop a REST API for accessing historical climate data.
- Return queried data in a structured JSON format.

## Technologies and Tools

- Python
- SQL
- SQLAlchemy
- SQLite
- Pandas
- Matplotlib
- Flask
- REST API
- JSON
- Jupyter Notebook
- Git and GitHub

## Dataset Overview

The project uses historical climate observations stored in a SQLite database (`hawaii.sqlite`).

| Dataset Metric | Description |
|---|---|
| Database | Hawaii Climate Database |
| Database type | SQLite |
| Weather stations | 9 |
| Most recent observation | 23 August 2017 |
| Most active station | USC00519281 |
| Primary measurements | Precipitation and temperature |

### Database Structure

The database contains two main tables: `measurement` and `station`.

#### Measurement Table

| Variable | Description |
|---|---|
| `id` | Unique measurement identifier |
| `station` | Weather station identification code |
| `date` | Date of the weather observation |
| `prcp` | Recorded precipitation |
| `tobs` | Recorded temperature observation |

#### Station Table

| Variable | Description |
|---|---|
| `id` | Unique record identifier |
| `station` | Weather station identification code |
| `name` | Weather station name |
| `latitude` | Geographical latitude |
| `longitude` | Geographical longitude |
| `elevation` | Weather station elevation |

## Part 1: Climate Data Exploration and Analysis

### Database Integration

SQLAlchemy was used to establish a connection between Python and the SQLite climate database.

The database integration process involved:

- Establishing a database connection using `create_engine()`.
- Reflecting the existing database schema using `automap_base()`.
- Mapping database tables to Python classes.
- Creating references to the measurement and station tables.
- Establishing a SQLAlchemy session to execute database queries.
- Extracting query results for further analysis using Pandas.
- Closing database sessions after completing the analysis.

This approach demonstrates the use of Object-Relational Mapping (ORM) to interact with relational databases through Python.

### Precipitation Analysis

The precipitation analysis investigates rainfall observations during the final 12 months of available climate data.

The analytical process involved:

1. Identifying the most recent observation date in the database.
2. Dynamically determining the previous 12-month period.
3. Querying relevant precipitation records using SQLAlchemy.
4. Extracting observation dates and precipitation values.
5. Transforming the query results into a Pandas DataFrame.
6. Sorting observations in chronological order.
7. Visualising precipitation patterns using Matplotlib.
8. Calculating descriptive statistics using Pandas.

### Analytical Questions

- How did precipitation vary over the observation period?
- When were significant precipitation events recorded?
- What were the minimum, maximum and average precipitation values?
- What patterns can be identified from historical rainfall observations?

### Weather Station Analysis

The station analysis investigates the distribution of climate observations across Hawaii's weather monitoring stations.

The analytical process involved:

- Calculating the total number of weather stations.
- Grouping climate observations by station.
- Calculating observation counts for each station.
- Ranking weather stations by observation frequency.
- Identifying the station with the highest number of observations.
- Calculating minimum, maximum and average temperatures for the most active station.
- Extracting temperature observations for the final 12 months of available data.
- Visualising the temperature distribution using a histogram with 12 bins.

## Key Findings

- The climate database contains records from nine weather stations.
- The most recent climate observation was recorded on 23 August 2017.
- Weather station USC00519281 recorded the highest number of observations, making it the most active station in the dataset.
- Historical precipitation observations provide insights into rainfall variability over the final 12 months of available data.
- Temperature observations from the most active station provide a basis for understanding historical temperature distribution and variability.

## Data Visualisation

Matplotlib and Pandas were used to develop visualisations supporting the interpretation of climate data.

### Precipitation Over Time

A time-series visualisation was created to examine precipitation patterns over a 12-month period and identify periods of significant rainfall.

### Temperature Distribution

A histogram was created to examine the distribution of temperature observations recorded by the most active weather station over a 12-month period.

These visualisations help communicate patterns and variations that may not be immediately apparent in raw database records.

## Part 2: Climate REST API Development

### Project Description

Following the exploratory climate analysis, a REST API was developed using Flask to provide programmatic access to the SQLite climate database.

The API enables users and external applications to retrieve climate information without needing direct access to the underlying database or write SQL queries.

SQLAlchemy was used to manage database connections and execute queries, while Flask was used to define API endpoints and return results in JSON format.

### API Endpoints

| Endpoint | Description |
|---|---|
| `/` | Homepage displaying available API endpoints |
| `/api/v1.0/precipitation` | Returns precipitation observations for the final 12 months of available data |
| `/api/v1.0/stations` | Returns weather station information |
| `/api/v1.0/tobs` | Returns temperature observations for the most active station over the final 12 months |
| `/api/v1.0/<start>` | Returns temperature statistics from a specified start date |
| `/api/v1.0/<start>/<end>` | Returns temperature statistics within a specified date range |

### Dynamic Temperature Queries

The API supports user-defined date parameters, allowing users to retrieve temperature statistics for specific periods.

The calculated statistics include:

- **TMIN:** Minimum recorded temperature.
- **TAVG:** Average recorded temperature.
- **TMAX:** Maximum recorded temperature.

This functionality demonstrates the integration of dynamic database queries with web-based data services.

### API Features

- Integration with a relational SQLite database.
- Static and dynamic API endpoints.
- Parameter-based database filtering.
- SQL aggregation and statistical calculations.
- Structured JSON responses.
- Reusable access to historical climate data.
- Separation of data storage and application functionality.

## Analytical Workflow

1. Connect to the SQLite database.
2. Reflect the database schema using SQLAlchemy.
3. Extract relevant climate observations.
4. Transform query results into Pandas DataFrames.
5. Perform exploratory and statistical analysis.
6. Develop data visualisations.
7. Build Flask API endpoints.
8. Deliver climate information through JSON responses.

## Technical Skills Demonstrated

- Relational database management
- SQL querying and aggregation
- Object-Relational Mapping (ORM)
- Database schema reflection
- Python database integration
- Data extraction and transformation
- Pandas DataFrame manipulation
- Exploratory data analysis
- Descriptive statistical analysis
- Time-series data exploration
- Data visualisation
- REST API development
- Dynamic query filtering
- JSON data processing
- Data delivery and application integration

## Practical Applications

The analytical and engineering techniques demonstrated in this project can be applied across different industries, including:

- Environmental monitoring and weather analytics.
- Agricultural planning.
- Tourism and travel analytics.
- Business intelligence and reporting.
- Historical data exploration.
- Database-driven web applications.
- Automated data services.
- Integration between databases and external applications.

## Future Improvements

- Develop an interactive climate dashboard using Power BI or Plotly.
- Visualise weather station locations using geographical maps.
- Compare precipitation and temperature patterns across different stations.
- Investigate seasonal climate trends.
- Implement automated data quality and validation checks.
- Explore weather forecasting using time-series models.
- Migrate the SQLite database to PostgreSQL.
- Add API documentation using Swagger or OpenAPI.
- Implement API error handling and automated testing.
- Deploy the API to a cloud-based platform.

## Conclusion

This project demonstrates an end-to-end data analytics workflow that combines database integration, data extraction, exploratory analysis, statistical calculations, data visualisation and API development.

By integrating Python, SQLAlchemy, SQLite and Flask, the project showcases how historical data stored in a relational database can be transformed into meaningful analytical insights and made accessible through a REST API.

## Author

**Ola Olupeka — Data Analyst**

Python | SQL | SQLAlchemy | Power BI | Data Analytics | Database Management | API Development | Business Intelligence
