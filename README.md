# 📊 IT Ticket Analysis — Excel Dashboard

![IT Ticket Analysis](04-it-performance-dashboard.png)

## 📌 Project Overview

This project analyzes **97,498 IT support tickets across five years (2016–2020)** to understand ticket demand, resolution efficiency, agent performance, employee satisfaction, and operational bottlenecks.

The analysis was built in **Microsoft Excel** using data cleaning, formulas, Pivot Tables, charts, conditional formatting, filters, and interactive slicers. The final outputs are designed to help management make data-driven decisions around **training, automation, ticket triage, staffing, and operational improvement**.

---

## 🎯 Business Problem

The objective is to answer key management questions:

* How is IT ticket volume changing over time?
* Which request categories generate the most tickets?
* Which categories and priorities take the longest to resolve?
* How evenly is workload distributed across IT agents?
* Which agents may require additional training?
* Is employee satisfaction improving over time?
* Where should the organization invest — hiring, training, software, or automation?
* How can ticket triage and staffing be improved as ticket volume grows?

---

## 🗂️ Dataset

The dataset contains two linked sheets:

### Tickets

* **97,498 records**
* 10 attributes
* Ticket ID
* Date
* Employee ID
* Agent ID
* Request Category
* Issue Type
* Severity
* Priority
* Resolution Time
* Satisfaction Rate

### IT Agents

* **50 agents**
* 6 attributes
* Agent ID
* Full Name
* Email Address
* Year of Birth
* Month of Birth
* Day of Birth

The two sheets were joined using **Agent ID** to create the analysis-ready dataset.

---

## 🛠️ Tools & Techniques

* Microsoft Excel
* Excel Formulas
* Pivot Tables
* Pivot Charts
* Conditional Formatting
* Slicers / Filters
* Data Cleaning
* KPI Analysis
* Trend Analysis
* Performance Classification
* Business Recommendations

---

## 🔍 Analytical Approach

### 1. Data Cleaning

* Standardized dates and agent names.
* Checked the dataset for missing and inconsistent values.
* Validated categorical fields.
* Prepared a clean analysis table.

### 2. Data Summarization

Pivot Tables were created to analyze tickets by:

* Year
* Agent
* Request Category
* Priority
* Severity
* Resolution Time
* Satisfaction Rate

### 3. Performance Analysis

Agent performance was evaluated using:

* Number of tickets handled
* Average resolution time
* Average satisfaction rate
* Overall performance classification

### 4. Business Analysis

The analysis was then used to identify operational bottlenecks and provide recommendations for management.

---

## 📈 Key Insights

### 1. Ticket volume is growing rapidly

Ticket volume increased from **13,051 tickets in 2016 to 29,088 tickets in 2020**, representing approximately **123% growth** over the five-year period.

### 2. System and Login Access dominate demand

* **System:** approximately 40% of tickets
* **Login Access:** approximately 30% of tickets

Together, these categories account for around **70% of total ticket volume**.

### 3. Resolution time varies significantly by category

Hardware and System tickets require substantially more time to resolve, while Login Access tickets are resolved much faster.

The analysis identified approximately a **25× resolution-time gap between categories**.

### 4. Unassigned tickets are a major efficiency issue

Unassigned tickets take approximately **5.31 days** to resolve, compared with **3.49 days for high-priority tickets**.

This indicates that missing priority assignment and routing can negatively affect resolution efficiency.

### 5. Employee satisfaction improved

Average satisfaction increased from approximately **3.98 in 2016 to 4.16 in 2020**, despite strong growth in ticket volume.

### 6. Agent performance varies

Most agents perform well, but a group of agents shows lower satisfaction and/or higher resolution time and can benefit from targeted training.

The analysis identified **14 agents out of 50** as requiring additional training based on the defined performance criteria.

---

## 📊 Project Visualizations

### 01 — Ticket Volume & Category Analysis

![Ticket Volume & Category Analysis](01-ticket-volume-analysis.png)

