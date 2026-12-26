# Strategic Revenue Opportunity & Sales Pipeline Analysis Dashboard

An interactive **Microsoft Power BI** Business Intelligence dashboard for tracking sales pipeline health, regional revenue distribution, monthly seasonality, and deal-stage progression across a multi-dimensional CRM dataset.

> **Suggested GitHub Repo Name:** `revenue-opportunity-sales-dashboard`  
> **Suggested GitHub Description:** Interactive Power BI dashboard analyzing $10.26bn in revenue opportunities and 299K pipeline deals using Star Schema modeling, custom tooltips, geospatial mapping, and natural-language Q&A.

---

## Dashboard Preview

### Opportunity Overview
![Revenue Opportunities and Sales Report Overview](assets/dashboard-overview.png)

### Natural Language Exploration (Q&A)
![Opportunity Analysis Q&A Page](assets/qa-natural-language.png)

---

## Key Highlights & Metrics

- **Total Opportunity Revenue:** `$10.26bn`
- **Total Opportunity Count:** `299K` unique deals
- **Regional Revenue Range:** `$2.22bn` (West) to `$4.48bn` (East) across East, Central, and West regions
- **Pipeline Stages Tracked:** Lead → Qualify → Proposal → Solution → Finalize
- **Interactive Features:**
  - Product Code cross-filtering slicer
  - Custom Report Page Tooltip (Donut Chart showing Revenue by Segment)
  - Power BI Q&A visual for ad-hoc natural-language queries (e.g., *"top states by total revenue"*, *"what is the average revenue by state"*)

---

## Data Architecture (Star Schema)

The dashboard uses a relational **Star Schema** connecting a central fact table with six dimension tables:

| Table | Role | Key Fields / Purpose |
| :--- | :--- | :--- |
| **Fact / Sales** | Fact | Opportunity `Revenue` and unique deal identifiers (`Opportunity Count`) |
| **Accounts** | Dimension | Geography (`Region`, `State`) and customer `Segment` (e.g., Enterprise, SMB) |
| **Products** | Dimension | Product catalog linked via `Product Code` |
| **Dates** | Dimension | Calendar hierarchy (`Year`, `Quarter`, `Month`) for time-intelligence analysis |
| **SalesStages** | Dimension | Deal lifecycle progression (`Lead`, `Qualify`, `Proposal`, `Solution`, `Finalize`) |
| **Partners** | Dimension | Channel partners and third-party vendors involved in deals |
| **Opportunities** | Dimension | Metadata providing context on each potential deal |

---

## Visualizations Implemented

1. **KPI Cards** — Aggregate Opportunity Revenue (`$10.26bn`) and Total Opportunity Count (`299K`).
2. **Treemap** — Distribution of opportunity volume across Regions (`East`, `Central`, `West`) and States.
3. **Filled Map** — Geospatial revenue concentration across US States using color saturation.
4. **Combo Chart (Line & Stacked Column)** — Monthly comparison of Total Revenue (columns) and Opportunity Count (line) to spot seasonal trends.
5. **Pipeline Chart (Clustered Bar)** — Deal count broken down by Sales Stage to identify funnel bottlenecks.
6. **Q&A Visual** — Dedicated detail page enabling natural-language exploration of revenue and opportunity metrics.

---

## Key Insights

- **Regional Disparity:** High opportunity volume does not always correspond to higher revenue density, highlighting differences in average deal size across regions and states.
- **Pipeline Bottlenecks:** Tracking deal counts across `Lead`, `Qualify`, `Proposal`, `Solution`, and `Finalize` surfaces where opportunities stall or convert.
- **Seasonality:** Monthly trends in revenue vs. deal volume help teams plan sales capacity and inventory around peak periods.

---

## Repository Structure

```text
.
├── assets/
│   ├── dashboard-overview.png       # Main dashboard preview image
│   └── qa-natural-language.png      # Q&A page preview image
├── dashboard/
│   └── revenue-opportunity-dashboard.pbix  # Power BI Desktop project file
├── docs/
│   ├── dashboard-export.pdf         # Exported PDF views of the dashboard
│   └── project-report.pdf           # Full academic project report
├── .gitignore
└── README.md
```

---

## How to Open Locally

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Download or clone this repository:
   ```bash
   git clone https://github.com/ashenoydev/revenue-opportunity-sales-dashboard.git
   ```
3. Open `dashboard/revenue-opportunity-dashboard.pbix` in Power BI Desktop.
4. Explore the **Opportunity overview** and **Opportunity detail (Q&A)** report pages.

> For a quick preview without Power BI Desktop, view the images above or open [`docs/dashboard-export.pdf`](docs/dashboard-export.pdf) and [`docs/project-report.pdf`](docs/project-report.pdf).

---

## Future Enhancements

- **Target vs. Actual Tracking:** Add a monthly goals dataset with gauge charts.
- **Key Influencers Visual:** Use Power BI AI visuals to identify top drivers of Closed-Won deals.
- **Automated Refresh:** Publish to Power BI Service with scheduled data refreshes.

---

## Authors

- **Adithya Ramesh Shenoy** (252240014)
- **Uzair Afnan Farooq Shaikh** (252240013)

*Data Visualization Lab Final Project — M.Tech Computer Engineering (AI & Data Science), Veermata Jijabai Technological Institute (VJTI), Mumbai (2025–26).*  
*Guided by Prof. Prachi Shinde.*
