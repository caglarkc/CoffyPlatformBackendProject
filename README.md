# CoffyPlatform Backend

A Node.js and Express microservices backend for the CoffyPlatform coffee chain management system. It provides an API Gateway, domain-specific authentication, admin, and store services, shared middleware and utilities, Redis-backed session/cache handling, and RabbitMQ event messaging.

## Key Features

- **API Gateway (`gateway/`)**: Single entry point with `http-proxy-middleware` routing, CORS support, request logging, health/status endpoints (`/health`, `/system/status`), and centralized Swagger UI documentation (`/api-docs`).
- **Admin Authentication (`admin-auth-service`)**: Admin login, cookie-based token refresh and validation, password updates, creator/admin provisioning, and RabbitMQ event listeners.
- **Admin Management (`admin-service`)**: Admin profile management, role upgrades/downgrades, account blocking/unblocking, user and admin queries, and RabbitMQ event publishing.
- **User Authentication (`user-auth-service`)**: User registration, email and phone verification-code login flows, email/password authentication, password reset via Nodemailer, Firebase integration, and rate limiting.
- **Store Management (`store-service`)**: Store creation, search, status updates, and store worker role management with role-based access middleware.
- **Shared Core (`shared/`)**: Centralized MongoDB/Redis connectors, Winston logging, request context tracking, standardized error classes and handler, JWT token utilities, scheduled secret key rotation (`node-cron`), and a RabbitMQ topic-exchange EventBus.

## Tech Stack

- **Runtime & Framework**: Node.js (v18+ recommended), Express 4
- **Databases & Cache**: MongoDB (`mongodb`, `mongoose`), Redis (`redis`)
- **Message Broker**: RabbitMQ (`amqplib`, topic exchange `coffee_platform_events`)
- **Authentication & Security**: JWT (`jsonwebtoken`), `bcrypt` / `bcryptjs`, HTTP-only cookies (`cookie-parser`), `helmet`, `express-rate-limit`, Firebase (`firebase`, `firebase-admin`)
- **API Documentation & Logging**: Swagger (`swagger-jsdoc`, `swagger-ui-express`), Winston (`winston`, `winston-daily-rotate-file`)
- **Tooling & Testing**: `concurrently`, `nodemon`, Jest, Supertest

## Architecture & Service Ports

| Component | Default Port | Env Variable | Base Route | Status in `service-config.json` |
| --- | --- | --- | --- | --- |
| `gateway` | `8080` | `GATEWAY_PORT` | `/` (Swagger at `/api-docs`) | Enabled (`true`) |
| `admin-auth-service` | `3001` | `ADMIN_AUTH_SERVICE_PORT` | `/api/v1/admin-auth` | Enabled (`true`) |
| `admin-service` | `3002` | `ADMIN_SERVICE_PORT` | `/api/v1/admin` | Enabled (`true`) |
| `user-auth-service` | `3003` | `USER_AUTH_SERVICE_PORT` | `/api/v1/user-auth` | Enabled (`true`) |
| `product-service` | `3004` | `PRODUCT_SERVICE_PORT` | — | Disabled (`false`, scaffold) |
| `store-service` | `3005` | `STORE_SERVICE_PORT` | `/api/v1/store` | Enabled (`true`) |

> Note: In `gateway/index.js`, proxy routes for `admin-auth-service`, `admin-service`, `user-auth-service`, and `/system` are currently active, while `product` and `store` gateway routes are commented out.

## Project Structure

```text
.
├── config/                     # Root database configuration
├── gateway/                    # API Gateway, proxy routes, and Swagger aggregation
├── services/
│   ├── admin-auth-service/     # Admin authentication and token service
│   ├── admin-service/          # Admin profile and role management service
│   ├── product-service/        # Product service scaffold (disabled by default)
│   ├── store-service/          # Store and worker management service
│   └── user-auth-service/      # Customer/user authentication service
├── shared/                     # Shared configs, middlewares, models, utils, and EventBus
├── tests/
│   ├── integration/            # Supertest integration tests (admin-auth)
│   └── load/                   # Load tests (admin-auth)
├── index.js                    # Root standalone Express + DB test server
├── nodemon.json                # Root nodemon configuration
├── package.json                # Root scripts and test/orchestration dependencies
├── service-config.json         # Toggle switches for start-services.js
└── start-services.js           # Concurrent runner for enabled services and gateway
```

