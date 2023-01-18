# System Components

## Runtime
Entry point that:
- loads config + scenario
- initializes components
- runs simulation clock (real-time or accelerated)
- collects results

## Event Sources
Generate events using profiles:
- steady rate
- burst
- ramp-up/ramp-down
- replay from file

## Hub / Router
Routes events to consumers/sinks using:
- topic/type routing
- round-robin
- broadcast
- partitioning keys

## Failure Model
Injects:
- delay (latency)
- drop rates
- timeouts
- retries / retry storms
- partial component shutdown

## Sinks / Consumers
Where events end up:
- stdout/log
- file output
- in-memory metrics collector
- (optional future) HTTP/queue/database
