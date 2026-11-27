
# NYC Yellow Taxi Analytics & Machine Learning

## Overview

This project was developed as part of the Big Data
and NoSQL Databases course at the German International
University (GIU).

The project focuses on analyzing NYC Yellow Taxi
trip records using Apache Spark, Spark SQL, and
Spark MLlib to uncover urban mobility patterns,
customer purchasing behavior, geographical revenue
distribution, and tipping trends.

The project combines data engineering, large-scale
data processing, analytical querying, feature
engineering, and machine learning to support
data-driven urban transportation analysis.

## Project Objectives

- Process and analyze NYC Yellow Taxi trip data.
- Perform data cleaning and preprocessing.
- Integrate trip records with taxi zone geography.
- Apply feature engineering to enhance analysis.
- Perform analytical queries using Spark SQL
  and Spark DataFrames.
- Investigate geographical revenue distribution.
- Analyze customer tipping and payment behavior.
- Identify popular pickup locations and time windows.
- Explore inter-borough transportation patterns.
- Develop machine learning models for high-tip
  prediction.
- Compare model performance and feature importance.
- Generate insights relevant to urban mobility
  and driver strategy.

## My Role and Contributions

I led the data analysis project, contributing to
the development of an end-to-end Big Data and
machine learning workflow.

My contributions included:

- Data cleaning and preprocessing.
- Integration of taxi trip and geographical data.
- Feature engineering.
- Analytical query development.
- Spark SQL and DataFrame analysis.
- Machine learning model development.
- Model evaluation and comparison.
- Interpretation of analytical findings.

## Datasets

The project integrates two datasets.

### Taxi Trip Dataset

File: taxitripdata.csv

Contains NYC Yellow Taxi trip records, including
information related to:

- Pickup and drop-off locations
- Pickup and drop-off timestamps
- Trip distance
- Passenger count
- Fare amount
- Tip amount
- Payment type
- Additional trip charges

### Taxi Zone Geography Dataset

File: taxizonegeo.csv

Contains geographical information related to
NYC taxi zones and boroughs.

The datasets were integrated to support
location-based transportation analysis.

## Project Methodology

### Phase 1: Data Cleaning and Preprocessing

Prepared the datasets for analytical processing
through:

- Duplicate removal
- Handling missing values
- Handling zero values
- Data quality checks
- Integration of trip and geographical datasets

### Phase 2: Feature Engineering

Created additional features to enhance
analytical and predictive capabilities.

Engineered features included:

| Feature | Description |
|---|---|
| trip_duration_minutes | Trip duration in minutes |
| time_of_day | Time-based trip category |
| total_trip_cost | Combined fare, extras, taxes, tolls, and tip |
| fare_per_mile | Fare relative to trip distance |
| pickup_hour | Hour of trip pickup |
| pickup_season | Seasonal pickup category |
| encoded_boroughs | Numerical representation of borough information |

### Phase 3: Big Data Processing

Used Apache Spark to process and analyze
the integrated taxi datasets.

The analytical workflow utilized:

- Spark DataFrames
- Spark SQL
- Data filtering
- Data aggregation
- Dataset integration
- Analytical queries

## Exploratory Data Analysis

### 1. Payment Type Analysis

Identified the most common payment types
across different times of day.

This analysis explores customer payment
preferences and temporal transaction patterns.

### 2. Revenue by Borough

Analyzed revenue distribution across NYC
boroughs based on pickup locations.

Compared revenue with trip volume to explore
geographical transportation demand and
revenue patterns.

### 3. Tipping Behavior

Calculated average tip amounts across
different passenger counts.

This analysis investigates relationships
between passenger numbers and tipping behavior.

### 4. Pickup Location and Time Analysis

Identified frequently used pickup locations
and analyzed time windows associated with
high pickup activity.

The findings provide insights relevant
to driver positioning and trip demand.

### 5. Longest Trip Analysis

Identified the five longest trips and
examined their characteristics, including:

- Pickup and drop-off zones
- Trip duration
- Fare amount
- Payment type
- Potential anomalies

### 6. Inter-Borough Transportation Analysis

Identified frequently observed inter-borough
trip flows and analyzed revenue associated
with transportation routes.

This analysis explores movement patterns
across NYC boroughs.

## Machine Learning

### Problem Definition

The machine learning component focuses on
predicting whether a taxi trip is associated
with a high tip.

