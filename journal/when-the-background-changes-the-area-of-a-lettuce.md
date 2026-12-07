# When the background changes the measured area of a lettuce

**Reading Valle et al. (2017) · Plant Methods 13, 98** · [Paper and DOI](https://doi.org/10.1186/s13007-017-0248-5)

## A question left by eighteen views

Hu et al. compared camera estimates with a traced outline for projected area and with detached leaves for total area. For an overhead camera I would start a step earlier. If I move the same plant onto a different background, will the software give it a different footprint? Figure 3 of the PYM paper makes that question unusually easy to inspect. [Earlier note on the two area references](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-eighteen-views-can-measure-on-a-lettuce.md) · [Figure 3, p. 5](https://link.springer.com/content/pdf/10.1186/s13007-017-0248-5.pdf#page=5)

## How a leaf became a set of pixels

Valle and colleagues paired a standard visible-light image with one taken by a modified Raspberry Pi camera using a blue filter and admitting near-infrared light. Leaves absorb blue and reflect much of the near infrared. In the modified camera, the red channel picks up much of that reflected signal. The authors subtracted half the blue-channel value from the red one, then used an adaptive threshold and cleaned the resulting mask. The comparison paired a conventional camera and Rosette Tracker with the modified camera and PYM processing. Both image acquisition and processing changed. The comparison alone cannot assign the difference to the software. [Equation 1 and Figure 2](https://link.springer.com/article/10.1186/s13007-017-0248-5)

## Read across Figure 3 before comparing percentages

Each group shows two source images, their automatic masks and the error in each area estimate. The authors traced the lettuce by hand on both the visible-light image and the modified-camera image. They averaged the two traced areas and used that single reference to calculate both errors. The authors moved **one lettuce** between dark, pale and mixed backgrounds. Against dark soil both methods came within about 1% of the reference. In Figure 3b, Rosette Tracker detected almost none of the pale green lettuce against the light sand, underestimating its projected area by about 100%. PYM used the contrast between leaves and background in blue and near-infrared light to recover most of the outline, giving an area about 5% below the mean of the two manual tracings. These are results for a particular image pair. Repeated images of one plant help isolate a change in background, but they provide little evidence about variation among plants. The separate field growth series in Figure 8 follows 124 lettuces on nine dates. Its size does not expand the Figure 3 comparison. [Figures 3 and 8 and the segmentation results](https://link.springer.com/article/10.1186/s13007-017-0248-5)

In the mixed-background comparison the authors give errors of about 2% and less than 0.5%, respectively. On the pale background the gap between the two reported magnitudes is about **95 percentage points**. That subtraction describes this pair of masks. It cannot predict an average improvement across new plants. [Figure 3 and Results](https://link.springer.com/article/10.1186/s13007-017-0248-5)

## What a 5% area error can hide

Take a hypothetical manual mask of 200 cm² and an automatic mask of 190 cm². Relative to the manual area, the signed error is (190 − 200) / 200 = **−5%**. A mask of 210 cm² would give **+5%**. Either is 5% in magnitude. Even a zero area error can hide a poor outline. If the mask misses 20 cm² of leaf and includes 20 cm² of background elsewhere, the two areas still agree. An overlay would show the two mistakes. These are invented areas for interpreting the figure. Recovering hidden leaves would require a different reference measurement.

## How I would check an overhead camera under LEDs

I would use the same plant, camera height and scale marker for paired images against the backgrounds visible in my pots, then repeat on other plants and dates. I would record the lighting and camera configuration, since the spectral contrast in PYM depends on the light reaching the leaf and the sensor. On images held out by plant, I would compare a frozen segmentation rule with manual outlines, report signed area differences by background and inspect mask overlap. I would choose an acceptable error based on the smallest growth increment I intend to interpret. If the estimated area changes that much when only the background changes, I would flag that configuration before interpreting a time series.
