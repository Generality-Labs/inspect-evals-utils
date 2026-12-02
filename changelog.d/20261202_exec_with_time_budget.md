### Added

- `exec_with_time_budget` and `TimeBudgetResult` in `inspect_evals_utils.time_budget`, moved from UKGovernmentBEIS/inspect_evals#2842. It runs a command in the sandbox with a time budget and reports whether the program overran, so a scorer can score an overrun as a fail while a stalled sandbox still raises. Unlike `exec(timeout=...)`, it gives the same answer on every sandbox provider, because the deadline is enforced and reported from inside the sandbox.
