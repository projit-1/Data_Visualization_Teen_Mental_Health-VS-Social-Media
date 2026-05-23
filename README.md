Teen Mental Health Analysis Dashboard (Power BI)

 Project Overview

This Power BI dashboard analyzes the relationship between social media usage, mental health, sleep patterns, academic performance, and physical activity among teenagers.

The dashboard helps identify behavioral patterns and mental health trends using interactive visualizations and KPI metrics.

---

## Dataset

**Dataset Name:** Teen Mental Health Dataset

### Key Columns

* Daily Social Media Usage
* Stress Level
* Anxiety Level
* Addiction Level
* Sleep Hours
* Academic Performance
* Physical Activity
* Depression Label
* Platform Usage
* Gender

---

# Dashboard Objectives

The dashboard answers the following business questions:

1. How does daily social media usage affect stress and anxiety levels?
2. Which social media platform has the highest addiction level?
3. What is the relationship between sleep hours and academic performance?
4. Does physical activity reduce depression likelihood?
5. How does screen time before sleep impact stress and depression?

---

# Power BI Visualizations Used

| Visualization     | Purpose                               |
| ----------------- | ------------------------------------- |
| Scatter Plot      | Sleep Hours vs Academic Performance   |
| Bar Chart         | Average Addiction Level by Platform   |
| Pie Chart         | Depression Label Distribution         |
| Line Chart        | Social Media Usage vs Stress Level    |
| Stacked Bar Chart | Physical Activity vs Depression       |
| KPI Cards         | Average Stress, Anxiety & Sleep Hours |

---

# KPIs Created

 Average Stress Level

```DAX
Average Stress Level = AVERAGE('Teen_Mental_Health_Dataset'[Stress_Level])
```

 Average Anxiety Level

```DAX
Average Anxiety Level = AVERAGE('Teen_Mental_Health_Dataset'[Anxiety_Level])
```

Average Sleep Hours

```DAX
Average Sleep Hours = AVERAGE('Teen_Mental_Health_Dataset'[Sleep_Hours])
```
 Interactive Features

## Slicers

* Gender
* Platform Usage
* Depression Label

These filters allow dynamic exploration of the data.

 Key Insights

* Higher social media usage is associated with increased stress and anxiety.
* Teenagers using multiple platforms show higher addiction levels.
* Better sleep hours correlate with improved academic performance.
* Physical activity appears to reduce depression probability.

 Tools & Technologies

* Power BI
* DAX
* Data Visualization
* Data Analysis

Dashboard Preview

(Add screenshots of your dashboard here)

Author

**Projit Mondol**
Aspiring Data Analyst | Power BI Enthusiast
