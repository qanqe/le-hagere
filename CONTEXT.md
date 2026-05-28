# CONTEXT.md — Le'Hagere Full Business Context
## Last updated: Gap resolution complete. All 5 pre-spec gaps closed. Marathon ready.

---

## ⚠️ LIVING DOCUMENT — UPDATE THIS FILE EVERY SESSION

This file covers: business decisions, packages, pricing, unit economics, payment architecture, operations, policies, gap log, open questions, marathon status, and logged ideas.

**Update this file when:** any business decision is made or changed, any policy is settled, any package or price changes, any gap is resolved, any new open question is identified, marathon status advances.

**At the end of every chat session:** update, commit, and push this file to GitHub before closing.


---

## 1. BRAND IDENTITY

| Field | Value |
|---|---|
| Business name | Le'Hagere |
| Meaning | "For the Homeland" in Amharic |
| Tagline | Home never leaves |
| Internal positioning | Bringing Merkato to the Diaspora |

---

## 2. PROBLEM AND FRAMING

**The problem is distance, not trust.**

Diaspora are physically absent. They cannot go to Merkato. They cannot hand groceries to their mother. Le'Hagere closes that gap.

**NEVER frame this as:** diaspora not trusting their family with money, or as a money control product.

**ALWAYS frame as:** presence and connection. The photo proof is the sender being at that moment even from 8,000 miles away.

---

## 3. CORE MODEL

Ethiopian diaspora abroad sends curated grocery packages to their families in Addis Ababa. Le'Hagere sources from Merkato wholesale, the supplier's staff pack, and they deliver same day to the recipient's door. At the door: OTP confirmation + photo proof + GPS timestamp. Payment releases on confirmation. Photo sent to diaspora instantly via app/web.

---

## 4. MARKET — FULL DIASPORA TARGET

Diaspora is not just USA. Full market:

| Country | Currency |
|---|---|
| Saudi Arabia | SAR |
| UAE | AED |
| Kuwait | KWD |
| Qatar | QAR |
| Bahrain | BHD |
| Oman | OMR |
| USA | USD |
| UK | GBP |
| Germany/Europe | EUR |
| Canada | CAD |
| Israel | ILS |
| Sweden/Norway | SEK/NOK |

Gulf (Saudi + UAE) is potentially the biggest market. Millions of Ethiopian workers, high frequency, high emotional need, already sending remittances.

**Multi-currency:** Localized pricing per country. Diaspora selects country at signup. That determines currency shown and payment methods available. Prices set manually per market. Reviewed quarterly.

---

## 5. REGISTRATION AND LEGAL

### Phase 1 — Launch
Ethiopian entity only. Local registration for Chapa, driver contracts, NBE compliance.

### Phase 2 — After $1,000+ monthly net consistently
Wyoming LLC.
- No US residency required
- $100 state fee one time
- $85/year maintenance
- $50/year registered agent
- Mercury or Relay for US bank account — fully remote setup
- Form 5472 + pro forma 1120 filed annually — **$25,000 penalty if missed. File every year without exception.**
- Unlocks Checkout.com for full Gulf payment coverage including STC Pay and MADA

### Key legal obligations
- GDPR applies for UK and EU diaspora users — privacy policy, cookie consent, right to erasure
- Ethiopian VAT 15% kicks in above 1 million ETB annual revenue (~$6,400) — register when approaching
- Driver withholding tax 2% on all contractor payments in Ethiopia
- Ethiopian corporate income tax 30% on net profit

---

## 6. PACKAGE CATALOGUE

### Pricing model
- Psychological pricing — all prices end in .99
- **40% TRUE gross margin** — sell price = COGS ÷ 0.60 (not COGS × 1.40)
- Exchange rate used for operations: **157 ETB = $1** (Chapa rate)
- Personal profit extraction rate: **174 ETB = $1** (CBE dollar account preferential rate)

---

### Item price reference table (Addis Ababa market prices)

| Item | Price ETB |
|---|---|
| Oil 5L | 2,000 |
| Sugar per kg | 210 |
| Flour per kg | 90 |
| Red lentils imported per kg | 157 |
| Whole brown lentils per kg | 187 |
| Coffee per kg | 800 |
| Rice per kg | 300 |
| Chickpeas per kg | 125 |
| Pasta single pack | 105 |
| Pasta full carton (12 packs) | 1,950 |
| Salt per kg | 45 |
| Tea per pack | 95 |
| Baking powder per pack | 45 |
| Ethiopian butter per pack | 750 |
| Dates per kg | 500 |
| Split peas per kg | 210 |
| White beans per kg | 125 |
| Abish 500g | 190 |
| Barley per kg | 100 |

