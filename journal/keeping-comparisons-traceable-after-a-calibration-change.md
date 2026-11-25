# Keeping comparisons traceable after a calibration change

My lysimeter records span repairs, reference resets and checks with known loads. When I compare observations across those events, I need the measurement conditions that applied to each interval. A smooth line on a dashboard can pass through an intervention without explaining what changed.

## Name the change precisely

| Recorded event | What I need to retain |
| --- | --- |
| Sensor or wiring replacement | Component identity, intervention interval and the checks made after installation |
| Zero adjustment | The physical load state at adjustment and the conversion version that follows it |
| Scale calibration | Reference loads, procedure, fitted conversion and verification evidence |
| Control reference reset | The target used for a supply decision and when it took effect |

A control target is part of the supply policy. Calibration describes how readings are converted into measurement units. Keeping both records helps me interpret a later change in mass without confusing the two decisions.

## A fictional boundary

Suppose a reference load is checked before and after an intervention. All quantities and labels below are invented.

| Segment | Reference load | Displayed result | Event record |
| --- | ---: | ---: | --- |
| A | 100 g | 100 g | Earlier measurement configuration |
| B | 100 g | 106 g | Configuration after an intervention, awaiting further checks |

The reference check identifies a difference at this load. Before using a conversion across the full operating range, I need evidence about the zero, scale, repeatability and relevant conditions. I record that review with the segment boundary. A blanket subtraction inferred from one check would add an assumption to every observation it touches.

## Preserve the original and describe the derived series

I keep raw observations linked to their original conversion and event records. If a reviewed correction produces a derived series, that series gets its own identity, rule and affected interval. Later readers can inspect the corrected values and the observations from which they were produced.

An analysis may use a segment, exclude an intervention window or leave comparability pending. I record the intended analysis and the evidence for that choice. If an endpoint is estimated from the trace, I label the estimate and retain its basis. An unknown endpoint stays open until the record supports a decision.

This becomes especially important when several changes occur during a growing cycle. A dated boundary record lets me ask whether a difference is associated with the plant, an intervention or a change in how the measurement was made.

[Change-and-exclusion ledger](../templates/change-and-exclusion-ledger.md) · [Traceable analysis inputs](from-an-archived-file-to-a-traceable-analysis-input.md) · [Research journal](README.md)
