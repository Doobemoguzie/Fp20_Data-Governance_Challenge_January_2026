# Enterprise Data Governance Dashboard

## Project Overview

This project presents an analytical dashboard designed to provide **enterprise-wide and domain-level visibility into data governance health**. The dashboard focuses on three core governance dimensions:

- Data Quality  
- Compliance Risk  
- Regulatory Exposure  

The analysis is driven by **field-level governance metadata.**

The dashboard is intentionally designed to support **risk discovery, prioritization, and investigation**. It does **not** declare compliance outcomes. Instead, it helps users identify where governance risk is concentrated and drill into the specific **data fields, systems, and ownership roles** contributing to that exposure.

---

## Dataset Description

The dataset represents a **field-level data governance inventory** spanning multiple business domains and source systems. Each record corresponds to an individual data field enriched with governance-related attributes and evaluative scores.

### Key Characteristics

- **Granularity:** One record per data field  
- **Scope:** Enterprise-wide, across multiple business domains  
- **Data Type:** Evaluative governance metadata 

### Core Attributes

- Data Quality Score  
- Compliance Risk Score  
- Compliance Status  
- Critical Data Element (CDE) indicator  
- Estimated regulatory fine exposure  
- Ownership roles (Data Owner)

All scores are assumed to be **standardized and comparable across domains**.

---

## Dashboard Objectives

The dashboard was designed to:

- Provide enterprise-wide visibility into data quality, compliance risk, and regulatory exposure  
- Identify business domains driving high-risk fields with open governance issues  
- Highlight the distribution and concentration of critical and high-risk data fields  
- Enable drill-through analysis from enterprise patterns to field-level accountability  
- Support governance prioritization without overstating compliance conclusions  

---

## Dashboard Structure

The dashboard consists of **two purpose-driven pages**, each answering a distinct analytical question.

---

### Page 1 — Enterprise Governance Overview

**Analytical Focus:**  
*What is happening across the enterprise?*

This page surfaces **enterprise-level governance patterns** and areas requiring attention. It is designed for **comparison and prioritization**, not detailed investigation.

#### Key Visuals

- Scatter plot mapping source system by **Data Quality Score vs. Compliance Risk Score**
- Column chart showing **high-risk fields with open issues by business domain**
- Column chart comparing **total data fields by business domain**, segmented by **Critical Data Element status**
- Enterprise-level KPIs summarizing governance conditions

Beneath selected KPIs, **subtle status indicators** signal whether values fall within *monitor*, *warning*, or *elevated* ranges. These indicators are **directional only** and do not replace analysis.

All visual subtitles on this page are **instructional**, explaining *how to read* the visuals rather than interpreting results.

---

### Page 2 — Business Domain Drill-Through

**Analytical Focus:**  
*Where exactly is governance risk occurring within a domain, and what is driving it?*

This page is accessed **exclusively through drill-through interactions** from Page 1, reinforcing a deliberate **top-down analytical flow**.

#### Key Elements

- Compliance risk score distribution within the selected domain  
- Concentration of high-risk fields by source system  
- Domain details table exposing:
  - Field-level risk and exposure  
  - Suggested actions  
  - Ownership accountability  

This page emphasizes **investigation and traceability** over summarization.

---

## Key Metrics and Logic

- **Data Quality Score**  
  Represents the assessed quality of individual data fields.

- **Compliance Risk Score**  
  Represents the relative compliance and regulatory risk associated with a data field.

- **High-Risk Fields with Open Issues**  
  Identifies data fields exceeding defined risk thresholds and associated with unresolved governance issues.

- **Critical Data Element (CDE)**  
  Flags data fields that are business- or regulation-critical; this does **not inherently imply high risk**.

- **Estimated Fine**  
  Represents **indicative regulatory exposure**, not an actual penalty.

- **Suggested Action**  
  A derived, rule-based indicator (e.g., *improve data quality*, *monitor*, *fix compliance controls*) included to support prioritization. It is **informational**, not a workflow directive.

All percentage-based measures are **context-aware**, respecting filters and drill-through selections to avoid misleading interpretations.

---

## Design and UX Considerations

- Restricted color palette to maintain analytical clarity and avoid overstating risk  
- KPI status indicators are **subtle and supplementary**  
- Subtitles are instructional and exploratory, not interpretive  
- Drill-through enforces a clear separation between overview and investigation  
- The domain details table serves as the **primary accountability and validation layer**  
- Decorative elements, traffic-light iconography, and prescriptive conclusions were intentionally avoided  

---

## How to Use the Dashboard

1. Start on **Page 1** to identify enterprise-level governance patterns  
2. Compare business domains to locate areas with high-risk fields and open issues  
3. Drill into a specific domain for focused analysis  
4. Use the domain details table to identify affected data fields, systems, ownership, and suggested actions  

---

## Assumptions and Limitations

- Governance scores are assumed to be standardized and comparable  
- Risk thresholds are **indicative**, not regulatory determinations  
- The dataset represents a **point-in-time snapshot**  
- The dashboard supports **analysis and prioritization**, not compliance certification  

---

## Screenshots

### Enterprise Governance Overview (Page 1)

 ![GOvernance Overview](/Governance%20Overview.PNG)

### Business Domain Drill-Through (Page 2)

![Domain Details](/Domain%20Details.PNG)

Screenshots should demonstrate **analytical flow and drill-through behavior**, not every visual state.

---

## Tools Used

- Microsoft Power BI  
- DAX  

---

## Power BI Report Access

* [Click to download Power BI file](/Power%20BI%20Representation.pbix)

---

## Author

**Doobem**  
Data Analyst  

- LinkedIn: [@doobemoguzie](https://www.linkedin.com/in/prosper-oguzie-54a706336) 
- GitHub: [@Doobemoguzie](https://github.com/Doobemoguzie)
- Contact: [Prosperoguzie379@gmail.com](prosperoguzie379@gmail.com)