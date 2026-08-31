# Healthcare-Logistics-Supply-Chain-Performance-Analysis

<img width="512" height="266" alt="image" src="https://github.com/user-attachments/assets/48f5f5aa-06ab-45fb-85a1-aaf74fdf3632" />

From medicine shortages to ₦433M in pharmaceutical wastage: uncovering the story hidden in four years of healthcare supply chain data.







<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f52ca716-9c7d-4a55-a508-974109118aa1" />



<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/a5ac42e9-78fc-45af-b544-3990aa39cb31" />



<p>
  <img src="https://img.shields.io/badge/POWER%20BI-444444?style=flat-square&logo=powerbi&logoColor=white">
  <img src="https://img.shields.io/badge/DASHBOARD-666666?style=flat-square">
  <img src="https://img.shields.io/badge/DAX-555555?style=flat-square">
  <img src="https://img.shields.io/badge/BUSINESS%20INTELLIGENCE-777777?style=flat-square">
</p>

<p>
  <img src="https://img.shields.io/badge/POWER%20QUERY-444444?style=flat-square">
  <img src="https://img.shields.io/badge/DATA%20CLEANING-666666?style=flat-square">
  <img src="https://img.shields.io/badge/DATA%20MODELING-555555?style=flat-square">
</p>

<p>
  <img src="https://img.shields.io/badge/DATA%20ANALYTICS-444444?style=flat-square">
  <img src="https://img.shields.io/badge/HEALTHCARE%20ANALYTICS-666666?style=flat-square">
</p>


## Table of Contents

