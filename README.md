# Banking Customer Intelligence
### Customer Engagement & Experience Analysis

## 1. Project Overview

An end-to-end data analytics project focused on understanding banking customer engagement, identifying inactivity patterns and evaluating customer experience.

Using Python and Power BI, this project explores customer demographics, tenure, occupation, banking channel preferences, branch performance, transaction behaviour and customer complaints to identify potential customer engagement and retention opportunities.

## 2. Business Problem

Customer inactivity can indicate declining engagement and potential customer retention challenges.

Banks need to understand which customer segments exhibit higher inactivity, whether certain branches or banking channels have lower engagement, and how customer experience relates to inactivity.

**Business Question:**

How can banking institutions use customer data to identify inactivity patterns and uncover opportunities to improve customer engagement and retention?

## 3. Project Objectives

- Identify inactive customers using a 90-day inactivity threshold.
- Analyse inactivity across customer demographics and tenure.
- Compare segment-level inactivity rates against the overall bank average.
- Evaluate engagement across banking channels and branches.
- Examine transaction behaviour and customer complaints.

## 4. Dataset

The project uses six interconnected datasets.

| Dataset | Records | Columns |
|---|---:|---:|
| Customers | 1,000 | 15 |
| Branches | 25 | 6 |
| Accounts | 1,238 | 7 |
| Cards | 777 | 6 |
| Transactions | 39,257 | 8 |
| Complaints | 1,200 | 7 |

**Total: 43,497 records**

**Inactivity Definition:** A customer is classified as inactive if they have not performed a transaction for 90 days or more as of 31 October 2026.

## 5. Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data exploration and preparation |
| Pandas | Data manipulation and cleaning |
| YData Profiling | Automated data quality assessment |
| Power BI | Data modelling, DAX and interactive dashboards |

## 6. Methodology

**Python – Data Preparation**
- Missing value and duplicate checks.
- Primary key and foreign key validation.
- Date format standardisation.
- Transaction amount validation.
- Inactivity indicator consistency checks.
- Data profiling using YData Profiling.
- Dataset exploration and statistical summaries.

**Power BI – Analysis & Visualisation**
- Established relationships between datasets.
- Developed DAX measures.
- Analysed customer segments against the overall inactivity benchmark.
- Evaluated branch and banking channel performance.
- Examined transaction behaviour and customer experience.
- Developed interactive dashboards.

## 7. Dashboard Preview

The Power BI dashboards provide insights into customer engagement, customer segmentation, branch performance, transaction behaviour and customer experience.

**Dashboard Screenshots**


![Executive Dashboard]("BCI-Executive_Overview.png")

![Customer Retention Analysis]("BCI-Customer_Retention_Analysis.png")

![Branch & Customer Experience]("BCI-Branch&Customer_Experience.png")


## 8. Business Recommendations

1. **Targeted Engagement:** Prioritise customer segments with higher inactivity rates through targeted engagement campaigns.

2. **Customer Segmentation:** Investigate the banking needs and engagement patterns of certain segments.

3. **Branch Performance:** Investigate branches with above-average inactivity to identify potential service or engagement gaps.

4. **Customer Experience:** Monitor satisfaction and complaint patterns to identify potential service improvements.

---

**Project Domain:** Banking & Financial Services

**Project Type:** Data Analytics & Business Intelligence

**Technologies:** Python | Pandas | Power BI
