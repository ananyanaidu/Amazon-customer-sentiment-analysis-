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

## Project Structure

```
amazon-sentiment-analysis/
|
|-- Amazon_Reviews.csv          # Raw dataset (21,214 rows)
|-- df_final_clean.csv          # Cleaned main dataset
|-- monthly_sentiment.csv       # Monthly sentiment aggregation
|-- country_sentiment.csv       # Country-level sentiment breakdown
|-- top_keywords.csv            # Top 20 keywords per sentiment class
|
|-- amazon_sentiment.ipynb      # Full Jupyter notebook (6 phases)
|
|-- dashboard/
    |-- amazon_dashboard.pbix   # Power BI file
    |-- page1_overview.jpg      # Dashboard screenshot
    |-- page2_deepdive.jpg      # Dashboard screenshot
```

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

## How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/amazon-sentiment-analysis.git
cd amazon-sentiment-analysis
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk wordcloud
```

3. Run the notebook

Open amazon_sentiment.ipynb in Google Colab or Jupyter and run all cells top to bottom.

4. View the dashboard

Open dashboard/amazon_dashboard.pbix in Power BI Desktop.

---

## Notebook Phases

| Phase | Description |
|---|---|
| 1 - Setup | Library imports, dataset loading |
| 2 - Cleaning | Rating extraction, sentiment labeling, text preprocessing |
| 3 - EDA | Sentiment distribution, rating chart, country analysis, WordClouds |
| 4 - Modelling | TF-IDF vectorization, Logistic Regression vs. Naive Bayes |
| 5 - Evaluation | Classification report, confusion matrix, top feature coefficients |
| 6 - Export | 4 CSV files ready for Power BI ingestion |

---

## Model Performance

Both models were trained on an 80/20 stratified split with TF-IDF (10,000 features, bigrams).

| Model | Accuracy | Notes |
|---|---|---|
| Logistic Regression | ~87% | Best overall, class_weight='balanced' |
| Multinomial Naive Bayes | ~82% | Fast, good baseline |
