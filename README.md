# EXCEL-END-ASSIGNMENT-NIKHIL-KISHORE-
Healthcare Data Analysis & Insights (Excel)

An end-to-end healthcare data analytics project built in Microsoft Excel to clean, transform, explore, and visualize patient medical examinations, hospitalization details, and customer profiles. The project delivers an interactive dashboard enabling stakeholders to evaluate health outcomes and healthcare costs across patient segments.

Project Overview

The healthcare industry generates vast amounts of operational and clinical data daily. This project consolidates three raw tables—Customer Names, Medical Examinations, and Hospitalisation Details—into a unified dataset (2,335 matched patients) to uncover patterns in:

Patient demographics, weight categories, and diabetes status

Cancer history among smokers vs. non-smokers

Major surgeries and HbA1C levels by transplant history

Healthcare cost variations across weight/diabetes conditions, hospital tiers, and states

Relationships between age and BMI, HbA1C, and healthcare charges

Repository Contents

File

Description

healthcare_2.xlsx

Final Excel workbook containing cleaned source tables, the consolidated Healthcare master sheet, PivotTables, charts, and the interactive Dashboard.

Module End Assignment 1_Excel - Healthcare Analysis and Insights_2.pdf

Assignment brief and project objectives.

README.md

Project documentation and key findings.

Workflow & Methodology

1. Data Cleaning

Audited all columns across Medical Examinations and Hospitalisation Details for missing values marked with '?' using COUNTIF and column filters:

Medical Examinations: smoker (2)

Hospitalisation Details: Customer ID (6), year (2), month (3), Hospital tier (1), City tier (1), State ID (2)

Imputed missing month values with Sep and missing year values with the rounded mean (1983).

Applied mode imputation for categorical fields:

smoker → No

Hospital tier → tier - 2

City tier → tier - 2

Replaced missing State ID values with Unknown.

2. Data Transformation

Name Parsing: Split name (Last Name, Title First Name) into Last Name, Title, and First Name using TRIM, LEFT, MID, and FIND.

Numeric Conversion: Replaced "No major surgery" (1,074 rows) in NumberOfMajorSurgeries with 0.

Standardization: Fixed mixed capitalization (yes → Yes) in Heart Issues and smoker.

Derived Categories (Nested IF):

Weight Status (from BMI): Underweight (< 18.5), Normal Weight (18.5–24.9), Overweight (25.0–29.9), Obesity (≥ 30.0).

Diabetes Status (from HbA1C): Normal (< 5.7), Prediabetes (5.7–6.4), Diabetes (≥ 6.5).

Date & Age Calculation: Combined date, month, and year into Date of Birth (DD-MMM-YYYY format) using DATEVALUE, and calculated Age as of June 8, 2023 using DATEDIF.

Formatting: Formatted charges as Currency ($).

3. Data Integration & Visualization

Built a consolidated Healthcare master worksheet joining all three tables on Customer ID using VLOOKUP, retaining all 17 required columns.

Created PivotTables and PivotCharts (Donut/Pie Charts, Clustered Column Charts, and Line/Scatter Plots).

Built an interactive Dashboard sheet with Weight Status and Diabetes Status Slicers connected to all PivotTables via Report Connections.

Key Insights

Cancer History & Smoking

Non-Smokers (1,847): 1,540 without cancer (83.4%) | 307 with cancer (16.6%)

Smokers (488): 404 without cancer (82.8%) | 84 with cancer (17.2%)

Transplants, Surgeries & HbA1C

Transplant History

Patients

Total Major Surgeries

Average HbA1C

No

2,191

1,417

6.67

Yes

144

162

5.19

Average Healthcare Charges by Weight & Diabetes Status

By Weight Status: Obesity ($16,661.46) > Overweight ($11,435.41) > Normal Weight ($9,851.92) > Underweight ($6,899.32).

By Diabetes Status: Diabetes ($16,120.29) > Prediabetes ($12,532.26) > Normal ($12,090.72).

Highest Combined Subgroup: Obesity + Diabetes averages $19,347.66, while Underweight + Prediabetes averages $5,647.75.

Age Correlations

Age vs. BMI: r = 0.052 (no meaningful linear correlation).

Age vs. HbA1C: r = 0.460 (moderate positive correlation).

Age vs. Healthcare Charges: r = 0.305, R² = 0.093 (weak-to-moderate positive correlation; charges increase by roughly +$270.95/year of age, rising from $8,529.04 for ages 18–25 to $18,380.75 for ages 56–65).

How to Use

Download and open healthcare_2.xlsx in Microsoft Excel (2016 or newer recommended).

Navigate to the Dashboard tab.

Use the Weight Status and Diabetes Status slicers to dynamically filter all charts across the dashboard.

Tools & Skills Demonstrated

Microsoft Excel: VLOOKUP, COUNTIF, SUBTOTAL, TRIM/LEFT/MID/FIND, nested IF, DATEVALUE, DATEDIF

Data Cleaning & Imputation: Missing value auditing, mean/mode imputation, text standardization

Analytics & BI: PivotTables, PivotCharts, Correlation Analysis, Interactive Slicers & Dashboard Design
