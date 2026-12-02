

# Healthcare Operations & Clinical Outcomes Analysis

An end-to-end healthcare data analytics project examining hospital operations, patient readmission, mortality patterns and clinical outcomes across 100,000 patient records.

**Tools:** Microsoft Excel | MySQL | Power BI

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Project Objectives](#project-objectives)
4. [Analytical Questions](#analytical-questions)
5. [Dataset Overview](#dataset-overview)
6. [Data Preparation and Quality Assessment](#data-preparation-and-quality-assessment)
7. [Tools and Technologies](#tools-and-technologies)
8. [SQL Analysis and Methodology](#sql-analysis-and-methodology)
9. [Power BI Dashboard](#power-bi-dashboard)
10. [Key Findings](#key-findings)
11. [Recommendations](#recommendations)
12. [Project Limitations](#project-limitations)
13. [Conclusion](#conclusion)
14. [Project Structure and Repository Navigation](#project-structure-and-repository-navigation)

---

## 1. Project Overview

This project explores hospital operational performance and clinical outcomes using a dataset containing 100,000 patient records across 10 hospital departments.

The analysis examines patient distribution, waiting times, length of hospital stay, readmission patterns, mortality and recovery outcomes. It uses Microsoft Excel for initial data review and preparation, MySQL for structured data exploration and analysis, and Power BI to develop interactive dashboards for communicating findings.

The purpose is to examine patterns within hospital operations and patient outcomes, identify areas that may require further investigation, and translate the findings into insights that can support evidence-based operational and clinical discussions.

## 2. Business Problem

Hospital operations generate large amounts of patient information, but having access to records does not automatically make it easy to understand operational performance or identify patterns in patient outcomes.

Without structured analysis, hospital administrators and healthcare teams may find it difficult to determine how patient activity varies across departments, where longer waiting times occur, which patient groups have higher readmission rates, and how clinical outcomes differ across severity levels and diagnoses.

This project addresses the need to examine these areas using patient-level data. It investigates hospital activity, waiting times, length of stay, readmission patterns, mortality and recovery outcomes to identify measurable trends and differences across departments and patient groups.

The central analytical challenge is to transform the available patient records into meaningful information that can help stakeholders:

- Understand patient distribution and activity across hospital departments.
- Examine operational indicators such as waiting time and length of stay.
- Identify departments and patient groups with comparatively higher readmission rates.
- Explore mortality and recovery patterns across clinical categories.
- Recognise areas that may require further operational or clinical investigation.

By bringing these indicators together through SQL analysis and Power BI dashboards, the project aims to make hospital performance patterns easier to examine and interpret, supporting more informed operational and clinical discussions.

## 3. Project Objectives

The primary objective of this project is to analyse hospital operational performance and patient outcomes using structured data analysis and interactive visualisation.

The specific objectives are to:

1. **Assess hospital activity:** Examine patient distribution across the 10 hospital departments and identify differences in patient volume.
2. **Evaluate operational performance:** Analyse waiting times and length of hospital stay across departments and patient severity categories.
3. **Examine readmission patterns:** Calculate overall readmission rates and compare readmission patterns across departments, diagnoses and severity levels.
4. **Analyse mortality patterns:** Measure mortality rates and examine how they vary across hospital departments.
5. **Explore clinical outcomes:** Assess the distribution of patient outcomes, including recovery, improvement and mortality, across relevant patient categories.
6. **Investigate patient characteristics:** Examine patterns across demographic and clinical variables, including age, gender, diagnosis, severity and insurance type.
7. **Communicate findings effectively:** Use SQL queries and Power BI dashboards to present key performance indicators, highlight observed patterns and make the results easier for stakeholders to interpret.

Ultimately, the project aims to turn patient and hospital operations data into measurable insights that can inform further investigation, operational planning and evidence-based discussions about healthcare delivery.

## 4. Analytical Questions

The analysis was guided by the following questions:

### 4.1 Hospital Activity and Patient Distribution
1. How many patient records are represented in the dataset?
2. How is patient volume distributed across the 10 hospital departments?
3. What is the distribution of patients by gender, age group and severity level?
4. Which diagnoses account for the highest number of patient records?

### 4.2 Operational Performance
5. What is the average waiting time across the hospital?
6. How does average waiting time vary across departments and severity levels?
7. What is the average length of hospital stay?
8. How does length of stay differ across patient severity levels?

### 4.3 Readmission Patterns
9. What proportion of patients were readmitted?
10. How do readmission rates vary across hospital departments?
11. Which diagnoses have comparatively higher readmission rates?
12. How does readmission vary across patient severity levels?
13. Is there an observable difference in readmission patterns between male and female patients?

### 4.4 Mortality and Clinical Outcomes
14. What proportion of patient records resulted in mortality?
15. How do mortality rates vary across hospital departments?
16. What is the distribution of patient outcomes, including recovery, improvement and death?
17. How do recovery rates vary across insurance categories?

### 4.5 Provider Activity
18. Which doctors attended to the highest number of patients?

These questions provide the structure for the SQL queries and dashboard visuals. The findings are interpreted as patterns within the available dataset rather than evidence of direct causation.

## 5. Dataset Overview

The project uses a simulated hospital operations dataset containing **100,000 patient records** across **10 hospital departments**. Each record contains demographic, administrative, operational and clinical information that supports the investigation of hospital activity and patient outcomes.

### 5.1 Dataset Summary

| Attribute | Description |
|---|---|
| Dataset | Simulated hospital operations dataset |
| Total records | 100,000 |
| Total columns | 15 |
| Departments covered | 10 |

### 5.2 Hospital Departments

The dataset covers the following departments:

1. Cardiology
2. Dermatology
3. Emergency
4. General Surgery
5. Gynecology
6. ICU
7. Neurology
8. Oncology
9. Orthopedic
10. Pediatrics

### 5.3 Dataset Fields

The dataset contains 15 columns grouped by their analytical purpose.

| Category | Columns | Analytical Purpose |
|---|---|---|
| Patient Identification | `Patient_ID` | Identifies patient records. |
| Demographics | `Age`, `Gender` | Supports demographic analysis. |
| Hospital Department | `Department`, `Doctor_ID` | Enables analysis of departmental activity and doctor-level patient volume. |
| Clinical Information | `Diagnosis`, `Severity`, `Treatment` | Supports analysis of diagnoses, patient severity and treatment categories. |
| Admission and Discharge | `Admission_Date`, `Discharge_Date` | Provides admission and discharge information. |
| Operational Metrics | `Length_of_Stay`, `Wait_Time_Minutes` | Measures hospital stay duration and patient waiting time. |
| Administrative Information | `Insurance` | Supports comparisons across insurance categories. |
| Clinical Outcomes | `Readmission`, `Outcome` | Supports readmission, mortality and patient outcome analysis. |

### 5.4 Analytical Relevance

The selected fields allow the project to examine hospital performance from multiple perspectives:

- **Patient distribution:** Age, gender and department provide context about the patient population.
- **Operational efficiency:** Waiting time and length of stay help assess operational patterns.
- **Readmission risk patterns:** Severity, diagnosis and department allow readmission rates to be compared across patient groups.
- **Clinical outcomes:** Outcome and severity support the examination of recovery and mortality patterns.
- **Provider activity:** Doctor identifiers enable comparisons of patient volume across doctors.
- **Administrative patterns:** Insurance categories support comparisons of recorded patient outcomes.

The dataset provides the foundation for the subsequent data preparation, SQL analysis and Power BI visualisation stages.

## 6. Data Preparation and Quality Assessment

Before conducting the analysis, the dataset was reviewed to assess its structure, completeness and consistency. This preparation stage was important to establish whether the available records and fields were suitable for the planned operational and clinical analysis.

### 6.1 Preservation of Original Data

A duplicate copy of the original dataset was created before making changes. This provided a separate working copy for data preparation and analysis while preserving the original records.

### 6.2 Structural Assessment

Microsoft Excel was used for the initial review of the dataset's structure.

The documented checks covered:

- Total number of records and columns.
- Column names and field structure.
- Data types of the available fields.
- Missing values.
- Duplicate records.

The initial review documented 100,000 rows and 15 columns, with no missing values or duplicate records identified.

### 6.3 Data Type Review

The dataset contains numerical, categorical and date-related fields.

During MySQL table creation, the following data types were defined:

- Numerical fields such as `Age`, `Length_of_Stay` and `Wait_Time_Minutes` were assigned integer types.
- Categorical fields such as `Gender`, `Department`, `Diagnosis`, `Severity`, `Insurance`, `Treatment` and `Outcome` were assigned VARCHAR types.
- `Admission_Date` and `Discharge_Date` were assigned VARCHAR types during import to avoid date-format conflicts in the MySQL Table Data Import Wizard.

### 6.4 Categorical Consistency Review

Categorical fields were reviewed for inconsistent text casing and spacing.

The existing project documentation records that no such inconsistencies were identified in the reviewed categories.

### 6.5 MySQL Database Import and Record Validation

After the preparation stage, the dataset was imported into MySQL Workbench.

The database and table were created as:

- **Database:** `healthcare_operations`
- **Table:** `healthcare`

The successful import was checked using a record-count query:

```sql
SELECT COUNT(*)
FROM healthcare;
```

The documented result was **100,000 records**.

### 6.6 Data Quality Considerations

The preparation stage established the dataset structure and documented the initial quality checks. These checks provided a foundation for the subsequent SQL analysis.

Data types, particularly the `Readmission` field, must remain consistent with the actual imported data and the calculations performed during analysis. This is important because incorrect data types can affect aggregations, KPI calculations and dashboard results.

## 7. Tools and Technologies

Three primary tools were used throughout the project: Microsoft Excel, MySQL and Microsoft Power BI. Each tool supported a different stage of the analytical workflow.

### 7.1 Microsoft Excel — Initial Data Review and Preparation

**Purpose:** Initial dataset inspection and preparation.

Excel was used to review the dataset's structure and assess its suitability for analysis.

The documented activities included:
- Reviewing the dataset's rows, columns and field names.
- Assessing missing values and duplicate records.
- Reviewing the structure and consistency of categorical fields.
- Preparing the dataset for database import.

### 7.2 MySQL — Database Management and Data Analysis

**Purpose:** Structured data storage, exploration and analytical querying.

MySQL was used to create the project database, import the healthcare dataset and perform structured analysis using SQL.

The SQL analysis covered:
- Record counts and departmental distribution.
- Patient demographics and severity distribution.
- Average waiting time and length of stay.
- Readmission and mortality rates.
- Diagnosis-level comparisons.
- Recovery patterns across insurance categories.
- Doctor-level patient volume.

The SQL script contains 19 analytical queries designed to investigate the project's operational and clinical questions.

### 7.3 Microsoft Power BI — Data Visualisation and Reporting

**Purpose:** KPI reporting, interactive analysis and communication of findings.

Power BI was used to develop a two-page dashboard presenting hospital operational performance and clinical outcomes.

The dashboard includes:
- Key performance indicators.
- Departmental and patient-category comparisons.
- Readmission and mortality analysis.
- Patient outcome distributions.
- Interactive slicers for exploring selected categories.

### 7.4 Project Workflow

The tools were applied in the following sequence:

**Microsoft Excel → MySQL → Microsoft Power BI**

1. **Excel:** Initial review and preparation of the dataset.
2. **MySQL:** Database creation, data exploration, SQL calculations and analysis.
3. **Power BI:** Dashboard development, KPI presentation and interactive visualisation.

Together, these tools provided a workflow for examining the dataset, calculating performance indicators and communicating the resulting findings.

## 8. SQL Analysis and Methodology

MySQL was used to organise the healthcare dataset and perform structured analysis of hospital operations and patient outcomes.

The SQL analysis was organised around the project's analytical questions. Each query was designed to retrieve, summarise or compare specific indicators that could help explain patterns within the dataset.

The SQL script contains 19 queries, grouped below according to their analytical purpose.

### 8.1 Database and Table Creation

The analysis began by creating the project database and defining the structure of the healthcare table.

```sql
CREATE DATABASE healthcare_operations;

USE healthcare_operations;
```

A table named `healthcare` was created with 15 columns representing patient identification, demographics, clinical information, admission and discharge details, operational metrics, insurance and patient outcomes.

**Why this was necessary:** Establishing a database and table provided a structured environment for storing the records and running repeatable SQL queries.

### 8.2 Dataset Overview and Demographic Analysis

The first group of queries examined the size and general composition of the dataset.

The queries were used to determine:

- Total number of patient records.
- Number of unique hospital departments.
- Names of the departments represented.
- Patient distribution by gender.
- Average patient age.
- Patient distribution across departments.
- Distribution of patients by severity.

**Why this analysis was necessary:**

Before examining operational performance or clinical outcomes, it was important to understand the population represented in the dataset.

These queries established the overall dataset size and showed how patient records were distributed across demographic, departmental and severity categories.

### 8.3 Patient Readmission and Outcome Distribution

This group examined the recorded frequency of readmission and the distribution of patient outcomes.

The queries investigated:

- Total records grouped by readmission status.
- Distribution of patient outcomes.

**Why this analysis was necessary:**

Understanding the overall frequency of readmission and the distribution of outcomes provided a starting point for investigating patient outcomes.

It also established the baseline against which departmental and severity-level patterns could be compared.

### 8.4 Hospital Operational Performance

The operational analysis focused on two indicators:

- Average waiting time by department.
- Average length of hospital stay by severity level.

The queries used `AVG()` to calculate average values, `ROUND()` to present the results to one decimal place, and `GROUP BY` to organise the results into meaningful categories.

**Why this analysis was necessary:**

Average waiting time helps identify differences in recorded waiting periods across departments.

Average length of stay provides insight into how hospital stay duration varies across severity categories.

These comparisons help identify operational patterns that may require further investigation.

### 8.5 Readmission Rate Analysis

Readmission was examined across three dimensions:

1. Hospital department.
2. Patient severity level.
3. Gender.

The queries calculated the number of patient records, the number recorded as readmitted and the corresponding readmission rate for each category.

**Why this analysis was necessary:**

An overall readmission figure does not show how readmission is distributed across different patient groups.

Comparing rates across departments, severity levels and gender helps identify categories with comparatively higher recorded readmission rates.

These differences can help direct further investigation, but they do not independently establish the causes of readmission.

### 8.6 Mortality Analysis

The mortality query grouped patient records by department and counted records where the `Outcome` field was equal to `'Deceased'`.

It then calculated the mortality rate for each department.

**Why this analysis was necessary:**

This analysis provided a way to compare recorded mortality patterns across departments rather than relying only on the hospital-wide mortality figure.

The results can help identify departments that may require closer examination of their patient populations and clinical processes.

### 8.7 Diagnosis-Level Analysis

The diagnosis query grouped records by diagnosis, counted the number of patient records in each category and returned the ten most frequently recorded diagnoses.

**Why this analysis was necessary:**

Identifying frequently recorded diagnoses provides context about the conditions represented in the dataset.

It also creates a basis for comparing diagnosis frequency with other indicators, such as readmission.

### 8.8 Waiting Time by Patient Severity

An additional query calculated average waiting time across severity categories.

**Why this analysis was necessary:**

Comparing waiting times across severity levels helps examine whether recorded waiting periods differ between patient categories.

This is relevant when investigating how hospital operations serve patients with different levels of clinical severity.

### 8.9 Recovery Rate by Insurance Category

The insurance analysis calculated:

- Total patient records per insurance category.
- Number of records with an outcome of `Recovered`.
- Recovery rate for each insurance category.

**Why this analysis was necessary:**

This comparison examined whether recorded recovery rates differed across insurance categories.

It provided an additional perspective on patient outcomes and helped determine whether noticeable differences appeared in the available records.

### 8.10 Doctor-Level Patient Volume

The final query ranked doctors by patient volume and returned the top five.

It also calculated the average length of stay and average waiting time associated with each doctor's patient records.

**Why this analysis was necessary:**

This query extended the analysis beyond department-level reporting by examining patient volume and associated operational indicators at doctor level.

It provides a starting point for further investigation of workload distribution and differences in the records associated with individual doctors.

### 8.11 SQL Functions and Techniques Used

The SQL script used the following functions and techniques:

| SQL Function or Technique | Application |
|---|---|
| `COUNT(*)` | Counted patient records. |
| `COUNT(DISTINCT)` | Counted unique departments. |
| `SELECT DISTINCT` | Retrieved unique department names. |
| `GROUP BY` | Summarised records by categories. |
| `ORDER BY` | Ranked or sorted query results. |
| `AVG()` | Calculated average age, waiting time and length of stay. |
| `SUM()` | Aggregated readmission values. |
| `CASE WHEN` | Counted records meeting specified outcome conditions. |
| `ROUND()` | Rounded calculated values to one decimal place. |
| `LIMIT` | Restricted results to the top 10 diagnoses or top 5 doctors. |

### 8.12 Analytical Output

The SQL queries produced summary results that supported the project's investigation of:

- Patient demographics and departmental distribution.
- Hospital waiting times and length of stay.
- Readmission patterns across patient categories.
- Departmental mortality rates.
- Diagnosis frequency.
- Recovery rates across insurance categories.
- Doctor-level patient volume.

These results provided the analytical foundation for presenting hospital operational and clinical performance indicators in Power BI.

## 9. Power BI Dashboard

Microsoft Power BI was used to transform the analytical results into an interactive dashboard for examining hospital operations and clinical outcomes.

The dashboard is organised into two pages, each focusing on a different aspect of hospital performance.

### 9.1 Page One: Hospital Operations Dashboard

**Purpose:** To provide an overview of hospital activity and operational performance.

This page presents key indicators relating to patient volume, waiting time, length of stay and readmission.

#### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Patients | 100,000 |
| Average Waiting Time | 152 minutes |
| Average Length of Stay | 5.4 days |
| Readmission Rate | 7.5% |
| Mortality Rate | 2.4% |

#### Dashboard Visuals

The page includes:

- **Patient Count by Department:** Compares patient volume across the 10 hospital departments.
- **Patient Distribution by Gender:** Shows the proportion of male and female patient records.
- **Patient Distribution by Severity:** Presents the distribution of patients across severity categories.
- **Top Diagnoses:** Highlights the most frequently recorded diagnoses.

#### Interactive Features

Slicers for department and severity allow users to filter the dashboard and examine selected patient groups.

### 9.2 Page Two: Clinical Performance and Patient Outcomes

**Purpose:** To examine readmission patterns, mortality and recorded patient outcomes.

This page focuses on how clinical indicators vary across departments, diagnoses and severity categories.

#### Key Performance Indicators

| KPI | Result |
|---|---:|
| Readmitted Patients | 7,000 |
| Deceased Patients | 2,000 |
| Recovered Patients | 69,000 |
| Critical Patients | 5,000 |
| High-Severity Readmission Rate | 30.2% |

#### Dashboard Visuals

The page includes:

- **Readmission by Department:** Compares readmission rates across hospital departments.
- **Readmission by Severity:** Examines differences in readmission rates across severity categories.
- **Readmission by Diagnosis:** Identifies diagnoses with comparatively higher readmission rates.
- **Mortality by Department:** Compares recorded mortality rates across departments.
- **Patient Outcome Distribution:** Presents the distribution of recorded patient outcomes.
- **Length of Stay by Severity:** Examines how average hospital stay duration varies across severity categories.

#### Interactive Features

Slicers for insurance and severity allow users to explore patient outcomes and readmission patterns across selected categories.

### 9.3 Dashboard Design and Analytical Purpose

The two-page structure separates operational performance from clinical outcomes while keeping both perspectives within one reporting experience.

The first page provides an overview of hospital activity and operational indicators. The second page allows closer examination of readmission, mortality and patient outcomes.

Together, the dashboard helps users move from high-level performance indicators to more detailed comparisons across departments and patient categories.

### 9.4 Dashboard Screenshots

**Hospital Operations Dashboard**

![Hospital Operations Dashboard](hospital_operation_dashboard.png)

**Clinical Performance and Patient Outcomes**

![Clinical Performance and Patient Outcomes](clinical_performance_outcomes.PNG)

### 9.5 Dashboard Deliverable

The completed Power BI dashboard is also available as a PDF report in the project repository:

`Hospital Operations Dashboard.pdf`

## 10. Key Findings

The analysis of 100,000 patient records revealed several patterns relating to hospital activity, operational performance, readmission, mortality and clinical outcomes.

The findings are presented below according to the major areas investigated.

### 10.1 Patient Distribution Across Departments

The dataset contained 100,000 patient records across 10 hospital departments.

Patient volume was relatively balanced across departments, ranging from approximately 9,840 records in Pediatrics to 10,218 in Dermatology.

**Insights:**

The distribution indicates that no single department accounts for a disproportionately large share of the records in this dataset. This provides a useful baseline for comparing departmental performance indicators.

### 10.2 Patient Demographics and Severity

The demographic analysis showed:

- Male patients: 50.41%.
- Female patients: 49.59%.
- Average patient age: 47.4 years.

The severity distribution was:

| Severity | Percentage |
|---|---:|
| Low | 40.09% |
| Medium | 34.90% |
| High | 20.04% |
| Critical | 4.96% |

**Insights:**

The recorded patient population was almost evenly distributed by gender. Low and medium severity categories accounted for most patient records, while critical cases represented a smaller proportion.

This provides context for interpreting readmission, mortality and length-of-stay patterns across severity categories.

### 10.3 Frequently Recorded Diagnoses

The three most frequently recorded diagnoses were:

| Diagnosis | Patient Records |
|---|---:|
| Heart Disease | 10,218 |
| Stroke | 10,147 |
| Cancer | 10,067 |

**Insights:**

These diagnoses accounted for some of the largest patient groups in the dataset. Their frequency makes them relevant categories for further examination of patient outcomes and readmission patterns.

### 10.4 Hospital Waiting Time

The overall average waiting time was **152 minutes**.

Departmental averages ranged approximately from 150 to 153 minutes.

**Insights:**

The relatively narrow range suggests that average waiting times were similar across the departments examined.

This may indicate that waiting-time challenges are not confined to one department. Further investigation using process-level information, such as registration, triage and consultation timestamps, would be needed to identify the underlying factors.

### 10.5 Length of Hospital Stay

Average length of stay increased across patient severity categories.

The recorded comparison included:

| Severity | Average Length of Stay |
|---|---:|
| Low | 2 days |
| Critical | 19.9 days |

**Insights:**

Critical cases had substantially longer average hospital stays than low-severity cases.

This highlights the importance of considering patient severity when examining hospital bed utilisation and length-of-stay patterns.

### 10.6 Patient Readmission Patterns

The overall readmission rate was **7.5%**, representing 7,477 recorded readmissions out of 100,000 patient records.

Departmental comparisons included:

| Department | Readmission Rate |
|---|---:|
| Cardiology | 8.09% |
| Pediatrics | 7.63% |
| Gynecology | 7.59% |

**Insights:**

Cardiology recorded the highest readmission rate among the departments highlighted in the analysis.

This makes it a relevant department for further investigation into patient follow-up, discharge processes and the characteristics of patients represented in its records.

### 10.7 Readmission by Severity

The severity-level analysis showed:

| Severity | Readmission Rate |
|---|---:|
| High | 30.21% |
| Critical | 28.67% |
| Low | 0% |
| Medium | 0% |

**Insights:**

High and critical severity categories had considerably higher recorded readmission rates than low and medium severity categories.

This suggests an association between recorded severity and readmission within the dataset. It does not establish that severity alone caused readmission.

### 10.8 Readmission by Diagnosis

The diagnosis-level analysis highlighted the following readmission rates:

| Diagnosis | Readmission Rate |
|---|---:|
| Diabetes | 7.78% |
| Cancer | 7.73% |
| Heart Disease | 7.70% |

**Insights:**

The highlighted diagnoses had comparatively similar readmission rates.

These results provide a starting point for examining diagnosis-related readmission patterns and identifying areas for more detailed clinical investigation.

### 10.9 Mortality Patterns

The overall mortality rate was **2.4%**, representing 2,433 records classified as deceased.

Departmental comparisons included:

| Department | Mortality Rate |
|---|---:|
| Cardiology | 2.66% |
| Emergency | 2.52% |
| Dermatology | 2.52% |
| General Surgery | 2.52% |

**Insights:**

Cardiology recorded the highest mortality rate among the departments highlighted.

These differences should be interpreted alongside patient severity, diagnosis and department-level case mix. The rates alone do not establish differences in quality of care.

### 10.10 Patient Outcomes

The outcome analysis showed that:

- Recovered patients accounted for 68.57% of records.
- Improved patients accounted for 20.6% of records.

**Insights:**

Recovery represented the largest reported outcome category, followed by improvement.

This provides an overview of the recorded patient outcomes.

### 10.11 Recovery by Insurance Category

Recovery rates across insurance categories ranged approximately from 68.3% to 68.8%.

**Insights:**

The observed recovery rates were closely grouped across the insurance categories examined. No substantial difference was apparent from the reported percentages.

Further analysis would be needed before drawing conclusions about the relationship between insurance category and patient outcomes.

### 10.12 Summary of Key Observations

The analysis highlighted five important observations:

1. Patient volume was relatively balanced across the 10 departments.
2. Average waiting times were similar across departments.
3. Critical cases had substantially longer average hospital stays than low-severity cases.
4. High and critical severity categories recorded higher readmission rates than the other severity categories.
5. Cardiology recorded the highest readmission and mortality rates among the departmental comparisons highlighted.

Together, these findings identify operational and clinical patterns that may warrant further investigation. 

## 11. Recommendations

Based on the findings from the hospital operations and clinical outcomes analysis, the following recommendations are proposed for further investigation and operational consideration.

### 11.1 Review Readmission Patterns in Cardiology

Cardiology recorded the highest departmental readmission rate among the departments highlighted, at 8.09%.

**Recommendation:**

Hospital administrators and clinical teams could review readmission records within Cardiology to identify recurring patterns.

Areas for investigation may include:
- Common diagnoses among readmitted patients.
- Patient severity at the time of admission.
- Discharge and follow-up arrangements.
- Time between discharge and subsequent readmission.

This investigation could help determine whether specific patient groups or processes require additional attention.

### 11.2 Strengthen Monitoring of High- and Critical-Severity Patients

High-severity and critical patients recorded readmission rates of 30.21% and 28.67%, respectively.

**Recommendation:**

Clinical teams could examine the care pathways and follow-up arrangements associated with these patient groups.

Possible areas of attention include discharge planning, post-discharge monitoring, continuity of care and follow-up appointments.

The objective would be to understand the factors associated with the higher recorded readmission rates.

### 11.3 Investigate Hospital-Wide Waiting-Time Patterns

Average waiting time was approximately 152 minutes, with relatively small differences across departments.

**Recommendation:**

Rather than focusing exclusively on individual departments, hospital administrators could investigate the wider patient-flow process.

This may include reviewing:
- Patient registration procedures.
- Triage and prioritisation processes.
- Consultation scheduling.
- Staff availability.
- Patient movement between service points.

Additional timestamp data would be useful for identifying where delays occur.

### 11.4 Consider Severity When Planning Bed Utilisation

Critical patients recorded an average length of stay of 19.9 days, compared with 2 days for low-severity patients.

**Recommendation:**

Hospital planners could consider patient severity when reviewing bed occupancy, staffing requirements and resource allocation.

The difference in average stay duration highlights the importance of accounting for the varying resource needs of different patient categories.

### 11.5 Investigate Departmental Mortality Patterns

Cardiology recorded a mortality rate of 2.66%, while Emergency, Dermatology and General Surgery each recorded 2.52% among the departmental results highlighted.

**Recommendation:**

Clinical management teams could conduct further reviews of mortality records across these departments.

Such reviews should consider patient severity, diagnosis, age and other relevant clinical characteristics before drawing conclusions about departmental performance.

### 11.6 Maintain Monitoring of Diagnosis-Related Readmission

Diabetes, Cancer and Heart Disease recorded readmission rates of 7.78%, 7.73% and 7.70%, respectively.

**Recommendation:**

Healthcare teams could monitor readmission patterns across these diagnoses and examine whether particular patient characteristics or care pathways are associated with repeat hospital visits.

This may support more focused investigation of follow-up arrangements and continuity of care.

### 11.7 Continue Monitoring Outcomes Across Insurance Categories

Recovery rates across the insurance categories examined ranged from approximately 68.3% to 68.8%.

**Recommendation:**

Hospitals could continue monitoring patient outcomes across insurance categories to identify whether differences emerge over time or within specific patient groups.

The current findings do not indicate a substantial difference in the reported recovery rates.

### 11.8 Summary of Recommendations

| Observed Finding | Recommended Area of Action |
|---|---|
| Cardiology recorded the highest highlighted readmission rate. | Review Cardiology readmission records and follow-up processes. |
| High and critical severity groups recorded higher readmission rates. | Examine care pathways and post-discharge monitoring for these groups. |
| Waiting-time averages were similar across departments. | Investigate hospital-wide patient-flow processes. |
| Critical patients had longer average hospital stays. | Consider severity in bed and resource planning. |
| Cardiology recorded the highest highlighted mortality rate. | Conduct further clinical review of departmental mortality patterns. |
| Selected diagnoses recorded comparatively higher readmission rates. | Monitor diagnosis-related readmission patterns. |
| Recovery rates were similar across insurance categories. | Continue monitoring outcomes across insurance groups. |

These recommendations provide potential areas for further investigation. Any operational or clinical changes should be informed by additional evidence, appropriate clinical review and the hospital's own operational context.

## 12. Project Limitations

Although this project provides insights into hospital operations and patient outcomes, certain limitations should be considered when interpreting the findings.

### 12.1 Simulated Dataset

The analysis uses a simulated hospital operations dataset rather than verified patient records from a functioning healthcare facility.

Consequently, the findings demonstrate analytical patterns within the dataset and should not be interpreted as evidence of actual hospital performance or real-world clinical outcomes.

### 12.2 Limited Clinical Context

The available dataset contains demographic, operational and clinical categories, but it does not provide detailed clinical information about individual patient conditions, treatment decisions or medical histories.

This limits the ability to explain why particular patients were readmitted, experienced longer hospital stays or had specific outcomes.

### 12.3 Association Does Not Establish Causation

The analysis identifies differences and associations across departments, diagnoses and patient severity categories.

However, these comparisons do not establish that a particular characteristic directly caused readmission, mortality or longer hospital stays.

Additional clinical information and more detailed statistical investigation would be required to examine possible contributing factors.

### 12.4 Limited Operational Process Information

The dataset contains waiting-time and length-of-stay measurements but does not provide detailed timestamps for individual stages of the hospital process.

As a result, the analysis can compare recorded waiting times but cannot independently identify the exact stages responsible for delays.

### 12.5 Scope of the Analysis

The project focuses on descriptive analysis using SQL and Power BI.

The findings summarise patterns and differences in the available records. They do not constitute a predictive model, clinical risk assessment or evaluation of treatment effectiveness.

### 12.6 Interpretation of Findings

The results depend on the accuracy, definitions and structure of the supplied dataset.

The meaning of indicators such as readmission, recovery and mortality is therefore limited to how these outcomes are represented in the dataset.

## 13. Conclusion

The Healthcare Operations and Clinical Outcomes project examined 100,000 patient records across 10 hospital departments to investigate patterns in hospital activity, operational performance, readmission, mortality and patient outcomes.

Using Microsoft Excel, MySQL and Power BI, the project followed a structured analytical workflow, from initial data review and database preparation to SQL-based analysis and interactive dashboard development.

The analysis identified several notable patterns, including differences in readmission rates across severity categories and departments, longer average hospital stays among critical patients, and relatively similar waiting-time averages across departments.

The findings demonstrate how structured data analysis can help transform patient records into meaningful performance indicators and make operational and clinical patterns easier to examine.

Beyond presenting numerical results, the project highlights the importance of interpreting healthcare data within its context. Observed differences can guide further investigation, but they should not be treated as proof of causation or direct measures of clinical quality.

Overall, this project demonstrates the application of data analytics to healthcare operations, showing how SQL and Power BI can support the exploration, interpretation and communication of hospital performance and patient outcome information.
## 14. Project Structure and Repository Navigation

The repository contains the SQL analysis, Power BI dashboard report, dashboard screenshots and project documentation.

### 14.1 Repository Structure

```text
healthcare_operations_clinical_outcomes/
│
├── Healthcare_Operations.sql
│
├── Hospital Operations Dashboard.pdf
│
├── clinical_performance_outcomes.PNG
│
├── hospital_operation_dashboard.png
│
└── README.md
```

### 14.2 File Descriptions

| File | Description |
|---|---|
| `Healthcare_Operations.sql` | Contains the SQL database setup, table creation and 19 analytical queries used in the project. |
| `Hospital Operations Dashboard.pdf` | Provides the exported Power BI dashboard report. |
| `clinical_performance_outcomes.PNG` | Contains the screenshot of the Clinical Performance and Patient Outcomes dashboard page. |
| `hospital_operation_dashboard.png` | Contains the screenshot of the Hospital Operations dashboard page. |
| `README.md` | Documents the project background, objectives, dataset, methodology, findings, recommendations and limitations. |

### 14.3 Accessing the Project Files

The files are available directly from the repository:

- [SQL Analysis](Healthcare_Operations.sql)
- [Power BI Dashboard Report](Hospital%20Operations%20Dashboard.pdf)
- [Clinical Performance Dashboard](clinical_performance_outcomes.PNG)
- [Hospital Operations Dashboard](hospital_operation_dashboard.png)

The README serves as the main documentation entry point, while the SQL script and dashboard report provide access to the analytical work and visual outputs.
 

