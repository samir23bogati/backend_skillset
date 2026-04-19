# SKILL.md — Byaparhouse Backend

> This file is the **authoritative context document** for AI assistants working on this codebase.
> Always read this file before making changes. Follow every rule here strictly.

---

## 1. Project Overview

**Byaparhouse** is a full-stack, reel-based e-commerce platform with:
- TikTok / Instagram reel commerce (browse reels → buy products)
- Live selling sessions (real-time video commerce)
- Rider delivery logistics (warehouse → customer doorstep)
- In-app messaging with voice/video calling
- Support chat with shift-based agent routing
- Services marketplace (freelance / rental / 24×7 categories)
- Monetization, settlements, gift cards, promo codes, wallets

**Runtime:** Node.js + TypeScript  
**Framework:** Express.js  
**Entry point:** `src/server.ts`

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Language | TypeScript 5.x (strict mode) |
| Runtime | Node.js (LTS) |
| Framework | Express 4.x + `express-async-errors` |
| Primary DB | PostgreSQL (via `pg` pool) |
| Document DB | MongoDB (via Mongoose 8.x) |
| Cache / State | Redis (`ioredis` + `redis` v5) |
| Queue / Jobs | BullMQ (backed by Redis) |
| Event Bus | Internal `event-bus.service.ts` + KafkaJS |
| Real-time | Socket.IO 4.x (`src/modules/notification/gateway/websocket.gateway.ts`) |
| Video Calls | LiveKit (`livekit-server-sdk`) |
| Push Notifs | Firebase Admin (FCM) |
| File Storage | AWS S3 (`@aws-sdk/client-s3`) |
| Media Processing | `sharp` (images), `ffmpeg-static` (videos), `canvas` (thumbnails) |
| Auth | JWT (`jsonwebtoken`) + bcrypt + OTP (`otplib`) |
| Validation | `express-validator` |
| Scheduling | Custom `scheduler.service.ts` |
| Containerization | Docker / Docker Compose |

---

## 3. Monorepo Workspace Layout

```
backend/
├── src/
│   ├── config/          # env, database, redis config singletons
│   ├── middleware/       # auth, rate-limit, error-logger middleware
│   ├── models/
│   │   ├── User.ts      # shared User model
│   │   ├── mongodb/     # Mongoose schemas (content, feeds, messages, etc.)
│   │   └── postgres/    # TypeScript wrappers for PG tables
│   ├── modules/         # Feature modules (one dir per domain)
│   ├── repositories/    # Top-level cross-cutting repositories
│   ├── routes/          # Central route aggregator (index.ts)
│   ├── services/        # Top-level singleton services (error-logging, etc.)
│   ├── shared/
│   │   ├── middleware/  # Shared middleware (RBAC, etc.)
│   │   ├── repositories/# Shared repository utilities
│   │   ├── services/    # Cache, queue, kafka, storage, scheduler, etc.
│   │   ├── utils/       # Pure utility functions
│   │   └── workers/     # BullMQ workers (product, reel, service, maintenance)
│   ├── types/           # Global TypeScript type definitions
│   ├── utils/           # App-level utilities
│   └── server.ts        # Express app init + startup sequence
├── migrations/          # Raw SQL migration files (numbered sequentially)
├── scripts/             # One-off scripts (create-superadmin, seed-*, migrate)
├── apis/                # .http test files (REST Client format)
├── docs/                # Supplemental documentation
├── tests/               # Integration / unit tests
├── Dockerfile
├── docker-compose*.yml
└── SKILL.md  ← you are here
```

---

## 4. Module Architecture

Every feature lives inside `src/modules/<domain>/` and follows this internal layout:

```
<module>/
├── controllers/          # HTTP request handlers (thin — delegate to services)
├── services/             # Business logic
├── repositories/         # All DB queries (PG or Mongoose) — NO raw SQL in services
├── validators/           # express-validator chains
├── handlers/             # Socket.IO event handlers (if real-time)
├── jobs/                 # BullMQ job definitions / workers (if async)
└── index.ts              # Public surface: exports routes + initialization fn
```

