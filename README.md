<div align="center">

<img src="assets/banner.png?v=2" alt="VinTelligent Datathon 2026 — Retail Analytics & Sales Forecasting Banner" width="100%"/>

# VinTelligent Datathon 2026 — Blox Fruit Farmers

**End-to-End Retail Analytics, 4-Tier Business EDA & Daily Sales Forecasting**

*Verify core retail metrics programmatically across 11 relational tables, diagnose ~235M VND in operational leakage, and forecast daily revenue & COGS with Gradient Boosting V3.*

<br/>

<p align="center">
  <a href="https://github.com/Faewon/Datathon2026-Blox-Fruit-Framers"><img src="https://img.shields.io/badge/Competition-VinTelligent%20Datathon%202026-0284C7.svg?style=for-the-badge" alt="VinTelligent Datathon 2026"/></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Runtime-Python%203.10%2B-3776AB.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10+"/></a>
  <a href="https://jupyter.org/"><img src="https://img.shields.io/badge/Notebooks-3%20Independent%20Modules-F37626.svg?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebooks"/></a>
  <a href="https://scikit-learn.org/"><img src="https://img.shields.io/badge/GBR%20V3-R%C2%B2%20%3D%200.826-059669.svg?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="GBR V3 R2 0.826"/></a>
  <a href="Report/Report.pdf"><img src="https://img.shields.io/badge/Deliverable-Full%20Report%20PDF-475569.svg?style=for-the-badge" alt="Full Report PDF"/></a>
</p>

