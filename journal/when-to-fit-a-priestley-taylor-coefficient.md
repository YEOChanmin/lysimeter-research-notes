# When should I fit a Priestley–Taylor coefficient?

**Reading Gao et al. (2024) · Plants 13, 1579** · [Paper and DOI](https://doi.org/10.3390/plants13111579)

## From a wet-surface benchmark to a crop season

Priestley and Taylor gave me a reason to keep 1.26 as a benchmark when the energy inputs can be estimated. Gao and colleagues ask a different question in an unheated solar greenhouse. If the water loss of a tomato crop is measured in one season, can a coefficient fitted there predict loss in later seasons? This question matters for lettuce because fitting a coefficient and collecting evidence that it transfers are two separate uses of a water record. [Earlier reading on Equation 14](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-energy-belongs-in-a-priestley-taylor-estimate.md) · [Gao et al., §2.2](https://www.mdpi.com/2223-7747/13/11/1579)

## Where the fitted coefficient comes from

Three weighing lysimeters, each with a surface of 1 m² and six tomato plants, provided the crop evapotranspiration (ET) reference. A net radiometer measured net radiation and heat-flux plates measured heat flow in the soil. Equation 2 scales equilibrium evaporation by α. Rearranging it gives **α = λET / [Δ/(Δ + γ) × (Rₙ − G)]**. Here λET is measured water loss expressed as energy flux, Δ is the slope of the saturation vapour-pressure curve, and γ is the psychrometric constant. Numerator and denominator must cover the same interval in matching energy units. A small denominator makes the inferred α especially sensitive to errors in either flux. [Equation 2 and Figure 2, p. 4](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=4) · [Measurements, §3.2](https://www.mdpi.com/2223-7747/13/11/1579)

## A calculation with the printed curve

The authors derived α from the 2016 measurements and fitted a curve against days after transplanting, denoted by x. In Figure 2 the rounded curve is **α = −0.0001x² + 0.0162x + 0.6723**, with R² = 0.47. At day 20 it gives **0.9563**. At day 80 it gives **1.3283**. The second estimate exceeds 1.26 even though the first falls below it. These are evaluations of the printed fit, not observations at those dates. The spread around the curve leaves room for daily variation that the calendar cannot explain. [Figure 2](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=4)

## What survived a change of year?

The four evaluation years were 2017, 2019, 2020 and 2021. Over the full growing period, Table 7 reports R² = 0.91 and RMSE = 0.51 mm per day for predicted ET. Figure 2’s R² of 0.47 describes how well days after transplanting explained variation in α inferred from the 2016 evapotranspiration measurements. The predictions in Table 7 also use daily available energy measured in the evaluation years, so the R² of 0.91 between predicted and measured ET reflects the performance of the full model. The stage results give another reason to keep the denominator in view. Across the four years, initial-stage RMSE was 0.38 mm per day and average relative error was 33.68%. At midseason they were 0.67 mm per day and 17.60%. Lower absolute error can coexist with higher relative error when crop water use is small. The study describes a daytime comparison and gives 08:00–17:00 for its meteorological series. I would match that time boundary before comparing a 24-hour pot total. [Figure 5 and §4.2](https://www.mdpi.com/2223-7747/13/11/1579) · [Table 4, p. 12](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=12) · [Table 7, p. 15](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=15)

## Which model would I choose just after planting?

Gao et al. define the initial stage of their greenhouse tomato crop as the period from planting to roughly 10% ground cover. I compared the RMSE of daily evapotranspiration estimates for that stage with the result for the full season. Both comparisons use the authors’ “4 years” rows for 2017, 2019, 2020 and 2021. [Stage definition in §2.3](https://www.mdpi.com/2223-7747/13/11/1579)

| Evaluation period | Priestley–Taylor (PA-PT) | Crop coefficient (PA-CC) | Lower reported RMSE |
| --- | ---: | ---: | --- |
| Initial stage | 0.38 mm/day | 0.28 mm/day | PA-CC by 0.10 mm/day |
| Full season | 0.51 mm/day | 0.57 mm/day | PA-PT by 0.06 mm/day |

The ranking can change when later days enter the calculation. Equation 19 gives more weight to large misses by squaring each daily error. These summaries alone cannot tell me which days drove the reversal or whether the differences are statistically significant. [Table 4, p. 12](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=12) · [Table 5, p. 13](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=13) · [Table 7, p. 15](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=15)

One check remains open. For **2019 alone**, Table 4 gives PA-PT stage RMSEs of 0.43, 0.63, 0.66 and 0.66 mm/day. Table 7 gives **0.36 mm/day** for the season. If the four stages cover the same daily errors exactly once, the seasonal mean squared error is a weighted average of the four squared RMSEs, with weights proportional to the number of days. Its square root must fall between the smallest and largest stage RMSEs. Rounding to two decimals cannot explain a value below 0.43 by this much. I would need the dates and daily errors behind both tables to resolve the discrepancy. [Equation 19, p. 8](https://www.mdpi.com/2223-7747/13/11/1579/pdf?version=1717684921#page=8)

In [my first lettuce cycle](what-changed-when-i-replaced-the-lux-conversion.md), revising the light input brought the estimates closer to the measured cycle total, yet daily agreement remained weak. For a new cycle, I would define the early stage before scoring, compare models on the same days and check that the stage counts and sums of squared errors reproduce the full-season RMSE.

## What would justify fitting a coefficient for lettuce?

I would keep a fixed 1.26 calculation as a comparator and use matched net radiation, substrate heat flux, air temperature and an area-normalized pot water balance. I would define whether the reference includes substrate evaporation, align irrigation and drainage with the interval, and document the chosen surface area. I would fit a lettuce coefficient on one growing cycle and evaluate both versions on a separate cycle. My decision would depend on signed bias and absolute error by growth stage, alongside the uncertainty of the weighing reference. A curve that improves only its fitting cycle would remain exploratory. If the energy observations are missing, light readings alone cannot support this comparison.
