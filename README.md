# Food Delivery & Restaurant Analytics — Zomato Bangalore

A market report for someone opening a new restaurant / cloud kitchen in Bangalore.
It answers: where to open, what cuisine to sell, what price to charge, and whether online delivery matters.

## Dataset
- **Zomato Bangalore Restaurants** (Kaggle, by Himanshu Poddar)
- 51,717 rows → **12,499 unique restaurants** after removing duplicates (same restaurant listed once per listing type)
- Columns used: name, location, online_order, book_table, rate, votes, cuisines, approx_cost(for two people)

## What I did
1. Loaded the data in Python (pandas) on Kaggle.
2. Cleaned `rate`: "4.1/5" → 4.1; "NEW" and "-" → null. 41,665 restaurants had a valid rating.
3. Cleaned `cost_for_two`: removed commas ("1,200" → 1200).
4. Removed duplicate restaurants (one row per name + address).

## Key findings
- **Average rating is 3.7/5.** Most restaurants sit between 3.4 and 4.0. Best 4.9, worst 1.8.
- **Average cost for two people is ₹555.** Most pay ₹300–₹650.
- **Online ordering = 6x more customers.** Online-order restaurants: median 52 votes vs 8 for others. Rating is almost the same (3.65 vs 3.59).
- **Most crowded area: Whitefield** — 885 restaurants. Best-rated big area: **Indiranagar (3.78)**, then Jayanagar (3.76).
- **Most common cuisine: North Indian** — 5,035 restaurants, rating only 3.57 (crowded fight).
- **Best-rated cuisine: Continental — 3.89** with only 961 restaurants. Desserts (3.79) and Cafe (3.80) are also high-rated with few restaurants.
- **Higher price = higher rating.** ₹1000+ places average 4.10; under ₹300 averages 3.54.
- Small-sample trap: rare cuisines (Cantonese, African) show 4.5+ ratings but have only 1–2 restaurants each — not reliable. Only cuisines with 100+ restaurants were trusted.

## Recommendation
**So the business should…**
- Open in **Jayanagar** — only 367 restaurants, 3.76 rating, ₹400 median cost (less crowded than Whitefield's 885).
- Sell **Continental** food — highest rating (3.89), low competition.
- Price at **₹600–1000 for two** — good rating (3.71) without premium risk.
- **Always take online orders** — 6x more votes (customers).

## Tools
Python (pandas, matplotlib), Kaggle Notebooks. Dashboard in Power BI (coming soon).

## Files
- Notebook: Zomato analysis (cleaning + all 4 business questions + charts)
- This README: the client question, the findings, and the final recommendation
