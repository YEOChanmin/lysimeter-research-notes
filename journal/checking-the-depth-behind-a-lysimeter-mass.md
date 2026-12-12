# What water depth does a 12 g change represent?

**A reading of Misra, Padhi and Payero (2011) · Mini-lysimeter calibration**

## A second question for a pot scale

In the LysipheN study, a seedling's daily loss could approach the mass change its scale could resolve. That left me with a question about my own reporting. Suppose I know how closely a scale recovers an applied weight in grams. What else do I need before I can express that result as a depth of water? Misra and colleagues give both the calibration evidence and the surface area, so their calculation can be checked. [Earlier note on seedling water loss](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/can-a-pot-scale-resolve-a-seedlings-water-loss.md) · [Original paper, *Journal of Hydrology* 406, 113–118](https://doi.org/10.1016/j.jhydrol.2011.06.009)

## How the load test worked

The authors built twelve weighing units for separate planted pots, each with a 20 kg load cell connected to a shared logger through a multiplexer. They examined the time needed for the signal to settle, excitation voltage, temperature and the direction in which the load changed. In the hysteresis test, five cells were taken through six known loads on the way up and down. Repeating a reading at one load tests short-term variability. Returning to that load from the opposite direction also tests whether the loading history matters. [Methods §§2.1–2.3 and results §3.1, author manuscript](https://research.usq.edu.au/download/fe4bdbc90c18140142f6960e8f8ec6de25e53ede70aa8cb98a34ba3620eaac52/221177/Misra_Padhi_Payero_JOH_v406n1-2_AV.pdf)

## What the residuals reveal

| Evidence | What I take from it |
| --- | --- |
| Figure 1 compares four-point loading with six-point loading and unloading. The four-point fit left deviations of about ±60 g across the tested loads. | I would plot error in grams against load even when the fitted line looks straight. |
| Cell 7 stood out in the six-point calibration. After fitting an additional correction for that cell, the authors report deviations within ±12 g across the cells in Figure 2b. | This describes agreement on the calibration data. The correction needs another loading sequence before I can judge its performance on new measurements. |

The distinction matters for a daily water loss calculated from two weighings. A constant offset can cancel when readings are subtracted. A load-dependent error or an offset that drifts during the day can survive the subtraction. A bound on residuals from individual weighings does not by itself give a detection limit for the difference. [Results §3.2, Figures 1–2 and Table 4](https://doi.org/10.1016/j.jhydrol.2011.06.009)

## A unit check on the published numbers

The discussion on p. 117 associates **±12 g** with **0.027 mm** over a soil surface of **441.3 cm²**. I checked the magnitude using a water density of approximately **1 g/cm³**. Twelve grams occupy about 12 cm³. Because cm³ divided by cm² leaves cm, the final step is to multiply by ten to express the depth in millimetres. Dividing by 441.3 cm² gives **0.0272 cm**, or **0.272 mm**. As a reverse check, a depth of 0.027 mm over that area would contain about **1.19 g** of water. The printed depth and the depth calculated from the stated mass and area differ by a factor of about ten. I cannot determine which quantity the authors intended from that passage. [Discussion §4, published version](https://doi.org/10.1016/j.jhydrol.2011.06.009) · [Same passage in the author manuscript, p. 7](https://research.usq.edu.au/download/fe4bdbc90c18140142f6960e8f8ec6de25e53ede70aa8cb98a34ba3620eaac52/221177/Misra_Padhi_Payero_JOH_v406n1-2_AV.pdf#page=7)

## What I would record for my own pots

I would retain the measured mass change in grams beside the chosen area, its physical meaning and the resulting depth. Pot surface area can answer a water-balance question. Leaf area answers a different question about water use per unit of foliage. I would name the denominator before comparing two plants.

For a local check, I would reserve an independent loading and unloading sequence near the working mass of each pot. I would report the signed error and the largest absolute error on that sequence, then try gradual removals and a stable reference load over the reporting interval. I would specify the smallest loss that matters before evaluating those records. The field I would copy into my notebook from this paper is the error in grams at each known load. The depth threshold for my setup still has to be established.

On 7 December 2026 I checked the loading history behind six earlier L2 readings. The available record supports a signed difference at one nominal mass per channel. [What the six readings showed](revisiting-the-l2-reference-mass-check.md) · [The December loading and unloading test](revisiting-the-l2-reference-mass-check.md#a-december-test-with-a-known-change-in-load)
