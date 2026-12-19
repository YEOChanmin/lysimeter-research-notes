# Did the weighing error fall by 19.7% or 47.0%?

**Reading Mesquita et al. (2025) · Pesquisa Agropecuária Tropical 55, e83158** · [Low-cost weighing lysimeter: development, calibration, and evaluation](https://doi.org/10.1590/1983-40632025v5583158)

## What a straight line leaves open

I started with unit L02. Its first calibration gave **R² = 0.9987** for the relation between reference mass and sensor output. On the same page, its largest absolute error was **0.51 kg**. A line can explain almost all the variation across a wide range of loads while an individual reading still misses the reference by hundreds of grams. For small water losses I need to know how accurately the scale follows a change between two readings. [Tables 1 and 2, p. 5](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=5)

The authors tested six units in the laboratory. They first used bags of dry sand. In the second calibration they put sand directly into the pots, extended the range to 20 kg and took five replicates at each load. Several conditions changed together. The comparison cannot isolate the effect of any one change. [Methods, pp. 2–4](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=2) · [Second calibration, pp. 6–7](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=6)

## Two ways to read the same improvement

The footnotes to Tables 2 and 4 define MAE as **maximum absolute error**. The validation paragraph on page 4 also mentions mean absolute error. I used the table definitions for this comparison.

| Unit | First maximum error | Second maximum error | First % of full scale | Second % of full scale |
| --- | ---: | ---: | ---: | ---: |
| L06 | 1.42 kg | 1.14 kg | 10.77% | 5.71% |
| L02 | 0.51 kg | 0.86 kg | 3.90% | 4.30% |

For L06, the maximum error fell by **0.28 kg**. Relative to its first value, that is (1.42 − 1.14) / 1.42 = **19.7%**. The reported percentages fell by **5.06 percentage points**. Dividing that drop by 10.77 gives **47.0%**, matching the largest reduction discussed on page 6. L02 went the other way on both measures. [First test, Table 2](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=5) · [Second test, Table 4](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=7)

Dividing each L06 error by its reported fraction of full scale gives **1.42 / 0.1077 ≈ 13.2 kg** and **1.14 / 0.0571 ≈ 20.0 kg**. These are denominators inferred from rounded entries. The smaller error and the larger denominator both push the second percentage down. I would keep the error in grams beside any percentage and state the span used for each test.

## How small a change would I test?

The pot’s upper diameter on page 2 is 24.5 cm. Using its circular opening gives π × (0.245 / 2)² ≈ 0.04714 m². At a water density of 1,000 kg/m³, **0.1 mm** over that area weighs **4.71 g**. The depth calculation on page 8 uses 0.008 m², which would give **0.80 g** for the same depth. I could not establish why the areas differ. The choice of area sets the mass target for a test. Neither calculation tells me the smallest change the instrument can resolve. [Pot dimensions, p. 2](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=2) · [Depth calculation, p. 8](https://revistas.ufg.br/pat/article/download/83158/43704/426822#page=8)

## Back to my L2 pot scale

In [my December stepped-load check](revisiting-the-l2-reference-mass-check.md#a-december-test-with-a-known-change-in-load), I added and removed reference masses while the pot stayed on the scale. I recorded the direction and time of each step. That lets me compare a known removal with the indicated loss. A constant offset cancels when I subtract the two readings. An offset that changes during the interval can mimic water loss.

For a longer test I would specify the area for my own pots, set the target mass before calibration, and reserve separate trials for evaluation. At the same starting load, I would alternate intervals with no change and intervals with a known gradual loss checked on a separate balance. I would record the duration and temperature, then report the apparent loss in the controls and the signed error in recovered mass. That comparison would show how often drift alone looks like the change I want to measure.

[Misra on converting mass to water depth](checking-the-depth-behind-a-lysimeter-mass.md) · [Reis on repeatability and uncertainty](what-does-an-hx711-uncertainty-in-millimetres-mean.md) · [Research journal](README.md)
