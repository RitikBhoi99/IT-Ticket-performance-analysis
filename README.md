Absolutely. For this **new IT Ticket Analysis project**, I’d structure the GitHub repository in the **same professional style as your Zomato repository**, but tailored to the IT-support business case.

Your project is especially strong because it analyzes **97,498 IT tickets across 5 years**, covers **50 agents**, and ends with concrete recommendations around training, automation, triage, and staffing.  

## 1. Recommended repository name

Use:

```text
it-ticket-performance-analysis
```

or, my preferred option:

```text
it-ticket-analysis-excel
```

I would choose:

**`it-ticket-analysis-excel`**

---

# 2. Repository structure

Make your repository look like this:

```text
it-ticket-analysis-excel/
│
├── .gitignore
│
├── 01-ticket-volume-analysis.png
├── 02-resolution-time-analysis.png
├── 03-category-resolution-analysis.png
├── 04-it-performance-dashboard.png
│
├── README.md
│
├── IT_Ticket_Analysis.xlsx
├── IT_Ticket_Analysis.pptx
└── IT_Ticket_Project_Report.docx
```

I've prepared four screenshots from your uploaded presentation that fit this structure:

* [01-ticket-volume-analysis.png](sandbox:/mnt/data/01-ticket-volume-analysis.png)
* [02-resolution-time-analysis.png](sandbox:/mnt/data/02-resolution-time-analysis.png)
* [03-category-resolution-analysis.png](sandbox:/mnt/data/03-category-resolution-analysis.png)
* [04-it-performance-dashboard.png](sandbox:/mnt/data/04-it-performance-dashboard.png)

The fourth one is particularly useful because your project includes an **interactive Excel performance dashboard with slicers, KPI cards, trends and category charts**. 

---

# 3. Rename your project files

If your current files are:

```text
Template (IT Tickets)(1).xlsx
Doc Template (IT Tickets) (1).docx
IT_Ticket_Analysis.pptx
```

rename them to:

```text
IT_Ticket_Analysis.xlsx
IT_Ticket_Project_Report.docx
IT_Ticket_Analysis.pptx
```

This looks much more professional on GitHub.

---

# 4. Final README

Replace your current `README.md` with this:

````markdown
# 🎫 IT Ticket Performance Analysis

### Performance, Efficiency & Staffing Insights from 5 Years of IT Support Data

An end-to-end business analytics project using Microsoft Excel to evaluate IT support performance, resolution efficiency, employee satisfaction, workload distribution, and staffing requirements.

The analysis converts nearly 100,000 support tickets into actionable recommendations for management across **training, automation, triage, and workforce planning**.

---

## 📌 Executive Summary

This project analyzes an IT support ticket system to answer a central management question:

> **How effectively is the IT support team performing, where are the operational bottlenecks, and where should management invest next?**

The analysis evaluates:

- Ticket volume and growth
- Request categories
- Resolution time
- Priority performance
- Agent workload
- Agent satisfaction
- Category-level efficiency
- Performance trends over time
- Staffing requirements
- Automation opportunities

The objective is to move beyond descriptive reporting and provide **data-driven recommendations for improving IT support operations**.

---

# 🎯 Business Problem

Management needs evidence to make decisions around:

- Where to hire
- Who needs training
- Which processes should be automated
- Where operational bottlenecks exist
- How staffing should scale with ticket growth
- How to maintain employee satisfaction while handling increasing demand

The analysis therefore evaluates both **operational efficiency** and **employee experience**.

---

# 📊 Dataset Overview

The project combines two related Excel sheets:

### Tickets

- **97,498 ticket records**
- 10 attributes
- Ticket ID
- Date
- Employee ID
- Agent ID
- Request Category
- Issue Type
- Severity
- Priority
- Resolution Time
- Satisfaction Rate

### IT Agents

- **50 agents**
- Agent ID
- Full Name
- Email
- Year of Birth
- Month of Birth
- Day of Birth

The two datasets were linked using **Agent ID**.

---

# 🧹 Data Preparation

The dataset was cleaned and prepared before analysis.

### Data preparation included:

- Standardizing dates
- Standardizing agent names
- Checking missing values
- Validating categorical fields
- Reviewing data consistency
- Joining the Tickets and IT Agents datasets
- Creating analytical fields
- Preparing the dataset for Pivot Tables and dashboards

Power Query was used during the data preparation process.

After cleaning:

