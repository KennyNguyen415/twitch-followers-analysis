# Predicting Twitch Follower Count from Stream Performance Metrics

**Author:** Kenny Nguyen  
**Date:** November 25, 2025  
**Course:** DATA101 — Project 3

## Research Question

> Can stream performance metrics predict the number of followers a Twitch streamer has?

## Introduction

Twitch is one of the largest live-streaming platforms in the world, home to over 8 million streamers. This project uses data from the top 1,000 Twitch streamers in 2019 to build a multiple linear regression model that predicts follower count from engagement and performance metrics.

The dataset was sourced from [Kaggle](https://www.kaggle.com/datasets/aayushmishra1512/twitchdata) (originally from sullygnome.com) and contains 1,000 observations and 11 variables.

## Repository Structure

```
twitch-followers-analysis/
├── README.md
├── analysis.R          # Full R analysis script
├── data/
│   └── twitchdata-update.csv   # Source dataset (download from Kaggle)
└── .gitignore
```

## Variables

| Variable | Description |
|---|---|
| `followers` | Total follower count (outcome/response variable) |
| `peak_viewers` | Highest number of concurrent viewers on a single stream |
| `stream_time_min` | Total minutes spent streaming |
| `watch_time_min` | Total minutes viewers spent watching |
| `avg_viewers` | Average number of concurrent viewers per stream |

## Methods

1. **Data Cleaning** — lowercase column names, select relevant variables, rename for readability
2. **Exploratory Data Analysis** — five-number summaries, mean summaries, faceted scatter plots with trend lines
3. **Multiple Linear Regression** — `followers` predicted from the four performance metrics
4. **Model Diagnostics** — linearity (Component + Residual plots), independence (Residuals vs. Order), homoscedasticity (Residuals vs. Fitted, Scale-Location), normality (Q–Q plot), leverage (Residuals vs. Leverage), multicollinearity (correlation matrix)
5. **Model Fit** — RMSE calculation

## Key Results

### Regression Coefficients

| Predictor | Estimate | p-value | Significant? |
|---|---|---|---|
| Intercept | 310,500 | < 2×10⁻¹⁶ | ✅ |
| `peak_viewers` | +2.851 | 1.92×10⁻⁹ | ✅ |
| `stream_time_min` | −1.352 | 3.00×10⁻⁸ | ✅ |
| `watch_time_min` | +0.000757 | < 2×10⁻¹⁶ | ✅ |
| `avg_viewers` | +0.039 | 0.99 | ❌ |

### Model Performance

| Metric | Value |
|---|---|
| Adjusted R² | 0.446 |
| RMSE | 597,455 followers |
| F-statistic | 201.7 (p < 2.2×10⁻¹⁶) |

The model explains ~44.6% of the variation in follower count. Peak viewers and watch time positively predict followers; streaming longer is associated with fewer followers. Average viewers was not statistically significant.

### Assumption Checks

| Assumption | Status |
|---|---|
| Linearity | ✅ Largely satisfied |
| Independence | ✅ Satisfied (after early indices) |
| Homoscedasticity | ⚠️ Violated — variance increases with fitted values |
| Normality of residuals | ⚠️ Heavy tails observed in Q–Q plot |
| Multicollinearity | ⚠️ Moderate — `peak_viewers`, `avg_viewers`, `watch_time_min` are correlated |

## Conclusion

Engagement metrics — especially peak viewers and total watch time — are strong positive predictors of follower count. Streaming for longer is negatively associated with followers, suggesting quantity alone isn't what drives growth. The model is stable and usable but leaves ~55% of follower variation unexplained, and some regression assumptions are not fully met.

## Future Directions

- Add predictors like game category or account age
- Explore log-transformations to address heteroscedasticity
- Extend analysis to city vs. highway consistency (city MPG equivalent: compare with 2020+ datasets)

## Dependencies

```r
install.packages(c("car", "dplyr", "tidyverse"))
```

## Data Source

Mishra, Aayush. "Top Streamers on Twitch." Kaggle, 2020.  
https://www.kaggle.com/datasets/aayushmishra1512/twitchdata  
(Original data from sullygnome.com)

## References

- Martin, Roland. "Twitch | Overview, History, & Facts." *Britannica*, 20 Nov. 2023. https://www.britannica.com/topic/Twitch-service
- Mishra, Aayush. "Top Streamers on Twitch." *Kaggle*, 2020. https://www.kaggle.com/datasets/aayushmishra1512/twitchdata
- Shear, Emmett. "16 Years of Twitch." *Twitch Blog*, 16 Mar. 2023. https://blog.twitch.tv/en/2023/03/16/16-years-of-twitch/