The problem was formulated as a binary
classification task.

### Target Variable

A binary target variable named high_tip
was created using the following condition:

high_tip = 1 if tip_amount > 0.15 * fare_amount

high_tip = 0 otherwise

A high-tip trip is therefore defined as
a trip where the recorded tip exceeds
15% of the fare amount.

### Feature Engineering for Machine Learning

The classification models utilized trip-related
features including:

- Trip distance
- Trip duration
- Fare per mile
- Passenger count
- Pickup hour
- Pickup season
- Encoded borough information

### Machine Learning Models

Three classical machine learning algorithms
were implemented using Spark MLlib.

#### Logistic Regression

Used as a binary classification model to
estimate the likelihood of high-tip trips.

#### Decision Tree

Used to identify decision rules and nonlinear
relationships between trip characteristics
and tipping behavior.

#### Random Forest

Used as an ensemble classification model
combining multiple decision trees.

### Model Evaluation

The trained models were compared using
classification accuracy.

Feature importance and feature contributions
were examined where supported by the
corresponding models.

The evaluation aimed to identify the most
suitable model for high-tip classification.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and machine learning |
| Apache Spark | Large-scale data processing |
| PySpark | Python interface for Apache Spark |
| Spark DataFrames | Data transformation and analysis |
| Spark SQL | Analytical querying and aggregation |
| Spark MLlib | Machine learning model development |
| Logistic Regression | Binary classification |
| Decision Tree | Tree-based classification |
| Random Forest | Ensemble classification |

## Key Features

- Big Data processing using Apache Spark
- NYC Yellow Taxi trip analysis
- Data cleaning and preprocessing
- Multi-dataset integration
- Geographical data analysis
- Time-based feature engineering
- Spark SQL analytical queries
- Revenue analysis by borough
- Payment behavior analysis
- Customer tipping analysis
- Pickup location analysis
- Inter-borough transportation analysis
- Trip anomaly investigation
- Binary classification
- High-tip prediction
- Machine learning model comparison
- Feature importance analysis

## Business and Urban Mobility Insights

The project explores analytical insights
relevant to:

### Driver Strategy

- Identifying frequently used pickup locations.
- Understanding time-based transportation demand.
- Exploring trip characteristics associated
  with higher recorded tips.

### Revenue Planning

- Comparing revenue distribution across boroughs.
- Analyzing relationships between trip volume
  and revenue.
- Investigating frequently used transportation
  routes.

### Customer Behavior

- Understanding payment preferences.
- Exploring tipping behavior.
- Identifying temporal purchasing patterns.
- Examining passenger-related trip characteristics.

## Limitations

The high-tip prediction model is an academic
machine learning prototype.

Its predictive capabilities depend on the
quality, completeness, and representativeness
of the available trip records.

Recorded tip amounts may not fully represent
actual tipping behavior, particularly for
cash payments.

Features such as completed trip duration,
distance, and final fare may not be available
before a trip begins.

Additional validation would be required before
using the model for real-world driver
recommendations or operational decisions.

## Project Outcomes

The project demonstrates the integration of
Big Data analytics and machine learning within
an end-to-end data science workflow.

The analysis provides insights into NYC taxi
trip patterns, revenue distribution, payment
behavior, geographical demand, and tipping
characteristics.

The machine learning component explores
high-tip classification using multiple
Spark MLlib algorithms.

## Skills Developed

- Python Programming
- Apache Spark
- PySpark
- Spark SQL
- Spark MLlib
- Big Data Analytics
- Data Engineering
- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Data Integration
- Exploratory Data Analysis
- Machine Learning
- Binary Classification
- Model Evaluation
- Data Visualization
- Business Analytics
- Geographical Data Analysis
- Project Leadership

## Project Information

- University: German International University (GIU)
- Course: Big Data and NoSQL Databases
- Duration: May 2025
- Project Type: Academic Team Project
- My Role: Project Lead and Data Science Contributor
- Domain: Urban Mobility and Transportation Analytics
- Approach: Big Data Analytics and Machine Learning

## References

- NYC Taxi and Limousine Commission Trip Record Data
- https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

- Apache Spark Documentation
- https://spark.apache.org/docs/latest/

- Spark SQL Documentation
- https://spark.apache.org/sql/

- Spark MLlib Documentation
- https://spark.apache.org/mllib/

