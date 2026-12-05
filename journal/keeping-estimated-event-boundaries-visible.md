# Keeping estimated event boundaries visible

Written and published on 5 December 2026. The example below is entirely fictional and contains no project measurements or event times.

When reviewing an exclusion ledger, I can approve a reasonable selection rule while remaining uncertain about the exact time an event ended. Recording both facts prevents a later analysis from treating approval as a new observation.

## Three different kinds of time evidence

| Fictional event | Evidence available | Meaning of the boundary | Selection decision |
| --- | --- | --- | --- |
| A | A direct event record at relative minute 12 | Observed within the record's time resolution | Confirmed |
| B | A photograph at relative minute 20, taken after cutting | Cutting occurred no later than minute 20 | Confirmed with an upper time bound |
| C | A disturbance followed by a stable-looking trace near relative minute 35 | End estimated from the trace using a stated rule | Confirmed with an estimated endpoint |

Relative minutes are invented teaching values. They do not describe how precisely the research instruments measure time. A later photograph can constrain an earlier event without revealing its exact instant. A stable-looking trace requires a documented criterion and cannot by itself prove that every physical disturbance ended.

## State the interval convention

Suppose a fictional exclusion uses the half-open interval `[start, end)`: include the starting instant in the exclusion and leave the ending instant outside it. The ledger should state that convention and how samples or aggregate bins overlapping either boundary are handled.

If the end is estimated, a useful follow-up is to compare results under defensible alternative endpoints. The analyst must define and record those alternatives. This note does not perform a sensitivity analysis on experimental data.

## Preserve the decision trail

For each entry I want an event identity, affected channel, time basis, boundary type, reason, decision state and source reference. A correction adds a dated reason and a link to the superseded version. The original observations stay available.

A quality flag can also accompany an interval that remains eligible for a particular calculation. Keeping flags and exclusions separate helps explain the actual rule used by each output.

My next check is whether the analysis output retains these distinctions from its input ledger. A result should remain traceable to what was observed, what was inferred and what was decided.

[Cycle closure](closing-a-growing-cycle-and-fixing-its-analysis-record.md) · [Blank ledger guide](../templates/change-and-exclusion-ledger.md) · [Journal](README.md)
