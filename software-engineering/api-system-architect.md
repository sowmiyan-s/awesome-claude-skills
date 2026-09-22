---
name: api-system-architect
description: Design, architect, and review production-grade APIs and distributed communication layers across REST, GraphQL, gRPC, and event-driven architectures. Use this skill when designing public or internal APIs, defining OpenAPI / Swagger contracts, implementing idempotency, rate limiting, circuit breakers, distributed tracing, authentication schemes, or microservice data contracts.
---

# API & Microservices System Architect 🌐⚡

A comprehensive skill for designing, documenting, and building resilient, high-throughput APIs and distributed service contracts. This skill enforces API design standards, bulletproof resilience patterns, zero-downtime evolution, and developer-delight developer experience (DX).

---

## 🏛️ Core Architectural Foundations

### 1. Protocol & Paradigm Selection Matrix

| Paradigm | Best Use Cases | Key Protocols / Formats | Tradeoffs & Considerations |
| :--- | :--- | :--- | :--- |
| **REST (HTTP/1.1 or H2)** | Public APIs, partner integrations, resource-centric CRUD | JSON, OpenAPI 3.1, RFC 7807 | High ecosystem compatibility; over/under-fetching risks |
| **GraphQL** | Multi-client frontends (Web + Mobile), aggregated data graphs | Schema Definition Language (SDL) | Client query flexibility; query complexity / N+1 risks |
| **gRPC / Protobuf** | Low-latency internal microservices, high-throughput RPC | HTTP/2, Binary Protocol Buffers | Ultra-fast serialization, typed contracts; browser barriers |
| **Event-Driven / Pub-Sub** | Async workflows, decoupled microservices, audit trails | Kafka, RabbitMQ, CloudEvents | Ultimate decoupling; eventual consistency & event schemas |

---

## 📐 RESTful API Design Standards

### 1. Resource Naming & URI Conventions
- Use plural nouns for resources: `/v1/organizations/{orgId}/billing-subscriptions` (never verbs like `/v1/getBillingSubscriptions`).
- Query parameters for filtering, sorting, and pagination:
  - `GET /v1/transactions?status=completed&sort=-created_at&limit=50&cursor=eyJpZCI6MTB9`
- Standardize on **Keyset / Cursor-based pagination** for high-volume datasets instead of offset/limit (`LIMIT 50 OFFSET 100000` causes disk thrashing).

### 2. Standard HTTP Status Codes & RFC 7807 Errors
Never return `200 OK` with `{ "error": "User not found" }`. Adhere to RFC 7807 `application/problem+json`:

```json
{
  "type": "https://api.example.com/errors/resource-not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "No active billing subscription exists for organization id: org_92819",
  "instance": "/v1/organizations/org_92819/subscription",
  "code": "SUBSCRIPTION_NOT_FOUND",
  "timestamp": "2026-09-22T08:15:00Z",
  "request_id": "req_88fbc291"
}
```

### 3. Idempotency Keys for State-Mutating Operations
All non-idempotent `POST` or `PATCH` payment, checkout, or creation endpoints MUST accept an `Idempotency-Key` header:
- Store the key with a unique TTL (e.g., 24 hours) in Redis.
- If a duplicate request arrives with the same key while processing, return `409 Conflict` or lock until the original response is ready and replay the identical cached response.

---

## 🛡️ Resilience & Security Patterns

### 1. Rate Limiting Algorithms
- **Sliding Window Log / Counter**: Recommended for granular rate limiting without edge-boundary bursts.
- Standard headers to emit on every response:
  ```http
  RateLimit-Limit: 100
  RateLimit-Remaining: 24
  RateLimit-Reset: 1727000000
  Retry-After: 60
  ```

### 2. Circuit Breaker & Fallbacks
- For downstream dependency calls, wrap client calls in a Circuit Breaker (Closed -> Open -> Half-Open).
- Fast fail when error threshold exceeds 50% over a 10-second rolling window to prevent thread starvation.

### 3. Observability & Distributed Tracing
- Inject and propagate W3C TraceContext headers (`traceparent`, `tracestate`) across all internal microservice calls.
- Correlate logs with `trace_id` and `span_id` for instant root-cause analysis in Datadog, Jaeger, or OpenTelemetry collectors.

---

## 🚫 API Design Anti-Patterns

1. **Leaking Database Models**: Never serialize ORM models directly to API responses. Always use explicit Data Transfer Objects (DTOs) / serializers to prevent leaking password hashes, internal foreign keys, or internal flags.
2. **Breaking Changes Without Versioning**: Never delete fields, change types, or alter status codes in place. Add optional fields or introduce new URL path versions (`/v2/`).
3. **Ignoring Unbounded Queries**: Never permit unbounded `SELECT *` without mandatory pagination limits (`max_limit: 100`).
4. **Chatty Microservices**: Avoid forcing frontends to make 10 consecutive API calls to render a single screen. Provide composite endpoints or a BFF (Backend for Frontend) layer.

---

## 📋 API Architecture Checklist

- [ ] Complete OpenAPI 3.1 or GraphQL schema specification with accurate field types and descriptions.
- [ ] Explicit HTTP status codes and RFC 7807 standardized error envelopes.
- [ ] Cursor-based pagination on all list endpoints.
- [ ] `Idempotency-Key` enforcement on payment and critical creation flows.
- [ ] Sliding-window rate limiting with standard informative response headers.
- [ ] Distributed trace IDs (`traceparent`) propagated through all service hops.
- [ ] Strict input validation using schemas (Zod, Pydantic, Joi, or Go validator).
