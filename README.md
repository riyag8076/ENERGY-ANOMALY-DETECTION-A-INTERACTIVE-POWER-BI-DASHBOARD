# ENERGY-ANOMALY-DETECTION-A-INTERACTIVE-POWER-BI-DASHBOARD
# Energy Consumption Anomaly Detection & Analytics Platform

## Project Overview
An end-to-end Big Data Analytics and Machine Learning project designed to identify unusual energy consumption patterns using large-scale smart-meter data.

The platform combines distributed data processing, machine learning-based anomaly detection, and interactive Power BI dashboards to support energy monitoring, anomaly identification, and data-driven decision-making.

## Key Features

- **Big Data Processing:** Processed 21.39M+ smart-meter readings using PySpark.
- **Data Preprocessing:** Performed data cleaning, aggregation, transformation, and window-based feature engineering.
- **Machine Learning:** Implemented Z-score analysis and Isolation Forest for unsupervised anomaly detection.
- **Anomaly Identification:** Identified 679 high-priority anomalous meter-days.
- **Analytics:** Generated 44,610 meter-day analytical records.
- **Data Visualization:** Developed five interactive Power BI dashboards.

## Technology Stack

- Python
- PySpark
- Pandas
- Scikit-learn
- Isolation Forest
- Statistical Z-score Analysis
- Power BI
- SQL
- FastAPI
- React

## Power BI Dashboards

The project includes five dashboards:

1. Anomaly Analysis Dashboard
2. Energy Consumption Trends
3. District-wise Comparison
4. Meter Exploration
5. Data Quality Monitoring

## Machine Learning Approach

**1. Z-score Analysis**

Uses statistical deviation to identify unusually high or low energy consumption patterns.

**2. Isolation Forest**

An unsupervised machine learning algorithm that isolates unusual observations using random partitioning to identify potential anomalies.

## Project Workflow

1. Smart-meter dataset collection
2. Data preprocessing using PySpark
3. Feature engineering and aggregation
4. Anomaly detection using Z-score and Isolation Forest
5. Anomaly results generation
6. Power BI dashboard development
7. Analytical visualization and monitoring

## Project Outcomes

- Processed over 21.39 million smart-meter readings.
- Generated 44,610 analytical meter-day records.
- Identified 679 high-priority anomalous meter-days.
- Developed five Power BI dashboards for interactive analysis.

## Deployment

The web interface can be deployed using Vercel. Power BI reports can be embedded using an appropriate Power BI sharing or embedding method.

## Purpose

To demonstrate the practical application of Big Data Engineering, Machine Learning, and Business Intelligence in energy consumption monitoring and anomaly detection.
