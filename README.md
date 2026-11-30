# Student Performance EDA and Duka Board Visual Report

## Project Summary

This project contains two analytics engagements.

### Engagement 1: Student Performance EDA

A county education office requested evidence on factors associated with student performance and identification of learners who may require additional support. Exploratory Data Analysis (EDA) was used to investigate attendance, study habits, demographics, school type, and academic outcomes. Relationships between variables were analysed using summary statistics, correlations, segmentation, pivot tables, and trend-line analysis.

### Engagement 2: Duka Electronics Board Report

Duka Electronics requested a one-page visual report summarising sales performance for the first half of 2026. The analysis focuses on branch performance, product revenue, sales channels, and time-based revenue trends. The final deliverable includes a board-ready visual report and an interactive Looker Studio dashboard.

---

## How to Run the Project

### Step 1: Generate the Data

Run:

```python
python generate_data.py
```

This creates:

- student_performance.csv
- duka_sales.csv

### Step 2: Run Student EDA

Open:

```text
student_eda.ipynb
```

Run all cells from top to bottom.

### Step 3: Run Board Report

Open:

```text
board_report.ipynb
```

Run all cells from top to bottom.

---

## Five Key EDA Insights

1. Students with higher attendance rates generally achieve higher average academic scores.
2. Study hours show a positive relationship with academic performance.
3. Private-school students consistently outperform public-school students across attendance bands and study-hour quartiles.
4. Most students fall within the Meeting performance category, while a smaller group is classified as At Risk.
5. The school-type performance gap persists even after controlling for attendance and study hours, suggesting additional factors may contribute to performance differences.

---

## One-Page Board Report

![Duka Board Report](reports/duka_board_report.png)

---

## Board Summary

Duka Electronics delivered solid revenue performance during the first half of 2026, although results were not evenly distributed across branches, products, and channels. Nairobi remained the largest contributor to overall revenue and continues to play a critical role in business performance. Monthly revenue trends show periods of strong growth followed by declines that require management attention. Product analysis indicates that a small number of products contribute a significant proportion of total revenue, creating opportunities for focused marketing efforts. Sales channels also differ in performance, with some channels generating substantially more revenue than others. Comparison between Q1 and Q2 highlights branches that improved and others that experienced declining sales momentum. The recommended strategy for the second half of 2026 is to strengthen high-performing locations while implementing targeted interventions for lower-performing branches. Continued monitoring through the dashboard will support timely and evidence-based decision-making.
