# ADR 001: Stay inventory model

## Status

Proposed

## Decision

Use PostgreSQL exclusion constraints with `daterange` and GiST for individually bookable villas. Track room inventory as pooled per-night counts and protect multi-room reservations with a stable lock ordering. Redis may coordinate short-lived holds, while PostgreSQL remains the durable source of truth.

## Consequences

- Enable PostgreSQL's `btree_gist` extension in the initial migration.
- Use half-open stay ranges so checkout dates do not overlap the next guest's check-in.
- Acquire inventory locks in a deterministic order to reduce deadlocks.
- Keep booking and refund processing idempotent.
