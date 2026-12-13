# Pure Milk Vents: System Architecture

This document describes how the Pure Milk Vents platform is put together. It deliberately leaves out secrets, internal hostnames, environment values and infrastructure identifiers.

[← Back to README](../README.md)

---

## 1. High-level view

```mermaid
flowchart TB
    subgraph Clients
        CB[Customer browser]
        AB[Owner / staff browser]
    end

    subgraph App["Next.js 16 application (Node.js)"]
        PX[Proxy<br/>request guards]
        ST[Storefront<br/>store + checkout routes]
        AP[Admin panel<br/>permission-checked]
        SA[Server Actions and<br/>route handlers]
        DS[Domain services<br/>checkout · payments · orders · inventory<br/>delivery · email · content · customers]
        ENV[Startup validation<br/>refuses unsafe production config]
    end

    subgraph Data
        PG[(PostgreSQL<br/>Prisma + pg adapter)]
        RD[(Redis<br/>distributed rate limits)]
    end

    subgraph External["External services"]
        CF[Cashfree]
        SR[Shiprocket]
        DL[Delhivery Direct<br/>behind switches]
        RS[Resend]
        CL[Cloudinary]
    end

    subgraph Jobs["Scheduled jobs (bearer-secret protected)"]
        J1[Order expiry · 5 min]
        J2[Reconciliation · 15 min]
        J3[Nightly gateway match]
        J4[Email retries]
        J5[Courier tracking sync]
    end

    CB --> PX --> ST
    AB --> PX --> AP
    ST --> SA
    AP --> SA
    SA --> DS
    DS --> PG
    SA --> RD
    DS <--> CF
    DS <--> SR
    DS <-.-> DL
    DS --> RS
    AP --> CL
    CF -- signed webhooks --> SA
    RS -- signed webhooks --> SA
    SR -- courier webhook --> SA
    Jobs --> SA
```

## 2. Frontend architecture

- **Framework:** Next.js 16 with the App Router and React 19, written in strict TypeScript.
- **Route groups:** `(store)` holds the public storefront (home, shop, product, content and account pages), `(checkout)` holds the focused checkout flow, and `admin` holds the back office.
- **Mutations:** Server Actions handle form-driven changes such as cart, checkout and admin edits. Route handlers serve webhooks, scheduled jobs and the health check.
- **Code organisation:** UI is split into `components/` (presentational, grouped by area) and `features/` (feature modules such as cart, checkout, payments and homepage). All business rules stay on the server in `lib/`.
- **Styling:** Tailwind CSS 4, with a brand palette of navy, gold and ivory.
- **SEO:** a generated sitemap and robots file, plus per-product page titles.
- **Accessibility:** axe checks run as part of the Playwright suite.

## 3. Backend architecture

- **Domain services** in `lib/` are organised by business area: admin, auth, cart, checkout, commerce config, content, coupons, customers, delivery, email, inventory, media, orders, payments, security and storefront. Shared modules cover the database client, environment validation, money arithmetic, logging and sanitisation.
- **Validation:** every input passes a Zod schema before it reaches a service.
- **Environment validation:** separate startup rules for local, staging, UI-preview and production environments. In production, any integration left in simulation mode stops the app from starting.
- **Background work:**
  - An **email outbox** stores outgoing messages and retries failed sends, so an email failure never affects an order.
  - **Scheduled jobs** cover order expiry every 5 minutes, payment reconciliation every 15 minutes, a nightly comparison with the gateway, email retries and an hourly courier tracking sync. Every job requires a bearer secret.

## 4. Database architecture

