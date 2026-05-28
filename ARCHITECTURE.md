# ARCHITECTURE.md — Le'Hagere Technical Architecture
## Last updated: Pre-build phase. Stack locked. No code written yet.

---

## ⚠️ LIVING DOCUMENT — UPDATE THIS FILE EVERY SESSION

This file covers: full technical stack, system flows, order flow, payment flow, verification system, driver system, database entities, integrations, and build order.

**Update this file when:** any technical decision changes, stack changes, a new integration is decided, a flow changes, database schema evolves, build order changes.

**At the end of every chat session:** update, commit, and push this file to GitHub before closing.


---

## 1. TECH STACK

| Layer | Technology | Notes |
|---|---|---|
| Frontend | Next.js (React) | Diaspora interface + Admin interface |
| Backend | Node.js + Express | REST API |
| Database | PostgreSQL on Supabase | Primary data store |
| Authentication | Supabase Auth | Diaspora accounts |
| Diaspora payments Phase 1 | Chapa | International Visa, Mastercard, PayPal, Amex, 25 currencies |
| Diaspora payments Phase 2 | Checkout.com | Requires Wyoming LLC. Unlocks STC Pay, MADA, Apple Pay UAE |
| ETB payouts | Chapa Transfer API | Automated. Sends to Telebirr phone number or bank account |
| Identity verification | OTP + Photo + GPS | No Smile Identity. See verification section below. |
| Push notifications | Firebase | Web push for diaspora and admin |
| Email | SendGrid | Transactional email. Text only, no photos in email. |
| File storage | Supabase Storage | Delivery photos, any uploaded files |
| Supplier voice call Phase 1 | Google TTS + founder's Android SIM | Backend signals phone, phone places automated call |
| Supplier voice call Phase 2 | Plivo SIP trunk | When international card available. ~$0.013/min. |
| SMS | Ethio Telecom SMS API via ATN Technology | 0.15 ETB per SMS |
| Driver notifications | Telegram Bot API + SMS simultaneously | First to respond on either channel wins |
| Hosting frontend | Vercel | |
| Hosting backend | Railway | |
| Version control | GitHub | |

**Stripe is not in the stack. Removed entirely.**
**Twilio is not in the stack. Removed entirely.**
**Smile Identity is not in the stack. Removed entirely.**

---

## 2. REPOSITORY STRUCTURE AND GIT WORKFLOW

```
main branch        — always working, always deployable, never touched directly
dev branch         — active development
feature branches   — one per feature

Naming convention:
  feature/chapa-integration
  feature/otp-verification
  feature/driver-android-app
  feature/smile-identity        ← DO NOT BUILD — removed
  feature/admin-dashboard
  feature/subscription-engine
  feature/telegram-bot

Flow: feature branch → dev (when working) → main (when stable)
```

---

## 3. SYSTEM OVERVIEW

```
DIASPORA (abroad)
    │
    │  HTTPS — web app or Android app
    ▼
NEXT.JS FRONTEND (Vercel)
    │
    │  REST API calls
    ▼
NODE.JS + EXPRESS BACKEND (Railway)
    │
    ├── PostgreSQL (Supabase) — data persistence
    ├── Supabase Storage — delivery photos
    ├── Supabase Auth — diaspora sessions
    ├── Chapa — payment collection + ETB payouts
    ├── Firebase — push notifications
    ├── SendGrid — email
    ├── Ethio Telecom SMS API — recipient and driver SMS
    ├── Telegram Bot API — driver notifications
    └── Google TTS + Android SIM — supplier voice calls
```

---

## 4. INTERFACES

### 4.1 Diaspora Web Interface
- Browse packages (7 fixed packages + 3 builder sections + custom builder)
- Select tier
- Input recipient details (pin drop or manual description)
- Surprise delivery toggle
- Baby package: input baby age → system selects formula stage and diaper size
- Multi-currency display — determined by country of residence set at signup
- Payment via Chapa (Phase 1) or Checkout.com (Phase 2)
- Subscription management (Monthly package + Custom builder only)
- Order tracking with live status
- Order history with delivery photos
- Address book — saved recipient addresses
- Account management
- Language toggle: English / Amharic

