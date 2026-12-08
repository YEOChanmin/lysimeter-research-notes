# Lysimeter Research Notes

A weighing lysimeter tracks changes in mass as water enters or leaves a growing system. In my MSc research at PGIA, University of Peradeniya, I built an ESP32-based system that weighs a plant platform and its drainage container. My question is **which mass readings remain comparable after a sensor change, recalibration or a field intervention?**

## Start here

1. **Who built the system?** My professor set the research direction. I worked out the detailed design and implemented the system with AI assistance. The steel frame came from an earlier project. [My contributions and research support](docs/MY_CONTRIBUTIONS.md)
2. **What did a zero reading mean?** A plant channel reported zero grams when the system could not detect its HX711 at startup. Later, with the ADS1256, I had to check that a reading calibrated on the device would pass through the server without being scaled a second time. [From HX711 to ADS1256](journal/from-hx711-to-ads1256.md)
3. **Can you reproduce a calculation?** Run the Python example on six transcribed reference-mass readings, three per channel. It calculates the average difference from each nominal mass and the spread of the readings. The original record leaves open whether the loads were independently removed and reapplied. [Run the reference-mass example](examples/l2-reference-mass-20260922/README.md)

For a short exercise using only the Python standard library, try the [valid zero and missing data example](examples/valid-zero-missing-invalid/README.md). Its six invented observations show why choosing the denominator matters.

## How the evidence changed my analysis

- When I replaced the fixed lux conversion with light measurements above each unit, both models came closer to the total water loss measured over the first lettuce cycle. Day-to-day agreement remained weak. [Recalculating evapotranspiration with measured PPFD](journal/what-changed-when-i-replaced-the-lux-conversion.md)
- A leaf tip fell outside the harvest photo, so I recorded the visible leaf area as a lower bound. For that plant, the ratio of overhead canopy area to harvest leaf area was therefore an upper bound with respect to clipping. [How I used the photo with the missing leaf tip](journal/when-a-leaf-tip-falls-outside-the-harvest-photo.md)

## Recent entries

- **7 December 2026** · Can peat store more water at the same water potential? How do I account for drainage when both the pot and tank are weighed? How well does a daily transpiration estimate transfer to a new trial? [Start with the peat water-retention study](journal/when-the-substrate-changes-its-water-storage.md)
- **7 December 2026** · Can three pots close a water balance? Which events should I mark before smoothing a scale record? What do more camera views add to a lettuce weight estimate? [Start with the three-pot comparison](journal/can-three-pots-close-a-water-balance.md)
- **7 December 2026** · Can a constant load appear to lose water as a scale warms? How much does a depth image add to a lettuce weight estimate? What share of daily water loss occurs in the dark? [Start with the constant-load test](journal/when-a-constant-load-appears-to-lose-water.md)
- **7 December 2026** · What does 0.065 mm mean on a particular pot scale? What happens to a lettuce outline against pale sand? Can an evaporation coefficient fitted in one season predict water loss in another? [Read the three literature notes](journal/README.md#literature-and-methods-readings)
- **6 December 2026** · How deep is 12 g of water spread over a pot? Why can a lettuce camera show a close fit and still miss the area by 21.59% on average? What would I need to measure to estimate evaporation under an LED? [Start with the 12 g water-depth calculation](journal/checking-the-depth-behind-a-lysimeter-mass.md)
- **5 December 2026** · Can a pot scale resolve a seedling's water loss? How much leaf area does an overhead photograph show as a plant grows? Which light source does a lux conversion assume? [Start with the note on weighing a seedling](journal/can-a-pot-scale-resolve-a-seedlings-water-loss.md)
- **5 December 2026** · Three earlier papers helped me frame three measurement questions. Which mass changes survive smoothing? What leaf area can a camera see? When can I compare a pot's water loss with modelled transpiration? [Start with the note on filtering a lysimeter record](journal/what-a-filter-can-erase-from-a-lysimeter-record.md)
- **5 December 2026** · When Cycle 2 ended, I preserved the observations. I then recorded which intervals to include so a reader could trace a later analysis back to those choices. [Closing a growing cycle](journal/closing-a-growing-cycle-and-fixing-its-analysis-record.md)
- **5 December 2026** · How precisely can a photograph or a change in a mass trace tell us when an event ended? Three fictional entries illustrate an observed time, an upper bound and an estimate. [Keeping estimated event boundaries visible](journal/keeping-estimated-event-boundaries-visible.md)

The [research journal](journal/README.md) holds the full index. For the system layout and the scope of the public material, see the [architecture guide](docs/ARCHITECTURE.md), [methods notes](methods/README.md) and [repository guide](docs/REPOSITORY_CONTENTS.md).
