# Which light source does a lux conversion assume?

**Literature note on Thimijan and Heins (1983) · Proposed application to lighting measurements**

## The input I need for a plant model

A light meter can report lux at canopy height, while a model may ask for photosynthetic photon flux density (PPFD) or radiant power in a particular wavelength band. Before putting a number into the model, I need to specify which of those quantities the number represents. Thimijan and Heins explain how to move between them when the source spectrum is known well enough. Their paper is a review with worked conversions for sunlight and lamps. I read it alongside a canopy transpiration model whose radiation input has units of power per area. [Original article, *HortScience* 18, 818–822](https://doi.org/10.21273/HORTSCI.18.6.818)

## Three readings of the same light

| Quantity | What gets counted or weighted | Unit I would record |
| --- | --- | --- |
| Illuminance | Visible radiation weighted by the standard photopic response of the human eye | lx, equivalent to lm m⁻² |
| PPFD in this paper's photosynthetic band | Photons arriving in the 400–700 nm band per unit area and time | µmol m⁻² s⁻¹ |
| Irradiance | Radiant energy arriving per unit area and time, with a specified waveband | W m⁻², plus the band |

Two lamps can have equal illuminance and different PPFD. The spectral weighting of the lux reading and the energy of a photon both depend on wavelength. For cool-white fluorescent light, Table 3 gives 74 lux per unit of PPFD, so I divide the lux reading by 74. A result inherited from a particular lamp therefore carries a condition even when a spreadsheet stores only the numerical coefficient. [Definitions and Tables 1–3, especially p. 821](https://ceac.arizona.edu/sites/default/files/thimijan_-_photmetric_radiometric_and_quantum_light_units.pdf#page=4)

## Recalculating the paper's fluorescent-lamp example

The paper takes **10,000 lx** under a cool-white fluorescent source. Its Table 3 gives **74 lx per µmol m⁻² s⁻¹** in the 400–700 nm column. Dividing gives **135.1 µmol m⁻² s⁻¹**. The authors also use an energy route. Their source-specific radiant conversion gives **29.3 W m⁻²** in the band, and multiplying by **4.59 µmol J⁻¹** gives **134.5 µmol m⁻² s⁻¹**. The two routes agree to about **0.6 µmol m⁻² s⁻¹** using the printed results. This small difference is consistent with using rounded coefficients. It gives no estimate of a particular sensor's measurement error. [Worked conversion and Table 3, p. 821](https://ceac.arizona.edu/sites/default/files/thimijan_-_photmetric_radiometric_and_quantum_light_units.pdf#page=4)

## Why that coefficient matters over a day

Consider an **invented** constant 16-hour exposure at the same 10,000 lx. Using 74 gives a daily light integral of **7.78 mol m⁻²** after multiplying PPFD by 57,600 seconds and dividing by a million. Choosing the paper's daylight coefficient of **54** gives **10.67 mol m⁻²** instead. Changing the conversion shifts the daily estimate by about **2.9 mol m⁻²**. Both estimates use hypothetical exposure conditions. A time-varying light record would also require integration over the measured exposure.

## What I would measure before using an LED estimate

For my LED fixture, I would pair lux and PPFD readings at the same canopy position to estimate a factor for the lighting setting I actually use. I would match the orientation and timing of the lux sensor and the calibrated quantum sensor. I would document the fixture, channel mix, dimming setting, position and any shading. Readings across independent sessions and positions would show whether a factor fitted at one setting works at another. Pairs collected seconds apart at one fixed setting would stay together during validation. I would include dark readings to check offsets and decide whether a zero intercept is defensible.

The evaluation would report signed bias and absolute error in µmol m⁻² s⁻¹ against the reference, along with the settings and intensities tested. If the intended model needs W m⁻², one more spectral conversion or a suitable radiometric measurement is required. Until the relevant input is checked, I would keep the original lux record and label the derived value with its source, coefficient and range of application. [Earlier note on canopy energy balance and transpiration](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/matching-modelled-transpiration-to-pot-measurements.md)

## Follow-up recorded on 7 December 2026

In my first lettuce cycle I used a lamp-on PPFD measurement at each unit to set the light level, then used minute-by-minute lux readings to estimate how long the lamps were on. I reran the same days to see how that change affected daily water-loss estimates. [What changed when I replaced the lux conversion?](what-changed-when-i-replaced-the-lux-conversion.md)

[Both et al. on measuring light at canopy height and recording lamp operating time](did-the-lamps-run-for-all-16-hours.md#where-was-the-sensor)
