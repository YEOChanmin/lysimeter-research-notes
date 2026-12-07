# When a constant load appears to lose water

**Reading G. Abhiram (2022) · AGRIEAST 16(2), 47–59** · [Paper and DOI](https://doi.org/10.4038/agrieast.v16i2.116)

## The interval between two weighings

Reis prompted me to check what a calibration error in grams means on a particular lysimeter. A water-loss estimate uses two readings taken at different times. If the scale warms up between them, could it register a loss even when water cannot escape? Abhiram approached that question with a capped lysimeter carrying an approximately constant load. [Earlier note on HX711 uncertainty](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-does-an-hx711-uncertainty-in-millimetres-mean.md) · [Experimental setup, pp. 48–49](https://agrieast.sljol.info/articles/116/files/submission/proof/116-1-308-1-10-20221220.pdf#page=2)

## A load that should stay still

Two capped lysimeters averaged 32.9 kg including their caps. Each rested on two screws and one bending load cell read through an HX711. The author logged air temperature and load-cell output at five-minute intervals. About seven days were used for fitting and about six days from a separate autumn period for validation. This design tests a change of period on the same two installations. It gives me a way to ask whether a correction will work tomorrow on the particular scale I calibrated. [Figure 1 and methods, p. 49](https://agrieast.sljol.info/articles/116/files/submission/proof/116-1-308-1-10-20221220.pdf#page=3)

## Why the sign of the slope matters

Equation 1 starts with the initial reading and predicts how it will shift as temperature departs from its initial value. The fitted five-minute slope is positive for A7 and negative for A8. Applied to both instruments, one common correction could move the readings of one of them further from the reference. Some signal peaks also lagged temperature peaks, a feature the regression left out. I would look at the residuals shortly after a lighting change as well as during a stable period. [Equation 1, p. 50](https://agrieast.sljol.info/articles/116/files/submission/proof/116-1-308-1-10-20221220.pdf#page=4) · [Figure 4 and Table 1, pp. 52–53](https://agrieast.sljol.info/articles/116/files/submission/proof/116-1-308-1-10-20221220.pdf#page=6)

## What Table 3 gives me in grams

I paired the uncorrected and corrected entries within each cell in the five-minute validation results. For A7, root mean square error (RMSE) fell from **28.4 to 22.1 g**. The reduction is 6.3 / 28.4, or **22.2%**. For A8 it fell from **72.7 to 16.0 g**, a reduction of 56.7 / 72.7, or **78.0%**. The denominator is the uncorrected RMSE of that same cell. [Table 3, p. 56](https://agrieast.sljol.info/articles/116/files/submission/proof/116-1-308-1-10-20221220.pdf#page=10)

In the five-minute validation data for A7, temperature correction brought the most negative error closer to zero, from −79.5 to −13.4 g, while the largest positive error rose from +33.3 to +52.1 g. RMSE fell by 22.2% across all readings, but to detect a small mass gain I would also check how large an apparent increase a constant load can produce over the interval of interest.

## A correction I could test on a pot scale

I would keep a sealed reference load near the usual pot mass and record temperature and mass across several lighting cycles. I would fit each cell on selected days, then compare raw and corrected changes on separate days, including known small load steps. Alongside RMSE I would report signed residuals and both extremes. The correction would earn a place in the analysis only if it reduced apparent losses on a constant load and preserved the small steps I need to detect. Fitting it only on a living pot could remove real, temperature-dependent transpiration.
