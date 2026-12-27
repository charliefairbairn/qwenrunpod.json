# Sauna booking software: a suitable specification

*Use this as a checklist for choosing a product, or as the requirements for a build. Priorities: **Must** (do not open without it), **Should** (needed within the first year), **Could** (useful at scale).*

## 1. Purpose and users

The system sells seats in shared sauna sessions and whole-sauna private hire, takes payment, and tells staff who is coming.

| User | What they need |
|---|---|
| Guest | See live availability, book and pay in under a minute on a phone, change or cancel within the rules |
| Member | Use credits or member prices without re-entering a card |
| Host | Today's list, check-in, add a walk-in, see waivers |
| Owner | Set sessions and prices, see fill and revenue, refund, message customers |

## 2. Booking model

| Ref | Requirement | Priority |
|---|---|---|
| B1 | Sessions with a seat capacity; many separate bookings share one session | Must |
| B2 | Private hire of the whole sauna, drawing on the same capacity so a private booking closes the shared seats and nothing is sold twice | Must |
| B3 | Seats lock while a guest pays, so the last seat cannot be sold twice | Must |
| B4 | Session lengths of 50, 55, 60 and 90 minutes, with a reset gap between groups (60 minutes is used by 64% of UK saunas) | Must |
| B5 | Recurring weekly timetable with one-off overrides, closures and bank holidays | Must |
| B6 | Group bookings (46% of bookings are for two or more people) with one payer | Must |
| B7 | Guest checkout without creating an account | Must |
| B8 | Booking right up to the start time (46% of bookings are made within a day, 17% within three hours) | Must |
| B9 | Waitlist: when full, offer the next freed seat automatically with a time limit | Should |
| B10 | Special events with their own page, price, capacity and sale dates | Should |
| B11 | Several saunas and several sites in one account | Should |
| B12 | Flexible start times and overlapping lengths sharing the same seats | Could |
| B13 | Weather or sea-condition closures in two taps, with automatic messages and credits | Could |

## 3. Pricing and products

| Ref | Requirement | Priority |
|---|---|---|
| P1 | Price per seat and a separate price for private hire | Must |
| P2 | Peak and off-peak prices by day and time (Sunday is the fullest day, Friday the quietest) | Must |
| P3 | Bundles of 5 or 10 sessions held as credits, with optional expiry | Must |
| P4 | Memberships billed monthly: credit-based (for example four sessions), discounted-price, or unlimited; members can pause or cancel themselves | Must |
| P5 | Gift vouchers sold online, with balance tracking | Must |
| P6 | Promo codes limited by date, session type and number of uses | Should |
| P7 | Concession, child and community prices | Should |
| P8 | Add-ons at checkout (towel, robe hire, scrub) with stock | Should |
| P9 | Multi-seat price steps (for example one, two, four seats, whole sauna) | Could |
| P10 | Direct Debit as well as card for memberships | Could |

## 4. Payments