PostgreSQL through Prisma 7 with the `pg` adapter: 50 models, 37 enums and 29 migrations.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ SESSION : has
    CUSTOMER ||--o| CART : owns
    PRODUCT ||--o{ VARIANT : has
    PRODUCT }o--o{ COLLECTION : "belongs to"
    VARIANT ||--|| INVENTORY : "stock balance"
    VARIANT ||--o{ INVENTORY_LEDGER : "movements"
    CART ||--o{ CART_ITEM : contains
    ORDER ||--o{ ORDER_ITEM : contains
    ORDER ||--o{ STATUS_HISTORY : records
    ORDER ||--o| INVOICE : "billed by"
    ORDER ||--o{ PAYMENT : "paid by"
    PAYMENT ||--o{ PAYMENT_ATTEMPT : tries
    PAYMENT ||--o{ REFUND : "refunded by"
    ORDER ||--o{ SHIPMENT : "fulfilled by"
    SHIPMENT ||--o{ SHIPMENT_EVENT : tracks
    ADMIN_USER ||--o{ ACTIVITY_LOG : performs
```

*The diagram is simplified and shows the main relationships only.*

**Status values (from the schema)**

| Enum | Values |
|---|---|
| OrderStatus | PENDING_PAYMENT, PAYMENT_FAILED, CONFIRMED, PROCESSING, PACKED, SHIPPED, OUT_FOR_DELIVERY, DELIVERED, DELIVERY_FAILED, RETURNED, CANCELLED |
| OrderPaymentStatus | PENDING, FAILED, PARTIALLY_PAID, PAID, PARTIALLY_REFUNDED, REFUNDED |
| PaymentStatus | PENDING, CAPTURED, FAILED, PARTIALLY_REFUNDED, REFUNDED, COD_PENDING, COD_COLLECTED, COD_REMITTED, VOID |
| PaymentMethod / PaymentKind | PREPAID, COD, COD_ADVANCE / FULL, ADVANCE, COD_BALANCE |
| RefundStatus | PENDING, PROCESSING, PROCESSED, FAILED, NEEDS_ATTENTION |

**Principles**
- Money is stored as integer paise.
- CHECK constraints enforce invariants: reserved stock never exceeds stock on hand, and the customer delivery fee is zero.
- Every inventory change writes a ledger row.
- Invoices are numbered sequentially and snapshotted when issued.
- Webhook deliveries are stored and de-duplicated.

## 5. Authentication flow

```mermaid
flowchart LR
    subgraph Customer
        E[Enter email] --> OTP[6-digit code by email<br/>HMAC stored · 5 min · 5 tries · single use]
        OTP --> CS[Session token<br/>stored hashed · rotated each sign-in]
    end
    subgraph Admin
        P[Email + password<br/>Argon2id] --> T[TOTP code<br/>or recovery code]
        T --> AS[Admin session]
        LOCK[Lockout after<br/>repeated failures] -.-> P
    end
    CS --> ACC[Account: orders, invoices, addresses]
    AS --> PERM[requirePermission<br/>27 permissions, server-side]
```

- **Customers** don't need a password. Checkout works as a guest, and signing in with an email code adds order tracking, saved addresses and invoices. Resend cooldowns and send limits are counted in the database.
- **Admins** sign in with a password and a TOTP second factor, which is mandatory for the OWNER role. Each admin gets 10 hashed one-time recovery codes. Staff join only through a single-use, hashed invitation.
- **Roles:** OWNER and STAFF. Refunds, cancellations, cash-on-delivery collection, team management, settings, customer export and publishing are owner-only. Staff can view and fulfil orders, and manage products, inventory and drafts.

## 6. Payment workflow (Cashfree)

1. **Checkout checks** that the store is open, the cart is valid, prices match the server and the pincode is confirmed serviceable. It then reserves stock and creates the order in `PENDING_PAYMENT`, with a `PENDING` payment for the amount due online.
2. **Payment start** creates exactly one gateway order per payment. A claim lease and an attempt counter prevent duplicates, and the browser only ever holds the order's public token.
3. **Return page:** the server asks Cashfree for the real payment status and ignores what the browser reports.
4. **Webhook:** the HMAC-SHA256 signature is checked in constant time on the raw body before parsing, the signed timestamp must be recent, and every delivery is stored and de-duplicated.
5. **`finalizeOrder`** is the only path that turns a verified payment into a confirmed order. It locks rows in a fixed order, checks the amount, currency and payment kind, and flags any mismatch.
6. **Recovery:** an expiry sweep, a 15-minute reconciliation and a nightly comparison with the gateway.
7. **Partial cash on delivery (`COD_ADVANCE`):** 10% is paid online, rounded to the nearest rupee, and the balance becomes a `COD_PENDING` payment collected on delivery. The owner records the collection (`COD_COLLECTED`) and then the remittance (`COD_REMITTED`).
8. **Refunds:** the refund intent is saved before the gateway call and marked `PROCESSED` only after the gateway confirms it. Refunds always go back through the provider that took the payment. Razorpay, the earlier provider, is retired, but its historical records are kept.

## 7. Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: checkout (stock reserved)
    PENDING_PAYMENT --> CONFIRMED: finalizeOrder
    PENDING_PAYMENT --> PAYMENT_FAILED: payment failed / expired
    CONFIRMED --> PROCESSING
    PROCESSING --> PACKED
    PACKED --> SHIPPED: courier or local delivery booked
    SHIPPED --> OUT_FOR_DELIVERY
    OUT_FOR_DELIVERY --> DELIVERED
    OUT_FOR_DELIVERY --> DELIVERY_FAILED
    CONFIRMED --> CANCELLED: owner, before dispatch
    PROCESSING --> CANCELLED: owner, before dispatch
    PACKED --> CANCELLED: owner, before dispatch
    DELIVERED --> RETURNED
    DELIVERED --> [*]
```

*This diagram is illustrative. The rules in code are strict: fulfilment moves forward one step at a time through compare-and-set updates under a row lock, each writing a status-history entry. Cancellation is owner-only and happens before dispatch; the owner chooses whether to restock and refund.*

## 8. Inventory management

- **Atomic reservation:** a single conditional update reserves stock only while on-hand stock minus reserved stock covers the quantity.
- **Database backstop:** a CHECK constraint (`reserved ≤ on hand`) rejects any write that would break the invariant.
- **Ledger:** every reservation, release, sale and adjustment writes a ledger row, and the admin panel shows each product's inventory history.
- **Release:** expired checkouts free their stock automatically, and cancellations release or restock it as the owner chooses.
- **Low-stock alerts** appear on the admin dashboard.

## 9. Delivery and shipping

- **Serviceability** has three states. `UNKNOWN` is always refused before any stock is held, and the store's own zone list can only reject a pincode, never approve one.
- **Courier eligibility:** products marked as not courier-eligible (such as butter) can only go by local or manual delivery, and this is enforced when a shipment is booked.
- **Shiprocket:** serviceability, order creation, AWB assignment, pickup, labels, tracking, cancellation and a courier webhook. Automated booking of partial-COD orders waits until the owner records confirmation.
- **Delhivery Direct:** a second courier with quotes, retry-safe booking, pickup, 4×6 barcode labels, a webhook and an hourly sync. It's behind four switches, all off by default, and partial COD is always blocked for it. The admin picks the courier for each order.
- **Free delivery** for customers, enforced by a database constraint.

## 10. External integrations

| Service | Role in the system |
|---|---|
| Cashfree | Online payments, signed webhooks, refunds, reconciliation |
| Resend | Transactional email and sign-in codes, with Svix-signed delivery webhooks |
| Shiprocket | Serviceability, booking, labels and tracking |
| Delhivery Direct | Second courier, built and behind switches |
| Cloudinary | Product media in hosted environments |
| Upstash Redis | Distributed rate limiting |
| Managed PostgreSQL | Hosted database |

Every integration has a simulator for development. Credentials live only in environment variables and are checked at startup.

## 11. Environments

| Environment | Purpose |
|---|---|
| Local | Docker PostgreSQL, in-memory rate limiting, simulated integrations, seed data protected by a guard |
| UI preview | Interface-only preview build |
| Staging | Hosted test environment behind a sign-in gate |
| Production | Node.js hosting with managed PostgreSQL; simulations forbidden by startup checks |

[← Back to README](../README.md)