---

### MONTHLY PACKAGE — 3 tiers — subscription available

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Oil | 5L | 5L | 10L |
| Sugar | 3kg | 3kg | 5kg |
| Flour | 5kg | 10kg | 10kg |
| Salt | 1kg | 2kg | 2kg |
| Tea | 1 pack | 3 packs | 5 packs |
| Lentils imported | 2kg | 4kg | 5kg |
| Pasta | 2 packs | 4 packs | Full carton |
| Rice | — | 3kg | 5kg |
| Chickpeas | — | 2kg | 4kg |
| Coffee | — | 1kg | 2kg |
| COGS ETB | 3,744 | 6,903 | 12,850 |
| COGS $ | $23.85 | $43.97 | $81.85 |
| **Sell price** | **$39.99** | **$72.99** | **$135.99** |

---

### BABY PACKAGE — 3 tiers — NO subscription

Sender inputs baby age at checkout. System auto-selects formula stage and diaper size.

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Abish fenugreek | 500g | 500g | 500g |
| Barley | 2kg | 2kg | 2kg |
| Flour | 5kg | 5kg | 5kg |
| Lentils imported | 2kg | 2kg | 2kg |
| Formula | 400g | 800g | 800g |
| Diapers | Local pack | Local pack | Imported jumbo |
| Baby wipes | 1 pack standard | 2 packs standard | 2 packs premium |
| Baby lotion | Standard | Standard | Premium |
| Baby powder | Standard | Standard | Premium |
| COGS ETB | 4,124 | 7,994 | 14,554 |
| COGS $ | $26.27 | $50.92 | $92.70 |
| **Sell price** | **$43.99** | **$84.99** | **$154.99** |

---

### FASTING PACKAGE — 2 tiers — NO subscription

(Merged from 3 tiers — T2 and T3 were too close in price)

| Item | Tier 1 | Tier 2 |
|---|---|---|
| Oil | 5L | 10L |
| Red lentils imported | 2kg | 4kg |
| Chickpeas | 1kg | 3kg |
| Split peas | — | 2kg |
| White beans | — | 2kg |
| Rice | 2kg | 3kg |
| Pasta | 2 packs | 4 packs |
| Salt | 1kg | 2kg |
| COGS ETB | 3,294 | 7,083 |
| COGS $ | $20.98 | $45.11 |
| **Sell price** | **$34.99** | **$74.99** |

---

### NEWLY WED PACKAGE — 3 tiers — NO subscription

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Coffee | 1kg | 2kg | 3kg |
| Ethiopian butter | 1 pack | 2 packs | 2 packs |
| Oil | 5L | 5L | 10L |
| Sugar | 2kg | 3kg | 3kg |
| Rice | 3kg | 3kg | 5kg |
| Lentils imported | 2kg | 2kg | 3kg |
| Chickpeas | — | 2kg | 2kg |
| Flour | 5kg | 5kg | 10kg |
| Pasta | 4 packs | Full carton | Full carton |
| Tea | 2 packs | 2 packs | 4 packs |
| Salt | 1kg | 2kg | 2kg |
| COGS ETB | 6,289 | 9,874 | 14,071 |
| COGS $ | $40.06 | $62.89 | $89.62 |
| **Sell price** | **$66.99** | **$104.99** | **$149.99** |

---

### RAMADAN PACKAGE — 3 tiers — NO subscription

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Dates | 1kg | 2kg | 5kg |
| Oil | 5L | 5L | 10L |
| Sugar | 2kg | 3kg | 3kg |
| Flour | 5kg | 5kg | 10kg |
| Rice | 2kg | 3kg | 5kg |
| Red lentils imported | 2kg | 3kg | 4kg |
| Whole brown lentils | 1kg | 2kg | 3kg |
| Tea | 2 packs | 3 packs | 5 packs |
| Salt | 1kg | 1kg | 2kg |
| Baking powder | 1 pack | 1 pack | 2 packs |
| COGS ETB | 4,751 | 6,200 | 11,374 |
| COGS $ | $30.26 | $39.49 | $72.45 |
| **Sell price** | **$49.99** | **$65.99** | **$119.99** |

---

