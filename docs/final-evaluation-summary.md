# BobChows — Final Evaluation Summary

**Author:** Benjamin Bamisile · **Date:** November 20, 2026 · **Course:** Senior Seminar, Fall 2026

This document consolidates the evaluation evidence collected across the semester
for the final report. All artifacts referenced here live in the
`bobchows-backend` and `bobchows-frontend` repositories.

## 1. Research questions

- **RQ1 (real-time sync):** Does WebSocket push keep group-order state consistent
  for all participants under load, compared with the 5 s HTTP polling baseline?
- **RQ2 (usability):** Does collaborative group ordering create measurable extra
  coordination cost for users versus single-user ordering? *(Study A — planned)*

## 2. Study B — sync mechanism benchmark (RQ1)

- Harness: `research/benchmark/study-b.mjs` — simulates N concurrent clients
  watching a group order while `/api/benchmark/emit` fires a state change every 3 s.
- Environment: local Express + Socket.IO server, MongoDB Atlas.
- Protocol targets: update latency p95 ≤ 500 ms · read-your-write consistency
  p95 ≤ 1 s · error rate ≤ 1%.

| Users | Mode | Latency p95 | Consistency p95 | Errors | Verdict |
|-------|------|-------------|-----------------|--------|---------|
| 10    | WebSocket | 2 ms | 2 ms | 0.00% | PASS |
| 10    | Polling   | 43 ms | 2085 ms | 0.00% | FAIL (consistency) |
| 50    | WebSocket | 5 ms | 5 ms | 0.00% | PASS |
| 50    | Polling   | 89 ms | 2094 ms | 0.00% | FAIL (consistency) |
| 100   | WebSocket | 7 ms | 7 ms | 0.00% | PASS |
| 100   | Polling   | 1029 ms | 2093 ms | 0.00% | FAIL (latency + consistency) |

Full data: `research/benchmark/results-study-b.md`.

**Conclusion:** WebSocket push satisfies every protocol target at 10–100 concurrent
users with single-digit-millisecond p95 latencies. Polling fails the 1 s
consistency target at every workload (~2.1 s p95) and degrades to ~1 s update
latency at 100 users. WebSocket is the production default.

## 3. Automated test suite

Jest + ts-jest against a dedicated `bobchows_test` Atlas database. 4/4 tests pass:

1. `createGroupOrder` — creates a group order with 4 participants and a correct
   per-person split.
2. `confirmGroupPayment` — registers the payer atomically and rejects a duplicate
   confirm (race-condition regression).
3. `confirmGroupPayment` (4/4) — marks the group order paid and consolidates into
   a single order exactly once.
4. `getGroupOrder` — returns group orders where the user is initiator **or** a
   paid participant.

## 4. Known limitations / future work

- Study A usability evaluation (8–12 participants × 3 conditions, SUS ≥ 70) is
  scoped to run after exam period; pilot instrumentation is ready.
- Deployment config exists (`render.yaml`); a live deployment + end-to-end Stripe
  webhook test in production is the final step before class presentation.
- Polling remains available as a degraded fallback for restrictive networks.
