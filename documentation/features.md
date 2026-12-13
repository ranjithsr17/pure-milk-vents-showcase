# Pure Milk Vents: Feature Inventory

[← Back to README](../README.md)

## How to read the status columns

| Column | Meaning | Evidence used |
|---|---|---|
| **Implemented** | The feature exists in the application codebase | A read-only review of the private source repository and its documentation |
| **Tested** | Automated tests exist: **U** = unit, **I** = database integration, **E** = Playwright browser test | Test suites and recorded reports in the source repository |
| **Live** | Seen on the public production site | Direct inspection of [puremilkvents.com](https://puremilkvents.com) on 13 December 2026 |

In the Live column, **"In codebase"** means the feature sits behind sign-in or runs on the server, so it couldn't be checked from the public site. **"Off"** means the feature is built but switched off. A dash (–) means no recorded test result was found.

**Testing caveats:** the most recent recorded full runs date from 27 November to 1 December 2026. The Cashfree and Delhivery Direct work came after them, and there's no CI pipeline yet.

---

## 1. Customer storefront

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Homepage managed through the CMS (draft, preview, publish) | ✅ | U, I, E | ✅ |
| Home, Shop, Our Story and Wholesale pages | ✅ | U, I, E | ✅ |
| Announcement bar (delivery messaging) | ✅ | – | ✅ |
| Customer account with order tracking and downloadable invoices | ✅ | U, I, E (accounts); – (invoices) | In codebase (advertised on site) |
| Sign in with an email code (no password, no SMS) | ✅ | U, I, E | ✅ (entry point at checkout) |
| Sitemap and robots file | ✅ | – | ✅ |
| Accessibility checks (axe) | ✅ | E | In codebase |

## 2. Product catalogue

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Shop listing with product search | ✅ | U, I, E | ✅ |
| Category filters (All, Ghee, Butter) | ✅ | U, I, E | ✅ |
| Product page: size, price, price per litre, SKU, stock status | ✅ | U, I, E | ✅ |
| Breadcrumb navigation | ✅ | U, I, E | ✅ |
| Collections and media management | ✅ | U, I, E | In codebase |

## 3. Cart and checkout

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Cart with quantity changes and order summary | ✅ | U, I, E | ✅ |
| 15-minute stock hold while paying | ✅ | U, I, E | ✅ |
| Guest checkout, with optional email-code sign-in | ✅ | U, I, E | ✅ |
| Server-side price check, store-open check and cart validation | ✅ | U, I, E | In codebase |
| Pincode serviceability gate before placing an order | ✅ | U | ✅ |
| Coupon codes | ✅ | U, I, E | ✅ |
| Free delivery, enforced by a database constraint | ✅ | – | ✅ |
| Customer self-cancellation | Setting only | – | – |
| Delivery-slot selection at checkout | Data model only | – | – |

## 4. Payments

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Cashfree online payment (UPI, cards, netbanking, wallets) | ✅ | No Cashfree-specific results recorded yet | ✅ (payment option shown) |
| One gateway order per payment (claim lease, attempt counter) | ✅ | – | In codebase |
| Server-side status verification on the return page | ✅ | – | In codebase |
| Signed, de-duplicated webhooks (HMAC-SHA256, freshness window) | ✅ | – | In codebase |
| `finalizeOrder`, the single locked confirmation path | ✅ | – | In codebase |
| Partial cash on delivery (10% advance, balance on delivery) | ✅ | U, I, E | ✅ (COD offered on eligible pincodes) |
| COD collection and remittance recording | ✅ | U, I, E | In codebase |
| Refunds and unmatched-refund handling | ✅ | U, I | In codebase |
| Reconciliation: expiry sweep, 15-minute and nightly runs | ✅ | I | In codebase |

*The payment-path tests that were recorded date from the earlier Razorpay integration, so the Cashfree path isn't marked as tested.*

## 5. Order management

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Forward-only fulfilment (compare-and-set, row lock, history) | ✅ | U, I, E | In codebase |
| Owner-only cancellation before dispatch, with restock and refund choices | ✅ | U, I, E | In codebase |
| Sequential invoices, snapshotted at issue | ✅ | – | In codebase |
| 17 transactional email templates via an outbox with retries | ✅ | U, I, E | In codebase |
| Email log and suppression list | ✅ | U, I, E | In codebase |

## 6. Inventory

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Atomic stock reservation | ✅ | U, I, E | In codebase |
| CHECK constraint: reserved never exceeds on hand | ✅ | U, I, E | In codebase |
| Inventory ledger and per-product history | ✅ | U, I, E | In codebase |
| Low-stock alerts on the dashboard | ✅ | U, I, E | In codebase |
| Stock status shown on the storefront | ✅ | U, I, E | ✅ |

## 7. Administration

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Admin sign-in: Argon2id password and TOTP two-factor authentication | ✅ | U, I, E | In codebase |
| Recovery codes, account lockout, invitation-only staff | ✅ | U, I, E | In codebase |
| OWNER and STAFF roles with 27 server-side permissions | ✅ | U, I, E | In codebase |
| Dashboard with attention alerts | ✅ | U, I, E | In codebase |
| Orders: payment breakdown, shipments, labels, invoices, COD controls | ✅ | U, I, E | In codebase |
| Products, collections, media, coupons | ✅ | U, I, E | In codebase |
| Homepage editor and content pages | ✅ | U, I, E | In codebase |
| Customer directory, profiles, insights, CSV export (owner-only) | ✅ | U, I, E | In codebase |
| Payment reconciliation screen | ✅ | I | In codebase |
| Business settings, alert routing, order pause switch | ✅ | U, I, E | In codebase |
| Activity log with before-and-after views, sensitive fields removed | ✅ | U, I, E | In codebase |

## 8. Shipping and delivery

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Three-state pincode serviceability (unknown is always refused) | ✅ | U | ✅ |
| Courier eligibility per product (butter is local delivery only) | ✅ | – | ✅ (shown on the site) |
| Shiprocket serviceability | ✅ | U | In codebase |
| Shiprocket booking, AWB, pickup, labels, tracking, cancellation | ✅ | No result recorded | In codebase |
| Hold on automated booking for partial-COD orders | ✅ | – | In codebase |
| Delhivery Direct: quotes, booking, labels, webhook, hourly sync | ✅ | Mocked tests exist; no result recorded | Off |

## 9. Security

| Feature | Implemented | Tested | Live |
|---|:-:|:-:|:-:|
| Email codes stored only as HMACs, limited and single-use | ✅ | U, I, E | In codebase |
| Hashed, rotated customer session tokens | ✅ | U, I, E | In codebase |
| Distributed rate limiting that refuses requests if its store is down, keyed on trusted client IP | ✅ | U | In codebase |
| Zod validation; allow-list sanitising of rich text | ✅ | – | In codebase |
| Security headers (CSP, HSTS, X-Frame-Options and others) | ✅ | – | ✅ |
| Signed webhooks: Cashfree HMAC, Resend Svix, Delhivery constant-time check | ✅ | – | In codebase |
| Bearer-secret protection on scheduled jobs | ✅ | – | In codebase |
| Startup checks against unsafe production configuration | ✅ | – | In codebase |
| Sign-in gate on staging | ✅ | – | n/a |
| Guard script for leaked secrets and brand consistency | ✅ | – | n/a |

---

## Recorded test results (from the source repository's reports)

| Date | Suite | Result |
|---|---|---|
| 2 Dec 2026 | Unit (phase report) | 43 files, 627 passed, 0 failed |
| 2 Dec 2026 | Unit and database (phase report) | 42 files, 609 passed, 0 failed |
| 1 Dec 2026 | Unit / database / selected Playwright | 611 passed / all 42 files passed / 75 passed |
| 30 Nov 2026 | Full Playwright | 409 passed, 50 skipped by design, 1 timing flake |
| 27 Nov 2026 | Full Playwright (20 specs, 12 projects) | 380 passed, 0 failed, 50 skipped by design |

The repository now has 84 unit test files, 60 database test files and 25 Playwright specs. No full run at those counts has been recorded yet.

[← Back to README](../README.md)