### ENKUTATASH PACKAGE — 3 tiers — NO subscription

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Coffee | 1kg | 2kg | 3kg |
| Ethiopian butter | 1 pack | 2 packs | 3 packs |
| Oil | 5L | 5L | 10L |
| Sugar | 3kg | 3kg | 5kg |
| Rice | 3kg | 3kg | 5kg |
| Chickpeas | 2kg | 2kg | 3kg |
| Flour | 5kg | 10kg | 10kg |
| Salt | 1kg | 2kg | 2kg |
| Baking powder | 1 pack | 1 pack | 2 packs |
| COGS ETB | 5,870 | 7,915 | 12,655 |
| COGS $ | $37.39 | $50.41 | $80.61 |
| **Sell price** | **$61.99** | **$83.99** | **$133.99** |

---

### HOLIDAY PACKAGE — 3 tiers — NO subscription (permanent, not seasonal)

| Item | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Coffee | 1kg | 2kg | 3kg |
| Ethiopian butter | 1 pack | 2 packs | 3 packs |
| Oil | 5L | 5L | 10L |
| Sugar | 3kg | 3kg | 5kg |
| Rice | 3kg | 5kg | 5kg |
| Chickpeas | 2kg | 3kg | 4kg |
| Flour | 5kg | 10kg | 10kg |
| Salt | 1kg | 2kg | 2kg |
| Baking powder | 1 pack | 1 pack | 2 packs |
| Tea | 2 packs | 3 packs | 5 packs |
| COGS ETB | 6,060 | 8,925 | 13,255 |
| COGS $ | $38.60 | $56.85 | $84.43 |
| **Sell price** | **$63.99** | **$94.99** | **$139.99** |

---

### CUSTOM BUILDER — subscription available

- All items from all 7 packages available in any quantity
- Price calculates live as diaspora adds items
- Minimum order $20
- Saveable as "My Package" for reorder
- Subscribable monthly

---

### SUBSCRIPTION RULES

- Available on: Monthly Package (all tiers) and Custom Builder only
- Discount: 10% off sell price
- Frequencies: Every 2 weeks, Monthly, Every 2 months
- Default UI: Subscription pre-selected with discount showing. One-time is the alternative.
- Out-of-stock policy on subscription month: **NOT YET SETTLED**

---

### BUILDER SECTIONS (separate from packages)

- **Berbere section:** Diaspora selects kg. System auto-calculates processing ingredients proportionally. Edit available. Berbere NEVER in packages — quality criticism risk too high.
- **Injera section:** Diaspora selects teff amount. Optional add-on: chopped rice or chopped corn.
- **Coffee section:** Per kg, packed only.

---

### LOCKED CATALOGUE DECISIONS

- Eggs — removed. Too fragile for Addis road delivery.
- Teff — not in packages. Families buy 60-100kg minimum. 10kg inclusion is useless. Sold separately per kg.
- Honey — never in the system.
- Berbere — builder section only, raw ingredients only. Never in packages.
- Lentils in packages — always imported at 157 ETB/kg, never local at 300 ETB/kg.
- Pasta full carton — 12 packs, 1,950 ETB confirmed.
- Packaging — simple plastic bag ~10 ETB. No boxes.

---

## 7. UNIT ECONOMICS

### Full P&L — Monthly Package Tier 2 base case

| Line Item | Amount |
|---|---|
| Sell price | $72.99 |
| Delivery fee (5km avg, 215 ETB) | $1.37 |
| Total customer pays | $74.36 |
| COGS | -$43.97 |
| Gross profit | $29.02 |
| Payment processor fee (4.4% + $0.30) | -$3.57 |
| Chapa payout fee (3.5% on COGS) | -$1.54 |
| OTP + verification (no Smile Identity) | $0.00 |
| Packing labor (50 ETB) | -$0.32 |
| Plastic bag (10 ETB) | -$0.06 |
| Exchange buffer 1% | -$0.73 |
| Refund provision 1% | -$0.73 |
| Fixed cost allocation | -$0.17 |
| Platform delivery cut 20% | +$0.27 |
| Pre-tax profit | $21.17 |
| Tax provision 15% | -$3.18 |
| **Net per order** | **$17.99** |
| **Net margin** | **24.6%** |

*Note: Smile Identity removed from cost model. Verification is now OTP + photo + GPS — zero API cost.*

### Subscription impact — Monthly Tier 2

| | One-time | Subscription |
|---|---|---|
| Sell price | $72.99 | $65.99 |
| Net per order | $17.99 | $11.82 |
| 12-month LTV | $17.99 | $141.84 |

### Volume projections

| Daily orders | Monthly net |
|---|---|
| 20 | $10,794 |
| 50 | $26,985 |
| 100 | $53,970 |
| 200 | $107,940 |

### Profit extraction advantage
Profit stays in Chapa, withdrawn to CBE dollar account at 174 ETB rate vs Chapa's 157 operational rate. On $10,000 monthly net: 170,000 ETB extra purely from extraction rate difference.