### 4.2 Admin Interface
- All orders live and historical
- All drivers (at scale) — status, tier, completed orders
- Revenue dashboard
- Disputes and issue management
- Package management — add/remove items, update quantities
- Dynamic pricing — one master price table, change one item, all packages auto-recalculate
- Driver management — registration, tier upgrades, collateral tracking
- Analytics — order volume, revenue per package, geographic breakdown
- Subscription management — subscriber count, churn, upcoming renewals

### 4.3 Driver Interface (no web)
- Telegram bot — order notifications, accept button, order details
- SMS — simultaneous with Telegram, Reply A to accept
- Android app — primary at scale. Background push, camera, GPS, order management

### 4.4 Recipient Interface
- SMS only. No login, no account.
- Message 1 on order placed: "Someone is sending you [package name]. It will be delivered today."
- OTP SMS when driver is en route: 4-digit code to confirm at door
- Optional: location capture link for address auto-fill on future orders

---

## 5. ORDER FLOW — COMPLETE SEQUENCE

```
1. Diaspora places order on web or Android app
2. Chapa payment confirmed (+2 min)
3. Backend creates order record in PostgreSQL
4. Backend triggers:
   a. Voice call to supplier (Google TTS via Android SIM) with full order list in Amharic
   b. SMS backup to supplier with written order list
   c. Chapa Transfer API → supplier Telebirr (advance payment)
   d. SMS to recipient: "Package coming today"
   e. OTP generated, stored against order, SMS sent to recipient
   f. Push notification + email to diaspora: "Order confirmed"
5. Supplier's staff pack order at Merkato shop
6. Driver (at launch = same person) marks "Started Delivery" in app
7. Order status updates → diaspora notified "On the way" + push
8. Driver arrives at recipient address
9. Verification sequence:
   a. Recipient provides OTP from SMS
   b. Driver enters OTP in Android app
   c. OTP matches → unlocks photo step
   d. Driver photographs recipient with package
   e. Photo auto-uploads to Supabase Storage
   f. GPS timestamp logged
10. All three verification layers complete
11. Payment releases → Chapa Transfer API → driver Telebirr
12. Push notification fires to diaspora with delivery confirmation
13. Delivery photo visible in diaspora's order history and push notification
14. Email fires to diaspora: text only — order delivered, receipt details
15. Order marked complete in database
```

---

## 6. PAYMENT FLOW

### Phase 1

```
Diaspora pays in foreign currency (USD, SAR, AED, GBP, EUR, etc.)
    │
    ▼
Chapa collects, converts to ETB per NBE regulations
    │
    ├── On order confirmation:
    │       Chapa Transfer API → supplier Telebirr (COGS amount)
    │
    └── On delivery confirmation:
            Chapa Transfer API → driver Telebirr (80% of delivery fee)

Remaining balance accumulates in Chapa merchant account
    │
    ▼
Periodic manual withdrawal → CBE dollar account at 174 ETB rate
```

### Phase 2 (after Wyoming LLC)

```
Diaspora pays via Checkout.com (STC Pay, MADA, Apple Pay, cards)
    │
    ▼
Checkout.com → Mercury USD account (Wyoming LLC)
    │
    └── Fund Chapa ETB float weekly for supplier and driver payouts
```

---

## 7. VERIFICATION SYSTEM

**Smile Identity is removed. This is the new system.**

### Three layers

| Layer | How | When |
|---|---|---|
| OTP | 4-digit code generated at order placement, SMS to recipient. Driver enters in app at door. | Before photo |
| Photo proof | Driver photographs recipient with package at door. Auto-uploads to Supabase Storage. Sent to diaspora via push. | After OTP |
| GPS timestamp | Driver device location logged at delivery moment. Stored against order. | Simultaneous with photo |

