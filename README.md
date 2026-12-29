# Fitness for use of routine inpatient stroke records in Uganda

R code for the manuscript:

> **Fitness for use of routine inpatient stroke records for research: a multicenter assessment of documentation completeness in five tertiary hospitals in Uganda**
> Nakasendwa S, et al. (manuscript in preparation)

## About the study

We reviewed 1,214 inpatient records of CT-confirmed stroke patients admitted to five tertiary hospitals in Uganda between January 2023 and December 2025. The code measures how completely each item was documented and how many records contain everything needed for six common research uses.

## Files

| File | Description |
|---|---|
| `Additional_file_2_stroke_records_analysis.Rmd` | Data quality checks and completeness analysis, step by step |
| `README.md` | This file |

## How to run the analysis

1. Install [R](https://cran.r-project.org) (version 4.6.2 was used) and [RStudio](https://posit.co/download/rstudio-desktop/).
2. Install the packages once:

   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "ggh4x", "writexl", "rmarkdown"))
   ```

3. Put the `.Rmd` file and the dataset, named `Uganda.xlsx`, in the same folder.
4. Open the `.Rmd` file in RStudio and click **Knit**.

## Outputs

Knitting creates an HTML report and a folder called `outputs` containing:

| File | Contents |
|---|---|
| `completeness_tables.xlsx` | Data checks, item completeness (Table S1), record score and fitness for use (Table 3), findings charted only when present, and the data behind Figure 3 |
| `Figure2_completeness_heatmap.png` | Completeness by item and hospital |
| `Figure3_completeness_by_year.png` | Completeness by hospital and year of admission |

## Definitions

- **Recorded:** any entry was present, including "Unknown".
- **Known (documented):** an informative value was present, such as yes or no, a number or a date.
- **Completeness:** the percentage of all records in which the item was known.

## Data availability

The dataset is **not included** in this repository because it contains patient-level information. It is available from the corresponding author on reasonable request, subject to approval by the participating hospitals.

## Ethics

The study was approved by the Research Ethics Committee of the School of Public Health, Makerere University (SPH-2025-880) and registered with the Uganda National Council for Science and Technology (HS7282ES).

## Contact

Suzan Nakasendwa, School of Public Health, Makerere University, Kampala, Uganda. Please use the Issues tab of this repository for questions about the code.
