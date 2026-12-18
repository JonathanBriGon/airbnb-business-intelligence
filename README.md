# airbnb-business-intelligence
Business Intelligence project for Airbnb property profitability analysis using Power BI, DAX and Power Query.
# Airbnb Business Intelligence
### Revenue, Expenses and Profitability Analysis | Quito, Ecuador

An end-to-end Business Intelligence project developed with **Microsoft Power BI**, focused on analyzing the financial and operational performance of a tourist accommodation managed through Airbnb.

The solution transforms historical Excel records into an interactive dashboard to monitor revenue, operating expenses, profitability, reservations and occupancy-related metrics.

## Business Objectives

- Analyze revenue and operating expenses.
- Monitor operating profit and profitability margins.
- Identify the main expense categories.
- Compare financial performance across months and years.
- Analyze reservations and distribute booked nights across actual stay dates.
- Support data-driven decisions regarding accommodation management.

## Dashboard Preview

### 1. Executive Summary

![Executive Summary](capturas/resumen_ejecutivo.png)

### 2. Monthly Analysis

![Monthly Analysis](capturas/analisis_mensual.png)

### 3. Data Model

![Data Model](capturas/modelo_datos.png)

### 4. Data Transformation – Power Query

![Power Query](capturas/power_query.png)

## Technical Implementation

| Technology | Application |
|---|---|
| Power BI Desktop | Dashboard development and data modeling |
| Power Query | Data cleaning and transformation |
| DAX | Financial and operational measures |
| Excel | Data source and record management |
| OneDrive | Source file synchronization |

## Data Model

The model includes:

- **Ingresos:** reservation and revenue records.
- **Gastos:** operating expenses.
- **Dim_Fecha:** calendar dimension.
- **Ocupacion_Diaria:** daily booked-night records.
- **Medidas:** DAX measures.
- **Indicadores_Mes:** monthly indicator support table.
- **tblIngresosExtraordinarios:** additional income records, pending full analytical integration.

A daily occupancy table was created to allocate booked nights to their actual calendar dates rather than assigning all nights to the reservation check-in month.

## Key Indicators

- Total Net Revenue
- Operating Expenses
- Operating Profit
- Profitability Margin
- Number of Reservations
- Booked Nights
- Average Revenue per Reservation
- Average Revenue per Night
- Airbnb Commission Analysis

## Documentation

Technical documentation is available in the `documentacion` folder.

## Limitations and Future Improvements

- Complete the analytical integration of extraordinary income.
- Incorporate historical availability and blocked dates to calculate actual occupancy.
- Validate and configure automated data refresh in Power BI Service.
- Extend the analysis of Airbnb fees and compare alternative rental models.

## Project Context

**Location:** La Carolina, Quito, Ecuador  
**Project type:** Business Intelligence / Data Analytics  
**Tools:** Power BI, Power Query, DAX, Excel and OneDrive.

---

*Developed as a practical Business Intelligence portfolio project.*