[Solution Overview](#solution-overview) •
[Analytical Architecture](#analytical-architecture) •
[Part 1: MCQ Verification](#part-1-programmatic-mcq-verification) •
[Part 2: Business EDA](#part-2-4-tier-business-eda--insights) •
[Part 3: GBR V3 Forecasting](#part-3-daily-sales-forecasting-gbr-v3) •
[Quick Start](#quick-start-guide) •
[Docs Hub](#documentation-hub)

</div>

---

> [!IMPORTANT]
> **WHY END-TO-END RETAIL ANALYTICS?**
>
> E-commerce operations generate fragmented signals across orders, promotions, inventory, payments, returns, and web traffic. Surface-level KPI dashboards often miss structural profit leaks — such as fixed promotions priced below unit cost, marketing spend driving traffic into stockouts, or high post-order COD cancellations.
>
> This repository presents the complete **Team Blox Fruit Farmers** solution for **VinTelligent Datathon 2026**: three reproducible Jupyter notebooks spanning programmatic data verification (Part 1), 4-tier diagnostic & prescriptive EDA (Part 2), and time-series daily Revenue & COGS forecasting (Part 3).

> [!NOTE]
> **Dataset & Reproducibility Scope**
> - The full 11-table competition dataset is bundled in [`Dataset.rar`](Dataset.rar). Extract the CSV files locally before running the notebooks.
> - All metrics, insights, and validation scores (`MAE ~502,000 VND`, `R² = 0.826`) are computed directly from the competition dataset and documented in each module's notebook and [`Report/Report.md`](Report/Report.md).

---

## Solution Overview

| Module | Notebook | Core Objective | Key Output |
| :--- | :--- | :--- | :--- |
| **Part 1 — MCQ** | [`vintelligent_datathon_2026_MCQ.ipynb`](Part%201_MCQ/vintelligent_datathon_2026_MCQ.ipynb) | Solve all 10 competition multiple-choice questions via direct programmatic calculation | 10/10 verified answers with reproducible cells |
| **Part 2 — Business EDA** | [`vintelligent-datathon-2026-Part 2.ipynb`](Part%202_EDA/vintelligent-datathon-2026-Part%202.ipynb) | 4-tier business analysis (Descriptive → Diagnostic → Predictive → Prescriptive) | 5 core business insights + 1 bonus channel analysis + 5 charts |
| **Part 3 — Forecasting** | [`vintelligent-datathon-2026-Part 3.ipynb`](Part%203_Sales%20Forcasting/vintelligent-datathon-2026-Part%203.ipynb) | Daily Revenue & COGS forecasting using Gradient Boosting Regressor (V3) | `R² = 0.826`, `MAE ~502,000 VND`, [`submission.csv`](Part%203_Sales%20Forcasting/submission.csv) |
| **Executive Report** | [`Report.md`](Report/Report.md) / [`Report.pdf`](Report/Report.pdf) | Consolidate findings, visuals, and actionable business recommendations | Presentation-ready stakeholder report |

---

## Core Capabilities Grid

| 11-Table Data Ecosystem | 4-Tier Diagnostic EDA | Revenue Leakage Audit | GBR V3 Forecasting |
| :--- | :--- | :--- | :--- |
| • `orders` & `order_items`<br/>• `products` & `promotions`<br/>• `payments`, `returns`, `inventory`<br/>• `customers`, `geography`, `web_traffic`, `sales` | • Descriptive baseline KPIs<br/>• Diagnostic root-cause isolation<br/>• RFM customer segmentation<br/>• Prescriptive action roadmap | • ~235M VND catalog promo loss<br/>• Traffic ↔ Stockout `r = 0.83`<br/>• 16% COD cancel rate (2× norm)<br/>• 73% defect-driven returns | • Short-term lags (`1d`, `2d`, `3d`)<br/>• Exponential Moving Averages<br/>• Month × Day & DoW seasonality<br/>• 500 trees, `lr = 0.03` (`R² = 0.826`) |

---

## Analytical Architecture

```mermaid
flowchart TD
    subgraph Data_Layer["11-TABLE RETAIL DATA ECOSYSTEM (Dataset.rar)"]
        CoreSales["Transactions & Catalog<br/>(orders, order_items, products, promotions)"]
        OpsData["Operations & Fulfillment<br/>(payments, returns, inventory, sales)"]
        CustData["Customer & Acquisition<br/>(customers, geography, web_traffic)"]
    end

    subgraph Engine["3-PART ANALYTICAL PIPELINE"]
        Part1["Part 1: Programmatic MCQ<br/>(10 Exact Data Verifications)"]
        Part2["Part 2: 4-Tier Business EDA<br/>(Margin, Supply Chain, RFM, Geo)"]
        Part3["Part 3: GBR V3 Forecaster<br/>(Lags + EMA + Seasonal Profile)"]
    end

    subgraph Outputs["DELIVERABLES & STAKEHOLDER ARTIFACTS"]
        Charts["Visual Evidence Suite<br/>(insight1.png -> insight5.png)"]
        SubCSV["Kaggle Forecast Output<br/>(submission.csv)"]
        ExecReport["Executive Report<br/>(Report.md & Report.pdf)"]
    end

    CoreSales & OpsData & CustData --> Part1
    CoreSales & OpsData & CustData --> Part2
    OpsData --> Part3

    Part1 --> ExecReport
    Part2 --> Charts
    Charts --> ExecReport
    Part3 --> SubCSV
    SubCSV --> ExecReport
```

---

## Part 1: Programmatic MCQ Verification

All **10 multiple-choice questions** are answered strictly through reproducible Pandas/NumPy computations across the raw CSV tables — zero guesswork.

| # | Business Question | Verified Answer | Computed Value |
| :---: | :--- | :--- | :--- |
| **Q1** | Median days between two consecutive purchases | **C) 144 days** | `144.0 days` |
| **Q2** | Customer segment with highest gross margin | **D) Standard** | `~31.3%` gross margin |
| **Q3** | Most common return reason (Streetwear) | **B) wrong_size** | `7,626` occurrences |
| **Q4** | Traffic source with lowest bounce rate | **C) email_campaign** | `0.004458` avg bounce |
| **Q5** | Share of `order_items` with promotions | **C) 39%** | Exact `38.7%` |
| **Q6** | Age group with highest average orders | **A) 55+** | `~5.41` orders/customer |
| **Q7** | Region with highest total revenue | **C) East** | `~7.29B VND` |
| **Q8** | Most common payment method (cancelled orders) | **A) credit_card** | `28,452` orders |
| **Q9** | Apparel size with highest return rate | **A) S** | `5.65%` return rate |
| **Q10** | Installment plan with highest average value | **C) 6 periods** | `~24,446 VND` avg |

See [`Part 1_MCQ/README_Part1_MCQ.md`](Part%201_MCQ/README_Part1_MCQ.md) for cell-by-cell execution notes.

