# Existing sauna booking software: what is on the market, and should you build your own?

*Prices and features are as published by the vendors in late December 2026.*

## The short answer

- **Yes, sauna-specific booking software exists, and there is a lot of it.** One vendor's comparison lists 19 tools; at least seven are built only for saunas [1].
- **It is cheap.** For a UK sauna taking £45,000 a year online, the sauna-specific tools cost roughly £225 to £1,800 a year before card fees. The cheapest is capped at £1,200 a year however large you grow [2][3][4].
- **Do not build your own to run a sauna.** The purchase price of the best existing product is less than a few days of a developer's time each year. Build only if software itself is the business you want to be in, or if you need something no product offers.
- **Recommended starting point for a UK operator:** Session for a staffed or community sauna; Periode for an unstaffed, self-service sauna with door codes; Stoked if you want your own branded app and last-minute push alerts.

## Why a sauna needs different software

A sauna session is not an appointment. An appointment tool sells one slot to one client. A sauna sells several seats in the same hour, to different groups, and sometimes sells the whole room instead [1]. That creates five requirements that general tools handle badly [1]:

1. **Shared capacity:** sell N seats in one time slot.
2. **Private hire:** flip the same slot to an exclusive booking, drawing on the same capacity so nothing is sold twice.
3. **Waivers:** a health waiver signed at checkout, ideally by each guest, visible at check-in.
4. **Memberships, bundles and gift vouchers** sold from the booking page.
5. **Flexible lengths and start times** that share the same seats.

General schedulers can run a class with a capacity limit. Where they fall short is private hire sharing the room, and per-guest waivers [1].

## The UK-relevant products

| Product | Built for | Price to the operator | Main strengths | Main limits |
|---|---|---|---|---|
| **Session** (UK) | Saunas only | 0.5% of paid online sales, capped at £100 a month per venue; no subscription or set-up fee. Add-ons from £10 a month [2][1] | Shared sessions, private hire, per-guest QR waivers, memberships, bundles, vouchers, flexible lengths, staff check-in page, CSV import, API keys, win-back and loyalty emails as an add-on [2][1] | Does not control heaters; door access only through Kisi locks with an add-on [1] |
| **Periode** (Norway) | Saunas only | One all-in rate including card processing. UK rate reported by a competitor as 3.5% + 20p on debit cards, 3.9% + 20p credit, no cap [1][5] | Shared and private bookings on one capacity, waivers signed while booking, a door code per booking, connected stove pre-heating, multi-site accounts, free data migration. Used by Community Sauna Baths across five London sites [5] | Percentage on every booking with no published cap, so cost grows with sales [1] |
| **Stoked** (Sussex) | UK saunas | From £75 a month, or £150 a month for everything, plus VAT. No commission [4] | Own-brand installable app with no app store, push alerts for last-minute seats, QR tickets and staff scanning, walk-ins, memberships by card or Direct Debit, time-of-day pricing, weather blocking, reminders by email, text and WhatsApp, booking panel on your own website [4][6] | Flat fee however quiet the month |
| **bokd** (UK) | Saunas and wellness | 10p per person booked; free after 1,000 bookings in a month; no set-up fee or contract [3] | Session packs, waitlists with automatic offers, memberships, events with their own pages, gift vouchers, add-ons, waivers, promo codes, adult/child/concession pricing, multiple locations, WordPress plugin, free migration [3] | Smaller, newer product; no door or heater control mentioned [3] |
| **Wunderbook** (Ireland) | Saunas, gyms, studios | Free to the operator; a 2% fee is charged to the customer, plus card processing [1] | Memberships, waivers, group bookings, vouchers [1] | Your customers pay the fee; no cap published [1] |
| **BrightCore** (Ireland/UK) | Fitness and wellness including saunas | Free plan; Core €83 a month with a branded app [1] | Session bookings, private hire, gift cards, memberships [1] | Not sauna-only |

### General tools some saunas start on

| Product | Price | Verdict for a sauna |
|---|---|---|
| Bookwhen | Free up to 50 bookings a month; paid plans from $16 a month [7] | Fine for a pilot; class-style capacity only |
| Acuity (Squarespace) | From $16 a month [1] | "The generalist most saunas start on (and outgrow)"; private hire that blocks shared seats needs special set-up, and no per-guest signatures [1] |
| Wix Bookings | Wix plan from £16 a month plus Wix Payments 2.1% + 20p [1] | Shared sessions and private hire cannot share one room's capacity [1] |
| Fresha | From £14.95 a month plus VAT; 20% one-off commission on new marketplace clients [1] | Suits multi-service spas wanting marketplace discovery; a sauna is modelled as an appointment [1] |
| Mindbody | From £89 a month per location [8] | Studio suite; expensive for a single sauna |

