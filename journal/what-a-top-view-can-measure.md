# What a top view can measure

In my lysimeter study, overhead photographs give me a way to follow the visible canopy between harvests. During the second growing cycle, I made the measurement names more explicit. The camera result is **projected leaf area**, or PLA. A hand outline on that same photograph measures the visible projection too. Measuring leaves after harvest gives me another view of the plant.

## Three invented layouts

Imagine two flat leaves, each with an area of 12 square units. The following example uses an ideal overhead projection at a common scale. The numbers and layouts are entirely fictional.

| Arrangement | Sum of leaf areas | Visible projected area |
| --- | ---: | ---: |
| Both leaves flat and separate | 24 | 24 |
| Both leaves flat, with 5 square units overlapping | 24 | 19 |
| Leaves separate, with one tilted so its projection is 10 square units | 24 | 22 |

The overlap appears once in the top view. Tilting changes the visible projection even though the leaf surface area stays the same. A series of canopy photographs therefore follows a quantity that depends on the plant's arrangement as well as the leaf surfaces.

## Which comparison answers my question?

I use a hand outline on the same photograph to investigate whether image processing selected the intended visible leaf region. That comparison can expose missed leaf pixels or background included in the result. It still uses the same image, geometry and occlusion.

For harvested leaves laid out separately, I record the plant identity, photograph and measurement definition. To compare that result with a pre-harvest top view, the two records need to refer to the same plant. A ratio taken from another plant adds an estimation step that I need to describe.

## Geometry belongs beside the result

My camera uses reference objects to establish scale in a plane. As the plant grows, parts of the canopy can sit above that plane. In a perspective image, distance from the lens affects scale. I have added height measurements and a separate diagnostic correction to investigate that effect. I retain the original PLA output beside the diagnostic values and record the geometry used.

The same care applies to the reference object. Its identity, position and visibility need checking before I interpret a discrepancy as a segmentation problem. Reusing a camera does not by itself establish that its view stayed fixed throughout the experiment.

I now label the camera output, hand-traced projection, diagnostic height correction and harvested-leaf measurement explicitly. This helps me choose a comparison that matches the question I am asking.

[Method versioning](freezing-an-analysis-method-before-the-next-dataset.md) · [Photograph provenance](tracing-a-research-photograph-from-capture-to-analysis.md) · [Research journal](README.md)
