# Verification method

1. Map each material criterion to an observation that distinguishes success from failure. Identify the entry point, environment, fixture, applicable project command, and expected result.
2. Use source, static analysis, or types to check structural properties. Use targeted unit or integration cases for behavior and actual runtime or browser paths for real user and system flows. Include migration, permissions, compatibility, retries, and recovery cases where those risks changed.
3. Establish a failing reproduction or representative pre-change baseline when it can distinguish a regression, prove a fix, or make comparisons meaningful. Keep relevant data, configuration, and conditions comparable. Run existing project commands from the intended working directory.
4. Attribute each result to the criterion and surface it exercised. Use a comparable baseline to identify pre-existing failures. When the result is inconclusive, identify the observation or environment that would resolve it.
