# Amazon-customer-sentiment-analysis-

End-to-end NLP project: data cleaning, sentiment classification, and interactive Power BI dashboard.

---

## Project Overview

This project analyzes 18,388 Amazon product reviews from 138 countries to classify customer sentiment (Positive / Neutral / Negative), identify behavioral patterns, and visualize key insights through a two-page interactive Power BI dashboard.

The analysis reveals a critical finding: 74.67% of reviews are Negative, with an average rating of only 1.95 / 5, highlighting major areas for product and service improvement.

---

## Dashboard Preview

| Page 1 — Overview | Page 2 — Deep Dive |
|---|---|
| KPI cards, sentiment distribution, country breakdown, yearly trend | Keyword analysis, monthly trend, rating distribution, slicers |

---

## Key Insights

| Metric | Value |
|---|---|
| Total Reviews | 18,388 |
| Negative Rate | 74.67% |
| Positive Rate | 21.40% |
| Neutral Rate | 3.93% |
| Average Rating | 1.95 / 5 |
| Total Countries | 138 |
| Top Country | US (8,413 reviews) |

- US + GB account for approximately 80% of all reviews
- Review volume grew significantly after 2020
- Top negative keywords: worst, poor, horrible, account, cancel, useless
- Top positive keywords: great, quickly, love, excellent, best
- Neutral keywords (however, okay, decent) reveal mixed customer experiences

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Data processing and modeling |
| pandas, numpy | Data cleaning and manipulation |
| NLTK | Stopword removal, lemmatization |
| scikit-learn | TF-IDF, Logistic Regression, Naive Bayes |
| matplotlib, seaborn | EDA visualizations |
| WordCloud | Keyword visualization |
| Power BI Desktop | Interactive dashboard |

---

| Logistic Regression | ~87% | Best overall, class_weight='balanced' |
| Multinomial Naive Bayes | ~82% | Fast, good baseline |