**Golden rule:** Controllers → Services → Repositories. Never skip a layer.

### Active Modules

| Module | Key Responsibility |
|---|---|
| `auth` | Registration, login, OTP, social OAuth, sessions, roles, permissions |
| `store` | Store CRUD, verification, staff invites, change requests, reviews |
| `product` | Products, variants, attributes, images, wizards, specifications |
| `product-offer` | Offers, campaigns, price snapshots |
| `product-promo` | Promo codes — store/service scoped |
| `product-variant` | Variant management |
| `product-media` | Images and video media for products |
| `product-specification` | Spec sheets |
| `cart` | Shopping cart with promo & gift card support |
| `order` | Order lifecycle, status history, delivery proof |
| `payment` | Payments, attempts, wallets, escrow, gift cards, settlements |
| `wallet` | User wallet, transactions |
| `gift-card` | Gift card issuance, transfers, redemption |
| `delivery` | Delivery charge configs, geofencing |
| `rider` | Rider profiles, assignments, delivery flow, earnings, COD, ratings |
| `warehouse` | Warehouse logistics, QR scanning, order routing |
| `qr-order` | QR-based order handoff with outbox relay |
| `messaging` | 1-to-1 chat, attachments, voice/video calls, support chat |
| `live` | Live selling: sessions, orders, socket handlers, recording |
| `notification` | WebSocket gateway, FCM push notifications, admin event handlers |
| `reel` | Reel ingestion (TikTok/Instagram), stats, views |
| `search` | Full-text search across products/stores |
| `analytics` | Platform analytics |
| `monetization` | Creator/seller monetization, commission settlements |
| `category` | Category tree with service-type & 24×7 flags |
| `brand` | Brand management (luxury flag) |
| `service` | Service marketplace — freelance, rental, 24×7 |
| `vehicle` | Rider vehicle types |
| `wishlist` | User product wishlists |
| `address` | User addresses (Google Maps integrated) |
| `blog` | Blog posts |
| `contact` | Contact form |
| `company-contact` | Company contacts |
| `history` | User history / activity log |

---

## 5. Database Rules (CRITICAL)

### Which DB for what?

| Use MongoDB | Use PostgreSQL |
|---|---|
| Reels, feeds, posts | Orders, order items, order status history |
| Messages, conversations, call sessions | Payments, wallets, escrow, settlements |
| Live session chats | Products, variants, attributes, specifications |
| Reel stats, view events | Stores, store_locations, store_user_roles |
| Notifications (ephemeral) | Users, auth_users, sessions, devices, OTPs |
| Cart items (transient, frequent writes) | Roles, permissions, role_permissions |
| Analytics events | Inventory, delivery charge configs |
| | Gift cards, promo codes, offers |
| | Rider profiles, earnings, ratings |
| | Warehouses, vehicle types |
| | Audit logs, error logs |

### Snapshot Rule

> **Snapshots are captured ONLY at WRITE time, NEVER read-time.**

- When an order is placed → snapshot product name, price, image into `order_items`
- When a promo is applied → snapshot discount details into the order
- When a gift card is redeemed → snapshot balance at time of use
- Never re-derive snapshots from live data

### Migration Convention

- Files: `migrations/NNN_description.sql`
- Numbers are sequential; **never reuse or rename old migration numbers**
- Each file must be idempotent using `IF NOT EXISTS` / `IF EXISTS`
- Run via: `npm run migrate` (uses `scripts/run-migrations.ts`)
- New table example: create the migration file, then run it

---

## 6. API Design Conventions

### Route Registration

Central router: `src/routes/index.ts` aggregates all module routes under `/api`.

All routes are mounted at both `/api` and `/api/v1`.

### Route File Pattern