| Ref | Requirement | Priority |
|---|---|---|
| Y1 | Card, Apple Pay and Google Pay | Must |
| Y2 | Money paid straight into the operator's own payment account (for example Stripe) | Must |
| Y3 | Full and partial refunds, or credit instead of refund, from the back office | Must |
| Y4 | Cancellation rules enforced automatically (24 hours' notice, no refund for no-shows, is the UK norm) | Must |
| Y5 | Self-service change and cancel links in every confirmation | Must |
| Y6 | VAT recorded on every sale, with daily and monthly exports for the accountant | Must |
| Y7 | Handling of failed membership payments, with retries and notices | Should |
| Y8 | Walk-in sales on a phone or card reader | Should |

## 5. Safety and waivers

| Ref | Requirement | Priority |
|---|---|---|
| S1 | Health and safety waiver accepted at checkout and stored against the booking | Must |
| S2 | Waiver signed by each guest in a group, by link or QR code, not only the payer | Should |
| S3 | Waiver status visible to the host at check-in | Must |
| S4 | Daily checks log (temperature, cold plunge water tests, cleaning, fire checks) with dated records for an insurer or licensing officer | Should |
| S5 | Incident and near-miss log | Should |

## 6. Check-in and operations

| Ref | Requirement | Priority |
|---|---|---|
| O1 | "Today" screen on a phone: each session, who is booked, seats left | Must |
| O2 | QR ticket in the confirmation, scanned by the host | Should |
| O3 | Staff logins with limited access; owner controls who sees what | Must |
| O4 | Staff rota | Could |
| O5 | Door code per booking through a smart lock, for unstaffed sessions | Could |
| O6 | Electric heater pre-heating linked to bookings | Could |

## 7. Customer messages and retention

Retention is where the money is: 72% of customers visit once a year, and one automatic win-back email re-booked 11% of lapsed customers.

| Ref | Requirement | Priority |
|---|---|---|
| M1 | Confirmation and reminder by email | Must |
| M2 | Reminder by text or WhatsApp | Should |
| M3 | Marketing opt-in captured at checkout, with unsubscribe | Must |
| M4 | Automatic emails: thank-you after a first visit, win-back after a lapse, bundle and membership offers | Should |
| M5 | Last-minute seat alerts to customers who asked for them | Should |
| M6 | Installable app or home-screen shortcut with push notifications | Could |

## 8. Website and discovery

| Ref | Requirement | Priority |
|---|---|---|
| W1 | Booking page that works on a phone and loads fast | Must |
| W2 | Embeds in the operator's own website, with the operator's logo and colours | Must |
| W3 | A direct link for each session and event, for Instagram and Google Business Profile | Must |
| W4 | Listing on travel marketplaces (Viator, GetYourGuide) for visitor-facing sites | Could |

## 9. Reporting

| Ref | Requirement | Priority |
|---|---|---|
| R1 | Seats sold against seats offered, by session, day of week and time of day | Must |
| R2 | Revenue by product: seats, private hire, bundles, memberships, vouchers, add-ons | Must |
| R3 | New against returning customers; number reaching a second and fifth visit | Should |
| R4 | Member numbers, visits per member and cancellations | Should |
| R5 | Export of all data to CSV | Must |

## 10. Data, security and compliance

| Ref | Requirement | Priority |
|---|---|---|
| D1 | UK GDPR compliance, with health answers on waivers treated as special category data and kept to the minimum | Must |
| D2 | Card data never stored by the operator; handled by the payment provider | Must |
| D3 | Operator owns the customer list and can export it and leave at any time | Must |
| D4 | Accessibility of the booking page to WCAG 2.1 AA | Should |
| D5 | Two-step sign-in for owner accounts | Should |
| D6 | API or webhooks for accounting and email tools | Could |

## 11. Commercial terms

- No long contract; monthly or pay-as-you-go.
- A fee that is capped or flat, so cost does not climb with every sale.
- Free import of existing customers, credits and memberships.
- Support that answers within a working day.

## 12. How the UK products measure up

| Requirement group | Session | Periode | Stoked | bokd |
|---|---|---|---|---|
| Shared seats and private hire on one capacity | Yes | Yes | Yes | Shared seats yes; private hire not described |
| Bundles, memberships, vouchers | Yes | Yes | Yes | Yes |
| Waivers | Per guest, by QR | Signed while booking | Not described | Before first booking |
| Waitlist or last-minute fill | Not described | Not described | Push alerts | Waitlist |
| QR check-in and staff view | Staff check-in page | Yes | Yes | QR confirmations |
| Door or heater control | Kisi doors (add-on) | Door codes and stove | No | No |
| Checks and incident logs | Add-on | Not described | Not described | Not described |
| Own-brand app | No | No | Yes | No |
| Fee | 0.5%, capped £100 a month | All-in percentage, no cap | £75 to £150 a month | 10p a booking, capped |

"Not described" means the vendor's site does not mention the feature; confirm in a demo.

## 13. If you do build

Keep the first version to the **Must** rows only: sessions with capacity, private hire on the same capacity, seat locking, card payments into your own account, refunds, bundles, one membership type, vouchers, waiver at checkout, the host's Today screen, confirmation and reminder emails, fill and revenue reports, and export. Use a payment provider for all card handling. Everything marked **Should** and **Could** already exists in products costing under £1,200 a year, which is the benchmark any build has to beat.

## Sources

The figures on booking behaviour come from Session's "How saunas run in 2026" (https://bookasession.org/guides/how-saunas-run-2026). Product details come from the vendors' own pages, listed in "Existing sauna booking software".
