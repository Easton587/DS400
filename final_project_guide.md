# DS 400 Bayesian Statistics – Final Project Proposal

**Name:** Easton Wright

**Date:** November 17, 2026

------------------------------------------------------------------------

Fill this out before you start on your analysis. Write your answers under each question. A few sentences is fine for most of them. Be specific, though: "I'll look at flight loads" is too vague, but "I'll model the relationship between ticket price and available seats 2 days before departure" is better.

Download this file and add it to your DS400 Repository, then edit right in the github browser or in R Studio.

------------------------------------------------------------------------

## 1. My research question

What do you want to find out? Phrase it as a question. Mention the place and time period if they are relevant.

<!-- Write your answer below this line -->

How do monthly visitor arrivals to Hawaiʻi vary by island (Oʻahu, Maui, Kauaʻi, Hawaiʻi Island) and by month from January 2015 through December 2024, and how much did the August 2023 Maui wildfire change Maui's arrivals relative to what the other islands' seasonal patterns would predict?

------------------------------------------------------------------------

## 2. The dataset(s) I will use to approach my research question

List each dataset and where it comes from (agency, website, link). Note the format (ex .csv)

<!-- Write your answer below this line -->

- **Hawaiʻi Tourism Authority / DBEDT monthly visitor statistics, Island Highlights.** The state's monthly statistics page offers island-level files for Oʻahu, Hawaiʻi Island, Maui County, Maui, Molokaʻi, and Kauaʻi, as Excel (.xlsx) files. Final monthly statistics for 2024 and earlier years are available from the Tourism Data Warehouse page linked from this page, while 2025 and 2026 data are preliminary. Link: <https://dbedt.hawaii.gov/visitor/dims/> (I will export the island-level monthly arrivals to .csv in R.)

- **Optional second source:** HTA/DBEDT annual visitor research reports (PDF reports and Excel .xlsx tables), used to check my monthly totals and add context. Link: <https://hta.hawaii.gov/research/annual-visitor-research-reports/>

------------------------------------------------------------------------

## 3. The specific bayesian model I will use to answer my research question

What methods will you actually run? For example, bayesian logistic regression, naive bayes, etc.

<!-- Write your answer below this line -->

A hierarchical Bayesian negative binomial regression (log link), fit with `brms` or `rstanarm`, with monthly arrivals as the outcome. It would include:

- a random intercept for island

- month-of-year effects that vary by island (partial pooling across islands)

- an indicator for the COVID period (2020–2021)

- an indicator for the post-wildfire period (starting August 2023), with the wildfire effect allowed to differ for Maui

I will use weakly informative priors, check convergence (R-hat, trace plots) and posterior predictive checks, and compare against no-pooling and complete-pooling versions with LOO. The negative binomial handles the overdispersion that arrival counts usually show. Because there are only four islands, I will also compare the random-intercept model against treating island as a fixed effect, since the between-island variance is hard to estimate from so few groups.

------------------------------------------------------------------------

## 4. 3-5 peer-reviewed publications or news articles surrounding my research question

Give the link below. Add a sentence or two on why each source is relevant to your project.

<!-- Write your answer below this line -->

1.  Andrews & Kimpton (2023), "Econometric Forecasting of Tourist Arrivals Using Bayesian Structural Time-Series," *Economic Papers*: <https://ideas.repec.org/a/bla/econpa/v42y2023i2p200-211.html>. It presents Bayesian structural time series as a forecasting tool for tourism, estimating trend and seasonality that change over time, which supports using a Bayesian approach for tourist arrivals.

2.  Yan, H., Yan, X., & Sun, L. (2025), “Generalised linear regression GARMA model adopted in Denmark’s tourism industry,” *PLOS One*, 20(8): <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12373212/>. It models seasonal tourism counts (Danish hotel room rentals) using Bayesian estimation in Stan, which supports both my month-of-year effects and my choice of a Bayesian count model.

3.  Maui Now (Sept. 22, 2023), UHERO's post-wildfire forecast: <https://mauinow.com/2023/09/22/uhero-wildfires-deliver-heavy-blow-to-maui-economy-rebuilding-challenges-detailed/>. UHERO reported that visitor arrivals plunged by nearly three-quarters in the early days after the fire, which motivates the wildfire indicator for Maui.

4.  Maui Now (May 15, 2026), UHERO's second-quarter forecast: <https://mauinow.com/2026/05/15/maui-fire-survivors-to-see-settlement-money-but-not-better-off-economist-says/>. It describes Maui's tourism recovery continuing and projects the strongest tourism growth in the state for 2026, which tells me whether the post-fire effect should fade over time.

5.  HTA/DBEDT 2024 Annual Visitor Research Report, available from the HTA Annual Visitor Research Reports page: <https://hta.hawaii.gov/research/annual-visitor-research-reports/>. It is the official source behind my data and a way to sanity-check my monthly totals.
