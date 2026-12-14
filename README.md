# 🛡️ Cyber Attack & Trend Analysis

An end-to-end data analytics project that explores global cyber-attack patterns (2015–2021) across countries, industries, attack types and defense mechanisms. Data is cleaned and explored with **Python (NumPy, pandas)**, queried with **SQL**, and presented in an interactive **Power BI** dashboard.

![Dashboard Overview](images/dashboard_overview.png)

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Tech Stack](#-tech-stack)
4. [Dataset](#-dataset)
5. [Project Workflow](#-project-workflow)
6. [Dashboard Features](#-dashboard-features)
7. [Key Insights](#-key-insights)
8. [Dashboard Screenshots](#-dashboard-screenshots)
9. [Repository Structure](#-repository-structure)
10. [How to Run](#-how-to-run)
11. [Future Improvements](#-future-improvements)
12. [Author](#-author)

---

## 📖 Project Overview

Cyber attacks cause large financial losses and affect billions of users. This project turns raw incident data into a decision-ready dashboard so security teams and analysts can quickly see **where**, **how** and **against whom** attacks happen, and **which defenses** are used most often.

**Goals**
- Clean and standardize the raw incident data.
- Calculate KPIs for loss, affected users, attack volume and resolution time.
- Compare countries, industries, attack types and defense mechanisms.
- Deliver an interactive dashboard with slicers for self-service exploration.

---

## ❓ Business Questions

- What is the total financial loss, number of affected users and attack count?
- Which countries and industries suffer the highest losses?
- Which attack types are most frequent (Phishing, Ransomware, DDoS, Malware, SQL Injection, Man-in-the-Middle)?
- How do average financial losses trend by year and industry?
- Which defense mechanisms are used most often against attacks?
- How long does it take, on average, to resolve an incident?

---

## 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| **Python – NumPy** | Numerical operations, outlier handling, aggregations |
| **Python – pandas** | Data cleaning, transformation, EDA, export of the clean dataset |
| **SQL** | Aggregation queries, KPI validation, ranking and trend analysis |
| **Power BI** | Data modelling, DAX measures, interactive dashboard |

---

## 🗂️ Dataset

Each row represents one cyber-attack incident. The dashboard uses the following fields:

| Column | Description |
|--------|-------------|
| `Attack_ID` | Unique incident identifier |
| `Country` | Country where the attack occurred |
| `Year` | Year of the incident |
| `Attack_Type` | Phishing, Ransomware, DDoS, Malware, SQL Injection, Man-in-the-Middle |
| `Target_Industry` | Banking, Business, Education, Government, Healthcare, IT, Retail |
| `Attack_Source` | Origin of the attack (e.g. Hacker Group) |
| `Defense_Mechanism_Used` | Antivirus, Firewall, VPN, Encryption, AI-based Detection |
| `Financial_Loss` | Loss caused by the incident |
| `Affected_Users` | Number of users impacted |
| `Resolution_Time` | Time taken to resolve the incident |

> Update this table to match your source file's exact column names and add the dataset source/link here.

---

## 🔄 Project Workflow

```
Raw Data ──► Python (NumPy + pandas) ──► SQL Analysis ──► Power BI ──► Insights
             cleaning & EDA              KPI queries       dashboard
```

### 1️⃣ Data Cleaning & EDA – Python (NumPy, pandas)

```python
import numpy as np
import pandas as pd

df = pd.read_csv("data/cyber_attacks_raw.csv")

# Standardize column names
df.columns = df.columns.str.strip().str.replace(" ", "_")

# Remove duplicates and handle missing values
df = df.drop_duplicates(subset="Attack_ID")
df["Financial_Loss"] = df["Financial_Loss"].fillna(df["Financial_Loss"].median())

# Fix label typos (e.g. "Bussines" -> "Business") if present in the source
df["Target_Industry"] = df["Target_Industry"].replace({"Bussines": "Business"})

# Type conversion
df["Year"] = df["Year"].astype(int)

# Outlier check using the IQR rule (NumPy)
q1, q3 = np.percentile(df["Financial_Loss"], [25, 75])
iqr = q3 - q1
df["Is_Outlier"] = ~df["Financial_Loss"].between(q1 - 1.5 * iqr, q3 + 1.5 * iqr)

# Quick KPIs
print("Total loss:", df["Financial_Loss"].sum())
print("Total attacks:", df["Attack_ID"].nunique())
print("Avg resolution time:", round(df["Resolution_Time"].mean(), 2))

# Pivot used for the Year x Industry matrix in the dashboard
pivot = df.pivot_table(index="Year", columns="Target_Industry",
                       values="Financial_Loss", aggfunc="mean", margins=True)

df.to_csv("data/cyber_attacks_clean.csv", index=False)
```

### 2️⃣ Analysis – SQL

```sql
-- Overall KPIs
SELECT SUM(financial_loss)       AS total_loss,
       SUM(affected_users)       AS total_affected_users,
       COUNT(DISTINCT attack_id) AS total_attacks,
       ROUND(AVG(resolution_time), 2) AS avg_resolve_time
FROM cyber_attacks;

-- Total loss by country (ranked)
SELECT country, SUM(financial_loss) AS total_loss,
       RANK() OVER (ORDER BY SUM(financial_loss) DESC) AS loss_rank
FROM cyber_attacks
GROUP BY country;

-- Attacks by type
SELECT attack_type, COUNT(*) AS attacks
FROM cyber_attacks
GROUP BY attack_type
ORDER BY attacks DESC;

-- Average financial loss by year and industry
SELECT year, target_industry, ROUND(AVG(financial_loss), 2) AS avg_loss
FROM cyber_attacks
GROUP BY year, target_industry
ORDER BY year, target_industry;

-- Defense mechanism usage
SELECT defense_mechanism_used, COUNT(*) AS attacks
FROM cyber_attacks
GROUP BY defense_mechanism_used
ORDER BY attacks DESC;
```

### 3️⃣ Visualization – Power BI

- Imported the cleaned dataset and built the data model.
- Created DAX measures for the KPI cards and a **measure-switch** (field parameter / bookmarks) for the bottom tabs.
- Added slicers and cross-filtering between all visuals.

```DAX
Total Losses        = SUM(cyber_attacks[Financial_Loss])
Total Affected User = SUM(cyber_attacks[Affected_Users])
Total Attacks       = DISTINCTCOUNT(cyber_attacks[Attack_ID])
Avg Resolve Time    = AVERAGE(cyber_attacks[Resolution_Time])
Avg Financial Loss  = AVERAGE(cyber_attacks[Financial_Loss])
```

---

## 📊 Dashboard Features

- **KPI cards:** Total Effected Loss, Total Effected User, Total Attack, Avg Resolve Time
- **Total losses by Country** (bar chart)
- **Count of Attack_ID by Attack Type** (donut chart)
- **Total losses by Target Industry** (bar chart)
- **Total Attacks by Defense Mechanism Used** (column chart)
- **Year × Industry matrix** with conditional formatting
- **Slicers:** Country, Year, Target Industry, Attack Source, Attack Type
- **Metric toggle tabs:** Average Financial Loss · Average Effected User · Total losses · Total Attacks
- **Clear-filters button** to reset the report

---

## 💡 Key Insights

*(Based on the unfiltered dashboard view)*

- **Overall scale:** about **386.17K** in total losses, **~2bn** affected users and roughly **5K** attacks, with an average resolve time of **~70**.
- **Top countries by loss:** the **USA (62K)**, **Germany (60K)** and **Brazil (55K)** lead, while China (13K) and Japan (19K) record the lowest.
- **Industries:** **IT** has the highest total loss (59K), but Healthcare, Retail, Government and Business are close at ~56K. Education is the lowest (50K), so losses are spread fairly evenly across sectors.
- **Attack types:** the six attack types are close in volume (~758 to 835 each), so no single type dominates.
- **Defenses:** **Antivirus (983)** and **Firewall (968)** are the most common defenses, with AI-based Detection the least used (930), though the gap is small.
- **Trend:** average financial loss per incident stays in a narrow band over the years (**~70–81**), with the overall average at **80.79**.
- **Drill-down example:** filtering Australia + Business + Hacker Group + Malware gives only 6 attacks (total loss 956.71, avg resolve time 141), which shows how slicers reveal niche patterns.

---

## 🖼️ Dashboard Screenshots

| Overall View | Filtered: Australia / Malware |
|:---:|:---:|
| ![Overall](images/01_overall_view.png) | ![Australia](images/02_australia_malware_filter.png) |

| Multi-Country: Avg Affected User | Filtered: Years 2016–2018 |
|:---:|:---:|
| ![Multi](images/03_multi_country_avg_user.png) | ![Years](images/04_filtered_2016_2018.png) |

---

## 📁 Repository Structure

```
cyber-attack-trend-analysis/
├── data/
│   ├── cyber_attacks_raw.csv
│   └── cyber_attacks_clean.csv
├── notebooks/
│   └── data_cleaning_eda.ipynb
├── sql/
│   └── analysis_queries.sql
├── powerbi/
│   └── Cyber_Attack_Trend_Analysis.pbix
├── images/
│   ├── dashboard_overview.png
│   ├── 01_overall_view.png
│   ├── 02_australia_malware_filter.png
│   ├── 03_multi_country_avg_user.png
│   └── 04_filtered_2016_2018.png
└── README.md
```

---

## ▶️ How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/cyber-attack-trend-analysis.git
   cd cyber-attack-trend-analysis
   ```
2. **Install Python dependencies**
   ```bash
   pip install numpy pandas jupyter
   ```
3. **Run the cleaning notebook** in `notebooks/` to generate `cyber_attacks_clean.csv`.
4. **Load the clean data into your SQL database** and run the queries in `sql/analysis_queries.sql`.
5. **Open the `.pbix` file** in Power BI Desktop, refresh the data source path and explore the slicers.

---

## 🚀 Future Improvements

- Add forecasting for attack volume and loss trends.
- Build a risk score per country and industry.
- Automate the pipeline with scheduled refresh in Power BI Service.
- Add attack-source analysis and a geographic map visual.

---

## 👤 Author

**Your Name**
📧 your.email@example.com · 🔗 [LinkedIn](https://linkedin.com/in/your-profile) · 💻 [GitHub](https://github.com/your-username)

⭐ If you found this project useful, consider giving it a star!
