# When can an overhead photograph estimate lettuce leaf area?

**Written:** 5 December 2026  
**Category:** Literature / imaging and plant measurement  
**Research application:** Proposed

## Research question

If I photograph a plant from above, when can I use the visible canopy to estimate the area of all its leaves? I read the study by Jeong, Ha and Kwack to see how they measured both quantities and what evidence I would need to transfer the approach to a pot lysimeter. [Jeong et al. (2024), Horticulturae, 10(9), 919](https://doi.org/10.3390/horticulturae10090919).

## How the study was designed

The authors photographed ‘Frillice’ lettuce from above in a plant factory. They converted segmented canopy pixels into projected canopy size (PCS). A leaf-area meter and a scale supplied the leaf-area and shoot fresh-weight references. They then used seedling PCS to assign size grades, transplanted the plants and sampled by grade during cultivation. This setup addresses two questions: how well an image describes a plant's current size and how initial size grades relate to later harvest. A grade is defined by a plant's starting size, so the comparison describes outcomes among existing size groups. [Sections 2.1–2.3 and 3.2–3.3, Figures 2–3, Tables 1–2](https://www.mdpi.com/2311-7524/10/9/919).

## What the evidence supports

| Question | Evidence | My reading |
| --- | --- | --- |
| How closely were PCS and leaf area related? | R² was 0.7765 for seedlings, 0.93 after transplanting and 0.95 across the full period. | A strong whole-period fit gives me a reason to test PCS as a predictor. I still need error in cm² on plants held out of fitting. |
| How closely were PCS and current fresh weight related? | Seedling Figure 6B shows R² = 0.873. The Results text gives 0.88 and the Discussion gives 0.87. The post-transplant and whole-period values reported in §3.4 are 0.91 and 0.93. | I cite the displayed Figure 6B value for seedlings, with the differing text values noted. |
| Did the pre-transplant grades have different harvests? | The lowest grade had lower yield at 28 days after transplanting. The study reported no significant yield difference among the other three grades. | This supports investigating a size screen under comparable conditions. A new cultivar, camera or growing setup needs its own assessment. |

I could not establish from the reported regression methods that the fits were tested on a separately held-out growing cycle. The study also discusses the effect of overlap and twisting on visible canopy area. Both factors matter when deciding what claim I can make about my own predictions. [Sections 2.3, 3.2–3.4 and 4.2, Figures 6 and 8–10](https://www.mdpi.com/2311-7524/10/9/919).

## Checking a result

I checked the lower boundary of grade A against the regression printed in Figure 6B and the footnote to Table 1. With X as PCS in cm² per plant, the printed equation is `Y = 0.0376 X + 0.0013`, in grams per plant. Entering **5.00 cm² per plant** gives **0.1893 g per plant**, which rounds to **0.19**. Table 1 shows **0.21 g per plant** as the lower fresh-weight boundary for grade A, a difference of **0.0207 g per plant**. The calculation checks the displayed equation. The basis for the listed boundary remains open, so I would hold off on borrowing it as a threshold. [PDF p. 6, Figure 6B and Table 1](https://doi.org/10.3390/horticulturae10090919).

I also wanted to understand why a full-period R² can look much stronger. In this **invented** example, the first group has reference areas of 8 and 12 cm² and predictions of 10 and 10 cm². The second has references of 28 and 32 cm² and predictions of 30 and 30 cm². R² against each group's mean is zero. Pooling the groups gives R² = 1 − 16/416 ≈ **0.962**, even though RMSE stays at **2 cm²** within both groups and overall. The example illustrates how a wider range can raise R² at the same error size. Explaining the difference in the paper would require the corresponding stage-specific data.

## How I would apply it

I would adopt the paired measurement design and test a local prediction rule. First I would match each plant's last eligible top-view image to a harvest reference and keep capture time, scale calibration and clipping alongside the pair. A human outline of the original image can check the software's visible canopy estimate. Measuring the harvested leaves provides a separate check on total leaf-area prediction.

I would compare projected area used directly as a rough baseline with a simple regression trained on local data. Repeated images of one plant would stay in the same group, and a separate growing cycle would be held out where the available sample permits. I would report signed bias and mean absolute error in cm² by stage, size and overlap. I would set an acceptable error before examining the held-out results, based on how the estimate will be used and how repeatable the harvest reference is. The published regression coefficients and grade thresholds would stay under consideration until those comparisons are available.

## Remaining question

If error increases for larger plants, how much comes from segmentation and how much from the visible canopy missing overlapped leaves? The manual-outline comparison and the separate harvest reference give me a way to investigate those two sources of error.

## Follow-up recorded on 7 December 2026

I matched the overhead and harvest-board images by plant in the December lettuce harvest. One cut leaf extended beyond the frame, so I carried a lower-bound flag into that plant’s harvest reference. [How I used the pair](when-a-leaf-tip-falls-outside-the-harvest-photo.md)
