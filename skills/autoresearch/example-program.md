---
eval: make benchmark
metric: throughput_rps
direction: maximize
timeout: 300
max_experiments: 20
scope:
  - src/
  - lib/
exclude:
  - data/
  - .env
  - vendor/
---

# Research Directions

Optimize the HTTP server for maximum request throughput.

## Priorities
1. Connection pooling and reuse strategies
2. Buffer sizing and allocation patterns
3. Concurrency model (thread pool size, async batching)

## Constraints
- Must pass all existing tests (`make test`)
- No new dependencies
- Keep memory usage under 512MB
