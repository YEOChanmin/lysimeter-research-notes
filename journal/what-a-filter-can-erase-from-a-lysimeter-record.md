# What a filter can erase from a lysimeter record

**Written:** 5 December 2026  
**Category:** Literature / measurement methods  
**Research application:** Proposed

## Why I read this paper

When my lysimeter trace gets noisy, smoothing makes it easier to read. It can also shrink a real event or spread it across several minutes. I wanted a way to evaluate both effects before choosing a filter for a water balance.

## How the study was designed

Peters and colleagues studied an unplanted field lysimeter with a surface area of **1 m²** and records logged every **1 minute**. For the upper-boundary water balance, they combined the lysimeter mass with outflow measured on a separate scale. They used sections of the same record to compare a moving average, Savitzky–Golay smoothing and an adaptive window and adaptive threshold filter, called AWAT. The reference situations included steady evaporation, strong wind and heavy rain. [Peters et al. (2014), §§2.1–2.2 and 4.1–4.2, Figures 1 and 6–7](https://hess.copernicus.org/articles/18/1189/2014/hess-18-1189-2014.pdf).

## What the evidence supports

| Finding | Source location | What I take from it |
| --- | --- | --- |
| The authors combined lysimeter and outflow mass before interpreting changes. They distinguished the physical water balance from the noise treatment. | §§2.1–2.2 and 3.1, Eqs. 1–2 | I need to define what the combined scale records represent before assigning a physical cause to a change. |
| AWAT uses a local fit to assess signal strength and noise. A strong signal can shorten the smoothing window, and more noise can raise the threshold. The thresholding step retains the last accepted level while a change stays below the threshold. | §§3.2–3.3, Figure 3 | A window changes the shape of the signal. A threshold changes what enters the processed trace. I would test both effects. |
| AWAT performed well across the reported examples, with **31 minutes** selected as the maximum window for those benchmark events. The authors called for further testing on other data. | §§4.1–4.3 and 5, Figures 6–8 | The experiment suggests settings worth comparing on this record. A pot instrument and new events call for their own checks. |

The field events made the filters face realistic conditions, but the true mass trajectory during those events was unavailable. An independent rain gauge supported the interpretation of the windy, rain-free example. It did not supply the underlying point-by-point lysimeter signal. To interpret the sign of a mass change, the authors assume that either precipitation or evapotranspiration is negligible within each short interval. In my setup, a recorded change might reflect irrigation, drainage or handling as well as water loss. Event records and the weighing boundary are needed alongside the filtered trace. [Peters et al., Introduction, §§2.2 and 3.1](https://doi.org/10.5194/hess-18-1189-2014).

## Checking a result

The study reports a lysimeter mass resolution of **80 g** and the equivalent water depth of **0.08 mm**. With a water density of 1,000 kg/m³, 0.080 kg of water occupies 0.000080 m³. Spread over 1 m², that is 0.000080 m, or **0.08 mm**. The unit conversion also shows why a threshold cannot be transferred by comparing numbers alone. The **0.081 mm** minimum threshold shown in the adaptive comparison represents **81 g** over 1 m². Over an **invented 0.04 m²** pot area it would represent **3.24 g**. That second number comes from geometry. Establishing a pot's detection capability also requires measurements of its noise and response to known changes. [Peters et al., §2.1, §4.2 and Figure 7](https://doi.org/10.5194/hess-18-1189-2014).

**Worked example with invented data.** Five one-minute departures from baseline read **0, 0, 5, 0, 0 g**. A centred three-point average gives **1.67 g** at the pulse. A five-point average gives **1.00 g**. A toy threshold of **1.50 g** would flag the first average and miss the second. This example checks a fixed moving average. AWAT's adaptive window and thresholding with memory require separate evaluation.

## How I would apply it

I would keep the raw trace, event log, coverage flags and filter settings together. Then I would compare the current unfiltered or minimally processed series, a fixed-window baseline and an adaptive candidate on the same intervals. Stable periods test false detections. Planned reference changes of known mass test how much of the change is recovered and how accurately it is timed. Field events with intervention records provide a further check on how the filter affects the daily water balance.

I would choose the error and timing tolerances based on the intended calculation, then judge candidates on complete events or days held out of the setting selection. A centred window uses later samples, so I would assess delay separately if the filter is used for alerts.

## Remaining question

What is the smallest mass change I need to retain, and how much delay or attenuation can the intended analysis tolerate? Those answers would guide the choice of window and threshold.
