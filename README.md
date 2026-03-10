# IBM-HR-ANALYTICS-DASHBOARD
# 📊 IBM HR Analytics Dashboard — Power BI

A professional HR Analytics dashboard built in Power BI Desktop using the IBM HR Employee Attrition dataset from Kaggle. This project analyzes employee attrition, salary distribution, and workforce demographics across departments and job roles.

---

## 🖼️ Dashboard Preview

> *Screenshot of the dashboard — open the `.pbix` file in Power BI Desktop to interact with it*

---

## 📁 Files in this Repository

| File | Description |
|------|-------------|
| `HR_Analytics_Dashboard.pbix` | Power BI dashboard file (open with Power BI Desktop) |
| `WA_Fn-UseC_-HR-Employee-Attrition.csv` | IBM HR dataset — 1,470 employee records |
| `README.md` | Project documentation |

---

## 📌 Project Overview

**Tool:** Microsoft Power BI Desktop  
**Dataset:** IBM HR Analytics Employee Attrition & Performance (Kaggle)  
**Records:** 1,470 employees  
**Domain:** Human Resources / People Analytics  

---

## 📈 Dashboard Visuals

| Visual | Type | Insight |
|--------|------|---------|
| Total Employees | KPI Card | 1,470 employees in the dataset |
| Attrition Rate | KPI Card | 16.1% overall attrition rate |
| Avg Monthly Income | KPI Card | $6,500 average across all roles |
| Headcount by Department | Bar Chart | R&D is the largest department (961 employees) |
| Attrition by Department | Donut Chart | R&D accounts for 56% of all attrition |
| Avg Income by Job Role | Column Chart | Managers earn the highest ($17K/month) |
| Attrition by Age Group | Column Chart | 30-39 age group has the highest attrition |
| Department Filter | Slicer | Cross-filters all visuals interactively |

---

## 🔢 DAX Measures Created

```dax
Total Employees = COUNTROWS('WA_Fn-UseC_-HR-Employee-Attrition')

Attrition Count = CALCULATE(
    COUNTROWS('WA_Fn-UseC_-HR-Employee-Attrition'),
    'WA_Fn-UseC_-HR-Employee-Attrition'[Attrition] = "Yes"
)

Attrition Rate = DIVIDE([Attrition Count], [Total Employees], 0) * 100

Avg Monthly Income = AVERAGE('WA_Fn-UseC_-HR-Employee-Attrition'[MonthlyIncome])

Avg Job Satisfaction = AVERAGE('WA_Fn-UseC_-HR-Employee-Attrition'[JobSatisfaction])
```

---

## 🔍 Key Insights

- **16.1% attrition rate** — above the industry average of ~10%, indicating a retention problem
- **Research & Development** has the most employees (961) but also the highest attrition count (56%)
- **Sales Representatives** earn the least among all job roles, which may contribute to higher turnover
- **Age group 30-39** shows the highest attrition — prime talent that the company is losing
- **Managers earn 2.5x more** than Sales Representatives, showing a wide income gap

---

## 🛠️ Tools & Skills Demonstrated

- ✅ Power BI Desktop
- ✅ Power Query (data cleaning & custom columns)
- ✅ DAX (Data Analysis Expressions) for calculated measures
- ✅ Interactive slicers and cross-filtering
- ✅ Data visualization best practices
- ✅ HR domain knowledge (attrition, headcount, compensation analysis)

---

## 🚀 How to Open This Dashboard

1. Download and install **Power BI Desktop** (free) from [microsoft.com](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads)
2. Clone or download this repository
3. Open `HR_Analytics_Dashboard.pbix` in Power BI Desktop
4. If prompted, update the data source path to point to the CSV file in this repo

---

## 📂 Dataset Source

**IBM HR Analytics Employee Attrition & Performance**  
Source: [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)  
License: Database Open License (DbOL)  
Records: 1,470 employees | 35 columns  





## 👤 Author

Abirami Shanmugam

---

## ⭐ If you found this project useful, give it a star!
