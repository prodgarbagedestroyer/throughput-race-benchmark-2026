# Throughput Race Benchmark 2026

Requests per second race: **Node.js vs Python vs Go vs Rust** under ramping concurrency.

## Results (Apple M4, 24 GB RAM)

| Runtime | c=10 | c=100 | c=500 | c=1000 |
|---------|------|-------|-------|--------|
| **Go** | 73,062 | **84,960** | 71,766 | 68,161 |
| **Rust** | 59,295 | 59,131 | 58,571 | **59,995** |
| Node.js | 58,812 | 55,325 | 48,725 | 47,348 |
| Python | 10,424 | 5,236 | 121 | 5,522 |

## Key Findings

- **Go wins peak throughput** at 84,960 RPS (c=100)
- **Rust wins consistency** — ~59K RPS at every concurrency level, zero degradation
- **Node.js degrades 20%** from c=10 to c=1000
- **Python collapses** at c=500 (single-threaded http.server)

## Methodology

- **Load tool:** wrk 4.2.0
- **Duration:** 10s per concurrency level
- **Threads:** 4
- **Concurrency levels:** 10, 100, 500, 1000
- **Endpoint:** POST /work (JSON serialize + 1KB buffer alloc)
- **Servers:** same implementations from [memory-race-benchmark-2026](https://github.com/prodgarbagedestroyer/memory-race-benchmark-2026)

## Visualization

Feeds a Remotion bar-race composition in [prod.garbagedestroyer](https://github.com/prodgarbagedestroyer/prod.garbagedestroyer).
