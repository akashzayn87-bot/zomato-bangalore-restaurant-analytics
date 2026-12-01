# 🍽️ Zomato Bangalore — Where Should a New Restaurant Open?

> A data-backed market report for opening a restaurant in Bangalore — which area, which cuisine, and what price.

![Python](https://img.shields.io/badge/Python-3.13-blue)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-green)
![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange)

## The question

A client wants to open a restaurant in Bangalore. They asked three simple questions:

1. **Where** should it open?
2. **What** cuisine should it serve?
3. **What** price should it charge?

## The data

- **Zomato Bangalore Restaurants** dataset (Kaggle)
- **51,717 listings → 12,499 unique restaurants** (after removing duplicates by name + address)
- Columns: name, location, cuisine, rating, votes, cost for two, online ordering, table booking

## Key findings

| Finding | Number |
|---|---|
| Average rating | 3.7 / 5 |
| Average cost for two | ₹555 (median ₹400) |
| Online-order restaurants get **6× more votes** | 52 vs 8 (median) |
| Best area | **Jayanagar** — 3.76 rating, ₹400 median cost |
| Best cuisine | **Continental** — 3.89 rating |
| Best price band | **₹600–1000 for two** — 3.71 rating |
| Most crowded area | Whitefield — 885 restaurants |

⚠️ **Small-sample trap I caught:** my first "top cuisines" chart showed Cantonese and African food at 4.5+ — but from only 1–2 restaurants each. I fixed it with a 100+ restaurants filter. Always check the sample size behind an average.

## Recommendation

**So the business should…**

- 🏙️ **Open in Jayanagar** — highest-rated area with reasonable costs
- 🍽️ **Serve Continental food** — the highest-rated cuisine (3.89)
- 💰 **Price ₹600–1000 for two** — the highest-rated price band
- 📱 **Always take online orders** — 6× more customer votes

## How I did it

1. Loaded the data in Python (pandas) on Kaggle
2. Cleaned ratings (`"4.1/5"` → 4.1, `"NEW"`/`"-"` → null) and cost (`"₹1,200"` → 1200)
3. Removed duplicate restaurants (same name + address)
4. Compared areas, cuisines and price bands by average rating — with a 100+ restaurant minimum
5. Visualised the results with matplotlib

## Files

- `zomato-bangalore-restaurant-analytics.ipynb` — full analysis with code, outputs and charts
- `README.md` — this file

## Tools

Python (pandas, matplotlib) · Kaggle Notebooks · Power BI dashboard (coming soon)

---

**Akash Surya** — Data Analyst aspirant · [LinkedIn](https://www.linkedin.com/in/akash-surya-15876b330) · [GitHub](https://github.com/akashzayn87-bot)
