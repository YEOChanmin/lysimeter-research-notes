# What should I mark before smoothing a lysimeter record?

**Reading Hannes et al. (2015) · Hydrology and Earth System Sciences 19, 3405–3418** · [Paper and DOI](https://doi.org/10.5194/hess-19-3405-2015)

## A jump needs an explanation

After reading Abhiram I could test temperature drift with a constant load. On a planted scale, leaning on the frame, adding water and removing a plant can each produce a sharp change. Only one of those events delivers irrigation, and only some return the scale to its starting mass. Hannes and colleagues used field records and weighing data to decide which changes could contribute to estimates of precipitation and evapotranspiration (ET). [Earlier note on temperature drift](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/when-a-constant-load-appears-to-lose-water.md) · [Study and methods](https://hess.copernicus.org/articles/19/3405/2015/)

## Follow the water before filtering the trace

The authors studied 18 lysimeters at Bad Lauchstädt, each with a surface area of 1 m². Water moving from the soil vessel to its seepage tank stays inside their combined weighing boundary. Emptying that tank takes mass outside the boundary and needs explicit handling. In the basic sequence, the team first identified disturbed periods, then used physical limits to screen abrupt changes, applied a median filter, smoothed the series, and applied an oscillation threshold to the remaining fluctuations. They interpolated selected gaps after checking that a nearby gauge had recorded no rain. In a pot trial, I would need evidence about irrigation during a gap before making an equivalent decision. [Figures 2–3 and section 2.2](https://hess.copernicus.org/articles/19/3405/2015/hess-19-3405-2015.pdf#page=4)

## What happens to a slow loss?

The final threshold operates on the change accumulated since a reference point. Once the change crosses the threshold, the method connects the intervening readings by linear interpolation. A slow loss can accumulate enough to survive. A brief loss followed by a gain can disappear. At the opposite extreme, counting every oscillation as alternating rain and ET can inflate both totals. One upper threshold the authors selected after examining nighttime fluctuations was 50 g. Across their 1 m² weighing surface, 50 g of water is 0.05 L, equivalent to 0.05 mm. On a different scale, both the weighing noise and the surface area would matter. [Equation 1 and section 2.3.1](https://hess.copernicus.org/articles/19/3405/2015/hess-19-3405-2015.pdf#page=5)

## Where the two percent came from

Across 18 lysimeters, applying oscillation thresholds of 0 and 50 g gave a range of mean cumulative precipitation with a half-width of 3.2 mm, about 2% of its 158.2 mm midpoint. For precipitation over a larger area, the authors also included roughly 2.7% variation among lysimeters and reported an uncertainty of about 5%. Using the rounded values, the endpoints are 155.0 and 161.4 mm. The half-width divided by the midpoint is **3.2 / 158.2 ≈ 2.02%**. The rain gauge is a separate comparison on the plot. To estimate the error in five-minute pot ET, I would need a separate test at that interval. [Figure 8 and section 3.3](https://hess.copernicus.org/articles/19/3405/2015/hess-19-3405-2015.pdf#page=9)

## A test with a clock and a known mass

I would mark irrigation, drainage and handling before smoothing any pot trace. I would compare candidate settings on a constant load and known small mass steps, fit settings on selected days, and keep them fixed on other days. For each setting I would record apparent cumulative loss on the constant load, error in the recovered step in grams, and detection delay in minutes. A quieter trace would help only if the smallest changes I need still appear with usable timing. These are proposed checks for my scale.
