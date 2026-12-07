# What does an HX711 uncertainty of 0.065 mm mean?

**Reading Reis et al. (2026) · Scientia Agricola 83, e20240162** · [Paper and DOI](https://doi.org/10.1590/1678-992X-2024-0162)

## From a mass residual to a claim about a scale

In the Misra note I converted a calibration residual into water depth. Reis and colleagues let me try the reverse reading. Their Table 1 gives an HX711 uncertainty of 0.065 mm. How much water is that on *their* lysimeter, and what evidence would I need before putting such a number beside a potted lettuce? [Earlier unit check](https://github.com/YEOChanmin/lysimeter-research-notes/blob/main/journal/checking-the-depth-behind-a-lysimeter-mass.md) · [Table 1, p. 5](https://www.scielo.br/j/sa/a/YtnMvy8gZvnNQNZfYgdYVcF/?format=pdf&lang=en#page=5)

## What shared the same load

The field calibration used a 1,000 kg platform carrying 717 kg of soil under a plastic cover. The HX711 and a CR1000 read the same platform during loading and unloading with reference masses of 20, 40 and 45 kg. The CR1000 provided two comparisons, one using the load-cell signal and one using signal relative to excitation voltage. The shared load makes it possible to compare the readout paths while the applied mass is held in common. The repeated readings describe one installation. The high fits in Equations 3 and 4 belong to an earlier electrical test. [Methods, Equations 1–5 and Figure 3](https://www.scielo.br/j/sa/a/YtnMvy8gZvnNQNZfYgdYVcF/?lang=en)

## Following one row across Table 1

The authors report 0.076 kg for the HX711 in the 95% uncertainty block. For water, 1 kg spread over 1 m² is approximately 1 mm deep. Dividing **0.076 kg by 1.169 m² gives 0.0650 mm**, which recovers the printed value. On a hypothetical pot opening of 0.040 m², the *same* mass would represent 1.90 mm. That thought experiment changes the denominator only. I would still have to measure the mass uncertainty of the pot system itself. [Field geometry and Table 1](https://www.scielo.br/j/sa/a/YtnMvy8gZvnNQNZfYgdYVcF/?lang=en)

| Which CR1000 value is the baseline? | Calculation from the rounded uncertainty entries | Reduction with the HX711 |
| --- | --- | --- |
| Load-cell signal, 0.263 kg | (0.263 − 0.076) / 0.263 | 71.1% |
| Sensitivity, 0.254 kg | (0.254 − 0.076) / 0.254 | 70.1% |

## Which uncertainty would enter my notebook?

Equation 6 scales the standard deviation by a Student factor, divides by the square root of the number of readings, and normalizes by the variable value. The authors give 373 readings there. The deviation distribution in Figure 3B uses 35 measurements. I would keep those counts with their respective analyses. Table 1 also reports repeatability and hysteresis separately. I can verify the mass-to-depth conversion and the reported uncertainty reduction from the rounded table. Estimating uncertainty for one new reading or for a change between two readings requires information about drift, repeatability and how much error the endpoints share. [Equation 6, Figure 3B and Table 1](https://www.scielo.br/j/sa/a/YtnMvy8gZvnNQNZfYgdYVcF/?lang=en)

The text reports a 65.97% reduction in repeatability error. Using the CR1000 load-cell signal as the baseline, I calculate an **85.3%** reduction from the repeatability entries in Table 1 (0.339 to 0.050 kg). With the same baseline, the **65.97%** figure is reproduced by the absolute maximum error entries (0.191 to 0.065 kg). I therefore cite each reduction alongside its table label and the two mass values used to calculate it. [Table 1 and adjacent text, p. 5](https://www.scielo.br/j/sa/a/YtnMvy8gZvnNQNZfYgdYVcF/?format=pdf&lang=en#page=5)

## A paired test for a pot scale

I would first specify the smallest water loss that matters over a chosen interval. With an HX711 and an ADS1256, I would apply the same reference increments around the normal pot load, record ascending and descending steps, and repeat after a restart. For each readout I would retain signed residuals in grams by reference mass, direction and run. A stable offset may cancel between two endpoints, while a changing offset can look like water loss. An independent run with known mass changes would tell me whether my expected loss is distinguishable at that interval. I would report depth only alongside the measured area and the reason for choosing it. The paper gives me a test design. The accuracy of either readout in my pots remains an open question.

On 7 December 2026 I revisited an L2 record in which the two ADS1256 channels carried different reference masses. I traced what their spreads could tell me about that check. [The L2 follow-up](revisiting-the-l2-reference-mass-check.md)
