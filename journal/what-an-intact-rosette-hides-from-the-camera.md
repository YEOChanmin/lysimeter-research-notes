# What an intact rosette hides from the camera

**Literature note on Weraduwage et al. (2015) · Proposed application to overhead plant imaging**

## Why photograph the plant twice?

Two leaves can occupy the same patch of an overhead image. A perfectly traced outline then counts that patch once. After reading a lettuce study that predicted total leaf area from projected canopy size, I wanted a reference measurement that could show how much the intact view leaves out. Weraduwage and colleagues obtained both views of the same Arabidopsis rosette as part of a study of leaf expansion and biomass accumulation. [Original article, *Frontiers in Plant Science* 6, 167](https://doi.org/10.3389/fpls.2015.00167)

## What their measurements pair

The team grew the Col-0 and gi-2 lines hydroponically under an eight-hour photoperiod. They photographed the intact rosette before gas-exchange measurements. After night respiration measurements they separated its leaves, photographed them and measured the areas in ImageJ. They could therefore divide projected rosette area by the summed area of that rosette's leaves. The two photographs shared a plant identity, although the measurements occurred at different times in the workflow. [Growth analysis and Figure 4A](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2015.00167/full)

Figure 4A plots the **projected-to-total area ratio against total leaf area**. The earliest points represent 26 days after sowing for Col-0 and 25 for gi-2. Later points represent 44, 66 and 86 days for both. Each point summarizes ten plants of one line at one time. Since obtaining the denominator required removing leaves, the line joining the means cannot be read as repeated harvests of a single plant.

A larger plant can still cover more of the photograph. If total leaf area increases faster than projected area, the fraction visible from above falls.

## Reading the figure and the growth model together

| Evidence | What it lets me say |
| --- | --- |
| In Figure 4A the smallest rosettes have the highest projected-to-total ratios. Both lines reach lower ratios as total area increases. | More leaf surface can sit behind a similar visible footprint. The ratio depends on plant architecture and viewing geometry. |
| The authors also model how assimilated carbon can support leaf expansion or thickening. Leaf area and dry mass are measured separately. | A change in visible area can have more than one biological explanation. A camera alone cannot identify where carbon went. |

I checked one numerical link in the paper's carbon accounting. In the first Col-0 simulation, for the early vegetative phase, the authors describe **93%** of net assimilated carbon going to leaf growth and **81%** of that share supporting area expansion. Multiplying the displayed fractions gives **0.93 × 0.81 = 0.7533**, or about **75%** of total net assimilated carbon, consistent with the authors' rounded result. That is a model allocation with two nested denominators. Applying 75% to an image as a visible-leaf fraction would change both the measured quantity and its meaning. [Simulation 1, Table 2 and the discussion of partitioning to leaf area growth](https://doi.org/10.3389/fpls.2015.00167)

## A camera can pass one check and fail another

Consider an invented harvest pair. A hand outline of the intact plant covers **72 cm²**, the automatic mask covers **70 cm²**, and the separated leaves cover **120 cm²**. The mask error against the hand outline is **−2 cm²**. Using the same mask directly as a total-area estimate gives **−50 cm²**. The intact-to-separated ratio based on the hand outline is **0.60**. Improving segmentation could recover the missing two square centimetres of visible outline while leaving most of the total-area discrepancy in place. Leaf angle, overlap, scale and the handling of detached leaves all deserve attention before assigning a cause.

## How I would apply the paired design

For lettuce, I would keep the last eligible overhead image, its scale and timestamp, a manual outline and a harvest-area reference under the same plant identity. I would check mask bias in cm² against the outline first. Then I would examine signed errors against total area by size and overlap, keeping all images of a plant together when holding out data. The Arabidopsis experiment gives me a way to construct the reference pair. A lettuce correction factor would require lettuce pairs across the size range where I intend to use it. [Earlier note on estimating lettuce leaf area from an overhead photograph](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/when-an-overhead-photograph-can-estimate-lettuce-leaf-area.md)

## Follow-up recorded on 7 December 2026

In my lettuce harvest records, repeated photographs of one set of detached leaves had to count toward its area only once. I recorded how I identified the sets and how a clipped leaf affected the projected-to-harvest area ratio. [The paired lettuce photographs](when-a-leaf-tip-falls-outside-the-harvest-photo.md)