```typescript
import { Router } from 'express';
import { authenticate } from '../../middleware/auth';
import { authorize } from '../../shared/middleware/rbac.middleware';
import { validateRequest } from '../../middleware/validate-request';
import { FooValidator } from './validators/foo.validator';
import { FooController } from './controllers/foo.controller';

const router = Router();
const controller = new FooController();
const validator = new FooValidator();

router.get('/', authenticate, controller.list.bind(controller));
router.post('/', authenticate, authorize(['admin']), validator.create(), validateRequest, controller.create.bind(controller));

export default router;
```

### Response Shape

All API responses use this envelope:

```json
{ "success": true, "data": { ... } }
{ "success": false, "message": "Human-readable error" }
```

For lists with pagination:
```json
{ "success": true, "data": [...], "total": 123, "limit": 20, "offset": 0 }
```

### Error Handling

- Use `express-async-errors` — all thrown errors in async route handlers propagate automatically
- Global error handler in `src/middleware/error-logger.middleware.ts`
- Log errors via `errorLoggingService` (persisted to PostgreSQL and/or logged)

---

## 7. Authentication & Authorization

### Auth Middleware

`src/middleware/auth.ts` exports `authenticate` middleware.

Attaches to `AuthRequest`:
- `req.userId` — the authenticated user's MongoDB `_id` string
- `req.user` — user object with `email`, `roles[]`, etc.

### RBAC

`src/shared/middleware/rbac.middleware.ts` exports `authorize(roles[])`.

System roles: `superadmin`, `admin`, `support`, `store_owner`, `store_staff`, `rider`, `user`.

---

## 8. Real-time / WebSocket Patterns

### Gateway

`src/modules/notification/gateway/websocket.gateway.ts` — singleton Socket.IO server attached to the HTTP server.

- `getWebSocketGateway()` — returns the gateway instance
- `gateway.isUserOnline(userId)` — check if user has an active socket

### Socket Rooms

Users join rooms named `user:<userId>` on connection.

Conversations join rooms named `conversation:<conversationId>`.

### Broadcasting

```typescript
import { messagingBroadcaster } from '../handlers/messaging-socket.handler';

messagingBroadcaster.sendToUser(userId, 'event_name', payload);
messagingBroadcaster.sendToConversation(conversationId, 'event_name', payload);
```

### Socket Handler Init Pattern

Socket handlers are initialized at server startup in `server.ts`:

```typescript
const { initializeMessagingSocketHandlers } = await import('./modules/messaging/handlers/messaging-socket.handler');
initializeMessagingSocketHandlers();
```

---

## 9. Background Jobs / Queues

### Queue Service

`src/shared/services/queue.service.ts` — manages BullMQ queues.

### Worker Pattern

```typescript
// src/shared/workers/my.worker.ts
import { Worker } from 'bullmq';

export function createMyWorker() {
  const worker = new Worker('my-queue', async (job) => {
    // process job
  }, { connection: redisConnection });
  return worker;
}
```

Workers are started in `server.ts` inside `startServer()`, gated by `config.enableBackgroundJobs`.

### Scheduled Jobs

`src/shared/services/scheduler.service.ts` — cron-like scheduled tasks initialized via `initializeScheduledJobs()`.

---

## 10. Caching (Redis)

`src/shared/services/cache.service.ts` — wraps Redis with TTL-based get/set/invalidate.

```typescript
import { cacheService } from '../shared/services/cache.service';

// Get or set a cache entry
const result = await cacheService.getOrSet(
  'cache-key',
  async () => fetchFromDB(),
  ttlSeconds
);

// Invalidate
await cacheService.invalidate('cache-key');
```

Pattern: cache hot read paths (product listings, category trees, store profiles) with short TTLs (60–300s). Never cache financial or inventory data.

---

## 11. File Storage

`src/shared/services/storage.service.ts` — wraps AWS S3.

```typescript
import { storageService } from '../shared/services/storage.service';

const url = await storageService.uploadFile(buffer, key, contentType);
const signedUrl = await storageService.getSignedUrl(key);
await storageService.deleteFile(key);
```

