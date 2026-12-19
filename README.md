# Lysimeter Research Notes

**Which mass readings can I still compare after a sensor change, recalibration or a field intervention?**

For my MSc at PGIA, University of Peradeniya, I built an ESP32-based weighing lysimeter that weighs a planted pot and its drainage container separately. I use those measurements to study water loss in lettuce.

## Start here

1. [My contributions and research support](docs/MY_CONTRIBUTIONS.md) · My professor set the research direction. I designed and implemented the system with AI assistance, reusing a steel frame from an earlier project.
2. [From HX711 to ADS1256](journal/from-hx711-to-ads1256.md) · The plant channel reported zero grams when the HX711 went undetected at startup. After changing hardware, I checked that the server passed on the device’s calibrated readings without scaling them twice.
3. [Run the reference-mass calculation](examples/l2-reference-mass-20260922/README.md) · Compare six transcribed readings with their nominal loads in Python. In a [follow-up test](journal/revisiting-the-l2-reference-mass-check.md#a-december-test-with-a-known-change-in-load), I also recorded whether I reached a given load by adding or removing mass.

For a shorter Python exercise, [compare a valid zero with a missing or invalid reading](examples/valid-zero-missing-invalid/README.md). Six invented observations show how the choice of denominator changes a mean.

## How the evidence changed my analysis

- [Recalculating evapotranspiration with measured PPFD](journal/what-changed-when-i-replaced-the-lux-conversion.md) · I combined spot measurements above each unit with lamp timing from the lux records. Both models came closer to the measured total for the first lettuce cycle. Day-to-day agreement remained weak.
- [Keeping a harvest photo with a clipped leaf tip](journal/when-a-leaf-tip-falls-outside-the-harvest-photo.md) · I kept the visible green leaf area as a lower bound. For that plant, the ratio of overhead canopy area to harvest leaf area was therefore an upper bound with respect to clipping.

## Recent entries

**19 December 2026**

- [Did the weighing error fall by 19.7% or 47.0%?](journal/how-full-scale-changes-the-reported-weighing-error.md) · Mesquita and colleagues reported errors in kilograms and as a percentage of full scale. I checked why the two measures gave different reductions.
- [Did the lamps run for all 16 hours?](journal/did-the-lamps-run-for-all-16-hours.md) · A greenhouse example from Both et al. prompted me to check what missing minutes could hide in a light record.
- **Updated** · [Which model would I choose just after planting?](journal/when-to-fit-a-priestley-taylor-coefficient.md#which-model-would-i-choose-just-after-planting) In the tomato study by Gao and colleagues, the two models switched rank when I compared the initial stage with the full season.

[Full research journal](journal/README.md) · [Architecture](docs/ARCHITECTURE.md) · [Methods](methods/README.md) · [Repository guide](docs/REPOSITORY_CONTENTS.md)
