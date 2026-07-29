# The Big Picture

```text
User
 │
 ▼
Browser
 │ HTTPS
 ▼
Cloudflare
 │
 ▼
GCP VM
 │
 ▼
Caddy
 │
 ▼
Rust (Axum/Tokio)
 ├── PostgreSQL
 ├── Stalwart Mail
 └── OpenTelemetry SDK
          │
          ▼
   OTLP Collector
          │
          ▼
        SigNoz
```

Each component will be explored in later chapters.
