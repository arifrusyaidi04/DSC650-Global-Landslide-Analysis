# Dataset Documentation

## 1. Dataset Information

**Dataset Name:** Global Landslide Catalog

**Project Title:** Global Landslide Data Analysis Using Apache Spark

**File Format:** CSV (Comma-Separated Values)

**Dataset Period:** 1988–2017

**Number of Records:** 11,033

**Number of Columns:** 31

**Countries Covered:** 141

## 2. Dataset Description

The Global Landslide Catalog contains historical records of landslide events reported around the world. Each record provides information about a landslide event, including its date, geographical location, category, triggering factor, size and reported impacts.

This dataset will be used to analyse historical landslide patterns using Apache Spark. The analysis will focus on geographical distribution, landslide characteristics, triggering factors and reported impacts.

## 3. Important Attributes

| Attribute | Description |
|---|---|
| event_id | Unique identifier for each landslide event |
| event_date | Date when the landslide occurred |
| landslide_category | Classification of the landslide |
| landslide_trigger | Reported triggering factor |
| landslide_size | Recorded size of the landslide |
| fatality_count | Number of reported fatalities |
| injury_count | Number of reported injuries |
| country_name | Country where the event occurred |
| admin_division_name | Administrative region |
| longitude | Geographic longitude |
| latitude | Geographic latitude |
| landslide_setting | Environmental setting of the landslide |
| storm_name | Associated storm name, if recorded |

## 4. Data Quality Assessment

Initial inspection identified the following data quality issues:

- The `event_time` column contains no recorded values.
- The `notes` column has many missing values.
- The `storm_name` column has many missing values.
- The `injury_count` and `fatality_count` columns contain missing values.
- Latitude and longitude values are available for all records.
- No duplicate `event_id` values were identified.

Missing values will be examined and handled appropriately during data preprocessing. Missing injury and fatality counts will not automatically be treated as zero.

## 5. Planned Data Analysis

The dataset will support the following analysis:

1. Identify countries with the highest number of recorded landslides.
2. Analyse the most common landslide triggering factors.
3. Identify the most frequent landslide categories.
4. Examine the distribution of landslide sizes.
5. Analyse annual landslide occurrence trends.
6. Identify months with the highest landslide occurrences.
7. Compare reported fatalities across countries.
8. Examine the relationship between landslide size and reported fatalities.
9. Analyse landslide occurrences according to environmental settings.
10. Examine the geographical distribution of recorded landslide events.

## 6. Tools and Technologies

- Apache Spark
- PySpark
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## 7. Data Usage

The dataset will be used for academic purposes in the DSC650 group project. The original dataset should remain unchanged. A separate processed dataset will be created during the preprocessing stage.

(https://www.kaggle.com/datasets/pratul007/global-landslide-catalog-export)