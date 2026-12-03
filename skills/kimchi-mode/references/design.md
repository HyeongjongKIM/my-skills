# Design method

1. Identify the user outcome, existing behavior, and constraints. Trace relevant callers, lifecycle, ownership, state transitions, data stores, and external contracts.
2. Start with reuse, removal, or extension of existing structures. Define representations and types that express invariants. Identify compatibility for existing data and callers, retry and partial-failure behavior, and rollout or rollback needs where applicable.
3. Compare feasible options by complexity, integration effort, testability, reversibility, and operating cost. Make uncertainty and limiting constraints explicit.
4. Recommend the simplest option that meets the requirements and explain what would change the decision. Define observable success, failure, and preservation criteria. Return the recommendation, trade-offs, acceptance, and consequential decisions still open.