Media uploaded by users (product images, reel videos, chat attachments) go through this service.

---

## 12. Messaging Module Deep Dive

The messaging module (`src/modules/messaging/`) handles:

- **1-to-1 conversations** (MongoDB `conversations` collection)
- **Messages** (MongoDB `messages` collection) — types: `text`, `image`, `video`, `audio`, `file`, `call_log`
- **Attachments** — processed and stored on S3 via `messaging-attachment.service.ts`
- **Support chat** — "Byaparhouse Team" virtual identity, shift-based agent routing
- **Voice/Video calls** — LiveKit rooms, session tracking via `CallSessionModel`

### Support Chat Architecture

- A single "Byaparhouse Team" user account (email defined in `support-chat.constants.ts`) acts as the support identity.
- All customer ↔ support conversations are between the customer user ID and the support team user ID.
- Support agents log in with their own accounts (role: `support`).
- When agents send messages in support conversations, the message is stored with their `agent_id` but the `sender_id` is masked to the support team ID.
- `support-shift.service.ts` tracks which agents are on-shift via Redis sets.
- New messages to the support team are routed to all on-shift agents via the broadcaster.

---

## 13. Rider Module Deep Dive

The rider module (`src/modules/rider/`) handles:

- **Rider profiles** — registration, document upload, approval workflow
- **Delivery assignment** — picking up orders from warehouse, delivering to customers
- **QR scan flow** — warehouse QR → rider scan → status update chain
- **COD (Cash on Delivery)** — cash collection tracking, payment confirmation
- **Earnings** — per-delivery earnings, monthly history, success rate
- **Ratings** — customer ratings for riders

### Delivery Status Flow

```
order_placed → warehouse_received → rider_assigned → rider_picked_up
→ rider_arrived_at_customer → delivered (or failed)
```

### Rider Routes

- `rider-self.routes.ts` — rider's own profile, earnings, history
- `rider-delivery.routes.ts` — delivery actions (accept, pickup, deliver, COD)
- `rider-admin.routes.ts` — admin management of riders

---

## 14. Live Selling Module

`src/modules/live/` handles:

- **LiveKit room** creation and token issuance
- **Live sessions** — start, end, recording URL
- **Live orders** — orders placed during a live session (linked to `live_orders` PG table)
- **Socket handlers** — viewer joins/leaves, chat messages during live

---

## 15. TypeScript Conventions

- **Strict mode** is enabled in `tsconfig.json`
- Always type `Request` as `AuthRequest` when accessing `req.userId` or `req.user`
- Use `Promise<void>` or `Promise<any>` for controller methods
- Repositories return typed interfaces, not raw DB rows
- Avoid `any` — use specific types or generics

### AuthRequest Pattern

```typescript
import { AuthRequest } from '../../../middleware/auth';

async myController(req: Request, res: Response) {
  const authReq = req as AuthRequest;
  const userId = authReq.userId!;
  const roles = authReq.user?.roles;
}
```

---

## 16. Environment Variables

All env vars are loaded via `src/config/env.ts` which re-exports a typed `config` object.

Never access `process.env` directly — always use `config.<key>`.

Key env vars:

| Variable | Purpose |
|---|---|
| `PORT` | Server port |
| `NODE_ENV` | `development` / `production` |
| `MONGODB_URI` | MongoDB connection string |
| `POSTGRES_*` | PostgreSQL connection params |
| `REDIS_URL` | Redis connection URL |
| `JWT_SECRET` | JWT signing secret |
| `AWS_*` | S3 credentials and bucket |
| `FIREBASE_*` | FCM / Firebase Admin credentials |
| `LIVEKIT_*` | LiveKit host, API key, secret |
| `CORS_ORIGIN` | Allowed origins (comma-separated) |
| `ENABLE_BACKGROUND_JOBS` | `true` to enable BullMQ workers |

