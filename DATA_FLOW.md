# RoboTelemetry — Data flow and analytical methods

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: Supplied RoboTelemetry_Source.zip / robotelemetry/index.html (local snapshot; deployed parity not verified). Static review only; runtime tests and applicant authorship are not established by this document.

```mermaid
flowchart LR
 T[Timer or manual tick] --> S[Robot state]
 S --> R[Risk and status]
 R --> H[Sample buffers]
 H --> D[Dashboard and chart]
 H --> C[CSV]
```
- Battery declines by a random amount up to 0.3 percentage points per tick, bounded 0–100. Temperature is bounded 25–95 °C; fault adds heat. Normal latency is approximately 20–90 ms; injected fault approximately 500–900 ms.
- Risk = round(clamp(max(2 × (temperature − 40), 3 × (35 − battery), (latency − 100)/6), 0, 100)). Fault flag overrides status; otherwise risk ≥ 50 gives Warning, else Online.
- This is a heuristic, not validated predictive maintenance or measured network latency.
- Retention: 60 samples per robot, 12,000 fleet records, 100 events; memory only.
- CSV: timestamp, robot, status, battery_percent, temperature_c, latency_ms, risk, source (SIMULATED).
