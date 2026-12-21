# Life Care Analytics: Healthcare Performance Dashboard

An interactive **Power BI** dashboard that tracks the performance of a multi-branch hospital chain (LifeCare). It turns about 7,000 patient visit records from 2025–2026 into insights on visits, revenue, waiting time, clinical outcomes and insurance claims.

---

## Project Overview

Hospital management needs one place to see how each branch, department and doctor is performing. In raw form, the visit, billing and outcome records are hard to compare. This project converts them into a clean data model and a five-page interactive dashboard.

**Questions the dashboard answers**
- How many patients are being treated, and how are visits and revenue trending month by month?
- Which branches and departments have the longest waiting times?
- What are the most common diagnoses, and what are the treatment outcomes?
- How much of the billed amount has been collected, and how much is still outstanding?
- Which branches and doctors have the highest volume and patient satisfaction?

## Objectives

- Build a clean star-schema data model from the raw visit data
- Create DAX measures for the key hospital KPIs
- Design a clear, easy-to-navigate dashboard for management
- Add interactivity so users can explore the data by year, visit type, branch and more

---

## Dataset

- About **7,000 patient visits** across **6 branches** and **144 doctors**, from 2025 to 2026
- Branches: LifeCare Hyderabad, Bengaluru, Chennai, Mumbai, Delhi and Pune
- Each visit records the branch, doctor, diagnosis, treatment cost, payment status, insurance and claim status, bed type, length of stay, treatment outcome, satisfaction, wait time and consultation time

## Tech Stack

- **Power BI Desktop**: report and dashboard design
- **Power Query**: data cleaning and transformation
- **DAX**: measures and the calculated Date table
- **Data modelling**: star schema with one-to-many relationships

---

## Data Model

The model is a **star schema**:

- **Fact_Visits**: one row per patient visit
- **Dim_Branch**: hospital branch, city and state
- **Dim_Doctor**: doctor ID, name, department and years of experience
- **Date_Table**: calendar table created with DAX (year, quarter, month, weekday)
- **_measures**: a dedicated table that holds all DAX measures

The dimension tables connect to Fact_Visits with one-to-many relationships, so every slicer filters every visual.

## Key Measures (DAX)

Total Visits, Unique Patients, Total Billed (INR), Amount Collected (INR), Outstanding Balance (INR), Approved Insurance Claims (INR), Patient Payable (INR), Collection Rate %, Avg Wait Time (Min), Avg Consultation (Min), Avg LOS (Inpatient Days), Avg Satisfaction, Readmission Rate %, Follow-Up Rate %, Positive Outcome %, Emergency Share %.

---

## Dashboard Pages

| Page | What it shows |
|------|---------------|
| **Executive Overview** | KPI cards (visits, unique patients, total billed, wait time, satisfaction, readmission rate), monthly visits and revenue trend, visits by branch, visit type mix, top 5 departments |
| **Operations & Capacity** | Average wait time by branch and weekday, wait vs. consultation time by department, bed type utilisation, doctor experience vs. consultation time |
| **Clinical Outcomes** | Top 10 diagnoses, treatment outcomes by department, visits by age group and gender, satisfaction by visit type, readmission, follow-up and positive outcome rates |
| **Financial & Claims** | Billed vs. collected, payment status by branch, claim status by insurance type, top 5 costliest diagnoses, outstanding balance |
| **Branch & Doctor Leaderboard** | Branch comparison table and a doctor volume vs. satisfaction chart |
| **Branch & Doctor Deep-Dive** (drill-through) | Visit-level patient records for a selected branch, department and doctor |
| **TT_Summary** (tooltip) | Hover summary with visits, wait time, readmission rate and monthly trend |

## Interactive Features

- Slicers for year, visit type (Day Care, Emergency, Inpatient, OPD), branch, department, gender, age group and insurance type
- Drill-through from the leaderboard to visit-level patient records
- Custom tooltip page
- Bookmarks with a reset-filters button
- Page navigator to move between pages

---

## Key Insights

- **Overall:** about 7,000 visits, an average wait of 33.96 minutes, a readmission rate of 1.83% and an average satisfaction of 4.03
- **Visit mix:** OPD makes up about 61% of all visits, and General Medicine is the busiest department
- **Branches:** LifeCare Hyderabad has the highest visit volume
- **2026 operations:** average wait time is 34.31 minutes, and emergencies are 9.43% of visits
- **2026 clinical:** the positive outcome rate is 62.49%, and Hypertension is the most common diagnosis
- **2026 finance:** ₹116.55M billed, ₹51.80M collected and ₹8.32M outstanding; Lung Cancer is the costliest diagnosis
- **2026 leaderboard:** LifeCare Mumbai has the lowest satisfaction (3.91) and the longest wait (37.95 minutes)

---

## How to Open the Project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Download `LifeCare_Analytics_HealthCare_Performance_Dashboard.pbix` from this repository.
3. Open the file in Power BI Desktop and use the page tabs or the navigator to explore.

No environment variables or database setup are needed, because the data is loaded inside the file.

## Repository Contents

- `README.md`: project documentation
- `LifeCare_Analytics_HealthCare_Performance_Dashboard.pbix`: the Power BI dashboard
- `LifeCare_Dashboard_Presentation.pptx`: project presentation
- `screenshots/`: images of each dashboard page

## Screenshots

Add your screenshots to the `screenshots/` folder and link them like this:

![Executive Overview](screenshots/executive_overview.png)
![Operations and Capacity](screenshots/operations_capacity.png)
![Clinical Outcomes](screenshots/clinical_outcomes.png)
![Financial and Claims](screenshots/financial_claims.png)
![Branch and Doctor Leaderboard](screenshots/leaderboard.png)

## Team Demo Video

[Add your video link here]

---

## Challenges and Learnings

- Cleaning the data and setting the correct data types
- Building the right relationships so that every slicer filters all visuals
- Writing DAX measures such as readmission rate and collection rate, and checking them against the source data
- Designing a clean layout for many KPIs across five pages
- Setting up drill-through, bookmarks and a custom tooltip

**What I learned:** star-schema data modelling, DAX measures and a Date table, dashboard design and storytelling, and interactive Power BI features.

## Future Improvements

- Publish to Power BI Service with scheduled data refresh
- Add row-level security by branch
- Add forecasting for visits and revenue

---

## Team Contributions

- **[shankar oleti]**: Power BI Developer & Data Analyst. Built the data model, wrote the DAX measures, designed the five report pages and the interactive features (slicers, drill-through, tooltip, bookmarks), and prepared the documentation and presentation.
- **[k.johnson, if any]**: [what they did]

## Author

[shankar oleti]
GitHub: [shankaroleti77-png](https://github.com/shankaroleti77-png)
