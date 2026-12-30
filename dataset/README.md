# Dataset Documentation

## 1. Dataset Information

- **Dataset Name:** Global Landslide Catalog Export
- **Original Publisher:** National Aeronautics and Space Administration (NASA)
- **Download Platform:** Kaggle
- **Dataset Contributor:** pratul007
- **File Format:** CSV
- **Number of Records:** 11,033
- **Number of Columns:** 31
- **Countries Covered:** 141
- **Recorded Period:** 1988–2017

## 2. Dataset Sources

**Kaggle Download Page:**

https://www.kaggle.com/datasets/pratul007/global-landslide-catalog-export?resource=download

**Original NASA Dataset:**

https://catalog.data.gov/dataset/global-landslide-catalog-export

The dataset was downloaded from Kaggle. NASA is identified as the original publisher of the Global Landslide Catalog Export.

## 3. Dataset Description

The Global Landslide Catalog contains historical records of landslide events reported around the world. Each record provides information about a landslide event, including its date, geographical location, category, triggering factor, size and reported impacts.

This dataset will be analysed using Apache Spark to identify historical landslide patterns based on geographical distribution, triggering factors, landslide characteristics and reported impacts.

## 4. Important Attributes

| Attribute | Description |
|---|---|
| event_id | Unique event identifier |
| event_date | Date of the landslide |
| landslide_category | Landslide classification |
| landslide_trigger | Reported triggering factor |
| landslide_size | Recorded landslide size |
| fatality_count | Reported fatalities |
| injury_count | Reported injuries |
| country_name | Country of occurrence |
| admin_division_name | Administrative region |
| longitude | Geographic longitude |
| latitude | Geographic latitude |
| landslide_setting | Environmental setting |
| storm_name | Associated storm, if recorded |

## 5. Data Quality Assessment

Initial inspection identified these issues:

- `event_time` contains entirely missing values.
- `notes` contains many missing values.
- `storm_name` contains many missing values.
- `injury_count` and `fatality_count` contain missing values.
- Latitude and longitude are available for all records.
- No duplicate `event_id` values were identified.

Missing values will be examined during preprocessing. Missing injury and fatality counts will not automatically be replaced with zero.

## 6. Planned Data Analysis

1. Identify countries with the highest number of recorded landslides.
2. Analyse the most common landslide triggering factors.
3. Identify the most frequent landslide categories.
4. Examine the distribution of landslide sizes.
5. Analyse annual landslide occurrence trends.
6. Identify months with the highest landslide occurrences.
7. Compare reported fatalities across countries.
8. Examine the relationship between landslide size and reported fatalities.
9. Analyse landslide occurrences according to environmental settings.
10. Examine the geographical distribution of landslide events.

## 7. Tools and Technologies

- Apache Spark
- PySpark
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## 8. Data Usage

The dataset will be used for academic purposes in the DSC650 group project.

The original CSV file will remain unchanged. A separate processed dataset will be generated during the data preprocessing stage.

**Licence:** Verify the applicable Kaggle dataset licence and original NASA data terms before redistribution.

### CSV Parsing and Data Quality

During initial data exploration, the dataset was found to contain 11,041 rows when loaded using the default Spark CSV reader. Further investigation identified eight additional rows containing fragments of text from multiline fields.

The CSV was reloaded using Spark's `multiLine` option to correctly interpret quoted fields containing line breaks. The corrected dataset contains **11,033 records and 31 columns**.

This parsing correction was performed before subsequent data cleaning and analysis to reduce the risk of incorrect column alignment.

## 9. References

Kirschbaum, D. B., Adler, R., Hong, Y., Hill, S., & Lerner-Lam, A. (2010). A global landslide catalog for hazard applications: Method, results, and limitations. *Natural Hazards, 52*(3), 561–575. https://doi.org/10.1007/s11069-009-9401-4

Kirschbaum, D. B., Stanley, T., & Zhou, Y. (2015). Spatial and temporal analysis of a global landslide catalog. *Geomorphology, 249*, 4–15. https://doi.org/10.1016/j.geomorph.2015.03.016