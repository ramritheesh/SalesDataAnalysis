# Online Retail Sales Data Analysis

Exploratory data analysis and Matplotlib visualization script (`src/sales-data-analysis.py`) over **49,782** online retail transaction records (`DATASET/online_sales_dataset.csv`), cleaning missing customer/shipping/warehouse attributes, computing net line-item revenue after discount, and generating product and customer sales visualizations.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3.1-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10.3-11557C)
![Tests](https://img.shields.io/badge/Automated%20Tests-None-9CA3AF)

---

## Dataset & Cleaning Pipeline

- **Source File:** `DATASET/online_sales_dataset.csv` (`49,782` rows × `17` columns; `44,804` rows retained after dropping missing `CustomerID`, `ShippingCost`, or `WarehouseLocation` values; `0` duplicate rows).
- **Columns:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`, `Discount`, `PaymentMethod`, `ShippingCost`, `Category`, `SalesChannel`, `ReturnStatus`, `ShipmentProvider`, `WarehouseLocation`, `OrderPriority`.
- **Coverage:** Dates spanning `2020-01-01` to `2025-09-05` across `11` unique product descriptions, `5` product categories (`Apparel`, `Electronics`, `Accessories`, `Stationery`, `Furniture`), `12` countries, and `2` sales channels (`In-store`, `Online`).
- **Computed Metric:** `Total Sales = Quantity * UnitPrice * (1 - Discount)`, with `InvoiceDate` parsed via `pd.to_datetime(..., errors='coerce')` and `CustomerID` cast to nullable `Int64`.

---

## Visual Outputs (`visuals/`)

### Product Revenue Breakdown
![Product Sales Bar Chart](visuals/top%2010%20products%20by%20sales%20bar%20graph.png)

![Product Sales Line Chart](visuals/top%2010%20products%20by%20sales%20line%20chart.png)

### Customer Sales Breakdown
![Customer Purchase Volume Bar Chart](visuals/top%2010%20customeres%20by%20purchase%20volume%20bar%20graph.png)

---

## Project Structure

```text
SalesDataAnalysis/
├── DATASET/
│   └── online_sales_dataset.csv
├── src/
│   └── sales-data-analysis.py      # Cleaning, aggregation, and Matplotlib plotting script
├── visuals/
│   ├── top 10 customeres by purchase volume bar graph.png
│   ├── top 10 products by sales bar graph.png
│   └── top 10 products by sales line chart.png
└── reequirment.txt                 # Pinned dependencies (pandas, matplotlib, matplotlib-inline)
```

---

## Running Locally

```bash
git clone https://github.com/ramritheesh/SalesDataAnalysis.git
cd SalesDataAnalysis

python3 -m venv .venv
source .venv/bin/activate
pip install -r reequirment.txt
```

Before running, update line 5 in `src/sales-data-analysis.py` from the original local Windows path (`D:/MY_AI_AND_ML_PROJECTS/Sales-data-analysis/DATASET/online_sales_dataset.csv`) to the relative repository path `"DATASET/online_sales_dataset.csv"`, then execute:

```bash
python3 src/sales-data-analysis.py
```

---

## Limitations & Engineering Notes

- **Hardcoded Input Path:** `src/sales-data-analysis.py` reads from an absolute Windows path and displays plots interactively via `plt.show()` rather than writing PNGs directly to `visuals/`.
- **Sort Order & Tick Alignment Caveat:** Because `.sort_values()` defaults to ascending order without `ascending=False`, `groupby(...).sum().sort_values().head(10)` plots the **lowest 10** revenue totals (`Office Chair` through `Wall Clock` for products; `$0.72–$1.92` for customers) rather than the highest 10. Additionally, `plt.xticks(range(1, len+1), ...)` in the product line chart offsets category labels by one index.
- **Unimplemented Planned Work:** `InvoiceDate` is parsed to `datetime` in code without a plotted time-series aggregation, and no SQL, Power BI, automated tests, CI workflows, or `LICENSE` file are present in this repository.

---

## Author

**Ram Ritheesh**
- GitHub: [github.com/ramritheesh](https://github.com/ramritheesh)
- LinkedIn: [linkedin.com/in/k-v-ram-ritheesh](https://www.linkedin.com/in/k-v-ram-ritheesh/)
