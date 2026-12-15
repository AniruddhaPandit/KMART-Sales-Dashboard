# KMART Sales Dashboard (Excel)

An interactive Excel dashboard that compares KMART's in-store and online sales performance. Users can filter by year, state and product category to see trends, top-performing areas and key sales drivers.

![Sales Dashboard](images/dashboard.png)

---

## About the Project

Retail teams often have plenty of sales data but no simple way to see what it is telling them. This project turns two years of raw transaction records into a single-page dashboard, built to help  answer everyday questions quickly:

- How are sales trending over time?
- How does the online channel compare with physical stores?
- Which product categories, managers and locations are performing best?
- Where in Australia are sales strongest?

The entire project was built in Microsoft Excel, from cleaning the raw data to designing the final dashboard.

---

## Approach

**1. Data cleaning and wrangling**
The original dataset had missing suburbs and postcodes along with inconsistent fields. I cleaned and standardised it, then converted it into a structured Excel Table so every downstream calculation stays accurate as data changes.


**2. Analysis**
I built seven pivot tables covering sales over time, average sale value, product categories, managers, suburbs, sales channels and states.

**3. Dashboard design**
- KPI cards for Total Sales, Average Sale, Top Suburb and Top Manager. The top suburb and top manager update automatically using INDEX-MATCH.
- Seven charts, including trend lines, a channel split, rankings and a filled map of Australia.
- Slicers for Type, Financial Year, State and Category, connected to every chart.
- A consistent colour scheme: red for stores and blue for online.

---

## Key Insights

- **Physical stores remain the core of the business**, accounting for roughly four out of every five dollars in sales.
- **Online is the growth channel.** Online sales grew year over year, while store sales declined, signalling a gradual shift in how customers shop.
- **Customers spend more per visit in store** than they do online.
- **Clothing & Fashion, Home & Living and Toys & Outdoor Play** are the strongest categories, together making up more than half of total sales.
- **New South Wales and Victoria** generate the majority of sales.
- **Some regional suburbs buy mostly online**, which may point to locations with limited store access.

---

## Recommendations

1. **Keep investing in the online channel**, as it is currently the main source of growth.
2. **Look into the decline in store sales**, starting with the months that saw the sharpest drops.
3. **Consider expanding store presence** in suburbs where online sales already dominate.
4. **Use the best-performing months as a model** for promotions and planning in slower periods.

---

## Skills Demonstrated

Microsoft Excel, Data Wrangling, Data Cleaning, Data Transformation, Data Validation, Handling Missing Values, Excel Tables, Pivot Tables, Pivot Charts, Slicers, Advanced Formulas, Date Functions.
---

## Repository Structure

```
KMART-Sales-Dashboard/
├── data/
│   └── KMART_Sales_Dashboard.xlsx   # Raw data, cleaned data, pivot tables and dashboard
├── images/
│   └── dashboard.png                # Dashboard preview
└── README.md
```

## How to Use

1. Download `data/KMART_Sales_Dashboard.xlsx`.
2. Open it in Microsoft Excel 2016 or later. The map chart requires Microsoft 365 or Excel 2019+.
3. Go to the **Dashboard** sheet and use the slicers on the left to explore the data.

---

## Dataset

This project uses a training dataset of 4,505 sales records from January 2024 to December 2025. It is intended for learning and portfolio purposes and does not represent official KMART company data.

---

## Author

**Aniruddha Pandit**
[GitHub](https://github.com/AniruddhaPandit) · [Data Portfolio](https://www.datascienceportfol.io/aniruddhagppandit)
