# Excel Dataset Project

This project demonstrates the process of cleaning, transforming, and analyzing a dataset in **Excel**. The workflow included cleaning raw data, applying logical formulas, building pivot tables, and designing a dashboard to summarize key insights.

---

## Project Workflow

### 1. Data Cleaning

* **Removed Duplicates** → Ensured accuracy by deleting duplicate records.
* **Expanded Abbreviations** → Replaced shorthand with full descriptive values:

  * `M → Married` (Marital Status)
  * `S → Single` (Marital Status)
  * `M → Male` (Gender)
  * `F → Female` (Gender)
* **Formatted Income Column** → Converted the **Income** column into a **currency format**.

### 2. Data Transformation

* **Created Age Bracket Column** → Added a new column to group individuals by age ranges.
* **Applied IF Statements** → Used nested IF logic to categorize ages.

  * Example:

    ```
    =IF([@Age]<26,"18-25",
       IF([@Age]<36,"26-35",
       IF([@Age]<46,"36-45",
       IF([@Age]<56,"46-55",
       "56+"))))
    ```

### 3. Pivot Tables

* Built pivot tables from the cleaned dataset to summarize key variables such as:

  * Average income by marital status and gender.
  * Age distribution across different regions.
  * Relationship between commute distance and bike purchases.

### 4. Dashboard Creation

* Designed a **Dashboard** in Excel using the pivot tables.
* Integrated visual elements (charts, slicers, and filters) to make the data more interactive and insightful.
* Dashboard allows quick analysis of demographic patterns and purchasing behavior.

---

## Skills Demonstrated

* Data Cleaning & Standardization
* Logical Functions in Excel (IF statements)
* Pivot Table Construction
* Dashboard Design and Visualization
* Data-Driven Storytelling

---

## Files in Repository

* **Excel Dataset Project.xlsm** → Contains raw data, cleaned dataset, pivot tables, and dashboard.

