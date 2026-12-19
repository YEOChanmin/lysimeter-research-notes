# What changed when I replaced the lux conversion?

In my first lettuce cycle, the pot scales gave me a daily estimate of evapotranspiration (ET). To predict that water loss, I also needed a light input. My first calculation multiplied hourly illuminance in lux by a fixed factor. On 30 November I reproduced that calculation, then reran the same days with the same observed ET, temperature, humidity and model equations. I changed how I estimated the light reaching each pot.

## How much light, and for how long?

I used the lamp-on photosynthetic photon flux density (PPFD) measured above each unit on 21 October. The minute-by-minute lux records supplied the timing. For each hour, I multiplied the measured PPFD by the fraction of available readings that showed the lamps were on. An hour with half its readings lit therefore received half the lamp-on value. This reconstructed the hourly mean from a spot measurement. I flagged days up to and including the lamp move and checked the later days separately. [My reading of Thimijan and Heins on light-source conversions](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/which-light-source-does-a-lux-conversion-assume.md)

## Which calculations changed?

I used assumptions about the LED spectrum and reflection to estimate how much photosynthetically active radiation (PAR) the surface absorbed. That estimate stood in for net radiation in the equations. Longwave exchange remained unmeasured. I summed the energy over the day and recalculated daily ET with Priestley–Taylor and wet-surface Penman–Monteith. With the revised input, both models’ totals moved closer to the observed total across the cycle. Day-to-day agreement remained weak. [What energy belongs in a Priestley–Taylor estimate?](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-energy-belongs-in-a-priestley-taylor-estimate.md)

On 4 December I refitted the aerodynamic resistance that made the Penman–Monteith total match the observed total. I also reran the models with PPFD ten percent lower and higher, and separated the radiation and vapour-pressure-deficit contributions to Penman–Monteith. The simple light-only model illustrated a pitfall. When I increased every light input by the same proportion and refitted its slope on the same observations, the slope fell in inverse proportion. Each day's fitted prediction stayed the same.

## What changed in the manuscript?

On 7 December I revised the methods and the account of the first cycle. I removed the earlier claim that the vapour-pressure-deficit term dominated. At the same fixed resistance, the revised calculation gave the radiation and vapour-pressure-deficit terms comparable shares. The draft now labels the resistance as fitted on these observations. Matching the total helped me understand the model's response to light. Predicting which days lost more water in another growing cycle remains a separate test.

[Thimijan and Heins on converting light measurements](https://doi.org/10.21273/HORTSCI.18.6.818) · [FAO-56 on the components of net radiation](https://www.fao.org/4/x0490e/x0490e07.htm)

[Both et al. on lamp timing and gaps in the light record](did-the-lamps-run-for-all-16-hours.md#two-hours-with-the-same-estimate) · [Gao et al. on comparing daily errors by growth stage](when-to-fit-a-priestley-taylor-coefficient.md#which-model-would-i-choose-just-after-planting)

[Research journal](README.md)
