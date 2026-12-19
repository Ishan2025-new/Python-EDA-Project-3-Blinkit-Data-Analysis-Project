<p align="center">
  <img src="blinkit_logo.png" alt="Blinkit Logo" width="220" />
</p>

# Blinkit Data Analysis Project

An exploratory data analysis (EDA) project built with Python and Jupyter Notebook to examine **Blinkit's sales performance, customer ratings, and outlet/inventory distribution** using a dataset of 8,523 product-outlet records.

---

## Project Overview

This project translates the business requirements documented in [`Blinkit Analysis.pptx`](Blinkit%20Analysis.pptx) into a reproducible Python analysis inside [`Blinkit Analysis.ipynb`](Blinkit%20Analysis.ipynb). It covers:

- Raw data inspection and schema validation
- Data cleaning and category standardization
- Core business KPI calculations (total sales, average sales, item count, average rating)
- Six visualizations exploring sales trends across fat content, item categories, outlet tiers, establishment years, and outlet sizes

---

## Project Structure

```text
Blinkit Data Analysis Project (18-12-2026)/
├── Blinkit Analysis.ipynb   # Main Jupyter notebook containing EDA, cleaning, KPIs, and charts
├── Blinkit Analysis.pptx    # Business requirements, KPI definitions, and chart specifications
├── blinkit_data.csv         # Raw dataset (8,523 rows × 12 columns)
├── blinkit_logo.png         # Blinkit brand logo
├── requirements.txt         # Python dependencies
├── .gitignore               # Ignores .ipynb_checkpoints and .venv
└── README.md                # Project documentation
```

---

## Dataset Summary

- **File:** `blinkit_data.csv`
- **Size:** `8,523` rows × `12` columns
- **Coverage:** `1,559` unique items across `16` item types and `10` outlets (`OUT010`–`OUT049`), established between `1998` and `2022`

| Column | Type | Description / Notes |
| --- | --- | --- |
| `Item Fat Content` | string | Fat content label (`LF`, `low fat`, `Low Fat`, `reg`, `Regular` prior to cleaning) |
| `Item Identifier` | string | Unique product code (`1,559` unique values) |
| `Item Type` | string | Product category (`16` categories, e.g., Fruits and Vegetables, Snack Foods, Dairy) |
| `Outlet Establishment Year` | int64 | Year the outlet was established (`1998`–`2022`) |
| `Outlet Identifier` | string | Unique store ID (`10` outlets) |
| `Outlet Location Type` | string | City/location tier (`Tier 1`, `Tier 2`, `Tier 3`) |
| `Outlet Size` | string | Physical outlet size (`Small`, `Medium`, `High`) |
| `Outlet Type` | string | Store format (`Grocery Store`, `Supermarket Type1`, `Type2`, `Type3`) |
| `Item Visibility` | float64 | Share of total display area allocated to the item |
| `Item Weight` | float64 | Product weight (`1,463` missing values) |
| `Sales` | float64 | Sales revenue for the record |
| `Rating` | float64 | Customer rating (`1.0`–`5.0`) |

---

## Data Cleaning

Before running aggregations and charts, inconsistent labels in **`Item Fat Content`** are standardized:

```python
df['Item Fat Content'] = df['Item Fat Content'].replace({
    'LF': 'Low Fat',
    'low fat': 'Low Fat',
    'reg': 'Regular'
})
```

This reduces the column from 5 inconsistent labels (`LF`, `Low Fat`, `Regular`, `low fat`, `reg`) to 2 clean categories: **`Low Fat`** and **`Regular`**.

> **Note:** `Item Weight` contains `1,463` missing values, which are currently left unmodified in the notebook because weight is not used in the sales KPIs or visualizations.

---

## Key Business KPIs

| KPI | Exact Value | Notebook Display Output |
| --- | --- | --- |
| **Total Sales** | $1,201,681.48 | `$1,201,681` |
| **Average Sales** | $140.99 | `$141` |
| **Number of Items Sold** | 8,523 records (1,559 unique items) | `8,523` |
| **Average Rating** | 3.97 | `4` |

---

## Visualizations & Key Insights

All six chart requirements from `Blinkit Analysis.pptx` are implemented in `Blinkit Analysis.ipynb`:

| # | Analysis | Chart Implemented | PPTX Spec | Key Finding |
| --- | --- | --- | --- | --- |
| 1 | **Total Sales by Fat Content** | Pie chart | Donut chart | **Low Fat** drives **64.6%** ($776,320) of sales vs. **Regular** at **35.4%** ($425,362). |
| 2 | **Total Sales by Item Type** | Vertical bar chart | Bar chart | Top categories: **Fruits and Vegetables** ($178,124; 14.8%), **Snack Foods** ($175,434; 14.6%), and **Household** ($135,977; 11.3%). Lowest: **Seafood** ($9,078; 0.8%) and **Breakfast** ($15,597; 1.3%). |
| 3 | **Fat Content by Outlet Tier** | Grouped bar chart | Stacked column chart | Across every tier, Low Fat outsells Regular. **Tier 3** leads overall ($306,807 Low Fat / $165,326 Regular), followed by **Tier 2** ($254,465 / $138,686) and **Tier 1** ($215,048 / $121,350). |
| 4 | **Total Sales by Outlet Establishment Year** | Line chart | Line chart | Peaks in **1998** ($204,522), dips sharply in **2011** ($78,132), and remains steady between **$129K and $133K** for all other establishment years. |
| 5 | **Sales by Outlet Size** | Pie chart | Donut / Pie chart | **Medium** outlets generate the largest share (**42.3%**, $507,896), followed by **Small** (**37.0%**, $444,794) and **High** (**20.7%**, $248,992). |
| 6 | **Sales by Outlet Location** | Horizontal bar chart (`seaborn`) | Funnel map | **Tier 3** leads with **39.3%** ($472,133), followed by **Tier 2** with **32.7%** ($393,151) and **Tier 1** with **28.0%** ($336,398). |

---

## Tech Stack

- **Language:** Python 3
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook / JupyterLab

---

## Getting Started

### 1. Clone or navigate to the project directory

```bash
cd "Blinkit Data Analysis Project (18-12-2026)"
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the notebook

```bash
jupyter notebook
```
*(or `jupyter lab`)*

Open **`Blinkit Analysis.ipynb`** and select **Run All** to reproduce all KPIs and visualizations.

---

## Potential Next Steps

- Build the interactive **Power BI dashboard** outlined in `Blinkit Analysis.pptx` (including donut charts, stacked columns, and funnel map).
- Add secondary KPI breakdowns (Average Sales, Item Count, and Average Rating) segmented by fat content, item type, and outlet tier.
- Analyze sales performance by **`Outlet Type`** (currently unplotted; Supermarket Type1 accounts for 65.5% of total sales).
- Handle or impute the `1,463` missing values in `Item Weight` and investigate zero-visibility entries in `Item Visibility`.
- Export generated chart images to a dedicated `assets/` or `images/` folder and embed them directly in this README.
