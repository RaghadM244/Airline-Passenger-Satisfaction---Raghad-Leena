# Airline-Passenger-Satisfaction---Raghad\&Leena


## Project Description

This project explores airline passenger satisfaction using a dataset of 103,904 passenger survey responses. The dataset includes passenger demographics, travel characteristics, flight delays and ratings of various airline service features.

The aim of the analysis is to better understand the factors associated with passenger satisfaction and identify patterns that can inform recommendations for improving the passenger experience.

The original dataset classifies 56.67% of passengers as neutral or dissatisfied, highlighting the need to investigate the factors associated with these responses.

## Methodology

The project uses Python for data cleaning, exploratory data analysis and further investigation of relationships between passenger satisfaction and selected variables.

The analysis involved the following steps:

- **Data Cleaning:** Inspected the dataset for missing values, duplicates, inconsistent categorical values and data quality issues. Removed 310 records with missing Arrival Delay values, leaving 103,594 records for analysis.
- **Feature Engineering:** Created a binary dissatisfaction indicator and grouped departure and arrival delays into four categories: No Delay, Minor Delay, Moderate Delay and Severe Delay.
- **Exploratory Data Analysis:** Examined service ratings, flight delays, passenger characteristics and journey characteristics to identify patterns associated with dissatisfaction.
- **Further Investigations:** Explored Time Convenience ratings alongside departure and arrival delays, and examined the combined relationships between Type of Travel, Class and flight delay categories.

## Key Findings

- **Service Quality:** Online Boarding showed the largest mean rating difference between satisfied and dissatisfied passengers. Departure/Arrival Time Convenience was the only service feature with a negative mean rating difference.
- **Flight Delays:** Dissatisfaction generally increased across higher delay categories. However, dissatisfaction remained high even among passengers with no recorded departure delay (54.24%) or arrival delay (52.72%).
- **Passenger Characteristics:** Personal Travel passengers recorded a higher dissatisfaction rate (89.84%) than Business Travel passengers (41.74%).
- **Travel Class:** Economy and Economy Plus recorded higher dissatisfaction rates (81.39% and 75.42%, respectively) compared with Business Class (30.57%).
- **Time Convenience and Delays:** Rating 4 consistently recorded the highest dissatisfaction rate within every departure and arrival delay category.
- **Type of Travel and Class:** Differences in dissatisfaction across classes were more pronounced among Business Travel passengers, while dissatisfaction remained consistently high across all classes for Personal Travel passengers.

## Recommendations

Based on the findings, three recommendations were developed:

- **Prioritise Economy and Economy Plus:** Focus improvement initiatives on service features with the largest rating differences, pilot improvements in both classes and evaluate their effectiveness across travel classes and travel purposes.
- **Collect Additional Passenger Feedback:** Introduce a post-flight survey question to capture the reasons behind passenger satisfaction or dissatisfaction, using predefined categories alongside an open-ended response option. Pay particular attention to passengers who experienced no recorded delays.
- **Separate Neutral and Dissatisfied Responses:** Introduce five distinct satisfaction options: Very Dissatisfied, Dissatisfied, Neutral, Satisfied and Very Satisfied. This would allow neutral and dissatisfied responses to be monitored independently.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Missingno
