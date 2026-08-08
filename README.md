# Video Game Sales Analysis

End-to-end analysis of historical video game sales (through 2016) for an online game store, identifying which platforms, genres, and regions are worth targeting in a 2017 marketing campaign.

## Business Question

Ice, an online game store, needed to spot the patterns behind a successful game — which platforms, genres, and audience ratings are worth backing — to plan advertising spend for the following year.

## Data

16,715 games with sales figures (North America, Europe, Japan, other regions), critic and user scores, genre, platform, release year, and ESRB rating.

## Approach

1. **Data cleaning** — standardized column names, fixed data types, handled the `TBD` placeholder and missing values in user/critic scores, engineered a total global sales column
2. **Platform lifecycle analysis** — measured how long platforms stay relevant (6–11 years from launch to decline) to define the right analysis window: **2013 onward**, covering the shift from the previous console generation (PS3, X360, Wii) to the current one (PS4, XOne, WiiU, 3DS)
3. **Exploratory analysis** — sales distribution by platform (box plots), critic/user score correlation with sales, cross-platform comparison of the same title, genre profitability
4. **Regional profiling** — top platforms, genres, and ESRB rating impact separately for North America, Europe, and Japan
5. **Hypothesis testing** — Welch's t-test (chosen over the standard t-test since group variances weren't assumed equal) on two questions:
   - H1: Do Xbox One and PC users rate games the same on average?
   - H2: Do Action and Sports games receive different average user ratings?

## Key Findings

- **PS4 and Xbox One are the only platforms in a clear growth trajectory** in the 2013+ window; the previous generation (PS3, X360, Wii, 3DS) is in steady decline — campaigns on legacy platforms have shrinking returns
- **Game title matters more than platform.** All major platforms show strong sales outliers regardless of median performance, and the same title (e.g. a top multi-platform release) can outsell newer platforms on older consoles — franchise and game quality drive sales more than platform choice alone
- **Critic scores correlate moderately with sales (≈0.41 on PS4); user scores barely do (≈-0.03)** — professional reviews are a better sales signal than user ratings
- **Regional markets are fundamentally different.** North America and Europe both favor consoles, Action/Shooter genres, and Mature-rated titles. **Japan is a distinct market**: the 3DS alone commands nearly half of sales, Role-Playing leads genres, and Teen-rated titles outsell Mature ones — a portable- and RPG-driven market unlike the West
- **Hypothesis tests:** no significant difference between Xbox One and PC user ratings (p ≈ 0.148); a highly significant difference between Action and Sports ratings (p ≈ 1.45 × 10⁻²⁰), with Sports rated consistently lower

## Tools

Python · pandas · NumPy · Matplotlib · SciPy (`scipy.stats`) — Welch's t-test, correlation analysis, box plots

## Files

- `videogame_sales_analysis.ipynb` — full analysis: data cleaning, EDA, regional profiling, and hypothesis testing

---
*Coursework project completed as part of the Data Science MBA program.*
