# Stay Booking Platform

Search hotel rooms, hold one while you check out, and book it, without two guests ever getting the same room on the same night.

> **Status: in development.** Features and numbers below are goals, not results.

## Goals

| Metric | Target | Measured |
|---|---|---|
| Double bookings with 100 concurrent requests for one room | 0 | TBD |
| Search throughput | ≥ 500 requests/sec | TBD |
| Search latency at that load, p95 | < 60 ms | TBD |
| Retries with the same idempotency key | 1 booking | TBD |

## Features

- [ ] Register and log in (Spring Security, JWT, hashed passwords)
- [ ] Search by city, dates and guests
- [ ] Temporary room hold (10 minutes)
- [ ] Book, view and cancel reservations
- [ ] Idempotent booking requests
- [ ] React frontend

## Tech stack

Java 21, Spring Boot 4.2, Spring Security, Spring Data JPA, Flyway, PostgreSQL, Redis, React with TypeScript, Docker Compose, JUnit 5, Testcontainers, k6.

## Booking flow

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant R as Redis
  participant D as PostgreSQL
  U->>A: Hold room for dates
  A->>R: Set hold keys for every night, with expiry
  A-->>U: Hold ID
  U->>A: Confirm (Idempotency-Key)
  A->>R: Check the hold belongs to user
  A->>D: Lock room row, insert nights and booking
  D-->>A: Commit or conflict
  A->>R: Release hold
  A-->>U: Booking or 409
```

## Design rules

- **PostgreSQL is the source of truth.** A `room_nights` table has a primary key on `(room_id, night)`. Confirming locks the room row (`SELECT ... FOR UPDATE`) and inserts one row per night. Cancelling deletes those rows and keeps the booking as `CANCELLED`.
- **Redis holds only improve the experience.** Use a Lua script so all nights are held or none are. Release a hold only if the caller owns it.
- **Dates:** check-in is included, check-out is not, so back-to-back stays are allowed.
- **Idempotency:** store `(user_id, key)` as unique, with a hash of the request and the response, in the same transaction as the booking. The same key returns the same result; the same key with a different request is rejected.
- **Redis down:** holds and confirmations return 503. Search still works.

## Data model

`users`, `hotels`, `rooms`, `bookings`, `room_nights`, `idempotency_keys`

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/register`, `/api/auth/login` | Account and token |
| `GET` | `/api/search` | Available rooms |
| `POST` | `/api/holds` | Hold a room |
| `POST` | `/api/bookings` | Confirm a hold |
| `GET` | `/api/bookings` | My bookings |
| `DELETE` | `/api/bookings/{id}` | Cancel |

## Build plan

| # | Milestone | Done when |
|---|---|---|
| 1 | Docker Compose, schema migrations, seed data | App starts from a fresh clone |
| 2 | Authentication | Users can't see or cancel others' bookings |
| 3 | Search and booking without Redis | 100-request concurrency test passes |
| 4 | Redis holds | Expired holds free the room |
| 5 | Idempotency and cancellation | Retry and rebooking tests pass |
| 6 | Load tests and indexes | Targets measured |
| 7 | React UI and CI | Full flow works in the browser |

## Testing

Use real PostgreSQL and Redis through Testcontainers.

- **Concurrency:** start 100 threads together (`CountDownLatch`) for the same room and dates. Exactly 1 succeeds, 99 get a conflict, and the database holds one booking.
- **Test both layers:** run it through the hold API, and again calling the database booking service directly. Otherwise Redis may stop 99 requests and the database protection is never tested.
- **Also cover:** overlapping and back-to-back dates, expired holds, another user's hold, concurrent retries with one key, cancel then rebook, invalid dates, Redis down.

## Load testing

Seed a stated amount of data (for example, 100 hotels, 2,000 rooms and 50,000 bookings). Run k6 at a constant arrival rate of 500 requests/sec for 5 minutes after a warm-up, with varied search inputs. Record p95, error rate (target below 1%), dropped iterations, hardware and commit. Test booking writes separately.

## Running locally

To be written after milestone 1.

## Limitations

- No payments.
- A learning project, not ready for real customers.



##REMINDER

Why These Numbers Work (and How to Hit Them Locally)
100 concurrent booking requests (0 overbookings): Impressive enough to trigger good concurrency follow-up questions in interviews, yet completely realistic to verify in under 2 seconds using the ExecutorService + CountDownLatch JUnit test (just set int threads = 100; and make sure your HikariCP pool isn't starving—default pool size of 10–20 handles 100 queued requests cleanly with PostgreSQL row locks or Redis atomic holds).
500+ RPS with p95 under 60 ms: Credible for a single Spring Boot + Java 21 instance without sounding fabricated (claiming 10,000+ RPS on a student/personal project raises immediate red flags). On a local machine running Dockerized PostgreSQL and Redis, a GET /api/v1/stays or /availability endpoint backed by Redis caching and indexed PostgreSQL columns will comfortably clear 500 RPS with sub-60 ms p95 latency at 50–100 VUs in k6.

Once you wire up the endpoints, run both tests and swap in your exact measured numbers if your machine runs even faster (or slightly slower) so you can back them up with screenshots or k6 output in your repo README.
