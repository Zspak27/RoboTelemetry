# RoboTelemetry — Technical specification

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: Supplied RoboTelemetry_Source.zip / robotelemetry/index.html (local snapshot; deployed parity not verified). Static review only; runtime tests and applicant authorship are not established by this document.

| Requirement | Source-review status |
|---|---|
| Six virtual robots and fleet summary | Present |
| Battery, temperature, latency and risk | Present |
| Fault injection, reset, pause and selection | Present |
| Chart and event log | Present |
| CSV with synthetic source label | Present |
| Physical connectivity, authentication, persistence | Absent in reviewed snapshot |

Non-functional targets (not measured): responsive layout, accessible interaction, bounded memory and reproducible behaviour. Random telemetry is not seeded; fault and reset controls trigger a tick even while paused. No production security or reliability claims are supported.
