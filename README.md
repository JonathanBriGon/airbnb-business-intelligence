#  Airbnb Business Intelligence
### Revenue, Expenses & Profitability Analysis | Power BI

An end-to-end Business Intelligence project focused on analyzing the financial performance of a tourist accommodation located in **La Carolina, Quito, Ecuador**.

The project transforms historical Excel records into an interactive Power BI dashboard, providing insights into revenue, operating expenses, profitability, reservations, and booking activity.

---

##  Dashboard Preview

### Executive Summary
![Executive Summary](capturas/resumen_ejecutivo.png)

### Monthly Analysis
![Monthly Analysis](capturas/analisis_mensual.png)

### Data Model
![Data Model](capturas/modelo_datos.png)

### Power Query – Data Transformation
![Power Query](capturas/power_query.png)

---

##  Business Objectives

- Monitor total revenue and operating expenses.
- Analyze operating profit and profitability margins.
- Understand monthly and annual financial performance.
- Identify expense categories with the greatest financial impact.
- Analyze reservation activity and booked nights.
- Evaluate Airbnb service fees and their impact on profitability.
- Provide a structured analytical foundation for business decisions.

---

##  Key Performance Indicators

| KPI | Description |
|---|---|
| Total Revenue | Net amount received by the property owner |
| Total Expenses | Total operating expenses |
| Operating Profit | Revenue minus operating expenses |
| Profitability Margin | Operating profit as a percentage of revenue |
| Total Reservations | Number of reservation records |
| Booked Nights | Total nights distributed by actual stay date |
| Airbnb Fees | Host and guest service fees recorded in the source data |

---

##  Data Model & Architecture

The solution uses a relational data model developed in Power BI.

**Main tables:**

- `Ingresos`: Reservation records and revenue information.
- `Gastos`: Operating expenses.
- `Dim_Fecha`: Calendar dimension for time intelligence.
- `Ocupacion_Diaria`: Derived table with one record per booked night.
- `tblIngresosExtraordinarios`: Separate register for claims, compensation, refunds, and other extraordinary income.

**Data preparation and modeling:**

- Data extraction and transformation using Power Query.
- Data cleaning and type standardization.
- Calendar dimension and relationships.
- DAX measures for financial and operational indicators.
- Interactive visualizations and time-based analysis.

---

##  Technologies Used

| Technology | Application |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data extraction and transformation |
| DAX | Calculated measures and analytical indicators |
| Microsoft Excel | Data source and operational records |
| OneDrive | Original development environment |
| GitHub | Version control and project sharing |

---

##  Repository Structure

```text
airbnb-business-intelligence/
│
├── README.md
│
├── dashboard/
│   └── Airbnb_Business_Intelligence.pbix
│
├── datos/
│   └── Ingresos_y_Gastos_Anonimizado_GitHub.xlsx
│
├── documentacion/
│   └── Documentacion_Tecnica_Airbnb_Business_Intelligence_GitHub_v2.docx
│
└── capturas/
    ├── resumen_ejecutivo.png
    ├── analisis_mensual.png
    ├── modelo_datos.png
    └── power_query.png
```

---

##  How to Use This Project

### Requirements

- Microsoft Power BI Desktop.
- Microsoft Excel or a compatible spreadsheet application.

### Installation and Setup

1. Download or clone this repository.
2. Download the Power BI file from the `dashboard` folder.
3. Download the anonymized Excel dataset from the `datos` folder.
4. Save both files in a local folder.
5. Open `Airbnb_Business_Intelligence.pbix` using Power BI Desktop.

### Configure the Data Source

The Power BI model uses a Power Query parameter called:

`pRutaArchivo`

To connect the dashboard to the downloaded Excel file:

1. Open Power BI Desktop.
2. Go to **Transform Data → Manage Parameters**.
3. Select `pRutaArchivo`.
4. Replace its current value with the full local path of the downloaded Excel file.

Example:

```text
C:\Users\YourUser\Documents\Airbnb\Ingresos_y_Gastos_Anonimizado_GitHub.xlsx
```

5. Click **Close & Apply**.
6. Refresh the report.

Both the `Ingresos` and `Gastos` queries use this parameter to access the same Excel workbook.

The project was tested successfully using a different local folder, confirming that the dashboard does not depend on the original development path.

---

##  Data Privacy

The Excel file included in this repository is an anonymized version prepared for public educational use.

- Guest names have been replaced with consistent identifiers.
- The hidden worksheets `Hoja1` and `RESUMEN` were removed.
- The original financial structure and analytical information were retained.
- The public dataset is intended to demonstrate the development of a Business Intelligence solution.

---

##  Limitations & Future Improvements

- Integrate and validate extraordinary income into consolidated financial indicators.
- Improve historical availability data to calculate actual occupancy rates.
- Expand the analysis of Airbnb commissions and their impact on profitability.
- Develop additional automated reporting capabilities.
- Explore scheduled data refresh and deployment options.

**Note:** Booked nights and actual occupancy are different concepts. The available historical dataset supports booked-night analysis, but does not contain a complete history of unavailable dates and blocked periods.

---

##  Technical Documentation

The complete technical documentation includes:

- Business context and objectives.
- Data architecture and transformation process.
- Data model and relationships.
- DAX measures and KPIs.
- Dashboard design and visual evidence.
- Reproducibility instructions and project limitations.

See the `documentacion` folder.

---

##  Project Context

**Location:** La Carolina, Quito – Ecuador  
**Industry:** Tourism & Hospitality  
**Business Model:** Short-term rental accommodation  
**Main Tool:** Microsoft Power BI

---

##  About This Project

This project was developed as a practical Business Intelligence portfolio case study, applying data preparation, data modeling, DAX calculations, and interactive visualization to a real-world business scenario.

The objective is to demonstrate how operational data can be transformed into meaningful insights that support business analysis and decision-making.

**Feedback and suggestions are welcome.**
