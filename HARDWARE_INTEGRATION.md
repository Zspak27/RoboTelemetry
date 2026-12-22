# RoboTelemetry — Hardware integration

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: Supplied RoboTelemetry_Source.zip / robotelemetry/index.html (local snapshot; deployed parity not verified). Static review only; runtime tests and applicant authorship are not established by this document.

The reviewed HTML has no physical telemetry interface. Proposed design only: ROS 2 robot or low-voltage ESP32/Raspberry Pi sensor → authenticated bridge → MQTT broker → backend validation/storage → WebSocket or HTTPS dashboard. Keep synthetic and physical state separate.

Suggested schema: device_id, timestamp_utc, battery_percent, temperature_c, latency_ms, source. Define latency measurement method rather than treating arbitrary values as network measurements. Require registered device identity, TLS, scoped credentials, timestamp freshness and disconnect timeout. Never label a device connected based on registration alone.

Start with authorised read-only telemetry; do not issue robot motion commands. Test on a safe bench with genuine sensor records and disconnect/reconnect logs. No physical connection or production deployment is established.
