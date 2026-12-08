<div align="center">

# Clinical Data Exploratory Analysis | Five-Year Mortality

**Clinical Data Science · Statistical Analysis · Data Cleaning · Feature Selection**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black)

Academic data science project · 2025

</div>

## Overview

Exploratory analysis and preparation of a clinical dataset with a five-year mortality target (`dead_5y`). The original dataset, named `death_prediction_synthetic.csv`, contains 12,438 rows and 45 columns. The archived filtered, processed and imputed datasets each contain 9,359 rows. The project focuses on preparing data for future statistical modeling rather than training a validated mortality prediction model.

## Analysis workflow

```mermaid
flowchart LR
    A[Initial EDA] --> B[Cleaning]
    B --> C[Repeated EDA]
    C --> D[Imputation]
    D --> E[Feature selection]
```

| Stage | Material |
| :--- | :--- |
| 01 · Initial EDA | [Raw_Data](Work_Files/Raw_Data): profiling, correlations, statistical comparisons, outliers and missingness |
| 02 · Cleaning | [Outlier analysis](Work_Files/Clean_Data/2_A) and [missing-data analysis](Work_Files/Clean_Data/2_B) |
| 03 · Repeated EDA | [3_New_EDA](Work_Files/Clean_Data/3_New_EDA): repeat profiling and compare summary statistics |
| 04 · Imputation | [4_Imputation](Work_Files/Clean_Data/4_Imputation): KNN-based imputation |
| 05 · Feature selection | [5_Feature_Selection](Work_Files/Clean_Data/5_Feature_Selection): correlations, t-tests and chi-square tests |

## Methods

- Sweetviz and descriptive profiling
- Correlation analysis and statistical hypothesis tests
- IQR and Z-score outlier detection
- Log, Box-Cox and Yeo-Johnson transformations
- Missingness analysis and KNN imputation
- Feature assessment in relation to the five-year mortality outcome

## Repository contents

This upload bundle preserves the original directory organization for the nine notebooks and one Python script, together with aggregate CSV summaries and selected text summaries. Notebook cell sources are retained; stored execution outputs and notebook metadata are cleared to avoid accidental disclosure. One notebook occurs twice in the original archive and is retained in both stages for provenance. The scripts retain their original input names and may require path adjustments (including `filtered_data (2).csv` versus `filtered_data.csv`) before execution. The repeated EDA notebook is byte-identical in the source archive to the initial EDA notebook and still refers to the initial dataset; review the input before using it for the repeated analysis.

## Getting started

Open the notebooks with Jupyter or Google Colab. Use an authorized input dataset and review the filenames and relative paths before running. Python dependencies used in the source include pandas, NumPy, SciPy, scikit-learn, matplotlib, seaborn, Sweetviz and fpdf. Some cells use Google Colab-specific file download calls. The notebooks have not been re-executed for this documentation.

## Data availability and responsible use

Patient-level CSV files, original reports, figures and HTML profiling reports are not included in this upload bundle. Although the source filename identifies the data as synthetic, provenance and permission to redistribute the records and derived reports should be confirmed before publication. This is an academic exploratory analysis, not a clinically validated prediction system.

## Author

[Raz Dadon](https://github.com/RaDoN135)
