<div align="center">

# PURE MILK VENTS

### A full-stack dairy e-commerce platform: *Tradition in Every Drop.*

**[puremilkvents.com](https://puremilkvents.com)** · Designed and built by **Ranjith S R**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Cashfree](https://img.shields.io/badge/Cashfree_Payments-5A2D82?style=flat-square)

</div>

> **About this repository.** This is a public portfolio showcase. The application source code is in a private repository and is not included here. Everything below describes the real system behind the live store.

---

## Contents

1. [Introduction](#introduction)
2. [Project objectives](#project-objectives)
3. [Technology stack](#technology-stack)
4. [Key features](#key-features)
5. [Screenshots](#screenshots)
6. [System architecture](#system-architecture)
7. [Database overview](#database-overview)
8. [Payment workflow](#payment-workflow)
9. [Inventory and order management](#inventory-and-order-management)
10. [Security considerations](#security-considerations)
11. [Quality engineering](#quality-engineering)
12. [Engineering challenges](#engineering-challenges)
13. [Developer contribution](#developer-contribution)
14. [Future improvements](#future-improvements)

Further reading: [Architecture](documentation/architecture.md) · [Feature inventory](documentation/features.md)

---

## Introduction

Pure Milk Vents is a Chennai-based premium dairy brand selling ghee (cow, buffalo and A2 desi cow) and butter. Its store runs on a custom platform: a Next.js storefront and an owner and staff admin panel on one TypeScript codebase, backed by PostgreSQL.

Dairy brings constraints that a generic store builder handles poorly. Ghee can travel nationwide by courier, but butter needs local delivery. Delivery must be confirmed per pincode before stock is held, and cash on delivery has to work alongside prepaid orders. The platform encodes these rules directly in its checkout, shipping and payment logic.

The project was built **local-first**. Every external service (payments, email, shipping, media) has a clearly labelled simulation mode for development, and the application **refuses to start in production** if any simulation is still switched on.

## Project objectives

- **Correct money handling.** One verified path from payment to confirmed order, with no double confirmation, no lost refunds and automatic reconciliation against the payment gateway.
- **No overselling.** Stock is reserved atomically and backed by a database constraint.
- **Delivery rules that match the product.** Pincode serviceability is checked before stock is held, delivery to customers is free, and couriers only take products that can travel by courier.
- **A secure back office.** Owner and staff roles with server-side permissions, mandatory two-factor authentication for the owner, and a full activity log.
- **Safe development.** Simulated integrations for local work, with startup checks that block unsafe production configurations.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16 (App Router, Server Actions), React 19, TypeScript (strict), Tailwind CSS 4 |
| Backend | Server Actions and Route Handlers, a domain-organised service layer, Zod validation |
| Database | PostgreSQL, Prisma ORM with the `pg` adapter (29 versioned migrations) |
| Authentication | Customer email one-time codes; admin Argon2id passwords with TOTP two-factor authentication and recovery codes |
| Payments | Cashfree (gateway orders, signed webhooks, refunds, reconciliation) |
| Shipping | Shiprocket (serviceability and booking) and Delhivery Direct (built, behind feature switches) |
| Email | Resend (17 transactional templates via an outbox, signed delivery webhooks) |
| Media | Cloudinary in hosted environments, local storage in development |
| Infrastructure | Node.js hosting, managed PostgreSQL, Upstash Redis (distributed rate limiting), scheduled jobs |
| Testing | Vitest (unit and database projects), Playwright (mobile and desktop), axe-core |
| Quality | ESLint, Prettier, a custom guard script for leaked secrets and brand consistency |

## Key features

**Storefront**
- Home, Shop, Our Story and Wholesale pages, with a homepage managed from a CMS
- Product search and Ghee/Butter category filters
- Product pages showing size, price per litre, SKU and stock status
- Cart with free-delivery messaging and a 15-minute stock hold during payment
- Guest checkout, plus optional sign-in with an email code
- Customer accounts with order tracking and downloadable invoices

**Payments and delivery**
- Online payment through Cashfree (UPI, cards, netbanking, wallets)
- Cash on delivery on eligible pincodes, including a partial-advance option
- Pincode serviceability checked before any stock is held, and free delivery enforced in the database
- Courier eligibility per product: ghee by courier nationwide, butter by local delivery only

**Operations (admin panel)**
- Dashboard with low-stock and attention alerts
- Orders: payment breakdown, step-by-step fulfilment, shipments, labels, invoices and cash-on-delivery controls
- Products, collections, media, inventory with history, and coupons
- Homepage editor with draft, preview and publish, plus content pages
- Customer directory with profiles, insights and CSV export
- Payment reconciliation, unmatched-refund handling, email log and suppression list
- Team invitations, roles, business settings, an order pause switch and an activity log

The full inventory, marked as implemented, tested and live, is in **[documentation/features.md](documentation/features.md)**.

## Screenshots

All screenshots were captured from the live production site at a desktop viewport.

### Homepage
![Pure Milk Vents homepage](screenshots/homepage.png)

### Product catalogue
Search and Ghee/Butter category filters.
![Shop page](screenshots/product-catalogue.png)

### Product details
Size, unit price, SKU and stock status.
![Product detail page](screenshots/product-details.png)

### Cart
Order summary, free delivery and the payment-time stock hold.
![Cart page](screenshots/cart.png)

### Checkout
Guest checkout with optional email-code sign-in, coupon entry and a pincode-gated place-order button.
![Checkout page](screenshots/checkout.png)

## System architecture

```mermaid
flowchart LR
    C[Customer browser] -->|HTTPS| SF[Next.js storefront<br/>App Router · Server Actions]
    O[Owner / staff browser] -->|HTTPS + 2FA| AD[Admin panel<br/>permission-checked]
    SF --> SVC[Domain services<br/>checkout · inventory · payments<br/>orders · delivery · email]
    AD --> SVC
    SVC --> DB[(PostgreSQL<br/>via Prisma)]
    SF --> RL[(Redis<br/>rate limits)]
    SVC <--> CF[Cashfree]
    SVC <--> SR[Shiprocket]
    SVC <-.-> DL[Delhivery Direct<br/>behind switches]
    SVC --> OUT[Email outbox] --> RS[Resend]
    AD --> CDN[Cloudinary]
    CF -->|signed webhooks| SVC
    RS -->|signed webhooks| SVC
    CRON[Scheduled jobs<br/>expiry · reconciliation · retries] --> SVC
```

The code is organised by business domain (checkout, payments, orders, inventory, delivery, email and so on). Server Actions and route handlers validate input with Zod and check permissions, then hand off to domain services that own the business rules.

The architecture document, **[documentation/architecture.md](documentation/architecture.md)**, covers each layer in detail.

## Database overview

PostgreSQL, modelled with Prisma: **50 models, 37 enums and 29 migrations**.

| Domain | Examples |
|---|---|
| Customers and access | Customers, sessions, email sign-in codes |
| Catalogue | Products, variants, media, collections |
| Commerce | Carts, orders, status history, invoices, coupons |
| Payments | Payments, payment attempts, refunds, unmatched refunds, reconciliation runs |
| Inventory | Stock balances, an inventory ledger |
| Delivery | Shipments, shipment events, delivery zones, slots, blackout dates |
| Communication | Notifications, email suppressions, webhook events |
| Content | Homepage versions, content pages, testimonials |
| Administration | Admin users, invitations, admin sessions, activity log |

Design principles:
- **All money is stored as integer paise**, never as floats. Decimals are used only for package dimensions.
- **Invoices use sequential numbers**, with their figures snapshotted when issued.
- **Database CHECK constraints back up business rules**: reserved stock can never exceed stock on hand, and the customer delivery fee is always zero.

## Payment workflow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Checkout service
    participant I as Inventory
    participant C as Cashfree
    participant W as Webhook handler
    B->>S: Place order (cart, address, pincode)
    S->>S: Store open? Prices match server? Pincode serviceable?
    S->>I: Reserve stock (atomic)
    S->>S: Create order PENDING_PAYMENT
    S->>C: Create exactly one gateway order (claim lease)
    B->>C: Pay
    C-->>B: Redirect to return page
    B->>S: Return page
    S->>C: Ask gateway for the real status
    C->>W: Signed webhook
    W->>W: HMAC on raw body, timestamp check, de-duplicate
    W->>S: finalizeOrder (single confirmation path)
    S-->>B: Order CONFIRMED
```

- **The browser is never trusted.** The return page asks Cashfree for the real status instead of believing redirect parameters.
- **One way to confirm an order.** `finalizeOrder` locks rows in a fixed order and checks the amount, currency and payment kind before confirming. Any mismatch is flagged, not accepted.
- **Recovery is automatic.** An expiry sweep releases abandoned reservations, a 15-minute reconciliation catches missed webhooks, and a nightly job compares records with the gateway.
- **Partial cash on delivery:** the customer pays a 10% advance online and the balance is collected on delivery. The owner records the collection and then the courier remittance.
- **Refunds are recorded before any gateway call** and marked processed only after the gateway confirms them.

## Inventory and order management

**Inventory.** One atomic update reserves stock only while on-hand stock minus reserved stock covers the order. A database CHECK constraint (`reserved ≤ on hand`) is the final backstop, and every change writes a ledger row. Two customers can never both buy the last jar.

**Order fulfilment** moves one step at a time, never backwards and never skipping: **CONFIRMED → PROCESSING → PACKED → SHIPPED → DELIVERED**. Each step uses a compare-and-set update and a row lock, and writes a status-history entry.

**Cancellation** is owner-only and only allowed before dispatch. The owner chooses whether to restock and refund. Unpaid orders are checked with the gateway first, and cancelling a partial-COD order voids the uncollected balance.

**Notifications.** Seventeen email templates cover sign-in codes, confirmation, dispatch, tracking, failed delivery attempts, cancellations, refunds and admin alerts. They are sent through an outbox with retries.

## Security considerations

- **Admin access:** Argon2id password hashing, TOTP two-factor authentication (mandatory for the owner), hashed one-time recovery codes, account lockout and invitation-only staff onboarding.
- **Authorisation:** 27 permissions across the OWNER and STAFF roles, all enforced on the server. Money movements, team management and data export are owner-only.
- **Customer sign-in:** only an HMAC of each email code is stored. Codes expire after 5 minutes, allow 5 attempts and work once. Session tokens are stored hashed and rotated at every sign-in.
- **Webhooks:** Cashfree HMAC-SHA256 checked in constant time on the raw body with a freshness window, Resend Svix signatures, and every delivery stored and de-duplicated.
- **Rate limiting:** a distributed Redis limiter that refuses requests if its store is unreachable, keyed on a trusted client IP.
- **HTTP hardening:** Content Security Policy (payment origins allowed only where needed), HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy and Permissions-Policy.
- **Input handling:** Zod validation throughout, and owner-edited rich text sanitised against an allow-list.
- **Safe configuration:** startup checks refuse unsafe production settings, scheduled jobs need a bearer secret, staging sits behind a sign-in gate, and the health endpoint reports status only.
- **Audit trail:** an admin activity log with before-and-after views and sensitive fields removed.

## Quality engineering

| Layer | Scope |
|---|---|
| Unit tests (Vitest) | 84 test files (about 1,150 test cases) |
| Database tests (Vitest, real PostgreSQL) | 60 test files (about 760 test cases) |
| Browser tests (Playwright + axe) | 25 specs (about 250 tests), each run on mobile (Pixel 7) and desktop (1440 px), split into isolated lanes with their own databases |
| Static checks | Strict TypeScript, ESLint, Prettier, and a guard script for leaked secrets and brand consistency, all combined in one `verify` command |

**Latest recorded results:**

| Date | Result |
|---|---|
| 1 Dec 2026 | Unit: 42 files, 611 tests passed. All 42 database test files passed. |
| 30 Nov 2026 | Full Playwright run: 409 passed, 50 skipped by design, 1 timing flake |
| 27 Nov 2026 | Full Playwright run: 380 passed, 0 failed, 50 skipped by design |

*The test suite has grown since those reports, and the Cashfree and Delhivery Direct work came after the last recorded run. Tests run locally through `verify`; there is no CI pipeline yet (see Future improvements).*

## Engineering challenges

1. **Simulation without risk.** Every integration has a labelled simulator for development, and startup validation makes it impossible to ship a production build with a simulator still switched on.
2. **One confirmation path for payments.** Webhooks, return pages and reconciliation all funnel into one locked, checked `finalizeOrder` routine, so a payment can't be applied twice or to the wrong amount.
3. **Reconciliation as a design goal.** Short and nightly reconciliation runs, plus explicit handling of unmatched refunds, keep the store's records consistent with the gateway even when webhooks are lost.
4. **Delivery rules per product.** Pincode serviceability has three states (serviceable, unserviceable, unknown), and unknown is always refused before stock is held. Products that can't travel by courier are kept away from courier booking.
5. **Partial cash on delivery.** A 10% online advance, a balance collected on delivery and a separate remittance step each needed their own payment kind and status. Automated courier booking is held back until the owner confirms a partial-COD order.
6. **Provider migration.** Payments moved from Razorpay to Cashfree, and refunds still go back through whichever provider took the original payment, with historical records kept.
7. **Fulfilment that can't go backwards.** Compare-and-set updates under row locks make every status change a single, ordered step with history.

## Developer contribution

Ranjith S R conceived, designed, built and operates Pure Milk Vents end to end:

- Product and system design across the storefront, checkout, payments and the admin panel
- Data modelling, migrations and database constraints
- Cashfree, Shiprocket, Delhivery, Resend and Cloudinary integrations
- Security: authentication, two-factor authentication, permissions, rate limiting and webhook verification
- The test strategy, with unit, database and browser suites
- Deployment and day-to-day operation of the live store

## Future improvements

- Add a CI pipeline that runs `verify` and the browser suites on every pull request
- Add error monitoring
- Switch on Delhivery Direct once the open courier questions are confirmed
- Use the existing setting to let customers cancel their own orders within a window
- Add delivery-slot selection at checkout (the data model already exists)

---

<div align="center">

**Live site:** [puremilkvents.com](https://puremilkvents.com) · **Developer:** Ranjith S R · [GitHub @ranjithsr17](https://github.com/ranjithsr17)

<sub>Source code is private. This repository contains documentation and screenshots only.</sub>

</div>
