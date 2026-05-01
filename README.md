# Curated vs. Casual: Identifying Engagement Patterns That Signal Listener Loyalty on Streaming Platforms

## The Business Question

Streaming platforms make a fundamental bet every time they serve a recommendation: do they surface something familiar or something new? Editorial teams curate playlists to drive intentional, deep listening. Algorithms optimize for immediate engagement. But which behavior actually produces a loyal, retained user?

This project analyzes 166,000+ real listening events from Last.fm to identify behavioral signatures that distinguish deeply engaged listeners from casual ones — and what that means for how platforms should think about their recommendation investment.

---

## Hypothesis

Users who exhibit intentional, artist-loyal listening behavior (repeat sessions, deep artist focus, consistent return patterns) represent a meaningfully different engagement profile than users who exhibit high variety, low-repeat behavior — and these profiles have direct implications for churn risk and lifetime value.

---

## Dataset

**Source:** Last.fm scrobble dataset via Kaggle  
**Size:** 166,153 listening events | January 2021  
**Fields:** Username, Artist, Track, Album, Date, Time  

Each record represents a single song play ("scrobble") — giving us true behavioral data at the individual session level.

---

## Methodology

### 1. Behavioral Feature Engineering
Derived per-user engagement metrics from raw scrobble events:
- **Artist concentration ratio** — share of listening time devoted to top 3 artists (high = loyal, low = exploratory)
- **Repeat rate** — proportion of plays that are re-listens to a previously heard track
- **Session frequency** — number of distinct listening sessions per week
- **Artist breadth** — unique artist count relative to total plays
- **Return consistency** — whether users return to the same artists across multiple days

### 2. Listener Segmentation
Clustered users into behavioral personas using K-Means, validated with silhouette scoring. Segments interpreted through a business lens:
- 🎯 **The Loyalist** — deep focus, high repeat, low variety
- 🔀 **The Explorer** — high variety, low repeat, broad artist range
- 📻 **The Passive Listener** — high volume, low engagement depth
- 🌱 **The Occasional** — low frequency, inconsistent patterns

### 3. Engagement & Retention Analysis
- Cohort analysis by listening intensity in week 1 vs. week 4
- Survival-style retention curves by segment
- ANOVA testing across segments for statistical significance
- Time-of-day and day-of-week patterns per segment

### 4. Business Recommendation
Translated findings into a concrete strategic recommendation: which listener segment should platforms prioritize nurturing, and what recommendation strategy best serves each type?

---

## Key Findings

*(To be updated as analysis completes)*

---

## So What? (The Business Recommendation)

*(Full recommendation with supporting charts in the analysis notebook)*

---

## Visualizations

- Listener segmentation scatter plot (artist breadth vs. repeat rate)
- Retention curves by behavioral segment
- Heatmap: listening intensity by day and hour
- Artist loyalty distribution across user base
- Weekly engagement trend by segment

---

## Tech Stack

**Languages:** Python  
**Libraries:** pandas, numpy, matplotlib, seaborn, scikit-learn  
**Visualization:** Power BI / Tableau dashboard  
**Environment:** Jupyter Notebook  

---

## Repository Structure

├── data/
│   └── lastfm_2021.csv
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_segmentation.ipynb
│   └── 04_retention_analysis.ipynb
├── visuals/
├── README.md

---

## About

Built as an independent analytical project to explore user engagement dynamics in music streaming — motivated by genuine curiosity about how listening behavior translates to platform retention strategy.