## Getting Started

### Prerequisites

- Node.js v18 or higher (`store-service` specifies `>=18.0.0`; admin services specify `>=16.0.0`)
- MongoDB
- Redis
- RabbitMQ (used by `admin-auth-service`, `admin-service`, and `store-service`)

### Installation

Install dependencies in the root directory, `shared/`, `gateway/`, and each active service directory:

```bash
npm install
cd shared && npm install && cd ..
cd gateway && npm install && cd ..
cd services/admin-auth-service && npm install && cd ../..
cd services/admin-service && npm install && cd ../..
cd services/user-auth-service && npm install && cd ../..
cd services/store-service && npm install && cd ../..
```

### Environment Configuration

Create a `.env` file in the repository root (and/or inside individual service directories; services load local `.env` first and fall back to root `.env`). Common variables referenced across the codebase include:

```env
NODE_ENV=development

# Service Ports
GATEWAY_PORT=8080
ADMIN_AUTH_SERVICE_PORT=3001
ADMIN_SERVICE_PORT=3002
USER_AUTH_SERVICE_PORT=3003
PRODUCT_SERVICE_PORT=3004
STORE_SERVICE_PORT=3005

# Service URLs & Databases
ADMIN_AUTH_SERVICE_URL=http://localhost:3001
AUTH_MONGODB_URI=mongodb://localhost:27017/authServiceDB
STORE_MONGODB_URI=mongodb://localhost:27017/storeServiceDB
RABBITMQ_URL=amqp://localhost:5672

# Security & Tokens
SECRET_KEY=your-secret-key
ACCESS_TOKEN_SECRET=your-access-token-secret
ACCESS_TOKEN_EXPIRES_IN=15m
REFRESH_TOKEN_EXPIRES_IN=7d

# Email (user-auth-service)
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-email-password
```

### Running the Services

#### Option 1: Multi-service orchestrator

Toggle which services should start in `service-config.json`, then run:

```bash
npm run services
```

This executes `start-services.js`, which launches `npm run dev` for each enabled service and the API Gateway using `concurrently`. Note that `start-services.js` constructs commands with Windows path separators (`.\services\...`); on macOS/Linux, start services individually as shown below.

#### Option 2: Run services individually

Start the API Gateway and each service in separate terminals:

```bash
# API Gateway (http://localhost:8080)
cd gateway && npm run dev

# Admin Auth Service (http://localhost:3001)
cd services/admin-auth-service && npm run dev

# Admin Service (http://localhost:3002)
cd services/admin-service && npm run dev

# User Auth Service (http://localhost:3003)
cd services/user-auth-service && npm run dev

# Store Service (http://localhost:3005)
cd services/store-service && npm run dev
```

Use `npm start` instead of `npm run dev` to run without `nodemon`.

## API Documentation

With the services running, interactive Swagger UI documentation is available at:

- **API Gateway**: `http://localhost:8080/api-docs`
- **Admin Auth Service**: `http://localhost:3001/api-docs`
- **Admin Service**: `http://localhost:3002/api-docs`
- **User Auth Service**: `http://localhost:3003/api-docs`

For protected endpoints in Swagger UI, obtain a JWT token from the login endpoint, click **Authorize**, and paste the token into the `bearerAuth` field.

## Testing

The root test suite uses Jest and Supertest against a running `admin-auth-service` (`http://localhost:3001/api/v1/admin-auth`):

```bash
# Run root integration and load tests
npm test
```

Individual services (`admin-auth-service`, `admin-service`, `user-auth-service`, `store-service`) also define their own `npm test` scripts via Jest.
