# Steam Marketplace Analysis

An exploratory data analysis of over **150,000 Steam games** examining how pricing, genre, game mode, and release date relate to game popularity.

Using Python and pandas, we screened and cleaned a Kaggle dataset containing 42 variables, evaluated the reliability of several popularity metrics, and used descriptive statistics to identify trends across the Steam marketplace.

**[View Analysis Report](https://github.com/tiayson/steam-marketplace-analysis/blob/main/steam_marketplace_report.pdf) · [View Python Notebook](https://github.com/tiayson/steam-marketplace-analysis/blob/main/steam_marketplace_analysis.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/tiayson/steam-marketplace-analysis/blob/main/steam_marketplace_analysis.ipynb)**

## Key Findings

| Area | Finding |
|---|---|
| Free vs. paid games | Free games averaged 34% more reviews, yet only 26.9% received at least one review compared with 59.7% of paid games. |
| Game modes | Multiplayer action games averaged 3.7 times as many reviews as single-player action games, despite similar medians of 7 and 5 reviews. |
| Release date | Older games received more reviews on average, even when accounting for time since release. |
| Metric correlation | Positive review counts showed strong correlations with recommendations (0.91) and estimated ownership (0.74). |

The differences between average and median review counts highlight how exceptionally popular games can influence marketplace statistics. For developers evaluating comparable titles, median review counts may provide a more representative benchmark.

## Data Screening and Cleaning

- Screened 42 variables for missing values, duplicate records, inconsistent data types, and outliers.
- Standardized release dates and converted ownership estimates into numerical ranges.
- Investigated suspicious prices against Steam store listings.
- Categorized games into price tiers and created subsets for specific analyses.
- Evaluated the reliability of playtime, ownership, and review metrics.

Approximately 94% of games reported zero average lifetime playtime, including highly reviewed titles such as Counter-Strike 2 and Dota 2. Given these inconsistencies, we selected total review counts as our primary proxy for popularity.

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data processing and statistical analysis |
| pandas | Data screening, cleaning, transformation, and aggregation |
| KaggleHub | Dataset retrieval |
| Google Colab | Notebook development and execution |
| Git and GitHub | Version control and collaborative development |

## Project Contributions

This project was completed collaboratively for BUS 3392A at California Polytechnic State University, San Luis Obispo.

**Theo Ayson**

- Conducted initial data screening and quality assessment.
- Evaluated the reliability of potential popularity metrics.
- Analyzed game popularity, pricing, genres, and game modes.

**Keanu Widjaja**

- Analyzed differences between older and newer releases.
- Examined correlations between reviews, recommendations, and estimated ownership.

**Shared Responsibilities**

- Data cleaning and transformation.
- Version control using Git CLI, separate branches, pull requests, and merge conflict resolution.
- Preparation of the final analysis report.

## Repository Contents

| File | Description |
|---|---|
| [steam_marketplace_analysis.ipynb](https://github.com/tiayson/steam-marketplace-analysis/blob/main/steam_marketplace_analysis.ipynb) | Complete Python notebook containing data screening, cleaning, and analysis. |
| [steam_marketplace_report.pdf](https://github.com/tiayson/steam-marketplace-analysis/blob/main/steam_marketplace_report.pdf) | One-page report summarizing findings and supporting statistics. |

## Dataset and Reproducibility

**Source:** [Steam Games Dataset — Kaggle](https://www.kaggle.com/datasets/hubertsidorowicz/steam-games-dataset-daily-updates)

The notebook retrieves the dataset through KaggleHub and can be executed directly in Google Colab.

The dataset is updated daily. Findings presented here reflect the December 2026 analysis of 154,488 games and may vary with subsequent imports.
