# Global Landslide Data Analysis Using Apache Spark

## 1. Project Overview

This project focuses on analysing historical global landslide records using **Apache Spark and PySpark**. The project uses the NASA Global Landslide Catalog to explore landslide patterns, geographical distributions, triggering factors, landslide characteristics and reported impacts.

Big Data processing techniques are applied to preprocess, transform and analyse the dataset. The analytical results are presented through visualisations to support the interpretation of global landslide trends.

## 2. Project Objectives

The objectives of this project are:

1. To analyse historical global landslide records using Apache Spark.
2. To identify patterns based on geographical locations, triggering factors and landslide characteristics.
3. To visualise and interpret global landslide trends and reported impacts.

## 3. Dataset Description

**Dataset:** NASA Global Landslide Catalog

**Data source:** NASA Global Landslide Catalog

The dataset contains historical records of reported landslide events from different countries around the world.

### Dataset Information

| Attribute | Description |
|---|---|
| Original records | 11,033 |
| Original columns | 31 |
| Selected columns | 13 |
| File format | CSV |
| Processing format | Parquet |

The original dataset is preprocessed using PySpark. Selected attributes are cleaned, converted into appropriate data types and stored in Parquet format for subsequent analysis.

The selected attributes include event date, landslide category, trigger, size, setting, fatalities, injuries, country information and geographical coordinates.

Refer to [`dataset/README.md`](dataset/README.md) for additional dataset information.

## 4. Technologies and Tools

The following technologies and tools are used in this project:

- **Apache Spark 3.5.0** – Distributed data processing.
- **PySpark** – Data preprocessing, transformation and analysis.
- **Python** – Data processing and visualisation.
- **JupyterLab** – Interactive development environment.
- **Docker** – Containerisation and environment setup.
- **Pandas** – Data handling for visualisation.
- **Matplotlib** – Data visualisation.
- **Git and GitHub** – Version control and project collaboration.

## 5. Project Structure

```text
DSC650-Global-Landslide-Analysis/
│
├── dataset/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 03_data_analysis.ipynb
│   ├── 04_data_visualization.ipynb
│   └── visualizations/
│       ├── chart_1_country.png
│       ├── chart_2_yearly.png
│       ├── chart_3_triggers.png
│       ├── chart_4_geographical.png
│       └── chart_5_monthly.png
│
├── report/
│
├── docker-compose.yml
├── requirements.txt
├── .gitignore
└── README.md
```

### Notebook Descriptions

| Notebook | Description |
|---|---|
| `01_data_exploration.ipynb` | Initial dataset exploration and understanding. |
| `03_data_analysis.ipynb` | Data processing and execution of ten analytical queries using PySpark. |
| `04_data_visualization.ipynb` | Creation of charts to present the analytical findings. |

## 6. Data Analysis

The project performs ten analytical queries to investigate historical landslide patterns:

1. Identify countries with the highest number of recorded landslides.
2. Determine the most common landslide triggering factors.
3. Analyse the distribution of landslide categories.
4. Examine the distribution of landslide sizes.
5. Identify years with the highest number of recorded landslides.
6. Analyse the monthly distribution of landslide events.
7. Identify countries with the highest reported fatalities.
8. Examine reported fatalities according to landslide size.
9. Identify the most common landslide settings.
10. Analyse the geographical distribution of recorded landslide events.

## 7. Data Visualisation

Five visualisations are generated to present the analytical results:

| Chart | Description |
|---|---|
| Chart 1 | Top 10 Countries by Recorded Landslide Events |
| Chart 2 | Yearly Distribution of Landslide Events |
| Chart 3 | Distribution of Landslide Triggering Factors |
| Chart 4 | Global Geographical Distribution of Recorded Landslide Events |
| Chart 5 | Monthly Distribution of Landslide Events |

The visualisations are available in the [`notebooks/visualizations/`](notebooks/visualizations/) directory.

## 8. Installation and Execution

### Prerequisites

Ensure that the following tools are installed:

- Git
- Docker Desktop
- Docker Compose

### Step 1: Clone the Repository

```bash
git clone <https://github.com/arifrusyaidi04/DSC650-Global-Landslide-Analysis.git>
```

### Step 2: Navigate to the Project Directory

```bash
cd DSC650-Global-Landslide-Analysis
```

### Step 3: Add the Dataset

Place the NASA Global Landslide Catalog CSV file inside the `dataset/` directory.

The expected filename is:

```text
Global_Landslide_Catalog_Export.csv
```

### Step 4: Start the Docker Environment

```bash
docker compose up -d
```

### Step 5: Access JupyterLab

Open the following address in your browser:

```text
http://localhost:8890/lab
```

Retrieve the Jupyter access token using:

```bash
docker compose logs jupyter
```

### Step 6: Run the Notebooks

Execute the notebooks in the following order:

1. `01_data_exploration.ipynb`
2. `03_data_analysis.ipynb`
3. `04_data_visualization.ipynb`

**Note:** The dataset and generated Parquet files are excluded from the Git repository. Users must provide the original CSV dataset before running the complete workflow.

## 9. Group Members

| No. | Name | Main Responsibility |
|---|---|---|
| 1 | Arif | Project coordination, dataset exploration, analytical requirements and documentation |
| 2 | Meor | Database design, ERD, ETL process and system requirements |
| 3 | Zarul | Spark implementation, data preprocessing and analytical queries |
| 4 | Syakirin | Data visualisation, findings interpretation and conclusion |

## 10. Project Limitations

- The dataset contains historical reported landslide events and may not represent every landslide worldwide.
- Missing values in certain attributes may affect specific analytical results.
- Reporting coverage and data availability may differ between countries.
- The analysis identifies historical patterns and associations; it does not establish causation or predict future landslide events.
- Fatality analysis is based on available reported fatality records.

## 11. Acknowledgement

This project is developed as part of the **DSC650 course group project**. The group acknowledges NASA for providing the Global Landslide Catalog dataset used in this study.

---

**Project:** Global Landslide Data Analysis Using Apache Spark  
**Course:** DSC650  
**Academic Session:** 20264