# 🛡️ ClaimGuard: Motor Insurance Claims & Fraud Intelligence

An end-to-end **Power BI solution** analysing **25,000 motor insurance claims** ($531.6M in claim amount) to monitor portfolio performance, track settlement speed and triage fraud indicators for management and the Special Investigations Unit (SIU).

## 🎯 Business Problem

When claim details sit in one large flat file, it is hard to see financial exposure, how long claims take, and which claims deserve a closer look. ClaimGuard helps users see where to look first. It does not prove or prevent fraud.

## 📊 Key Metrics

| Total Claims | Settled | Total Premium | Claim Amount | Claim-to-Premium | Fraud-Labelled | Avg. Settlement |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **25,000** | **20,313** (81.3%) | **$47.7M** | **$531.6M** | **11.14** | **2,000** (8.0%) | **62.39 days** |

### 🔍 Key Findings

* **Early-policy concentration:** all fraud-labelled claims fall within the first 90 days of a policy (95.79% fraud rate for days 0–30, 53.72% for days 31–90, 0% after 90 days).
* **Missing police reports:** claims without one are flagged about 5x as often (12.95% vs 2.46%).
* **Exposure:** 2025 is the highest year (about $0.27bn). Regions range from $46M (Wales) to $50M (North East), and the 10 claim types are evenly split (9.60% to 10.24%).
* **Drivers:** ages 25–40 have the highest claim-to-premium ratio (11.31); ages 18–24 have the highest fraud-labelled rate (8.48%).

> **Data caveat:** the data is synthetic. "Fraud-labelled" reflects the dataset's `is_fraud` flag, not proven fraud.

## 🖥️ Dashboard Walkthrough

### 1. Executive Claims & Portfolio Overview
Portfolio scale, financial exposure, regions, claim types and claim-to-premium ratio by driver age.

![Executive overview](images/page-1.png)

### 2. Fraud Pattern & SIU Investigation Intelligence
Fraud-labelled patterns by policy age, driver age and police report, an animated settlement chart and an investigation watchlist.

![Fraud intelligence](images/page-2.png)

### 3. Individual Claim Investigation Dossier (Drill-Through)
One claim's status, financials, timeline, driver, vehicle and evidence.

![Claim dossier](images/page-3.png)

## 🛠️ Method

### Data preparation (Excel and Power Query)
* **Staging:** data is cleaned in `Stg_Claims`; `Fact_Claims` and the dimension tables are references to it. `Stg_Claims` does not load into the model.
* **Date checks:** all 25,000 rows passed `inception_date <= loss_date <= report_date <= settlement_date` (blank settlement dates allowed).
* **Reporting delay:** recalculated from `loss_date` and `report_date` because `days_to_report` disagreed with the dates.
* **Blanks and columns:** blank settlement dates kept; the single-value `lob` column dropped from the model.

### Star schema
* **Fact:** `Fact_Claims` (25,000 rows).
* **Dimensions:** `Dim_Claim` (40), `Dim_Driver` (23,351), `Dim_Vehicle` (14,613), `Dim_Insurer` (21), `Dim_Geography` (75), `Dim_Date` (1,461; active on `loss_date`).
* **DAX:** 15 measures in a `_Measures` table and 5 calculated columns.

### Sample DAX

```dax
Claim-to-Premium Ratio =
DIVIDE([Total Claim Amount], [Total Premium], 0)

Average Settlement Duration =
AVERAGEX(
    FILTER(
        Fact_Claims,
        RELATED(Dim_Claim[claim_status]) = "Settled"
            && NOT ISBLANK(Fact_Claims[settlement_date])
            && NOT ISBLANK(Fact_Claims[report_date])
    ),
    DATEDIFF(Fact_Claims[report_date], Fact_Claims[settlement_date], DAY)
)

Fraud Rate % =
DIVIDE(COALESCE([Fraud Labelled Claims], 0), [Total Claims])
```

### Design
* 1280×720 page backgrounds built in PowerPoint, with left navigation, slicer panel and card layout.
* Custom JSON theme (Deep Navy, Slate Teal, Amber, Crimson).

## 📂 Repository Contents

| File | What it is |
|---|---|
| [ClaimGuard_Report.pbix](ClaimGuard_Report.pbix) | Power BI report |
| [data/claims_motor_25000k.csv](data/claims_motor_25000k.csv) | Original dataset (25,000 records, 36 attributes) |
| [report/ClaimGuard_Project_Report.pdf](report/ClaimGuard_Project_Report.pdf) | Full project report |
| [report/ClaimGuard_Dashboard.pdf](report/ClaimGuard_Dashboard.pdf) | The three dashboard pages |
| `images/` | Page images used in this README |

## 🚀 How to Use

1. Download `ClaimGuard_Report.pbix` and open it in Power BI Desktop (free).
2. Use the left-hand menu to move between pages.
3. On page 2, right-click a `claim_id` in the Investigation Watchlist and choose **Drill through → Investigation File-Drill Through**.

## 📄 Data Licence

`claims_motor_25000k.csv` is from the [INSUREOS training data](https://huggingface.co/datasets/piyushptiwari/insureos-training-data) by piyushptiwari (Bytical AI) on Hugging Face, used under the Apache 2.0 licence (see [data/LICENSE-DATA.txt](data/LICENSE-DATA.txt)). The CSV is unmodified; the .pbix contains a cleaned and remodelled version.
