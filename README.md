# Netflix Content Analysis

## Overview
Exploratory analysis of 8,807 Netflix titles (movies and TV shows)
to understand Netflix's content strategy, genre preferences, country
distribution, audience targeting, and growth trajectory from 2008–2021.

## Key Findings
| Insight | Detail |
|---|---|
| Movies dominate at 70% | But TV Shows growing faster post-2019 |
| India is Netflix's #2 market | After USA, ahead of UK and Canada |
| Adult content = 55%+ of catalogue | Netflix targets adults, not families |
| Average movie runtime: ~100 min | Most cluster between 80–110 minutes |
| 2019 was peak content year | Additions dropped sharply post-COVID |
| Indian Drama grew 400%+ (2017–2020) | Reflects Netflix's India investment |

## Visualisations
- Movies vs TV Shows donut chart
- Content additions per year by type
- Top 10 countries by content volume
- Top 15 genres (after exploding multi-genre column)
- Age rating distribution
- Movie duration histogram + TV show seasons
- Word cloud from 8,800+ descriptions
- India spotlight: growth + genre breakdown

## Tools and Skills
- **Python** — Pandas, Matplotlib, Seaborn, WordCloud
- **Skills:** Text column manipulation, str methods, explode() for
  multi-value columns, regex extraction, histogram analysis, subplots

## Dataset
[Netflix Movies and TV Shows — Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## How to Run
1. Download `netflix_titles.csv` from Kaggle
2. Run `!pip install wordcloud` in first cell if needed
3. Upload CSV to Google Colab and run all cells
