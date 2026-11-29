# Airline-Passenger-Satisfaction---Raghad\&Leena





\# Airline Passenger Satisfaction Analysis



\## Project Overview



This project explores airline passenger satisfaction using a dataset of 103,904 passenger survey responses. The dataset includes passenger demographics, travel characteristics, flight delays and ratings of various airline service features.



The aim of the analysis is to identify patterns and relationships associated with passenger satisfaction, understand which aspects of the passenger experience may warrant further attention, and develop data-driven recommendations for potential improvements.



\## Problem Statement



Out of 103,904 airline passenger survey responses, 56.67% are classified as neutral or dissatisfied. This highlights the need to better understand the factors associated with these responses and identify areas that could inform improvements to the overall passenger experience.



The analysis is guided by three main objectives:



1\. \*\*Service Quality:\*\* Identify differences in service ratings between satisfied and dissatisfied passengers across the available service features.

2\. \*\*Flight Delays:\*\* Examine how departure and arrival delay levels are associated with passenger dissatisfaction rates.

3\. \*\*Passenger and Journey Characteristics:\*\* Explore how passenger and journey characteristics are associated with differences in dissatisfaction.



\## Methodology



The analysis was conducted using Python, primarily with Pandas, NumPy, Matplotlib and Seaborn.



The project followed several stages:



\*\*1. Data Inspection and Cleaning\*\*



The original dataset was inspected for duplicate records, missing values, inconsistent categorical values, inappropriate data types and potential outliers.



A total of 310 records containing missing Arrival Delay values were removed, representing approximately 0.30% of the original dataset. Unnecessary index and identifier columns were also removed. Zero values in the service-rating features were treated as unavailable ratings and replaced with missing values, while extreme numerical observations were retained where no clear data-entry errors were identified.



The resulting cleaned dataset contained 103,594 passenger records.



\*\*2. Feature Engineering\*\*



Additional features were created to support the analysis:



\- Departure and arrival delays were grouped into four categories: No Delay (0 minutes), Minor Delay (1–15 minutes), Moderate Delay (16–60 minutes) and Severe Delay (over 60 minutes).

\- A binary dissatisfaction indicator was created to calculate dissatisfaction percentages.

\- Flight distance was grouped into four categories to support comparisons across journey lengths.



\*\*3. Exploratory Data Analysis\*\*



Exploratory analysis was conducted across the three main areas:



\- \*\*Service Quality:\*\* Compared mean and median ratings across 14 service features between satisfied and dissatisfied passengers. Selected rating distributions were examined further to understand differences in how passengers rated individual features.

\- \*\*Flight Delays:\*\* Compared average departure and arrival delays and examined dissatisfaction rates across the four delay categories.

\- \*\*Passenger and Journey Characteristics:\*\* Explored dissatisfaction across categorical characteristics, including Gender, Customer Type, Type of Travel and Class, as well as numerical characteristics such as Age and Flight Distance.



\*\*4. Further Investigations\*\*



Following the initial findings, selected variables were examined together to explore additional patterns:



\- \*\*Time Convenience and Flight Delays:\*\* Investigated how dissatisfaction varied across Time Convenience ratings within different departure and arrival delay categories.

\- \*\*Type of Travel and Class:\*\* Examined whether differences in dissatisfaction across travel classes varied according to travel purpose.

\- \*\*Flight Delays, Type of Travel and Class:\*\* Extended the previous comparison by examining dissatisfaction across passenger groups and travel classes at different departure and arrival delay levels.



\## Key Findings



\*\*1. Service Quality\*\*



\- Online boarding showed the largest difference in mean ratings between satisfied and dissatisfied passengers, at approximately 1.45 points.

\- Inflight entertainment (1.07), Inflight Wi-Fi (0.99) and Seat comfort (0.93) also showed notable differences.

\- Departure/Arrival Time Convenience was the only feature with a negative mean rating difference, at approximately -0.14 points, making it a useful contrast to the other service features.



\*\*2. Flight Delays\*\*



\- Dissatisfaction generally increased across higher departure and arrival delay categories.

\- Departure dissatisfaction ranged from 54.24% among passengers with no recorded delay to 64.29% among those with severe delays.

\- Arrival dissatisfaction ranged from 52.72% among passengers with no recorded delay to 64.56% among those with moderate delays.

\- Dissatisfaction remained above 50% even among passengers with no recorded delays, indicating that delays alone do not fully explain the patterns observed.



\*\*3. Passenger and Journey Characteristics\*\*



\- Personal Travel passengers recorded a substantially higher dissatisfaction rate (89.84%) than Business Travel passengers (41.74%).

\- Economy passengers recorded an 81.39% dissatisfaction rate, followed by Economy Plus at 75.42% and Business Class at 30.57%.

\- Customer Type also showed a noticeable difference, with disloyal customers recording higher dissatisfaction than loyal customers.

\- Dissatisfaction varied across age groups and generally decreased across longer flight-distance categories.



\*\*4. Further Investigations\*\*



\- Time Convenience rating 4 consistently recorded the highest dissatisfaction rate within every departure and arrival delay category.

\- Differences in dissatisfaction across travel classes were considerably more pronounced among Business Travel passengers. Their dissatisfaction rates ranged from 27.98% in Business Class to 70.38% in Economy.

\- Personal Travel passengers recorded consistently high dissatisfaction across all three classes, ranging from 87