- [Interactive Dashboard](#interactive-dashboard)
- [Executive Summary](#executive-summary)
- [Project Background](#project-background)
- [Business Problem](#business-problem)
- [Business Questions](#business-questions)
- [Dataset Overview & Understanding](#dataset-overview--understanding)
- [Data Cleaning](#data-cleaning)
- [Relational Star Schema Data Model](#relational-star-schema-data-model)
- [Data Model Summary](#data-model-summary)
- [DAX Measures & Business Logic](#dax-measures--business-logic)
- [Dashboard Development](#dashboard-development)
- [Dashboard Design Approach](#dashboard-design-approach)
- [Dashboard Walkthrough](#dashboard-walkthrough)
  - [Executive Overview](#executive-overview)
  - [Supplier Performance](#supplier-performance)
  - [Hospital Profile](#hospital-profile)
  - [Inventory Analysis](#inventory-analysis)
  - [Wastage Analysis](#wastage-analysis)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Business Impact & Value](#business-impact--value)
- [Tools & Technologies](#tools--technologies)
- [My Contribution & Team Collaboration](#my-contribution--team-collaboration)
- [Key Learning & Reflection](#key-learning--reflection)



## Interactive Dashboard

Explore the interactive Power BI report to examine healthcare supply chain performance across inventory, procurement, supplier performance, and pharmaceutical wastage.

👉 **[View Live Interactive Dashboard](https://app.fabric.microsoft.com/view?r=eyJrIjoiZmQ1YjMzYjQtM2JkMi00OWY5LWFjZWYtM2VkYWY3ZTNiNTFkIiwidCI6IjM3ZDc1MjFhLTUwNzktNDhhZi05MTMxLTRhYzJjYjZmMWUzYSIsImMiOjF9)**

## Executive Summary

A healthcare supply chain can hold billions of naira in medicine inventory and still struggle to get the right medicines to the right hospitals at the right time. That was the story that emerged from four years of healthcare logistics data.

The analysis revealed **₦8.22B in total inventory value**, yet medicine availability remained a concern across hospitals. At the same time, **₦433M was tied to pharmaceutical wastage**, with an overall **4% expiry rate**. The problem was not evenly distributed: approximately **₦292.27M of the wastage cost came from ambient-stored medicines**, showing where further investigation could have the greatest financial relevance.

The supply chain challenge extended beyond inventory. Across **2,000 recorded deliveries, 31% arrived late**, while 69% met or beat their expected delivery date. This showed that medicine availability was not only about how much stock existed, but also about how effectively inventory, replenishment, and supplier performance were being managed.

These connected challenges shaped the Power BI solution. Instead of looking at inventory, hospitals, suppliers, procurement, and wastage in isolation, the dashboard brings them together to show **where shortages are emerging, where wastage is concentrated, how suppliers are performing, and what requires attention first**.

The story behind the data ultimately became clear:

**Having inventory is not enough. The real challenge is having the right medicine, in the right place, at the right time, without losing valuable stock to expiry.**


## Project Background

This project was developed during the **AI NOW Physical Bootcamp Hackathon** organized by **The Incubator Hub**.

The bootcamp brought together aspiring AI and data professionals to solve real-world business challenges through collaboration, analytics, and technology.

🔗 Learn more about The Incubator Hub:
[https://www.linkedin.com/company/the-incubator-hub/](https://www.linkedin.com/company/theincubatorng/)

🔗 AI NOW Program:
(https://www.youtube.com/live/PjOYGieFip0?si=Rg_kiK64bWCkVFUQ)


## Business Problem

For hospitals, medicine availability is not simply an inventory issue. A delayed supplier delivery can contribute to stock pressure, poor replenishment decisions can leave essential medicines unavailable, while excess or slow-moving stock can eventually expire and become a financial loss.

Across healthcare supply chains, these challenges become even harder to manage when inventory, supplier, hospital, and medicine data are viewed separately. Decision-makers may know that a shortage or delivery delay has occurred, but without a connected view of the supply chain, it becomes difficult to understand **where the greatest risks are, what is driving them, and what should be prioritized first**.

The challenge, therefore, was to bring these different parts of the healthcare supply chain together and create a clearer view of **medicine availability, supplier reliability, replenishment needs, and pharmaceutical wastage**.

The goal was not simply to report what had happened, but to provide decision-makers with the visibility needed to identify problems earlier and make more informed procurement and inventory decisions.


## Business Questions

With the problem defined, our analysis focused on six questions that would help turn the healthcare logistics data into actionable insights:

1. **Medicine Availability:** Which hospitals are experiencing the greatest medicine shortages?
2. **Replenishment:** Which medicines require the most urgent replenishment?
3. **Supplier Reliability:** Which suppliers are most frequently associated with late deliveries?
4. **Pharmaceutical Wastage:** Which medicines expire most frequently, and where is wastage concentrated?
5. **Financial Impact:** How much inventory value is being lost through medicine expiry?
6. **Procurement Priority:** Which hospitals and medicines should procurement teams prioritize?


## Dataset Overview & Understanding

The project uses four years of healthcare logistics data covering hospitals, medicines, suppliers, inventory transactions, and medicine deliveries. Together, these datasets represent the end-to-end healthcare supply chain, from medicine procurement and supplier deliveries to inventory management and hospital operations.

Before building the solution, our team explored how these datasets relate to one another and how each contributes to the healthcare supply chain. This understanding helped us identify the key business processes, define meaningful KPIs, and design dashboards that answer critical operational questions.

The datasets were then integrated into a relational star schema model in Power BI to support efficient reporting, reusable DAX calculations, and cross-functional analysis across procurement, inventory management, supplier performance, and pharmaceutical wastage.


## Data Cleaning

Before building the data model and dashboards, our team performed a series of data quality checks to ensure the dataset was accurate, consistent, and suitable for analysis. This process focused on improving data reliability across hospitals, medicines, suppliers, deliveries, and inventory records.

| **Cleaning Activity** | **Purpose** |
|------------------------|-------------|
| Validated row counts across all source tables | Ensured data completeness before analysis |
| Standardized State and LGA naming conventions | Removed inconsistencies caused by different text formats |
| Reviewed Hospital Type and Ownership values | Eliminated duplicate and inconsistent categories |
| Verified medicine names and strength information | Improved consistency in medicine records |
| Checked Unit Cost values | Identified invalid, blank, or negative values |
| Standardized supplier phone numbers | Ensured consistent contact information formatting |
| Validated supplier email addresses | Corrected malformed and inconsistent email records |
| Reviewed missing Contact Person values | Identified incomplete supplier records |
| Converted date fields to proper Date format | Enabled accurate time-based analysis and reporting |
| Validated inventory calculations | Verified **Opening Stock + Quantity Received − Quantity Dispensed − Quantity Expired** to identify discrepancies |
| Checked for negative inventory balances | Ensured stock quantities reflected realistic values |
| Validated delivery timelines | Flagged records where **Actual Delivery Date** occurred before the **Expected Delivery Date** |
| Documented all cleaning activities | Maintained a clear methodology for collaboration and presentation |

---

### Outcome

After the cleaning process, the dataset was consistent, reliable, and ready for data modeling, DAX calculations, and dashboard development. These validation steps improved the accuracy of inventory analysis, supplier performance evaluation, procurement monitoring, and pharmaceutical wastage reporting.


### Relational Star Schema Data Model
Relational star schema developed by our team to support healthcare supply chain analytics.

<img width="677" height="397" alt="image" src="https://github.com/user-attachments/assets/98bfe461-3b21-4262-a4c1-b9bb362726c9" />


The model connects transactional fact tables with descriptive dimension tables, enabling efficient filtering, improved report performance, and reusable DAX calculations. It also supports time intelligence, cross-functional analysis, and consistent reporting across inventory management, procurement, supplier performance, and pharmaceutical wastage.



## Data Model Summary

| **Table** | **Table Type** | **Purpose** | **Key Fields** |
|------------|----------------|-------------|----------------|
| **Inventory** | Fact Table | Stores medicine inventory movements, including opening stock, quantities received, dispensed, expired, and closing stock across hospitals. | InventoryID, HospitalID, MedicineID, QuantityReceived, QuantityDispensed, QuantityExpired, ClosingStock |
| **Deliveries** | Fact Table | Records medicine deliveries, enabling supplier performance analysis by comparing expected and actual delivery dates. | DeliveryID, SupplierID, HospitalID, DeliveryDate, ExpectedDeliveryDate, ActualDeliveryDate, QuantityDelivered |
| **Hospitals** | Dimension Table | Contains descriptive information about hospitals used for operational and capacity analysis. | HospitalID, HospitalName, HospitalType, State, BedCapacity, NumberOfDoctors, NumberOfPharmacists |
| **Medicines** | Dimension Table | Stores medicine attributes such as category, dosage form, storage requirements, and unit cost. | MedicineID, MedicineName, Category, DosageForm, StorageType, ShelfLifeMonths, UnitCost |
| **Suppliers** | Dimension Table | Contains supplier information used to evaluate delivery performance and procurement efficiency. | SupplierID, SupplierName, State, ContactPerson |
| **Date Table** | Dimension Table | Provides calendar attributes to support time intelligence, trend analysis, and year-over-year reporting. | Date, Day, Month, Quarter, Year |
| **Measures_DAX** | Measure Table | Contains reusable DAX measures used to calculate KPIs, business metrics, and analytical insights across the dashboards. | Average Delivery Delay, Supplier Delay %, Financial Wastage, Reorder Level, Stock Shortage Flag |


## DAX Measures & Business Logic

Our team developed reusable DAX measures to transform the healthcare logistics data into decision-ready KPIs across inventory, supplier performance, hospital operations, and pharmaceutical wastage.

### Basic KPIs

| **Measure** | **Purpose** |
|---|---|
| **Total Inventory Value** | Measures the monetary value of medicine inventory. |
| **Closing Stock** | Measures the quantity of medicine remaining in stock. |
| **Total Quantity Received** | Measures the quantity of medicines received. |
| **Total Quantity Dispensed** | Measures the quantity of medicines dispensed. |
| **Total Deliveries** | Measures the total number of deliveries recorded. |

### Analytical KPIs

| **Measure** | **Purpose** |
|---|---|
| **Supplier Delay %** | Measures the proportion of deliveries affected by delays. |
| **On-Time Delivery %** | Measures supplier delivery reliability. |
| **Average Delivery Delay (Days)** | Measures the average delivery delay. |
| **Expired Rate %** | Measures the proportion of medicine inventory that expired. |
| **% Hospitals Below Reorder Level** | Measures the proportion of hospitals operating below the required stock level. |

### Business Logic

| **Measure** | **Purpose** |
|---|---|
| **Stock Shortage Flag** | Identifies stock shortage conditions requiring attention. |
| **Low Stock Alert** | Highlights low-stock conditions. |
| **Expired Value (NGN)** | Quantifies the financial impact of pharmaceutical wastage. |
| **Reorder Level** | Supports identification of inventory requiring replenishment. |


## Dashboard Development

With the data cleaned, modeled, and supported by DAX measures, the next step was turning the analysis into something decision-makers could actually use.

Our team developed an interactive **Power BI solution** with five connected dashboard pages, each designed to answer a different part of the healthcare supply chain story:

- **Executive Overview** – Brings the most important supply chain indicators together, including inventory value, medicine availability, shortages, and pharmaceutical wastage.

- **Hospital Profile** – Provides context around hospital capacity, patient volume, clinical workforce, and medicine availability.

- **Supplier Performance** – Tracks delivery reliability, highlighting late, early, and on-time deliveries to help assess supplier performance.

- **Inventory Analysis** – Focuses on stock levels, medicine shortages, reorder requirements, and inventory movement over time.

- **Wastage Analysis** – Shows where pharmaceutical wastage is concentrated by examining expired medicines, wastage costs, medicine categories, and storage types.

Together, these pages allow users to move from a **high-level view of supply chain performance to the specific hospitals, medicines, suppliers, and inventory issues that require attention.**


## Dashboard Design Approach

The dashboards were designed with a focus on clarity, usability, and decision-making. We used consistent navigation, KPI cards, interactive filters, trend analysis, and visual alerts to help users quickly identify supply chain risks and areas requiring attention.

The dashboards allow users to explore the data by factors such as **time, hospital, medicine, supplier, and location**, enabling more detailed analysis beyond the headline KPIs.


## Dashboard Walkthrough

### Executive Overview

The Executive Overview provides a high-level view of the healthcare supply chain, bringing together inventory, wastage, stock availability, and operational indicators in one place.

A key finding is the **₦8.22bn total inventory value**, alongside **₦433m in expired medicine value** and a **4% expiry rate**, highlighting the scale of inventory being managed and the financial impact associated with medicine expiry.

The dashboard also highlights **73 low-stock alerts**, while **13 hospitals are currently below their medicine reorder level**, indicating areas where procurement and inventory teams may need to prioritize attention.

The inventory trend shows that quantities received generally remained above quantities dispensed across the period, with fluctuations over time. This provides visibility into inventory inflows relative to medicine utilization.


<img width="1260" height="720" alt="image" src="https://github.com/user-attachments/assets/18eb826a-53b7-41d5-893f-559b2cf1abbf" />



### Supplier Performance

The Supplier Performance dashboard evaluates delivery reliability across 2,000 recorded deliveries. **69% of deliveries were on time, while 31% experienced delays**, with an average delay of 2 days. Although 46% of deliveries arrived early, the delay rate highlights an opportunity to improve supplier reliability and delivery planning.


<img width="588" height="330" alt="image" src="https://github.com/user-attachments/assets/82ce7e2e-7c52-4abc-8525-f64f4a4c22fe" />


### Hospital Profile

The Hospital Profile dashboard provides an overview of hospital capacity, workforce, patient volume, and medicine availability across **56 facilities**.

The hospitals collectively support approximately **13M annual patients** with a total capacity of **33K beds**. However, **94.4% of hospitals are below the medicine reorder level**, highlighting a significant inventory replenishment challenge despite the available clinical workforce and hospital capacity.

The workforce analysis provides additional context by showing the distribution of doctors and pharmacists across hospitals, helping decision-makers understand hospital capacity alongside medicine availability.

<img width="1303" height="735" alt="image" src="https://github.com/user-attachments/assets/4eb65ed0-8a3e-4aa0-8951-b15f19be996b" />


### Inventory Analysis

Medicine availability emerged as one of the biggest concerns in the analysis. **94.4% of hospitals have medicines below their reorder level**, showing that stock replenishment is a widespread issue rather than one affecting only a few facilities.

The analysis also identified **Vitamin Suspension 120mg as the medicine with the highest shortage**, helping highlight where procurement attention may be required most urgently.

Beyond identifying shortages, the dashboard tracks monthly stock movements, medicine categories, and medicines requiring reorder, allowing users to move from a high-level shortage signal to the specific medicines and hospitals that require attention.

<img width="587" height="329" alt="image" src="https://github.com/user-attachments/assets/beaf3d8c-e3ac-4250-b0de-32b453f27da5" />


### Wastage Analysis

Medicine expiry created a significant financial impact, with *₦433M in pharmaceutical wastage costs** and an overall **4% expiry rate**.

The analysis shows that wastage was not evenly distributed. **Ambient-stored medicines accounted for approximately ₦292.27M of the wastage cost**, substantially higher than refrigerated (**₦77.28M**) and frozen medicines (**₦63.55M**).

At category level, **Vitamins recorded the highest quantity of expired medicines at 26K units**, followed by Antibiotics at 24K units. These findings help identify where wastage is concentrated and where inventory planning, storage practices, and expiry management may require greater attention.

<img width="590" height="330" alt="image" src="https://github.com/user-attachments/assets/e33b77ea-61f8-4d46-bb24-6006dc22595d" />


## Key Insights

The analysis revealed several important patterns across inventory availability, pharmaceutical wastage, and supplier performance that require management attention.

### 1. Medicine Availability Remains a Major Concern

A high proportion of hospitals had medicines below their reorder levels, indicating widespread replenishment pressure and the need for closer inventory monitoring.

### 2. Pharmaceutical Expiry Has a Significant Financial Impact

Expired medicines accounted for approximately **₦433M in wastage**, highlighting the financial impact of medicine expiry and the importance of stronger inventory and expiry management.

### 3. Wastage Is Concentrated in Specific Areas

Ambient-stored medicines accounted for approximately **₦292.27M of total wastage cost**, while **Vitamins recorded the highest expired quantity at 26K units**. This highlights specific areas that require further investigation.

### 4. Supplier Reliability Presents an Opportunity for Improvement

While **69% of deliveries met or beat their expected delivery date**, **31% were delivered late**, with an average delay of **2 days**. This indicates an opportunity to strengthen supplier performance monitoring and delivery planning.

### 5. Medicine Shortages Are Not Evenly Distributed

**Vitamin Suspension 120mg recorded the highest shortage**, helping procurement teams identify where replenishment attention may be required most urgently.


## Business Recommendations

The analysis shows that the challenge is not simply having enough inventory. The bigger opportunity is ensuring that the right medicines are available at the right hospitals, while reducing expiry losses and improving supplier reliability.

### 1. Prioritize Replenishment Where the Risk Is Highest

With a high proportion of hospitals having medicines below reorder level, procurement teams should not treat every replenishment request equally. Hospitals and medicines with the most critical shortages should be identified first, with **Vitamin Suspension 120mg** receiving particular attention based on the analysis.

### 2. Investigate the Drivers of Pharmaceutical Wastage

The **₦433M in expired medicine value** represents a significant financial loss. Since approximately **₦292.27M of wastage was associated with ambient-stored medicines**, management should investigate whether the losses are being driven by overstocking, demand forecasting, storage practices, or slow-moving inventory before deciding on corrective actions.

### 3. Strengthen Expiry Monitoring for High-Risk Medicines

With **Vitamins recording the highest expired quantity**, inventory teams should closely monitor medicines with higher expiry exposure. Earlier identification of approaching expiry dates could support stock redistribution, improved purchasing decisions, and better inventory rotation before medicines become unusable.

### 4. Focus Supplier Management on Late Deliveries

Although **69% of deliveries met or beat their expected delivery date, 31% were late**. Procurement teams should use supplier performance data to identify suppliers with recurring delays, understand the reasons behind those delays, and consider delivery reliability alongside cost when making future procurement decisions.

### 5. Use the Dashboard as an Early-Warning Tool

Rather than waiting for shortages or wastage to become visible operational problems, decision-makers can use the dashboard to regularly monitor **reorder levels, stock shortages, expiry exposure, and supplier delays**. This allows potential risks to be identified earlier and supports more proactive procurement and inventory decisions.

## Business Impact & Value

The value of this solution goes beyond visualizing healthcare logistics data. It brings inventory, supplier, hospital, and wastage information together in one place, giving decision-makers a clearer view of where attention is needed.

By using the dashboard, healthcare administrators and procurement teams can:

- **Identify shortage risks earlier** by monitoring medicines and hospitals approaching or falling below reorder levels.
- **Prioritize procurement decisions** by focusing replenishment efforts on medicines and facilities with the greatest need.
- **Reduce avoidable wastage** by identifying where medicine expiry and its financial impact are concentrated.
- **Monitor supplier reliability** and identify recurring delivery delays that could affect medicine availability.
- **Move from reactive to proactive decision-making** by using alerts, trends, and performance indicators to identify potential issues before they become more serious.

Ultimately, the solution turns fragmented healthcare logistics data into actionable intelligence, helping decision-makers answer three important questions:

**Where is the problem? → What needs attention first? → What action should we take?**


## Tools & Technologies

- **Power BI** – Dashboard development, data visualization, interactive reporting, and insight communication.
- **Power Query** – Data cleaning, transformation, and preparation.
- **DAX** – KPI development, analytical measures, and business logic.
- **PowerPoint** – Report layout design, dashboard backgrounds, and visual structure.
- **Data Modeling** – Star schema design and relationships between fact and dimension tables.
- **GitHub** – Project documentation and portfolio presentation.


## My Contribution & Team Collaboration

This was a collaborative team project from start to finish. We worked together to understand the healthcare supply chain challenge, explore the data, define the key business questions, and decide on the insights that would be most valuable to decision-makers.

Once we had agreed on the direction of the solution, we divided responsibilities based on our individual strengths while continuing to share ideas, review progress, and make decisions together.

My contribution focused mainly on **Power BI report development and dashboard design**. I worked on translating our analysis into clear and interactive reports, structuring the visual storytelling, and ensuring that the insights were presented in a way that was easy for the audience to understand and act on.

The experience showed me that strong BI solutions are not built by tools alone. They come from **collaborative thinking, combining different strengths, and keeping the business problem at the centre of the analysis.**


## Key Learning & Reflection

I wasn't expecting to work on a healthcare project. When my team randomly picked our hackathon challenge, I had been hoping for something closer to **business, SaaS, or fintech**, an industry I felt more familiar with.

But that became one of the most valuable parts of the experience. I learned that Business Intelligence is not about already knowing the industry; it is about asking the right questions, understanding the data, and connecting the analysis back to real business problems.

Working with healthcare supply chain data pushed me to think beyond simply building dashboards. I had to understand what medicine shortages, supplier delays, reorder levels, and pharmaceutical wastage actually meant for the people making decisions.

By the end of the hackathon, the challenge I wasn't initially expecting became one of the projects I learned the most from. It strengthened my confidence that, even when the industry is unfamiliar, I can learn the business context, work collaboratively, and use data to turn a complex problem into a clear story for decision-makers.



