## END OF MODULE 2 CAPSTONE
## Instructions
Part 1: Design SQL Database
Your first task is to design an SQL Database for your data. Populate the database tables with data from your CSV. Since it is tedious to populate all your data, just enter at least 3 rows per table when building your database. Make sure that you are using relationships well on SQL Database and that you are following the normalization properties of SQL Databases.

Your submission should have the final database as well as an image showing your database structure which you can design easily on Lucid Chart, Miro, or any other tool your team prefers.

 
Part 2: Load the Data Into BigQuery
The second phase involves loading your Datasource to Google Big Query. The core goal of your this layer is to combine the data sources, using primary and foreign keys, perform basic calculations and query the necessary results to answer questions about the data and create views of the data. Your main aim should be to export readily analyzable data to Tableau.  

 
Part 3: Build a Tableau Dashboard
The third phase involves connecting your Datasource to Tableau and building a dashboard of visualizations. The core goal of your dashboard should be to derive insights from your data that would be valuable to the associated business/organization.

Your final submission should have a Tableau dashboard and a Slide document communicating the insights derived from the dashboard. This will also be the slide document you present as a team to culminate the challenge.

 
Part 4: Data Storytelling Presentation
To culminate the final capstone, you’ll need to make a final presentation. In this presentation, you’ll be required to present:

The defined business problem/question your data seeks to answer 
The data, where it was sourced, and what it entails (Info on data used)
The SQL database design (tables and relationships) for your project
The SQL Queries Generated from Big Query
The visualizations generated on Tableau, the insights derived from the dashboard, and how the insights tie into the defined business problem
What are the next steps for your project? This could be gaps in your data or opportunities to be explored to generate even richer insights.

## Datasource
The  dataset was  downloaded from google dataset search
It is data on patient satisfaction with hospital care
## Main facts and figures
Patients who stayed in hospitals in England in November 2020 had an average satisfaction score of 77.1 out of 100
White Gypsy or Irish Traveller patients were the most satisfied out of all ethnic groups (82.9)
Patients from the Pakistani ethnic group were the least satisfied (69.3)
In the 8 years covered by this data, white Irish patients were consistently among the most satisfied
Patients from the Pakistani and Bangladeshi ethnic groups were consistently among the least satisfied

## What the data measures
The data shows how satisfied hospital patients were with their care.
The data is based on people aged 16 and over who stayed in hospital for at least one night in England during the snapshot period.
For the year ending May 2021, the data is based on a survey of people who were in hospital in November 2020.
For the years ending March 2014 and March 2015, the snapshot period was from June to August. For the years ending March 2016 until March 2020, the snapshot period was July.
Each ethnic group has an average score out of 100, rounded to 1 decimal place.

## Methodogy
## 1.Designing the SQL database
Used my SQL workbench
Created a new database and this the query I used:
--CREATE DATABASE PatientSatisfactionDB;
--USE PatientSatisfactionDB;
This makes a new schema (database) and tells Workbench to use it.

Created tables and this is the query I used:
-- Table: Measures
CREATE TABLE Measures (
    measure_id INT PRIMARY KEY,
    measure_name VARCHAR(255),
    description TEXT
);

-- Table: Ethnicities
CREATE TABLE Ethnicities (
    ethnicity_id INT PRIMARY KEY,
    ethnicity_name VARCHAR(100),
    ethnicity_type VARCHAR(100)
);

-- Table: SurveyPeriods
CREATE TABLE SurveyPeriods (
    period_id INT PRIMARY KEY,
    hospital_stay_start DATE,
    hospital_stay_end DATE,
    survey_start DATE,
    survey_end DATE
);

-- Table: PatientSatisfaction
CREATE TABLE PatientSatisfaction (
    satisfaction_id INT PRIMARY KEY,
    measure_id INT,
    ethnicity_id INT,
    period_id INT,
    time_label VARCHAR(20),
    time_type VARCHAR(50),
    geography VARCHAR(100),
    satisfaction_value DECIMAL(5,2),
    note TEXT,
    FOREIGN KEY (measure_id) REFERENCES Measures(measure_id),
    FOREIGN KEY (ethnicity_id) REFERENCES Ethnicities(ethnicity_id),
    FOREIGN KEY (period_id) REFERENCES SurveyPeriods(period_id)
);

Inserted sample data, this is the query I used:
-- Measures
INSERT INTO Measures VALUES
(1, 'Patient experience of hospital care', 'Survey of patient experiences during hospital stays');

-- Ethnicities
INSERT INTO Ethnicities VALUES
(1, 'All', 'All'),
(2, 'Bangladeshi', 'ONS 2011 18+1'),
(3, 'Chinese', 'ONS 2011 18+1');

