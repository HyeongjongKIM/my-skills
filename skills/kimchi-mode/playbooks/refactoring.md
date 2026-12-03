# Refactoring

1. Identify the structural goal, affected callers, and observable invariants. Capture a representative baseline where it can expose a regression.
2. Reuse or simplify existing structures first. Make small reversible changes. Use the design method if ownership, representation, or module boundaries materially change.
3. Verify behavior at the affected entry points, using the same baseline cases where practical. Recheck findings from any triggered review.

Report the structural result and evidence of preservation. If a proposal changes behavior, reassess the scope and route.
