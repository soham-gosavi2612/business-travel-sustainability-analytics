# Business Travel Sustainability Analytics

An end-to-end sustainability analytics project that combines **Celonis Process Mining**, **Machine Learning**, and **Business Intelligence** to analyze corporate travel data, identify operational inefficiencies, benchmark carbon emissions, and predict high-carbon business trips.

This project was developed as part of the **Summer Analytics 2026 Capstone**, where the objective was to leverage process intelligence and predictive analytics to support sustainable business travel decisions.

---

## Project Overview

Business travel is a major contributor to an organization's Scope 3 carbon emissions. While companies often monitor travel expenses, understanding **how travel processes impact emissions, costs, and policy compliance** requires process mining and data-driven analysis.

This project integrates:

- **Celonis EMS** for Process Mining and Interactive Dashboarding
- **Python** for Data Cleaning, Feature Engineering, and Machine Learning
- **IBM Qiskit** for Quantum Machine Learning experimentation
- **Jupyter Notebook** for model development and evaluation

The result is a complete sustainability analytics solution that provides both descriptive and predictive insights into corporate travel.

---

## Objectives

- Analyze end-to-end business travel processes
- Discover process bottlenecks and process variants
- Benchmark carbon emissions across transport modes and business units
- Identify high-carbon and out-of-policy trips
- Build interactive dashboards using Celonis
- Predict High Carbon Trips using Machine Learning
- Provide actionable sustainability recommendations

---

# Repository Structure

```
business-travel-sustainability-analytics/

│
├── README.md
│
├── notebooks/
│   └── Business_Travel_ML.ipynb
│
├── presentation/
│   ├── Sustainability_Presentation.pdf
│   └── Sustainability_Presentation.pptx
│
├── dashboard/
│   ├── Emissions_Overview.png
│   ├── Benchmarking.png
│   ├── Emission_Drilldown.png
│   ├── Process_Explorer.png
│   └── Variant_Explorer.png
│
└── images/
```

---

# Technologies Used

| Category | Tools |
|-----------|-------|
| Process Mining | Celonis EMS |
| Machine Learning | Python |
| Quantum Machine Learning | IBM Qiskit |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib |
| Notebook | Jupyter Notebook |

---

# Project Workflow

```
Business Travel Data
            │
            ▼
    Data Cleaning
            │
            ▼
 Feature Engineering
            │
            ▼
 Machine Learning Model
            │
            ▼
 High Carbon Trip Prediction
            │
            ▼
 Celonis Data Integration
            │
            ▼
 Process Mining
            │
            ▼
 Interactive Dashboards
            │
            ▼
 Business Recommendations
```

---

# Machine Learning

The notebook includes:

- Data preprocessing
- Missing value handling
- Feature engineering
- Model training
- Model evaluation
- High Carbon Trip prediction
- Submission generation

The Machine Learning model identifies trips that are likely to generate high carbon emissions, enabling proactive sustainability planning.

---

# Process Mining with Celonis

Celonis was used to transform raw event logs into meaningful business insights through process mining.

The platform enabled:

- Process Explorer for end-to-end travel workflow visualization
- Variant Explorer to identify multiple execution paths
- Bottleneck analysis using throughput times
- Policy compliance monitoring
- Interactive KPI dashboards
- Business unit benchmarking
- Carbon emission analysis

Unlike traditional dashboards, Celonis provides **process intelligence**, allowing travel workflows to be analyzed from event logs rather than only aggregated metrics. This made it possible to identify delays, process deviations, and operational inefficiencies that directly impact travel costs and sustainability.

---

# Dashboard Overview

The Celonis dashboard consists of three major analytical views:

## Emissions Overview

- Total CO₂ Emissions
- Total Travel Cost
- Average CO₂ per Trip
- Transport-wise Carbon Emissions
- Transport Cost Analysis

---

## Benchmarking

- Global Emission Map
- Business Unit Comparison
- CO₂ vs Travel Cost Analysis
- Business Unit Performance Table

---

## Emission Drilldown

- High Carbon Trips
- Out-of-Policy Trips
- Policy Compliance Rate
- High Carbon Rate
- Business Unit Analysis
- Purpose of Travel Analysis
- Detailed Trip-Level Insights

---

# Process Discovery

The project also includes:

- Process Explorer
- Variant Explorer

Key observations include:

- Multiple travel execution variants exist across the organization.
- Approval and confirmation stages contribute significantly to process delays.
- Rental vehicles, train journeys, trip extensions, and manager pre-approvals introduce additional workflow complexity.
- Standardizing these process variants can improve operational efficiency and sustainability.

---

# Key Insights

- Business Class flights contribute the highest carbon emissions.
- Sales and Marketing generate the largest share of travel emissions.
- Approximately 25% of trips are classified as High Carbon.
- Around 18% of trips violate company travel policy.
- Process mining revealed several bottlenecks within the travel approval workflow.
- Multiple process variants indicate opportunities for workflow standardization.

---

# Business Recommendations

- Promote rail travel wherever feasible.
- Encourage electric vehicle adoption for local transportation.
- Introduce carbon-aware travel approvals.
- Restrict Business Class travel to justified scenarios.
- Improve policy compliance through automated approval workflows.
- Continuously monitor sustainability KPIs using Celonis dashboards.

---

# Repository Contents

| Folder | Description |
|---------|-------------|
| notebooks | Machine Learning implementation |
| dashboard | Celonis dashboard screenshots |
| presentation | Final project presentation |
| images | Images used in the README |

---

# Future Improvements

- Real-time dashboard integration
- Automated sustainability recommendations
- Predictive carbon forecasting
- AI-assisted travel optimization
- Live process monitoring using Celonis

---

# Acknowledgements

This project was completed as part of the **Summer Analytics 2026 Capstone**.

It demonstrates how **Process Mining**, **Business Intelligence**, and **Machine Learning** can be combined to deliver actionable insights for sustainable business travel and data-driven decision-making.