See `.env.example` for the full list.

---

## 17. Adding a New Feature — Checklist

1. **Migration first**: create `migrations/NNN_create_<table>.sql`, run `npm run migrate`
2. **Model**: add Mongoose schema to `src/models/mongodb/` OR PostgreSQL type to `src/models/postgres/`
3. **Repository**: create `src/modules/<domain>/repositories/<name>.repository.ts` — all SQL/Mongoose queries here
4. **Service**: create `src/modules/<domain>/services/<name>.service.ts` — business logic, calls only repository
5. **Validator**: create `src/modules/<domain>/validators/<name>.validator.ts` — use `express-validator`
6. **Controller**: create `src/modules/<domain>/controllers/<name>.controller.ts` — thin, delegates to service
7. **Routes**: create or update `src/modules/<domain>/<name>.routes.ts`
8. **Register**: add route in `src/routes/index.ts`
9. **Test**: add HTTP test requests to `apis/` using REST Client format

---

## 18. Testing & Development

### Dev Server

```bash
npm run dev          # starts nodemon + ts-node
```

### Build

```bash
npm run build        # tsc → dist/
npm start            # runs dist/src/server.js
```

### Database

```bash
npm run migrate                  # run pending migrations
npm run migrate:reset            # reset all migrations (destructive!)
npm run create-superadmin        # seed superadmin user
npm run seed:roles               # seed roles & permissions
npm run seed:payment-methods     # seed payment methods
npm run seed:gift-cards          # seed gift cards
```

### API Testing

HTTP test files are in `apis/` — use VS Code REST Client extension.

Files named like `test-<feature>-api.http`.

---

## 19. Common Gotchas

- **Never put raw SQL inside a Service** — always go through a Repository
- **Never read-time snapshot** — snapshots written only at the moment of transaction
- **Socket.IO rooms** — users are in `user:<id>` rooms, conversations in `conversation:<id>` rooms
- **Support messages** — `sender_id` in MongoDB is the support team virtual user ID; `agent_id` tracks the real agent
- **Rider QR scan** — triggers a chain of status updates across `warehouse_orders`, `order_status_history`, and `delivery_stops`
- **BullMQ workers** — only start if `ENABLE_BACKGROUND_JOBS=true` (except reel and service workers, which always start)
- **CORS** — `CORS_ORIGIN` supports comma-separated origins; used in `server.ts` startup
- **`express-async-errors`** must be imported at the very top of `server.ts` before Express
- **MongoDB `_id`** values should always be cast with `String()` before comparison or storage in PostgreSQL foreign keys

---

## 20. Key Files Quick Reference

| File | Purpose |
|---|---|
| `src/server.ts` | App bootstrap, middleware, startup sequence |
| `src/config/env.ts` | Typed environment config |
| `src/config/database.ts` | PG pool + MongoDB connection |
| `src/config/redis.ts` | Redis client init |
| `src/routes/index.ts` | Central route aggregator |
| `src/middleware/auth.ts` | JWT authentication middleware |
| `src/shared/middleware/rbac.middleware.ts` | Role-based access control |
| `src/shared/services/cache.service.ts` | Redis cache abstraction |
| `src/shared/services/queue.service.ts` | BullMQ queue management |
| `src/shared/services/storage.service.ts` | S3 file storage abstraction |
| `src/shared/services/event-bus.service.ts` | Internal event bus |
| `src/shared/services/kafka.service.ts` | Kafka producer/consumer |
| `src/shared/services/scheduler.service.ts` | Cron job scheduler |
| `src/modules/notification/gateway/websocket.gateway.ts` | Socket.IO gateway singleton |
| `src/modules/messaging/support-chat.constants.ts` | Support team identity constants |
| `src/modules/messaging/services/support-shift.service.ts` | On-shift agent tracking (Redis) |
| `src/services/error-logging.service.ts` | Error persistence service |
| `src/middleware/error-logger.middleware.ts` | Global error handler |
