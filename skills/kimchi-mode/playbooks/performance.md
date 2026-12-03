# Performance

1. Open [Performance measurement](../references/performance.md). Define the real workload, target metric, threshold, and preservation requirements. Capture and qualify the baseline before modifying the measured path.
2. Locate the limiter with representative traces, counters, or controlled comparisons. Open [Investigation](../references/investigation.md) when causality is unclear. Choose the simplest intervention that could meet the threshold. Open [Design](../references/design.md) when the intervention changes ownership, durable state, or contract.
3. Measure the candidate under matched conditions and check error counts, outputs, and resource trade-offs. For sustained optimization, follow the method's one-hypothesis loop. Keep the baseline comparable and use [Planning](../references/planning.md) when dependencies or persistent tracking warrant it.
4. Compare against acceptance and the measured spread. Open [Review](../references/review.md) for material correctness or regression risks, and [Verification](../references/verification.md) when guardrails require broader runtime coverage.

Deliver the measured verdict, conditions, before and after, spread, validation of completed work, and uncertainty that could change the result.
