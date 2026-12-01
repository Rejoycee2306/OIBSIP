# Unveiling the Android App Market: Google Play Store Analysis

**Oasis Infobyte Data Analytics Internship | Level 2, Task 4**

**Intern:** Eseonu Rejoice Adaeze

---
## Project Overview

This project combines the Google Play Store app listing dataset with a user-review dataset. The analysis covers data quality and cleaning, category and genre distribution, estimated installs, app ratings, app size, pricing, relationships among numeric variables, and sentiment analysis using VADER. The project ends with three data-driven insights for a developer planning to launch a new app.

---
## Table of Contents
1. [Objectives](#objectives)
2. [Dataset](#dataset)
3. [Tools and Libraries](#tools-and-libraries)
4. [Project Structure](#project-structure)
5. [Methodology](#methodology)
6. [Key Findings](#key-findings)
7. [Charts](#charts)
8. [Conclusion: Three Data-Driven Insights](#conclusion-three-data-driven-insights)
9. [Limitations](#limitations)
10. [How to Run](#how-to-run)

---

## Objectives
- Clean a messy dataset of Play Store apps and a separate dataset of user reviews.
- Explore app categories to see where competition and demand sit.
- Analyse ratings, app size, installs and pricing, including an estimate of paid-app revenue.
- Classify user reviews as positive, negative or neutral with VADER, and compare sentiment across categories.
- Turn the findings into practical insights for a new app developer.

## Dataset
Source: L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: https://www.kaggle.com/lava18/google-play-store-apps

| File | Rows | Columns | Description |
|---|---|---|---|
| `googleplaystore.csv` | 10,841 | 13 | App details: category, rating, reviews, size, installs, type, price, content rating, genres, last updated, versions |
| `googleplaystore_user_reviews.csv` | 64,295 | 5 | App name, translated review, sentiment label, polarity, subjectivity |

## Tools and Libraries
Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, Plotly Express, VADER (`vaderSentiment`), TextBlob.

## Project Structure
```
DataAnalytics-L2-PlayStoreAnalysis/
|-- Playstore_Analysis.ipynb              # Full analysis: code, charts, written observations
|-- googleplaystore.csv                   # Apps dataset
|-- googleplaystore_user_reviews.csv      # Reviews dataset
|-- Data_documentation_report.pdf     # Detailed project report
|-- charts/                          # Key charts and outputs
|-- README.md
```

## Methodology

### 1. Data cleaning
| Issue found | Action |
|---|---|
| One row with a Rating of 19 and values shifted one column to the left | Dropped (could not be repaired reliably) |
| 483 exact duplicate rows | Removed |
| Same app listed more than once (1,181 repeated app names) | Kept the row with the most reviews |
| Installs, Price, Last Updated stored as text | Converted to numbers and dates |
| Size stored as `19M`, `201k` or "Varies with device" | Converted to MB in `Size_MB`; "Varies with device" left as NaN |
| One missing Type | Rebuilt from Price (above 0 is Paid, otherwise Free) |
| Category names in uppercase with underscores | Cleaned and title-cased |

**Result:** 10,841 rows reduced to 9,659 (1,182 rows removed). Missing ratings were kept, not filled, to avoid inventing opinions.

### 2. Analysis
- **Category analysis:** top categories and genres by number of apps, total installs, and installs per app (demand versus competition).
- **Ratings:** distribution, boxplot, and average rating by category (categories with at least 30 rated apps).
- **Size, installs and reviews:** scatter plots with log scales and Spearman correlations, plus a correlation matrix.
- **Pricing:** free versus paid split, price percentiles, and estimated revenue by category (price x installs).
- **Sentiment analysis:** VADER scores on 29,692 reviews, compared with the file's labels, with cutoffs from 0.05 to 0.5 tested.
- **Sentiment by category:** reviews joined to apps on the App name (28,250 reviews matched, 95.1%).
- **Interactive charts:** two Plotly charts (categories by number of apps, and average rating versus number of apps).

## Key Findings
- **Competition:** Family holds 19.4% of all apps, more than Game (9.8%) and Tools (8.6%) combined.
- **Demand:** Game leads in total installs (13.5B), followed by Communication (11.0B) and Tools (8.1B). Communication has the highest installs per app (35.04M).
- **Ratings:** the median rating is 4.3, and category averages range only from 3.98 (Dating) to 4.44 (Events).
- **Correlations (Spearman):** Reviews and Installs 0.97, Size and Installs 0.31, Price and Installs -0.23, Rating and Installs 0.03.
- **Pricing:** 7.8% of apps are paid. The median free app has 100,000 installs versus 1,000 for paid apps. Half of paid apps cost $2.99 or less.
- **Sentiment:** VADER agreed with the file labels on 76.5% of reviews. Video Players (31.9%) and Social (31.5%) have the highest share of negative reviews.

## Charts
![Top10cat](charts/Top10cat.png)
![Top10CatInstall](charts/Top10CatInstall.png)
![Genres](charts/Genres.png)
![RatingsDist](charts/RatingsDist.png)
![Subplots](charts/Subplots.png)
![AvgRatingCat](charts/AvgRatingCat.png)
![SizevsInstall](charts/SizevsInstall.png)
![ReviewsvsInstalls](charts/ReviewsvsInstalls.png)
![Heatmap](charts/Heatmap.png)
![FreevsPaid](charts/FreevsPaid.png)
![EstimatedRev](charts/EstimatedRev.png)
![VADER](charts/VADER.png)
![SentimentbyCategory](charts/SentimentbyCategory.png)
![PlotlyAvgRatingbyCat](charts/PlotlyAvgRatingbyCat.png)
![PlotlyTop15Categories](charts/PlotlyTop15Categories.png)

## Conclusion: Three Data-Driven Insights
1. **Choose a category by demand per app, not by how many apps it has.** Family has the most apps (1,875) but ranks 4th in total installs (6.2B), while Communication (35.04M installs per app), Video Players (23.98M) and Social (22.96M) have the highest demand per app.
2. **Launch free and monetise through ads or in-app purchases.** Only 7.8% of apps are paid, and the median free app has 100,000 installs compared with 1,000 for paid apps.
3. **Reliability and reviews matter more than size or rating alone.** Ratings barely affect installs (0.03), while reviews track installs closely (0.97). Video Players and Social draw the most complaints, so developers should investigate recurring user complaints and differentiate their products by solving existing pain points.

## Limitations
- Installs are minimum bucket values (e.g. "10,000+" counted as 10,000), so install and revenue figures are estimates.
- Estimated revenue ignores Google's commission and in-app purchases.
- Only a sample of apps have reviews, so sentiment describes the reviewed apps, not the whole store.
- VADER tends to label Negative and Neutral reviews as Positive, so positive shares may be slightly optimistic.
- The dataset is a snapshot of the Play Store (updates up to 2018).
- Correlation does not prove causation.

## How to Run
1. Clone or download this folder and keep the notebook and both CSV files together.
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly textblob vaderSentiment
   ```
3. Open `Playstore_Analysis.ipynb` in Jupyter and choose **Kernel > Restart & Run All Cells**.
   
---
*Dataset credit: L. Gupta, "Google Play Store Apps," Feb 2019. [Online]. Available: https://www.kaggle.com/lava18/google-play-store-apps. This project was completed for educational purposes as part of the Oasis Infobyte internship.*