-- SurveyPeriods
INSERT INTO SurveyPeriods VALUES
(1, '2020-11-01', '2020-11-30', '2020-12-01', '2021-02-28'),
(2, '2021-11-01', '2021-11-30', '2021-12-01', '2022-02-28'),
(3, '2022-11-01', '2022-11-30', '2022-12-01', '2023-02-28');

-- PatientSatisfaction
INSERT INTO PatientSatisfaction VALUES
(1, 1, 1, 1, '2020-21b', 'Year', 'England', 77.1, 'break in the time series'),
(2, 1, 2, 1, '2020-21b', 'Year', 'England', 75.8, 'break in the time series'),
(3, 1, 3, 1, '2020-21b', 'Year', 'England', 77.8, 'break in the time series');

A code  to check the  tables:
SELECT * FROM PatientSatisfaction;
Finally gernerated an Entity relationship diagram on my workbench.

Generated an ERD on dbdiagram.io for a cleaner presentation and this is the code I used:
Table Measures {
  measure_id int [pk]
  measure_name varchar(255)
  description text
}

Table Ethnicities {
  ethnicity_id int [pk]
  ethnicity_name varchar(100)
  ethnicity_type varchar(100)
}

Table SurveyPeriods {
  period_id int [pk]
  hospital_stay_start date
  hospital_stay_end date
  survey_start date
  survey_end date
}

Table PatientSatisfaction {
  satisfaction_id int [pk]
  measure_id int [ref: > Measures.measure_id]
  ethnicity_id int [ref: > Ethnicities.ethnicity_id]
  period_id int [ref: > SurveyPeriods.period_id]
  time_label varchar(20)
  time_type varchar(50)
  geography varchar(100)
  satisfaction_value decimal(5,2)
  note text
}
## Database design
The database was designed using a star schema structure to ensure proper normalization and to support efficient analysis of patient satisfaction data. The schema separates descriptive attributes (dimensions) from measurable facts, which reduces redundancy and improves clarity.
## 1.Measures Table
This table stores the different types of satisfaction measures (e.g., overall experience, staff communication). By keeping measures in a separate table, duplication is avoided and changes to measure definitions can be managed in one place.

## 2.Ethnicities Table
This table records the various patient ethnicity groups alongside their high-level category types. Storing ethnicity information in its own table eliminates repeated text values and ensures consistency when linking satisfaction data to demographic characteristics.

## 3.SurveyPeriods Table
This table captures the timeframes of hospital stays and survey collection periods. Separating time-based attributes into a dedicated table allows accurate tracking of when data was collected without repeating date ranges across multiple records.

## 4.PatientSatisfaction Table (Fact Table)
This is the central fact table where survey results are stored. Each record represents a satisfaction score tied to a specific measure, ethnicity, and survey period. It also includes supporting attributes such as time labels, geography, and optional notes.

## Relationships:
Each satisfaction record links to one measure in the Measures table.
Each satisfaction record links to one ethnic group in the Ethnicities table.
Each satisfaction record links to one survey period in the SurveyPeriods table.
--By following this design, the schema satisfies normalization principles:
Data redundancy is minimized by storing repeating information (measures, ethnicities, periods) in separate tables.
Relationships are managed through foreign keys, ensuring referential integrity.
The fact table is optimized for analytical queries, while the dimension tables provide descriptive context.

## Loading data into big query
This helps in data cleaning and the query that I used was:
CREATE OR REPLACE TABLE `patientproject-471515.patientstatistics.patient_satisfaction_final_cleaned` AS
SELECT
    -- Keep only the essential original columns
    Ethnicity,
    Geography,
    Satisfaction_Value,

    -- Split the 'Year' column into two new columns

    SPLIT(Year, '-')[SAFE_OFFSET(0)] AS Start_Year,

    SPLIT(Year, '-')[SAFE_OFFSET(1)] AS End_Year,

    -- Split the 'Period_of_Coverage' column into four new date columns

    TRIM(SUBSTR(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], 'stay:') + 5, STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], 'to') - STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], 'stay:') - 5)) AS Hospital_Stay_Start_Date,

    TRIM(SUBSTR(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(0)], 'to') + 2)) AS Hospital_Stay_End_Date,

    TRIM(SUBSTR(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], 'collected') + 10, STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], 'to') - STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], 'collected') - 10)) AS Survey_Collection_Start_Date,

    TRIM(SUBSTR(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], STRPOS(SPLIT(Period_of_Coverage, ';')[SAFE_OFFSET(1)], 'to') + 2)) AS Survey_Collection_End_Date

FROM

    `patientproject-471515.patientstatistics.patientsatisfaction`;

## Research Questions
1.How does patient satisfaction vary across different ethnic groups?
-Compares satisfaction value by ethnicity
Used a barchart
2. How has  patient satisfaction changed over time(by year)?
-Line chart showing satisfaction trend by year
3. Does the length of stay in the hospital relate to patient satisfaction?
-Grouped bar chat

## Tableau
Visualizations have been done on Tableau



