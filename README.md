# Flower Nursery E-commerce

A full-stack flower nursery storefront prototype for browsing flower saplings, viewing stock, managing a cart, and exploring checkout and order flows. The frontend is a React/Vite single-page application; the backend is an Express API backed by MongoDB, with optional Redis caching for inventory reads.

> **Project status:** This is a demo/prototype, not a production-ready commerce system. Some screens use static sample data or client-side state. Authentication is not connected to a real identity provider, and payments are simulated rather than processed by a payment gateway.

## Features

- Product catalog with search, category, price, rating, stock-availability, and sorting filters.
- Product details, stock indicators, quantity selection, cart, and checkout screens.
- Express API for products, inventory, cart, reservations, checkout, payments, and orders.
- MongoDB persistence through Mongoose models.
- Inventory reservation with atomic stock updates, MongoDB transactions, and idempotency keys.
- Optional Redis cache for inventory reads, with MongoDB fallback when Redis is not configured or available.
- Demo payment and order-confirmation flow.

## Architecture

```mermaid
flowchart LR
    Customer[Customer browser] --> UI[React SPA<br/>Vite + React Router]
    UI --> State[Auth and cart contexts<br/>Local UI state]
    UI -->|HTTP / JSON| API[Express REST API]
    API --> Routes[Routes and controllers]
    Routes --> Services[Domain services]
    Services --> Mongo[(MongoDB<br/>Mongoose models)]
    Services -->|Inventory cache, optional| Redis[(Redis)]
    Services -->|Atomic reservation transaction| Mongo
```

### Request and data flow

1. The browser renders the React application and maintains client-side navigation, authentication-demo state, and cart UI state.
2. The frontend API service makes HTTP requests to the Express API (default: `http://localhost:5000/api`).
3. Express routes dispatch requests to controllers for validation and response handling.
4. Controllers call services and Mongoose models to read or update products, carts, inventory, reservations, checkouts, payments, and orders.
5. Inventory reads may use Redis when configured; if Redis is unavailable, the backend falls back to MongoDB. Reservation and checkout writes use MongoDB; reservation logic uses MongoDB transactions.

The backend supports a checkout/reservation/payment flow, but the current frontend does not connect every screen to that complete flow. See [Prototype notes](#prototype-notes).

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite 8, React Router 7, Axios, Lucide React |
| Backend | Node.js, Express 5, Mongoose 9, ioredis |
| Data | MongoDB; optional Redis cache |

## Repository structure

```text
Flower-Sappling/
├── backend/
│   ├── scripts/             # Inventory seeding and API/payment test scripts
│   ├── src/
│   │   ├── config/          # MongoDB and Redis setup
│   │   ├── controllers/     # HTTP request handlers
│   │   ├── models/          # Product, inventory, cart, order, payment, etc.
│   │   ├── routes/          # REST API route definitions
│   │   ├── services/        # Checkout, inventory, cache, reservation logic
│   │   ├── utils/           # Product response helpers
│   │   └── server.js        # Express app and API mounts
│   ├── tests/               # Backend unit tests
│   ├── .env.example         # Backend environment template
│   └── package.json
└── frontend/
    ├── public/              # Static assets
    ├── src/
    │   ├── assets/          # Frontend assets
    │   ├── components/      # Shared UI components
    │   ├── context/         # Authentication and cart contexts
    │   ├── data/            # Demo catalog data
    │   ├── hooks/           # Product data hooks
    │   ├── pages/           # Store, cart, checkout, and order pages
    │   ├── services/        # API client
    │   ├── App.jsx          # Routes and protected page layout
    │   └── main.jsx         # React entry point
    ├── index.html
    ├── vite.config.js
    └── package.json
```

## Frontend routes

| Route | Screen |
| --- | --- |
| `/login` | Demo sign-in |
| `/` | Home and featured products |
| `/products` | Product catalog and filters |
| `/product/:id` | Product details |
| `/cart` | Shopping cart |
| `/checkout` | Delivery details and order summary |
| `/payment` | Demo payment options |
| `/order-success` | Order confirmation |
| `/orders` | Demo order history |

All routes other than `/login` are protected by the frontend's client-side authentication state. This is a UI gate, not server-side authentication.

## Backend API overview

The API is mounted under `/api` on the backend server (port `5000` by default).

| Prefix | Purpose |
| --- | --- |
| `/api/products` | List and retrieve products |
| `/api/inventory` | Read inventory availability |
| `/api/cart` | Add, retrieve, update, remove, and clear cart items |
| `/api/reservations` | Reserve inventory |
| `/api/checkout` | Create checkout and reserve cart items |
| `/api/payments` | Demo payment endpoints |
| `/api/orders` | Retrieve or create orders |

See the [backend README](backend/README.md) for request examples and endpoint details.

## Run locally

There is no root package manifest; install and run the frontend and backend separately. Use a Node.js version compatible with the project's Vite and backend dependencies. MongoDB must be available as a **replica set** because reservation and checkout use transactions. Redis is optional.

### 1. Configure and start the backend

In a terminal:

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Set `MONGODB_URI` in `backend/.env` to your MongoDB replica-set connection string. The provided template uses `mongodb://127.0.0.1:27017/flower_sapling?replicaSet=rs0`. Set `REDIS_URL` only if you want to enable Redis caching; when Redis is absent or unavailable, inventory reads fall back to MongoDB.

Start the API:

```powershell
npm run dev
```

The backend listens on port `5000` unless `PORT` is set. To seed the sample inventory, open another backend terminal and run:

```powershell
npm run seed:inventory
```

### 2. Start the frontend

In a separate terminal:

```powershell
cd frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal. The frontend API client defaults to `http://localhost:5000/api`; set `VITE_API_URL` in the frontend environment if the API is hosted elsewhere.

### Environment variables

**Backend** (`backend/.env`):

| Variable | Purpose | Default / example |
| --- | --- | --- |
| `PORT` | Backend HTTP port | `5000` |
| `MONGODB_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/flower_sapling?replicaSet=rs0` |
| `REDIS_URL` | Optional Redis connection string | `redis://127.0.0.1:6379` |

**Frontend** (optional):

| Variable | Purpose | Default |
| --- | --- | --- |
| `VITE_API_URL` | Backend API base URL | `http://localhost:5000/api` |
| `VITE_UPI_ID` | Demo UPI recipient shown in payment UI | `bloomnest@upi` |

## Tests and build

From `backend/`:

- `npm test` — run unit tests using Node's built-in test runner.
- `npm run test:api` — run API integration tests; requires a running backend and configured MongoDB replica set. Avoid running integration tests against production data.

From `frontend/`:

- `npm run build` — create a production frontend build.
- `npm run lint` — run Oxlint.
- `npm run preview` — preview the production build locally.

## Prototype notes

- Demo sign-in stores a fixed client-side user; it does not verify credentials or issue secure sessions.
- Sample catalog data is available in the frontend, and some UI flows fall back to local/sample data when API calls fail.
- Cart edits and several checkout/order screens are primarily client-side; not every action is persisted through the backend API.
- Payment options are demonstrations. No payment processor or real card/UPI transaction is integrated.
- The backend has checkout-based payment/order logic, but the current payment UI uses a direct demo-payment path rather than completing that entire checkout flow.

## License

No project-level license has been specified.
