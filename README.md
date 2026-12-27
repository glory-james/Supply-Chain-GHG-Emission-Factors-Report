# Supply-Chain-GHG-Emission-Factors-Report

### **Project Overview**

This project explores greenhouse gas (GHG) emission factors associated with economic activities across different industries and economic sectors. The analysis focuses on understanding the relationship between industry-level emission factors, supply chain margins, and the distribution of emission intensity across economic sectors.
Using Microsoft Excel, I cleaned, transformed, analysed and visualised the dataset to identify industries with relatively high and low emission factors, examine the composition of emission factors with and without margins, and classify industry records based on their emission factors relative to the overall dataset average.
The outcome is an interactive Excel dashboard designed to make industry-level emission factor analysis easier to explore and interpret.

<img width="944" height="464" alt="image" src="https://github.com/user-attachments/assets/5b8d65a4-5b81-430c-955e-4c31737cdd8c" />

### Table of Content

[Project Objectives](#project-objectives)

[Dataset Description](#dataset-description)

[Tools and Technologies](#tools-and-technologies)

[Data Preparation and Transformation](#data-preparation-and-transformation)

[Exploratory Data Analysis](#exploratory-data-analysis)

[Key Findings](#key-findings)

[Interactive Dashboard](#interactive-dashboard)

[Interactive slicers for filtering by](#interactive-slicers-for-filtering-by)

[Limitations](#limitations)

[Conclusion](#conclusion)

### **Project Objectives**

The primary objectives of this analysis were to:

1) Identify the economic sectors and industries with the highest and lowest supply chain emission factors.
2) Examine the contribution of supply chain margins to aggregated emission factor values.
3) Compare emission factor intensity across different economic sectors.
4) Classify industry records into above-average and below-average emission factor categories.
5) Develop an interactive dashboard to communicate analytical findings effectively.

 ### **Dataset Description**

The dataset provides information on greenhouse gas emission factors associated with different sectors of the economy. Emission factors are expressed in CO₂-equivalent per monetary unit spent, using 2021 USD as the monetary basis.
It includes information on:
1) 2017 NAICS Codes
2) Specific Sector Identification
3) 2017 NAICS Titles
4) Economic Sector Classification
5) Greenhouse Gas (GHG) Categories
6) Units of Measurement
7) Supply Chain Emission Factors Without Margins
8) Margins of Supply Chain Emission Factors
9) Supply Chain Emission Factors With Margins
10) Emission Classification

### **Tools and Technologies**

The project was completed using Microsoft Excel. Key Excel features and techniques included:

1) Excel Tables: Structured data management
2) Excel Formulas: Data transformation and classification
3) IF and nested IF: Industry classification and conditional logic
4) LEFT: Extracting NAICS classification codes
5) UNIQUE: Identifying distinct values
6) AVERAGE: Calculating average emission factors
7) COUNTIF / COUNTA: Counting and summarizing records
8) PivotTables: Aggregating and summarizing data
9) Excel Data Model: Enabling distinct count calculations
10) GETPIVOTDATA: Retrieving values from PivotTables
11) PivotCharts: Building analytical visualisations
12) Slicers: Interactive dashboard filtering

### **Data Preparation and Transformation**

The dataset underwent preparation and transformation before analysis.

Key activities included:

1) Reviewing the dataset structure and identifying relevant analytical fields.
2) Extracting economic sector codes from NAICS classification codes.
3) Grouping industries into broader economic sector classifications.
4) Creating a conditional classification to identify records with above-average and below-average emission factors.
5) Preparing aggregated summaries using PivotTables.
6) Using Excel's Data Model to support distinct count calculations.
7) An additional calculated field, Emission Classification, was created to categorise records based on whether their supply chain emission factors with margins were above or below the overall dataset average.

### **Exploratory Data Analysis**

The analysis focused on four major areas:

A. Industry Emission Factor Comparison: Identified the top 10 industries with the highest and bottom 10 industries with the lowest supply chain emission factors, including their associated margins.

B. Emission Factor Composition: Compared the aggregated emission factor values with and without supply chain margins to understand their relative proportions.

C. Economic Sector Analysis: Examined differences in emission factor intensity across economic sectors to identify sectors with relatively high and low values.

D. Emission Classification: Classified industry records according to whether their emission factors were above or below the overall dataset average.

### **Key Findings**

The analysis produced the following observations:

1) Manufacturing recorded the highest emission factor: Among the economic sectors displayed in the Top 10 analysis, Manufacturing recorded an emission factor without margins of 142.76, with an associated margin component of 19.30.
2) Margins represented a relatively small proportion of aggregated values: Supply chain margins accounted for approximately 7.3% of the combined aggregated emission factor values, while emission factors without margins represented approximately 92.7%.
3) Most records fell below the overall average: Out of 1,016 records, 733 were classified as below average, compared with 283 above average.
4) Emission factors varied considerably across economic sectors: Manufacturing and Agriculture recorded substantially higher emission factor values than several other sectors in the Top 10 comparison.

**Note:** These findings describe the aggregated emission factor values and records in the dataset. They should not be interpreted as direct measurements of total industry greenhouse gas emissions.

### **Interactive Dashboard**

The Excel dashboard provides an interactive view of the analysis through:

1) KPI cards summarising key metrics.
2) Top 10 and Bottom 10 industry comparisons.
3) Emission factor composition visualisation.
4) Distribution of records by emission classification.

### **Interactive slicers for filtering by:**

1) Sector Identification
2) 2017 NAICS Title
3) Economic Sector Classification
4) Emission Classification

The slicers allow users to explore different industry and economic sector groupings.

### **Limitations**

Some limitations should be considered when interpreting the results:

1) The analysis focuses on emission factors rather than actual total greenhouse gas emissions.
2) Aggregated emission factor values should not be interpreted as the total carbon footprint of an industry.
3) The dataset uses 2021 USD as its monetary basis.
4) The analysis is based on the available dataset and does not independently establish causal relationships between economic activities and emissions.
5) Above-average and below-average classifications are relative to the overall dataset average.

### **Conclusion**

This project demonstrates how Microsoft Excel can be used to transform a structured dataset into an interactive analytical dashboard.
Through data preparation, formula-based classification, PivotTables, the Excel Data Model and data visualisation, the analysis provides insights into supply chain emission factor differences across industries and economic sectors.
Beyond presenting numerical summaries, the project highlights the importance of analytical thinking and effective data communication in understanding environmental and economic datasets.

Tools: Microsoft Excel | Data Cleaning | Data Analysis | PivotTables | Data Visualisation | Interactive Dashboards

Project Category: Data Analytics | Environmental Data Analysis | Supply Chain Analysis

