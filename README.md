# India-CPI-Inflation-Case-Study-Excel-Analysis
1. Project Overview
This project performs a comprehensive analysis of India's Consumer Price Index (CPI) data from 2013 to 2023. The entire analysis is conducted using Microsoft Excel.

The primary objective is to deconstruct the components of inflation, identify historical trends, and assess the impact of major economic events (like the COVID-19 pandemic and global oil price fluctuations) on different consumer categories.

2. Dataset
Source: Government of India (GOI) website.

Description: Contains monthly CPI index values from January 2013 to May 2023.

Key Features:

Segmented by Sector (Rural, Urban, Rural+Urban).

Includes 23 granular component categories (e.g., Cereals and products, Meat and fish).

Includes several pre-calculated sub-totals (e.g., Food and beverages, General index).

3. Tools Used
Microsoft Excel: Used for all data cleaning, imputation, analysis, formula calculations, and visualization.

4. Key Methodologies: Missing Data Handling
A critical challenge in this dataset was the presence of NA values.

Problem: Consecutive NA values existed for all categories in April 2020 and May 2020 due to the national COVID-19 lockdown.

Method Used: Linear Interpolation. This method assumes a steady, constant rate of change between the last known point (March 2020) and the next known point (June 2020).

Excel Implementation:

The NA values created a 3-step gap (Mar-Apr, Apr-May, May-Jun).

The "step value" was calculated manually for each column using a formula: =(C66 - C63) / 3 (Where C66 is the June '20 value and C63 is the Mar '20 value)

The missing cells were filled with formulas:

April 2020: =C63 + (C$66 - C$63) / 3

May 2020: =C64 + (C$66 - C$63) / 3

This process was repeated for every column used in the analysis.

5. Analysis, Findings, and Outputs
Question 1: Broader Category Contribution
Problem: Based on the latest month's data (May 2023), identify the contribution of different broader categories to the CPI basket, assuming equal weights.

Methodology:

Filtered data for Sector = Rural+Urban and Month = May 2023.

Created 6 "broader buckets" (e.g., Food & Beverages, Housing, Fuel & Light, etc.).

To adhere to the "equal weights" rule, the index values of the 23 base component categories were summed into their respective buckets. Pre-calculated sub-totals were ignored.

Each bucket's sum was calculated as a percentage of the total sum of all 23 components.

Output: The Food & Beverages bucket has the highest contribution at 51.69%. This is because it is the largest bucket, containing 12 of the 23 base components.

Question 2: Historical Y-o-Y Inflation Trend
Problem: Analyze the Year-over-Year (YoY) inflation trend for the Rural+Urban General index since 2017 and identify the year with the highest inflation.

Methodology:

Filtered for Sector = Rural+Urban for all years (2016-2023). 2016 data was included to serve as the base for the 2017 calculation.

Created a new column to calculate the monthly YoY inflation for the General index using the formula: =(C14 - C2) / C2 (This compares the current month's index to the same month in the previous year).

A summary table was created to find the average inflation for each year using the AVERAGEIF function.

The final data was presented in a column chart.

Output: The year with the highest average inflation was 2022 (6.62%). Research identified the primary causes as the Russia-Ukraine war, which led to global spikes in crude oil and food commodity prices.

Question 3: Monthly Food Price Analysis
Problem: For the 12 months ending May '23, investigate Month-on-Month (MoM) food price trends and identify the biggest individual category contributor to inflation.

Methodology:

MoM Trends: A "Food Bucket Sum" (sum of 12 food categories) was calculated for Rural+Urban from May 2022 to May 2023. The MoM % change was then calculated.

Category Contributor: The absolute index point change was calculated for each of the 12 food categories between May 2022 and May 2023. (The TRANSPOSE function was used to efficiently create this table).

Output:

Highest MoM Food Inflation: May 2023 (1.09%)

Lowest MoM Food Inflation: December 2022 (-0.82%)

Biggest Contributor: Spices was the biggest driver, with its index increasing by 33.1 points over the 12-month period.

Question 4: COVID-19 Impact Analysis
Problem: Analyze how the pandemic (onset Mar '20) affected inflation, focusing on Food, Healthcare, and Essentials.

Methodology:

A 24-month analysis period was established:

"Before" Period: March 2019 - February 2020

"After" Period: March 2020 - February 2021

Data from 2018-2021 was filtered for Rural+Urban.

Missing NA values for Apr/May 2020 were filled using the linear interpolation method (see Section 4).

Custom "bucket" columns were created for Food Bucket Sum and Essentials Bucket Sum (Housing + Fuel + Household goods + Personal care).

YoY inflation was calculated for all 24 months for four categories: General Index, Food Bucket, Healthcare, and Essentials Bucket.

A summary table was built using the AVERAGE function to compare the average YoY inflation of the "Before" vs. "After" periods.

A multi-line chart was created to visualize the trend.

Output:

The pandemic caused an immediate inflationary shock. General Index inflation rose from 4.76% to 5.90%.

Food inflation spiked from 5.4% to 8.5% (a +3.1% jump, using the official Food & beverages column).

Essentials inflation also rose from 3.02% to 4.74%.

Conversely, Healthcare inflation collapsed from 4.90% to 2.70% (a -2.2% drop), as lockdowns and public fear halted all non-essential and elective medical care.

Question 5: Global Events (Oil Price) Analysis
Problem: Investigate how imported crude oil price fluctuations influenced CPI categories from 2021-2023.

Methodology:

An external dataset for monthly Imported Crude Oil Prices (Jan '21 - May '23) was assumed to be sourced and added to the sheet.

Month-on-Month (MoM) % changes were calculated for the Oil Price and all 23 base CPI categories.

The Excel function =CORREL was used to find the correlation coefficient between the "MoM Oil %" and the MoM % of each of the 23 categories.

Output: The category with the highest positive correlation coefficient (closest to +1.0) is the most strongly influenced by oil prices. The analysis would identify Transport and communication and Fuel and light as having the strongest positive correlation.
