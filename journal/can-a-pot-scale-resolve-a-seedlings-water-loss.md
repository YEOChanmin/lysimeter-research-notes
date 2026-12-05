# Can a pot scale resolve a seedling's water loss?

**Literature note on Pineda-Castro et al. (2024) · Proposed application to pot weighing**

## The decision behind the reading

When a small plant appears to lose a few grams in a day, I want to know whether I can distinguish that change from movement in the weighing system. A smoother curve helps me see a pattern. To interpret its size, I also need evidence from the instrument under load. LysipheN, a weighing and irrigation platform tested on common beans, offers a useful comparison because the authors describe the stage at which small changes became difficult to resolve. [Original article, *Plant Methods* 20, 39](https://doi.org/10.1186/s13007-024-01170-x)

## What was weighed

The greenhouse test used one bean variety and ten calibrated weighing units, with one plant per unit. Five plants were 30 days after sowing and five were more than 80 days old. The authors also placed 15 planted pots nearby for manual monitoring. Black polyethylene covered the soil of both sets to limit evaporation. Each automatic unit watered its plant back toward a target mass. The reported comparison covered three consecutive days with the prototypes set to log every five minutes. [Experimental design and automatic data collection, p. 8; Figures 1, 6 and 7](https://link.springer.com/article/10.1186/s13007-024-01170-x)

Three days at that cadence contain 864 five-minute intervals per unit if coverage is complete. That arithmetic describes possible temporal coverage. The comparison between growth stages still has five instrumented plants in each group. A trace with many points can reveal when a step occurred while leaving open whether the step came from water loss, watering or a disturbance.

## What changed with plant size

| Observation in the paper | How I would use it |
| --- | --- |
| The authors report greater daily water loss per older plant, but higher loss per unit leaf area in the younger group. Their leaf-area denominator was estimated from leaf dimensions and a genotype factor. | Keep the per-plant and area-normalised results together. An error in leaf area changes the second result even when the water estimate stays fixed. |
| The experiment compared bean plants at 30 days and more than 80 days after sowing. In their conclusions, the authors identify seedlings with only one or two true leaves as a particularly difficult case. Their daily mass change can approach the **±5 g** threshold reported for the LysipheN load cell, making the measurement sensitive to noise, condensation and vibration. | A numerical threshold needs a device, load, time interval and test condition. I would quantify those locally before deciding which changes are usable. |

The film makes the transpiration interpretation more plausible. A cover can still leave openings or collect condensation. A nearby manually monitored plant can support a group comparison, but it follows its own water use. To check one scale's response to a known mass change, I would give that scale a known input. [Results and Discussion, pp. 3–8; leaf area, Eqs. 1–2](https://doi.org/10.1186/s13007-024-01170-x)

## One calculation from the reported magnitudes

The paper describes leaf areas of roughly **200 cm²** for small plants and **3,000 cm²** for large plants. As a sensitivity calculation, I divided a **5 g** change by each approximate area. It becomes **0.025 g cm⁻²** for the small plant and about **0.00167 g cm⁻²** for the large one, a **15-fold** difference. These are units of mass per leaf area. The calculation illustrates the effect of the denominator. It does not estimate a confidence interval, a measured daily rate or the minimum detectable change of my instrument. [Results, Figure 3; Conclusions, p. 8](https://doi.org/10.1186/s13007-024-01170-x)

## The reference check I would run

I would start with a stable load near the working mass of a planted pot. Some labelled intervals would contain a known addition or removal and others would have no deliberate change. I would keep the raw record, device identity and intervention times together. Known steps test the recovered change in grams. Stable intervals reveal false detections. Repeating the test across devices and days would expose a unit or time period that a pooled mean could hide.

I would choose the smallest change that matters for my water balance before looking at held-out checks. I would compare bias, missed steps and false detections at that scale, then decide whether the instrument supports a short-interval estimate, only a longer total, or neither.

To test a daily water-loss estimate, I would remove a known total mass in small increments and compare the recorded loss at the end of the day with the amount actually removed. I would also monitor an unchanged reference load over the same period to see how much apparent loss could arise from drift alone. [Earlier note on filtering a lysimeter record](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-a-filter-can-erase-from-a-lysimeter-record.md)
