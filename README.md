# RestaurantWeb 🍽️

A modern, multi-role restaurant ordering web app built with Next.js (App Router) — featuring a customer storefront, real-time chat and notifications, Stripe card payments, and dedicated dashboards for merchants and admins.

This team repository contains the Next.js frontend. A separate gateway supplies REST data, authentication and real-time events. A successful build checks the frontend independently of the gateway.

## Follow an order

1. The customer pages under [app/(client)](app/%28client%29) use the [cart store](stores/cartStore.ts) and [API clients](lib/api).
2. [Runtime configuration](lib/config/publicRuntime.ts) defaults to `http://localhost:8080/api`. [Axios](lib/axios.ts) sends credentials and handles token refresh. Configure the gateway and the order socket endpoints for the same test environment.
3. [OrderStatusSidebar](components/client/Delivery/OrderStatusSidebar.tsx) checks the payment status before showing payment controls. Use Stripe test keys for card payments.
4. [NotificationBell](components/notifications/NotificationBell.tsx) combines order and wallet events. Its menu and unread badge use the same filtered notifications from the [store](stores/useNotificationStore.ts).

## Key Features

- 🛍️ **Customer storefront**: browse restaurants/foods, search, view details, and manage a shopping cart.
- 💳 **Stripe card checkout**: card payment flow powered by Stripe Elements.
- 📦 **Orders**: create orders, view order history, and see status updates.
- 🔔 **Real-time notifications**: Server-Sent Events (SSE) for order and wallet/payout notifications.
- 💬 **Real-time chat**: SockJS/STOMP-based chat between customers and restaurants/merchants.
- 🧑‍🍳 **Merchant dashboard**: manage restaurant operations (orders, products, messages, wallet, reports).
- 🛡️ **Admin area**: admin route group with management UI (users/restaurants/products/orders, etc.).
- 🔐 **Authentication**: JWT access tokens with automatic refresh handling via Axios interceptors.
- 🎨 **Component system**: Tailwind CSS + shadcn/ui + Radix primitives.

## Architecture

### Tech Stack

- **Framework**: Next.js 15 (App Router), React 19, TypeScript
- **Styling/UI**: Tailwind CSS v4, shadcn/ui, Radix UI, Lucide icons
- **State**: Zustand stores (auth, cart, chat, location, products, notifications, etc.)
- **Networking**: Axios (with credentials + auth refresh)
- **Real-time**:
    - SSE (EventSource) for notifications
    - WebSockets via SockJS + STOMP for chat and order status streams
    - socket.io-client for order notification channels
- **Payments**: Stripe Elements (`@stripe/react-stripe-js`, `@stripe/stripe-js`)

## Installation

### Prerequisites

- Node.js **18.18+** (or Node.js 20+ recommended)
- npm (comes with Node.js)

Install from the lockfile with `npm ci`. Create `.env.local` from the settings below. The repository does not ship an environment template.

## Running the Project

### Development

```bash
npm run dev
```

The dev server uses Turbopack (`next dev --turbopack`).

### Production

```bash
npm run build
npm run start
```

### Validate (generate Next.js types, typecheck, lint and build)

```bash
npm run validate
```

## Environment Configuration

Create `.env.local` in the project root.

```bash
# -----------------------------
# Public runtime configuration
# -----------------------------

# Base URL for REST API calls.
# Expected format: http(s)://host:port/api
NEXT_PUBLIC_API_URL=http://localhost:8080/api

# Backend origin (no /api). Used for SSE and some redirect targets.
# If not set, it is derived from NEXT_PUBLIC_API_URL.
NEXT_PUBLIC_BACKEND_ORIGIN=http://localhost:8080

# SockJS/STOMP base URL (HTTP origin). Used for chat.
# If not set, falls back to NEXT_PUBLIC_BACKEND_ORIGIN.
NEXT_PUBLIC_WS_BASE_URL=http://localhost:8080

# socket.io base URL for order notifications.
# If not set, falls back to NEXT_PUBLIC_BACKEND_ORIGIN.
NEXT_PUBLIC_ORDER_SOCKET_URL=http://localhost:8082

# SockJS/STOMP base URL for the order WebSocket service.
# If not set, falls back to NEXT_PUBLIC_ORDER_SOCKET_URL.
NEXT_PUBLIC_ORDER_WS_BASE_URL=http://localhost:8082

# Stripe publishable key (required for card payments)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_XXXXXXXXXXXXXXXXXXXXXXXX

# -----------------------------
# Server-only configuration
# -----------------------------

# Optional: when rendering server-side (SSR) inside Docker, use an internal gateway URL.
# Example: http://api-gateway:8080/api
API_INTERNAL_URL=
```

Notes:

- The Axios client is configured with `withCredentials: true` to support refresh-token cookies issued by the backend.
- Some older alias envs may still be supported by the runtime config:
    - `NEXT_PUBLIC_API_BASE_URL` (alias of `NEXT_PUBLIC_API_URL`)
    - `NEXT_PUBLIC_API_ORIGIN` (alias of `NEXT_PUBLIC_BACKEND_ORIGIN`)

## Folder Structure

```text
app/                          Next.js App Router routes, layouts, and route groups
    (auth)/                     Authentication flows (login/register/verify, etc.)
    (admin)/                    Admin layouts and admin routes
    (client)/                   Customer-facing routes (home, restaurants, cart, payment, etc.)
    merchant/                   Merchant dashboard routes (orders/messages/manage/reports/wallet)

components/                   Shared + feature components
    auth/                       Auth providers, guards, auth UI
    client/                     Customer UI (home, restaurants, cart, chat, payment...)
    admin/                      Admin UI (sidebar, tables, etc.)
    merchant/                   Merchant UI
    providers/                  App-wide providers (SSE, chat socket, etc.)
    ui/                         shadcn/ui components and UI primitives

lib/                          Client utilities and infrastructure
    api/                        Typed API clients (auth, orders, chat, restaurants, ...)
    config/                     Runtime environment selection (publicRuntime)
    hooks/                      Reusable hooks (SSE, WebSocket, order sockets, cart sync...)
    utils/                      Helper functions and adapters
    axios.ts                    Axios instance + interceptors + token refresh

stores/                       Zustand stores (auth/cart/chat/location/notifications/...)
types/                        Shared TypeScript types (orders, chat, restaurants, ...)
assets/                       Static assets used by the UI
public/                       Publicly served static files
constants/                    App constants and icon/image registries
```

## Contribution Guidelines

We welcome contributions! 🚀

### Issues

1. Search existing issues before opening a new one.
2. Include:
    - expected vs. actual behavior
    - reproduction steps
    - screenshots/logs when helpful
    - environment details (OS, browser, Node version)

### Pull Requests

1. Fork the repo and create a feature branch:

    ```bash
    git checkout -b feat/short-description
    ```

2. Keep PRs focused (one feature/fix per PR).
3. Run checks locally:

    ```bash
    npm run validate
    ```

4. Write clear PR descriptions and link related issues.

## License

MIT License.

If you plan to open-source this repository, consider adding a `LICENSE` file at the root with the MIT text.

## Roadmap

- 🧪 Add automated testing (unit + component + e2e) and CI pipelines.
- ♿ Improve accessibility (ARIA coverage, keyboard navigation, color contrast).
- 🌍 Add i18n (route-based locales, translation management).
- 📱 Add PWA support (offline cache, install prompts, push notifications).
- 🔒 Harden security headers + CSP strategy aligned with third-party scripts.
