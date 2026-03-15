# Goku Carder — Luxury E-Commerce Platform

## Overview

A world-class ultra-premium full-stack e-commerce platform for luxury technology. Cinematic product presentation style inspired by Apple and Tesla.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + Framer Motion + Recharts
- **Backend API**: Express 5 (Node.js)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Auth (Customer)**: Google OAuth via `@react-oauth/google`
- **Auth (Admin)**: Custom JWT-based admin auth

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server (port 8080, path: /api)
│   └── goku-carder/        # React + Vite frontend (path: /)
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
```

## Admin Access

- Admin Login URL: `/admin-login`
- Admin ID: `Goku123456789`
- Password: `123456789@`

## Pages

### Customer-Facing
- `/` — Landing page with hero, featured products, categories
- `/store` — Full product catalog with search and filters
- `/store?category=iPhone` — Category-filtered store
- `/product/:id` — Product detail with image gallery, specs, reviews
- `/cart` — Shopping cart
- `/checkout` — Checkout with UPI/card payment
- `/order-confirmation/:orderId` — Order success with Telegram redirect
- `/login` — Google Sign-In
- `/dashboard` — Customer dashboard (orders, wishlist, profile)

### Admin
- `/admin-login` — Admin authentication
- `/admin/dashboard` — Analytics dashboard with charts
- `/admin/products` — Product management
- `/admin/products/new` — Add product
- `/admin/products/:id/edit` — Edit product
- `/admin/orders` — Order management
- `/admin/customers` — Customer management
- `/admin/analytics` — Sales analytics
- `/admin/discounts` — Discount code management

## API Routes

- `GET /api/healthz` — Health check
- `GET /api/products` — Products (with search/category filter)
- `POST /api/products` — Create product
- `PUT /api/products/:id` — Update product
- `DELETE /api/products/:id` — Delete product
- `GET /api/products/:id/reviews` — Product reviews
- `POST /api/products/:id/reviews` — Add review
- `GET /api/orders` — Orders
- `POST /api/orders` — Create order (sends Telegram notification)
- `PUT /api/orders/:id` — Update order status
- `GET /api/customers` — Customers (admin)
- `POST /api/customers` — Create/login customer (Google OAuth)
- `PUT /api/customers/:id` — Update customer
- `POST /api/admin/login` — Admin login
- `GET /api/admin/analytics` — Dashboard analytics
- `GET /api/admin/analytics/sales` — Sales chart data
- `GET/POST /api/admin/discounts` — Discount management
- `POST /api/admin/discounts/validate` — Validate discount code
- `GET/POST/DELETE /api/wishlist` — Wishlist management
- `POST /api/recommendations` — AI product recommendations

## Database Schema

Tables: `products`, `customers`, `orders`, `reviews`, `wishlist`, `discounts`

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection (auto-provisioned)
- `JWT_SECRET` — JWT signing secret (optional, has default)
- `TELEGRAM_BOT_TOKEN` — Telegram bot token for order notifications
- `TELEGRAM_CHAT_ID` — Telegram chat ID (default: @gokuxamazon)

## Telegram Integration

Set `TELEGRAM_BOT_TOKEN` environment variable to enable order notifications. Orders automatically send to `https://t.me/gokuxamazon`.

## Google OAuth

Configure Google Client ID in the frontend. Currently uses a placeholder — update `VITE_GOOGLE_CLIENT_ID` environment variable.
