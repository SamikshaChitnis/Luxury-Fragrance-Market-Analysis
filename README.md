# Luxury Fragrance Market Analysis — Sentiment & Performance Metrics

## Problem Statement
Luxury fragrances are expensive, and buyers rely heavily on online reviews to decide what to "blind buy". Reviews are unstructured text, making it hard to compare products on what actually matters: longevity, projection, value and versatility.

## Objective
Build an automated, NLP-based comparative study of **Dior Sauvage**, **Creed Aventus** and **Bleu De Chanel** that converts raw review text into sentiment scores and a 5-pillar performance scorecard, then recommends the best product for each use case.

## Dataset
- **Source:** Verified-purchase style user reviews, stored as CSV files (one per product)
- **Records:** 434 reviews (Creed Aventus 146, Dior Sauvage 144, Bleu De Chanel 144)
- **Features:** `user`, `rating`, `review_text`
- **Average Rating:** Dior Sauvage 4.08 · Bleu De Chanel 3.53 · Creed Aventus 2.77

## Project Structure
```
Luxury-Fragrance-Market-Analysis/
├── Creed_Aventus.csv                          # Creed Aventus reviews
├── Dior_Sauvage.csv                           # Dior Sauvage reviews
├── Bleu_De_Chanel.csv                         # Bleu De Chanel reviews
├── Sentiment_Analysis_Luxury_Perfumes.ipynb   # Full analysis
└── README.md
```

## Approach
1. **Data Loading** — Read the three review CSVs and merge them into one DataFrame with a `Product` column.
2. **Domain Lexicon** — Build custom positive/negative word lists using fragrance terminology (e.g. *beast mode*, *sillage*, *watered down*).
3. **Sentiment Scoring** — Score each review with a lexicon-based method that handles negation ("not good", "no longevity").
4. **Feature Mapping** — Map keywords to metrics: Longevity, Projection, Value for Money, Authenticity, Blind-Buy Safety, Scent Profile.
5. **5-Pillar Scorecard** — Average sentiment per pillar, clamped to [-1, 1] and rescaled to a 0–10 score.
6. **Visualization** — Compare products across all pillars with Matplotlib / Seaborn.
7. **Conclusion** — Rank products and produce a recommendation per use case.

## Results

| Product | Verdict | Key Score |
|---|---|---|
| **Dior Sauvage** | Performance King & overall winner (98.2% approval) | Longevity 10/10, Projection 10/10 |
| Bleu De Chanel | Office specialist, safest blind buy | Versatility 9.5/10 |
| Creed Aventus | Risky buy — batch inconsistency and price | Value 0/10 |

## Key Insights
- **Performance:** Dior Sauvage dominates longevity and projection; reviewers frequently describe it as "beast mode".
- **Safety:** Bleu De Chanel scores highest on versatility — professional, classy and non-offensive.
- **Value:** Creed Aventus has the weakest value sentiment, driven by price and complaints about inconsistent batches.
- **Limitation:** The lexicon approach is transparent but simple; sarcasm and context can be mis-scored.

## Tech Stack
- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- NLTK
- Jupyter Notebook

## Author
Samikha Chitnis
```