### Specialist products outside the UK worth knowing

- **BookSpot (Sweden):** pushes availability to Viator and GetYourGuide, and integrates Igloo smart locks. Pricing on request [1].
- **Heat (Norway):** smart lock access and electric heater pre-heating; from 990 NOK a month plus 1.99% [1].
- **Ferb (Denmark):** timed Aufguss sessions, native branded app, staff payroll; up to 5% platform fee [1].
- **Tonttu:** bathhouse system with front desk, point of sale and staff rota; from $89 a month [1].
- **Zipper (US):** booking, branded app, website and marketing automation; from US$144 a month [1].

The comparison in [1] is published by Session, which ranks itself first. Its prices are stated as read on each vendor's site, and the entries for Session, Periode, Stoked, bokd, Bookwhen and Mindbody were checked here against those vendors' own pages.

## What it costs in practice

Card processing is extra on almost every platform (Stripe is about 1.5% + 20p on UK cards) and is paid whichever software you choose [2]. The software fee itself, on £45,000 of online sales a year (3,000 seats at £15), works out as follows (our calculation from published prices):

| Product | Software cost a year |
|---|---|
| Session | about £225 (never more than £1,200) |
| bokd | about £300 (never more than £1,200) |
| Stoked | £900 to £1,800 plus VAT |
| Mindbody | £1,068 or more |
| Periode | about 2% of sales above normal card fees on the reported UK rate, so roughly £900 |

At Bristol Community Sauna's scale (£113,000 a year) Session would cost about £565 a year.

## Build or buy?

**Buy.** The reasoning:

- **The cost you would be saving is tiny.** The most a single venue can pay Session is £1,200 a year. Ten years of fees is £12,000. A custom system that properly handles shared capacity, private hire, payments, refunds, memberships, waivers and check-in is months of professional development, followed by permanent maintenance, security and payment-compliance work.
- **The problem is already solved several times over.** Seven sauna-only products and a dozen adapted ones compete on price, and two of the UK ones were started by people running saunas [1][4].
- **The hard parts are invisible.** Seat locking so the last seat cannot be sold twice, refunds and credits, failed membership payments, health data under UK GDPR, and reminders by text and WhatsApp all have to work every day [6].
- **Your scarce resource is filled seats, not software.** A typical sauna sells a third of its seats and 72% of customers come once a year [9]. Time is better spent on that than on code.

**When building does make sense:**

- You intend to sell the software to other saunas as a business in its own right. The market is crowded, so it would need a clear edge.
- You are running many sites or a franchise and need something no vendor offers, such as your own heater and lock hardware, group-wide memberships with custom rules, or deep links to your own finance systems. Even then, check first whether a vendor's API covers it; Session offers API keys [2].
- You want a small custom layer on top of a bought product (a branded website, reports, a members' page) while leaving bookings and payments to the vendor.

## Recommendation

1. Start on **Session**: no monthly fee, the lowest cost at every size, and the full sauna feature set.
2. Choose **Periode** instead if the sauna will be unstaffed with door codes, or **Stoked** if a branded app with last-minute push alerts matters more than cost.
3. Whichever you choose, insist on payments going to your own Stripe account, a full export of customers and bookings, and no long contract, so you can switch later.
4. Revisit the question only at five or more sites.

## Sources

1. Best sauna booking software and systems in 2026, 19 tools compared (Session) — https://bookasession.org/compare/best-sauna-booking-software
2. Pricing (Session) — https://bookasession.org/pricing
3. bokd (bokd) — https://www.bokd.io/
4. Sauna booking app (Stoked) — https://stokedsauna.co.uk/sauna-booking-app
5. Sauna booking software for one site or many (Periode) — https://periode.no/
6. Sauna booking software and app (Stoked) — https://stokedsauna.co.uk/
7. Pricing (Bookwhen) — https://bookwhen.com/pricing
8. Pricing (Mindbody) — https://www.mindbodyonline.com/en-gb/business/pricing
9. How saunas run in 2026 (Session) — https://bookasession.org/guides/how-saunas-run-2026