> **0 missing or inconsistent values remained in the analytical dataset.**

---

# 🛠️ Tools & Techniques

## Tools

- Microsoft Excel
- Power Query
- Pivot Tables
- Pivot Charts
- Excel Dashboard
- Slicers
- Conditional Formatting

## Analytical Techniques

- Data Cleaning
- Exploratory Data Analysis
- KPI Analysis
- Trend Analysis
- Category Analysis
- Agent Performance Analysis
- Workload Analysis
- Resolution Time Analysis
- Satisfaction Analysis
- Comparative Analysis

---

# 🔍 Analytical Approach

The project followed a structured analytical workflow:

```text
Raw IT Ticket Data
        ↓
Data Cleaning
        ↓
Data Validation
        ↓
Data Integration
        ↓
Pivot Table Analysis
        ↓
Performance Metrics
        ↓
Trend & Category Analysis
        ↓
Agent Performance Analysis
        ↓
Operational Insights
        ↓
Management Recommendations
````

---

# 📈 Key Findings

## 1. 🎫 Ticket Volume Increased Significantly

Ticket volume more than doubled during the five-year period.

| Year | Tickets |
| ---- | ------: |
| 2016 |  13,051 |
| 2017 |  14,915 |
| 2018 |  18,954 |
| 2019 |  21,490 |
| 2020 |  29,088 |

Overall ticket volume increased by approximately **123%**.

The team handled an average of approximately **53 tickets per day**.

### Business implication

Demand is increasing significantly, making long-term capacity planning important even though current agent workloads remain relatively balanced.

---

## 2. 📂 Ticket Categories Are Highly Concentrated

The four major request categories are:

| Category     | Tickets | Share |
| ------------ | ------: | ----: |
| System       |  39,002 |   40% |
| Login Access |  29,193 |   30% |
| Software     |  19,570 |   20% |
| Hardware     |   9,733 |   10% |

System and Login Access requests represent approximately **70% of total ticket volume**.

### Business implication

A large proportion of workload is concentrated in a small number of categories, creating opportunities for targeted process improvement and automation.

---

# 3. ⏱️ Resolution Time by Priority

The overall average resolution time is:

> **4.55 days**

| Priority   | Avg. Resolution |
| ---------- | --------------: |
| High       |       3.49 days |
| Mid        |       4.00 days |
| Unassigned |       5.31 days |
| Low        |       6.01 days |

High-priority tickets are resolved fastest at approximately **3.49 days**.

Unassigned tickets take approximately **5.31 days**, while low-priority tickets average approximately **6.01 days**.

### Key insight

Severity and resolution time have only a weak relationship.

The analysis indicates that **urgency and priority are more important drivers of resolution speed than severity alone**.

---

# 4. 👥 Agent Workload

The analysis covers **50 IT agents**.

Workload is relatively evenly distributed across the team.

The highest-volume agents include:

| Agent            | Tickets |
| ---------------- | ------: |
| Aurelio Tanori   |   2,027 |
| Jesus Contreras  |   2,026 |
| Elena Velez      |   2,021 |
| Melinda          |   2,007 |
| Barbara Grijalva |   2,003 |

A typical agent handles approximately **1,950 tickets** across the analysis period.

### Business implication

Workload alone does not clearly identify struggling employees because ticket volumes are relatively similar.

Agent performance should therefore be evaluated using:

* Satisfaction
* Resolution time
* Ticket complexity
* Category mix

---

# 5. 🔧 Resolution Time Depends Strongly on Ticket Category

One of the strongest findings in the analysis is the large difference in resolution time between categories.

| Category     | Avg. Resolution |
| ------------ | --------------: |
| Hardware     |       7.63 days |
| System       |       6.62 days |
| Software     |       5.24 days |
| Login Access |       0.31 days |

There is approximately a **25× difference** between Hardware and Login Access resolution time.

### Business implication

Not all tickets require the same operational resources.

Hardware and System tickets are significant time sinks and require skilled agents, while Login Access requests are high-volume but relatively quick to resolve.

---

# 6. ⭐ Agent Satisfaction Varies Significantly

Average team satisfaction is approximately:

> **4.10 / 5**

However, satisfaction varies substantially between individual agents.

### Top-performing agents

| Agent             | Satisfaction | Resolution |
| ----------------- | -----------: | ---------: |
| Diana Rojo        |         4.60 |   3.6 days |
| Javier D.         |         4.49 |   4.1 days |
| Galindo Guadalupe |         4.47 |   3.7 days |

### Agents requiring support

| Agent           | Satisfaction | Resolution |
| --------------- | -----------: | ---------: |
| Alfonso Barraza |         3.04 |   5.0 days |
| A. Trejo        |         3.59 |   5.3 days |
| Sandra Lujan    |         3.60 |   5.2 days |

### Business implication

The gap appears more consistent with **skill/process differences than workload differences**.

Therefore, targeted coaching is preferable to simply increasing headcount.

---

# 7. 📈 Team Performance Improved Over Time

Despite ticket volume more than doubling, average satisfaction increased.

| Year | Avg. Satisfaction |
| ---- | ----------------: |
| 2016 |              3.98 |
| 2017 |              4.07 |
| 2018 |              4.09 |
| 2019 |              4.12 |
| 2020 |              4.16 |

Satisfaction improved from approximately:

> **3.98 → 4.16**

while ticket volume increased substantially.

### Business implication

The team is absorbing increased workload without a decline in customer satisfaction.

This indicates a relatively healthy operational model that should be improved rather than disrupted.

---

# 🚀 Strategic Recommendations

## Recommendation 1 — Invest in Targeted Training

### Why?

Agent satisfaction ranges from approximately **3.0 to 4.6**, despite relatively similar workloads.

### Action

Prioritize coaching and training for the lowest-performing agents.

### Expected impact

Improving the bottom-performing group toward the team average can increase overall satisfaction at a lower cost than mass hiring.

---

# Recommendation 2 — Automate Login Access Requests

Login Access represents approximately:

> **30% of all tickets**

and resolves in approximately:

> **0.31 days**

### Action

Introduce:

* Self-service password resets
* Automated access requests
* Automated approval workflows
* Knowledge-base guidance

### Expected impact

Automation can reduce repetitive workload and allow agents to focus on complex Hardware and System tickets.

---

# Recommendation 3 — Enforce Priority Triage

Approximately **29,410 tickets (30%)** are classified as Unassigned.

These tickets take approximately:

> **5.31 days**

to resolve.

### Action

Make priority a required field during ticket intake.

Implement:

* Mandatory priority selection
* SLA-based routing
* Automated triage
* Escalation rules

### Expected impact

Better triage should reduce SLA delays and improve resolution consistency.

---

# Recommendation 4 — Scale Staffing with Growth

Ticket volume increased approximately **123%** during the analysis period.

Although current workload is relatively evenly distributed, management should monitor capacity as demand continues to increase.

### Action

Use historical ticket growth to support:

* Workforce forecasting
* Hiring plans
* Capacity planning
* Seasonal resource allocation

Hiring should be **growth-driven rather than immediate**, because current evidence does not indicate that capacity is the primary bottleneck.

---

# 📊 Interactive Excel Dashboard

The project includes an interactive Excel dashboard containing:

* Total Tickets KPI
* Average Resolution Time
* Average Satisfaction Rate
* Total Agents
* Ticket Volume Trends
* Ticket Category Distribution
* Satisfaction Analysis
* Resolution Analysis
* Priority Analysis
* Severity Analysis
* Category Trends
* Year and Priority Slicers

The dashboard allows management to filter and explore the data interactively.

---

# 📸 Project Visualizations

## 01 — Ticket Volume & Categories

![Ticket Volume Analysis](01-ticket-volume-analysis.png)

---

## 02 — Resolution Time by Priority

![Resolution Time Analysis](02-resolution-time-analysis.png)

---

## 03 — Resolution Time by Category

![Category Resolution Analysis](03-category-resolution-analysis.png)

---

## 04 — Interactive IT Performance Dashboard

![IT Performance Dashboard](04-it-performance-dashboard.png)

---

# 💼 Management Decision Framework

The analysis supports the following decision framework:

```text
Ticket Growth
      ↓
