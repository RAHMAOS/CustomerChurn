# 📉 Customer Churn Dashboard | Power BI

An interactive Power BI dashboard that analyzes **7,043 telecom customers** to answer one question: **who leaves, and what do they have in common?**


> Built with a custom pastel theme, a baked-in background design, a navigation bar, and DAX measures that react to every filter.

---

## 🎯 Business Questions

- What is the overall churn rate, and how much revenue is at stake?
- Which contract types, internet services and payment methods have the highest churn?
- Do support and security add-ons keep customers from leaving?
- How do support tickets relate to churn?

## 📊 Key Insights

| Finding | Number |
|---|---|
| Overall churn | **26.5%** (1,869 of 7,043 customers) |
| Month-to-month contracts | **42.7%** churn vs 11.3% (one year) and 2.8% (two years) |
| Fiber optic vs DSL | **41.9%** vs **19.0%**; fiber customers are 69% of everyone who left |
| Electronic check payers | **45.3%** churn vs 15–19% for other methods |
| Month-to-month + electronic check | **53.7%** churn (1,850 customers) |
| Tech Support | **15.2%** churn with it vs **41.6%** without |
| Senior citizens | **41.7%** vs 23.6% for other customers |

**Recommendation:** target month-to-month and electronic-check customers with retention offers, push support and security add-ons, and investigate why fiber customers leave at twice the rate of DSL customers.

## 🧱 Dashboard Features

- **KPIs:** Admin Tickets, Yearly Charges, Streaming TV adoption, Streaming Movies adoption
- **Charts:** Churn rate by internet service type, churn rate by payment method, total customers by internet service
- **Subscribed Services panel:** adoption rate for Tech Support, Online Security, Online Backup, Device Protection, Streaming TV, Streaming Movies, Phone Service and Multiple Lines
- **Filters:** contract type (top buttons), internet service, payment method, senior citizen
- **Navigation:** Home (welcome page) and Overview pages

![Welcome page](images/welcome.gif)

## 🗂️ Data

- **Source:** telecom customer churn dataset (Excel), 7,043 rows × 23 columns
- **Cleaning:** blank `TotalCharges` values (11 rows) belong to brand-new customers and were handled explicitly; "No" vs "No internet service" were treated as different meanings
- **Calculated column:** `Yearly Charges = MonthlyCharges * 12`

> An important detail: for add-on services, the adoption rate is calculated against **customers who actually have internet**, not against all customers. Example: Streaming TV is 49.1% among internet customers, but only 38.4% of all customers.

## 🧮 Main DAX Measures

```DAX
Total Customers   = COUNTROWS(Customers)
Churned Customers = CALCULATE([Total Customers], Customers[Churn] = "Yes")
Churn Rate        = DIVIDE([Churned Customers], [Total Customers])
Admin Tickets     = SUM(Customers[numAdminTickets])
Yearly Charges Total = SUM(Customers[Yearly Charges])

Internet Customers =
CALCULATE([Total Customers], KEEPFILTERS(Customers[InternetService] <> "No"))

Streaming TV % =
DIVIDE(
    CALCULATE([Total Customers], KEEPFILTERS(Customers[StreamingTV] = "Yes")),
    [Internet Customers]
)
```


## 🎨 Design

- 1920 × 1080 canvas with a custom background (the panels, filter boxes and icons are part of the image; Power BI visuals sit on top)

## 🚀 How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows only).
2. Download `Customer-Churn.pbix` from this repo.
3. Open it. If Power BI asks for the data source, point it to `data/Churn-Dataset.xlsx`.
4. To use the theme: **View → Themes → Browse for themes** and choose the JSON file.

## 📁 Repository Structure

```
├── Customer-Churn.pbix
├── README.md
├── data/
│   └── Churn-Dataset.xlsx
├── theme/
│   └── pastel-churn-theme.json
├── design/
│   ├── CustomerAnalyticsv9-1920x1080.png
│   └── welcome button.gif

```

## 🛠️ Tools

Power BI Desktop · DAX · Power Query · Excel · Python (Pillow, for the background and GIF)

## 👤 Author

**Rahma Osama** — [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
