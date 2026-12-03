# Review method

1. Establish intended behavior and the comparison base. Inspect relevant staged and unstaged changes, entry points, callers, and tests. Include generated code when it can affect the delivered behavior.
2. Look for concrete correctness, authorization, data integrity, compatibility, regression, performance, and state failure paths. Consider meaningful negative cases, retries, and interrupted transitions. Evaluate complexity, duplicate paths, generated boilerplate, defensive branches, and abstractions by their concrete cost or effect.
3. Challenge assumptions in the change and the request. Identify a scenario and affected user or system for each material finding. Resolve material doubt with an authorized check or existing evidence where practical. Distinguish confirmed defects, inferred risks, coverage gaps, and preferences.
4. Prioritize findings by impact and likelihood. Give the location, triggering conditions, observable consequence, and a bounded corrective direction where useful. Scope a no-findings conclusion to what was reviewed.
