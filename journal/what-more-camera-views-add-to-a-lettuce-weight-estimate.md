# What do more camera views add to a lettuce weight estimate?

**Reading Chen et al. · ICRA 2023, pp. 11809–11816** · [Conference record](https://doi.org/10.1109/ICRA48891.2023.10161045) · [Public author manuscript](https://arxiv.org/abs/2209.08690)

## A second way to see overlapping leaves

Lin added a depth image to colour and canopy geometry. Chen and colleagues moved a camera around the lettuce and reconstructed its surface from features seen in more than one photograph. Both studies compared image-based estimates with harvested mass. Lin used root mean square error in the comparison I followed, while Chen reported cross-validated mean absolute error (MAE). The size of a change in grams depends on which error measure and plants were used. [Earlier note on depth](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-depth-adds-to-a-lettuce-fresh-weight-estimate.md) · [Author manuscript, sections III–IV](https://arxiv.org/pdf/2209.08690#page=4)

## One harvest weight for many views

The team grew Bibb butterhead lettuce in vertical hydroponic towers under two nutrient schedules. Of 72 plants planned, 54 remained after losses from overcrowding or death. For each plant, a daily scan included one top view and 21 views on each of three rings, totalling 64 photographs. At harvest they cut the plant at the base and immediately weighed it, then obtained dry mass after 48 hours of drying. The images from a scan share one plant identity. Surface area or occupied volume from the reconstructed geometry was used in a linear mass regression. The authors reported leave-one-out cross-validation for MAE. [Sections III-A–B and IV-B, pp. 3–4](https://arxiv.org/pdf/2209.08690#page=3)

## Two comparisons in the same fresh-mass column

| Predictor | Fresh-mass MAE (g) | Dry-mass MAE (g) |
| --- | ---: | ---: |
| Single top view, projected area | 19.976 | 1.084 |
| Over-canopy subset, reconstructed surface area | 26.049 | 1.401 |
| Multi-view reconstruction, surface area | 11.216 | 0.586 |

Fresh-mass MAE fell by 8.760 g when the predictor changed from projected area in a single top view to surface area reconstructed from multiple views, changing both viewing coverage and the area measure. With reconstructed surface area as the predictor in both models, MAE was 14.833 g lower with the full set of views than with the over-canopy subset, although camera angles and image count varied together. From the reported values, 19.976 − 11.216 = 8.760 g (43.9% of the single-view baseline), and 26.049 − 11.216 = 14.833 g. The 0.586 g in the last row belongs to the dry-mass target. [Author manuscript, Table I, p. 4](https://arxiv.org/pdf/2209.08690#page=4) · [Authors’ conference poster](https://gerry-chen.com/publications/Chen23icra_hydroponics_robot/poster_icra_gerry.pdf)

## What I could verify across versions

The MAE values in the three rows above agree in the arXiv manuscript, the paper on the lead author's website and the six-author conference poster. I cite the 2023 proceedings for the publication record and the public manuscript for Table I. A direct comparison with the IEEE typeset table remains open. The over-canopy baseline was simulated by selecting photographs from the team's own dataset. Performance on a different camera installation or crop cycle remains a separate question. [Conference DOI](https://doi.org/10.1109/ICRA48891.2023.10161045) · [Author-hosted paper, p. 4](https://gerry-chen.com/publications/Chen23icra_hydroponics_robot/Chen23icra_hydroponics_robot.pdf#page=4)

## A comparison I could make before harvest

I would photograph each identified plant immediately before weighing the trimmed shoot, using a top view and a repeatable set of oblique views with a recorded scale. I would compare top-view projected area, reconstructed surface area from the overhead subset, and surface area from all views against the same harvest weights. Entire plants and crop cycles would stay together when separating training from testing. On a held-out cycle I would report fresh-mass MAE, signed error and reconstruction failures by plant size. Reporting the number of plants attempted would make it possible to judge whether a lower error on successful reconstructions justified the extra capture time.
