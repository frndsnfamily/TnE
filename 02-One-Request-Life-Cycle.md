# One Request Lifecycle

1. User clicks Login.
2. Browser resolves DNS.
3. TCP handshake.
4. TLS handshake.
5. HTTPS request reaches Caddy.
6. Caddy forwards to Rust.
7. Rust queries PostgreSQL.
8. Rust sends SMTP request to Stalwart (if needed).
9. Telemetry is exported to the OpenTelemetry Collector.
10. Collector exports to SigNoz.
11. Response returns to the browser.