Capacity Monitoring
      ↓
Category & Priority Analysis
      ↓
Identify Bottlenecks
      ↓
Training + Automation + Triage
      ↓
Monitor Satisfaction
      ↓
Scale Staffing with Demand
```

---

# 📌 Key Takeaways

### 01 — Volume is growing

Ticket volume increased by approximately **123%** over five years.

### 02 — Workload is relatively balanced

The 50-agent team handles a relatively similar number of tickets.

### 03 — Category drives resolution time

Hardware and System tickets require substantially more time than Login Access requests.

### 04 — Satisfaction is improving

Average satisfaction increased from **3.98 to 4.16** despite significant volume growth.

### 05 — Training is a high-value opportunity

Large differences in agent satisfaction suggest a targeted coaching opportunity.

### 06 — Automation can reduce repetitive workload

Login Access is high-volume and low-complexity, making it an attractive automation candidate.

### 07 — Triage needs improvement

Unassigned tickets represent approximately 30% of the workload and take significantly longer to resolve.

---

# 📁 Repository Structure

```text
it-ticket-analysis-excel/
│
├── .gitignore
│
├── 01-ticket-volume-analysis.png
├── 02-resolution-time-analysis.png
├── 03-category-resolution-analysis.png
├── 04-it-performance-dashboard.png
│
├── README.md
│
├── IT_Ticket_Analysis.xlsx
├── IT_Ticket_Analysis.pptx
└── IT_Ticket_Project_Report.docx
```

---

# 📦 Project Deliverables

### 📊 Excel Analysis

`IT_Ticket_Analysis.xlsx`

Complete Excel-based analysis including data preparation, formulas, Pivot Tables, charts, dashboard and interactive filters.

### 📑 Project Report

`IT_Ticket_Project_Report.docx`

Detailed project documentation covering the analytical questions, methodology and findings.

### 📽️ Presentation

`IT_Ticket_Analysis.pptx`

Executive-style presentation summarizing the business problem, analysis, insights and recommendations.

---

# 🎓 Skills Demonstrated

* Microsoft Excel
* Power Query
* Data Cleaning
* Data Analysis
* Exploratory Data Analysis
* Pivot Tables
* Pivot Charts
* Dashboard Development
* KPI Analysis
* Trend Analysis
* Agent Performance Analysis
* Operational Analytics
* Workforce Planning
* Process Improvement
* Business Recommendations
* Data-Driven Decision Making

---

# 📌 Conclusion

This project demonstrates how IT support data can be transformed into practical operational decisions.

The analysis shows that the team is handling rapidly increasing demand while maintaining improving satisfaction. The primary opportunities are not immediate mass hiring, but rather:

**Targeted training → Login automation → Better priority triage → Data-driven workforce planning**

The broader lesson is that effective analytics should not stop at reporting performance.

> **The goal is to identify what is happening, understand why it is happening, and determine what management should do next.**

---

## 👤 Author

### Ritik Bhoi

**Data Analytics | Business Analytics | Microsoft Excel | Data Visualization**

---

⭐ *If you found this project useful, feel free to explore the analysis and project deliverables.*

````

---

## 5. GitHub About section

Use this for the **About** box, just like your Zomato repository:

**Description:**

```text
Data-driven IT support performance analysis using Excel to evaluate ticket volume, resolution efficiency, agent performance, satisfaction, staffing and automation opportunities.
````

