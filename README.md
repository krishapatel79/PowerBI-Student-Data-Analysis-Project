# Student Performance Power BI Project

## Project Overview

This project is a Power BI dashboard created to analyze **student
performance, attendance, and behavior**.\
It uses multiple datasets and demonstrates data modeling, DAX measures,
and interactive visualizations.

## Datasets Used

The project uses the following files: - Students.xlsx -- Student master
data (StudentID, Name, Gender, Class, Section) - Scores.xlsx -- Academic
scores by subject, exam type, and term - Attendance.xlsx -- Daily
attendance records (Present/Absent) - Behavior.xlsx -- Student behavior
logs

## Data Model

-   Scores table is the **Fact table**
-   Students, Attendance, and Behavior are **dimension tables**

## DAX Measures Created

Some key measures used in the project: - Total Students\
- Avg Score\
- % Score\
- Attendance %\
- Behavior Count\
- Performance Category (High / Medium / Low)

These measures are used across visuals for analysis.

## Visualizations Included

The dashboard contains: - KPI Cards (Total Students, Avg Score,
Attendance %) - Bar Chart (Average Score by Subject and Class) - Line
Chart (% Score by Term) - Donut Chart (Behavior Type Distribution) -
Table with Conditional Formatting - Slicers (Class, Section, Subject,
Term) - Drillthrough Page (Student Detail) - Tooltip Page - Bookmarks
for navigation (Academic View / Behavior View)

## Key Features

-   Interactive filtering using slicers\
-   Drillthrough for student-level analysis\
-   Custom tooltips for better insights\
-   Bookmarks for smooth navigation between views

## How to Use the Report

1.  Open the `.pbix` file in Power BI Desktop\
2.  Use slicers to filter by Class, Section, Subject, or Term\
3.  Hover over visuals to see tooltips\
4.  Right-click a student to use drillthrough

## Tools Used

-   Microsoft Power BI Desktop\
-   DAX (Data Analysis Expressions)\
-   Excel datasets

