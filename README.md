# Project 2: The Android App Market on Google Play

Exploratory Data Analysis of Google Play Store apps and user reviews using Python (`pandas`, `matplotlib`, `seaborn`, `plotly`).

---

## Overview

There are thousands of mobile apps available that are easy to use and can be profitable. In this project, we analyze over 10,000 apps from Google Play across different categories to find patterns related to growth and retention strategies.

**Datasets used:**
- `apps.csv` → Details of applications on Google Play (13 features)
- `user_reviews.csv` → 100 reviews for each app with sentiment scores

---

## What was done

1. **Loaded and cleaned the data**
   - Removed duplicate apps
   - Cleaned special characters from `Installs` and `Price` columns
   - Converted columns to proper numeric types

2. **Explored app categories**
   - Counted number of apps in each category
   - Visualized category distribution

3. **Analyzed app ratings**
   - Calculated average rating
   - Plotted rating distribution

4. **Examined size and price**
   - Relationship between size, price, and ratings
   - Compared free vs paid apps

5. **Category vs Price trends**
   - Identified pricing patterns across popular categories
   - Filtered out junk/expensive apps (>$200)

6. **Paid vs Free popularity**
   - Compared number of installs between paid and free apps

7. **Sentiment analysis of reviews**
   - Merged apps with user reviews
   - Compared sentiment polarity of free vs paid apps

---

## Project Structure

```
├── datasets/
│   ├── apps.csv
│   └── user_reviews.csv
├── The_Android_App_Market_on_Google_Play.ipynb   ← Fully solved notebook
└── README.md
```

## How to Run

1. Open the notebook in Jupyter / VS Code / Google Colab
2. Make sure the `datasets` folder is in the same directory
3. Run all cells (plotly graphs will appear)

---

**Skills used:** Data cleaning, pandas, data visualization, exploratory data analysis