**Topics:**

```text
excel
data-analysis
data-analytics
business-analysis
it-support
ticket-analysis
dashboard
power-query
pivot-tables
data-visualization
```

---

## 6. Your four screenshots

Upload these four files to the repository:

| File                                  | What it shows                                |
| ------------------------------------- | -------------------------------------------- |
| `01-ticket-volume-analysis.png`       | 5-year ticket growth + category distribution |
| `02-resolution-time-analysis.png`     | Resolution time by priority                  |
| `03-category-resolution-analysis.png` | 25× resolution gap across categories         |
| `04-it-performance-dashboard.png`     | Interactive Excel dashboard                  |

The underlying analysis supports the major story very well: ticket volume rose from **13,051 in 2016 to 29,088 in 2020**, while satisfaction rose from **3.98 to 4.16**.  

And the strongest operational insight is the **25× category resolution gap**—Hardware at 7.63 days versus Login Access at 0.31 days. 

### Final repository appearance

```text
it-ticket-analysis-excel

📄 .gitignore
🖼️ 01-ticket-volume-analysis.png
🖼️ 02-resolution-time-analysis.png
🖼️ 03-category-resolution-analysis.png
🖼️ 04-it-performance-dashboard.png
📄 README.md
📊 IT_Ticket_Analysis.xlsx
📽️ IT_Ticket_Analysis.pptx
📑 IT_Ticket_Project_Report.docx
```

This will give you a **second portfolio project with the same visual standard as your Zomato repository**, while making this one read like an actual **IT operations/business analytics case study** rather than an Excel assignment.
