# AQIM

This statistical report for the project AQIM (Adherence to Quality Indicators in Medical Treatment) tracks adherence to quality indicators in medical treatment protocols. The project focuses on measuring and reporting various aspects of patient care including:

- **Diagnosis & Assessment**: Time to diagnostic MRI, pathology review, molecular marker analysis
- **Treatment Management**: Surgical interventions, radiotherapy, chemotherapy protocols
- **Quality Metrics**: Treatment timing, duration, dose intensity modifications
- **Outcomes**: Progression-free survival, long-term follow-up, end-of-life care
- **Patient Demographics**: Comprehensive patient characteristics and symptom tracking

## Key Features

- **Data Integration**: Connects to REDCap database via API for patient data retrieval
- **Statistical Analysis**: Uses R packages (tidyverse, gtsummary, ggsurvfit) for comprehensive analysis
- **Interactive Reporting**: Generates HTML reports with code folding and interactive tables
- **Quality Indicator Tracking**: Monitors 22+ quality indicators across diagnosis, treatment, and outcomes
- **Survival Analysis**: Progression-free survival and long-term outcome tracking

## Structure

- `index.qmd` - Main analysis document with R code and visualizations
- `docs/` - Generated HTML reports and documentation
- `.Renviron` - Environment configuration for database credentials

## Technology Stack

- **R** - Primary analysis language
- **Quarto** - Document generation and reporting
- **REDCap** - Data management platform
- **R Packages**: tidyverse, gtsummary, consort, Gmisc, lubridate, ggsurvfit, reactable

