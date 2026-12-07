# How much water does lettuce lose in the dark?

**Reading Garrido-Ruiz et al. (2026) · Smart Agricultural Technology 14, 102326** · [Paper and DOI](https://doi.org/10.1016/j.atech.2026.102326)

## The hours outside a daytime model

In the Gao note I wanted to match the hours of a model evaluation to the hours represented by a pot on a scale. Garrido-Ruiz and colleagues measured what happens during darkness under a controlled lettuce photoperiod. Their uncovered treatment had a nighttime-to-daytime ET ratio of 0.46 after canopy closure. Before using that figure to interpret a full day, I need to know what was divided by what. [Earlier note on greenhouse ET](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/when-to-fit-a-priestley-taylor-coefficient.md) · [University article record](https://digitalcommons.usu.edu/psc_facpub/1056/)

## The load cell carried the supply reservoir

The authors analysed six zero-drainage root modules of ‘Outredgeous’ lettuce grown in peat, three uncovered and three with a silicone surface cover. Each module had its own nutrient reservoir on a load cell. With substrate water content held in a narrow range, reservoir mass loss supplied a water-balance estimate of ET. Plants within a module shared one measurement. Refilling increased reservoir mass, so the authors excluded refill hours. They also treated the two hours following lights-on and lights-off separately to account for transitions. I would need equally clear bookkeeping for drainage in a pot that can discharge water. [Methods §§2.1–2.3, pp. 2–4](https://www.sciencedirect.com/science/article/pii/S2772375526005514)

## Changing the denominator in Figure 3B

The authors analysed days 23–28 after sowing. After canopy closure, nighttime ET per hour averaged 46% of daytime ET per hour in uncovered modules and 42% in silicone-covered modules. Extending those rates across all 16 light hours and 8 dark hours gives illustrative nighttime shares of 18.7% and 17.4% of daily ET, respectively, while an observed share requires an hourly water balance that accounts for the light transitions. Figure 3A gives the daily total and Figure 3B compares hourly rates. [Figure 3 and §3.1, pp. 5–6](https://www.sciencedirect.com/science/article/pii/S2772375526005514)

In the uncovered case, cumulative night loss divided by day loss would be 0.46 × 8 / 16 = **0.23**. The night share of the *whole day* would be 0.23 / 1.23 = **18.7%**. The corresponding covered values are 0.21 and **17.4%**. A reconstruction from the hourly series would also need to account for reservoir refills.

## How much of that loss was transpiration?

ET came from the reservoir balance. The split between substrate evaporation (E) and plant transpiration (T) depended on a model using canopy cover from overhead images. In Equation 3, E/Emax = 0.10 + 0.90 × (1 − cₙ), where cₙ is normalized canopy closure. Emax came from mean ET before seedling emergence in each treatment. Half closure gives 0.55 and full closure gives 0.10. That last number is a fraction of **Emax**. Calling it 10% of current ET would change the denominator again. Subtracting this modeled E from measured ET gives an estimate of T. [Equations 1–3 and §2.5, p. 5](https://www.sciencedirect.com/science/article/pii/S2772375526005514)

## Keeping the night in a pot record

I would report hourly rates by lighting period and a separate 24-hour balance. For each pot I would carry forward the durations, light transitions, irrigation, drainage and missing intervals. A covered planted pot and a substrate-only pot could help test the partition, provided I document seal integrity and exposed area. I would compare cumulative night shares only where the water balance covers both periods adequately. This would let me evaluate a daytime model over its intended hours and keep any measured night loss visible.
