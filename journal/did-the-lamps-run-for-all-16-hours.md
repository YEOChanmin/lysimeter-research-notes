# Did the lamps run for all 16 hours?

**Reading Both et al. (2015) · Plant Methods 11, 43** · [Greenhouse measurement and reporting guidelines](https://doi.org/10.1186/s13007-015-0083-5)

## The two numbers I almost multiplied

In the sample methods section on page 16, the greenhouse has a 16-hour photoperiod. At 1.75 m below the high-pressure sodium lamps, the example gives a photosynthetic photon flux density (PPFD) of 200 µmol m⁻² s⁻¹ with a standard deviation of 20 µmol m⁻² s⁻¹. I first calculated how much light the lamps would supply in a day if they delivered the mean flux for all 16 hours.

**200 × 16 × 3,600 ÷ 1,000,000 = 11.52 mol m⁻² d⁻¹.**

The control settings change how I read that number. During the light period the lamps switch on when sunlight at bench level falls below 300 µmol m⁻² s⁻¹ and off when the photosynthetically active radiation (PAR) flux reaches 750 µmol m⁻² s⁻¹. The controller also uses a 15-minute delay. The example gives no daily run time. To obtain the actual daily light integral, I would need the accumulated light from both the lamps and the sun. [Both et al., reporting example, pp. 16–17](https://link.springer.com/article/10.1186/s13007-015-0083-5)

## Where was the sensor?

Table 2 lists photoperiod and light intensity separately. For incident light, the authors recommend measuring at the top of the canopy in the centre of the growing area, preferably continuously and at least hourly. They ask for the mean, standard deviation, number of measurement locations and lamp operating time. The additional recommendations cover the light integral and the contribution of each source. [Table 2a–b, pp. 8–9](https://pmc.ncbi.nlm.nih.gov/articles/PMC4567830/)

A sensor fixed to a bench can stay in the same place while the canopy grows closer to the lamps. To compare readings after moving a fixture, I would record the sensor position, its height relative to a fixed reference and its distance below the fixture. I would repeat the measurements at matched positions across the pots and check for leaf shadows. That would let me see both the average change and how it varied across the growing area. [Radiation measurements, p. 7, and spatial uniformity, p. 13](https://link.springer.com/article/10.1186/s13007-015-0083-5)

## What I actually measured in my first lettuce cycle

In [my first-cycle recalculation](what-changed-when-i-replaced-the-lux-conversion.md), a lamp-on PPFD reading taken above each unit on 21 October supplied the light level. Minute-by-minute lux readings supplied the timing. For each hour I multiplied the spot reading by the fraction of available readings classified as lit. I flagged the days up to and including the lamp move and checked later days separately.

This gave me an hourly estimate. A single spot reading cannot tell me whether the same PPFD applied under both lamp positions. A second question concerns the minutes missing from the denominator.

## Two hours with the same estimate

Here is an **invented example** with one-minute intervals. Assume the lamps supply exactly 200 µmol m⁻² s⁻¹ when on and zero when off. Each recorded state covers a full minute. I count only light from the lamps.

| Hour | On | Off | Missing | Fraction lit among recorded minutes | Estimated mean PPFD |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 30 | 30 | 0 | 30/60 | 100 µmol m⁻² s⁻¹ |
| B | 24 | 24 | 12 | 24/48 | 100 µmol m⁻² s⁻¹ |

Both estimates imply **0.360 mol m⁻²** over the hour. In A, all 30 lit minutes are accounted for. In B, the recorded 24 lit minutes contribute **0.288 mol m⁻²**. If all 12 missing minutes were lit, the total would reach **0.432 mol m⁻²**. The estimate of 0.360 assigns the equivalent of six lit minutes to the gap. Yet the whole gap could have fallen just before the lamps switched on, or just after.

These bounds describe missing time under the assumed lamp output. They leave the effect of sensor position open. For each reconstructed hour, I would keep the expected and valid minute counts, the timing of gaps relative to switching, and the lamp arrangement to which the PPFD reading applies.

[Which light source does a lux conversion assume?](which-light-source-does-a-lux-conversion-assume.md) · [How much data went into that minute?](how-much-data-went-into-that-minute.md) · [Research journal](README.md)
