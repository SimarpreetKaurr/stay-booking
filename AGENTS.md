# Project guidance

- Keep the backend a modular monolith; place domain code in its feature package.
- Keep shared infrastructure in `server/src/main/java/com/staybooking/shared`.
- Use PostgreSQL as the durable inventory source of truth; respect consistent lock ordering for multi-room bookings.
- Never commit credentials. Use `.env.example` for variable names and local `.env` for values.
- Add focused tests for overlapping stays, refunds, and multi-room concurrency.
- Run backend tests with `cd server && ./mvnw test`; run client checks with `cd client && npm run lint && npm run build`.
