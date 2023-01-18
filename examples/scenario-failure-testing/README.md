# Failure Testing Scenario

This scenario stresses failure handling:
- injected delays
- intermittent drops
- retries and backoff behavior

## Goal
Validate the system’s correctness and stability under transient failure.

## Run
```bash
cd platform/iot-simulator
./gradlew run --args="--scenario ../../examples/scenario-failure-testing/scenario.json --config ../../configs/simConfig.json"
```