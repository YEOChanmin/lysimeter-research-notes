# What does depth add to a lettuce fresh-weight estimate?

**Reading Lin et al. (2022) · Frontiers in Plant Science 13, 980581** · [Paper and DOI](https://doi.org/10.3389/fpls.2022.980581)

## From a leaf outline to a harvest weight

Valle showed how a pale background could make a camera miss a lettuce outline. Suppose the outline is sound. Two plants with the same overhead footprint may still differ in leaf overlap and thickness. Lin and colleagues moved the reference from the area traced in a photograph to the weight of a harvested shoot. I read their experiment to see what an additional depth camera would buy me. [Earlier reading on background and area](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/when-the-background-changes-the-area-of-a-lettuce.md) · [Study objectives and dataset](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2022.980581/full)

## What one lettuce contributes

The greenhouse dataset contains paired overhead colour and depth images of 388 lettuces from four varieties, with destructive trait measurements at weekly intervals across seven batches. Manual outlines on colour images supplied labels for leaf segmentation. Measured shoot fresh weight supplied the reference for the regression. A better mask can improve an input, while agreement with a harvest scale still needs its own test. [Dataset and preprocessing](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2022.980581/full)

The model can combine colour (RGB), depth (D) and geometry (G). Geometry includes quantities such as projected area and perimeter extracted from the mask. The authors used 70% of the images for training and the remainder for testing. Their 2,439 augmented regression training images are transformations of source images. Those transformations do not add independent plants. [Table 2 and Figure 3](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2022.980581/full)

## Hold the training condition fixed in Table 5

Within the **with-augmentation** columns, test root mean square error (RMSE) was 28.8 g for RGB alone and 29.5 g for RGB + D. Adding depth to colour increased RMSE by 0.7 g in this comparison. RGB + G reached 25.5 g. With all three inputs, RMSE was 25.3 g, mean absolute percentage error was 17.7% and R² was 0.938. The table also reports models trained without augmentation in a separate block. [Table 5](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2022.980581/full#T5)

## Reconstructing the 14.2% improvement

With training data augmentation, adding geometric features to a model that already used RGB and depth images reduced test RMSE from 29.5 to 25.3 g, a decrease of 4.2 g. Holding RGB and geometry fixed and adding depth reduced test RMSE from 25.5 to 25.3 g, a difference of 0.2 g at the precision reported in Table 5. In the first comparison, the relative reduction was (29.5 − 25.3) / 29.5 × 100 ≈ 14.2%. Table 5 alone cannot tell me how consistently it would recur on another crop cycle or which individual depth measurements helped. [Table 5 and Figure 7](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2022.980581/full#T5)

## The comparison I would make before buying another sensor

I would photograph identified plants immediately before harvest, record the scale of each image, and weigh each shoot after a consistent trimming and surface-water procedure. A simple area-based estimate and an RGB-plus-geometry model would give me two baselines. If depth images were available, I would compare all models on the same plants from a held-out crop cycle, with the processing fixed in advance. I would report absolute error in grams and signed error separately for small and large plants. The gain from depth would need to recur and matter at the harvest size I intend to distinguish. A lysimeter that also carries substrate and water measures a different mass from this harvest reference.
