# Design Decisions

## Configuration-driven behavior
Most simulation behavior is defined in JSON configs so new scenarios can be created without editing code.

**Tradeoff:** config complexity increases; mitigated by schema docs and example scenarios.

## Deterministic replay
Replay mode is prioritized for debugging and regression checks.

**Reason:** debugging distributed system issues requires reproducible inputs.

## Failure injection as a first-class feature
Failures are modeled intentionally (timeouts, drops, throttling, partial outages), not treated as “edge cases.”

**Reason:** real systems are defined by how they behave under failure, not under perfect conditions.

## Scenario packaging
Scenarios live outside the runtime project so they can be versioned and shared independently.

**Reason:** teams often want multiple scenario packs (CI scenarios vs load test scenarios).
