# When a smoother trace still needs a coverage flag

I have started keeping a three-interval moving median beside daily diagnostic values. It helps me inspect variation over a short window. To read that summary, I also need to know which observations entered it and whether the measurement conditions changed within the window.

## An invented example

The values, interval labels and condition labels below are fictional. Each median uses the current interval and the previous two. In this example, I calculate it only when all three values are available and eligible.

| Interval | Daily value | Condition | Three-interval median | Conditions mixed in the window? |
| --- | ---: | --- | ---: | --- |
| A | 8 | S1 |  |  |
| B | 10 | S1 |  |  |
| C | 12 | S1 | 10 | No |
| D | Missing | S1 |  |  |
| E | 14 | S1 |  |  |
| F | 16 | S2 |  |  |
| G | 18 | S2 | 16 | Yes |
| H | 20 | S2 | 18 | No |

C uses A, B and C. D, E and F each have a window containing the missing value at D, so their medians remain blank. G uses E, F and G. All three values exist, but E belongs to S1 and the other two to S2. H uses three observations from S2.

## What the window needs to carry

A complete window tells me which values were available. I assess comparability separately, using the condition and intervention records. The mixed-condition flag at G gives me a reason to review that summary before comparing it with a window entirely within one configuration.

I keep the daily values visible beside the median, together with eligibility and change flags. A missing or ineligible observation remains visible as a gap. Any later decision to interpolate would require its own rule and record.

For my water-balance diagnostics, this distinction matters because a short summary can span a reference reset, hardware work or a change in observation eligibility. I want to see those events even when the median looks stable.

## What I use the summary for

The median is a way to inspect a group of observations. Its interpretation still depends on the underlying measurement and the analysis question. I retain the input version and window definition so I can reproduce the summary and return to the original intervals when reviewing a result.

[Minute-level coverage](how-much-data-went-into-that-minute.md) · [Calibration boundaries](keeping-comparisons-traceable-after-a-calibration-change.md) · [Research journal](README.md)
