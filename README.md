# 🏨 AtliQ Hotels Data Analysis

**End-to-end exploratory data analysis of 134,000+ hotel bookings across 25 properties in 4 Indian cities, turning raw booking data into actionable revenue and occupancy strategy.**

---

## 📌 Table of Contents

1. [Business Context](#-business-context)
2. [Objectives](#-objectives)
3. [Dataset](#-dataset)
4. [Tech Stack](#-tech-stack)
5. [Repository Structure](#-repository-structure)
6. [Methodology](#-methodology)
7. [Key Insights](#-key-insights)
8. [Strategic Recommendations](#-strategic-recommendations)
9. [Limitations and Next Steps](#-limitations-and-next-steps)
10. [Author](#-author)

---

## 🎯 Business Context

AtliQ Hotels operates **25 properties (16 Luxury, 9 Business)** across **Delhi, Mumbai, Bangalore and Hyderabad**. Leadership needs to understand how rooms are performing, where revenue comes from, which booking channels matter, and where operations can improve.

This project analyses bookings from **May to July 2022** to answer those questions and to recommend concrete actions.

## 🎯 Objectives

- Assess data quality and clean invalid, extreme and missing values
- Build an **occupancy percentage** metric (`successful_bookings / capacity × 100`)
- Compare performance by **room class, city, hotel category, day type, month and booking platform**
- Identify revenue drivers and weak spots
- Deliver **measurable, actionable recommendations**

## 📂 Dataset

Five CSV files form a star-schema style dataset.

| File | Type | Description |
|---|---|---|
| `dim_date.csv` | Dimension | Calendar dates, month, week number, weekday or weekend |
| `dim_hotels.csv` | Dimension | Property ID, name, category (Luxury / Business), city |
| `dim_rooms.csv` | Dimension | Room ID (RT1 to RT4) and room class (Standard, Elite, Premium, Presidential) |
| `fact_aggregated_bookings.csv` | Fact | Daily capacity and successful bookings per property and room category |
| `fact_bookings.csv` | Fact | 134,590 individual bookings, 12 columns (dates, guests, platform, rating, status, revenue) |

> The datasets come from the Codebasics Resume Project Challenge. Raw data files are not redistributed here unless the original licence allows it; see the acknowledgements.

## 🛠 Tech Stack

- **Language:** Python 3
- **Libraries:** pandas, matplotlib
- **Environment:** Jupyter Notebook

## 🗂 Repository Structure

```
.
├── hotels_analysis_-_project.ipynb            # Full analysis (126 cells)
├── hotels_analysis_10min_presentation.ipynb   # Condensed notebook for a 10-minute walkthrough
├── data/                                      # CSV files (add locally)
└── README.md
```

## 🔬 Methodology

### 1. Data Exploration
Loaded all five tables, checked shapes, unique values and summary statistics, and verified that every property has a complete set of 368 records (92 days × 4 room categories).

### 2. Data Cleaning

| Issue | Finding | Action |
|---|---|---|
| Invalid guest counts | Zero or negative guests (minimum of -17) | Removed 12 rows (134,590 → 134,578) |
| Revenue outliers | Values up to ₹28.5M against a median of ₹13,500 | Applied the mean + 3σ rule; removed 5 rows (→ 134,573) |
| Realized revenue "outliers" | All belonged to RT4 (Presidential suite) | Tested RT4 separately; no true outliers, so data was kept |
| Missing ratings | About 58% of bookings have no rating | Kept as is; not imputed, to avoid inventing guest opinions |
| Missing capacity | 2 records in the aggregated table | Filled with the mean capacity |

> **Key lesson:** outlier rules should be applied *within comparable groups*, not across the whole dataset.

### 3. Data Transformation
- Created `occ_pct` (occupancy percentage)
- Merged fact tables with room, hotel and date dimensions
- Converted date columns to datetime and handled mixed date formats
- Aggregated by city, month, category, room class and platform

### 4. Insight Generation
Grouped and aggregated analyses with visualisations for the booking platform mix and revenue split.

## 💡 Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **Weekends are far busier than weekdays** | 72.4% vs 50.9% occupancy |
| 2 | Occupancy is nearly identical across room classes | 58.0% to 59.3%; Presidential is highest |
| 3 | **Delhi leads on occupancy and ratings but is last on revenue** | 61.6% occupancy, 3.78 rating, ₹294M revenue |
| 4 | **Mumbai drives revenue** | ₹669M, about 39% of the total |
| 5 | Bangalore is weakest on occupancy and rating | 56.6% occupancy, 3.41 rating |
| 6 | Luxury earns more in total, Business earns more per hotel | ₹1.05B from 16 hotels vs ₹656M from 9 hotels |
| 7 | Revenue dipped in June, then recovered | May ₹582M, June ₹554M, July ₹573M |
| 8 | **Revenue depends heavily on intermediaries** | Direct channels about 15%; "others" 40.9%; makeyourtrip 19.9% |

**Revenue by city (₹ million):** Mumbai 668.6 · Bangalore 420.4 · Hyderabad 325.2 · Delhi 294.4

## 🚀 Strategic Recommendations

1. **Close the weekday gap.** Launch corporate and midweek packages. *Target:* weekday occupancy from 51% towards 60% within two quarters.
2. **Apply weekend yield management.** Pilot higher weekend rates and minimum-stay rules with control hotels. *KPI:* weekend revenue per available room.
3. **Fix Delhi's revenue yield.** Review pricing and upsell Elite and Presidential rooms.
4. **Turn around Bangalore.** Run a service-quality audit and follow up on low ratings. *Target:* rating from 3.41 towards 3.78.
5. **Rebalance booking channels.** Tag the "others" bookings, then build a direct-booking and loyalty programme. *Target:* direct share from about 15% to 20%.
6. **Review portfolio investment.** Business hotels earn more per property, so compare margins before expanding Luxury.
7. **Protect Mumbai.** Prioritise renovation and capacity planning, and monitor revenue concentration risk.
8. **Strengthen data governance.** Validate inputs, collect ratings after every checkout and standardise date formats.

> The targets above are proposed goals, not forecasts, and should be adjusted to business constraints.





## 👤 Author

**Kaushik**
Data Analyst

🔗 [LinkedIn Video](https://www.linkedin.com/feed/update/urn:li:activity:7534384993872220160/) · 💻 [GitHub](https://github.com/chakrabortykaushik92)

⭐ If you found this project useful, consider giving it a star.