### Failure handling

| Scenario | Response |
|---|---|
| OTP wrong | Driver cannot proceed. Diaspora notified. Diaspora decides: cancel, reschedule, or authorize override. |
| Connectivity fails at door | OTP entry and photo queue locally, sync when reconnected. GPS logs device-side. No partial states. |
| Recipient not home | Policy TBD — redeliver next day / cancel and refund / hold order |
| Recipient lost phone (no OTP) | Policy TBD — diaspora can override with confirmation |

---

## 8. SUPPLIER NOTIFICATION SYSTEM

### Phase 1 — Android SIM approach

```
Order confirmed
    │
    ▼
Backend sends signal to founder's Android phone (small listener app)
    │
    ▼
Founder's phone places automated call to supplier
    │
    ▼
Google TTS generates Amharic audio reading full order list
    │
    ▼ (call ends)
Backend sends SMS to supplier via Ethio Telecom SMS API
    │
    ▼
Supplier's staff pack from Merkato shop stock
```

**Cost:** ~0.70 ETB per minute (SIM call) + 0.15 ETB per SMS

### Phase 2 — Plivo SIP trunk
When international card is available. Fully server-side, no dependency on founder's phone. ~$0.013/min via Plivo Zentrunk or Voiplid.

### Multiple suppliers (future)
System stores supplier phone number per package category. One voice call per relevant supplier. Adding new suppliers requires no rebuild.

---

## 9. DRIVER SYSTEM

### Launch (single driver)
- One driver: the high school friend's operation
- Gets every order — no pool, no competition
- Notified via voice call (same supplier notification system)
- No Telegram pool system at launch — that activates with second driver
- Single driver mode vs multi-driver mode = one config flag in backend

### Multi-driver system (designed, dormant, activate when second driver onboarded)

**Notification flow when order available:**

```
Order ready to assign
    │
    ├── Telegram bot → all nearby drivers:
    │       "New delivery order
    │        Package type and tier
    │        Pickup: [area]
    │        Delivery: [area]
    │        Est. fare: X ETB
    │        [Accept Order] button"
    │
    └── SMS → all nearby drivers simultaneously:
            "Le'Hagere: New delivery order near you.
             Est. fare X ETB. Reply A to accept."

First driver to respond on EITHER channel wins and locks order.
All other channels update immediately: button vanishes / "Order claimed" SMS fires.
3 minute timeout → radius expands to wider pool.
```

### Driver tiers (for multi-driver scale)

| Level | Completed orders | Max order value | Collateral |
|---|---|---|---|
| New | 0 | 3,000 ETB | 1,500 ETB |
| Junior | 20 clean | 15,000 ETB | 5,000 ETB |
| Mid | 75 clean | 50,000 ETB | 15,000 ETB |
| Senior | 200 clean | 150,000 ETB | 40,000 ETB |
| Elite | 500 clean | Unlimited | 100,000 ETB |

### Driver onboarding (multi-driver)
- National ID scan
- Face match to ID via liveness check
- Driver license
- Vehicle registration
- Emergency contact
- Home address verified
- Collateral deposit held in system

---

## 10. LOCATION AND DELIVERY PRICING

### Checkout options
- **Pin drop:** Exact GPS coordinates. Exact fare. Consider small discount for precision.
- **Manual description:** Sub-city + landmark. Fare by zone estimate.

### Delivery fee calculation
```
Total fee = 130 (base) + (distance_km × 16) + (wait_minutes × 1)
Driver receives = fee × 0.80
Platform keeps = fee × 0.20
```

### Surprise delivery
- Sender marks toggle
- No pre-delivery SMS to recipient (no OTP possible — handle separately in policy)
- Sender takes full responsibility for address accuracy
- One free re-attempt if location wrong
- Clear warning at checkout