This visualization shows the strong increase in annual ticket volume and the distribution of tickets across request categories.

---

### 02 — Resolution Time by Priority

![Resolution Time by Priority](02-resolution-time-analysis.png)

This analysis highlights the difference in average resolution time across High, Mid, Unassigned, and Low priority tickets.

---

### 03 — Resolution Time by Category

![Resolution Time by Category](03-category-resolution-analysis.png)

Hardware requires the longest resolution time, while Login Access is the fastest category to resolve.

---

### 04 — Interactive IT Performance Dashboard

![IT Performance Dashboard](04-it-performance-dashboard.png)

The dashboard combines KPIs, trends, category analysis, resolution analysis, satisfaction analysis, and filters/slicers for management-level exploration.

---

## 💡 Business Recommendations

### 1. Invest first in targeted training

Focus training on agents with consistently low satisfaction and/or high resolution time. High-performing agents can also act as mentors to support other team members.

### 2. Automate Login Access requests

Login Access represents around **30% of all tickets** while having very low resolution time. Self-service password resets and an automated access portal could reduce repetitive workload and free agents for more complex issues.

### 3. Enforce priority triage

Make priority a required field during ticket intake and improve automated ticket routing. This can reduce the number of unassigned tickets and improve SLA performance.

### 4. Improve Hardware and System resolution

Hardware and System tickets have comparatively high resolution times. Better spare-parts availability, escalation processes, knowledge bases, and specialized support can help reduce delays.

### 5. Monitor staffing against ticket growth

Ticket volume increased by approximately **123%** across the analysis period. Staffing decisions should be based on ticket volume, tickets per agent, resolution time, complexity, satisfaction, and future demand rather than ticket volume alone.

---

## 📊 Management Decision Framework

```text
Ticket Growth
      ↓
Workload & Capacity Monitoring
      ↓
Category + Priority Analysis
      ↓
Identify Operational Bottlenecks
      ↓
Training + Automation + Triage
      ↓
Monitor Satisfaction & Resolution
      ↓
Data-Driven Staffing Decisions
```

---

## 📁 Repository Structure

```text
it-ticket-analysis-excel/
│
├── .gitignore
├── 01-ticket-volume-analysis.png
├── 02-resolution-time-analysis.png
├── 03-category-resolution-analysis.png
├── 04-it-performance-dashboard.png
├── README.md
├── IT_Ticket_Analysis.xlsx
├── IT_Ticket_Analysis.pptx
└── IT_Ticket_Project_Report.docx
```

> **File naming note:** If your current Excel file is named `Template (IT Tickets)(1).xlsx`, rename it to `IT_Ticket_Analysis.xlsx` before uploading if you want the repository structure above to match exactly.

---

## 📦 Project Deliverables

### 📊 Excel Analysis

`IT_Ticket_Analysis.xlsx`

Contains data preparation, calculations, Pivot Tables, charts, dashboard components, and analysis.

### 📑 Project Report

`IT_Ticket_Project_Report.docx`

Contains the project questions, analytical approach, findings, insights, and recommendations.

### 📽️ Management Presentation

`IT_Ticket_Analysis.pptx`

Executive presentation covering the business problem, dataset, analysis, key insights, recommendations, and dashboard.

---

## 🎓 Skills Demonstrated

* Data Cleaning & Validation
* Excel Data Analysis
* Pivot Tables & Pivot Charts
* Dashboard Development
* KPI Reporting
* Trend Analysis
* Agent Performance Analysis
* Ticket Resolution Analysis
* Business Problem Solving
* Data-Driven Recommendations
* Management Reporting

---

## 👤 Author

**Ritik Bhoi**
Aspiring Data Analyst | SQL | Power BI | Excel

📍 Thane, Maharashtra, India

---

## ⭐ Project Outcome

This project demonstrates how raw IT support data can be transformed into **clear KPIs, interactive visualizations, operational insights, and actionable recommendations** that support management decisions around workforce development, automation, ticket routing, and future capacity planning.
