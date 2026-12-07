# When drainage moves between two scales

**Reading Ruiz-Peñalver et al. (2015) · Agricultural Water Management 151, 103–113** · [Publication record and DOI](https://doi.org/10.1016/j.agwat.2014.09.020)

## What leaves the pot can stay on the scales

Hannes made me ask what happened to a scale before filtering a jump. There is another question when drainage is collected. If a pot loses mass while a tank below it gains mass, how much water actually left the system? Ruiz-Peñalver and colleagues weighed potted grapevines and their drainage tanks separately. The first irrigation in Figure 9 makes the two boundaries visible. [Earlier reading on marking events](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-to-mark-before-smoothing-a-lysimeter-record.md) · [Figures 1 and 9](https://doi.org/10.1016/j.agwat.2014.09.020)

## Two mass records, one time interval

In the 16-unit station, each pot rested on three load cells rated at 30 kg each. A separate 10 kg cell supported the drainage tank. Two-second scans were averaged into one-minute records, giving 30 scans per record. These readings do not represent 30 independent load applications. The tank emptied automatically when it reached a 4 kg threshold. Water passing from the pot to the tank stays inside the combined weighing boundary until it is discharged. [Instrument and acquisition methods, Figures 1, 4 and 5](https://doi.org/10.1016/j.agwat.2014.09.020)

## Reading the sign in Figure 7

I checked the figure numbers and axes in the article-in-press proof for this DOI. The team calibrated individual cells after installation, applying and removing known loads and using a six-point linear calibration. The plotted residual is the calibrated reference load minus the estimated load. A positive residual of 3 g would mean an underestimate of 3 g. The paper reports errors within about ±4 g in this calibration comparison. It gives no coverage probability for that range and no distribution of errors for two readings taken hours apart. I would need a separate interval test before attaching an uncertainty to water loss on a pot scale. [Figures 7–8 and results](https://doi.org/10.1016/j.agwat.2014.09.020)

Consider two hypothetical readings from one scale. If the residual is +3 g at both ends of an interval, both readings are 3 g low and their difference is correct. If the residual changes from +3 g to −3 g, the starting reading is 3 g low and the ending reading is 3 g high. The estimated mass change, end minus start, is then 6 g too high. Figure 7 plots residuals by calibration load. It does not show how errors pair up at the ends of a field interval.

## A water balance I can check by hand

In the first irrigation shown in Figure 9, pot mass falls after watering while the drainage tank is still gaining mass. During that interval some of the pot loss is water reaching the tank. Once the tank trace levels off and drainage has stopped, further pot loss can be attributed to ET until the next input, assuming no other losses. On the main plot, read pot mass from the left axis and tank mass from the right. [Figure 9, first irrigation and main plot](https://doi.org/10.1016/j.agwat.2014.09.020)

For a worked example, assume irrigation has stopped and there is no tank emptying, leakage or handling. Define both changes as end mass minus start mass. If the pot changes by −120 g and the tank by +90 g, the combined change is −30 g. The positive loss attributed to ET is **−(−120 + 90) = 30 g**. These numbers are illustrative. Of the 120 g lost from the pot, 90 g was still on the tank scale.

The sharp drops in tank mass in Figures 9 and 10 show why discharge matters. Let I be irrigation input and Q be water discharged from the tank, both recorded as positive masses. The combined balance is **ET = I − Q − (ΔP + ΔD)**, where ΔP and ΔD are changes in pot and tank mass over the same interval. This assumes negligible evaporation from the tank and no other unaccounted mass changes. If discharge mass is unknown, I would flag the interval spanning the emptying event and calculate ET for the intact intervals on either side. [Figures 9–10 and results](https://doi.org/10.1016/j.agwat.2014.09.020)

## A two-channel test before using crop records

I would transfer a known water mass from the pot side to the tank side without a plant, then check whether the sum of the two mass changes returns to zero within measurement uncertainty. The peak residual and its duration would reveal a mismatch between channels that an end-of-day total could hide. I would repeat the test across a tank-emptying event, weighing the discharge independently. Those tests would give me a basis for choosing which intervals can support an ET estimate.