---

## Part 2: 4-Tier Business EDA & Insights

Built on a **Descriptive → Diagnostic → Predictive → Prescriptive** framework across all 11 tables, surfacing **5 core business insights** and **1 bonus growth-channel analysis**:

| # | Business Insight | Core Diagnostic Finding |
| :---: | :--- | :--- |
| **1** | **Fixed Promotions Below Cost** | Catalog pricing flaw where `COGS > unit_price` on fixed promotions, causing **~235M VND** in direct margin loss. |
| **2** | **Marketing & Supply Chain Disconnect** | Web traffic correlates heavily with stockouts (`r = 0.83`), yet barely aligns with overstock (`r = 0.08`) — ad spend pushes demand into depleted SKUs. |
| **3** | **Post-Order Revenue Leakage** | COD cancellation rate hits **16%** (2× benchmark), while **73%** of product returns stem from product/sizing defects. |
| **4** | **Geographic Revenue Distribution** | **East** accounts for **46.5%** of revenue; reaching 80% of total revenue requires spanning **67% of cities** (long-tail logistics exposure). |
| **5** | **RFM Customer Segmentation** | **40%** of the customer base sits in *At Risk*, while *Champions* spend **10.4×** more than *At Risk* customers. |
| **Bonus** | **Growth Channels & Revenue Trends** | *Organic Search* ranks #1, *Mobile* surpasses *Desktop* in volume, and AOV remains uniform across acquisition channels. |

### Visual Evidence Gallery

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="Part%202_EDA/Visualizations/insight1.png" alt="Insight 1: Fixed Promotions Below Cost" width="100%"/>
        <br/><sub><b>Insight 1:</b> Fixed Promotions Margin Leakage (~235M VND)</sub>
      </td>
      <td width="50%" align="center">
        <img src="Part%202_EDA/Visualizations/insight2.png" alt="Insight 2: Marketing & Supply Chain Disconnect" width="100%"/>
        <br/><sub><b>Insight 2:</b> Traffic vs. Stockout Correlation (r = 0.83)</sub>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="Part%202_EDA/Visualizations/insight3.png" alt="Insight 3: Post-Order Revenue Leakage" width="100%"/>
        <br/><sub><b>Insight 3:</b> COD Cancellation & Return Root Causes</sub>
      </td>
      <td width="50%" align="center">
        <img src="Part%202_EDA/Visualizations/insight4.png" alt="Insight 4: Geographic Revenue Distribution" width="100%"/>
        <br/><sub><b>Insight 4:</b> Regional & City-Level Revenue Concentration</sub>
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center">
        <img src="Part%202_EDA/Visualizations/insight5.png" alt="Insight 5: RFM Customer Segmentation" width="65%"/>
        <br/><sub><b>Insight 5:</b> RFM Segmentation (Champions 10.4× At Risk)</sub>
      </td>
    </tr>
  </table>
</div>

---

## Part 3: Daily Sales Forecasting (GBR V3)

The forecasting pipeline predicts daily **Revenue** and **COGS** using an optimized **Gradient Boosting Regressor (V3)** with leakage-safe temporal features:

```mermaid
flowchart LR
    Raw["Daily sales.csv"] --> Lags["Short-Term Lags<br/>(1d: r=0.87, 2d: r=0.74, 3d: r=0.62)"]
    Raw --> EMA["Exponential Moving Averages<br/>(Faster trend response than SMA)"]
    Raw --> Season["Seasonal Profiles<br/>(Month x Day & DoW x Month)"]
    Lags & EMA & Season --> Model["Gradient Boosting Regressor V3<br/>(500 trees, lr = 0.03)"]
    Model --> Eval["Validation (2021-2022)<br/>MAE ~502,000 VND | R² = 0.826"]
    Model --> Sub["submission.csv"]
```

| Model Specification | Configuration / Result |
| :--- | :--- |
| **Algorithm** | `GradientBoostingRegressor` (scikit-learn) |
| **Hyperparameters** | `n_estimators = 500`, `learning_rate = 0.03` |
| **Top Predictive Features** | 1d / 2d / 3d lags (`r = 0.87 / 0.74 / 0.62`), EMA, `month × day` seasonal profile, `day_of_week × month` factor |
| **Validation Window (2021–2022)** | **MAE `~502,000 VND`** \| **`R² = 0.826`** |
| **Submission Artifact** | [`Part 3_Sales Forcasting/submission.csv`](Part%203_Sales%20Forcasting/submission.csv) |

