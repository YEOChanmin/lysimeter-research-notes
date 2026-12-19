# What did six readings tell me about my L2 pot scale?

**Measured on 22 September 2026 · First analysis on 20 October · Revisited on 7 December**

When I returned to an early L2 laboratory check, I wanted to know what I could say about later measurements of water loss. The September record listed three ADS1256 readings with a nominal 500 g mass on the plant channel and three with a nominal 100 g mass on the drainage channel. The October worked example preserved those six numbers and the code used to analyse them. In December I reran that code and compared the results with my readings of Misra and Reis. [September record and October analysis](https://github.com/YEOChanmin/lysimeter-research-notes/tree/9e4c03f232e44c6b4cfb87e766f1628c20eb9a2f/examples/l2-reference-mass-20260922)

## What the scales actually read

| L2 channel | Nominal mass (g) | Three recorded readings (g) | Mean (g) | Mean minus nominal (g) | Max minus min (g) |
| --- | ---: | --- | ---: | ---: | ---: |
| Plant | 500 | 496.583, 499.680, 500.334 | 498.866 | −1.134 | 3.751 |
| Drainage | 100 | 99.257, 99.105, 99.899 | 99.420 | −0.580 | 0.794 |

Both means fell below the nominal mass. On the plant channel, however, the last listed reading was 0.334 g above 500 g. All three drainage readings fell below 100 g. Looking only at the means would have hidden that difference. The rerun reproduced the published numerical summary from the same six inputs. [Six transcribed readings](https://github.com/YEOChanmin/lysimeter-research-notes/blob/9e4c03f232e44c6b4cfb87e766f1628c20eb9a2f/examples/l2-reference-mass-20260922/readings.json) · [Published calculation](https://github.com/YEOChanmin/lysimeter-research-notes/blob/9e4c03f232e44c6b4cfb87e766f1628c20eb9a2f/examples/l2-reference-mass-20260922/summary.json)

## How the two papers changed my interpretation

Misra and colleagues revisited loads while adding and removing mass. That prompted me to look for the loading sequence in my own record. Each L2 channel has entries at one nominal load. The record gives their order but no timestamps or removal events. The 3.751 g spread therefore describes the three listed plant readings. Whether removal and reloading would reproduce that spread remains open. [Reading Misra on loading direction](checking-the-depth-behind-a-lysimeter-mass.md)

Reis and colleagues compared readouts sharing one loaded platform. In my record, the plant and drainage readings came from different channels under different loads, both using the ADS1256. The smaller spread on the drainage channel gives me no basis for choosing between the ADS1256 and HX711. Daily water loss also depends on a difference between two times. This snapshot contains no known water loss against which to check that difference. [Reading Reis on shared loads and repeatability](what-does-an-hx711-uncertainty-in-millimetres-mean.md)

## What I retained for the research record

For daily water loss, adding 1.134 g to both the starting and ending plant readings would leave their difference unchanged. A direct test would remove a known mass between two timestamped readings and compare the recorded loss with the mass removed.

The September development record also documents a separate check of the conversion path: the server received readings calibrated on the device without applying the old scale factor a second time. I kept that finding with the system history. For the six readings themselves, I recorded the signed difference at each nominal load and left the uncertainty of daily water loss open. [L2 development record](https://github.com/YEOChanmin/lysimeter-research-notes/blob/9e4c03f232e44c6b4cfb87e766f1628c20eb9a2f/journal/from-hx711-to-ads1256.md)

## A December test with a known change in load

The September readings left a question open. Would the L2 pot scale give the same reading at a given load when I approached it from above and from below? Misra and colleagues tested five load cells during loading and unloading over 0–15.7 kg. In their calibration, they averaged successive readings at each load. Repeating readings while the weight stays in place measures a different source of variation from removing weight and returning to an earlier load. [Misra et al. (2011), §§2.2–2.3, pp. 114–115](https://doi.org/10.1016/j.jhydrol.2011.06.009)

On 7 December I added reference masses to the L2 pot scale in steps, then reduced the load through the same intermediate values. The record preserves the time and direction of each step. For each step, I let the scale settle before using its readings to compare the two directions. I also had a reading interval before the first mass went on and another after the last mass came off. Comparing those intervals checks whether the scale returned to its starting level while the pot remained in place.

That gives me a reference for a change between two readings. I can compare the indicated loss when a weight comes off with the known mass removed. The question still open for daily water loss is how well the scale follows a gradual change over many hours as temperature and pot conditions vary. [My reading of Misra on loading direction](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/checking-the-depth-behind-a-lysimeter-mass.md)

[Mesquita et al. on calibration ranges and the mass change I would test next](how-full-scale-changes-the-reported-weighing-error.md#how-small-a-change-would-i-test)
