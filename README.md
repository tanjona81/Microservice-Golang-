# [Golang API]

A resilient, cloud-native microservice built in **Go**, containerized with **Docker**, orchestrated via **Kubernetes**, and instrumented for full-stack observability with **Prometheus** and **Grafana**.

This project focuses on production-grade backend architecture and implementing standardized error translation.

---

## Architecture & Resilience Patterns

* **Centralized API Error Mapping:** Intercepts domain, database, and downstream errors in a single middleware/handler layer, translating internal failures into consistent, structured JSON error payloads without leaking stack traces or internal details.
* **Circuit Breaker:** Wraps external service calls to monitor failure thresholds. Automatically trips to an `Open` state during downstream degradation to fail fast and prevent cascading failures, transitioning to `Half-Open` to probe recovery.
* **Retry with Exponential Backoff:** Handles transient network and upstream timeouts using bounded retries with exponential backoff, paired safely with the circuit breaker to avoid retry storms.
* **Observability:** Exposes custom application and resilience metrics (request latency histograms, error rates by mapped code, circuit breaker state transitions, and retry counts) scraped by **Prometheus** and visualized in **Grafana**.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Go |
| **Containerization** | Docker |
| **Orchestration** | Kubernetes (Deployments, Services) |
| **Metrics & Monitoring** | Prometheus |
| **Visualization** | Grafana |