---

## Quick Start Guide

### Prerequisites
- Python 3.10 or higher
- Jupyter Notebook / JupyterLab or VS Code with the Jupyter extension
- Archive extractor (`unrar` / 7-Zip / WinRAR) for `Dataset.rar`

### Installation

```bash
git clone https://github.com/Faewon/Datathon2026-Blox-Fruit-Framers.git
cd Datathon2026-Blox-Fruit-Framers
```

**Windows PowerShell:**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

### Running the Notebooks

1. **Extract `Dataset.rar`** so all 11 CSV files (`orders.csv`, `order_items.csv`, `products.csv`, `promotions.csv`, `payments.csv`, `returns.csv`, `customers.csv`, `geography.csv`, `inventory.csv`, `web_traffic.csv`, `sales.csv`) are available locally.
2. **Part 1 (MCQ) & Part 2 (EDA):** Place the extracted CSVs in the respective notebook directory (or upload them to Google Colab's *Files* panel) and select **Run All**.
3. **Part 3 (Forecasting):** Update `DATA_DIR` in Section 1 of [`vintelligent-datathon-2026-Part 3.ipynb`](Part%203_Sales%20Forcasting/vintelligent-datathon-2026-Part%203.ipynb) to point to the folder containing `sales.csv` and `sample_submission.csv`, then run all cells sequentially.

---

## Repository Structure

```text
Datathon2026-Blox-Fruit-Framers/
|-- assets/
|   `-- banner.png                             # README hero banner
|-- Part 1_MCQ/
|   |-- README_Part1_MCQ.md                    # Part 1 guide & 10-question answer table
|   `-- vintelligent_datathon_2026_MCQ.ipynb   # Programmatic MCQ verification notebook
|-- Part 2_EDA/
|   |-- Visualizations/
|   |   |-- insight1.png                       # Fixed promotions below cost (~235M VND)
|   |   |-- insight2.png                       # Traffic vs. stockout correlation (r = 0.83)
|   |   |-- insight3.png                       # COD cancellation & product defect returns
|   |   |-- insight4.png                       # Geographic revenue distribution
|   |   `-- insight5.png                       # RFM customer segmentation
|   |-- README_Part2_EDA.md                    # Part 2 EDA methodology & run instructions
|   `-- vintelligent-datathon-2026-Part 2.ipynb # 4-tier business EDA notebook
|-- Part 3_Sales Forcasting/
|   |-- README_Part3_Forecasting.md            # Part 3 GBR V3 modeling guide
|   |-- vintelligent-datathon-2026-Part 3.ipynb # Daily Revenue & COGS forecasting notebook
|   `-- submission.csv                         # Final Kaggle forecast submission
|-- Report/
|   |-- Report.md                              # Full written report (Markdown)
|   `-- Report.pdf                             # Presentation-ready report (PDF)
|-- .gitignore
|-- Dataset.rar                                # Bundled 11-table competition dataset
|-- README.md                                  # Master repository documentation
`-- requirements.txt                           # Python dependencies (pandas, numpy, matplotlib, seaborn, scikit-learn)
```

---

## Documentation Hub

| Document | Read it for |
| :--- | :--- |
| [Part 1 — MCQ README](Part%201_MCQ/README_Part1_MCQ.md) | Input CSV list, local run instructions, and full Q1–Q10 verification table |
| [Part 2 — Business EDA README](Part%202_EDA/README_Part2_EDA.md) | 4-tier analytics framework, 5 insights + bonus summary, Colab & local setup |
| [Part 3 — Sales Forecasting README](Part%203_Sales%20Forcasting/README_Part3_Forecasting.md) | GBR V3 feature engineering, Kaggle & local `DATA_DIR` setup, validation metrics |
| [Full Competition Report (Markdown)](Report/Report.md) | Consolidated executive write-up and strategic recommendations |
| [Full Competition Report (PDF)](Report/Report.pdf) | Formatted stakeholder-ready report for download |
