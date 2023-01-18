# Simulation Scenarios

Scenarios are stored under `examples/` and describe:
- event types
- load profile (burst/steady/replay)
- failure model parameters
- assertions/invariants
- output locations

## Recommended scenario format

Each scenario folder should include:
- `scenario.json` (the scenario definition)
- `README.md` (what it tests + how to run)
- `expected/` (optional expected outputs or invariants)

## Example invariants
- No event is processed more than once (idempotency)
- Order is preserved per partition key
- Retry storms do not exceed configured thresholds
- System converges after transient failures

## How to run
Run from runtime project and point to scenario/config:

```bash
./gradlew run --args="--scenario ../../examples/<scenario>/scenario.json --config ../../configs/simConfig.json"
