# What energy belongs in a Priestley–Taylor estimate?

**A reading of Priestley and Taylor (1972) · Potential evaporation and the surface energy budget**

## From a light reading to an evaporation question

In the previous note, I outlined how I would check the lux-to-PPFD factor for my LED fixture. Even with that factor established, estimating net radiation for Equation 14 would still require accounting for reflected light and longwave exchange. How much energy is available at the surface to supply latent and sensible heat? The 1972 paper gives a compact equation, and the circumstances in which its authors believed the coefficient would apply. [Earlier note on light conversion](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/which-light-source-does-a-lux-conversion-assume.md) · [Original paper, *Monthly Weather Review* 100, 81–92](https://journals.ametsoc.org/view/journals/mwre/100/2/1520-0493_1972_100_0081_otaosh_2_3_co_2.xml)

## Where 1.26 came from

The authors compared flux evidence from wet land and open water, examining how available energy was divided between heating the air and evaporating water. Horizontal transport of heat by moving air, or advection, complicated some observations. In §6 they retain a combined estimate of **1.26** for the dimensionless coefficient α. Omitting the Lake Eucumbene observations left it unchanged at the precision reported. Omitting the discordant fluxatron measurements gave **1.28**. The underlying comparisons are between sets of environmental observations. They supply a physical benchmark for a broad saturated surface; they do not establish a lettuce cultivar coefficient. [§6 and Figure 2, p. 87](https://journals.ametsoc.org/view/journals/mwre/100/2/1520-0493_1972_100_0081_otaosh_2_3_co_2.xml)

## Reading Equation 14

In energy units, I read Eq. 14 as **PE = α × s/(s + γ) × (Rₙ − G)**. Here PE is the latent heat flux associated with potential evaporation, s is the slope of the saturation vapour-pressure curve at the specified temperature, and γ is the psychrometric constant. The ratio is dimensionless when s and γ use the same units. Rₙ is net radiation at the surface. G is the heat flux into the ground, taken as positive downwards here. With both expressed in W m⁻², the result is also in W m⁻². Dividing by the latent heat of vaporization and integrating over time gives a water mass per area. [Eq. 14, p. 87; conclusions, p. 90](https://journals.ametsoc.org/view/journals/mwre/100/2/1520-0493_1972_100_0081_otaosh_2_3_co_2.xml)

PPFD counts incoming photons in a specified band. Net radiation accounts for incoming and outgoing shortwave and longwave energy. Heat entering a substrate is another part of the budget. Even a careful lamp-specific conversion of PPFD into incident optical power would leave those other terms to determine.

## A calculation with explicit assumptions

Take a **hypothetical** hour with Rₙ = 120 W m⁻², G = 20 W m⁻² and s/(s + γ) = 0.75, all constant. Available energy is 100 W m⁻². Applying 1.26 gives **94.5 W m⁻²**. Over 3,600 seconds and with a specified latent heat of 2.45 MJ kg⁻¹, this is **0.139 kg m⁻²**, equivalent to about **0.139 mm** of water. This example checks the dimensions and the arithmetic. It does not represent an observation in the paper.

| One change to the same example | Result | Why it matters |
| --- | --- | --- |
| Use 1.28 for α | 96.0 W m⁻² | The difference between the two reported coefficient choices changes the example by 1.5 W m⁻². |
| Keep α at 1.26 and assume G = 0 | 113.4 W m⁻² | Omitting this particular heat flux changes the example by 18.9 W m⁻². The size of that effect depends on the site and interval. |

## How I would use the equation beside a pot

I would first name the model target and draw the area over which energy and water are counted. A sealed planted pot may support an estimate of transpiration. A saturated wet reference or an uncovered pot has a different evaporating surface. I would keep the mass change in grams, account for irrigation and drainage, and document the area used to convert it to depth. I would compare only intervals with a defensible net-radiation and storage estimate at that same boundary. A lamp schedule, fan setting or exposed pot wall could give two apparently similar hours different energy budgets.

I would retain 1.26 as a prespecified benchmark, report signed errors by lighting period, and reserve different days for evaluation if I tried a local coefficient. Where the energy terms cannot be estimated, I would leave the model comparison open and report the light observation in its own units. That decision preserves what the pot scale and the light sensor actually measured.

## Follow-up recorded on 7 December 2026

I used measured PPFD to estimate absorbed light energy for the first-cycle recalculation. Longwave exchange remained unmeasured. The Priestley–Taylor total moved closer to the observed water loss across the cycle, while agreement from day to day remained weak. [How the recalculation changed the manuscript](what-changed-when-i-replaced-the-lux-conversion.md)