---

## 8. PAYMENT ARCHITECTURE

### Phase 1 — Launch (Ethiopian entity only)

| Function | Tool |
|---|---|
| Collect from diaspora | Chapa — accepts international Visa, Mastercard, PayPal, Amex, 25 currencies |
| Pay supplier in ETB | Chapa Transfer API → supplier Telebirr, automated on order confirmation |
| Pay driver in ETB | Chapa Transfer API → driver Telebirr, automated on delivery confirmation |
| Profit storage | Chapa merchant balance → periodic withdrawal to CBE dollar account |

**Zero capital model:** Customer pays first. That payment funds their own order. No float, no working capital needed.

### Phase 2 — After Wyoming LLC

| Function | Tool |
|---|---|
| Collect from diaspora | Checkout.com — unlocks STC Pay, MADA, Apple Pay UAE, full Gulf coverage |
| Pay supplier in ETB | Chapa Transfer API — unchanged |
| Pay driver in ETB | Chapa Transfer API — unchanged |
| Profit storage | Mercury USD account |

**Stripe is completely out of the architecture.**

### Why Chapa
4 NBE-licensed Ethiopian gateways exist: Chapa, Santim Pay, Addis Pay, Yagout Pay. Chapa wins on API quality, international payment support, developer documentation, scale (10,000+ merchants, 14 payment methods, 25 currencies).

### Open questions on payment (need direct confirmation)
1. Chapa settlement fee to own CBE or Telebirr account — ask Chapa dev team: "What is your fee for settling merchant balance to our own CBE or Telebirr business account, separate from the 3.5% third party payout fee?"
2. Can Chapa settlement to own account be automated via API or manual dashboard only?
3. Telebirr B2B API — does it support automated outbound push payments to any Telebirr number?

---

## 9. OPERATIONS

### Launch setup
- One operation: high school friend owns Merkato shop
- His staff pack orders when voice call comes in
- His staff deliver — car is his
- Paid in advance via Chapa Transfer API to his Telebirr on order confirmation
- Physical flow: Merkato shop → recipient door. No staging point, no handoff.

### Order cutoff and batching
Orders placed before cutoff time (9am or 10am) — same day delivery. After cutoff — next day. Fixed window each morning, one packing run, dispatched in a wave.

### Supplier notification system
1. Order confirmed
2. Backend triggers automated voice call from founder's Android SIM
3. Google TTS generates Amharic audio reading full order list
4. Immediately after: automated SMS fires with written order list as backup
5. SMS cost: 0.15 ETB via Ethio Telecom SMS API
6. Call cost: ~0.70 ETB per minute via Ethio Telecom SIM
7. Upgrade path: Plivo SIP trunk when international card is available

### Delivery pricing
- Base fee: 130 ETB
- Per km: 16 ETB
- Wait time: 1 ETB per minute
- Driver gets 80%, platform keeps 20%
- Example: 5km, 5min wait = 215 ETB total. Driver 172 ETB. Platform 43 ETB.
- Delivery fee charged to diaspora separately at checkout, not bundled into package price.

### Verification system at the door (Smile Identity REMOVED)
Three layers:
1. **OTP** — generated on order placement, sent to recipient via SMS, driver enters at door
2. **Photo proof** — driver photographs recipient with package, auto-uploaded, sent to diaspora via app/web push notification
3. **GPS timestamp** — driver location logged at delivery moment, confirms physical presence

Payment releases when all three complete.

### Photo delivery to diaspora
- App/web: full photo visible in order history + push notification
- Email: text only — order confirmed, delivery confirmed, receipt. No photo in email.

### Offline/connectivity failure handling
OTP entry and photo upload queue locally on driver's Android app, sync when signal returns. GPS timestamp logs device-side. No partial states allowed.

### Multi-driver system
- Documented and designed but **dormant at launch**
- Activates when second driver is onboarded — one config change, no rebuild
- Full design: Telegram + SMS simultaneous notification, first to accept wins, driver tiers, collateral system, OTP, GPS — all documented in ARCHITECTURE.md
- **Build now, activate later**

### Unsettled policies (must decide before launch)
1. Subscription order with out-of-stock item — substitute, partial delivery with refund, or hold entire order?
2. Recipient not home on delivery — redeliver next day, cancel and refund, or hold order?
3. Driver no-show or problem mid-delivery — policy undefined

---

## 10. PLATFORM AND INTERFACES

### Platform roadmap
| Phase | What |
|---|---|
| Build first | Web app (diaspora interface + admin) |
| Build second (before launch) | Android app (driver primary) |
| Launch day | Both web and Android live |
| Post-funding | iOS |

