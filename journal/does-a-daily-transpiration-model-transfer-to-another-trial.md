# Does a daily transpiration model transfer to another trial?

**Reading Friedman et al. (2026) · Plant, Cell & Environment 49, 410–429** · [Paper and DOI](https://doi.org/10.1111/pce.70222) · [Correction to Table 3](https://doi.org/10.1111/pce.70434)

## When plant mass becomes an input

Chen estimated harvest mass from images. In this greenhouse study, plant mass was one of the predictors and the target was the mass of water transpired per plant over a day. An image estimate of shoot weight would introduce another measurement step. Its ability to predict transpiration in a new lettuce crop needs its own test. [Earlier note on harvest weight](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-more-camera-views-add-to-a-lettuce-weight-estimate.md) · [Original study, Table 1](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70222)

## What constitutes a new observation?

The researchers sealed the soil surface of pots to limit evaporation and used weighing lysimeters to derive daily transpiration. They obtained 6,115 daily observations from 269 tomato and cereal plants, generally followed for three to four weeks. Table 1 describes net plant weight calculated at 4 am after the soil reached field capacity. A whole pot weighed after drainage includes other mass, so I would document how an equivalent plant input was obtained. [Methods and Table 1](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70222)

The authors set aside entire experiments accounting for 805 daily observations (400 tomato and 405 cereal). Of the remaining 5,310 observations, they used 4,779 for five-fold tuning to choose model settings. Table 3 reports a separate ten-fold evaluation on the development data. For Table 4, the team trained the final models on all 5,310 development observations and tested them on the 805 held out. Section 2.5.1 says four experiments were held out, while the Figure 5 caption says five. I use the observation count from the methods and leave the experiment count unresolved. [Methods, sections 2.5.1 and 2.7, and results, sections 3.1–3.2](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70222)

## Read the corrected comparison

In the ten-fold results, mean RMSE was 104.51 g for a decision tree, 86.93 g for random forest, 85.19 g for XGBoost and 84.63 g for the neural network. The February 2026 correction retained the scores and changed the Tukey HSD letters. For both RMSE and R², the decision tree forms group a and the other three share group b. The runtime column has a different grouping. The small numerical advantage of the neural network over XGBoost in cross-validation does not establish superior accuracy. [Corrected Table 3](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70434)

## Two comparisons on the same page of my notebook

For XGBoost, moving from cross-validation to held-out experiments raised RMSE from 85.19 to 88.41 g, a **3.22 g increase**. Its R² fell from 0.89 to 0.82. Holding the test observations fixed gives a different comparison. On the holdout set, the neural network had an RMSE of 106.00 g, **17.59 g above** XGBoost. In cross-validation it had scored 0.56 g lower. The authors report an overall p value of 0.15 for the comparison of model residuals on the holdout set, where all four models share the same Tukey letter. They give no significance test for the 3.22 g change across evaluations. The holdout experiments were cooler and had a different crop mix. A test on a new lettuce cycle would be needed to estimate the error for that crop. [Results, section 3.2 and Table 4](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70222)

How far off was a daily prediction? For XGBoost, the mean absolute difference between predicted and measured transpiration on the holdout set was **66.71 g** (MAE). Squaring each error before averaging and then taking the square root gives **88.41 g** (RMSE), which puts more weight on larger misses. To find out whether the model tends to overpredict, I would also look at the mean signed difference, prediction minus measurement. [Table 4, XGBoost row](https://onlinelibrary.wiley.com/doi/full/10.1111/pce.70222)

## What I would know at prediction time

A retrospective estimate can use the measured daily light integral. A forecast issued in the morning would instead need a lighting schedule or a forecast available at that hour. I would choose the issue time first, keep plants and entire crop cycles together when splitting the data, and evaluate against independently defined daily transpiration from eligible pots. A previous-day baseline on the same test days would give the model a useful comparison. I would report RMSE in grams, signed bias and the number of plants, with a declared rule for days lacking the previous day's value.
