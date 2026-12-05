# Matching modelled transpiration to pot measurements

**Written:** 5 December 2026  
**Category:** Literature / plant water and energy balance  
**Research application:** Proposed

## Why I read this paper

A plant model can estimate how much water a canopy releases. A weighing lysimeter can record water loss from a planted pot with exposed growing medium. To compare those two quantities, I first need a shared definition of the flux, a common area and a matching time interval.

## How the study was designed

Graamans and colleagues used a steady-state canopy model for lettuce in plant factories. Net radiation is partitioned into sensible and latent heat. The vapour concentration difference drives transfer through two resistances, one at the crop surface and one in the surrounding air. Leaf area index represents the leaf area available relative to the cultivation area. Cultivation area cover describes the projected footprint and helps determine intercepted light. [Graamans et al. (2017), §2.2.1 and §3.1, Eqs. 4–9](https://doi.org/10.1016/j.agsy.2017.01.003).

| Comparison | Reference used | Implication for my research |
| --- | --- | --- |
| Light and dark periods under different lighting intensities | The nutrient solution was covered. The authors used the decline in mass to estimate transpiration. **§§4.1 and 5.1, Figure 3.** | Covering the substrate can help isolate transpiration. I would still check for residual evaporation. |
| Changing crop cover | An earlier experiment's evapotranspiration was adjusted using an estimate of exposed-water evaporation before comparison with modelled transpiration. **§§4.2 and 5.2, Figure 4.** | Corrections used to construct the reference affect what model agreement means. I would report how the reference was obtained. |
| Different atmospheric moisture conditions | A chamber experiment varied the vapour concentration deficit. The reported error in darkness exceeded that in light. **§§4.3 and 5.3, Figure 5.** | I would check light and dark periods separately, including how their environmental conditions differ. |

## Checking a result

For the higher-light scenarios, Table 2 gives **120 W m⁻²** of PAR flux, **95%** cultivation area cover and **108.3 W m⁻²** of net radiation. Applying Eq. 8 with **5%** reflectance, within the cited range, gives **120 × (1 − 0.05) × 0.95 = 108.3 W m⁻²**. Using **8%** instead gives **104.9 W m⁻²** after rounding. This checks the radiation calculation and shows one input sensitivity. The latent heat share and the transpiration rate also depend on the rest of the energy balance. [Graamans et al., §3.1.1, Eq. 8 and Table 2](https://doi.org/10.1016/j.agsy.2017.01.003).

In the lighting experiment the authors report dark-period transpiration of **0.011 g m⁻² s⁻¹** from the model and **0.016 g m⁻² s⁻¹** from the mass record. Using those rounded values, the model was about **31% lower**. The authors suggest a role for the assumed dark stomatal resistance. The comparison leaves open how much of the difference comes from that resistance, air movement or the reference measurement. [Graamans et al., §5.1, Figure 3](https://doi.org/10.1016/j.agsy.2017.01.003).

## A worked comparison with invented data

Suppose the model outputs **40 W m⁻²** of latent heat on a cultivation-area basis. For this example, I assign one plant a **hypothetical cultivation area of 0.04 m²**. At a constant flux for **1 hour**, the energy used for transpiration is **5,760 J**. Dividing by an illustrative latent heat of vaporization of **2.45 MJ kg⁻¹** gives **2.35 g** of transpiration. If a water balance for an uncovered pot gives **4.00 g** of evapotranspiration for the same interval, the difference is **1.65 g**. Substrate evaporation could contribute to that difference, along with model and water-balance errors. The two values alone leave those contributions unresolved.

## How I would apply it

I would start with intervals where irrigation and drainage are recorded and the weighing boundary is clear. A covered planted pot could provide a transpiration reference if remaining evaporation is small enough for the intended comparison. A coir-only pot would help track substrate evaporation under known moisture and exposure. I would record the differences in shading, wetness and airflow before using it to interpret loss from a planted pot.

Before converting a model flux to grams per plant, I would report the cultivation area assigned to each plant and how I determined it. For a uniformly spaced rectangular layout, for example, I would multiply the measured distance between row centres by the distance between plant centres within a row. The pot opening and the visible canopy each describe a different area.

For the model comparison I would align the area basis and time interval, label measured and assumed inputs, and calculate bias and mean absolute error for light and dark periods separately. I would vary surface and aerodynamic resistances over defensible values and see whether the interpretation of the held-out periods changes. Tuning the model against total loss from an uncovered pot could let its resistance values absorb unmodelled evaporation, so I would choose candidate settings against a reference that targets the same flux.

## Remaining question

How closely can the covered planted pot approximate transpiration under my measurement conditions? The answer determines how confidently I can interpret a model discrepancy as a problem with the model.
