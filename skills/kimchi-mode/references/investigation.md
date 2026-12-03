# Investigation method

1. State the question, observed symptom and expected behavior. Identify versions, conditions, and affected cohorts when they change the diagnosis.
2. Trace a representative entry point through callers, configuration, state changes, and dependency boundaries. Compare working and failing paths where useful. Establish what existing logs and code actually support.
3. Form plausible explanations with distinguishing predictions. Prefer a small reproduction, targeted inspection, or counterexample that could falsify the leading explanation. When attempts repeat without new evidence, revisit the premises and select a different observation.
4. Separate the mechanism from contributing conditions. Return the supported explanation or remaining plausible alternatives and the smallest missing observation that could change the decision.
