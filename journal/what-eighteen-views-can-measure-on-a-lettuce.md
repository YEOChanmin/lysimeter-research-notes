# What can eighteen views measure on a head of lettuce?

**A reading of Hu, Wang, Xiang, Wu and Jiang (2018) · Leaf area from depth images**

## A question left by the overhead photograph

A larger rosette can fill more of a photograph while showing a smaller fraction of its leaves. After reading Weraduwage and colleagues, I wondered how much of that problem a camera could solve by going around the plant. Hu and colleagues tested a depth camera on butter lettuce. What makes their experiment valuable for my own images is the way they measured two different reference areas on each plant. [Earlier note on an intact rosette](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/what-an-intact-rosette-hides-from-the-camera.md) · [Original study, *Sensors* 18, 806](https://doi.org/10.3390/s18030806)

## One harvest, two references

Each plant sat on a turntable. A Kinect v2 collected 18 views at 20° intervals. The team aligned the depth points and built a mesh of visible surfaces. Seven weekly batches of nine pots gave 63 plants, each measured once for the main comparison. The earliest plants were 28 days past sowing. Small seedlings before that stage were beyond the range the team could measure reliably. Multiple views improved coverage of a plant while still contributing just one biological sample. [Methods §§2.2 and 2.7](https://www.mdpi.com/1424-8220/18/3/806)

| Quantity | Reference on the same plant | What can go wrong |
| --- | --- | --- |
| Projected leaf area | A person identified leaf and reference-marker pixels in a separate overhead photograph. The markers set the area scale. | A hole in the reconstructed canopy can remove a patch that a person can see from above. |
| Total leaf area | The researchers detached the leaves, scanned them with markers on a flatbed scanner and summed their areas. | An inner leaf hidden from every camera angle contributes to the harvest reference but leaves no surface points to reconstruct. |

Figure 12 shows how the mesh changes with plant size. Some missing area can also come from depth noise, edge smoothing or the angle of a leaf to the sensor. The mesh alone cannot assign every missing square centimetre to overlap. [Results §3.2, Figures 11–13](https://www.mdpi.com/1424-8220/18/3/806)

## A strong fit can coexist with a large area error

For projected area, Table 3 fits Kinect area (y) against reference area (x), both in cm², as **y = 0.788x + 1.252**, with **R² = 0.9510**. Section 3.2 records the exclusion of one unusually discrepant point. Table 4 gives **85.49 cm²** mean absolute error and **21.59%** mean absolute percentage error for projected area. The fit describes how the two measures vary together. The absolute errors address how closely the original readings agree. A plant can fall exactly on the fitted line while its Kinect area still falls below the area traced in the reference photograph. For total leaf area, the authors fitted a separate power curve; the projected-area equation applies to the overhead footprint. [Tables 3–4 and §3.2](https://www.mdpi.com/1424-8220/18/3/806)

## Reading the fitted line in the right direction

For an **illustrative reference area of 400 cm²**, the published line gives a Kinect area of **316.452 cm²**, about **83.55 cm²** below the reference. This is a point calculated on the line. It does not reconstruct a measured lettuce or the average error in Table 4. To estimate the reference from a camera reading, the authors use the inverse direction in §3.6. They demonstrate it on one plant followed every two days. Repeated images help explain change in that plant, while the number of independently monitored plants in that example remains one. [Table 3 and §3.6](https://pmc.ncbi.nlm.nih.gov/articles/PMC5876734/)

## A test I can run with one camera

I would retain a scale marker and a hand outline for the final usable overhead image, then measure the detached leaves of that same lettuce at harvest. First I would compare the automatic outline with the manual footprint. Then I would test a prediction of total leaf area against the scanned leaves, keeping all images of any plant on one side of the training–evaluation split. I would report bias and mean absolute error in cm² for small and large plants, along with the number of plants in each group. I would decide the tolerable error before looking at those results. Agreement with the hand outline would support a projected-area measurement. Harvest pairs would determine the size range in which I could also report estimated total area.