---

## 11. DATABASE — KEY ENTITIES (logical model, schema TBD in build phase)

```
users (diaspora)
  - id, email, country_of_residence, currency, language, created_at

recipients
  - id, user_id, name, phone, sub_city, coordinates, address_description

orders
  - id, user_id, recipient_id, package_type, tier, items_json,
    cogs_etb, sell_price_usd, delivery_fee_etb, status,
    otp_code, otp_verified_at, photo_url, gps_lat, gps_lng,
    driver_id, created_at, delivered_at

subscriptions
  - id, user_id, package_type, tier, frequency, next_order_date,
    discount_pct, status, created_at

drivers
  - id, name, phone, telebirr_number, tier, completed_orders,
    collateral_held, status, created_at

payments
  - id, order_id, chapa_reference, amount_usd, amount_etb,
    exchange_rate, status, created_at

payouts
  - id, order_id, recipient_type (supplier/driver), telebirr_number,
    amount_etb, chapa_transfer_ref, status, created_at

packages (admin-managed)
  - id, name, tier, items_json, cogs_etb, sell_price_usd, active

price_table (admin-managed)
  - id, item_name, price_etb, updated_at
```

---

## 12. DYNAMIC PRICING SYSTEM

- One master price table in admin backend
- Admin changes one item price → all packages auto-recalculate COGS and sell price
- Quarterly review cycle
- Localized prices per country stored separately and reviewed quarterly

---

## 13. MULTI-CURRENCY ARCHITECTURE

- Diaspora selects country of residence at signup
- That selection sets: display currency, localized prices, available payment methods
- Prices stored per currency in database, set manually by admin
- Not auto-converted — manually reviewed quarterly
- Chapa handles foreign currency → ETB conversion per NBE regulations automatically

---

## 14. PHASE TRANSITION TRIGGERS

| Trigger | Action |
|---|---|
| Second driver onboarded | Flip config flag: single_driver_mode → multi_driver_mode. Telegram pool + SMS pool activates. |
| $1,000+ monthly net consistently | Register Wyoming LLC. Open Mercury account. Integrate Checkout.com. Unlock Gulf payment methods. |
| Volume justifies warehouse | Rent small warehouse. Hire dedicated packing staff. Build rolling stock based on subscription forecast. |
| International card available | Switch supplier voice call from Android SIM to Plivo SIP trunk. |

---

## 15. INTEGRATIONS CHECKLIST (for build phase)

| Integration | Status | Notes |
|---|---|---|
| Chapa payment collection | Not built | API docs: developers.chapa.co |
| Chapa Transfer API (payouts) | Not built | Confirmed working for Telebirr push |
| Supabase (DB + Auth + Storage) | Not built | |
| Firebase push notifications | Not built | |
| SendGrid email | Not built | |
| Ethio Telecom SMS API (ATN Technology) | Not built | 0.15 ETB per SMS |
| Telegram Bot API | Not built | For driver notifications |
| Google TTS | Not built | Amharic voice for supplier calls |
| Android SIM listener app | Not built | Small app on founder's phone |
| Checkout.com | Not built | Phase 2 only, needs Wyoming LLC |
| Plivo SIP trunk | Not built | Phase 2 only, needs international card |

---

## 16. BUILD ORDER (when build phase begins)

1. Backend scaffolding — Node.js + Express + Supabase connection
2. Database schema and migrations
3. Chapa payment integration
4. Order creation and management
5. Supplier notification system (voice + SMS)
6. Diaspora web interface — package browsing and ordering
7. OTP verification system
8. Chapa Transfer API — automated payouts
9. Photo upload and delivery confirmation
10. Push notifications (Firebase) and email (SendGrid)
11. Subscription engine
12. Admin interface
13. Android app (driver)
14. Multi-currency and localized pricing
15. Telegram bot (multi-driver, dormant until second driver)
16. Multi-driver system activation
