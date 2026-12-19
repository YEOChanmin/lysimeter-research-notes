# Can three pots close a water balance?

**Reading Kool et al. (2014) · Agricultural and Forest Meteorology 184, 56–70** · [Paper and DOI](https://doi.org/10.1016/j.agrformet.2013.09.003)

## When the sum is guaranteed

In my reading of Garrido-Ruiz, total evapotranspiration (ET) came from a reservoir balance. Substrate evaporation (E) was modelled and plant transpiration (T) was obtained by subtraction. Adding those two estimates recovers the original ET even if the evaporation model is wrong. Kool and colleagues gave me a way to look for a stronger test. I can start by listing which quantities were measured independently. [Earlier note on nighttime ET](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/how-much-water-does-lettuce-lose-in-the-dark.md) · [Review, section 6](https://doi.org/10.1016/j.agrformet.2013.09.003)

## What the review counted

The review compared 52 publications with measurements for at least two components. In 32 of them, E/ET exceeded 30%. Dividing 32 by 52 gives about 61.5% of the publications. The denominator here is a count of papers. The comparison spans different crops, environments and reporting periods, including daily and seasonal totals. It supplies no single evaporation fraction to assign to a lettuce pot. Twenty studies measured E, T and ET separately, allowing the sum of two estimates to be checked against a third. [Abstract and Table 3](https://www.sciencedirect.com/science/article/pii/S016819231300230X)

## Two rows of Table 3

In the barley entry (no. 1), E came from a microlysimeter, ET from a water balance and T from ET minus E. For any positive ET, substituting that expression into (E + T)/ET gives exactly one. The closure column is marked NA. In the cotton entry (no. 17), the listed measurements include microlysimeter E, sap-flow T and lysimeter ET. The closure ratio ranges from 0.96 to 1.21. Subtracting one gives a residual of **−4% to +21% of ET**. These endpoints show the direction and scale of disagreement. The summary row cannot locate its cause or identify which component was biased on a given day. [Table 3, p. 66](https://doi.org/10.1016/j.agrformet.2013.09.003)

## What the scales would actually read

| Pot | Direct observation | Interpretation to test |
| --- | --- | --- |
| Planted, uncovered | Change in the combined mass on the scale | Total ET over an interval with accounted irrigation, drainage and other changes in mass. |
| Planted, surface sealed | Change in the mass of the covered assembly | A proxy for T under cover. Check residual evaporation, leaks and any effect of the cover on water status or growth. |
| Unplanted coir | Change in the mass of exposed substrate and water | E for this pot. Transfer to a planted pot depends on shade, exposed wet area, substrate moisture and root uptake. [Root volume and water retention in peat](when-the-substrate-changes-its-water-storage.md#where-did-the-pore-space-go) |

A planted pot used to compare scale electronics serves a separate instrument check. I would compare the combined water loss from the two reference pots with ET from the uncovered planted pot. Even close agreement could conceal offsetting errors in the evaporation and transpiration estimates. Comparing their sum requires matched time intervals and a common mass or area basis. [Under-canopy evaporation, section 3](https://doi.org/10.1016/j.agrformet.2013.09.003)

## A test that could fail

I would start with intervals for which irrigation, drainage and handling are documented. I would calculate the signed difference between the sum of the two reference losses and ET from the uncovered planted pot, then compare periods with similar and dissimilar shade or moisture. When ET is close to scale uncertainty, I would keep the residual in grams before trying to express it as a percentage. The residual can flag a disagreement worth investigating. Each component still needs its own evidence.

On 7 December I revisited the November thesis revisions that followed this reading. I traced why the covered pot could supply a transpiration estimate but could not independently check that same estimate. [How I revised the claim in Chapter 2](what-changed-in-my-thesis-after-reading-kool.md)

On 9 December I changed the calculation itself. I estimated T before using the covered pot for comparison. [How I applied the change to the second lettuce cycle](what-changed-when-i-estimated-transpiration-by-subtraction.md)