Telegram stays permanently as additional channel for drivers.

### Web interfaces (two only)
- **Diaspora interface:** Ordering, browsing, payment, tracking, account management, subscription management, request to pay feature, address book, order history with photos
- **Admin interface:** All orders, all drivers, revenue, disputes, package management, dynamic pricing, driver management, analytics

### Driver interface
No web. Telegram bot + SMS + Android app. Registration done manually by founder.

### Recipient interface
SMS only. No login, no account. One SMS when order placed: package is coming today.

### Android app purpose
Built for drivers. Solves: reliable background push notifications, camera for delivery photo, GPS in background, works on low-end Android, no browser tab to accidentally close.

---

## 11. NOTIFICATIONS

| Who | Channel | What |
|---|---|---|
| Diaspora | Web push + email | All order updates. Photo on push/web only, not in email. |
| Recipients | SMS | One message when order placed |
| Drivers | Telegram + SMS simultaneously | Order available, order claimed |
| Admin | Web push + email | All system alerts |

---

## 12. LOCATION AND ADDRESSING

### Two options at checkout
- **Pin drop:** Sender pins map for recipient. Exact distance calculated, fare precise. Consider small fare discount for pin-drop orders.
- **Manual description:** Sub-city, area, landmark. Driver uses this. Fare estimated by sub-city zone.

### Surprise delivery toggle
Sender marks as surprise — takes full responsibility for location accuracy. System cannot contact recipient beforehand. Driver gets one free re-attempt if location wrong. Clear warning shown to sender.

### Recipient SMS location capture
SMS fires to recipient with link. They tap it, GPS captured silently, saved for future auto-fill. For surprise orders: "You have something coming, confirm your area" — no details revealed.

### Saved addresses
Once captured, all future orders to same recipient auto-fill. Diaspora builds address book over time.

---

## 13. DOCUMENT MARATHON STATUS

### Documents completed
| Document | Status |
|---|---|
| Unit Economics | Done |
| Package Catalogue | Done |
| Business Overview | Done — needs multi-currency market section update |

### Documents remaining
| Document | Status |
|---|---|
| Product and Tech Spec | **NEXT — all gaps resolved, ready to write** |
| Operations Manual | Not started |
| Legal and Compliance | Not started |
| Go To Market | Not started |
| Investor Pitch | Not started |
| Grant Applications | Not started |

### Marathon rules
1. Document section by section
2. No new ideas mid-section — log as IDEA01, IDEA02 etc
3. Corrections logged as COR01, COR02 etc, handled within section
4. Once section passed, do not reopen during marathon
5. If later section affects earlier — log and handle in revision pass after full marathon
6. No files created without explicit instruction
7. Never assume — always ask when unclear
8. User copies and pastes manually

---

## 14. GAP RESOLUTION LOG

| Gap | Status | Resolution |
|---|---|---|
| Gap 1 — Staging and packing | CLOSED | Friend's Merkato shop, his staff pack and deliver, paid in advance via Chapa |
| Gap 2 — One car reality | CLOSED | Single driver at launch. Multi-driver system documented, built dormant, activated when second driver onboarded. |
| Gap 3 — Driver to staging logistics | CLOSED | No staging. Merkato shop → recipient door directly. He is already at source. |
| Gap 4 — Smile Identity offline risk | CLOSED | Smile Identity dropped entirely. New system: OTP + photo proof + GPS timestamp. Queues offline, syncs on reconnect. |
| Gap 5 — Photo delivery mechanism | CLOSED | Photo on platform/app via push notification. Email is text receipt only, no photo. |

---

## 15. LOGGED IDEAS (handle post-marathon)

- **IDEA01:** Direct Telebirr B2B API integration for supplier and driver payouts to save Chapa's 3.5% fee. Telebirr charges flat 5 ETB vs Chapa's ~241 ETB on a 6,900 ETB payout. Requires confirming Chapa settlement fee and Telebirr B2B capabilities first.

---

## 16. IMPORTANT NOTES FOR EVERY SESSION

- Never call the business Qork. That name was used by another AI and rejected.
- Never use the trust framing. Distance is the problem, not trust.
- The user is building this from Ethiopia with no international card and no LLC yet.
- Explain concepts when introducing them — do not assume business or technical knowledge.
- Always ask, never assume. One specific question at a time.
- The high school friend situation is settled. Do not question it.
- Tony Elumelu Foundation: $5,000 no equity, opens every January. Apply at next cycle.
- **Source of truth for all numbers and decisions: Doc 1 of the original handoff.**
