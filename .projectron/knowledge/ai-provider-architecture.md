# AI provider and request architecture

## AI request throttling

The backend AI module uses code-managed, Redis-backed request throttling. No database policy model or migration is used.

Implementation is under `backend/src/modules/ai/throttling/`:
- `config/ai-throttling.config.ts` defines per-actor request limits.
- `services/ai-throttling.service.ts` increments fixed-window counters with an atomic Redis Lua script using Redis server time.
- `guards/ai-throttling.guard.ts` resolves authenticated staff/customer identity or guest IP, sets rate-limit headers, and returns HTTP 429 when the limit is exceeded.
- `ai-throttling.module.ts` obtains its Redis client from the shared Redis infrastructure.

Shared Redis infrastructure is under `backend/src/infrastructure/redis/`:
- `config/redis.config.ts` reads the Redis environment settings in one place.
- `contracts/redis.token.ts` defines the options injection token.
- `providers/redis.provider.ts` creates ioredis clients or returns connection options with consumer-specific overrides.
- `redis.module.ts` provides the shared configuration/provider to infrastructure consumers.
- Both AI throttling and the BullMQ messaging queue consume this module. They intentionally retain separate connection instances/options: AI uses lazy connection and a bounded retry setting, while BullMQ requires `maxRetriesPerRequest: null` and manages its own connection lifecycle.

Default limits are per identity, per 60 seconds:
- SUPER_ADMIN: 30
- ADMIN: 20
- MANAGER: 10
- EMPLOYEE: 5
- CUSTOMER: 5
- GUEST: 3

Staff chat, staff generate-text, staff generate-object, customer chat, and public chat share the same actor counter across endpoints. Redis failures fail closed with HTTP 503. The limiter emits X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, and Retry-After when blocked.

This is request throttling only. It does not meter tokens, estimate costs, store usage analytics, or use database-backed configuration. Update limits in code and deploy to change them.

Detailed implementation notes: `docs/architecture/ai-throttling.md`.

## AI domain tools

The native AI SDK tool providers live under `backend/src/modules/ai/tools/` and are composed by `AIToolRegistry`:
- Store: public store profile, contact, currency, timezone, and active shipping information.
- Product: public published-product search and product details, including pricing, media, variants, and stock.
- Customer: authenticated customer profile and saved delivery addresses. Tools are exposed only for customer contexts and use the verified customer ID.
- Order: authenticated customer order list and order details. Queries are scoped by the verified customer ID.
- Cart: authenticated customer cart read, add item, update quantity, remove item, and clear the cart. Mutations use existing Cart application services, validate added products through the published storefront product-detail use case, enforce available stock for quantity updates, and remain scoped to the verified customer ID.

Each provider returns native AI SDK `tool()` definitions and authorizes execution through `AIAuthorizationService`. Trusted actor identity is captured from `AIRequestContext`, never accepted from model arguments. Product and Store tools are public read tools; Customer, Order, and Cart tools are customer-only and storefront-channel restricted. Cart mutations are available only when the customer explicitly asks the assistant to perform the action.

`AIModule` imports the relevant Product, Order, Customer, and Cart modules and registers each tool service/provider. No database schema or migration is required for these tools.
