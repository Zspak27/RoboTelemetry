# RoboTelemetry — System architecture

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: Supplied RoboTelemetry_Source.zip / robotelemetry/index.html (local snapshot; deployed parity not verified). Static review only; runtime tests and applicant authorship are not established by this document.

```mermaid
flowchart TD
 S[Six synthetic robots] --> T[JavaScript tick]
 T --> R[Risk and status rules]
 R --> H[Session history and event log]
 H --> D[DOM dashboard and Canvas chart]
 H --> C[CSV export]
 U[Pause / fault / reset controls] --> T
```
Single HTML file with CSS and JavaScript. Six robot objects are updated every 1.5 seconds while running. The browser computes status and risk, renders fleet metrics and charts, and exports session records. No backend, physical robot transport, authentication or persistent database is present in the reviewed snapshot.
