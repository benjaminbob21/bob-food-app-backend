# BobChows — Backend

Node.js + Express + TypeScript API for **BobChows**, a collaborative social dining food-ordering platform. MongoDB (Mongoose), Auth0 JWT verification, Stripe Checkout + webhooks, and Socket.IO real-time group-order sync.

## Stack

- **Runtime:** Node.js + Express, TypeScript, ts-node / nodemon
- **Database:** MongoDB Atlas (Mongoose ODM)
- **Auth:** Auth0 — access tokens verified in middleware (`express-oauth2-jwt-bearer`)
- **Payments:** Stripe Checkout Sessions + webhook (`checkout.session.completed`)
- **Real-time:** Socket.IO rooms per group order (`group:<id>`), behind `USE_WEBSOCKET`

## Getting started

```bash
npm install
cp .env.example .env   # fill in MongoDB, Auth0, Stripe, Cloudinary values
npm run dev            # starts API (:7001) + Stripe CLI webhook forwarding
```

Required environment variables:

| Variable | Purpose |
|---|---|
| `MONGODB_CONNECTION_STRING` | Atlas cluster connection string |
| `AUTH0_AUDIENCE` / `AUTH0_ISSUER_BASE_URL` | JWT verification config |
| `STRIPE_API_KEY` / `STRIPE_WEBHOOK_SECRET` | Checkout sessions + webhook verification |
| `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | Restaurant image uploads |
| `FRONTEND_URL` | CORS origin for the SPA |
| `USE_WEBSOCKET` | `true` (default) = Socket.IO push; `false` = polling fallback |

## API surface (selected)

| Route | Description |
|---|---|
| `GET /api/restaurant/search/:city` | Search restaurants with cuisine filter + pagination |
| `GET /api/restaurant/:restaurantId` | Restaurant detail (menu, reviews) |
| `POST /api/order/checkout/create-checkout-session` | Create Stripe checkout session |
| `POST /api/order/checkout/webhook` | Stripe webhook — confirms payment, creates order |
| `GET /api/my/order` | User's orders with status tracking |
| `POST /api/order/group` | Create a group order (per-participant split) |
| `POST /api/order/group/join` | Join a group order |
| `POST /api/order/group/confirm-payment` | Atomically register a participant's payment |
| `GET /api/order/group` | Group orders where the user is initiator or paid participant |
| `GET/POST /api/reviews` | Restaurant reviews and ratings |
| `POST /api/benchmark/emit` | Dev-only: simulate a state change for Study B benchmarking |

## Real-time sync

`src/socket.ts` attaches a Socket.IO server to the same HTTP server. Clients join
`group:<groupOrderId>` rooms; every payment confirmation or restaurant status
change calls `emitGroupOrderUpdate`, which pushes the fresh state to the room.
See `research/benchmark/study-b.mjs` for the WebSocket-vs-polling benchmark and
`research/benchmark/results-study-b.md` for results.

## Testing

```bash
npx jest
```

Runs against a dedicated `bobchows_test` database on Atlas (see `test/setup.ts`).
Covers group-order creation, atomic duplicate-payment rejection, 4/4 consolidation
into a single order, and initiator/participant visibility.

## Deployment

`render.yaml` declares the web service (build: `npm run build`, start: `npm start`)
with WebSockets enabled. The app degrades to HTTP polling (`USE_WEBSOCKET=false`)
where WebSocket transport is blocked.
